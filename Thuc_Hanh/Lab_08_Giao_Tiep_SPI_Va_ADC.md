# Lab 8: Giao tiếp SPI và Thu thập Dữ liệu ADC TLA2518

> **Mục tiêu học tập:**
> 1. Hiểu sâu sắc giao thức truyền thông nối tiếp đồng bộ SPI (Serial Peripheral Interface): 4 chế độ định thời phối hợp giữa cực tính xung nhịp (CPOL) và pha xung nhịp (CPHA).
> 2. Thiết kế khối điều khiển `spi_master` Mode 0 (CPOL=0, CPHA=0) tham số hóa độ dài khung truyền và hệ số chia tần số xung nhịp SCLK.
> 3. Thiết kế FSM tuần tự điều khiển chu kỳ đọc dữ liệu từ chip chuyển đổi tương tự - số (ADC) TLA2518 12-bit có sẵn trên kit DE25-Standard.
> 4. Xây dựng bộ lọc trung bình động số 4 mẫu (4-tap Moving Average Filter) triệt tiêu nhiễu cao tần từ cảm biến tương tự bằng phép dịch bit tối ưu tài nguyên phần cứng.
> 5. Hiện thực thuật toán so sánh ngưỡng có độ trễ (Hysteresis Comparator) nhằm loại bỏ triệt để hiện tượng rung chập chờn (Chattering/Flapping) của cờ cảnh báo khi tín hiệu dao động quanh ngưỡng.

---

## I. Ma trận IP kế thừa và phát triển

| Tên IP Core | Xuất xứ / Tệp nguồn | Chức năng trong Lab 8 | Tái sử dụng ở các Lab sau |
| :--- | :--- | :--- | :--- |
| `board_io` | Kế thừa từ Lab 1 (`src/lab01/board_io.v`) | Chuẩn hóa cực tính phím bấm `KEY` và công tắc gạt `SW` | Mọi bài Lab trên FPGA |
| `sync2_cdc` | Kế thừa từ Lab 3 (`src/lab03/sync2_cdc.v`) | Đồng bộ hóa đường tín hiệu `ADC_MISO` từ chip ADC ngoài vào FPGA | Khối giao tiếp ngoại vi |
| `spi_master` | Mới — Ex1 (`src/lab08/spi_master.v`) | Bộ điều khiển SPI Master Mode 0 khung 24-bit, SCLK 2.5 MHz | Giao tiếp bộ nhớ Flash, ADC |
| `adc_tla2518_ctrl` | Mới — Ex2 (`src/lab08/adc_tla2518_ctrl.v`)| FSM điều khiển tự động chu kỳ đọc dữ liệu 12-bit từ TLA2518 (chuẩn 24-bit) | Thu thập dữ liệu Capstone |
| `moving_avg_4` | Mới — Ex3 (`src/lab08/moving_avg_4.v`) | Bộ lọc số trung bình động 4 mẫu bằng phép dịch phải 2 bit | Xử lý tín hiệu cảm biến |
| `hysteresis_comp` | Mới — Ex4 (`src/lab08/hysteresis_comp.v`)| Mạch so sánh 2 ngưỡng [V_LOW, V_HIGH] chống rung cảnh báo | Khối giám sát an toàn |
| `top_lab08` | Tầng đỉnh (`src/lab08/top_lab08.v`) | Ghép nối phần cứng DE25: đọc ADC, lọc số, hiển thị LEDR | Hệ thống đo lường thực tế |

---

## II. Chuẩn bị trước giờ thực hành (Pre-Lab)

Trước khi vào phòng thí nghiệm, người học cần hoàn thành các nội dung chuẩn bị lý thuyết sau vào sổ tay:

### 1. Phân loại 4 chế độ giao tiếp SPI (SPI Modes)
Giao tiếp SPI đồng bộ truyền dữ liệu qua 4 đường tín hiệu: `SCLK` (Serial Clock), `CS_N` (Chip Select, tích cực mức thấp), `MOSI` (Master Out Slave In) và `MISO` (Master In Slave Out).
Bốn chế độ hoạt động được quy định bởi hai tham số `CPOL` và `CPHA`:
- **CPOL (Clock Polarity):** Mức logic của đường `SCLK` khi đường truyền rảnh rỗi (Idle).
  - `CPOL = 0`: Khi Idle, `SCLK = 0`.
  - `CPOL = 1`: Khi Idle, `SCLK = 1`.
- **CPHA (Clock Phase):** Quy định cạnh xung nhịp nào dùng để lấy mẫu (Sample) và cạnh nào dùng để dịch chuyển dữ liệu (Shift).
  - `CPHA = 0`: Dữ liệu được lấy mẫu tại cạnh đầu tiên (First Edge); dữ liệu dịch chuyển tại cạnh thứ hai (Second Edge).
  - `CPHA = 1`: Dữ liệu được dịch chuyển tại cạnh đầu tiên; dữ liệu được lấy mẫu tại cạnh thứ hai.

| Chế độ (Mode) | CPOL | CPHA | Mức SCLK khi Idle | Cạnh lấy mẫu dữ liệu (Sample) | Cạnh dịch chuyển dữ liệu (Shift) |
| :---: | :---: | :---: | :---: | :---: | :---: |
| **Mode 0** | 0 | 0 | 0 | **Cạnh lên (Rising)** | **Cạnh xuống (Falling)** |
| **Mode 1** | 0 | 1 | 0 | Cạnh xuống (Falling) | Cạnh lên (Rising) |
| **Mode 2** | 1 | 0 | 1 | Cạnh xuống (Falling) | Cạnh lên (Rising) |
| **Mode 3** | 1 | 1 | 1 | Cạnh lên (Rising) | Cạnh xuống (Falling) |

Chip ADC TLA2518 trên kit DE25-Standard sử dụng chuẩn **SPI Mode 0**: Dữ liệu bit MSB được chuẩn bị ngay khi `CS_N` kéo xuống thấp, sau đó Master lấy mẫu tại các cạnh lên của `SCLK` và Slave đổi bit tại các cạnh xuống.

### 2. Nguyên lý bộ lọc trung bình động (Moving Average Filter)
Tín hiệu tương tự từ cảm biến thường bị méo bởi nhiễu trắng và nhiễu nguồn xung tần số cao. Bộ lọc trung bình động bậc $M = 4$ có đáp ứng xung hữu hạn (FIR):

$$
y[n] = \frac{1}{4} \sum_{k=0}^{3} x[n-k] = \frac{x[n] + x[n-1] + x[n-2] + x[n-3]}{4}
$$

- Trong phần cứng số, phép chia cho 4 là một lũy thừa của 2 ($4 = 2^2$), do đó được hiện thực đơn giản bằng phép dịch bit sang phải 2 vị trí (`>> 2`), hoàn toàn không tiêu tốn tài nguyên bộ chia tổ hợp (Divider).
- Tổng 4 mẫu 12-bit ($x \in [0, 4095]$) có giá trị cực đại là $4 \times 4095 = 16,380$, do đó bus cộng chỉ cần mở rộng lên 14-bit ($2^{14} = 16,384$) là đảm bảo tuyệt đối không xảy ra hiện tượng tràn số số học.

### 3. Nguyên lý so sánh ngưỡng có độ trễ (Hysteresis / Schmitt Trigger)
Nếu chỉ sử dụng một ngưỡng so sánh đơn nhất $V_{\text{th}}$, khi tín hiệu tương tự trôi chậm rãi sát ngưỡng kèm theo các dao động nhiễu nhỏ, ngõ ra cảnh báo sẽ liên tục lật trạng thái giữa 0 và 1 hàng trăm lần trong một giây (hiện tượng Chattering). Hiện tượng này gây nhấp nháy đèn báo và làm hỏng hóc các thiết bị truyền động cơ khí (như Relay hoặc cuộn hút).

Bộ so sánh Hysteresis sử dụng hai ngưỡng phân cách:
- **Ngưỡng cao** ($V_{\text{HIGH}}$ — Ngưỡng bật): Khi tín hiệu vượt qua $V_{\text{HIGH}}$, ngõ ra cảnh báo chuyển lên mức 1.
- **Ngưỡng thấp** ($V_{\text{LOW}}$ — Ngưỡng tắt, với $V_{\text{LOW}} < V_{\text{HIGH}}$): Khi tín hiệu tụt xuống dưới $V_{\text{LOW}}$, ngõ ra cảnh báo mới chuyển về mức 0.
- **Vùng trễ** ($[V_{\text{LOW}}, V_{\text{HIGH}})$): Nếu tín hiệu dao động trong khoảng này, ngõ ra được giữ nguyên trạng thái trước đó. Độ rộng vùng trễ $\Delta V = V_{\text{HIGH}} - V_{\text{LOW}}$ phải lớn hơn biên độ đỉnh-đỉnh của xung nhiễu.


### Kiến trúc Hệ thống: Sơ đồ Chân Top I/O, Datapath Thu nhận ADC và FSM Giao tiếp SPI

#### 1. Sơ đồ Khối Chân Top I/O và Phân tách Datapath – Control Path (`top_lab08`)

```mermaid
%%{init: {"flowchart": {"minNodeWidth": 240}} }%%
flowchart LR
    subgraph IN_DE25 ["Chân Ngõ vào Kit DE25-Standard và Chip ADC TLA2518"]
        P_CLK["CLOCK_50 - Xung nhịp 50 MHz"]
        P_KEY["KEY[0] - Reset hệ thống (Active-Low)"]
        P_SW["SW[2:0]: Kênh AIN0..AIN7 - SW[9]: Thô / Đã lọc"]
        P_MISO["ADC_MISO - Dữ liệu nối tiếp từ TI TLA2518"]
    end

    subgraph TOP_L8 ["Module top_lab08 (Thu thập ADC SPI và Cảnh báo Hysteresis)"]
        BIO["Tầng bọc board_io và sync2_cdc cho ADC_MISO"]
        subgraph CP_L8 ["Control Path (Hai tầng FSM lồng nhau)"]
            FSM_ADC["adc_tla2518_ctrl - FSM 4 trạng thái lấy mẫu 1 kHz"]
            FSM_SPI["spi_master - FSM 3 trạng thái Mode 0 (2.5 MHz)"]
            FSM_ADC -->|i_start, i_tx_data 24-bit| FSM_SPI
            FSM_SPI -->|o_done, o_busy| FSM_ADC
        end
        subgraph DP_L8 ["Datapath Xử lý Tín hiệu Số"]
            SHFT["Thanh ghi dịch SPI 24-bit trích xuất 12-bit [23:12]"]
            MAV["moving_avg_4 - Bộ lọc trung bình trượt 4 mẫu (dịch >> 2)"]
            HYS["hysteresis_comp - So sánh ngưỡng trễ trên/dưới"]
            SHFT -->|o_adc_data 12-bit| MAV
            MAV -->|Dữ liệu đã lọc| HYS
        end
        FSM_SPI -->|Điều khiển dịch bit| SHFT
        FSM_ADC -->|o_data_valid| MAV
    end

    subgraph OUT_DE25 ["Chân Ngõ ra SPI và Hiển thị DE25-Standard"]
        P_SPI["ADC_SCLK, ADC_CS_N, ADC_MOSI - Bus SPI tới TLA2518"]
        P_LED["LEDR[7:0]: 8-bit MSB - LEDR[8]: Mẫu mới - LEDR[9]: Cảnh báo"]
    end

    P_CLK --> TOP_L8
    P_KEY --> BIO
    P_SW --> BIO
    P_MISO --> BIO
    BIO -->|w_miso_sync| SHFT
    BIO -->|w_sw[2:0]| FSM_ADC
    FSM_SPI --> P_SPI
    MAV --> BIO
    HYS -->|o_alarm| BIO
    BIO --> P_LED
```

#### 2. Giản đồ Trạng thái FSM (`adc_tla2518_ctrl` và `spi_master`)

```mermaid
stateDiagram-v2
    [*] --> ST_IDLE
    ST_IDLE --> ST_CFG_CHAN : Đủ chu kỳ lấy mẫu (1 kHz)
    ST_CFG_CHAN --> ST_WAIT_SAMPLE : SPI ghi lệnh chọn kênh xong (o_done)
    ST_WAIT_SAMPLE --> ST_READ_SAMPLE : Hết thời gian chuyển đổi ADC
    ST_READ_SAMPLE --> ST_IDLE : SPI đọc xong 24-bit (o_data_valid = 1)
```

| Tín hiệu bắt tay nội bộ | Chiều truyền | Chức năng điều phối |
| :--- | :---: | :--- |
| `i_start`, `i_tx_data[23:0]` | `adc_tla2518_ctrl` → `spi_master` | Phát lệnh khung 24-bit Mode 0 (CPOL=0, CPHA=0) ra `ADC_MOSI` |
| `o_done`, `o_rx_data[23:0]` | `spi_master` → `adc_tla2518_ctrl` | Hoàn tất khung truyền, trích xuất 12-bit mẫu đo `[23:12]` |
| `o_data_valid`, `o_adc_data[11:0]` | `adc_tla2518_ctrl` → `moving_avg_4` | Kích hoạt cập nhật cửa sổ lọc 4 mẫu và bộ so sánh `hysteresis_comp` |
---

## III. Hướng dẫn Thực hành Chi tiết Từng Bài tập

```mermaid
%%{init: {"flowchart": {"minNodeWidth": 620} } }%%
flowchart TD
    subgraph Flow ["Tiến trình Thực hiện Lab 8"]
        E1["Ex1: spi_master.v - Bộ điều khiển giao tiếp SPI Master Mode 0 truyền nhận số"] --> E2["Ex2: adc_tla2518_ctrl.v - Giao tiếp chip TI TLA2518 đọc điện áp analog 12-bit"]
        E2 --> E3["Ex3: moving_avg_4.v và top_lab08.v - Bộ lọc trung bình trượt nạp board DE25"]
        E3 --> E4["Ex4: hysteresis_comp.v - Bộ so sánh ngưỡng trễ chống dao động tiếp điểm số"]
        E4 --> E5["Ex5: tb_adc_filter_hysteresis_selfcheck.v - Kiểm chứng tự động luồng đọc số"]
    end
```

---
### Bài 8.1. Thiết kế Bộ điều khiển SPI Master Mode 0 (Ex1)

#### 1. Yêu cầu thiết kế
Thiết kế module `spi_master` tham số hóa độ dài khung truyền `N_BITS` (mặc định 24-bit cho ADC TLA2518) và hệ số chia nửa chu kỳ `SCLK_DIV`:
- Hoạt động ở chuẩn SPI Mode 0 (CPOL=0, CPHA=0): Trạng thái nghỉ `o_sclk = 0`, `o_cs_n = 1`.
- Khi kích hoạt `i_start = 1`:
  - Kéo `o_cs_n = 0`, đẩy bit MSB của `i_tx_data` ra chân `o_mosi`.
  - Tạo xung nhịp `o_sclk`: Tại cạnh lên lấy mẫu đường `i_miso` vào thanh ghi; tại cạnh xuống đẩy bit kế tiếp ra `o_mosi`.
  - Sau khi truyền đủ `N_BITS`, kéo `o_cs_n = 1`, xuất kết quả ra `o_rx_data` và phát xung `o_done = 1`.

#### 2. Đoạn mã mẫu cốt lõi và Cơ chế dịch/lấy mẫu hai pha (Two-Phase Shift/Sample)
```verilog
ST_TRANSFER: begin
    if (r_div_cnt >= SCLK_DIV - 1) begin
        r_div_cnt <= 16'd0;
        if (!o_sclk) begin
            // 1. Pha 1: Cạnh lên SCLK -> Lấy mẫu dữ liệu từ MISO (Sample)
            o_sclk   <= 1'b1;
            r_rx_buf <= {r_rx_buf[N_BITS-2:0], i_miso};
        end else begin
            // 2. Pha 2: Cạnh xuống SCLK -> Dịch chuyển bit tiếp theo ra MOSI (Shift)
            o_sclk <= 1'b0;
            if (r_bit_cnt == 6'd0) begin
                r_state <= ST_FINISH;
            end else begin
                r_bit_cnt <= r_bit_cnt - 1'b1;
                o_mosi    <= r_tx_buf[r_bit_cnt - 1'b1];
            end
        end
    end else begin
        r_div_cnt <= r_div_cnt + 1'b1;
    end
end
```

> [!NOTE]
> **Cơ chế phần cứng tổng hợp**
> - **Nguyên lý chia nhịp đồng bộ:** Xung nhịp `o_sclk` không được tạo bằng mạch logic chia tần bất đồng bộ mà được điều khiển thông qua một bộ đếm trạng thái `r_div_cnt` chạy trực tiếp trên xung clock hệ thống 50 MHz. Nhờ đó, các tín hiệu ngõ ra `o_sclk`, `o_mosi`, `o_cs_n` đều là ngõ ra có thanh ghi chốt (Registered Outputs), đảm bảo không bao giờ xuất hiện xung nhiễu quá độ.
> - **Cạnh lấy mẫu an toàn:** Master lấy mẫu ngõ vào `i_miso` tại cạnh lên của `o_sclk`, trong khi chip ngoại vi thay đổi dữ liệu tại cạnh xuống trước đó. Khoảng thời gian nửa chu kỳ SCLK (200 ns ở tần số 2.5 MHz) đảm bảo dư dả thời gian thiết lập ($t_{\text{setup}}$) và duy trì ($t_{\text{hold}}$).

*Mã nguồn tham chiếu hoàn chỉnh:* `src/lab08/spi_master.v`

**Nhiệm vụ của người học:**
1. Phân tích cách sửa đổi máy trạng thái trên để chuyển từ SPI Mode 0 sang SPI Mode 3 (CPOL=1, CPHA=1).
2. Tính toán giá trị tham số `SCLK_DIV` để tạo xung nhịp SCLK đạt tần số 10 MHz từ xung clock 50 MHz.

---

### Bài 8.2. Thiết kế Bộ điều khiển chu kỳ đọc ADC TLA2518 chuẩn 24-bit (Ex2)

#### 1. Yêu cầu thiết kế
Thiết kế module `adc_tla2518_ctrl` tích hợp `spi_master` (khung 24-bit Mode 0) để tự động hóa chu kỳ đọc mẫu định kỳ (mặc định 1 ms, tương ứng tần số lấy mẫu 1 kHz) tuân thủ tài liệu kỹ thuật Texas Instruments TLA2518:
- **Cấu hình chọn kênh (Register Write):** Khi kênh analog `i_channel [2:0]` thay đổi, gửi khung 24-bit `{8'h08, 8'h11, 4'h0, i_channel}` với Opcode `0x08` (ghi thanh ghi) vào địa chỉ thanh ghi `0x11` (`CHANNEL_SEL`).
- **Đọc mẫu chuyển đổi (NOP Command):** Định kỳ gửi khung NOP 24-bit `24'h000000` đến chip TLA2518; chip đồng thời đẩy giá trị chuyển đổi số 12-bit trên đường `MISO` ở 12 bit đầu tiên của khung (`MISO[23:12]`).
- Trích xuất 12 bit kết quả (`o_adc_data = w_spi_rx_data[23:12]`) và phát xung `o_data_valid = 1` trong đúng một chu kỳ xung nhịp.

#### 2. Đoạn mã mẫu cốt lõi và FSM điều khiển 4 trạng thái
```verilog
// FSM dieu khien chu ky cau hinh va doc mau TLA2518
case (r_state)
    ST_IDLE: begin
        if (i_channel != r_curr_chan) begin
            r_curr_chan   <= i_channel;
            // Lenh Single Register Write (Opcode 0x08), Dia chi 0x11 (CHANNEL_SEL)
            r_spi_tx_data <= {8'h08, 8'h11, 4'h0, i_channel};
            r_spi_start   <= 1'b1;
            r_state       <= ST_CFG_CHAN;
        end else begin
            r_state       <= ST_WAIT_SAMPLE;
            r_sample_cnt  <= 32'd0;
        end
    end

    ST_CFG_CHAN: begin
        if (w_spi_done) begin
            r_state      <= ST_WAIT_SAMPLE;
            r_sample_cnt <= 32'd0;
        end
    end

    ST_WAIT_SAMPLE: begin
        if (i_channel != r_curr_chan) begin
            r_state <= ST_IDLE;
        end else if (r_sample_cnt >= SAMPLE_CYCLES - 1) begin
            r_sample_cnt  <= 32'd0;
            r_spi_tx_data <= 24'h000000; // Khung NOP 24-bit
            r_spi_start   <= 1'b1;
            r_state       <= ST_READ_SAMPLE;
        end else begin
            r_sample_cnt <= r_sample_cnt + 1'b1;
        end
    end

    ST_READ_SAMPLE: begin
        if (w_spi_done) begin
            // Trich xuat 12 bit du lieu ADC tu cac bit [23:12] cua khung NOP
            o_adc_data   <= w_spi_rx_data[23:12];
            o_data_valid <= 1'b1;
            r_state      <= ST_WAIT_SAMPLE;
        end
    end
endcase
```

> [!NOTE]
> **Cơ chế phần cứng tổng hợp**
> FSM quản lý nhịp nhàng chu kỳ cấu hình thanh ghi và chu kỳ lấy mẫu định kỳ: bộ đếm chu kỳ 32-bit `r_sample_cnt` định thời chính xác khoảng cách 1 ms giữa các lần lấy mẫu, và giao tiếp SPI Master 24-bit hoàn thành việc truyền nhận trong khoảng $24 \times 400\text{ ns} = 9.6\ \mu\text{s}$. Dữ liệu thu về được chốt an toàn qua Flip-Flop đi kèm cờ báo hợp lệ `o_data_valid`.

*Mã nguồn tham chiếu hoàn chỉnh:* `src/lab08/adc_tla2518_ctrl.v`

**Nhiệm vụ của người học:**
1. Tra cứu datasheet của chip Texas Instruments TLA2518 để giải thích ý nghĩa các trường bit trong thanh ghi `CHANNEL_SEL` (địa chỉ `0x11`).
2. Xác định tần số lấy mẫu cực đại lý thuyết nếu cho bộ đếm `SAMPLE_CYCLES` về giá trị 0 (đọc liên tục).

---

### Bài 8.3. Thiết kế Bộ lọc trung bình động số 4 mẫu (Ex3)

#### 1. Yêu cầu thiết kế
Thiết kế module `moving_avg_4` nhận dòng dữ liệu 12-bit `i_data` đi kèm xung xác thực `i_valid`:
- Sử dụng 3 tầng thanh ghi trượt lưu trữ 3 mẫu lịch sử liền kề ($x[n-1], x[n-2], x[n-3]$).
- Tính tổng tức thời giữa mẫu mới $x[n]$ và 3 mẫu trước đó trên thanh ghi 14-bit không tràn số.
- Thực hiện phép chia cho 4 bằng kỹ thuật trích xuất bit `w_sum[13:2]` và xuất cờ `o_valid = 1`.

#### 2. Đoạn mã mẫu cốt lõi và Kỹ thuật chia bằng dịch bit
```verilog
// 1. Tính tổng 4 mẫu 12-bit trên bus 14-bit mở rộng (tuyệt đối không tràn số)
wire [13:0] w_sum;
assign w_sum = {2'b00, i_data} + {2'b00, r_sample0} +
               {2'b00, r_sample1} + {2'b00, r_sample2};

// 2. Cập nhật hàng đợi trượt và chia cho 4 bằng phép trích bit
always @(posedge i_clk or negedge i_rst_n) begin
    if (!i_rst_n) begin
        r_sample0 <= 12'd0; r_sample1 <= 12'd0; r_sample2 <= 12'd0;
        o_filtered <= 12'd0; o_valid <= 1'b0;
    end else begin
        o_valid <= 1'b0;
        if (i_valid) begin
            r_sample0  <= i_data;      // x[n-1]
            r_sample1  <= r_sample0;   // x[n-2]
            r_sample2  <= r_sample1;   // x[n-3]

            o_filtered <= w_sum[13:2]; // Phép chia cho 4 bằng dịch phải 2 bit (>> 2)
            o_valid    <= 1'b1;
        end
    end
end
```

> [!NOTE]
> **Cơ chế phần cứng tổng hợp**
> - **Tiết kiệm tài nguyên silicon:** Trình tổng hợp không cần tạo bất kỳ bộ chia số học phức tạp nào. Phép chia `w_sum[13:2]` chỉ là việc nối dây từ các bit `13..2` của bộ cộng sang ngõ vào Flip-Flop của `o_filtered`.
> - **Độ trễ pha (Phase Delay):** Đối với bộ lọc FIR 4 mẫu đối xứng, độ trễ pha trung bình là $\frac{M-1}{2} = \frac{4-1}{2} = 1.5$ chu kỳ lấy mẫu (tương đương 1.5 ms ở tần số 1 kHz).

*Mã nguồn tham chiếu hoàn chỉnh:* `src/lab08/moving_avg_4.v`

**Nhiệm vụ của người học:**
1. Hãy thiết kế bộ lọc trung bình động 8 mẫu và xác định số bit mở rộng cần thiết cho bus tính tổng.
2. Phân tích ưu và nhược điểm khi tăng số lượng mẫu lọc từ 4 mẫu lên 16 mẫu đối với tín hiệu cảm biến biến đổi nhanh.

---

### Bài 8.4. Bộ so sánh ngưỡng có độ trễ Hysteresis chống rung cờ (Ex4)

#### 1. Yêu cầu thiết kế
Thiết kế module `hysteresis_comp` nhận dữ liệu 12-bit `i_val` và hai ngưỡng so sánh `i_high_th` (mặc định 2500) và `i_low_th` (mặc định 2000):
- Bật cờ cảnh báo `o_alarm = 1` khi `i_val >= i_high_th`.
- Tắt cờ cảnh báo `o_alarm = 0` khi `i_val < i_low_th`.
- Khi tín hiệu dao động bên trong vùng trễ [`i_low_th`, `i_high_th`), module giữ nguyên trạng thái `o_alarm` trước đó.

#### 2. Đoạn mã mẫu cốt lõi và Cơ chế nhớ trạng thái vùng trễ
```verilog
always @(posedge i_clk or negedge i_rst_n) begin
    if (!i_rst_n) begin
        o_alarm <= 1'b0;
    end else begin
        if (i_val >= i_high_th) begin
            o_alarm <= 1'b1; // Vượt ngưỡng cao -> Kích hoạt cảnh báo
        end else if (i_val < i_low_th) begin
            o_alarm <= 1'b0; // Hạ dưới ngưỡng thấp -> Tắt cảnh báo
        end
        // Nếu nằm trong khoảng [i_low_th, i_high_th): Giữ nguyên trạng thái o_alarm cũ
    end
end
```

> [!NOTE]
> **Cơ chế phần cứng tổng hợp**
> Ngõ ra `o_alarm` được tổng hợp thành một Flip-Flop có tín hiệu cho phép chốt đồng bộ (Clock Enable). Khi tín hiệu nằm ngoài khoảng trễ, Flip-Flop được nạp giá trị mới; khi tín hiệu rơi vào khoảng trễ, chân Clock Enable bị vô hiệu hóa, bảo lưu tuyệt đối giá trị hiện hữu và triệt tiêu 100% hiện tượng rung cờ cảnh báo.

*Mã nguồn tham chiếu hoàn chỉnh:* `src/lab08/hysteresis_comp.v`

**Nhiệm vụ của người học:**
1. Vẽ đồ thị hàm truyền đạt ngõ ra `o_alarm` theo ngõ vào `i_val` khi tín hiệu tăng dần từ 0 lên 4095 rồi giảm dần về 0.
2. Trả lời điều gì sẽ xảy ra nếu người dùng thiết lập nhầm cấu hình `i_low_th > i_high_th`.

---

### Bài 8.5. Tích hợp Tầng đỉnh và Kiểm nghiệm trên kit FPGA DE25 (Ex5)

#### 1. Yêu cầu thiết kế
Module `top_lab08` liên kết toàn bộ các khối chức năng từ Ex1 đến Ex4:
- Tích hợp tầng đồng bộ `sync2_cdc` từ Lab 3 để đồng bộ đường `ADC_MISO` từ bên ngoài vào clock FPGA.
- Dùng công tắc `SW[2:0]` chọn kênh ADC (AIN0..AIN7); công tắc `SW[9]` chọn hiển thị dữ liệu thô (0) hoặc dữ liệu đã qua lọc số 4 mẫu (1).
- Hiển thị 8-bit MSB của dữ liệu ADC lên dàn đèn `LEDR[7:0]`, `LEDR[8]` báo xung mẫu hợp lệ, `LEDR[9]` báo cờ cảnh báo Hysteresis.

#### 2. Đoạn mã mẫu cốt lõi ghép nối đường dẫn dữ liệu
```verilog
// 1. Đồng bộ hóa đường tín hiệu MISO bất đồng bộ từ bên ngoài
wire w_miso_sync;
sync2_cdc u_sync_miso (
    .i_clk   (i_clk),
    .i_rst_n (i_rst_n),
    .i_async (ADC_MISO),
    .o_sync  (w_miso_sync)
);

// 2. MUX lựa chọn hiển thị dữ liệu thô hoặc dữ liệu sau lọc số
wire [11:0] w_disp_data  = (SW[9]) ? w_filtered_data : w_adc_raw;
wire        w_disp_valid = (SW[9]) ? w_filtered_valid : w_adc_raw_valid;

assign LEDR[7:0] = w_disp_data[11:4]; // Hiển thị 8 bit MSB
assign LEDR[8]   = w_disp_valid;
assign LEDR[9]   = w_alarm;
```

> [!NOTE]
> **Phối hợp miền xung nhịp phần cứng**
> Đường truyền `ADC_MISO` là tín hiệu analog chuyển đổi từ chip ngoại vi, chạy trên dây vật lý dài có thể bị lệch pha so với xung nhịp nội. Việc đưa qua khối `sync2_cdc` 2-FF là yêu cầu bắt buộc trong thiết kế công nghiệp để bảo đảm không xảy ra hiện tượng vi phạm thời gian thiết lập gây sai số bit.

*Mã nguồn tham chiếu hoàn chỉnh:* `src/lab08/top_lab08.v`

**Nhiệm vụ của người học:**
1. Đấu nối biến trở vào ngõ vào AIN0 của chân cắm ADC trên kit DE25-Standard.
2. Xoay biến trở và ghi lại giá trị hiển thị trên `LEDR[7:0]` khi gạt `SW[9] = 0` (thô) so với `SW[9] = 1` (sau lọc). Xác định ngưỡng bật và tắt của `LEDR[9]`.

---

## IV. Tự động hóa kiểm chứng bằng ModelSim (Verification)

Mã nguồn kiểm thử tự động Self-Checking được đóng gói tại `PRACTICE/src/lab08/`. Người học thực hiện biên dịch nghiêm ngặt và kiểm thử bằng tập lệnh:

```powershell
cd "01 - Projects\chinh-sua-giao-trinh-verilog\PRACTICE\src\lab08"
vsim -c -do run_lab08.do
```

### Kết quả kiểm thử tự động ghi nhận
1. **Kiểm tra cú pháp linting (`-vlog01compat -lint`):** Đạt chuẩn `Errors: 0, Warnings: 0` trên toàn bộ 7 tệp RTL và Testbench.
2. **Kiểm thử SPI Master Mode 0 (`tb_spi_master_selfcheck`):**
   - Xác nhận đúng chuẩn thời gian Mode 0: `SCLK_idle = 0`, `CS_N_idle = 1`.
   - Kiểm tra truyền nhận thành công các khung 16-bit: `0xA55A`, `0x1234`, `0xFFFF`, `0x0000`: `ALL PASS`.
3. **Kiểm thử Bộ lọc Moving Average & Hysteresis (`tb_adc_filter_hysteresis_selfcheck`):**
   - Kiểm tra đáp ứng 4 mẫu khởi tạo: Cho ra kết quả trung bình chính xác tuyệt đối.
   - Kiểm tra tăng tín hiệu vượt ngưỡng cao (3000): Kích hoạt `Alarm = 1` tại đúng mẫu thứ 3 khi giá trị lọc đạt 2500.
   - Kiểm tra giảm tín hiệu vào vùng trễ (2200): Cờ `Alarm` duy trì chính xác mức 1, không hề bị dao động lật trạng thái.
   - Kiểm tra giảm tín hiệu sâu dưới ngưỡng thấp (1800): Cờ `Alarm` tắt về 0 khi giá trị lọc tụt dưới 2000.
   - Kết luận: `ALL PASS`.

---

## V. Báo cáo sau giờ thực hành (Post-Lab)

Người học hoàn thiện báo cáo phân tích theo các đề mục bắt buộc:
1. **Phân tích giản đồ xung SPI trên ModelSim:**
   - Chụp dạng sóng các tín hiệu `ADC_CS_N`, `ADC_SCLK`, `ADC_MOSI`, `ADC_MISO`.
   - Chứng minh các điểm lấy mẫu của Master và Slave diễn ra đúng tại các cạnh đối lập của xung nhịp SCLK.
2. **Đánh giá hiệu năng bộ lọc số Moving Average:**
   - So sánh dạng sóng của tín hiệu ADC thô (`w_raw_adc`) và tín hiệu sau lọc (`w_filtered_adc`) khi có nhiễu gai nhân tạo.
   - Nhận xét về độ trễ đáp ứng (Phase Delay) của bộ lọc 4 mẫu.
3. **Thực nghiệm đo điện áp trên kit DE25-Standard:**
   - Dùng biến trở hoặc cảm biến quang trở gắn vào ngõ vào AIN0 của header ADC trên board.
   - Xoay biến trở để tăng/giảm điện áp từ 0 V đến 3.3 V; ghi lại giá trị hiển thị trên LEDR.
   - Xác định chính xác giá trị điện áp tại thời điểm đèn cảnh báo LEDR[9] bật lên và thời điểm đèn tắt đi để kiểm chứng độ rộng vùng trễ Hysteresis thực tế.

---

## VI. Tiêu chí đánh giá kết quả (Rubric 5 mức)

| Tiêu chí | Trọng số | Mức Đạt (100%) | Mức Khá (80%) | Cần cải thiện (<60%) |
| :--- | :---: | :--- | :--- | :--- |
| **1. Chuẩn bị Pre-Lab** | 20% | Phân biệt rõ 4 chế độ SPI; vẽ đồ thị giải thích nguyên lý vùng trễ Hysteresis; tính toán chia bit bộ lọc số. | Hiểu SPI Mode 0 nhưng vẽ đồ thị Hysteresis chưa ghi rõ 2 ngưỡng. | Thiếu phân tích lý thuyết hoặc chưa đọc datasheet TLA2518. |
| **2. Cấu trúc mã nguồn RTL** | 25% | SPI Master tuân thủ Mode 0; có tầng đồng bộ 2-FF cho MISO; bộ lọc số dùng phép dịch bit không chia; linting 0 cảnh báo. | Mạch chạy đúng nhưng bộ lọc dùng phép chia tổ hợp thay vì dịch bit. | Tạo Latch ngoài ý muốn hoặc định thời SPI bị sai pha. |
| **3. Mô phỏng Self-Checking** | 25% | Testbench kiểm chứng toàn diện khung SPI 16-bit và chu trình 4 giai đoạn của Hysteresis, báo ALL PASS tự động. | Mô phỏng đúng nhưng kiểm tra cờ Alarm bằng mắt trên Waveform. | Mô phỏng phát hiện lỗi sai lệch dữ liệu SPI hoặc cờ trễ không giữ trạng thái. |
| **4. Triển khai FPGA DE25** | 15% | Đọc đúng dữ liệu từ chip TLA2518 trên kit; LEDR hiển thị mượt mà mức điện áp; cờ Hysteresis không bị chập chờn. | Đọc được ADC nhưng chưa chuyển đổi được hiển thị qua bộ lọc. | Không giao tiếp được với chip ADC hoặc gán sai chân SPI. |
| **5. Báo cáo & Phân tích chuyên sâu** | 15% | Báo cáo phân tích sâu sắc độ trễ bộ lọc FIR, giải thích cơ chế chống chattering bằng số liệu thực nghiệm. | Báo cáo đầy đủ nhưng phần so sánh trước/sau lọc còn sơ sài. | Báo cáo thiếu ảnh dạng sóng mô phỏng hoặc thiếu kết quả đo đạc. |

---

## VII. Phụ lục: Khung Giao tiếp Module Khởi tạo (Starter Templates)

> [!NOTE]
> **Quy định Sử dụng Khung Giao tiếp (Starter Skeleton):**
> Phụ lục này chỉ cung cấp **khai báo tên module, tham số (`parameter`) và danh sách cổng giao tiếp (`input`/`output`)** nhằm giúp người học đồng bộ chuẩn tên tín hiệu với Dự án mẫu (*Golden Project Template*) trên kit DE25-Standard và kịch bản kiểm chứng của giảng viên.
> Người học tự xây dựng toàn bộ logic Datapath, Control Path (FSM) và Testbench dựa trên bản phân tích Pre-lab.

### 1. Khung Module `adc_tla2518_ctrl` (`adc_tla2518_ctrl.v`)

```verilog
`timescale 1ns/1ps
`default_nettype none

module adc_tla2518_ctrl #(
    parameter integer SAMPLE_CYCLES = 50_000, // 1 ms o 50 MHz (tan so lay mau 1 kHz)
    parameter integer SCLK_DIV      = 10     // Xung nhip SCLK = 2.5 MHz o xung nhap 50 MHz
)(
    input  wire        i_clk,
    input  wire        i_rst_n,
    input  wire [2:0]  i_channel,       // Chon kenh AIN0..AIN7 (0..7)
    output reg  [11:0] o_adc_data,      // Du lieu 12-bit ADC (0..4095)
    output reg         o_data_valid,    // Xung bao co mau du lieu moi (1 chu ky clock)
    // Giao dien SPI noi ra chip ADC TLA2518 tren board DE25
    output wire        o_sclk,
    output wire        o_cs_n,
    output wire        o_mosi,
    input  wire        i_miso
);

    // Người học hoàn thiện khối Datapath / Control Path tại đây

endmodule

`default_nettype wire
```

### 2. Khung Module `hysteresis_comp` (`hysteresis_comp.v`)

```verilog
`timescale 1ns/1ps
`default_nettype none

module hysteresis_comp (
    input  wire        i_clk,
    input  wire        i_rst_n,
    input  wire [11:0] i_val,       // Gia tri du lieu analog can so sanh
    input  wire [11:0] i_high_th,   // Nguong cao bat canh bao (Turn-ON Threshold)
    input  wire [11:0] i_low_th,    // Nguong thap tat canh bao (Turn-OFF Threshold)
    output reg         o_alarm      // Co canh bao (1: Canh bao, 0: Binh thuong)
);

    // Người học hoàn thiện khối Datapath / Control Path tại đây

endmodule

`default_nettype wire
```

### 3. Khung Module `moving_avg_4` (`moving_avg_4.v`)

```verilog
`timescale 1ns/1ps
`default_nettype none

module moving_avg_4 (
    input  wire        i_clk,
    input  wire        i_rst_n,
    input  wire        i_valid,         // Xung bao co mau du lieu ADC moi
    input  wire [11:0] i_data,          // Mau du lieu 12-bit hien tai x[n]
    output reg  [11:0] o_filtered,      // Du lieu sau khi loc 12-bit y[n]
    output reg         o_valid          // Xung bao du lieu loc hop le
);

    // Người học hoàn thiện khối Datapath / Control Path tại đây

endmodule

`default_nettype wire
```

### 4. Khung Module `spi_master` (`spi_master.v`)

```verilog
`timescale 1ns/1ps
`default_nettype none

module spi_master #(
    parameter integer N_BITS   = 24, // Do rong khung truyen (24-bit cho TLA2518)
    parameter integer SCLK_DIV = 10  // Nua chu ky SCLK = 10 chu ky clock (f_sclk = 2.5 MHz o 50 MHz)
)(
    input  wire              i_clk,
    input  wire              i_rst_n,
    input  wire              i_start,       // Xung yeu cau truyen/nhan khung
    input  wire [N_BITS-1:0] i_tx_data,     // Du lieu truyen ra MOSI (MSB first)
    output reg  [N_BITS-1:0] o_rx_data,     // Du lieu nhan ve tu MISO
    output wire              o_busy,        // Bao SPI Master dang ban
    output reg               o_done,        // Xung bao hoan tat khung truyen
    // Giao dien duong truyen vat ly SPI
    output reg               o_sclk,        // Xung nhip SPI (Idle = 0)
    output reg               o_cs_n,        // Chon chip (Active-Low)
    output reg               o_mosi,        // Du lieu phat sang Slave
    input  wire              i_miso         // Du lieu nhan tu Slave
);

    // Người học hoàn thiện khối Datapath / Control Path tại đây

endmodule

`default_nettype wire
```

### 5. Khung Module `top_lab08` (`top_lab08.v`)

```verilog
`timescale 1ns/1ps
`default_nettype none

module top_lab08 (
    input  wire        CLOCK_50,
    input  wire [3:0]  KEY,
    input  wire [9:0]  SW,
    output wire [9:0]  LEDR,
    // Giao dien SPI ket noi chip ADC TLA2518 tren DE25
    output wire        ADC_SCLK,
    output wire        ADC_CS_N,
    output wire        ADC_MOSI,
    input  wire        ADC_MISO
);

    // Người học hoàn thiện khối Datapath / Control Path tại đây

endmodule

`default_nettype wire
```

### Danh mục Tệp Kiểm chứng Cần Hoàn thiện

| STT | Tệp Testbench | Yêu cầu Kiểm chứng Tối thiểu |
| :---: | :--- | :--- |
| 1 | `tb_adc_filter_hysteresis_selfcheck.v` | Biên dịch `vlog -vlog01compat -lint` đạt `0 Errors, 0 Warnings`; tự động kiểm tra các ca biên và báo `ALL PASS`. |
| 2 | `tb_spi_master_selfcheck.v` | Biên dịch `vlog -vlog01compat -lint` đạt `0 Errors, 0 Warnings`; tự động kiểm tra các ca biên và báo `ALL PASS`. |
