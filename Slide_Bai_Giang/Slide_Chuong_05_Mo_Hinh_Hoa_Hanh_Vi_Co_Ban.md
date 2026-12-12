---
marp: true
theme: default
paginate: true
size: 16:9
header: "Thiết kế Hệ thống Số & Vi mạch với Verilog HDL | Chương 5"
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
# CHƯƠNG 5
## MÔ HÌNH HÓA HÀNH VI CƠ BẢN: KHỐI THỦ TỤC, RẼ NHÁNH & VÒNG LẶP

- **Giảng viên:** Phan Ngọc Kỳ
- **Học phần:** Thiết kế Hệ thống Số & Vi mạch với Verilog HDL
- **Chuẩn ngôn ngữ:** IEEE 1364-2001 / IEEE 1364-2005
- **Công cụ kiểm chứng & triển khai:** ModelSim 20.1, Intel Quartus Prime Pro, Kit DE25-Standard


---

## Chuẩn Đầu ra & Trọng tâm Chương 5

1. **initial vs always:** Phân biệt rõ khối chạy 1 lần (Testbench) với khối lặp theo sự kiện (RTL); dùng always @(*) chống Mismatch và Zero-delay Loop.
2. **Tuần tự vs Song song:** Phân tích chính xác luồng thời gian của begin...end, fork...join và kỹ thuật ngắt khẩn cấp disable <tên_khối> làm Timeout.
3. **if-else-if vs case:** Ánh xạ phần cứng giữa chuỗi MUX ưu tiên và MUX song song; chọn casez an toàn và lý giải vì sao hạn chế casex.
4. **4 Vòng lặp Verilog:** Hiểu bản chất trải phẳng tĩnh (Loop Unrolling) của for trong RTL và dùng đúng repeat, while, forever trong Testbench.
5. **Nâng cấp MCU ALU BCD:** Chuyển đổi MCU ALU sang Behavioral, tích hợp thuật toán Double Dabble hiển thị thập phân 3 LED 7 đoạn (000..225).

---

## So sánh Cơ chế Thực thi: Khối initial vs Khối always

![w:880 center](../Ly_Thuyet/assets/ch05/fig05_01_initial_vs_always.png)

*Hình 5.1: Khối initial chạy đúng 1 lần rồi ngừng (Testbench); khối always lặp vô hạn mỗi khi có sự kiện trong danh sách độ nhạy.*


> **Cảnh báo treo trình mô phỏng (Zero-delay Loop):** Khối always không có danh sách độ nhạy và không có trễ # (VD: always a = ~a;) sẽ lặp vô hạn tại t = 0 làm treo cứng ModelSim!

---

## Luồng Thời gian: begin...end vs fork...join & disable <tên_khối>

![w:880 center](../Ly_Thuyet/assets/ch05/fig05_03_begin_end_vs_fork_join.png)

*Hình 5.2: begin...end cộng dồn độ trễ nối tiếp; fork...join chạy song song và thoát tại nhánh chậm nhất; disable cắt toàn bộ khối đặt tên.*


> **Ứng dụng thực tế trong Testbench:** Kết hợp fork : watchdog_blk với disable watchdog_blk để tạo bộ định thời Timeout — ngăn Testbench bị treo vô tận khi DUT không phản hồi cờ bắt tay.

---

## if-else-if (Chuỗi MUX Ưu tiên) vs case (Bộ chọn Kênh Song song)

![w:880 center](../Ly_Thuyet/assets/ch05/fig05_04_if_priority_vs_case_parallel.png)

*Hình 5.4: Chuỗi MUX 2:1 nối tiếp từ if-else-if (trễ không đều) đối chiếu với bộ chọn MUX 4:1 song song cân bằng trễ từ case.*


> **Phòng tránh suy diễn Latch ngoài ý muốn:** Trong always @(*), mọi biến ngõ ra bắt buộc được gán trên MỌI đường nhánh: viết đủ else cho if, đủ default cho case, hoặc gán giá trị mặc định ngay đầu khối always @(*).

---

## Tại sao Khuyên dùng casez và Hạn chế Dùng casex trong RTL?

![w:880 center](../Ly_Thuyet/assets/ch05/fig05_05_casez_vs_casex.png)

*Hình 5.5: casez giữ nguyên khả năng phát hiện bit lỗi X rơi về default; casex coi cả X là don't-care nên âm thầm che giấu lỗi thiết kế.*


> **Quy ước viết bảng đối sánh don't-care:** Luôn dùng ký tự '?' (dễ đọc hơn chữ 'z') trong mẫu của casez (VD: 4'b1???) để mô tả bộ mã hóa ưu tiên (Priority Encoder) gọn gàng và an toàn.

---

## Khai triển Tĩnh Vòng lặp for (Loop Unrolling) & 3 Vòng lặp Testbench

![w:880 center](../Ly_Thuyet/assets/ch05/fig05_06_for_loop_unrolling.png)

*Hình 5.6: Vòng lặp for cận hằng trải phẳng thành chuỗi mạch tổ hợp; repeat, while và forever dùng điều khiển thời gian trong Testbench.*


> **Phân biệt for thủ tục và generate for:** for thủ tục đặt bên trong always dùng biến integer để lặp phép gán/tính toán tổ hợp; generate for đặt ngoài always dùng biến genvar để nhân bản module con hoặc khối assign/always.

---

## Thuật toán Double Dabble (Shift-and-Add-3: Binary 8-bit → 3 BCD)

### bin8_to_bcd_beh.v — Chuyển nhị phân 0..255 sang 3 chữ số BCD

```verilog
module bin8_to_bcd_beh (
    input  wire [7:0] i_bin,
    output reg  [3:0] o_hund, o_tens, o_ones
);
    integer k;
    reg [19:0] v_shift; // [19:16] tram, [15:12] chuc, [11:8] dvi, [7:0] bin
    always @(*) begin
        v_shift = {12'd0, i_bin};
        for (k = 0; k < 8; k = k + 1) begin
            if (v_shift[11:8]  >= 4'd5) v_shift[11:8]  = v_shift[11:8]  + 4'd3;
            if (v_shift[15:12] >= 4'd5) v_shift[15:12] = v_shift[15:12] + 4'd3;
            if (v_shift[19:16] >= 4'd5) v_shift[19:16] = v_shift[19:16] + 4'd3;
            v_shift = v_shift << 1;
        end
        o_hund = v_shift[19:16];
        o_tens = v_shift[15:12];
        o_ones = v_shift[11:8];
    end
endmodule
```

### Ý nghĩa kỹ thuật của Double Dabble

- **Loại bỏ phép chia /10 và %10 đắt đỏ:** Thay bộ chia phần cứng nặng nề bằng 8 bước dịch bit và cộng 3 đơn giản (mỗi chữ số ≥ 5 cộng thêm 3 trước khi dịch trái 1 bit).
- **Trải phẳng thành 8 tầng tổ hợp:** Số lần lặp 8 xác định lúc biên dịch nên tổng hợp thành mạch tổ hợp thuần túy.
- **Biến tạm v_shift:** Gán mặc định ở đầu always @(*) giúp tránh sinh Latch.
- **Đánh đổi kiến trúc:** Nếu tốc độ clock rất cao, ở Chương 6–7 có thể cắt tầng Pipeline hoặc tách thành mạch tuần tự 8 chu kỳ / bảng tra ROM 256×12 bit.

> **Kế thừa trực tiếp:** Module bin8_to_bcd_beh sẽ gắn ngay vào MCU ALU để hiển thị kết quả thập phân 000..225 trên 3 LED 7 đoạn (thay cho HEX ở Chương 4).

---

## MCU ALU Behavioral (always @(*)) + Hiển thị Thập phân 3 LED 7 đoạn

![w:880 center](../Ly_Thuyet/assets/ch05/fig05_mcu_alu_3digit_bcd_arch.png)

*Hình 5.7: Kiến trúc mcu_alu_display_3digit_top — nối lõi MCU ALU Behavioral, bộ chuyển Double Dabble và 3 khối giải mã LED 7 đoạn.*


> **Đối chiếu tương đương 1-1 với Chương 4:** Self-Checking Testbench so sánh trực tiếp ngõ ra của MCU ALU Behavioral (Chương 5) với MCU ALU Dataflow (Chương 4) trên toàn bộ 2048/2048 tổ hợp: 0 sai lệch!

---

## Sáu Lỗi Kinh điển ở Mô hình Hành vi Cơ bản

| # | Lỗi phổ biến | Hậu quả trên ModelSim / Chip | Cách khắc phục chuẩn |
| :--- | :--- | :--- | :--- |
| 1 | Thiếu tín hiệu trong always @(a, b) | Simulation-Synthesis Mismatch nghiêm trọng. | Luôn viết always @(*) cho mọi khối tổ hợp. |
| 2 | Thiếu else hoặc default trong always @(*) | Suy diễn D-Latch ngoài ý muốn gây lỗi STA. | Gán giá trị mặc định ngay đầu khối + viết đủ else/default. |
| 3 | Dùng casex với ngõ vào có thể X | Che giấu lỗi X, khớp nhầm nhánh đầu tiên. | Chuyển sang casez và dùng ký tự '?' trong mẫu chọn. |
| 4 | Vòng lặp for cận động (i < i_n) | Công cụ tổng hợp từ chối biên dịch (không trải phẳng được). | Cận lặp for trong RTL bắt buộc là hằng/parameter. |
| 5 | always không độ nhạy, không #delay | Vòng lặp 0-delay làm treo cứng trình mô phỏng. | Thêm @(*), @(posedge clk) hoặc độ trễ # trong TB. |
| 6 | while không có cơ chế Timeout | Testbench treo vô hạn nếu tín hiệu bắt tay không đổi. | Bọc while trong fork : blk_to cùng nhánh #TIMEOUT disable. |

> **Bước đệm sang Chương 6:** Chương 5 dùng phép gán Blocking (=) cho toàn bộ mạch tổ hợp always @(*); Chương 6 sẽ phân tích sâu ranh giới Blocking (=) và Non-blocking (<=) cho mạch tuần tự.

---

## Kịch bản Tự động Kiểm chứng Toàn bộ Ví dụ Chương 5

### src/ch05/run_all_ch05.do — 4 bộ kiểm chứng Chương 5

```tcl
if {[file exists work]} { vdel -lib work -all }
vlib work

vlog -vlog01compat -lint ex01_initial_always_fork.v tb_ex01_initial_always_fork.v
vlog -vlog01compat -lint ex02_if_case_casez.v       tb_ex02_if_case_casez.v
vlog -vlog01compat -lint ex03_four_loops_and_bcd.v  tb_ex03_four_loops_and_bcd.v
vlog -vlog01compat -lint ../ch04/ex04_mcu_alu_dual7seg.v \
     ex03_four_loops_and_bcd.v ex04_behav_compare_and_mcu_alu_bcd.v \
     tb_ex04_behav_compare_and_mcu_alu_bcd.v

vsim -c -do "onfinish stop; run -all; quit -f" work.tb_ex01_initial_always_fork
vsim -c -do "onfinish stop; run -all; quit -f" work.tb_ex02_if_case_casez
vsim -c -do "onfinish stop; run -all; quit -f" work.tb_ex03_four_loops_and_bcd
vsim -c -do "onfinish stop; run -all; quit -f" work.tb_ex04_behav_compare_and_mcu_alu_bcd
```

### 4 bộ kiểm chứng đạt 0 Errors, 0 Warnings

- **ex01_initial_always_fork:** Chứng minh độ trễ begin..end vs fork..join và cơ chế ngắt disable watchdog.
- **ex02_if_case_casez:** Bộ mã hóa ưu tiên 4:2 dùng if-else-if và casez, so sánh trực tiếp lỗi ẩn X của casex.
- **ex03_four_loops_and_bcd:** Popcount 8-bit, Double Dabble (bin8_to_bcd_beh) và minh họa repeat/while/forever.
- **ex04_behav_compare_and_mcu_alu_bcd:** Đối chiếu 2048/2048 ca giữa MCU ALU Ch.4 và Ch.5 + 3 LED 7 đoạn BCD (000..225).

> **Kế thừa liên chương:** Tệp ex03_four_loops_and_bcd.v và ex04_behav_compare_and_mcu_alu_bcd.v sẽ được biên dịch tái sử dụng trực tiếp ở Chương 6, 7, 8 và 9.

---

## Sáu Nguyên tắc Cốt lõi Chương 5

1. **initial vs always @(*):** initial dành cho kích thích Testbench; always @(*) dành cho mạch tổ hợp tổng hợp sạch.
2. **begin..end & fork..join:** Hiểu rõ cộng dồn thời gian tuần tự và khởi phát song song; dùng disable đặt tên làm Timeout.
3. **Đủ nhánh tránh Latch:** Gán giá trị mặc định đầu khối always @(*) và viết đủ else / default cho mọi rẽ nhánh.
4. **Chọn casez, tránh casex:** Dùng casez với '?' cho mặt nạ don't-care để bảo toàn khả năng phát hiện lỗi X khi kiểm chứng.
5. **Loop Unrolling tĩnh:** Vòng for RTL phải có cận hằng số để trải phẳng thành tầng tổ hợp; không dùng biến đếm động.
6. **Chuyển đổi linh hoạt:** Dùng Behavioral + case cho mạch đa nhánh phức tạp và đối chiếu tương đương 1-1 với bản Dataflow.

---

## Thảo luận trên Lớp & Hệ thống Bài tập Chương 5

### Câu hỏi thảo luận nhanh tại lớp

- **Câu C5.1:** So sánh độ trễ đường tới hạn khi viết bộ giải mã ưu tiên 4 ngõ bằng chuỗi if-else-if so với dùng case song song khi các nhánh loại trừ nhau.
- **Câu C5.2:** Vòng lặp for tính parity 4-bit (out_parity = out_parity ^ in_bus[i]) tạo ra chính xác mấy cổng XOR sau tối ưu? Biến integer i có tạo thanh ghi đếm trong chip không?
- **Mở rộng 64-bit:** Nếu giữ cấu trúc nối tiếp O(W) thì gây bất lợi gì về định thời so với Cây XOR cân bằng O(log2 W)?

### Hệ thống Bài tập Về nhà

- **Tài liệu tách riêng:** Xem đầy đủ 12 bài tại Bai_Tap/Bai_Tap_Chuong_05.md.
- **Phần A — Cốt lõi (Bài 5.1 – 5.5):** Bắt lỗi hành vi, vẽ trục thời gian fork..join & disable, Priority Encoder 8:3 dùng casez, mạch kiểm tra điều kiện đủ nhánh chống Latch.
- **Phần B — Nâng cao (Bài 5.6 – 5.10 & Câu C5.1–C5.2):** Popcount tham số hóa, Double Dabble mở rộng, mạch đếm số 0 dẫn đầu (CLZ) và mở rộng MCU ALU + 3 LED 7 đoạn BCD.

> **Yêu cầu nộp bài & kiểm chứng:** Biên dịch sạch vlog -vlog01compat -lint đạt 0 Errors, 0 Warnings; chạy tự động bằng kịch bản .do và đính kèm ảnh dạng sóng ModelSim.
