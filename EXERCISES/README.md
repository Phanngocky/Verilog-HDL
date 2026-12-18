# Thư mục Bài tập (`EXERCISES/`) — Hệ thống Bài tập Theo Chương (Chương 1–9)

Thư mục tổng hợp nguyên vẹn phần **Câu hỏi ôn tập và Bài tập thực hành** được trích xuất từ từng chương trong [`THEORY/`](../THEORY/README.md), giúp người học và giảng viên dễ giao bài, theo dõi và nộp bài tập theo từng tuần học.

> **Lưu ý quy định tham số hóa cá nhân:** Các bài tập yêu cầu cá nhân hóa theo 3 chữ số cuối MSSV (`D2, D1, D0`) và chuỗi `ID_TAG = "<MSSV>_<HoTenKhongDau>"`; quy chuẩn biên dịch và kiểm chứng trên ModelSim 20.1 xem tại [Phụ lục C](../THEORY/phu-luc-c-huong-dan-modelsim-va-danh-muc-ma-nguon.md).

## Danh mục Bài tập Chương 1 – Chương 9

| Chương | Tệp Bài tập | Số bài | Chương Lý thuyết tương ứng | Mã nguồn mẫu |
| :---: | :--- | :---: | :--- | :--- |
| **Chương 1** | [Bài tập Chương 1 — Tổng quan về Quy trình Thiết kế Vi mạch & Ngôn ngữ Verilog](bai-tap-chuong-01.md) | 12 | [`THEORY/chuong-01-tong-quan-vi-mach-va-verilog.md`](../THEORY/chuong-01-tong-quan-vi-mach-va-verilog.md) | [`src/ch01/`](../src/ch01/) |
| **Chương 2** | [Bài tập Chương 2 — Cấu trúc Module, Phân cấp Thiết kế & Nhập môn Testbench](bai-tap-chuong-02.md) | 12 | [`THEORY/chuong-02-cau-truc-module-phan-cap-va-testbench.md`](../THEORY/chuong-02-cau-truc-module-phan-cap-va-testbench.md) | [`src/ch02/`](../src/ch02/) |
| **Chương 3** | [Bài tập Chương 3 — Kiểu dữ liệu, Toán tử & Mô hình Sự kiện Mô phỏng](bai-tap-chuong-03.md) | 10 | [`THEORY/chuong-03-kieu-du-lieu-toan-tu-va-event-queue.md`](../THEORY/chuong-03-kieu-du-lieu-toan-tu-va-event-queue.md) | [`src/ch03/`](../src/ch03/) |
| **Chương 4** | [Bài tập Chương 4 — Mô hình hóa Mức cổng & Luồng dữ liệu](bai-tap-chuong-04.md) | 12 | [`THEORY/chuong-04-mo-hinh-hoa-muc-cong-va-luong-du-lieu.md`](../THEORY/chuong-04-mo-hinh-hoa-muc-cong-va-luong-du-lieu.md) | [`src/ch04/`](../src/ch04/) |
| **Chương 5** | [Bài tập Chương 5 — Mô hình hóa Hành vi Cơ bản: Khối thủ tục, Rẽ nhánh & Vòng lặp](bai-tap-chuong-05.md) | 12 | [`THEORY/chuong-05-mo-hinh-hoa-hanh-vi-co-ban.md`](../THEORY/chuong-05-mo-hinh-hoa-hanh-vi-co-ban.md) | [`src/ch05/`](../src/ch05/) |
| **Chương 6** | [Bài tập Chương 6 — Phép gán Thủ tục & Thiết kế Mạch Tuần tự chuẩn Vi mạch](bai-tap-chuong-06.md) | 12 | [`THEORY/chuong-06-phep-gan-thu-tuc-va-mach-tuan-tu.md`](../THEORY/chuong-06-phep-gan-thu-tuc-va-mach-tuan-tu.md) | [`src/ch06/`](../src/ch06/) |
| **Chương 7** | [Bài tập Chương 7 — Máy Trạng thái Hữu hạn (FSM), Bộ nhớ & Kiến trúc FSMD](bai-tap-chuong-07.md) | 18 | [`THEORY/chuong-07-may-trang-thai-bo-nho-va-fsmd.md`](../THEORY/chuong-07-may-trang-thai-bo-nho-va-fsmd.md) | [`src/ch07/`](../src/ch07/) |
| **Chương 8** | [Bài tập Chương 8 — Hàm, Tác vụ, File I/O & Kỹ thuật Viết Testbench Chuyên nghiệp](bai-tap-chuong-08.md) | 12 | [`THEORY/chuong-08-ham-tac-vu-io-va-testbench.md`](../THEORY/chuong-08-ham-tac-vu-io-va-testbench.md) | [`src/ch08/`](../src/ch08/) |
| **Chương 9** | [Bài tập Chương 9 — Nguyên tắc Tổng hợp RTL, Định thời Cơ bản (STA) & Cầu nối SystemVerilog](bai-tap-chuong-09.md) | 12 | [`THEORY/chuong-09-nguyen-tac-tong-hop-rtl-timing-va-sv.md`](../THEORY/chuong-09-nguyen-tac-tong-hop-rtl-timing-va-sv.md) | [`src/ch09/`](../src/ch09/) |

**Tổng cộng:** **112 bài tập & câu hỏi phân tích** phân tầng **Phần A (Cốt lõi — bắt buộc)**, **Phần B (Nâng cao & Ứng dụng)** và **Phần C (Phân tích mã nguồn & Suy luận dạng sóng)** xuyên suốt 9 chương.

## Khung Đánh giá Chung (Rubric Thang 10 Điểm)

| Tiêu chí đánh giá | Trọng số | Yêu cầu đạt mức tối đa |
| :--- | :---: | :--- |
| **1. Đúng chức năng & Kiểm chứng** | **4.0 đ** | Mô phỏng sạch `Errors: 0, Warnings: 0`; Testbench tự kiểm tra đạt `err_cnt = 0` trên mọi ca biên và ca ngẫu nhiên. |
| **2. Chuẩn mã RTL & Tổng hợp** | **2.5 đ** | Dùng đúng `` `default_nettype none ``, phân tách đúng `=` (tổ hợp) và `<=` (tuần tự), không phát sinh Latch ngoài ý muốn, không đa nguồn lái. |
| **3. Phân tích & Báo cáo giấy A4** | **2.0 đ** | Trình bày rõ bảng chân trị, sơ đồ mạch/FSM, tính toán định thời/số học và nhận xét dạng sóng khớp log mô phỏng. |
| **4. Cá nhân hóa MSSV & Quy ước đặt tên** | **1.5 đ** | Áp dụng đúng tham số theo 3 chữ số cuối MSSV (`D2, D1, D0`), in đủ `ID_TAG` và đặt tên tệp/module theo quy ước giáo trình. |
