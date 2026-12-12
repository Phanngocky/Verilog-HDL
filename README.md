# GIÁO TRÌNH, BÀI TẬP, SLIDE & THỰC HÀNH: THIẾT KẾ HỆ THỐNG SỐ VÀ VI MẠCH VỚI VERILOG HDL

Kho học liệu đầy đủ cho học phần **Thiết kế Hệ thống Số và Vi mạch với Verilog HDL (`IEEE Std 1364-2001/2005`)** — gồm **9 Chương lý thuyết (40 giờ lên lớp)** kèm **3 Phụ lục tra cứu**, **9 Tập bài tập (112 bài cá nhân hóa theo MSSV)**, **9 Bộ Slide bài giảng (126 slides PowerPoint & Markdown)** và **10 Bài Thực hành FPGA trên Kit DE25-Standard (40 giờ)**.

> **Quy chuẩn kiểm chứng học phần:** Mọi thiết kế RTL và Testbench tuân thủ chuẩn **Verilog (IEEE Std 1364-2001/2005)** (đã hợp nhất vào IEEE 1800-2009), bọc `` `timescale 1ns/1ps `` và `` `default_nettype none `` / `` `default_nettype wire ``, biên dịch sạch `Errors: 0, Warnings: 0` trên **ModelSim / Questa** (`vlog -vlog01compat -lint`, hoặc phương án thay thế `iverilog -g2005 -Wall` / `verilator --lint-only -Wall`), chuẩn hóa `$timeformat(-9, 0, " ns", 7);` và tự kiểm tra bằng `err_cnt` với toán tử `!==`.

## 1. [`Ly_Thuyet/`](Ly_Thuyet/) — Giáo trình lý thuyết (9 Chương + 3 Phụ lục)
- **Phần I. Nền tảng thiết kế vi mạch & Ngôn ngữ Verilog HDL:**
  - [Chương 1 – Tổng quan về quy trình thiết kế vi mạch và ngôn ngữ Verilog](Ly_Thuyet/Chuong_01_Tong_Quan_Vi_Mach_Va_Verilog.md)
  - [Chương 2 – Cấu trúc Module, phân cấp thiết kế và nhập môn Testbench](Ly_Thuyet/Chuong_02_Cau_Truc_Module_Phan_Cap_Va_Testbench.md)
  - [Chương 3 – Kiểu dữ liệu, hệ thống toán tử và mô hình sự kiện mô phỏng](Ly_Thuyet/Chuong_03_Kieu_Du_Lieu_Toan_Tu_Va_Event_Queue.md)
- **Phần II. Mô hình hóa mạch tổ hợp & Mạch tuần tự chuẩn RTL:**
  - [Chương 4 – Mô hình hóa mức cổng (Gate-Level) và luồng dữ liệu (Dataflow)](Ly_Thuyet/Chuong_04_Mo_Hinh_Hoa_Muc_Cong_Va_Luong_Du_Lieu.md)
  - [Chương 5 – Mô hình hóa hành vi cơ bản — Khối thủ tục, rẽ nhánh và vòng lặp](Ly_Thuyet/Chuong_05_Mo_Hinh_Hoa_Hanh_Vi_Co_Ban.md)
  - [Chương 6 – Phép gán thủ tục và thiết kế mạch tuần tự chuẩn vi mạch](Ly_Thuyet/Chuong_06_Phep_Gan_Thu_Tuc_Va_Mach_Tuan_Tu.md)
- **Phần III. Kiến trúc hệ thống số, Kiểm chứng & Tổng hợp RTL:**
  - [Chương 7 – Máy trạng thái hữu hạn (FSM), bộ nhớ, FSMD và điều khiển đường ống](Ly_Thuyet/Chuong_07_May_Trang_Thai_Bo_Nho_Va_FSMD.md)
  - [Chương 8 – Hàm, tác vụ, giao tiếp tệp và kỹ thuật viết Testbench chuyên nghiệp](Ly_Thuyet/Chuong_08_Ham_Tac_Vu_IO_Va_Testbench.md)
  - [Chương 9 – Nguyên tắc tổng hợp RTL, định thời cơ bản (STA) và cầu nối SystemVerilog](Ly_Thuyet/Chuong_09_Nguyen_Tac_Tong_Hop_RTL_Timing_Va_SV.md)
- **Phụ lục tra cứu:**
  - [Phụ lục A — Bảng tra cứu nhanh Verilog-2001/2005 (`IEEE 1364-2001/2005`)](Ly_Thuyet/Phu_Luc_A_Bang_Tra_Cuu_Nhanh_Verilog_2001.md)
  - [Phụ lục B — Chủ đề mở rộng: Switch-Level, độ mạnh tín hiệu và UDP](Ly_Thuyet/Phu_Luc_B_Switch_Level_UDP_Va_Strength.md)
  - [Phụ lục C — Hướng dẫn thực hành mô phỏng ModelSim và quy ước kiểm chứng](Ly_Thuyet/Phu_Luc_C_Huong_Dan_ModelSim_Va_Danh_Muc_Ma_Nguon.md)

## 2. [`Bai_Tap/`](Bai_Tap/) — Hệ thống bài tập theo chương (Chương 1 – Chương 9 · 112 bài)
Phân tầng **Phần A (Cốt lõi — bắt buộc)**, **Phần B (Nâng cao)** và **Phần C (Phân tích mã & Dạng sóng)** kèm **Rubric thang 10 điểm**:
- [BÀI TẬP CHƯƠNG 01: TỔNG QUAN VỀ QUY TRÌNH THIẾT KẾ VI MẠCH VÀ NGÔN NGỮ VERILOG (12 bài)](Bai_Tap/Bai_Tap_Chuong_01.md)
- [BÀI TẬP CHƯƠNG 02: CẤU TRÚC MODULE, PHÂN CẤP THIẾT KẾ VÀ NHẬP MÔN TESTBENCH (12 bài)](Bai_Tap/Bai_Tap_Chuong_02.md)
- [BÀI TẬP CHƯƠNG 03: KIỂU DỮ LIỆU, HỆ THỐNG TOÁN TỬ VÀ MÔ HÌNH SỰ KIỆN MÔ PHỎNG (10 bài)](Bai_Tap/Bai_Tap_Chuong_03.md)
- [BÀI TẬP CHƯƠNG 04: MÔ HÌNH HÓA MỨC CỔNG (GATE-LEVEL) VÀ LUỒNG DỮ LIỆU (DATAFLOW) (12 bài)](Bai_Tap/Bai_Tap_Chuong_04.md)
- [BÀI TẬP CHƯƠNG 05: MÔ HÌNH HÓA HÀNH VI CƠ BẢN — KHỐI THỦ TỤC, RẼ NHÁNH VÀ VÒNG LẶP (12 bài)](Bai_Tap/Bai_Tap_Chuong_05.md)
- [BÀI TẬP CHƯƠNG 06: PHÉP GÁN THỦ TỤC VÀ THIẾT KẾ MẠCH TUẦN TỰ CHUẨN VI MẠCH (12 bài)](Bai_Tap/Bai_Tap_Chuong_06.md)
- [BÀI TẬP CHƯƠNG 07: MÁY TRẠNG THÁI HỮU HẠN (FSM), BỘ NHỚ, FSMD VÀ ĐIỀU KHIỂN ĐƯỜNG ỐNG (18 bài)](Bai_Tap/Bai_Tap_Chuong_07.md)
- [BÀI TẬP CHƯƠNG 08: HÀM, TÁC VỤ, GIAO TIẾP TỆP VÀ KỸ THUẬT VIẾT TESTBENCH CHUYÊN NGHIỆP (12 bài)](Bai_Tap/Bai_Tap_Chuong_08.md)
- [BÀI TẬP CHƯƠNG 09: NGUYÊN TẮC TỔNG HỢP RTL, ĐỊNH THỜI CƠ BẢN (STA) VÀ CẦU NỐI SYSTEMVERILOG (12 bài)](Bai_Tap/Bai_Tap_Chuong_09.md)

## 3. [`Slide_Bai_Giang/`](Slide_Bai_Giang/) — Bộ Slide Bài giảng chi tiết (9 Chương · 126 slides)
Đầy đủ bản trình chiếu **PowerPoint (`.pptx`)** và bản đọc trực tiếp **Markdown (`.md`)** đồng bộ với giáo trình:
- **Chương 1** (18 slides): [PowerPoint (`.pptx`)](Slide_Bai_Giang/Slide_Chuong_01_Tong_Quan_Vi_Mach_Va_Verilog.pptx) · [Markdown (`.md`)](Slide_Bai_Giang/Slide_Chuong_01_Tong_Quan_Vi_Mach_Va_Verilog.md)
- **Chương 2** (16 slides): [PowerPoint (`.pptx`)](Slide_Bai_Giang/Slide_Chuong_02_Cau_Truc_Module_Phan_Cap_Va_Testbench.pptx) · [Markdown (`.md`)](Slide_Bai_Giang/Slide_Chuong_02_Cau_Truc_Module_Phan_Cap_Va_Testbench.md)
- **Chương 3** (15 slides): [PowerPoint (`.pptx`)](Slide_Bai_Giang/Slide_Chuong_03_Kieu_Du_Lieu_Toan_Tu_Va_Event_Queue.pptx) · [Markdown (`.md`)](Slide_Bai_Giang/Slide_Chuong_03_Kieu_Du_Lieu_Toan_Tu_Va_Event_Queue.md)
- **Chương 4** (13 slides): [PowerPoint (`.pptx`)](Slide_Bai_Giang/Slide_Chuong_04_Mo_Hinh_Hoa_Muc_Cong_Va_Luong_Du_Lieu.pptx) · [Markdown (`.md`)](Slide_Bai_Giang/Slide_Chuong_04_Mo_Hinh_Hoa_Muc_Cong_Va_Luong_Du_Lieu.md)
- **Chương 5** (13 slides): [PowerPoint (`.pptx`)](Slide_Bai_Giang/Slide_Chuong_05_Mo_Hinh_Hoa_Hanh_Vi_Co_Ban.pptx) · [Markdown (`.md`)](Slide_Bai_Giang/Slide_Chuong_05_Mo_Hinh_Hoa_Hanh_Vi_Co_Ban.md)
- **Chương 6** (13 slides): [PowerPoint (`.pptx`)](Slide_Bai_Giang/Slide_Chuong_06_Phep_Gan_Thu_Tuc_Va_Mach_Tuan_Tu.pptx) · [Markdown (`.md`)](Slide_Bai_Giang/Slide_Chuong_06_Phep_Gan_Thu_Tuc_Va_Mach_Tuan_Tu.md)
- **Chương 7** (14 slides): [PowerPoint (`.pptx`)](Slide_Bai_Giang/Slide_Chuong_07_May_Trang_Thai_Bo_Nho_Va_FSMD.pptx) · [Markdown (`.md`)](Slide_Bai_Giang/Slide_Chuong_07_May_Trang_Thai_Bo_Nho_Va_FSMD.md)
- **Chương 8** (12 slides): [PowerPoint (`.pptx`)](Slide_Bai_Giang/Slide_Chuong_08_Ham_Tac_Vu_IO_Va_Testbench.pptx) · [Markdown (`.md`)](Slide_Bai_Giang/Slide_Chuong_08_Ham_Tac_Vu_IO_Va_Testbench.md)
- **Chương 9** (12 slides): [PowerPoint (`.pptx`)](Slide_Bai_Giang/Slide_Chuong_09_Nguyen_Tac_Tong_Hop_RTL_Timing_Va_SV.pptx) · [Markdown (`.md`)](Slide_Bai_Giang/Slide_Chuong_09_Nguyen_Tac_Tong_Hop_RTL_Timing_Va_SV.md)

## 4. [`Thuc_Hanh/`](Thuc_Hanh/) — Hệ thống 10 Bài Lab Thực hành FPGA DE25-Standard (40 giờ)
Xem đề cương tổng quan tại [`Thuc_Hanh/README.md`](Thuc_Hanh/README.md):
- [Lab 00 – Tổng quan Kit FPGA DE25-Standard & Quy trình Thực hành](Thuc_Hanh/Lab_00_Tong_Quan_Kit_DE25_Va_Quy_Trinh_Thuc_Hanh.md)
- [Lab 01 – Luồng thiết kế FPGA & Mạch tổ hợp cơ bản](Thuc_Hanh/Lab_01_FPGA_Flow_Va_Mach_To_Hop.md)
- [Lab 02 – Mạch số học & Khối tổ hợp mở rộng](Thuc_Hanh/Lab_02_Mach_So_Hoc_Va_Khoi_To_Hop.md)
- [Lab 03 – Mạch tuần tự & Quản lý xung nhịp (Clock Enable)](Thuc_Hanh/Lab_03_Mach_Tuan_Tu_Va_Quan_Ly_Clock.md)
- [Lab 04 – Thiết kế Máy trạng thái hữu hạn (FSM)](Thuc_Hanh/Lab_04_Thiet_Ke_FSM.md)
- [Lab 05 – Thiết kế Datapath & Controller theo kiến trúc FSMD](Thuc_Hanh/Lab_05_Datapath_Va_Controller_FSMD.md)
- [Lab 06 – Điều chế độ rộng xung (PWM) & Điều khiển số](Thuc_Hanh/Lab_06_PWM_Va_Digital_Control.md)
- [Lab 07 – Thiết kế Bộ thu phát UART (8N1) & Bộ phân tích lệnh](Thuc_Hanh/Lab_07_Giao_Tiep_UART.md)
- [Lab 08 – Giao tiếp SPI Master & Đọc cảm biến ADC](Thuc_Hanh/Lab_08_Giao_Tiep_SPI_Va_ADC.md)
- [Lab 09 – Thiết kế Bộ nhớ ROM/RAM & Bộ đệm FIFO đồng bộ](Thuc_Hanh/Lab_09_Bo_Nho_Va_FIFO_Dong_Bo.md)
- [Lab 10 – Đồ án Capstone — Trạm đo và cảnh báo cảm biến mini](Thuc_Hanh/Lab_10_Capstone_Tram_Canh_Bao_Cam_Bien.md)
