# HỆ THỐNG 10 BÀI THỰC HÀNH THIẾT KẾ SỐ VÀ VI MẠCH VỚI VERILOG HDL TRÊN FPGA DE25-STANDARD

> **Thông tin Học phần Thực hành:**
> - **Tên học phần:** Thực hành Thiết kế Hệ thống Số và Vi mạch với Verilog HDL
> - **Thời lượng:** 10 bài Lab × 4 giờ = 40 giờ thực hành tại phòng lab.
> - **Đối tượng:** Người học năm 2 chuyên ngành Thiết kế Vi mạch, đã hoàn thành phần lý thuyết Verilog HDL và có kỹ năng cơ bản về mô phỏng trên ModelSim/Questa.
> - **Môi trường phần mềm & phần cứng:** Intel Quartus Prime Pro / Standard Edition, ModelSim / QuestaSim, Kit phát triển FPGA **DE25-Standard** (Intel Agilex 5 SoC FPGA E-Series).
> - **Định hướng cốt lõi:** Thiết kế RTL chuẩn công nghiệp, kiểm chứng tự động (Verification), tổng hợp logic (Synthesis) và hiện thực hóa phần cứng thực tế (FPGA Implementation).

---

## I. Nguyên tắc Xây dựng & Quy chuẩn Vận hành

Hệ thống 10 bài thực hành được thiết kế dựa trên **5 nguyên tắc sư phạm và kỹ thuật vi mạch**:

1. **Đi từ đơn giản đến phức tạp:** Mạch tổ hợp → Mạch tuần tự → Máy trạng thái hữu hạn (FSM) → Đường dữ liệu (Datapath) → Hệ thống tích hợp SoC thu nhỏ.
2. **Mỗi bài Lab tạo ra IP tái sử dụng được:** Toàn bộ các module thiết kế ở bài trước trở thành thư viện IP (*Intellectual Property*) sẵn sàng để gọi lại trong các bài tiếp theo, không viết lại từ đầu.
3. **Mô phỏng trước, triển khai phần cứng sau:** Kiểm chứng dạng sóng và viết Self-Checking Testbench để bắt hết lỗi logic trước khi nạp bitstream lên board FPGA; không dùng board mạch để dò lỗi thay cho Testbench.
4. **Phân tách thiết kế RTL và tầng giao tiếp phần cứng (Board I/O):** Người học tập trung hoàn thiện logic thuật toán bên trong; lớp bọc `board_io` và dự án mẫu (*Golden Project Template*) đảm nhận việc chuẩn hóa chân phần cứng, xử lý cực tính tích cực mức thấp (*Active-Low*) và phối hợp điện áp.
5. **Sản phẩm xuyên suốt:** Toàn bộ các IP xây dựng từ Lab 1 đến Lab 9 hội tụ thành sản phẩm Capstone ở Lab 10: **Trạm đo và cảnh báo cảm biến mini**.

```mermaid
%%{init: {"flowchart": {"minNodeWidth": 620}} }%%
flowchart TD
    subgraph Lab_Structure ["Cấu trúc Chuẩn hóa của Mỗi Bài Lab"]
        P1["Pre-lab (Chuẩn bị ở nhà) - Phân tích yêu cầu, vẽ sơ đồ khối, bảng chân trị/FSM"] --> P2["Ex1 - Ex2 (Nền tảng RTL) - Xây dựng và kiểm chứng các module thành phần cơ sở"]
        P2 --> P3["Ex3 (Trọng tâm bắt buộc) - Thiết kế tích hợp, mô phỏng và nạp kit FPGA DE25"]
        P3 --> P4["Ex4 (Mở rộng và Tối ưu) - Phân tích định thời STA và tối ưu tài nguyên ALM"]
        P4 --> P5["Ex5 (Thử thách nâng cao) - Tự động hóa kiểm thử hồi quy ca biên ngẫu nhiên"]
        P5 --> P6["Post-lab (Báo cáo tổng kết) - Dạng sóng ModelSim, tài nguyên và Timing Slack"]
    end
```

> [!NOTE]
> **Quy định Phân cấp Nhiệm vụ & Chính sách Tách biệt Mã nguồn:**
> - **Ex1 – Ex3:** Phần cốt lõi bắt buộc hoàn thành và nghiệm thu tại bàn thực hành trong buổi học.
> - **Ex4:** Phần tiêu chuẩn thực hiện khi hoàn thành sớm phần cốt lõi.
> - **Ex5:** Phần thử thách chuyên sâu, có thể thực hiện theo nhóm hoặc hoàn thiện tự học có hướng dẫn.
> - **Phân tách Tài liệu Người học và Giảng viên:** Mỗi bài Lab chỉ cung cấp **Khung giao tiếp Module khởi tạo (*Starter Templates*)** và tệp ràng buộc chân phần cứng mẫu DE25 (`de25_pins.qsf`, `timing_constraints.sdc`). Toàn văn mã nguồn đáp án RTL, Self-Checking Testbench và kịch bản `.do` được lưu trữ tách biệt hoàn toàn trong thư mục nội bộ dành riêng cho giảng viên (`INSTRUCTOR_SOLUTIONS/`).

---

## II. Danh mục 10 Bài Thực hành

| STT | Bài Lab | Tập tin Tài liệu | IP Phần cứng Tạo ra | Ứng dụng Thực tế trên Board DE25 |
| :---: | :--- | :--- | :--- | :--- |
| **Lab 0** | **Tổng quan Kit DE25-Standard & Quy trình Từ RTL Đến Nạp Board** | [lab-00-tong-quan-kit-de25-va-quy-trinh-thuc-hanh.md](Lab_00_Tong_Quan_Kit_DE25_Va_Quy_Trinh_Thuc_Hanh.md) | `board_io`, `hex_decoder`, `top_demo_de25` | Khởi động phần cứng DE25-Standard, gán chân, biên dịch Quartus Pro, nạp cáp Type-C và kiểm tra SW/KEY/LEDR/HEX |
| **Lab 1** | **FPGA Design Flow và Mạch Tổ hợp Cơ bản** | [lab-01-fpga-flow-va-mach-to-hop.md](Lab_01_FPGA_Flow_Va_Mach_To_Hop.md) | `board_io`, `basic_gates`, `mux4_comb`, `top_template` | Làm quen Quartus, nạp board qua Intel FPGA Download Cable II (tích hợp trên cổng Type-C DE25), điều khiển LED qua Switch |
| **Lab 2** | **Mạch Số học và Khối Xây dựng Tổ hợp** | [lab-02-mach-so-hoc-va-khoi-to-hop.md](Lab_02_Mach_So_Hoc_Va_Khoi_To_Hop.md) | `half_adder`, `full_adder`, `ripple_adder_4b`, `add_sub_8b`, `comparator_8b`, `priority_encoder_8to3`, `mux_param`, `decoder_3to8` | Bộ cộng/trừ 8-bit bù 2 có cờ tràn, mã hóa ưu tiên |
| **Lab 3** | **Mạch Tuần tự Đồng bộ và Quản lý Clock** | [lab-03-mach-tuan-tu-va-quan-ly-clock.md](Lab_03_Mach_Tuan_Tu_Va_Quan_Ly_Clock.md) | `dff`, `register_8b`, `counter_updn_mod_n`, `tick_gen`, `sync2_cdc`, `debouncer`, `edge_detector_2ff`, `btn_conditioner` | Lọc chống dội nút nhấn, Clock Enable 1 kHz / 1 Hz điều khiển LED chớp tắt |
| **Lab 4** | **Thiết kế Máy Trạng thái Hữu hạn (FSM)** | [lab-04-thiet-ke-fsm.md](Lab_04_Thiet_Ke_FSM.md) | `fsm_moore_3st`, `fsm_mealy_3st`, `seq_detector_1011`, `traffic_light_controller`, `safe_fsm_onehot` | Phát hiện chuỗi 1011, điều khiển đèn giao thông ngã tư 4 pha |
| **Lab 5** | **Kiến trúc Đường dữ liệu & Đường điều khiển (FSMD)** | [lab-05-datapath-va-controller-fsmd.md](Lab_05_Datapath_Va_Controller_FSMD.md) | `alu_8b`, `register_file_4x8`, `accumulator_8b`, `datapath_fsmd`, `controller_fsmd`, `fsmd_top` | Hệ thống tính biểu thức R = (A × 2) + B - C tự động hiển thị HEX |
| **Lab 6** | **Điều chế Độ rộng Xung (PWM) & Điều khiển Số** | [lab-06-pwm-va-digital-control.md](Lab_06_PWM_Va_Digital_Control.md) | `pwm_gen`, `breathing_led`, `seg7_decoder`, `seg7_scan_controller`, `servo_controller` | Hiệu ứng LED thở (Breathing LED), quét 4 LED 7 đoạn, điều khiển góc quay Servo SG90 |
| **Lab 7** | **Giao tiếp Truyền dữ liệu Nối tiếp UART** | [lab-07-giao-tiep-uart.md](Lab_07_Giao_Tiep_UART.md) | `baud_gen`, `uart_tx`, `uart_rx`, `uart_cmd_parser`, `uart_top` | Giao tiếp máy tính Terminal qua cáp USB-to-UART 115200 bps |
| **Lab 8** | **Giao tiếp SPI & Thu thập Dữ liệu ADC TLA2518** | [lab-08-giao-tiep-spi-va-adc.md](Lab_08_Giao_Tiep_SPI_Va_ADC.md) | `spi_master`, `adc_tla2518_ctrl`, `moving_avg_4`, `hysteresis_comp` | Đọc điện áp cảm biến qua chip ADC 12-bit trên board, cảnh báo ngưỡng có trễ |
| **Lab 9** | **Kiến trúc Bộ nhớ & Hàng đợi FIFO Đồng bộ** | [lab-09-bo-nho-va-fifo-dong-bo.md](Lab_09_Bo_Nho_Va_FIFO_Dong_Bo.md) | `sync_rom_16x8`, `single_port_ram_16x8`, `dual_port_ram_16x8`, `sync_fifo`, `uart_tx_fifo` | Bộ nhớ Block RAM M20K, hàng đợi FIFO bảo vệ dữ liệu, ghi đệm mẫu đo |
| **Lab 10** | **Đồ án Tích hợp: Trạm đo & Cảnh báo Cảm biến Mini** | [lab-10-capstone-tram-canh-bao-cam-bien.md](Lab_10_Capstone_Tram_Canh_Bao_Cam_Bien.md) | `capstone_top` (Tích hợp toàn bộ IP từ Lab 1 đến Lab 9) | Trạm đo hoàn chỉnh: Đọc ADC → Lọc trung bình → So ngưỡng còi PWM → Đệm FIFO → Đẩy UART lên PC & hiển thị 4 LED HEX |

---

## III. Bảng Ma trận Kế thừa IP Xuyên suốt

```mermaid
%%{init: {"flowchart": {"minNodeWidth": 280}} }%%
flowchart TD
    L0["Lab 0: Khởi động Kit DE25-Standard, Gán chân và Nạp Board"] --> L1["Lab 1: board_io, top_template"]
    L1 --> L2["Lab 2: adder, sub, comp, mux"]
    L1 --> L3["Lab 3: sync2, debounce, tick_gen"]
    L2 & L3 --> L4["Lab 4: FSM Controller"]
    L2 & L3 & L4 --> L5["Lab 5: ALU, RegFile, FSMD"]
    L3 --> L6["Lab 6: PWM, Hex Driver"]
    L3 & L4 --> L7["Lab 7: UART Controller"]
    L3 & L4 --> L8["Lab 8: SPI Master và ADC Driver"]
    L3 & L5 --> L9["Lab 9: Dual-Port RAM và Synchronous FIFO"]
    
    L1 & L3 & L6 & L7 & L8 & L9 --> L10["Lab 10: Capstone Trạm đo Cảm biến Mini"]
```

---

## IV. Quy trình 3 Pha tại Phòng Thực hành

### 1. Trước buổi thực hành (Pre-lab)
- Người học đọc kỹ tài liệu bài thực hành, giải quyết toàn bộ các câu hỏi lý thuyết và bài tập thiết kế sơ bộ vào vở chuẩn bị thí nghiệm.
- Vẽ trước sơ đồ khối chức năng, bảng chân trị hoặc đồ thị máy trạng thái (ASM/FSM).
- Cán bộ hướng dẫn kiểm tra phần Pre-lab ở đầu mỗi buổi học. Người học chưa hoàn thành Pre-lab sẽ không được thao tác trên thiết bị phần cứng.

### 2. Trong buổi thực hành (In-lab)
- Soạn thảo mã nguồn RTL và Testbench trên môi trường soạn thảo (VS Code / Quartus Text Editor).
- Biên dịch kiểm tra tĩnh bằng lệnh:
```tcl
vlog -vlog01compat -lint ten_module.v tb_ten_module.v
```
Phải sửa toàn bộ các cảnh báo biên dịch về độ rộng bit hoặc tín hiệu chưa kết nối.
- Thực hiện mô phỏng chức năng trên **ModelSim / QuestaSim**, quan sát giản đồ sóng và xác nhận Testbench báo `PASS`.
- Mở dự án Quartus Prime, thực hiện biên dịch tổng hợp (**Analysis & Synthesis**), kiểm tra sơ đồ cổng logic trên **RTL Viewer**.
- Tiến hành nạp file cấu hình `.sof` lên board FPGA **DE25-Standard**, kích thích ngõ vào qua nút nhấn/công tắc và nghiệm thu hoạt động thực tế với giảng viên hướng dẫn.

### 3. Sau buổi thực hành (Post-lab)
- Hoàn thiện báo cáo thực hành theo mẫu chuẩn: Chụp ảnh dạng sóng kiểm thử có gắn con trỏ thời gian (*cursor*), trích xuất bảng báo cáo tài nguyên tiêu thụ (**Flow Summary**) và kết quả phân tích định thời tĩnh (**Timing Analyzer**).
- Nộp mã nguồn và file log kết quả lên hệ thống quản lý học tập.

---

## V. Rubric Đánh giá Học phần Thực hành (Thang điểm 10)

| Tiêu chí Đánh giá | Tỷ trọng | Tiêu chuẩn Đạt điểm Tối đa (Giỏi — Xuất sắc) | Các Lỗi Bị Trừ điểm |
| :--- | :---: | :--- | :--- |
| **Kỷ luật Mã nguồn RTL & Biên dịch -lint** | 20% | Tuân thủ nghiêm ngặt chuẩn Verilog-2001, có chỉ thị `` `default_nettype none ``, đặt tên tín hiệu có tiền tố chuẩn (`i_`, `o_`, `r_`, `w_`). Biên dịch đạt `0 Errors, 0 Warnings`. | Thiếu bảo vệ nettype (-2đ), sót cảnh báo biên dịch (-2đ), trộn lẫn = và <= trong khối tuần tự (-4đ), để sinh Latch ngoài ý muốn (-5đ). |
| **Chức năng Mạch & Kiểm chứng Testbench** | 35% | Mạch hoạt động đúng 100% yêu cầu đặc tả trên tất cả các ca kiểm thử biên (Corner Cases). Viết Self-Checking Testbench tự động so sánh ngõ ra bằng toán tử `!==` và báo kết quả rõ ràng. | Sai chức năng logic (-5đ đến -10đ), Testbench chỉ xem sóng bằng mắt không tự kiểm tra (-4đ), không kiểm tra các ca kiểm thử biên (-3đ). |
| **Kiến trúc Vi mạch & Tối ưu Phần cứng** | 20% | Áp dụng đúng các kỹ thuật thiết kế chuyên sâu: Dùng Clock Enable thay cho tự cắt xung, Reset Bridge chống vi phạm recovery, Safe FSM có nhánh default, con trỏ mở rộng MSB cho FIFO, giao thức bắt tay đúng nguyên tắc dữ liệu tĩnh. | Tự ý tạo Gated Clock bằng cổng logic (-5đ), tạo vòng lặp tổ hợp Combinational Loop (-5đ), thiết kế FSM bị treo khi gặp trạng thái lạ (-4đ). |
| **Triển khai Thực tế trên FPGA DE25-Standard** | 15% | Nạp bitstream thành công lên board DE25; mạch chạy ổn định, các đèn LED, LED 7 đoạn hiển thị chuẩn xác, chống rung nút nhấn tốt, kết nối UART / ADC tin cậy. | Nạp lên board không hoạt động (-10đ), nút bấm bị dập dờn do không lọc nhiễu (-3đ), hiển thị LED quét bị nhấp nháy hoặc lệch số (-3đ). |
| **Báo cáo Kỹ thuật & Trả lời Vấn đáp** | 10% | Báo cáo rõ ràng, ảnh chụp Waveform có chú thích cursor thời gian, giải thích cặn kẽ bản chất vật lý phần cứng của thiết kế khi giảng viên phỏng vấn vấn đáp tại bàn. | Báo cáo sơ sài, sao chép mã nguồn của nhau (-10đ và hủy kết quả), không trả lời được nguyên lý hoạt động của đoạn mã do mình viết (-5đ). |
