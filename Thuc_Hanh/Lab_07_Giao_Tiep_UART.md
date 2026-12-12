# Lab 7: Giao tiếp nối tiếp UART (Universal Asynchronous Receiver-Transmitter)

> **Mục tiêu học tập:**
> 1. Hiểu sâu sắc giao thức truyền thông nối tiếp bất đồng bộ UART: định dạng khung truyền chuẩn 8N1 (1 Start bit, 8 Data bits, 1 Stop bit, không Parity).
> 2. Thiết kế bộ phát tốc độ baud (Baud Rate Generator) hỗ trợ linh hoạt các tốc độ chuẩn 9600 bps và 115200 bps từ xung nhịp hệ thống 50 MHz; phân tích và đánh giá sai số tốc độ baud thực tế.
> 3. Thiết kế bộ truyền `uart_tx` chuẩn 3-Always với ngõ ra có thanh ghi chốt (Registered Output) nhằm đảm bảo đường truyền vật lý không xuất hiện xung nhiễu quá độ (Glitch-free).
> 4. Thiết kế bộ thu `uart_rx` áp dụng kỹ thuật lấy mẫu quá mức 16x (16x Oversampling), lấy mẫu tại tâm bit (Mid-bit sampling), kết hợp tầng đồng bộ 2-FF chống hiện tượng siêu ổn định (Metastability) và cơ chế lọc bỏ xung nhiễu giả mạo Start bit.
> 5. Hiện thực chế độ vòng lặp phần cứng (Hardware Loopback) và bộ phân tích lệnh ASCII đơn giản (Command Parser) để điều khiển và giám sát thiết bị ngoại vi trên kit FPGA DE25-Standard qua phần mềm Terminal máy tính.

---

## I. Ma trận IP kế thừa và phát triển

| Tên IP Core | Xuất xứ / Tệp nguồn | Chức năng trong Lab 7 | Tái sử dụng ở các Lab sau |
| :--- | :--- | :--- | :--- |
| `board_io` | Kế thừa từ Lab 1 (`src/lab01/board_io.v`) | Chuẩn hóa cực tính phím bấm `KEY` và công tắc gạt `SW` | Mọi bài Lab trên FPGA |
| `sync2_cdc` | Kế thừa từ Lab 3 (`src/lab03/sync2_cdc.v`) | Đồng bộ hóa đường tín hiệu `i_rx` bất đồng bộ từ bên ngoài | Mọi giao tiếp nối tiếp |
| `baud_gen` | Mới — Ex1 (`src/lab07/baud_gen.v`) | Phát xung nhịp kích hoạt 16x cho cả TX và RX ở 9600 và 115200 bps | Giao tiếp nối tiếp Lab 8, 10 |
| `uart_tx` | Mới — Ex2 (`src/lab07/uart_tx.v`) | Bộ phát UART 8N1 truyền dữ liệu LSB-first với ngõ ra chốt an toàn | Cổng Debug, xuất dữ liệu PC |
| `uart_rx` | Mới — Ex3 (`src/lab07/uart_rx.v`) | Bộ thu UART 16x oversampling bắt tâm bit và kiểm tra lỗi khung | Nhận lệnh điều khiển từ PC |
| `uart_top` | Mới — Ex4 (`src/lab07/uart_top.v`) | Tích hợp hoàn chỉnh khối TX, RX và hỗ trợ chế độ tự động Echo Loopback | Khối truyền thông Capstone |
| `uart_cmd_parser` | Mới — Ex5 (`src/lab07/uart_cmd_parser.v`) | Bộ giải mã lệnh ký tự ASCII điều khiển LED và gửi phản hồi | Giao tiếp điều khiển hệ thống |
| `top_lab07` | Tầng đỉnh (`src/lab07/top_lab07.v`) | Ánh xạ phần cứng kit DE25: nối TX/RX ra GPIO/USB-UART và dàn LEDR | Thực nghiệm kết nối PC thật |

---

## II. Chuẩn bị trước giờ thực hành (Pre-Lab)

Trước khi vào phòng thí nghiệm, người học cần hoàn thành các nội dung tính toán và phân tích sau vào sổ tay:

### 1. Cấu trúc khung truyền UART chuẩn 8N1
Trong giao tiếp UART, hai thiết bị không dùng chung một đường xung nhịp clock (Asynchronous). Do đó, sự đồng bộ phải được tái tạo dựa vào các cạnh chuyển mức logic trong khung truyền:
- **Trạng thái nghỉ (IDLE):** Đường truyền vật lý luôn giữ mức cao (`1`).
- **Start bit (1 bit):** Bắt buộc chuyển từ mức cao xuống mức thấp (`1 -> 0`) để báo hiệu bắt đầu truyền dữ liệu.
- **Data bits (8 bit):** Truyền theo thứ tự từ bit có trọng số thấp nhất đến cao nhất (LSB-first, từ `D0` đến `D7`).
- **Stop bit (1 bit):** Bắt buộc chuyển về mức cao (`1`) để kết thúc khung và đưa đường truyền trở về trạng thái nghỉ chuẩn bị cho ký tự tiếp theo.

```
       IDLE  | Start |  D0  |  D1  |  D2  |  D3  |  D4  |  D5  |  D6  |  D7  | Stop | IDLE
  TX/RX _____|       |______|______|______|______|______|______|______|______|______|______
   = 1       \_______/                                                       /
              Bit = 0               8-bit Data (LSB First)                    Bit = 1
```

### 2. Tính toán hệ số chia tốc độ Baud và sai số cho phép
Để bộ thu có thể lấy mẫu chính xác nhiều lần trên mỗi bit, bộ tạo tốc độ baud phát xung nhịp kích hoạt ở tần số gấp 16 lần tốc độ baud ($f_{\text{tick}} = 16 \times \text{Baud}$).
Với xung nhịp hệ thống $f_{\text{clk}} = 50\text{ MHz}$, hệ số chia bộ đếm $N$ được tính theo công thức:

$$
N = \text{round}\left(\frac{f_{\text{clk}}}{16 \times \text{Baud}}\right)
$$

1. **Ở tốc độ 115200 bps:**

$$
N_{115200} = \text{round}\left(\frac{50,000,000}{16 \times 115,200}\right) = \text{round}(27.1267) = 27
$$

   Tốc độ baud thực tế:

$$
\text{Baud}_{\text{actual}} = \frac{50,000,000}{16 \times 27} \approx 115,740.7\text{ bps}
$$

   Sai số tương đối:

$$
\text{Error} = \frac{115,740.7 - 115,200}{115,200} \times 100\% \approx +0.47\%
$$

2. **Ở tốc độ 9600 bps:**

$$
N_{9600} = \text{round}\left(\frac{50,000,000}{16 \times 9,600}\right) = \text{round}(325.52) = 326
$$

   Tốc độ baud thực tế:

$$
\text{Baud}_{\text{actual}} = \frac{50,000,000}{16 \times 326} \approx 9,585.88\text{ bps}
$$

   Sai số tương đối:

$$
\text{Error} = \frac{9,585.88 - 9,600}{9,600} \times 100\% \approx -0.15\%
$$

Cả hai mức sai số ($+0.47\%$ và $-0.15\%$) đều nằm sâu bên trong ngưỡng an toàn cho phép của chuẩn UART quốc tế ($\pm 2.5\% \sim \pm 5\%$), đảm bảo truyền nhận ổn định mà không lo lệch pha tích lũy.

### 3. Nguyên lý lấy mẫu quá mức 16x (16x Oversampling) và Lọc nhiễu Start bit
Vì không có xung clock đồng hành, bộ thu UART phải tự tìm thời điểm lấy mẫu an toàn nhất:
- Mỗi chu kỳ 1 bit được chia nhỏ thành 16 nhịp tick con (từ tick 0 đến tick 15).
- **Vị trí lấy mẫu lý tưởng nhất (Tâm bit — Mid-bit):** Nằm tại điểm giữa của bit (tick thứ 7 đối với Start bit, và tick thứ 15 đối với các bit dữ liệu nối tiếp nhau). Tại điểm này, tín hiệu điện áp đã hoàn toàn ổn định, tránh xa các vùng chuyển tiếp sườn lên/sườn xuống dễ bị méo do điện dung ký sinh trên đường truyền.
- **Cơ chế lọc xung nhiễu giả (Glitch Filtering):** Khi phát hiện sườn xuống trên dây RX ở trạng thái nghỉ, bộ thu chưa vội kết luận là Start bit thật mà bắt đầu đếm 7 nhịp tick. Đến tick thứ 7, bộ thu kiểm tra lại dây RX:
  - Nếu RX vẫn bằng 0 → Khẳng định Start bit thật, chuyển sang nhận dữ liệu.
  - Nếu RX đã nhảy về 1 → Đây chỉ là một xung nhiễu thoáng qua, bộ thu lập tức hủy bỏ và quay lại trạng thái nghỉ.


### Kiến trúc Hệ thống: Sơ đồ Chân Top I/O, Phân tách Datapath – FSM cho Giao tiếp UART

#### 1. Sơ đồ Khối Chân Top I/O và Phân tách Datapath – Control Path (`top_lab07` / `uart_top`)

```mermaid
%%{init: {"flowchart": {"minNodeWidth": 240}} }%%
flowchart LR
    subgraph IN_DE25 ["Chân Ngõ vào Kit DE25-Standard và Cáp USB-TTL"]
        P_CLK["CLOCK_50 - Xung nhịp 50 MHz"]
        P_KEY["KEY[0] - Reset hệ thống (Active-Low)"]
        P_SW["SW[0]: Baud 9600/115200 - SW[1]: Parser/Loopback"]
        P_RX["GPIO[1] (FPGA RX) - Nối chân TXD USB-TTL 3.3V"]
    end

    subgraph TOP_L7 ["Module top_lab07 (Hệ thống Giao tiếp UART 8N1)"]
        BIO["Tầng bọc board_io và sync2_cdc cho đường RX"]
        BG["baud_gen - Tạo xung lấy mẫu o_tick_16x"]
        subgraph CP_L7 ["Control Path (FSM Truyền, Nhận và Giải mã)"]
            FSM_RX["FSM uart_rx - 4 trạng thái lấy mẫu trung tâm 16x"]
            FSM_TX["FSM uart_tx - 4 trạng thái đóng khung 8N1"]
            CMD["uart_cmd_parser - Giải mã lệnh ASCII điều khiển"]
        end
        subgraph DP_L7 ["Datapath (Thanh ghi dịch và Bộ đếm bit)"]
            DP_RX["Thanh ghi dịch nhận r_rx_shift[7:0] và cờ lỗi khung"]
            DP_TX["Thanh ghi dịch phát r_tx_shift[7:0] và bộ đếm bit"]
        end
        BG -->|o_tick_16x| FSM_RX
        BG -->|o_tick_16x| FSM_TX
        FSM_RX -->|Điều khiển dịch và đếm bit| DP_RX
        DP_RX -->|Cờ đủ 8 bit và lỗi khung| FSM_RX
        FSM_TX -->|Điều khiển dịch và nạp byte| DP_TX
        DP_TX -->|Cờ truyền xong 8 bit| FSM_TX
        DP_RX -->|o_rx_data, o_rx_valid| CMD
        CMD -->|o_tx_start, o_tx_data| FSM_TX
    end

    subgraph OUT_DE25 ["Chân Ngõ ra Kit DE25-Standard và PC Terminal"]
        P_TX["GPIO[0] (FPGA TX) - Nối chân RXD USB-TTL 3.3V"]
        P_LED["LEDR[7:0]: Dữ liệu/LED - LEDR[8]: TX Busy - LEDR[9]: Lỗi khung"]
    end

    P_CLK --> TOP_L7
    P_KEY --> BIO
    P_SW --> BIO
    P_RX --> BIO
    BIO -->|w_rx_sync| DP_RX
    BIO -->|w_sw[0]| BG
    DP_TX -->|o_tx| P_TX
    CMD -->|o_led_ctrl| BIO
    FSM_TX -->|o_tx_busy| BIO
    DP_RX -->|o_rx_err_frame| BIO
    BIO --> P_LED
```

#### 2. Giản đồ Trạng thái FSM Chuẩn UART (`uart_tx` và `uart_rx`)

```mermaid
stateDiagram-v2
    [*] --> IDLE
    IDLE --> START : TX có i_tx_start / RX phát hiện cạnh xuống Start
    START --> DATA : Đủ 16 tick (TX) hoặc kiểm tra giữa bit tại tick 7 (RX)
    DATA --> DATA : Dịch đủ 8 bit LSB trước (mỗi bit 16 tick)
    DATA --> STOP : Đã truyền/nhận xong bit thứ 7
    STOP --> IDLE : Đủ 16 tick bit Stop (RX kiểm tra Stop == 1)
```

| Tín hiệu giao tiếp nội bộ | Chiều truyền | Chức năng bắt tay giữa các khối UART |
| :--- | :---: | :--- |
| `o_tick_16x` | `baud_gen` → `uart_tx`, `uart_rx` | Xung Clock Enable tần số $16 \times \text{Baud}$ để định thời bit chuẩn xác |
| `i_tx_start`, `i_tx_data[7:0]`, `o_tx_busy` | `uart_cmd_parser` ↔ `uart_tx` | Khởi phát truyền 1 byte khi `o_tx_busy == 0` |
| `o_rx_valid`, `o_rx_data[7:0]`, `o_rx_err_frame` | `uart_rx` → `uart_cmd_parser` | Báo đã nhận xong 1 byte hợp lệ hoặc phát hiện sai bit Stop |
---

## III. Hướng dẫn Thực hành Chi tiết Từng Bài tập

```mermaid
%%{init: {"flowchart": {"minNodeWidth": 620} } }%%
flowchart TD
    subgraph Flow ["Tiến trình Thực hiện Lab 7"]
        E1["Ex1: baud_gen.v - Bộ chia tần tốc độ Baud 115200 bps lấy mẫu 16 lần nhịp xung"] --> E2["Ex2: uart_tx.v - Thiết kế bộ truyền dữ liệu nối tiếp UART có máy trạng thái"]
        E2 --> E3["Ex3: uart_rx.v - Bộ nhận dữ liệu UART lấy mẫu trung tâm 3-bit chống nhiễu số"]
        E3 --> E4["Ex4: uart_top.v và top_lab07.v - Kiểm chứng vòng lặp Loopback trên board DE25"]
        E4 --> E5["Ex5: uart_cmd_parser.v - Thiết kế bộ giải mã tập lệnh điều khiển qua UART PC"]
    end
```

---
### Bài 7.1. Thiết kế Bộ tạo tốc độ Baud tham số hóa (Ex1)

#### 1. Yêu cầu thiết kế
Thiết kế module `baud_gen` nhận xung nhịp hệ thống `i_clk` 50 MHz và ngõ vào lựa chọn `i_baud_sel`:
- `i_baud_sel = 0`: Tạo xung `o_tick_16x` cho tốc độ 9600 bps.
- `i_baud_sel = 1`: Tạo xung `o_tick_16x` cho tốc độ 115200 bps.
- Tham số hóa hệ số chia `DIV_115200` và `DIV_9600` để có thể ghi đè trong mô phỏng giúp rút ngắn thời gian chạy testbench.

#### 2. Đoạn mã mẫu cốt lõi và Cơ chế phát xung nhịp kích hoạt (Tick Generation)
```verilog
// 1. Bộ dồn kênh chọn giới hạn đếm theo tốc độ baud mong muốn
wire [15:0] w_div_limit;
assign w_div_limit = (i_baud_sel) ? DIV_115200[15:0] : DIV_9600[15:0];

// 2. Bộ đếm tuần hoàn phát xung kích hoạt đúng 1 chu kỳ xung nhịp
always @(posedge i_clk or negedge i_rst_n) begin
    if (!i_rst_n) begin
        r_cnt      <= 16'd0;
        o_tick_16x <= 1'b0;
    end else begin
        if (r_cnt >= w_div_limit - 1'b1) begin
            r_cnt      <= 16'd0;
            o_tick_16x <= 1'b1; // Xung kích hoạt lấy mẫu (1 chu kỳ clock)
        end else begin
            r_cnt      <= r_cnt + 1'b1;
            o_tick_16x <= 1'b0;
        end
    end
end
```

> [!NOTE]
> **Cơ chế phần cứng tổng hợp**
> - **Cấu trúc phần cứng:** Trình tổng hợp ánh xạ biến `r_cnt` thành 16 phần tử Flip-Flop đi kèm một chuỗi cộng dồn (Carry Chain Adder) và một bộ so sánh độ rộng 16-bit.
> - **Nguyên lý Xung kích hoạt (Enable Tick):** Tín hiệu `o_tick_16x` chỉ bật lên mức 1 trong đúng một chu kỳ xung nhịp `i_clk` 50 MHz. Kỹ thuật này giữ cho toàn bộ hệ thống hoạt động hoàn toàn trên **một miền xung nhịp duy nhất** (Single Clock Domain), ngăn chặn triệt để xung trôi lệch (Clock Skew) vốn xảy ra nếu tạo xung vuông chia tần thông thường.

*Mã nguồn tham chiếu hoàn chỉnh:* `src/lab07/baud_gen.v`

**Nhiệm vụ của người học:**
1. Tính toán giá trị tham số `DIV_BAUD` nếu muốn hỗ trợ tốc độ 38400 bps từ xung nhịp 50 MHz.
2. Kiểm tra xem bộ đếm 16-bit `r_cnt` có đủ sức đếm cho tốc độ chậm 300 bps hay không.

---

### Bài 7.2. Thiết kế Bộ phát UART_TX với Ngõ ra chốt chống Glitch (Ex2)

#### 1. Yêu cầu thiết kế
Thiết kế module `uart_tx` nhận byte dữ liệu `i_tx_data [7:0]` và xung kích hoạt `i_tx_start`:
- Khung truyền 8N1: 1 Start bit (`0`), 8 Data bits (LSB-first), 1 Stop bit (`1`).
- Mỗi bit dữ liệu được duy trì chính xác trong 16 nhịp tick của tín hiệu `i_tick_16x`.
- Đường truyền nối tiếp vật lý `o_tx` phải được chốt qua Flip-Flop nhằm chặn xung nhiễu tổ hợp giữa các cạnh clock (Registered Output).

#### 2. Đoạn mã mẫu cốt lõi và Kỹ thuật Registered Output
```verilog
// 1. Quản lý trạng thái và đếm 16 nhịp tick cho mỗi bit
always @(posedge i_clk or negedge i_rst_n) begin
    if (!i_rst_n) begin
        r_state_curr <= TX_IDLE; r_tick_cnt <= 4'd0; r_bit_idx <= 3'd0;
        o_tx <= 1'b1;            o_tx_done  <= 1'b0;
    end else begin
        o_tx_done <= 1'b0;
        if (r_state_curr == TX_IDLE) begin
            if (i_tx_start) begin
                r_data_buf   <= i_tx_data;
                r_tick_cnt   <= 4'd0;
                r_bit_idx    <= 3'd0;
                r_state_curr <= TX_START;
            end
        end else if (i_tick_16x) begin
            if (r_tick_cnt == 4'd15) begin
                r_tick_cnt <= 4'd0;
                case (r_state_curr)
                    TX_START: begin r_state_curr <= TX_DATA; r_bit_idx <= 3'd0; end
                    TX_DATA:  begin
                        if (r_bit_idx == 3'd7) r_state_curr <= TX_STOP;
                        else                   r_bit_idx    <= r_bit_idx + 1'b1;
                    end
                    TX_STOP:  begin r_state_curr <= TX_IDLE; o_tx_done <= 1'b1; end
                endcase
            end else begin
                r_tick_cnt <= r_tick_cnt + 1'b1;
            end
        end
        o_tx <= w_tx_next; // Chốt ngõ ra vật lý qua Flip-Flop
    end
end

// 2. Khối tổ hợp xác định bit tiếp theo
always @(*) begin
    case (r_state_curr)
        TX_IDLE:  w_tx_next = 1'b1;
        TX_START: w_tx_next = 1'b0;
        TX_DATA:  w_tx_next = r_data_buf[r_bit_idx];
        TX_STOP:  w_tx_next = 1'b1;
        default:  w_tx_next = 1'b1;
    endcase
end
```

> [!NOTE]
> **Cơ chế phần cứng tổng hợp**
> - **Registered Output:** Tín hiệu `o_tx` lấy từ đầu ra của một Flip-Flop được cập nhật ở mỗi sườn clock. Mọi xung nhiễu quá độ sinh ra từ khối MUX `w_tx_next` khi các bit `r_bit_idx` chuyển trạng thái đều bị lọc sạch hoàn toàn trước khi đưa ra chân cắm vật lý trên board mạch.
> - **Tín hiệu bận `o_tx_busy`:** Được gán trực tiếp bằng biểu thức tổ hợp `assign o_tx_busy = (r_state_curr != TX_IDLE);`, giúp hệ thống phát hiện ngay lập tức trạng thái bận mà không trễ một chu kỳ xung nhịp nào.

*Mã nguồn tham chiếu hoàn chỉnh:* `src/lab07/uart_tx.v`

**Nhiệm vụ của người học:**
1. Phân tích tại sao đường truyền nối tiếp UART luôn giữ mức cao `1` khi ở trạng thái nghỉ `TX_IDLE`.
2. Trả lời điều gì sẽ xảy ra nếu module nhận yêu cầu `i_tx_start` trong lúc cờ `o_tx_busy` vẫn đang ở mức cao.

---

### Bài 7.3. Thiết kế Bộ thu UART_RX với 16x Oversampling và Lọc nhiễu (Ex3)

#### 1. Yêu cầu thiết kế
Thiết kế module `uart_rx` tiếp nhận tín hiệu nối tiếp bất đồng bộ `i_rx`:
- Tích hợp tầng đồng bộ 2-FF (`sync2_cdc`) để loại bỏ hiện tượng siêu ổn định (Metastability).
- Thực hiện cơ chế lọc nhiễu Start bit tại tâm bit (Tick thứ 7).
- Lấy mẫu 8 bit dữ liệu tại tâm bit (Tick thứ 15) và dịch vào thanh ghi nối tiếp theo thứ tự LSB-first.
- Kiểm tra Stop bit: Nếu đạt mức 1 thì xuất dữ liệu `o_rx_data` và phát xung `o_rx_valid`; nếu phát hiện mức 0 thì kích hoạt cờ lỗi khung `o_rx_err_frame`.

#### 2. Đoạn mã mẫu cốt lõi và Kỹ thuật bắt tâm bit (Mid-Bit Sampling)
```verilog
case (r_state)
    RX_IDLE: begin
        if (!w_rx_sync) begin
            r_state    <= RX_START;
            r_tick_cnt <= 4'd0;
        end
    end

    // 1. Kiểm tra lại mức 0 tại tick thứ 7 (Tâm của Start bit)
    RX_START: begin
        if (i_tick_16x) begin
            if (r_tick_cnt == 4'd7) begin
                if (!w_rx_sync) begin
                    r_tick_cnt <= 4'd0;
                    r_bit_idx  <= 3'd0;
                    r_state    <= RX_DATA;
                end else begin
                    r_state <= RX_IDLE; // Nhiễu gai thoáng qua (Glitch Rejection)
                end
            end else begin
                r_tick_cnt <= r_tick_cnt + 1'b1;
            end
        end
    end

    // 2. Lấy mẫu tại tâm các bit dữ liệu (Tick thứ 15) và dịch phải
    RX_DATA: begin
        if (i_tick_16x) begin
            if (r_tick_cnt == 4'd15) begin
                r_tick_cnt <= 4'd0;
                r_data_buf <= {w_rx_sync, r_data_buf[7:1]}; // Dịch phải: LSB nhận trước
                if (r_bit_idx == 3'd7) r_state <= RX_STOP;
                else                   r_bit_idx <= r_bit_idx + 1'b1;
            end else begin
                r_tick_cnt <= r_tick_cnt + 1'b1;
            end
        end
    end
endcase
```

> [!NOTE]
> **Bản chất định thời của 16x Oversampling**
> - **Điểm giữa Start bit:** Từ khi phát hiện sườn âm của Start bit đến tâm bit cần đúng $\frac{16}{2} = 8$ nhịp tick (đếm từ tick 0 đến tick 7). Nếu tại thời điểm này `w_rx_sync` đã nhảy về 1, đó là xung gai nhiễu điện từ, FSM hủy bỏ và quay lại `RX_IDLE`.
> - **Điểm giữa các Data bit:** Từ tâm bit này đến tâm bit kế tiếp là đúng 16 nhịp tick (đếm từ tick 0 đến tick 15). Việc dịch bit `{w_rx_sync, r_data_buf[7:1]}` tự động đẩy các bit nhận trước dần về phía trọng số thấp, tạo thành byte hoàn chỉnh tại vị trí `D7`.

*Mã nguồn tham chiếu hoàn chỉnh:* `src/lab07/uart_rx.v`

**Nhiệm vụ của người học:**
1. Vẽ giản đồ thời gian minh họa các điểm lấy mẫu của bộ thu UART tương ứng với byte dữ liệu `8'h55`.
2. Phân tích nguyên nhân tại sao lỗi khung truyền (`o_rx_err_frame`) lại xuất hiện khi hai thiết bị giao tiếp cấu hình sai lệch tốc độ baud quá lớn.

---

### Bài 7.4. Ghép nối Hệ thống UART và Chế độ Vòng lặp Loopback (Ex4)

#### 1. Yêu cầu thiết kế
Thiết kế module `uart_top` ghép nối ba khối `baud_gen`, `uart_tx` và `uart_rx`:
- Tích hợp công tắc lựa chọn chế độ `i_loopback_en`.
- Khi `i_loopback_en = 1`: Mạch hoạt động như một thiết bị phản hồi tiếng vọng (Echo Server) tự động, byte vừa nhận từ RX lập tức được nối thẳng vào TX để gửi ngược lại máy tính.
- Khi `i_loopback_en = 0`: Các đường truyền phát và tiếp nhận được đưa ra giao diện mở rộng cho các hệ thống vi xử lý hoặc bộ phân tích lệnh điều khiển.

#### 2. Đoạn mã mẫu cốt lõi và Bộ dồn kênh chế độ Echo
```verilog
// Bộ dồn kênh điều khiển đường truyền phát TX
assign w_tx_start_mux = (i_loopback_en) ? o_rx_valid : i_tx_start;
assign w_tx_data_mux  = (i_loopback_en) ? o_rx_data  : i_tx_data;

// Khởi tạo khối UART_TX nhận dữ liệu từ MUX
uart_tx u_tx (
    .i_clk      (i_clk),
    .i_rst_n    (i_rst_n),
    .i_tick_16x (w_tick_16x),
    .i_tx_start (w_tx_start_mux),
    .i_tx_data  (w_tx_data_mux),
    .o_tx       (o_tx),
    .o_tx_busy  (o_tx_busy),
    .o_tx_done  (o_tx_done)
);
```

> [!NOTE]
> **Cơ chế phần cứng tổng hợp**
> - Khối MUX tổ hợp 2:1 chọn luồng tín hiệu cho TX dựa trên công tắc cấu hình. Khi có xung `o_rx_valid` (kéo dài đúng một chu kỳ xung nhịp), TX bắt được cạnh xung này và nạp byte `o_rx_data` vào bộ đệm phát ngay lập tức.
> - Kỹ thuật Loopback phần cứng là phương pháp kiểm chứng kinh điển trong công nghiệp để kiểm tra toàn vẹn đường truyền vật lý (Physical Layer Integrity) mà không phụ thuộc vào phần mềm máy tính.

*Mã nguồn tham chiếu hoàn chỉnh:* `src/lab07/uart_top.v`

**Nhiệm vụ của người học:**
1. Phân tích hiện tượng mất dữ liệu (Overrun) xảy ra khi máy tính gửi một gói dữ liệu gồm nhiều ký tự liên tục mà tốc độ truyền nhận ở chế độ Loopback không có hàng đợi FIFO đệm.

---

### Bài 7.5. Bộ phân tích lệnh ASCII điều khiển phần cứng FPGA (Ex5)

#### 1. Yêu cầu thiết kế
Thiết kế module `uart_cmd_parser` giải mã dòng ký tự ASCII nhận được từ UART RX để điều khiển dàn đèn LED và gửi chuỗi ký tự phản hồi về máy tính:
- Ký tự `'1'` (mã ASCII `8'h31`): Bật sáng toàn bộ dàn đèn LED (`o_led_ctrl = 8'hFF`), gửi phản hồi ký tự `'O'` (OK).
- Ký tự `'0'` (mã ASCII `8'h30`): Tắt toàn bộ dàn đèn LED (`o_led_ctrl = 8'h00`), gửi phản hồi ký tự `'O'` (OK).
- Ký tự `'P'` (mã ASCII `8'h50`): Lệnh Ping, gửi phản hồi ký tự `'P'` (Pong).
- Ký tự `'?'` (mã ASCII `8'h3F`): Truy vấn trạng thái, phản hồi ký tự `'1'` nếu LED đang sáng hoặc `'0'` nếu LED đang tắt.
- Ký tự không hợp lệ: Gửi phản hồi ký tự `'E'` (Error).

#### 2. Đoạn mã mẫu cốt lõi và Logic giải mã ký tự ASCII
```verilog
always @(posedge i_clk or negedge i_rst_n) begin
    if (!i_rst_n) begin
        o_tx_start <= 1'b0; o_tx_data <= 8'h00; o_led_ctrl <= 8'h00;
    end else begin
        o_tx_start <= 1'b0; // Xung kích phát chỉ duy trì đúng 1 chu kỳ clock

        if (i_rx_valid && !i_tx_busy) begin
            case (i_rx_data)
                8'h31: begin // Lệnh '1': Bật LED
                    o_led_ctrl <= 8'hFF;
                    o_tx_data  <= 8'h4F; // Ký tự 'O' (OK)
                    o_tx_start <= 1'b1;
                end
                8'h30: begin // Lệnh '0': Tắt LED
                    o_led_ctrl <= 8'h00;
                    o_tx_data  <= 8'h4F; // Ký tự 'O' (OK)
                    o_tx_start <= 1'b1;
                end
                8'h3F: begin // Lệnh '?': Truy vấn trạng thái LED
                    o_tx_data  <= (o_led_ctrl[0]) ? 8'h31 : 8'h30; // '1' hoặc '0'
                    o_tx_start <= 1'b1;
                end
                default: begin // Ký tự không hợp lệ
                    o_tx_data  <= 8'h45; // Ký tự 'E' (Error)
                    o_tx_start <= 1'b1;
                end
            endcase
        end
    end
end
```

> [!NOTE]
> **Cơ chế phần cứng tổng hợp**
> Bảng tra `case (i_rx_data)` được tổng hợp thành cấu trúc cây giải mã tổ hợp điều khiển ngõ vào dữ liệu của các Flip-Flop `o_led_ctrl` và `o_tx_data`. Điều kiện kiểm tra `!i_tx_busy` bảo vệ hệ thống không ghi đè dữ liệu lên UART TX khi đang bận truyền phản hồi trước đó.

*Mã nguồn tham chiếu hoàn chỉnh:* `src/lab07/uart_cmd_parser.v`

**Nhiệm vụ của người học:**
1. Mở rộng thêm lệnh `'F'` (Flash) để kích hoạt hiệu ứng nhấp nháy đèn LED tự động với tần số 2 Hz.

---

### Bài 7.6. Tích hợp tầng đỉnh và kết nối phần cứng thực tế trên kit DE25-Standard

#### 1. Yêu cầu thiết kế và kiến trúc tầng đỉnh
Module tầng đỉnh `top_lab07` tích hợp toàn bộ các IP đã xây dựng:
- Khối `board_io` tiếp nhận nút nhấn `KEY[0]` (Reset hệ thống) và công tắc cấu hình chế độ `SW[0]` (`SW[0]=0`: chế độ giải mã lệnh ASCII; `SW[0]=1`: chế độ Echo Loopback), đồng thời chuẩn hóa cực tính điều khiển dàn đèn `LEDR[9:0]`.
- Khối `uart_top` đảm nhiệm phát xung nhịp Baud 115200 bps, thu nhận và truyền chuỗi UART 8N1.
- Khối `uart_cmd_parser` giải mã lệnh từ máy tính PC và điều khiển dàn đèn LED.

#### 2. Đặc thù kết nối vật lý UART trên kit DE25-Standard
> [!IMPORTANT]
> **Đặc thù kết nối phần cứng UART trên kit DE25-Standard**
> - Cổng USB Type-C (UART) onboard của board DE25-Standard được kết nối cứng trực tiếp tới phân hệ vi xử lý **HPS (Hard Processor System - ARM Cortex Processor)**, không nối trực tiếp tới tài nguyên logic fabric của FPGA Agilex 5.
> - Do đó, để truyền nhận tín hiệu UART giữa mạch logic FPGA và phần mềm Terminal trên máy tính (như PuTTY, Tera Term), hệ thống sử dụng đầu cắm mở rộng **40-pin GPIO Header** trên board DE25 kết nối với module ngoài **USB-to-TTL UART 3.3V** (ví dụ module chip CP2102, FT232R hoặc CH340):
>   - **FPGA TX (`GPIO[0]`):** Nối tới chân `RXD` của module USB-TTL.
>   - **FPGA RX (`GPIO[1]`):** Nối tới chân `TXD` của module USB-TTL.
>   - **Điểm mass chung (GND):** Nối chân `GND` của GPIO Header tới chân `GND` của module USB-TTL.
> - Cấu hình phần mềm Serial Terminal trên máy tính: Baud rate = 115200, Data bits = 8, Parity = None, Stop bits = 1, Flow Control = None.

*Mã nguồn tham chiếu hoàn chỉnh:* `src/lab07/top_lab07.v`

---

## IV. Tự động hóa kiểm chứng bằng ModelSim (Verification)

Mã nguồn kiểm thử tự động Self-Checking được đóng gói tại thư mục `PRACTICE/src/lab07/`. Người học thực hiện biên dịch nghiêm ngặt và kiểm thử bằng tập lệnh:

```powershell
cd "01 - Projects\chinh-sua-giao-trinh-verilog\PRACTICE\src\lab07"
vsim -c -do run_lab07.do
```

### Kết quả kiểm thử tự động ghi nhận
1. **Kiểm tra cú pháp linting (`-vlog01compat -lint`):** Đạt chuẩn `Errors: 0, Warnings: 0` trên toàn bộ 8 tệp RTL và Testbench.
2. **Kiểm thử Truyền nhận Loopback (`tb_uart_tx_rx_loopback_selfcheck`):**
   - Đấu nối vòng đường truyền `w_tx_line` vào ngõ nhận RX.
   - Kiểm tra thành công các mẫu byte thử thách (`0x55`, `0xAA`, `0x00`, `0xFF`, `0xA5`) và chuỗi ký tự ASCII `"FPGA"`.
   - Đối chiếu tự động dữ liệu phát và nhận: Khớp 100%, không xảy ra lỗi khung truyền (`ALL PASS`).
3. **Kiểm thử Bộ phân tích lệnh Command Parser (`tb_uart_cmd_parser_selfcheck`):**
   - Khởi tạo mô hình Host PC ảo giao tiếp hai chiều với FPGA DUT.
   - Gửi lệnh `'1'`: Nhận phản hồi `'O'`, LED bật sáng (`8'hFF`).
   - Gửi lệnh `'?'`: Nhận phản hồi `'1'`.
   - Gửi lệnh `'0'`: Nhận phản hồi `'O'`, LED tắt (`8'h00`).
   - Gửi lệnh `'?'`: Nhận phản hồi `'0'`.
   - Gửi lệnh `'P'`: Nhận phản hồi `'P'`.
   - Kết luận: `ALL PASS`.

---

## V. Báo cáo sau giờ thực hành (Post-Lab)

Người học hoàn thiện báo cáo phân tích theo các đề mục bắt buộc:
1. **Phân tích dạng sóng thời gian trên ModelSim:**
   - Chụp dạng sóng mô phỏng của tín hiệu `w_rx_sync`, `r_tick_cnt` và `r_data_buf` khi nhận byte `8'h55`.
   - Đánh dấu rõ vị trí lấy mẫu tại tâm các bit dữ liệu.
2. **Thực nghiệm kết nối máy tính trên kit DE25-Standard:**
   - Mở phần mềm Tera Term hoặc PuTTY trên máy tính, cấu hình cổng COM, Baud 115200, 8 Data bits, 1 Stop bit, No Parity, No Flow Control.
   - Bật công tắc `SW[1] = 1` (chế độ Loopback): Gõ ký tự bất kỳ trên bàn phím và xác nhận ký tự xuất hiện lại trên màn hình terminal.
   - Gạt công tắc `SW[1] = 0` (chế độ Command Parser): Gõ `'1'`, quan sát dàn LEDR bật sáng và chữ `'O'` hiện lên terminal; gõ `'0'`, quan sát LEDR tắt và chữ `'O'` hiện lên.

---

## VI. Tiêu chí đánh giá kết quả (Rubric 5 mức)

| Tiêu chí | Trọng số | Mức Đạt (100%) | Mức Khá (80%) | Cần cải thiện (<60%) |
| :--- | :---: | :--- | :--- | :--- |
| **1. Chuẩn bị Pre-Lab** | 20% | Tính chính xác hệ số chia Baud 9600 và 115200; phân tích sai số; vẽ đúng sơ đồ FSM của TX và RX. | Tính đúng hệ số chia nhưng chưa phân tích sai số tương đối. | Không chuẩn bị trước sơ đồ FSM hoặc tính sai số chia. |
| **2. Cấu trúc mã nguồn RTL** | 25% | Có tầng đồng bộ 2-FF chống CDC metastability; TX chốt ngõ ra qua FF; RX lấy mẫu tâm bit và lọc nhiễu Start bit; linting 0 cảnh báo. | Mạch truyền nhận được nhưng thiếu tầng đồng bộ 2-FF cho dây RX. | Tạo Latch ngoài ý muốn hoặc mã nguồn vi phạm quy chuẩn thiết kế. |
| **3. Mô phỏng Self-Checking** | 25% | Testbench tự động so sánh dữ liệu vòng lặp Loopback và kiểm tra phản hồi của Command Parser, báo ALL PASS. | Mô phỏng đúng nhưng kiểm tra dạng sóng bằng mắt, chưa có task tự động đối chiếu. | Mô phỏng phát hiện byte nhận bị sai lệch hoặc lỗi khung truyền. |
| **4. Triển khai FPGA DE25** | 15% | Giao tiếp thành công với phần mềm Terminal trên PC ở tốc độ 115200 baud; phản hồi mượt mà lệnh điều khiển LED. | Kết nối được nhưng đôi lúc nhận sai ký tự do chưa cấu hình đúng Baud. | Không truyền nhận được dữ liệu với PC hoặc gán sai chân UART. |
| **5. Báo cáo & Phân tích chuyên sâu** | 15% | Báo cáo phân tích sâu sắc cơ chế lấy mẫu 16x oversampling, đính kèm ảnh dạng sóng và ảnh chụp màn hình Terminal. | Báo cáo đầy đủ nhưng phần giải thích cơ chế lọc nhiễu còn sơ lược. | Báo cáo sơ sài, thiếu ảnh chứng minh thực nghiệm. |

---

## VII. Phụ lục: Khung Giao tiếp Module Khởi tạo (Starter Templates)

> [!NOTE]
> **Quy định Sử dụng Khung Giao tiếp (Starter Skeleton):**
> Phụ lục này chỉ cung cấp **khai báo tên module, tham số (`parameter`) và danh sách cổng giao tiếp (`input`/`output`)** nhằm giúp người học đồng bộ chuẩn tên tín hiệu với Dự án mẫu (*Golden Project Template*) trên kit DE25-Standard và kịch bản kiểm chứng của giảng viên.
> Người học tự xây dựng toàn bộ logic Datapath, Control Path (FSM) và Testbench dựa trên bản phân tích Pre-lab.

### 1. Khung Module `baud_gen` (`baud_gen.v`)

```verilog
`timescale 1ns/1ps
`default_nettype none

module baud_gen #(
    parameter integer DIV_115200 = 27,
    parameter integer DIV_9600   = 326
)(
    input  wire i_clk,
    input  wire i_rst_n,
    input  wire i_baud_sel,     // 0: 9600 baud, 1: 115200 baud
    output reg  o_tick_16x      // Xung kich hoat lay mau 16x (1 chu ky clock)
);

    // Người học hoàn thiện khối Datapath / Control Path tại đây

endmodule

`default_nettype wire
```

### 2. Khung Module `top_lab07` (`top_lab07.v`)

```verilog
`timescale 1ns/1ps
`default_nettype none

module top_lab07 (
    input  wire        CLOCK_50,
    input  wire [3:0]  KEY,
    input  wire [9:0]  SW,
    output wire [9:0]  LEDR,
    inout  wire [35:0] GPIO
);

    // Người học hoàn thiện khối Datapath / Control Path tại đây

endmodule

`default_nettype wire
```

### 3. Khung Module `uart_cmd_parser` (`uart_cmd_parser.v`)

```verilog
`timescale 1ns/1ps
`default_nettype none

module uart_cmd_parser (
    input  wire       i_clk,
    input  wire       i_rst_n,
    // Giao dien tiepNhan tu UART RX
    input  wire [7:0] i_rx_data,
    input  wire       i_rx_valid,
    // Giao dien truyen phan hoi qua UART TX
    output reg        o_tx_start,
    output reg  [7:0] o_tx_data,
    input  wire       i_tx_busy,
    // Tin hieu dieu khien thiet bi ngoai vi
    output reg  [7:0] o_led_ctrl
);

    // Người học hoàn thiện khối Datapath / Control Path tại đây

endmodule

`default_nettype wire
```

### 4. Khung Module `uart_rx` (`uart_rx.v`)

```verilog
`timescale 1ns/1ps
`default_nettype none

module uart_rx (
    input  wire       i_clk,
    input  wire       i_rst_n,
    input  wire       i_tick_16x,       // Xung nhip 16x tu baud_gen
    input  wire       i_rx,             // Duong truyen UART nhan bat dong bo
    output reg  [7:0] o_rx_data,        // Byte du lieu 8-bit nhan duoc
    output reg        o_rx_valid,       // Xung 1 chu ky clock bao du lieu hop le
    output reg        o_rx_err_frame    // Co bao loi khung truyen (Stop bit != 1)
);

    // Người học hoàn thiện khối Datapath / Control Path tại đây

endmodule

`default_nettype wire
```

### 5. Khung Module `uart_top` (`uart_top.v`)

```verilog
`timescale 1ns/1ps
`default_nettype none

module uart_top #(
    parameter integer DIV_115200 = 27,
    parameter integer DIV_9600   = 326
)(
    input  wire       i_clk,
    input  wire       i_rst_n,
    input  wire       i_baud_sel,       // 0: 9600, 1: 115200
    input  wire       i_loopback_en,    // 1: Bat che do tu dong Echo Loopback
    // Duong truyen vat ly
    input  wire       i_rx,
    output wire       o_tx,
    // Giao dien truyen phat ben ngoai (khi loopback_en = 0)
    input  wire       i_tx_start,
    input  wire [7:0] i_tx_data,
    output wire       o_tx_busy,
    output wire       o_tx_done,
    // Giao dien tiep nhan ben ngoai
    output wire [7:0] o_rx_data,
    output wire       o_rx_valid,
    output wire       o_rx_err_frame
);

    // Người học hoàn thiện khối Datapath / Control Path tại đây

endmodule

`default_nettype wire
```

### 6. Khung Module `uart_tx` (`uart_tx.v`)

```verilog
`timescale 1ns/1ps
`default_nettype none

module uart_tx (
    input  wire       i_clk,
    input  wire       i_rst_n,
    input  wire       i_tick_16x,   // Xung nhip baud rate 16x
    input  wire       i_tx_start,   // Xung yeu cau truyen du lieu
    input  wire [7:0] i_tx_data,    // Byte du lieu 8-bit can truyen
    output reg        o_tx,         // Duong truyen UART noi tiep (Mac dinh Idle = 1)
    output wire       o_tx_busy,    // Bao mach phat dang ban
    output reg        o_tx_done     // Xung bao hoan tat truyen 1 byte
);

    // Người học hoàn thiện khối Datapath / Control Path tại đây

endmodule

`default_nettype wire
```

### Danh mục Tệp Kiểm chứng Cần Hoàn thiện

| STT | Tệp Testbench | Yêu cầu Kiểm chứng Tối thiểu |
| :---: | :--- | :--- |
| 1 | `tb_uart_cmd_parser_selfcheck.v` | Biên dịch `vlog -vlog01compat -lint` đạt `0 Errors, 0 Warnings`; tự động kiểm tra các ca biên và báo `ALL PASS`. |
| 2 | `tb_uart_tx_rx_loopback_selfcheck.v` | Biên dịch `vlog -vlog01compat -lint` đạt `0 Errors, 0 Warnings`; tự động kiểm tra các ca biên và báo `ALL PASS`. |
