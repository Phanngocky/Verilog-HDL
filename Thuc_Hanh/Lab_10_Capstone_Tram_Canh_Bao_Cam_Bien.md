# Lab 10: Đồ án Tích hợp Hệ thống Số Hoàn chỉnh – Trạm đo và Cảnh báo Cảm biến Mini (Capstone Project: Integrated RTL System)

> **Mục tiêu học tập:**
> 1. Tích hợp toàn diện các khối IP RTL đã nghiên cứu và phát triển độc lập từ Lab 1 đến Lab 9 thành một hệ thống số hoàn chỉnh mang tính thực tiễn cao: **Trạm đo và Cảnh báo Cảm biến Mini (Mini Monitoring & Alarm Station)**.
> 2. Nắm vững phương pháp thiết kế phân tầng kiến trúc phần cứng (Hierarchical Hardware Architecture), chuẩn hóa các giao diện kết nối giữa các phân hệ: Thu thập dữ liệu, Xử lý số học, Lưu trữ đệm, Điều khiển trung tâm, Truyền thông máy tính và Giao diện người dùng.
> 3. Xây dựng bộ điều khiển trung tâm theo mô hình FSMD (Finite State Machine with Datapath) để điều phối nhịp nhàng các hoạt động thời gian thực: kích hoạt lấy mẫu định kỳ, xử lý lọc nhiễu số, so sánh ngưỡng có độ trễ Hysteresis chống rung chấn cảnh báo, ghi nhật ký vào hàng đợi FIFO và xả dữ liệu lên máy tính qua UART theo yêu cầu.
> 4. Xây dựng môi trường kiểm thử hồi quy tích hợp toàn diện (System-Level Regression Testbench) với mô hình mô phỏng ngoại vi SPI ADC và truyền nhận UART tự kiểm tra (Self-Checking) đạt độ tin cậy tuyệt đối trước khi nạp mạch.
> 5. Hiện thực hóa đồ án trên kit phát triển FPGA DE25-Standard, phân tích báo cáo sử dụng tài nguyên (Logic ALMs, Block RAM M20K, DSP) và phân tích định thời tĩnh STA ($f_{\max}$, Setup/Hold Slack).

---

## I. Ma trận IP kế thừa và tích hợp trong Đồ án Capstone

Capstone Project là đỉnh cao của toàn bộ 10 bài thực hành, hiện thực hóa nguyên tắc **"Mỗi bài Lab tạo ra một hoặc nhiều IP có thể tái sử dụng"** và **"Có sản phẩm xuyên suốt toàn khóa học"**. Dưới đây là bảng phân bổ các khối IP cấu thành hệ thống:

| STT | Tên IP Core | Bài Lab xuất xứ | Vai trò và chức năng trong Hệ thống Capstone | Tệp mã nguồn |
| :---: | :--- | :--- | :--- | :--- |
| **1** | `board_io` | Lab 1 | Chuẩn hóa mức logic công tắc `SW` và phím bấm `KEY` | `src/lab01/board_io.v` |
| **2** | `sync2_cdc` | Lab 3 | Khử hiện tượng siêu ổn định (Metastability) cho nút bấm và UART RX | `src/lab03/sync2_cdc.v` |
| **3** | `debouncer` | Lab 3 | Lọc nhiễu dội tiếp điểm cơ khí cho các phím thao tác người dùng | `src/lab03/debouncer.v` |
| **4** | `edge_detector_2ff` | Lab 3 | Bắt sườn xung đơn nhịp từ phím nhấn kích hoạt lệnh | `src/lab03/edge_detector_2ff.v` |
| **5** | `btn_conditioner` | Lab 3 | Mạch điều hòa hoàn chỉnh nút nhấn tích hợp đồng bộ, lọc dội và bắt sườn | `src/lab03/btn_conditioner.v` |
| **6** | `pwm_gen` | Lab 6 | Điều chế độ rộng xung tạo tần số âm thanh 2 kHz lái còi Buzzer | `src/lab06/pwm_gen.v` |
| **7** | `breathing_led` | Lab 6 | Tạo hiệu ứng đèn nhịp thở cảnh báo nguy hiểm trực quan | `src/lab06/breathing_led.v` |
| **8** | `seg7_decoder` | Lab 6 | Bộ giải mã hiển thị ký tự số và chữ cái ra LED 7 đoạn | `src/lab06/seg7_decoder.v` |
| **9** | `seg7_scan_controller` | Lab 6 | Bộ điều khiển ghép kênh phân chia thời gian TDM lái 4 LED 7 đoạn | `src/lab06/seg7_scan_controller.v` |
| **10**| `baud_gen` | Lab 7 | Bộ tạo xung nhịp 16x cho chuẩn truyền thông UART 115200 bps | `src/lab07/baud_gen.v` |
| **11**| `uart_tx` | Lab 7 | Mạch phát nối tiếp UART 8N1 truyền dữ liệu đo lên máy tính | `src/lab07/uart_tx.v` |
| **12**| `uart_rx` | Lab 7 | Mạch thu nối tiếp UART 8N1 tiếp nhận lệnh điều khiển từ máy tính | `src/lab07/uart_rx.v` |
| **13**| `spi_master` | Lab 8 | Khối chủ động SPI Master truyền nhận khung 24-bit với chip ADC | `src/lab08/spi_master.v` |
| **14**| `adc_tla2518_ctrl` | Lab 8 | Bộ điều khiển giao tiếp chuyên dụng đọc dữ liệu ADC 12-bit TLA2518 | `src/lab08/adc_tla2518_ctrl.v` |
| **15**| `moving_avg_4` | Lab 8 | Bộ lọc trung bình trượt 4 mẫu triệt tiêu xung nhiễu quá độ | `src/lab08/moving_avg_4.v` |
| **16**| `hysteresis_comp` | Lab 8 | Bộ so sánh ngưỡng trễ hai mức chống rung chấn còi cảnh báo | `src/lab08/hysteresis_comp.v` |
| **17**| `sync_fifo` | Lab 9 | Hàng đợi FIFO đồng bộ con trỏ mở rộng MSB lưu trữ đệm mẫu đo | `src/lab09/sync_fifo.v` |
| **18**| `data_acquisition_subsys`| Lab 10 (Mới) | Phân hệ thu thập, lọc số và lưu trữ mẫu đo vào hàng đợi FIFO | `src/lab10/data_acquisition_subsys.v` |
| **19**| `uart_cmd_subsys` | Lab 10 (Mới) | Phân hệ truyền nhận UART tích hợp FSM giải mã tập lệnh ASCII | `src/lab10/uart_cmd_subsys.v` |
| **20**| `system_controller_fsmd` | Lab 10 (Mới) | Bộ điều khiển trung tâm FSMD quản lý toàn bộ chu trình hoạt động | `src/lab10/system_controller_fsmd.v` |
| **21**| `alarm_display_subsys` | Lab 10 (Mới) | Phân hệ điều khiển cảnh báo âm thanh/ánh sáng và quét hiển thị | `src/lab10/alarm_display_subsys.v` |
| **22**| `capstone_top` | Lab 10 (Mới) | Tầng đỉnh kết nối toàn bộ hệ thống trên phần cứng FPGA DE25 | `src/lab10/capstone_top.v` |

---

## II. Chuẩn bị trước giờ thực hành (Pre-Lab)

Trước khi tiến hành ghép nối và kiểm thử trên kit phần cứng, người học cần nghiên cứu kỹ tài liệu thiết kế và trả lời các nội dung kỹ thuật vào sổ tay thực hành:

### 1. Phân tích kiến trúc tổng thể của Hệ thống Capstone

Hệ thống **Trạm đo và Cảnh báo Cảm biến Mini** được cấu trúc thành 4 phân hệ chính hoạt động đồng bộ dưới sự điều phối của Bộ điều khiển trung tâm FSMD:

```mermaid
flowchart TD
    subgraph HW_IN ["Tầng Cảm biến và Điều khiển Ngoại vi"]
        ADC_CHIP["Chip ADC TLA2518 - (Biến trở / Cảm biến NTC)"]
        KEYS["Nút nhấn KEY[3:0] - (Reset, Sample, Dump, Mode)"]
        SWS["Công tắc SW[9:0] - (Ngưỡng SW, Nguồn chọn, Ghi log)"]
        PC_RX["Đường truyền UART RX - (Máy tính gửi tập lệnh ASCII)"]
    end

    subgraph SYSTEM_CORE ["HỆ THỐNG TRẠM ĐO CAPSTONE (RTL TOP)"]
        subgraph SUBSYS1 ["1. Phân hệ Thu thập Dữ liệu (data_acquisition_subsys)"]
            SPI_CTRL["Bộ điều khiển SPI ADC - (adc_tla2518_ctrl)"] -->|Mẫu thô 12-bit| FILTER["Bộ lọc Trung bình trượt - (moving_avg_4)"]
            FILTER -->|Mẫu lọc 8-bit MSB| FIFO_MEM["Hàng đợi FIFO Đồng bộ - (sync_fifo 16 ngăn)"]
        end

        subgraph SUBSYS2 ["2. Phân hệ Truyền thông và Tập lệnh (uart_cmd_subsys)"]
            UART_RX_MOD["Bộ nhận UART RX - (115200 bps)"] --> PARSER["FSM Giải mã Lệnh ASCII - ('S', 'D', 'T', 'C', 'A', '?')"]
            UART_TX_MOD["Bộ phát UART TX - (Ghép kênh MUX phản hồi/Dump)"]
        end

        subgraph SUBSYS3 ["3. Bộ điều khiển Trung tâm FSMD (system_controller_fsmd)"]
            COMP_HYST["Bộ so sánh Ngưỡng trễ - (hysteresis_comp)"]
            FSMD_CTRL["FSMD Điều phối Toàn hệ thống - (IDLE, CHECK, READ, SEND_BYTE)"]
            COMP_HYST --> FSMD_CTRL
        end

        subgraph SUBSYS4 ["4. Phân hệ Cảnh báo và Hiển thị (alarm_display_subsys)"]
            TDM_DISP["Quét 4 LED 7 đoạn TDM - (seg7_scan_controller)"]
            BUZZER_PWM["PWM Điều chế Còi 2 kHz - (pwm_gen)"]
            BREATHE_LED["LED Cảnh báo Nhịp thở - (breathing_led)"]
        end

        %% Kết nối liên phân hệ
        SPI_CTRL ---|Giao tiếp SPI 4 dây| ADC_CHIP
        KEYS -->|Mạch lọc dội btn_conditioner| FSMD_CTRL
        SWS --> FSMD_CTRL

        FILTER -->|Điện áp lọc 12-bit| COMP_HYST
        FILTER -->|Hiển thị số liệu| TDM_DISP
        PARSER -->|Xung lệnh điều khiển| FSMD_CTRL
        PARSER -->|Cài đặt ngưỡng UART| COMP_HYST
        
        FSMD_CTRL -->|Đọc byte từ FIFO| FIFO_MEM
        FIFO_MEM -->|Dữ liệu Dump 8-bit| UART_TX_MOD
        FSMD_CTRL -->|Xung kích hoạt phát TX| UART_TX_MOD
        FSMD_CTRL -->|Kích hoạt cờ Alarm| BUZZER_PWM & BREATHE_LED
    end

    subgraph HW_OUT ["Tầng Cơ cấu Chấp hành và Giám sát"]
        TDM_DISP --> HEX_LEDS["4 LED 7 đoạn HEX[3:0]"]
        BUZZER_PWM --> BUZZER_PIN["Còi Chíp Buzzer"]
        BREATHE_LED --> LEDR_PINS["Dãy đèn LEDR[9:0]"]
        UART_TX_MOD --> PC_TX["Đường truyền UART TX - (Hiển thị Terminal Máy tính)"]
    end
```

### 2. Đặc tả Tập lệnh ASCII điều khiển qua cổng UART

Giao tiếp giữa máy tính cá nhân (Host PC) và hệ thống nhúng FPGA thông qua giao diện truyền thông nối tiếp UART chuẩn 8N1 (8 data bits, không parity, 1 stop bit) ở tốc độ Baud 115200 bps. Bộ phân tích lệnh `uart_cmd_subsys` tiếp nhận và phản hồi theo bảng chuẩn sau:

| Ký tự ASCII | Mã Hex | Ý nghĩa và tác vụ điều khiển của hệ thống | Phản hồi từ FPGA qua UART TX |
| :---: | :---: | :--- | :---: |
| `'?'` | `0x3F` | Truy vấn kiểm tra kênh truyền thông đang sẵn sàng (Ping/Ready) | `'R'` (`0x52` — Ready) |
| `'S'` | `0x53` | Kích hoạt lấy mẫu đo đơn lẻ tức thời (Single Sample Trigger) | `'S'` (`0x53` — Sampled) |
| `'D'` | `0x44` | Yêu cầu xả toàn bộ dữ liệu mẫu trong bộ đệm FIFO lên máy tính (Dump Log) | Chuỗi các byte dữ liệu mẫu → `'C'` |
| `'T'` | `0x54` | Cài đặt giá trị ngưỡng cảnh báo mới: Ký tự `'T'` kèm byte giá trị ngưỡng [7:0] | `'T'` (`0x54` — Threshold Set) |
| `'C'` | `0x43` | Xóa và làm rỗng toàn bộ dữ liệu hàng đợi FIFO (Clear Buffer) | `'C'` (`0x43` — Cleared) |
| `'A'` | `0x41` | Đảo trạng thái cho phép/vô hiệu hóa còi và đèn cảnh báo (Toggle Alarm) | `'1'` (Bật) hoặc `'0'` (Tắt) |
| Khác | -- | Ký tự không nằm trong danh mục tập lệnh điều khiển | `'E'` (`0x45` — Command Error) |

### 3. Nguyên lý Chống rung chấn Cảnh báo bằng Bộ so sánh Ngưỡng trễ Hysteresis

Trong thực tế công nghiệp, điện áp đo từ cảm biến luôn dao động nhẹ quanh giá trị thực do nhiễu môi trường và nhiễu lượng tử hóa ADC. Nếu chỉ so sánh với một ngưỡng đơn duy nhất $V_{\text{th}}$, khi tín hiệu dao động sát ngưỡng, cờ báo động sẽ bật/tắt liên tục hàng trăm lần trong một giây gây hiện tượng rung chấn âm thanh còi chíp (Chattering / False Triggering).

Để loại trừ triệt để hiện tượng này, hệ thống áp dụng kỹ thuật **Hysteresis Window** với hai ngưỡng riêng biệt:
- **Ngưỡng kích hoạt cao** ($V_{\text{high}}$): Còi và đèn cảnh báo chỉ được kích hoạt (Alarm $\leftarrow 1$) khi giá trị điện áp đo sau lọc vượt qua ngưỡng trên:

$$
V_{\text{high}} = V_{\text{th}} + \Delta V_{\text{hyst}}
$$

- **Ngưỡng hủy kích hoạt thấp** ($V_{\text{low}}$): Cảnh báo chỉ được tắt hoàn toàn (Alarm $\leftarrow 0$) khi điện áp đã hạ xuống thấp hơn ngưỡng dưới:

$$
V_{\text{low}} = V_{\text{th}} - \Delta V_{\text{hyst}}
$$

- **Vùng trễ trung gian** ($[V_{\text{low}}, V_{\text{high}}]$): Tín hiệu báo động giữ nguyên trạng thái trước đó, chống hiện tượng bật/tắt liên tục (*chattering*).

Trong thiết kế này, với tín hiệu 12-bit, thiết kế ấn định độ trễ $\Delta V_{\text{hyst}} = 32 \text{ LSB}$ ($\approx 25.8\text{ mV}$ trên dải $3.3\text{ V}$).


### Kiến trúc Chuẩn hóa: Sơ đồ Chân Top I/O, Phân tách FSMD và Giản đồ Trạng thái Trung tâm

#### 1. Sơ đồ Khối Chân Top I/O và Phân tách Datapath – Control Path (`capstone_top`)

```mermaid
%%{init: {"flowchart": {"minNodeWidth": 230}} }%%
flowchart LR
    subgraph IN_DE25 ["Chân Ngõ vào Kit DE25-Standard"]
        P_CLK["i_clk_50m - Xung nhịp 50 MHz"]
        P_KEY["i_key_n[3:0] - Reset, Sample, Dump, Mode (Active-Low)"]
        P_SW["i_sw[9:0] - Ngưỡng SW[7:0], Nguồn SW[8], Kênh/Log SW[9]"]
        P_EXT["i_adc_miso (SPI) và i_uart_rx (UART PC)"]
    end

    subgraph TOP_L10 ["Module capstone_top (Tích hợp Toàn hệ thống FSMD)"]
        subgraph CP_L10 ["Control Path Trung tâm"]
            CTRL["system_controller_fsmd - FSM 7 trạng thái xả FIFO và điều phối"]
            UCMD["uart_cmd_subsys - Giải mã lệnh ASCII (S, D, C, T, A)"]
            UCMD -->|i_cmd_sample, i_cmd_dump, i_cmd_clear, i_threshold_uart| CTRL
        end
        subgraph DP_L10 ["Datapath Đa phân hệ"]
            DACQ["data_acquisition_subsys - ADC SPI + Moving Avg 4 + FIFO"]
            DISP["alarm_display_subsys - Quét 4 LED HEX + Buzzer PWM + LED thở"]
            DACQ -->|i_filtered_data, i_fifo_rdata, i_fifo_empty/full| CTRL
            CTRL -->|o_fifo_rd_en, o_fifo_clear, o_fifo_logging_en| DACQ
            CTRL -->|o_alarm_active, o_display_mode, o_effective_threshold| DISP
            CTRL -->|o_dump_tx_start, o_dump_tx_data| UCMD
        end
    end

    subgraph OUT_DE25 ["Chân Ngõ ra Kit DE25-Standard"]
        P_SPI_O["o_adc_cs_n, o_adc_sclk, o_adc_mosi - Giao tiếp TLA2518"]
        P_UART_O["o_uart_tx - Xuất bản ghi FIFO lên PC Terminal"]
        P_UI["o_hex0..3, o_ledr[9:0] (Active-Low), o_buzzer (PWM)"]
    end

    P_CLK --> TOP_L10
    P_KEY --> CTRL
    P_SW --> CTRL
    P_EXT --> DACQ
    P_EXT --> UCMD
    DACQ --> P_SPI_O
    UCMD --> P_UART_O
    DISP --> P_UI
    CTRL -->|w_fsm_state -> LEDR[9:7]| P_UI
```

#### 2. Giản đồ Trạng thái FSM Điều phối Xả Đệm (`system_controller_fsmd`)

```mermaid
stateDiagram-v2
    [*] --> ST_IDLE
    ST_IDLE --> ST_CHECK_FIFO : Kích hoạt Dump (KEY[2] hoặc lệnh UART 'D')
    ST_CHECK_FIFO --> ST_IDLE : FIFO rỗng (i_fifo_empty == 1)
    ST_CHECK_FIFO --> ST_READ_FIFO : FIFO còn dữ liệu (!i_fifo_empty)
    ST_READ_FIFO --> ST_WAIT_DATA : Bật o_fifo_rd_en (1 chu kỳ)
    ST_WAIT_DATA --> ST_SEND_BYTE : Chốt byte đọc từ RAM đồng bộ
    ST_SEND_BYTE --> ST_WAIT_ACK : Bật o_dump_tx_start nạp sang UART TX
    ST_WAIT_ACK --> ST_WAIT_TX : UART TX xác nhận bận (i_dump_tx_busy == 1)
    ST_WAIT_TX --> ST_CHECK_FIFO : UART TX phát xong (!i_dump_tx_busy)
```

| Nhóm giao diện FSMD | Tín hiệu cốt lõi | Chiều truyền | Chức năng điều phối hệ thống |
| :--- | :--- | :---: | :--- |
| **Điều khiển Thu thập** | `o_fifo_logging_en`, `o_fifo_clear`, `o_fifo_rd_en` | Control → `data_acquisition_subsys` | Bật/tắt ghi mẫu đo tự động, xóa hàng đợi và đọc từng byte khi xả Dump |
| **Phản hồi Dữ liệu** | `i_sample_valid`, `i_filtered_data[11:0]`, `i_fifo_empty`, `i_fifo_full` | `data_acquisition_subsys` → Control | Cung cấp giá trị cảm biến sạch nhiễu để so sánh ngưỡng Hysteresis và báo trạng thái đệm |
| **Truyền thông UART** | `o_dump_tx_start`, `o_dump_tx_data[7:0]`, `i_dump_tx_busy` | Control ↔ `uart_cmd_subsys` | Đẩy lần lượt toàn bộ chuỗi dữ liệu lịch sử trong FIFO lên PC Terminal mà không mất byte |
| **Cảnh báo & Hiển thị** | `o_alarm_active`, `o_display_mode`, `o_effective_threshold[7:0]` | Control → `alarm_display_subsys` | Kích hoạt còi PWM, LED thở cảnh báo và chuyển đổi chế độ hiển thị điện áp / ngưỡng trên `HEX[3:0]` |
---

## III. Hướng dẫn Thực hành Chi tiết Từng Bài tập

```mermaid
%%{init: {"flowchart": {"minNodeWidth": 620} } }%%
flowchart TD
    subgraph Flow ["Tiến trình Thực hiện Lab 10"]
        E1["Ex1: data_acquisition_subsys.v - Phân hệ đọc điện áp ADC và lọc trung bình"] --> E2["Ex2: uart_cmd_subsys.v - Phân hệ truyền thông UART nhận lệnh và xuất chuỗi đo"]
        E2 --> E3["Ex3: alarm_display_subsys.v - Phân hệ cảnh báo còi buzzer và hiển thị 7 đoạn"]
        E3 --> E4["Ex4: system_controller_fsmd.v và capstone_top.v - Bộ điều khiển FSMD trung tâm"]
        E4 --> E5["Ex5: tb_capstone_system_selfcheck.v - Kiểm thử toàn diện hệ thống trạm cảm biến"]
    end
```

---
### Ex1: Thiết kế Phân hệ Thu thập Dữ liệu Cảm biến và Bộ đệm FIFO

#### 1. Yêu cầu thiết kế
Xây dựng module `data_acquisition_subsys.v` thực hiện các chức năng:
- Tích hợp bộ điều khiển `adc_tla2518_ctrl` kết nối giao tiếp SPI ra ngoại vi chip ADC TLA2518 với chu kỳ lấy mẫu định kỳ tham số hóa `SAMPLE_CYCLES`.
- Đưa dữ liệu thô 12-bit qua bộ lọc trung bình trượt 4 mẫu `moving_avg_4` để làm mịn tín hiệu.
- Đưa 8 bit MSB của dữ liệu sau lọc `w_filtered[11:4]` vào hàng đợi đồng bộ `sync_fifo` có độ sâu 16 ngăn khi có tín hiệu cho phép ghi nhật ký `i_logging_en = 1`.
- Hỗ trợ cổng đọc dữ liệu FIFO `i_fifo_rd_en` và các cờ trạng thái `o_fifo_empty`, `o_fifo_full`, `o_fifo_count` để phân hệ điều khiển truy xuất.

#### 2. Mã nguồn RTL Verilog-2001
Tệp thực thi: `src/lab10/data_acquisition_subsys.v`

```verilog
module data_acquisition_subsys #(
    parameter integer SAMPLE_CYCLES = 50_000, // 1 ms o 50 MHz
    parameter integer SCLK_DIV      = 10,     // SCLK = 2.5 MHz
    parameter integer FIFO_DEPTH_W  = 4       // 2^4 = 16 ngan nho
)(
    input  wire                    i_clk,
    input  wire                    i_rst_n,
    input  wire [2:0]              i_channel,
    input  wire                    i_logging_en,
    input  wire                    i_fifo_clear,
    input  wire                    i_fifo_rd_en,
    output wire                    o_spi_cs_n,
    output wire                    o_spi_sclk,
    output wire                    o_spi_mosi,
    input  wire                    i_spi_miso,
    output wire [11:0]             o_raw_data,
    output wire [11:0]             o_filtered_data,
    output wire                    o_sample_valid,
    output wire [7:0]              o_fifo_rdata,
    output wire                    o_fifo_empty,
    output wire                    o_fifo_full,
    output wire [FIFO_DEPTH_W:0]   o_fifo_count
);
    // Tich hop adc_tla2518_ctrl, moving_avg_4 va sync_fifo
    ...
```

---

### Ex2: Thiết kế Phân hệ Truyền thông UART và Bộ phân tích Tập lệnh

#### 1. Yêu cầu thiết kế
Xây dựng module `uart_cmd_subsys.v` thực hiện các chức năng:
- Tạo nhịp Baud chính xác bằng `baud_gen` với hệ số chia `BAUD_DIV = CLK_FREQ / (BAUD_RATE * 16)`.
- Tiếp nhận luồng byte nối tiếp từ `uart_rx` và chuyển cho FSM phân tích lệnh ASCII 3 trạng thái (`PARSER_IDLE`, `PARSER_WAIT_ARG`, `PARSER_RESP`).
- Giải mã và phát sinh các xung điều khiển: `o_cmd_sample`, `o_cmd_dump`, `o_cmd_clear`, thanh ghi giá trị ngưỡng `o_threshold[7:0]` và cờ báo động `o_alarm_en`.
- Tích hợp khối MUX ghép kênh giữa phản hồi lệnh ASCII của parser và kênh truyền dữ liệu xả đệm FIFO từ bộ điều khiển trung tâm (`i_dump_tx_start`, `i_dump_tx_data`).

#### 2. Mã nguồn RTL Verilog-2001
Tệp thực thi: `src/lab10/uart_cmd_subsys.v`

---

### Ex3: Thiết kế Bộ điều khiển Trung tâm FSMD và Datapath Hệ thống

#### 1. Yêu cầu thiết kế
Xây dựng module `system_controller_fsmd.v` đóng vai trò "bộ não" điều phối toàn bộ trạm đo:
- Tích hợp bộ so sánh ngưỡng trễ `hysteresis_comp` nhận dữ liệu đo sau lọc 12-bit và hai ngưỡng $V_{\text{high}}, V_{\text{low}}$ sinh ra từ giá trị ngưỡng 8-bit hiệu lực `o_effective_threshold`.
- Hỗ trợ chọn nguồn ngưỡng: từ công tắc phần cứng `SW[7:0]` (khi `SW[8]=1`) hoặc từ lệnh máy tính UART (khi `SW[8]=0`).
- FSMD điều khiển quá trình xả hàng đợi FIFO ra máy tính qua UART TX gồm chuỗi 6 trạng thái:
  `ST_IDLE` → `ST_CHECK_FIFO` → `ST_READ_FIFO` → `ST_WAIT_DATA` → `ST_SEND_BYTE` → `ST_WAIT_TX`
  Quá trình lặp lại tuần tự cho đến khi toàn bộ các mẫu đo được truyền hết ra cổng nối tiếp và FIFO chuyển sang trạng thái Rỗng (`i_fifo_empty = 1`).

#### 2. Bảng chuyển trạng thái FSMD xả hàng đợi FIFO
| Trạng thái hiện tại | Điều kiện chuyển trạng thái | Hành động Datapath tương ứng | Trạng thái tiếp theo |
| :--- | :--- | :--- | :--- |
| `ST_IDLE` | Có xung kích hoạt `i_btn_dump` hoặc `i_cmd_dump` | Chuẩn bị kiểm tra bộ đệm | `ST_CHECK_FIFO` |
| `ST_CHECK_FIFO` | `i_fifo_empty == 1`<br/>`i_fifo_empty == 0` | Không còn dữ liệu → Kết thúc phiên<br/>Còn mẫu → Kích hoạt `o_fifo_rd_en = 1` | `ST_IDLE`<br/>`ST_READ_FIFO` |
| `ST_READ_FIFO` | Vô điều kiện (1 chu kỳ) | Chốt địa chỉ đọc của FIFO | `ST_WAIT_DATA` |
| `ST_WAIT_DATA` | Vô điều kiện (1 chu kỳ) | Chờ dữ liệu từ BRAM sẵn sàng trên `i_fifo_rdata` | `ST_SEND_BYTE` |
| `ST_SEND_BYTE` | `!i_dump_tx_busy` | Đẩy byte ra UART: `o_dump_tx_start <= 1` | `ST_WAIT_ACK` |
| `ST_WAIT_ACK` | Vô điều kiện (1 chu kỳ) | Chờ mạch phát UART kéo cờ bận `busy = 1` | `ST_WAIT_TX` |
| `ST_WAIT_TX` | `!i_dump_tx_busy` (Đã phát xong byte) | Quay lại kiểm tra phần tử tiếp theo | `ST_CHECK_FIFO` |

Tệp thực thi: `src/lab10/system_controller_fsmd.v`

---

### Ex4: Thiết kế Phân hệ Cảnh báo và Hiển thị Thời gian thực

#### 1. Yêu cầu thiết kế
Xây dựng module `alarm_display_subsys.v` quản lý toàn bộ giao diện phản hồi người dùng:
- Nhận tín hiệu chế độ hiển thị `i_display_mode` (chuyển đổi bằng nút bấm `KEY[3]`):
  - **Chế độ 0 (Đo lường thời gian thực):** 3 LED 7 đoạn thấp hiển thị mã hex 12-bit của điện áp đo được (`hex2, hex1, hex0`), LED cao nhất `hex3` hiển thị chữ `'A'` (Analog).
  - **Chế độ 1 (Giám sát ngưỡng cài đặt):** 2 LED thấp hiển thị giá trị ngưỡng 8-bit (`hex1, hex0`), LED cao nhất `hex3` hiển thị chữ `'C'` (Compare / Threshold).
- Khi có cảnh báo quá ngưỡng (`i_alarm_active == 1`):
  - Kích hoạt module `pwm_gen` phát xung vuông tần số 2 kHz (Duty 50%) ra còi Buzzer.
  - Kích hoạt module `breathing_led` điều chế độ sáng mềm mại tuần hoàn trên đèn LED cảnh báo.
- Khi trạng thái an toàn (`i_alarm_active == 0`): Tắt hoàn toàn còi Buzzer và đèn LED cảnh báo, tiết kiệm năng lượng.

Tệp thực thi: `src/lab10/alarm_display_subsys.v`

---

### Ex5: Tích hợp Tầng đỉnh Hệ thống trên Kit FPGA DE25-Standard và Kiểm chứng Toàn diện

#### 1. Sơ đồ ánh xạ chân I/O trên Kit DE25-Standard
Tầng đỉnh `capstone_top.v` liên kết toàn bộ 4 phân hệ và ánh xạ ra các tài nguyên phần cứng vật lý trên kit:

| Tên cổng trên `capstone_top` | Hướng | Tín hiệu phần cứng DE25 | Mô tả chức năng |
| :--- | :---: | :--- | :--- |
| `i_clk_50m` | Vào | `CLOCK_50` (Chân PIN_AJ10) | Xung nhịp hệ thống 50 MHz |
| `i_key_n[0]` | Vào | Phím nhấn `KEY[0]` | Tín hiệu Reset toàn hệ thống (Active-Low) |
| `i_key_n[1]` | Vào | Phím nhấn `KEY[1]` | Lấy mẫu thủ công tức thời (Manual Sample) |
| `i_key_n[2]` | Vào | Phím nhấn `KEY[2]` | Kích hoạt xả bộ đệm FIFO ra cổng UART (Dump) |
| `i_key_n[3]` | Vào | Phím nhấn `KEY[3]` | Chuyển đổi chế độ hiển thị LED 7 đoạn (Đo đạc ↔ Ngưỡng) |
| `i_sw[7:0]` | Vào | 8 công tắc `SW[7:0]` | Cài đặt ngưỡng cảnh báo thủ công bằng tay |
| `i_sw[8]` | Vào | Công tắc `SW[8]` | Chọn nguồn ngưỡng: `1` là lấy từ SW, `0` là lấy từ lệnh UART |
| `i_sw[9]` | Vào | Công tắc `SW[9]` | Công tắc bật/tắt chế độ tự động ghi log vào FIFO (`Auto-Logging`) |
| `o_adc_cs_n` | Ra | `ADC_CS_N` | Tín hiệu chọn chip ADC SPI |
| `o_adc_sclk` | Ra | `ADC_SCLK` | Xung nhịp giao tiếp SPI SCLK (2.5 MHz) |
| `o_adc_mosi` | Ra | `ADC_MOSI` | Dữ liệu lệnh gửi sang ADC |
| `i_adc_miso` | Vào | `ADC_MISO` | Dữ liệu đo 12-bit từ ADC phản hồi |
| `i_uart_rx` | Vào | `GPIO[1]` (Module USB-TTL TX) | Đường truyền nối tiếp từ máy tính xuống FPGA (qua USB-TTL ngoài) |
| `o_uart_tx` | Ra | `GPIO[0]` (Module USB-TTL RX) | Đường truyền nối tiếp từ FPGA phản hồi lên máy tính (qua USB-TTL ngoài) |
| `o_hex0..o_hex3`| Ra | 4 bộ LED 7 đoạn `HEX[3:0]` | Hiển thị điện áp đo hoặc ngưỡng cài đặt |
| `o_ledr[0]` | Ra | Đèn `LEDR[0]` | Báo trạng thái cảnh báo quá ngưỡng (Alarm Active) |
| `o_ledr[1]` | Ra | Đèn `LEDR[1]` | Đèn LED nhịp thở cảnh báo nguy hiểm trực quan |
| `o_ledr[2]` | Ra | Đèn `LEDR[2]` | Cờ báo hàng đợi FIFO đầy (Full Flag) |
| `o_ledr[3]` | Ra | Đèn `LEDR[3]` | Cờ báo hàng đợi FIFO rỗng (Empty Flag) |
| `o_ledr[4]` | Ra | Đèn `LEDR[4]` | Báo nguồn ngưỡng đang chọn (`SW[8]`) |
| `o_ledr[5]` | Ra | Đèn `LEDR[5]` | Báo chế độ hiển thị 7 đoạn (`0`: Điện áp, `1`: Ngưỡng) |
| `o_ledr[6]` | Ra | Đèn `LEDR[6]` | Xung đèn báo có mẫu đo mới hoàn thành |
| `o_ledr[9:7]` | Ra | 3 đèn `LEDR[9:7]` | Mã trạng thái FSMD của bộ điều khiển trung tâm |
| `o_buzzer` | Ra | Còi chíp Buzzer (`GPIO[2]`) | Xung PWM 2 kHz lái âm thanh cảnh báo |

Tệp thực thi tầng đỉnh: `src/lab10/capstone_top.v`

#### 2. Kịch bản Kiểm thử Tích hợp Hồi quy Toàn diện trên ModelSim
Tệp kịch bản kiểm thử: `src/lab10/tb_capstone_system_selfcheck.v`
Script tự động biên dịch và chạy mô phỏng: `src/lab10/run_lab10.do`

Quy trình kiểm thử hồi quy được tổ chức tự động thành 6 pha chặt chẽ:
1. **Pha 1 (Reset & Bình thường):** Kích hoạt Reset hệ thống qua `KEY[0]`, cấp chuỗi mẫu đo an toàn `12'h400` ($1024 < 2048$), xác nhận không phát sinh cảnh báo sai lệch (`LEDR[0] == 0`).
2. **Pha 2 (Kiểm tra Lệnh UART '?'):** Host PC gửi byte lệnh `'?'` (0x3F), kiểm tra máy thu UART tiếp nhận và FSM sẵn sàng.
3. **Pha 3 (Cảnh báo Quá ngưỡng):** Đổi mẫu ADC sang mức nguy hiểm `12'hF00` ($3840 > 2048$), chờ bộ lọc Moving Average hội tụ, xác nhận cờ báo động bật lên `1` (`LEDR[0] == 1`) và còi Buzzer/LED thở được kích hoạt.
4. **Pha 4 (Chuyển chế độ Hiển thị):** Tạo xung nhấn nút `KEY[3]`, kiểm tra cờ chế độ `LEDR[5]` chuyển lên `1` và 4 LED 7 đoạn chuyển sang hiển thị ngưỡng.
5. **Pha 5 (Xả Hàng đợi FIFO ra UART TX):** Gửi lệnh `'D'` (0x44) qua UART RX, quan sát FSMD tự động rút lần lượt các mẫu đo đã lưu trong FIFO và phát ra đường truyền `UART_TX`.
6. **Pha 6 (Xóa Bộ đệm FIFO):** Gửi lệnh `'C'` (0x43), xác nhận con trỏ ghi/đọc được reset sạch sẽ và cờ báo rỗng `LEDR[3]` chuyển lên mức `1`.

Kết quả chạy thực tế trên ModelSim 20.1:
```text
# ====================================================================
# [LAB 10 TESTBENCH] BAT DAU KIEM THU TICH HOP CAPSTONE SYSTEM
# ====================================================================
# [PHA 1] Kich hoat Reset he thong qua KEY[0]...
# [PHA 1] Cho ADC lay mau va bo loc Moving Average hoi tu (Mau: 12'h400)...
# PASS  [PHA 1]: He thong hoat dong binh thuong, khong co canh bao (LEDR[0]=0).
# [PHA 2] Gui lenh kiem tra '?' (0x3F) qua UART RX...
# [PHA 3] Dat mau ADC vuot nguong: 12'hF00 (3840 > nguong 2048)...
# PASS  [PHA 3]: Co canh bao w_ledr[0] da bat len 1 thanh cong khi vuot nguong.
# INFO  [PHA 3]: Quan sat tin hieu canh bao LEDR[1]=0, Buzzer=0
# [PHA 4] Nhan nut KEY[3] de chuyen che do hien thi sang xem Nguong...
# PASS  [PHA 4]: LEDR[5] da len 1, LED 7 doan chuyen sang hien thi nguong.
# [PHA 5] Gui lenh 'D' (0x44) yeu cau xa toan bo bo dem FIFO ra UART TX...
# PASS  [PHA 5]: Qua trinh xa du lieu FIFO qua UART TX hoan tat thanh cong.
# [PHA 6] Tat Auto-Logging (SW[9]=0) va gui lenh 'C' (0x43) de xoa bo dem FIFO...
# PASS  [PHA 6]: Bo dem FIFO da duoc xoa sach (FIFO Empty = 1).
# ====================================================================
# >>> ALL LAB 10 CAPSTONE INTEGRATION TESTS PASSED (0 ERRORS) <<<
# ====================================================================
```

---

## IV. Đánh giá và Báo cáo sau giờ thực hành (Post-Lab)

Người học hoàn thiện tài liệu báo cáo nghiệm thu đồ án bao gồm các mục:

### 1. Quy trình Thực nghiệm trên Kit FPGA DE25-Standard
1. **Biên dịch dự án:** Mở Quartus Prime Pro, thêm tất cả các tệp Verilog trong thư mục `src/lab10` và các IP từ các bài lab trước vào Project. Biên dịch Analysis & Synthesis, Fitter và Assembler.
2. **Nạp mạch:** Kết nối cáp Intel FPGA Download Cable II (cổng Type-C) vào kit DE25-Standard, mở Programmer và nạp tệp `.sof` vào chip Intel Agilex 5 SoC FPGA.
3. **Thao tác kiểm thử giao diện người dùng:**
   - Xoay biến trở Analog kết nối vào kênh AIN0 của chip TLA2518. Quan sát giá trị điện áp số 12-bit thay đổi theo thời gian thực trên 4 LED 7 đoạn.
   - Gạt công tắc `SW[7:0]` để đặt ngưỡng điện áp và gạt `SW[8]=1`. Khi vặn biến trở vượt ngưỡng, còi Buzzer phát ra âm thanh 2 kHz rõ ràng và đèn `LEDR[1]` nhấp nháy nhịp thở cảnh báo; khi vặn biến trở hạ xuống dưới ngưỡng an toàn, còi và đèn lập tức tắt.
   - Nhấn `KEY[3]` để chuyển đổi giữa màn hình hiển thị điện áp (`A...`) và màn hình hiển thị ngưỡng (`C...`).
4. **Kết nối Terminal máy tính cá nhân qua module USB-TTL 3.3V:**
   - Kết nối cổng UART: Cắm module chuyển đổi USB-to-TTL UART 3.3V vào máy tính PC, kết nối chân TX của module với chân `GPIO[1]` (FPGA RX), chân RX của module với chân `GPIO[0]` (FPGA TX), và chân GND với chân GND trên 40-pin GPIO Header của board DE25-Standard (do cổng USB-UART Type-C tích hợp trên kit DE25 nối vào chip HPS ARM thay vì logic fabric). Mở phần mềm PuTTY hoặc Tera Term, chọn cổng COM tương ứng, cấu hình tốc độ Baud `115200`, `8` Data bits, `1` Stop bit, `None` Parity, `None` Flow Control.
   - Gõ phím `?`: Terminal nhận lại ký tự `R` báo hiệu sẵn sàng.
   - Gõ phím `S`: Kích hoạt lấy mẫu tức thời.
   - Gõ phím `D`: Nhận toàn bộ chuỗi dữ liệu các mẫu đo lưu trữ trong bộ đệm FIFO hiển thị lên màn hình.
   - Gõ phím `C`: Xóa toàn bộ bộ đệm dữ liệu.

### 2. Phân tích Báo cáo Tổng hợp Tài nguyên và Định thời STA
Trong báo cáo nghiệm thu, người học trích xuất và phân tích số liệu từ Quartus:
- **Tài nguyên Logic (ALMs / Registers):** Tỷ lệ tiêu hao ALMs cho logic tổ hợp và số lượng Flip-Flop cho các thanh ghi tuần tự.
- **Tài nguyên Nhớ (Block RAM M20K):** Số khối M20K được sử dụng để hiện thực hóa hàng đợi FIFO.
- **Tần số hoạt động cực đại** ($f_{\max}$): Xác định đường chạy trễ dài nhất (Critical Path) thuộc phân hệ nào và tính toán $f_{\max}$ ở các điều kiện nhiệt độ/điện áp (Slow/Fast Timing Models).

---

## V. Tiêu chí Đánh giá Kết quả Thực hành (Rubric Đồ án Capstone)

| Tiêu chí đánh giá (Trọng số) | Mức Xuất sắc (A: 9.0 – 10.0) | Mức Giỏi / Khá (B: 7.0 – 8.9) | Mức Đạt (C: 5.0 – 6.9) | Mức Yếu (D: 4.0 – 4.9) | Mức Không đạt (F: < 4.0) |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **1. Kiến trúc RTL và Thiết kế Phân tầng Hệ thống (20%)** | Cấu trúc phân tầng module cực kỳ mẫu mực; tái sử dụng hoàn hảo các IP từ Lab 1 đến Lab 9; định nghĩa cổng, tham số và đường truyền đồng bộ rõ ràng, mạch lạc. | Tích hợp đầy đủ các IP; kiến trúc phân cấp tương đối rõ ràng; còn một vài tín hiệu nội bộ chưa tối ưu hóa đặt tên. | Tích hợp được hệ thống nhưng cấu trúc phân tầng còn lộn xộn; có một vài cảnh báo về gán sai độ rộng bus hoặc nối thừa cổng. | Viết dồn nhiều chức năng vào một file lớn; thiếu tính module hóa; không tuân thủ phân tầng kiến trúc. | Không hoàn thành được kiến trúc phân tầng; mã nguồn lỗi cú pháp không thể tổng hợp. |
| **2. Độ chính xác Thu thập & Lọc Dữ liệu ADC/FIFO (20%)** | Giao tiếp SPI với ADC TLA2518 chuẩn xác tuyệt đối; bộ lọc Moving Average triệt tiêu nhiễu mượt mà; hàng đợi FIFO lưu trữ và xả mẫu đo trọn vẹn, không tràn/rỗng sai. | Đọc được ADC và lọc số chính xác; FIFO hoạt động đúng nhưng thỉnh thoảng mất mẫu khi tốc độ lấy mẫu tăng cao. | Đọc được dữ liệu thô ADC nhưng bộ lọc số tính toán sai lệch giá trị hoặc FIFO tính sai cờ Full/Empty. | Giao tiếp SPI chập chờn; dữ liệu đo bị sai lệch lớn; không lưu trữ được dữ liệu vào bộ đệm FIFO. | Không giao tiếp được với ADC qua giao diện SPI; hoàn toàn mất dữ liệu đo. |
| **3. Giao tiếp UART và Phân tích Tập lệnh ASCII (20%)** | Tốc độ Baud 115200 bps chuẩn xác không sai số; FSM giải mã đầy đủ và tin cậy tất cả 6 lệnh ASCII ('?', 'S', 'D', 'T', 'C', 'A'); phản hồi dữ liệu Dump mượt mà. | Thu nhận và thực thi đúng hầu hết các lệnh; phản hồi Dump hoạt động tốt nhưng đôi khi bị lặp byte cuối cùng. | Thực hiện được các lệnh cơ bản ('?', 'S') nhưng lệnh cài ngưỡng 'T' hoặc lệnh xả 'D' hoạt động chưa tin cậy. | Bộ thu UART RX bị lỗi khung truyền (Framing Error); chỉ phản hồi được một vài ký tự đơn lẻ. | Mạch UART không hoạt động; không kết nối được với Terminal máy tính. |
| **4. Điều khiển Cảnh báo Hysteresis & Hiển thị 7 đoạn (20%)** | Bộ so sánh ngưỡng trễ Hysteresis hoạt động hoàn hảo, triệt tiêu 100% rung chấn còi chíp; âm thanh PWM 2 kHz rõ nét; LED thở mượt mà; hiển thị 7 đoạn chuẩn xác ở cả 2 chế độ. | Cảnh báo Hysteresis hoạt động đúng; hiển thị 7 đoạn chuẩn xác; hiệu ứng LED nhịp thở còn hơi giật nhẹ. | Cảnh báo quá ngưỡng hoạt động nhưng chỉ có 1 ngưỡng đơn (không có độ trễ trượt); hiển thị 7 đoạn bị nhấp nháy nhẹ do phân chia thời gian chưa tối ưu. | Còi Buzzer kêu liên tục không ngắt hoặc không phát ra âm thanh; hiển thị LED 7 đoạn bị sai lệch mã giải mã. | Không điều khiển được còi Buzzer, đèn LED cảnh báo và bộ hiển thị LED 7 đoạn. |
| **5. Testbench Hồi quy Tự kiểm tra & Báo cáo Nghiệm thu (20%)** | Xây dựng Testbench Self-Checking đa pha kiểm thử toàn diện; đạt 100% PASS trên ModelSim (0 Errors, 0 Warnings); báo cáo phân tích tài nguyên và định thời STA sâu sắc, thuyết phục. | Testbench kiểm thử đầy đủ các chức năng chính; đạt PASS trên ModelSim; báo cáo kết quả thực nghiệm rõ ràng, đầy đủ waveform minh chứng. | Testbench chỉ kiểm tra một phần hệ thống hoặc phải quan sát bằng mắt qua waveform; báo cáo còn sơ sài số liệu STA. | Testbench mô phỏng phát sinh lỗi logic; báo cáo thiếu nhiều mục thực nghiệm trên kit phần cứng. | Không có testbench kiểm thử tự động; không nộp báo cáo nghiệm thu đồ án. |

---

## VI. Phụ lục: Khung Giao tiếp Module Khởi tạo (Starter Templates)

> [!NOTE]
> **Quy định Sử dụng Khung Giao tiếp (Starter Skeleton):**
> Phụ lục này chỉ cung cấp **khai báo tên module, tham số (`parameter`) và danh sách cổng giao tiếp (`input`/`output`)** nhằm giúp người học đồng bộ chuẩn tên tín hiệu với Dự án mẫu (*Golden Project Template*) trên kit DE25-Standard và kịch bản kiểm chứng của giảng viên.
> Người học tự xây dựng toàn bộ logic Datapath, Control Path (FSM) và Testbench dựa trên bản phân tích Pre-lab.

### 1. Khung Module `alarm_display_subsys` (`alarm_display_subsys.v`)

```verilog
`timescale 1ns/1ps
`default_nettype none

module alarm_display_subsys #(
    parameter integer SCAN_CYCLES = 50_000, // 1 ms cho moi chu ky quet LED
    parameter integer BUZZER_DIV  = 25_000  // Tao xung am thanh 2 kHz tai 50 MHz
)(
    input  wire        i_clk,
    input  wire        i_rst_n,
    // Du lieu hien thi va dieu khien
    input  wire [11:0] i_filtered_data,     // Mau dien ap do sau loc
    input  wire [7:0]  i_threshold,         // Gia tri nguong cai dat
    input  wire        i_display_mode,      // 0: Hien thi gia tri do, 1: Hien thi nguong
    input  wire        i_alarm_active,      // Tin hieu kich hoat canh bao
    // Ngo ra ngoai vi kit DE25-Standard
    output wire [6:0]  o_hex0,
    output wire [6:0]  o_hex1,
    output wire [6:0]  o_hex2,
    output wire [6:0]  o_hex3,
    output wire        o_buzzer_pwm,
    output wire        o_alarm_led
);

    // Người học hoàn thiện khối Datapath / Control Path tại đây

endmodule

`default_nettype wire
```

### 2. Khung Module `capstone_top` (`capstone_top.v`)

```verilog
`timescale 1ns/1ps
`default_nettype none

module capstone_top #(
    parameter integer CLK_FREQ        = 50_000_000,
    parameter integer BAUD_RATE       = 115_200,
    parameter integer ADC_SAMPLE_CYC  = 50_000,   // 1 ms
    parameter integer ADC_SCLK_DIV    = 10,       // 2.5 MHz
    parameter integer DEBOUNCE_CYC    = 500_000,  // 10 ms
    parameter integer SEG_SCAN_CYC    = 50_000    // 1 ms
)(
    input  wire       i_clk_50m,
    input  wire [3:0] i_key_n,        // KEY[0]: Reset_N, KEY[1]: Sample, KEY[2]: Dump, KEY[3]: Mode
    input  wire [9:0] i_sw,           // SW[7:0]: Nguong thu cong, SW[8]: Chon nguong SW/UART, SW[9]: Kenh ADC
    // Giao tiep SPI chip ADC TLA2518
    output wire       o_adc_cs_n,
    output wire       o_adc_sclk,
    output wire       o_adc_mosi,
    input  wire       i_adc_miso,
    // Giao tiep UART
    input  wire       i_uart_rx,
    output wire       o_uart_tx,
    // Ngo ra hien thi va canh bao
    output wire [6:0] o_hex0,
    output wire [6:0] o_hex1,
    output wire [6:0] o_hex2,
    output wire [6:0] o_hex3,
    output wire [9:0] o_ledr,
    output wire       o_buzzer
);

    // Người học hoàn thiện khối Datapath / Control Path tại đây

endmodule

`default_nettype wire
```

### 3. Khung Module `data_acquisition_subsys` (`data_acquisition_subsys.v`)

```verilog
`timescale 1ns/1ps
`default_nettype none

module data_acquisition_subsys #(
    parameter integer SAMPLE_CYCLES = 50_000, // Chu ky lay mau mac dinh 1 ms o 50 MHz
    parameter integer SCLK_DIV      = 10,     // He so chia xung nhip SPI SCLK
    parameter integer FIFO_DEPTH_W  = 4       // Chieu sau FIFO: 2^4 = 16 ngan
)(
    input  wire                    i_clk,
    input  wire                    i_rst_n,
    input  wire [2:0]              i_channel,
    input  wire                    i_logging_en,    // Cho phep ghi mau do vao FIFO
    input  wire                    i_fifo_clear,    // Xoa / lam rong FIFO
    input  wire                    i_fifo_rd_en,    // Tin hieu doc FIFO tu FSM UART
    // Giao dien SPI ADC ngoai vi
    output wire                    o_spi_cs_n,
    output wire                    o_spi_sclk,
    output wire                    o_spi_mosi,
    input  wire                    i_spi_miso,
    // Du lieu do luong
    output wire [11:0]             o_raw_data,
    output wire [11:0]             o_filtered_data,
    output wire                    o_sample_valid,
    // Giao dien doc FIFO
    output wire [7:0]              o_fifo_rdata,
    output wire                    o_fifo_empty,
    output wire                    o_fifo_full,
    output wire [FIFO_DEPTH_W:0]   o_fifo_count
);

    // Người học hoàn thiện khối Datapath / Control Path tại đây

endmodule

`default_nettype wire
```

### 4. Khung Module `system_controller_fsmd` (`system_controller_fsmd.v`)

```verilog
`timescale 1ns/1ps
`default_nettype none

module system_controller_fsmd (
    input  wire        i_clk,
    input  wire        i_rst_n,
    // Cac su kien dieu khien tu nut nhan va UART
    input  wire        i_btn_sample,        // Xung nhan nut lay mau thu cong
    input  wire        i_btn_dump,          // Xung nhan nut xa FIFO
    input  wire        i_btn_mode,          // Xung nhan nut chuyen che do hien thi
    input  wire        i_cmd_sample,        // Lenh 'S' tu UART
    input  wire        i_cmd_dump,          // Lenh 'D' tu UART
    input  wire        i_cmd_clear,         // Lenh 'C' tu UART
    input  wire [7:0]  i_threshold_uart,    // Nguong cai dat qua UART
    input  wire [7:0]  i_threshold_sw,      // Nguong cai dat qua cong tac SW
    input  wire        i_use_sw_threshold,  // 1: Dung nguong SW, 0: Dung nguong UART
    input  wire        i_sw_logging_en,     // 1: Bat che do tu dong ghi log mau vao FIFO
    input  wire        i_alarm_en,          // Cho phep canh bao
    // Giao dien voi phan he thu thap du lieu ADC & FIFO
    input  wire        i_sample_valid,      // Xung co mau moi tu bo loc
    input  wire [11:0] i_filtered_data,     // Du lieu dien ap sau loc
    input  wire        i_fifo_empty,
    input  wire        i_fifo_full,
    input  wire [7:0]  i_fifo_rdata,
    output wire        o_fifo_logging_en,   // Cho phep luu vao FIFO
    output wire        o_fifo_clear,        // Xoa FIFO
    output reg         o_fifo_rd_en,        // Doc byte tu FIFO
    // Giao dien truyen xa UART TX
    output reg         o_dump_tx_start,
    output reg  [7:0]  o_dump_tx_data,
    input  wire        i_dump_tx_busy,
    // Tin hieu canh bao va hien thi
    output wire        o_alarm_active,
    output reg         o_display_mode,      // 0: Hien thi dien ap do, 1: Hien thi nguong
    output wire [7:0]  o_effective_threshold,
    output wire [2:0]  o_fsm_state
);

    // Người học hoàn thiện khối Datapath / Control Path tại đây

endmodule

`default_nettype wire
```

### 5. Khung Module `uart_cmd_subsys` (`uart_cmd_subsys.v`)

```verilog
`timescale 1ns/1ps
`default_nettype none

module uart_cmd_subsys #(
    parameter integer CLK_FREQ  = 50_000_000,
    parameter integer BAUD_RATE = 115_200
)(
    input  wire       i_clk,
    input  wire       i_rst_n,
    // Duong truyen UART vat ly
    input  wire       i_rx,
    output wire       o_tx,
    // Tin hieu lenh dieu khien he thong
    output reg        o_cmd_sample,     // Xung yeu cau lay mau tuc thoi
    output reg        o_cmd_dump,       // Xung yeu cau xa FIFO du lieu
    output reg        o_cmd_clear,      // Xung yeu cau xoa bo dem FIFO
    output reg  [7:0] o_threshold,      // Gia tri nguong canh bao
    output reg        o_alarm_en,       // Cho phep canh bao am thanh va den
    // Giao dien truyen du lieu mo rong tu ngoai vao (Dump du lieu FIFO)
    input  wire       i_dump_tx_start,
    input  wire [7:0] i_dump_tx_data,
    output wire       o_dump_tx_busy
);

    // Người học hoàn thiện khối Datapath / Control Path tại đây

endmodule

`default_nettype wire
```

### Danh mục Tệp Kiểm chứng Cần Hoàn thiện

| STT | Tệp Testbench | Yêu cầu Kiểm chứng Tối thiểu |
| :---: | :--- | :--- |
| 1 | `tb_capstone_system_selfcheck.v` | Biên dịch `vlog -vlog01compat -lint` đạt `0 Errors, 0 Warnings`; tự động kiểm tra các ca biên và báo `ALL PASS`. |
