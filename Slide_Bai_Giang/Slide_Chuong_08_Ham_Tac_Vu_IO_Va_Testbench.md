---
marp: true
theme: default
paginate: true
size: 16:9
header: "Thiết kế Hệ thống Số & Vi mạch với Verilog HDL | Chương 8"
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
# CHƯƠNG 8
## HÀM, TÁC VỤ, GIAO TIẾP TỆP & KỸ THUẬT VIẾT TESTBENCH CHUYÊN NGHIỆP

- **Giảng viên:** Phan Ngọc Kỳ
- **Học phần:** Thiết kế Hệ thống Số & Vi mạch với Verilog HDL
- **Chuẩn ngôn ngữ:** IEEE 1364-2001 / IEEE 1364-2005
- **Công cụ kiểm chứng & triển khai:** ModelSim 20.1, Intel Quartus Prime Pro, Kit DE25-Standard


---

## Chuẩn Đầu ra & Trọng tâm Chương 8

1. **function vs task:** Phân biệt chính xác function (0 thời gian, tổng hợp tổ hợp / Constant Function) với task (có #, @, wait — đóng gói BFM Testbench).
2. **static vs automatic:** Hiểu cơ chế cấp phát vùng nhớ dùng chung (static) và ngăn xếp riêng (automatic) để viết hàm đệ quy và tác vụ đa luồng an toàn.
3. **In & Đo Thời gian:** Chọn đúng $display, $strobe, $monitor theo Event Queue; dùng chuẩn $time, $realtime, $timeformat và {$random(seed)} % N không dấu.
4. **Giao tiếp Tệp I/O:** Nạp bộ vector kiểm thử từ tệp .hex/.txt bằng $readmemh / $fscanf và xuất nhật ký kiểm chứng chuyên nghiệp bằng $fdisplay / $fclose.
5. **Self-Checking TB 5 khối:** Xây dựng Testbench tự kiểm tra hoàn chỉnh (Stimulus → BFM → DUT & Golden Model → Checker → Scoreboard) cho MCU ALU.

---

## Đối chiếu function vs task và Cơ chế Cấp phát static vs automatic

![w:880 center](../Ly_Thuyet/assets/ch08/fig08_01_function_vs_task.png)

*Hình 8.1: Sự khác biệt về thời gian thực thi, chiều cổng, khả năng tổng hợp và quy tắc cấp phát ngăn xếp automatic trong Verilog-2001.*


> **Cảnh báo chuẩn Verilog-2001:** Trong function Verilog-2001, trả kết quả bằng cách gán tên hàm (fn_sum = a + b;) — KHÔNG dùng từ khóa return của SystemVerilog!

---

## Constant Function tính Độ rộng Địa chỉ & BFM Task Automatic

### Constant Function (Tổng hợp RTL — Chạy lúc biên dịch)
```verilog
// Tinh tran log2(N) tuong thich 100% Verilog-2001:
function integer clog2_v2001;
    input integer value;
    integer v;
    begin
        v = value - 1;
        for (clog2_v2001 = 0; v > 0;
             clog2_v2001 = clog2_v2001 + 1)
            v = v >> 1;
        if (value <= 1) clog2_v2001 = 1;
    end
endfunction

localparam ADDR_W = clog2_v2001(DEPTH);
```

### BFM Task Automatic (Testbench — Tiêu tốn thời gian)
```verilog
// Tac vu BFM dong goi giao thuc lai nut bam ALU:
task automatic drive_alu_btn;
    input [3:0] t_a, t_b;
    input [2:0] t_op;
    begin
        @(negedge r_clk);
        r_a = t_a; r_b = t_b; r_op = t_op;
        r_exec_btn = 1'b1;
        @(negedge r_clk);
        r_exec_btn = 1'b0;
        repeat (3) @(posedge r_clk);
    end
endtask
```

> **Lợi ích đóng gói BFM (Bus Functional Model):** Khi giao thức chân DUT thay đổi, chỉ cần sửa duy nhất thân task drive_alu_btn thay vì sửa hàng trăm dòng kịch bản kiểm thử.

---

## Thời điểm Thực thi $display, $write, $strobe và $monitor

![w:880 center](../Ly_Thuyet/assets/ch08/fig08_02_display_strobe_monitor_timeline.png)

*Hình 8.2: So sánh kết quả in cùng mốc t = 10 ns — $display in giá trị cũ trước NBA, còn $strobe và $monitor phản ánh đúng giá trị mới sau NBA.*


> **Quy ước kiểm tra an toàn trong Testbench:** Sau @(posedge i_clk), muốn đọc giá trị mới của Flip-Flop bằng $display thì chèn #1; hoặc dùng trực tiếp $strobe / $fstrobe để in tại vùng Monitor cuối bước thời gian.

---

## Giải phẫu $random(seed) 32-bit Có dấu & Định dạng $timeformat

![w:880 center](../Ly_Thuyet/assets/ch08/fig08_03_random_and_timeformat.png)

*Hình 8.3: Ép kiểu không dấu {$random(seed)} % N, chỉ khởi tạo seed 1 lần trước vòng lặp, và phân biệt $time (nguyên) vs $realtime (số thực).*


> **Khả năng tái lập lỗi (Reproducibility):** Luôn truyền biến `integer seed = 32'h1234_5678;` cố định vào `$random(seed)` để mọi lần chạy lại trên máy khác đều tạo ra đúng chuỗi vector lỗi phục vụ gỡ lỗi.

---

## Luồng Nạp Vector ($readmemh / $fscanf) & Xuất Báo cáo ($fdisplay)

![w:880 center](../Ly_Thuyet/assets/ch08/fig08_04_file_io_readmemh_pipeline.png)

*Hình 8.4: Chuỗi xử lý File I/O trong Testbench và ranh giới rõ ràng giữa hàm hệ thống chuẩn Verilog-2001/2005 với SystemVerilog (IEEE 1800).*


> **Kỷ luật an toàn khi mở tệp:** Luôn kiểm tra `if (fd == 0) begin $display("ERR"); $finish; end` ngay sau `$fopen`, và bắt buộc gọi `$fclose(fd)` trước `$finish` để đảm bảo bộ đệm được ghi đầy đủ xuống đĩa.

---

## Kiến trúc 5 Khối Kiểm chứng Tự động cho MCU ALU Tuần tự

![w:880 center](../Ly_Thuyet/assets/ch08/fig08_05_self_checking_tb_architecture.png)

*Hình 8.5: Chuỗi kiểm chứng hoàn chỉnh từ Stimulus Generator (.hex + $random), BFM Task, song song DUT & Golden Model, Checker !== đến Scoreboard xuất tệp log.*


> **Mở rộng cho DUT Đường ống (Mục 8.6.1):** Với mạch Pipeline có valid/ready và áp ngược, nâng cấp Checker thành Scoreboard dạng hàng đợi FIFO kỳ vọng (tự so khớp theo độ trễ biến thiên) kết hợp kiểm tra giao thức ổn định dữ liệu khi stall.

---

## Kết hợp Corner Cases (.hex), Ngẫu nhiên ($random) & Ghi Log Báo cáo

### tb_ex04_self_checking_mcu_alu.v — Trích đoạn Checker & Scoreboard

```verilog
// Doi chieu song song DUT voi Golden Model bang toan tu 4 gia tri !==
if (w_res_reg !== exp_res || w_err_flag !== exp_err) begin
    err_cnt = err_cnt + 1;
    $fdisplay(fd_log, "[%t] FAIL op=%0d a=%0d b=%0d | DUT=%h EXP=%h",
              $realtime, t_op, t_a, t_b, w_res_reg, exp_res);
end else begin
    pass_cnt = pass_cnt + 1;
    op_hit[t_op] = 1'b1; // Theo doi do phu 8 phep toan (Functional Coverage)
end

// Tong ket cuoi mo phong
$display("PASS: verified %0d/%0d cases | OpCov=%0d/8 (Errors=%0d)",
         pass_cnt, total_cnt, op_cov_cnt, err_cnt);
$fclose(fd_log);
```

### 4 tiêu chuẩn của một Testbench chuyên nghiệp

- **Directed Corner Cases trước:** Nạp các biên dễ lỗi (0, max, tràn số, chia 0) từ tệp .hex bằng $readmemh.
- **Constrained Random sau:** Phủ hàng trăm vector ngẫu nhiên bằng {$random(seed)} để săn lỗi góc khuất.
- **Theo dõi độ phủ (Functional Coverage):** Đảm bảo 8/8 mã phép toán ALU và đủ 3 pha quét LED đều đã được kích hoạt.
- **Tự động kết luận PASS / FAIL:** Không cần dò dạng sóng bằng tay; xuất đồng thời lên Transcript và tệp báo cáo .txt.

> **Kết quả thực nghiệm Chương 8:** tb_ex04_self_checking_mcu_alu kiểm chứng sạch 72/72 ca (Corner + Random), đạt OpCov = 8/8, 0 Errors, 0 Warnings.

---

## Chạy Trọn bộ 4 Kịch bản Kiểm chứng Chương 8 (run_all_ch08.do)

### src/ch08/run_all_ch08.do — Kiểm chứng sạch 0 Errors, 0 Warnings

```tcl
vlog -vlog01compat -lint ex01_functions_and_tasks.v        tb_ex01_functions_and_tasks.v
vlog -vlog01compat -lint ex02_display_strobe_random_time.v tb_ex02_display_strobe_random_time.v
vlog -vlog01compat -lint ex03_file_io_and_readmem.v        tb_ex03_file_io_and_readmem.v
vlog -vlog01compat -lint ../ch05/ex03_four_loops_and_bcd.v \
     ../ch05/ex04_behav_compare_and_mcu_alu_bcd.v ../ch06/ex03_reset_shift_counter_edge.v \
     ../ch06/ex04_seq_mcu_alu_mux7seg.v tb_ex04_self_checking_mcu_alu.v

# PASS: ex01_functions_and_tasks verified cleanly (0 Errors).
# PASS: ex02_display_strobe_random_time verified cleanly (0 Errors).
# PASS: ex03_file_io_and_readmem verified 8 vectors via $readmemh & $fscanf.
# PASS: ex04_self_checking_tb_mcu_alu verified 72/72 cases | OpCov=8/8.
```

### Kiểm tra đầu ra báo cáo tệp

- **ex01:** Kiểm chứng $clog2(DEPTH) kết hợp hàm hằng minh họa clog2_v2001, hàm tổ hợp và xung đột static vs automatic.
- **ex02:** Thực nghiệm so sánh $display/$strobe/$monitor, $time/$realtime/$timeformat và $random.
- **ex03:** Đọc đủ 8 vector từ tệp .hex và .txt, tính toán và ghi báo cáo .txt sạch.
- **ex04:** Self-Checking Testbench 5 khối kiểm chứng toàn diện lõi MCU ALU Tuần tự Chương 6.

> **Thao tác chạy nhanh:** Mở ModelSim tại thư mục src/ch08/ và gõ do run_all_ch08.do, sau đó mở tệp mcu_alu_verify_report.txt để xem nhật ký kiểm chứng.

---

## Sáu Nguyên tắc Cốt lõi Chương 8

1. **function cho Tổ hợp:** Thực thi 0 thời gian, không chứa #, @, wait; gán tên hàm để trả giá trị (không dùng return).
2. **task automatic cho BFM:** Đóng gói giao thức lái tín hiệu có thời gian; dùng automatic khi gọi đa luồng hoặc đệ quy.
3. **$strobe đọc sau NBA:** Không dùng $display ngay tại cạnh clock để đọc kết quả <=; dùng $strobe hoặc chờ #1.
4. **Ngẫu nhiên Không dấu:** Luôn bọc {$random(seed)} % N để nhận giá trị không dấu và khởi tạo seed một lần trước lặp.
5. **File I/O An toàn:** Kiểm tra fd != 0 sau $fopen và luôn gọi $fclose trước khi gọi $finish.
6. **Kiểm chứng Tự động:** Xây dựng Self-Checking Testbench 5 khối dùng !== để phát hiện cả lỗi X/Z và đo độ phủ chức năng.

---

## Thảo luận trên Lớp & Hệ thống Bài tập Chương 8

### Câu hỏi thảo luận nhanh tại lớp

- **Thảo luận 1:** Khi nào bắt buộc thêm từ khóa automatic cho function và task trong Verilog-2001? Điều gì xảy ra nếu bỏ quên từ khóa này trong fork...join?
- **Thảo luận 2:** So sánh $readmemh với cặp $fopen / $fscanf: mỗi phương pháp phù hợp với dạng tệp vector kiểm thử nào?
- **Thảo luận 3:** Vì sao trong Checker chuyên nghiệp luôn ưu tiên toán tử !== thay vì != khi đối chiếu ngõ ra DUT với Golden Model?

### Hệ thống Bài tập Về nhà

- **Tài liệu tách riêng:** Xem đầy đủ 12 bài tại Bai_Tap/Bai_Tap_Chuong_08.md.
- **Phần A — Cốt lõi (Bài 8.1 – 8.6):** Hiệu đính cú pháp function/task, hàm đệ quy automatic, thực nghiệm $display/$strobe/$timeformat, bộ sinh ngẫu nhiên không dấu, đọc/ghi File I/O.
- **Phần B — Nâng cao (Bài 8.7 – 8.12):** BFM giao tiếp bus, Self-Checking Testbench cho FIFO/FSM Chương 7, Scoreboard theo độ trễ đường ống và phân tích dạng sóng trễ pha giao tiếp bus.

> **Yêu cầu nộp bài & kiểm chứng:** Biên dịch sạch vlog -vlog01compat -lint đạt 0 Errors, 0 Warnings; chạy tự động bằng kịch bản .do và đính kèm ảnh dạng sóng ModelSim.
