# HỆ THỐNG BÀI TẬP THEO CHƯƠNG: VERILOG HDL (CHƯƠNG 1 – CHƯƠNG 9)

Thư mục tổng hợp trọn vẹn **112 bài tập** phân tầng **Phần A (Cốt lõi — bắt buộc)**, **Phần B (Nâng cao & Ứng dụng)** và **Phần C (Phân tích mã & Dự đoán dạng sóng)** xuyên suốt 9 chương lý thuyết.

> **Quy định tham số hóa cá nhân:** Các bài tập áp dụng cá nhân hóa theo 3 chữ số cuối MSSV (`D2, D1, D0`) và chuỗi định danh `ID_TAG = "<MSSV>_<HoTenKhongDau>"`; hướng dẫn biên dịch và kiểm chứng trên ModelSim xem tại [Phụ lục C](../Ly_Thuyet/Phu_Luc_C_Huong_Dan_ModelSim_Va_Danh_Muc_Ma_Nguon.md).

| Chương | Tập bài tập | Số bài | Chương lý thuyết tương ứng |
| :---: | :--- | :---: | :--- |
| **Chương 1** | [Bài tập Chương 1 — Tổng quan về quy trình thiết kế vi mạch và ngôn ngữ Verilog](Bai_Tap_Chuong_01.md) | 12 | [`Ly_Thuyet/Chuong_01_Tong_Quan_Vi_Mach_Va_Verilog.md`](../Ly_Thuyet/Chuong_01_Tong_Quan_Vi_Mach_Va_Verilog.md) |
| **Chương 2** | [Bài tập Chương 2 — Cấu trúc Module, phân cấp thiết kế và nhập môn Testbench](Bai_Tap_Chuong_02.md) | 12 | [`Ly_Thuyet/Chuong_02_Cau_Truc_Module_Phan_Cap_Va_Testbench.md`](../Ly_Thuyet/Chuong_02_Cau_Truc_Module_Phan_Cap_Va_Testbench.md) |
| **Chương 3** | [Bài tập Chương 3 — Kiểu dữ liệu, hệ thống toán tử và mô hình sự kiện mô phỏng](Bai_Tap_Chuong_03.md) | 10 | [`Ly_Thuyet/Chuong_03_Kieu_Du_Lieu_Toan_Tu_Va_Event_Queue.md`](../Ly_Thuyet/Chuong_03_Kieu_Du_Lieu_Toan_Tu_Va_Event_Queue.md) |
| **Chương 4** | [Bài tập Chương 4 — Mô hình hóa mức cổng (Gate-Level) và luồng dữ liệu (Dataflow)](Bai_Tap_Chuong_04.md) | 12 | [`Ly_Thuyet/Chuong_04_Mo_Hinh_Hoa_Muc_Cong_Va_Luong_Du_Lieu.md`](../Ly_Thuyet/Chuong_04_Mo_Hinh_Hoa_Muc_Cong_Va_Luong_Du_Lieu.md) |
| **Chương 5** | [Bài tập Chương 5 — Mô hình hóa hành vi cơ bản — Khối thủ tục, rẽ nhánh và vòng lặp](Bai_Tap_Chuong_05.md) | 12 | [`Ly_Thuyet/Chuong_05_Mo_Hinh_Hoa_Hanh_Vi_Co_Ban.md`](../Ly_Thuyet/Chuong_05_Mo_Hinh_Hoa_Hanh_Vi_Co_Ban.md) |
| **Chương 6** | [Bài tập Chương 6 — Phép gán thủ tục và thiết kế mạch tuần tự chuẩn vi mạch](Bai_Tap_Chuong_06.md) | 12 | [`Ly_Thuyet/Chuong_06_Phep_Gan_Thu_Tuc_Va_Mach_Tuan_Tu.md`](../Ly_Thuyet/Chuong_06_Phep_Gan_Thu_Tuc_Va_Mach_Tuan_Tu.md) |
| **Chương 7** | [Bài tập Chương 7 — Máy trạng thái hữu hạn (FSM), bộ nhớ, FSMD và điều khiển đường ống](Bai_Tap_Chuong_07.md) | 18 | [`Ly_Thuyet/Chuong_07_May_Trang_Thai_Bo_Nho_Va_FSMD.md`](../Ly_Thuyet/Chuong_07_May_Trang_Thai_Bo_Nho_Va_FSMD.md) |
| **Chương 8** | [Bài tập Chương 8 — Hàm, tác vụ, giao tiếp tệp và kỹ thuật viết Testbench chuyên nghiệp](Bai_Tap_Chuong_08.md) | 12 | [`Ly_Thuyet/Chuong_08_Ham_Tac_Vu_IO_Va_Testbench.md`](../Ly_Thuyet/Chuong_08_Ham_Tac_Vu_IO_Va_Testbench.md) |
| **Chương 9** | [Bài tập Chương 9 — Nguyên tắc tổng hợp RTL, định thời cơ bản (STA) và cầu nối SystemVerilog](Bai_Tap_Chuong_09.md) | 12 | [`Ly_Thuyet/Chuong_09_Nguyen_Tac_Tong_Hop_RTL_Timing_Va_SV.md`](../Ly_Thuyet/Chuong_09_Nguyen_Tac_Tong_Hop_RTL_Timing_Va_SV.md) |

## Khung Đánh giá Chung (Rubric Thang 10 Điểm)

| Tiêu chí đánh giá | Trọng số | Yêu cầu đạt mức tối đa |
| :--- | :---: | :--- |
| **1. Đúng chức năng & Kiểm chứng** | **4.0 đ** | Mô phỏng sạch `Errors: 0, Warnings: 0` (trừ tệp phản mẫu `_bug`); Testbench tự kiểm tra đạt `err_cnt = 0` trên mọi ca biên và ca ngẫu nhiên. |
| **2. Chuẩn mã RTL & Tổng hợp** | **2.5 đ** | Dùng đúng `` `default_nettype none ``, phân tách đúng `=` (tổ hợp) và `<=` (tuần tự), không phát sinh Latch ngoài ý muốn, không đa nguồn lái. |
| **3. Phân tích & Báo cáo giấy A4** | **2.0 đ** | Trình bày rõ bảng chân trị, sơ đồ mạch/FSM, tính toán định thời/số học và nhận xét dạng sóng khớp log mô phỏng. |
| **4. Cá nhân hóa MSSV & Quy ước đặt tên** | **1.5 đ** | Áp dụng đúng tham số theo 3 chữ số cuối MSSV (`D2, D1, D0`), in đủ `ID_TAG` và đặt tên tệp/module theo quy ước giáo trình. |
