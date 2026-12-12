---
marp: true
theme: default
paginate: true
size: 16:9
header: "Thiết kế Hệ thống Số & Vi mạch với Verilog HDL | Chương 3"
footer: "GV: Phan Ngọc Kỳ — Chuẩn IEEE 1364-2001/2005 — Kit FPGA DE25-Standard (Intel Agilex 5)"
style: |
  section {
    font-family: 'Segoe UI', 'Calibri', sans-serif;
    background-color: #F8FAFC;
    color: #0F172A;
    font-size: 21px;
  }
  h1, h2, h3 {
    color: #0F2B46;
  }
  code {
    background-color: #E2E8F0;
    color: #0F172A;
    padding: 2px 5px;
    border-radius: 4px;
  }
  pre {
    background-color: #0F172A;
    color: #E2E8F0;
    border-radius: 8px;
    font-size: 15px;
  }
  table {
    font-size: 16px;
    width: 100%;
  }
  th {
    background-color: #0F2B46;
    color: #FFFFFF;
  }
---

<!-- _class: lead -->
# CHƯƠNG 3
## KIỂU DỮ LIỆU, HỆ THỐNG TOÁN TỬ & MÔ HÌNH SỰ KIỆN MÔ PHỎNG

- **Giảng viên:** Phan Ngọc Kỳ
- **Học phần:** Thiết kế Hệ thống Số & Vi mạch với Verilog HDL
- **Chuẩn ngôn ngữ:** IEEE 1364-2001 / IEEE 1364-2005
- **Công cụ kiểm chứng & triển khai:** ModelSim 20.1, Intel Quartus Prime Pro, Kit DE25-Standard


---

## Chuẩn Đầu ra & Trọng tâm Chương 3

1. **Hệ 4 giá trị & Hằng số:** Hiểu ý nghĩa vật lý của 0, 1, X, Z; viết chính xác hằng số có kích thước, có dấu và nắm quy tắc cắt/mở rộng bit.
2. **Net vs Variable:** Phân biệt bản chất dây dẫn vật lý (wire) với biến thủ tục (reg, integer) — phá bỏ ngộ nhận reg luôn là Flip-Flop.
3. **Vector, +: & Mảng 2D:** Thành thạo cắt lát bit chỉ số trượt [base +: WIDTH] tổng hợp được và khai báo khối thanh ghi 2 chiều Verilog-2001.
4. **Toán tử & Kỷ luật Bit:** Ánh xạ đúng toán tử rút gọn, dịch số học >>>, ghép bit {}, mở rộng dấu; tránh lỗi độ rộng tự xác định và trộn dấu.
5. **Stratified Event Queue:** Nắm rõ 4 vùng sự kiện (Active, Inactive, NBA Update, Monitor) để lý giải chính xác thứ tự cập nhật trong mô phỏng.

---

## Định danh, Từ khóa, Hệ 4 Giá trị và `default_nettype none

### Quy chuẩn Cú pháp Verilog-2001

- **Phân biệt hoa/thường:** clk, CLK và Clk là 3 tín hiệu hoàn toàn khác nhau.
- **Chặn dây ngầm 1-bit:** Đặt `default_nettype none ở đầu tệp RTL (và `default_nettype wire ở cuối tệp) để phát hiện ngay lỗi gõ nhầm tên tín hiệu.
- **Tách bạch chuẩn 1995 / 2001:** Dùng 103 từ khóa chuẩn IEEE 1364-2001/2005, không trộn từ khóa SystemVerilog (logic, bit, enum).

### Ý nghĩa Phần cứng của 4 Trạng thái Logic

- **0 (Low) & 1 (High):** Hai mức điện áp xác định nối GND và VDD.
- **X (Unknown / Contention):** Chưa khởi tạo Reset, xung đột hai nguồn lái ngược nhau, hoặc vi phạm định thời Setup/Hold.
- **Z (High-Impedance):** Trạng thái thả nổi ngắt kết nối (cổng ba trạng thái bufif tại biên I/O Pad).

> **Nguyên tắc kiểm tra X/Z:** Toán tử == trả về X nếu toán hạng chứa X/Z (nhánh if coi X là sai!). Trong Testbench, luôn dùng === và !== để so sánh chính xác cả 4 giá trị.

---

## Giải phẫu Hằng số Verilog-2001, Mở rộng Trái & Cắt Bit

![w:880 center](../Ly_Thuyet/assets/ch03/fig03_07_literal_anatomy.png)

*Hình 3.4: Cấu trúc [sign][size]'[s]<base><number>, quy tắc điền trái (0/x/z), cắt bit cao và vị trí đặt dấu âm.*


> **Hai lỗi cú pháp phổ biến:** Hằng số không ghi kích thước ('b1 hay số nguyên 5) mặc định rộng 32-bit; dấu âm bắt buộc đặt TRƯỚC size (-6'sd9 đúng, 8'd-4 lỗi cú pháp).

---

## Đối chiếu Nhóm Đường dây (Net) và Nhóm Biến Thủ tục (Variable)

| Kiểu dữ liệu | Nhóm | Nguồn lái hợp lệ | Ý nghĩa phần cứng & Phạm vi dùng |
| :--- | :--- | :--- | :--- |
| wire | Net | assign, cổng nguyên thủy, output module con | Dây dẫn vật lý nối giữa các khối; không tự lưu trạng thái. |
| wand / wor | Net | Nhiều nguồn lái dây chập (wired-AND/OR) | Chỉ dùng mô hình bus đặc thù; tránh trong RTL ASIC/FPGA. |
| reg | Variable | Bên trong khối always hoặc initial | Biến giữ giá trị giữa các lần gán thủ tục; sinh tổ hợp trong always @(*) và Flip-Flop trong always @(posedge clk). |
| integer | Variable | Khối always / initial (32-bit có dấu) | Chủ yếu dùng làm biến đếm vòng lặp for hoặc tính toán trong Testbench. |
| time / real | Variable | Khối initial / task (64-bit / số thực) | CHỈ DÙNG TRONG TESTBENCH để đo thời gian và kiểm chứng; không tổng hợp. |

> **Gỡ bỏ ngộ nhận kinh điển:** Từ khóa reg trong Verilog KHÔNG đồng nghĩa với Flip-Flop! Chính danh sách độ nhạy (@(*) hay @(posedge i_clk)) mới quyết định mạch tổ hợp hay thanh ghi.

---

## Cắt lát Bit Chỉ số Trượt (+:) và Khối Thanh ghi 2 Chiều

![w:880 center](../Ly_Thuyet/assets/ch03/fig03_08_array_part_select.png)

*Hình 3.5: Cắt byte tổng hợp được pkt[byte_sel*8 +: 8] và tổ chức khối thanh ghi 2 chiều reg [7:0] mem2d[0:1][0:3].*


> **Điểm cần chú ý về mảng trong Verilog-2001:** Cú pháp [base +: W] có độ rộng W là hằng số nên tổng hợp chuẩn thành MUX; mảng 2 chiều phải ghi đủ [min:max] và không truyền trực tiếp cả mảng qua danh sách cổng.

---

## Ánh xạ Phần cứng của Bốn Nhóm Toán tử RTL Thực tiễn

![w:880 center](../Ly_Thuyet/assets/ch03/fig03_09_operators_hardware.png)

*Hình 3.6: Cây XOR rút gọn (^tx_byte), dịch phải số học >>> vs logic >>, đóng gói bus UART {} và mở rộng dấu {N{}} + MUX 2:1.*


> **Chi phí phần cứng bằng 0 cổng logic:** Phép ghép bus {}, lặp bit {N{}}, cắt lát bit hằng và dịch bit theo hằng số 2^k chỉ là nối lại dây dẫn (routing) — không tiêu tốn cổng logic hay LUT.

---

## So sánh Nhóm Toán tử Logic, Thao tác Bit, Rút gọn và So sánh

| Cặp toán tử | Kết quả trả về | Ví dụ (a = 4'b1010, b = 4'b0101) | Lưu ý thiết kế RTL |
| :--- | :--- | :--- | :--- |
| & (Bitwise) vs && (Logical) | Vector N-bit vs 1-bit (0/1/x) | a & b = 4'b0000  |  a && b = 1'b1 | Dùng &&, ||, ! cho điều kiện if; dùng &, |, ~ cho cổng logic trên bus. |
| ~ (Bitwise) vs ! (Logical) | Đảo từng bit vs Phủ định logic | ~a = 4'b0101  |  !a = 1'b0 | Lỗi dùng ! thay cho ~ trên bus 8-bit sẽ nén cả bus về 1 bit! |
| == vs === (Case Equality) | 1-bit (có thể X) vs 1-bit (chỉ 0/1) | 4'b1x == 4'b1x → X  |  === → 1 | == tổng hợp được (RTL); === và !== chỉ dùng trong Testbench. |
| ^a (Reduction XOR) | 1-bit (XOR mọi bit trong bus) | ^4'b1010 = 1^0^1^0 = 1'b0 | Tạo cây tính bit chẵn lẻ (Parity Tree) gọn gàng không cần vòng for. |
| >> vs >>> (Dịch phải) | Chèn 0 bên trái vs Chèn bit dấu | (-8'sd16) >> 2 = +60  |  >>> 2 = -4 | >>> chỉ giữ dấu khi biến khai báo kèm từ khóa signed. |

> **Thứ tự ưu tiên toán tử:** Luôn dùng ngoặc đơn () tường minh khi kết hợp toán tử dịch (<<, >>), cộng (+) và bitwise (&, |, ^) để tránh hiểu nhầm độ ưu tiên.

---

## Phân tích Lỗi Độ rộng Tự xác định và Trộn Kiểu Signed/Unsigned

![w:880 center](../Ly_Thuyet/assets/ch03/fig03_10_rtl_errors_bitview.png)

*Hình 3.7: Cắt mất bit nhớ trong |(x4 + y4) và hiện tượng ép kiểu sang unsigned khi so sánh (s_neg3 < u_pos2).*


> **Quy tắc cốt lõi về biểu thức có dấu (IEEE 1364):** Chỉ cần MỘT toán hạng không dấu xuất hiện trong phép toán, toàn bộ biểu thức bị ép về UNSIGNED! Cách sửa: $signed({1'b0, u_pos}) để bảo toàn dấu dương.

---

## Các Chỉ thị Biên dịch (`timescale, `define, `ifdef) và $clog2

### ex02_types_and_ops.v — Chuyển mã Binary ↔ Gray & $clog2

```verilog
`timescale 1ns/1ps
`default_nettype none

module mem_addr_width #(
    parameter DEPTH = 16
)(
    input  wire [(DEPTH<=1 ? 1 : $clog2(DEPTH))-1:0] i_addr,
    input  wire [3:0] i_bin,
    output wire [3:0] o_gray
);
    // Chuyen nhi phan sang ma Gray (1 dong Dataflow):
    // Gray = Bin ^ (Bin >> 1)
    assign o_gray = i_bin ^ (i_bin >> 1);
endmodule

`default_nettype wire
```

### 4 chỉ thị biên dịch thường dùng nhất

- **`timescale <unit>/<prec>:** Ấn định đơn vị thời gian mô phỏng (#1 = 1 ns) và độ phân giải làm tròn (1 ps).
- **`default_nettype none:** Đặt đầu tệp RTL để cấm sinh implicit wire 1-bit; khôi phục `default_nettype wire ở cuối tệp.
- **`define / `ifdef / `endif:** Định nghĩa macro toàn cục hoặc biên dịch có điều kiện (chuyển giữa mô phỏng nhanh và chạy thật trên kit).
- **Hàm $clog2(N) (Verilog-2005):** Tính trần log2(N) lúc biên dịch; nhớ bảo vệ ca biên DEPTH <= 1 vì $clog2(1) = 0.

> **Phân biệt `define và localparam:** `define có phạm vi toàn cục dễ gây xung đột tên giữa các tệp; trong thiết kế module ưu tiên dùng parameter / localparam.

---

## Bốn Vùng Sự kiện trong Stratified Event Queue (IEEE 1364)

![w:880 center](../Ly_Thuyet/assets/ch03/fig03_event_queue_4regions.png)

*Hình 3.8: Trình tự xử lý 4 vùng sự kiện (Active → Inactive → NBA Update → Monitor) và vòng lặp phản hồi trong cùng mốc t.*


> **Nền tảng cho Chương 6:** Blocking (=) và $display chạy ngay ở Vùng 1 (Active); Non-blocking (<=) chỉ ghi vế trái ở Vùng 3 (NBA Update); $strobe và $monitor đọc giá trị ổn định cuối mốc t tại Vùng 4 (Monitor).

---

## Diễn biến Chi tiết Event Queue tại Cạnh lên t = 15 ns

![w:880 center](../Ly_Thuyet/assets/ch03/fig03_11_event_queue_timeline.png)

*Hình 3.9: Dạng sóng pipe2_and_demo và giá trị o_q1 quan sát được tại từng vùng Active, Inactive, NBA Update và Monitor.*


> **Kết quả thực nghiệm trên ModelSim:** Tại đúng mốc 15 ns, $display (Active) và #0 $display (Inactive) vẫn in o_q1 = 0, trong khi $strobe (Monitor) in o_q1 = 1 vì NBA đã cập nhật xong.

---

## Bộ Ví dụ Thực hành & Kịch bản Tự động run_all_ch03.do

### src/ch03/run_all_ch03.do — 4 bộ kiểm chứng Chương 3

```tcl
if {[file exists work]} { vdel -lib work -all }
vlib work

# Bien dich 4 bo vi du chuan Verilog-2001/2005 (0 Errors, 0 Warnings)
vlog -vlog01compat -lint ex01_literals_and_arrays.v tb_ex01_literals_and_arrays.v
vlog -vlog01compat -lint ex02_operators_and_gray.v  tb_ex02_operators_and_gray.v
vlog -vlog01compat -lint ex03_event_queue_demo.v    tb_ex03_event_queue_demo.v
vlog -vlog01compat -lint ex04_bcd_to_excess3.v      tb_ex04_bcd_to_excess3.v

vsim -c -do "onfinish stop; run -all; quit -f" work.tb_ex01_literals_and_arrays
vsim -c -do "onfinish stop; run -all; quit -f" work.tb_ex02_operators_and_gray
vsim -c -do "onfinish stop; run -all; quit -f" work.tb_ex03_event_queue_demo
vsim -c -do "onfinish stop; run -all; quit -f" work.tb_ex04_bcd_to_excess3
```

### Các mạch ứng dụng kiểm chứng trong Chương 3

- **ex01_literals_and_arrays:** Kiểm chứng hằng có dấu, cắt lát bit +: và truy cập mảng 2 chiều mem2d.
- **ex02_operators_and_gray:** Chuyển đổi Binary ↔ Gray 4-bit, dịch số học >>>, và so sánh signed/unsigned đúng chuẩn.
- **ex03_event_queue_demo:** Thực nghiệm 4 vùng sự kiện Active / Inactive / NBA / Monitor tại t = 15 ns.
- **ex04_bcd_to_excess3:** Mạch chuyển mã BCD sang Excess-3 kết hợp phát hiện lỗi mã BCD không hợp lệ (> 9).

> **Đạt chuẩn kiểm định:** Cả 4 bộ thiết kế biên dịch sạch 0 Errors, 0 Warnings với cờ -vlog01compat -lint trên ModelSim 20.1.

---

## Sáu Nguyên tắc Cốt lõi Chương 3

1. **Khóa implicit wire:** Luôn khai báo `default_nettype none ở đầu tệp và `default_nettype wire ở cuối tệp RTL.
2. **Ghi rõ kích thước hằng:** Viết tường minh số bit và cơ số (VD: 4'd0, -6'sd9); tránh hằng 32-bit không kích thước.
3. **Hiểu đúng wire vs reg:** wire là đường dây nối liên tục; reg là biến gán trong khối thủ tục — không mặc định là Flip-Flop.
4. **Trượt bit bằng +::** Dùng [idx*W +: W] khi cắt lát bus theo chỉ số biến; không đặt biến ở cả hai cận [msb:lsb].
5. **Kỷ luật Bit & Dấu:** Mở rộng bit trước khi cộng trong phép rút gọn; dùng $signed({1'b0, u}) khi trộn signed/unsigned.
6. **Tư duy 4 vùng Event:** Phân biệt thời điểm đọc/ghi của Active, Inactive, NBA Update và Monitor khi phân tích dạng sóng.

---

## Thảo luận trên Lớp & Hệ thống Bài tập Chương 3

### Câu hỏi thảo luận nhanh tại lớp

- **Câu hỏi 1:** Với x4 = 4'd15 và y4 = 4'd1, vì sao biểu thức |(x4 + y4) cho kết quả 0 thay vì 1? Viết lại cách sửa ngắn gọn nhất.
- **Câu hỏi 2:** Cho reg signed [3:0] a = -4'sd3; và reg [3:0] b = 4'd2;. Biểu thức (a < b) trả về 0 hay 1? Giải thích cơ chế ép kiểu.
- **Câu hỏi 3:** Tại cùng mốc t = 15 ns khi q <= 1'b1; vừa được thực thi, $display(q) và $strobe(q) in ra gì?

### Hệ thống Bài tập Về nhà

- **Tài liệu tách riêng:** Xem đầy đủ 10 bài tại Bai_Tap/Bai_Tap_Chuong_03.md (cá nhân hóa theo D2, D1, D0).
- **Phần A — Cốt lõi (Bài 3.1 – 3.5):** Bắt lỗi cú pháp dữ liệu & toán tử, biểu diễn hằng số bù 2, chuyển đổi Binary ↔ Gray tham số hóa, cắt lát byte bằng +:.
- **Phần B — Nâng cao (Bài 3.6 – 3.8 & Câu 3.1–3.2):** Mạch ALU số học có dấu bảo vệ tràn, phân tích mảng 2D, dự đoán dạng sóng Event Queue trên giấy trước khi chạy ModelSim.

> **Yêu cầu nộp bài & kiểm chứng:** Biên dịch sạch vlog -vlog01compat -lint đạt 0 Errors, 0 Warnings; chạy tự động bằng kịch bản .do và đính kèm ảnh dạng sóng ModelSim.
