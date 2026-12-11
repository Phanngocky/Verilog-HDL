# GIÁO TRÌNH & HỆ THỐNG BÀI TẬP: THIẾT KẾ HỆ THỐNG SỐ VÀ VI MẠCH VỚI VERILOG HDL

Kho học liệu học phần **Thiết kế Hệ thống Số và Vi mạch với Verilog HDL (`IEEE 1364-2001/2005`)** dành cho người học khối ngành Kỹ thuật Điện – Điện tử, Điện tử – Viễn thông và Thiết kế Vi mạch — gồm **9 Chương lý thuyết (40 giờ lên lớp)** kèm **3 Phụ lục tra cứu** và **9 Tập bài tập theo chương (112 bài tập cá nhân hóa theo MSSV)**.

> **Quy chuẩn kiểm chứng học phần:** Mọi thiết kế RTL và Testbench tuân thủ chuẩn **Verilog-2001/2005** (bọc `` `timescale 1ns/1ps `` và `` `default_nettype none `` / `` `default_nettype wire ``), biên dịch trên **ModelSim / Questa** với cờ `vlog -vlog01compat -lint` đạt `Errors: 0, Warnings: 0`, chuẩn hóa `$timeformat(-9, 0, " ns", 7);` và tự kiểm tra bằng `err_cnt` với toán tử `!==`.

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

## 2. [`Bai_Tap/`](Bai_Tap/) — Hệ thống bài tập theo từng chương (Chương 1 – Chương 9 · 112 bài)
Chứa trọn vẹn **9 tập bài tập tách riêng** (gồm Phần A Cốt lõi bắt buộc, Phần B Nâng cao và Phần C Phân tích mã / Dạng sóng):
- [BÀI TẬP CHƯƠNG 01: TỔNG QUAN VỀ QUY TRÌNH THIẾT KẾ VI MẠCH VÀ NGÔN NGỮ VERILOG (12 bài)](Bai_Tap/Bai_Tap_Chuong_01.md)
- [BÀI TẬP CHƯƠNG 02: CẤU TRÚC MODULE, PHÂN CẤP THIẾT KẾ VÀ NHẬP MÔN TESTBENCH (12 bài)](Bai_Tap/Bai_Tap_Chuong_02.md)
- [BÀI TẬP CHƯƠNG 03: KIỂU DỮ LIỆU, HỆ THỐNG TOÁN TỬ VÀ MÔ HÌNH SỰ KIỆN MÔ PHỎNG (10 bài)](Bai_Tap/Bai_Tap_Chuong_03.md)
- [BÀI TẬP CHƯƠNG 04: MÔ HÌNH HÓA MỨC CỔNG (GATE-LEVEL) VÀ LUỒNG DỮ LIỆU (DATAFLOW) (12 bài)](Bai_Tap/Bai_Tap_Chuong_04.md)
- [BÀI TẬP CHƯƠNG 05: MÔ HÌNH HÓA HÀNH VI CƠ BẢN — KHỐI THỦ TỤC, RẼ NHÁNH VÀ VÒNG LẶP (12 bài)](Bai_Tap/Bai_Tap_Chuong_05.md)
- [BÀI TẬP CHƯƠNG 06: PHÉP GÁN THỦ TỤC VÀ THIẾT KẾ MẠCH TUẦN TỰ CHUẨN VI MẠCH (12 bài)](Bai_Tap/Bai_Tap_Chuong_06.md)
- [BÀI TẬP CHƯƠNG 07: MÁY TRẠNG THÁI HỮU HẠN (FSM), BỘ NHỚ, FSMD VÀ ĐIỀU KHIỂN ĐƯỜNG ỐNG (18 bài)](Bai_Tap/Bai_Tap_Chuong_07.md)
- [BÀI TẬP CHƯƠNG 08: HÀM, TÁC VỤ, GIAO TIẾP TỆP VÀ KỸ THUẬT VIẾT TESTBENCH CHUYÊN NGHIỆP (12 bài)](Bai_Tap/Bai_Tap_Chuong_08.md)
- [BÀI TẬP CHƯƠNG 09: NGUYÊN TẮC TỔNG HỢP RTL, ĐỊNH THỜI CƠ BẢN (STA) VÀ CẦU NỐI SYSTEMVERILOG (12 bài)](Bai_Tap/Bai_Tap_Chuong_09.md)
