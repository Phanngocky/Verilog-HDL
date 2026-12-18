# Bài tập Chương 8. Hàm, Tác vụ, File I/O & Kỹ thuật Viết Testbench Chuyên nghiệp

> **Nguồn trích xuất:** Phần Bài tập từ [Chương 8 (`THEORY/chuong-08-ham-tac-vu-io-va-testbench.md`)](../THEORY/chuong-08-ham-tac-vu-io-va-testbench.md)  
> **Mã nguồn mẫu & kịch bản mô phỏng:** [`src/ch08/`](../src/ch08/) · **Tra cứu nhanh:** [Phụ lục A](../THEORY/phu-luc-a-bang-tra-cuu-nhanh-verilog-2001.md) · [Phụ lục C (ModelSim)](../THEORY/phu-luc-c-huong-dan-modelsim-va-danh-muc-ma-nguon.md)

---

## 8.8. Bài tập và Thực hành Kiểm chứng trên ModelSim

### Quy định chung
Mọi bài tập dưới đây tiếp tục **gắn tham số theo 3 chữ số cuối của Mã số cá nhân (MSSV)**:
- Gọi 3 chữ số cuối MSSV lần lượt là $D_2, D_1, D_0$ (ví dụ MSSV mẫu giả định `2000123` thì $D_2 = 1, D_1 = 2, D_0 = 3$).
- Chuỗi định danh bắt buộc in ngay đầu tệp log / cửa sổ Transcript trong mọi Testbench: `ID_TAG = "<MSSV>_<HoTenKhongDau>"`.
- Mọi tệp thiết kế và Testbench **bắt buộc bọc bởi `` `default_nettype none `` ở đầu tệp và `` `default_nettype wire `` ở cuối tệp**, biên dịch bằng `vlog -vlog01compat -lint` đạt `Errors: 0, Warnings: 0`, chuẩn hóa `$timeformat` theo quy ước tại **Phụ lục C** (`-9, 0, " ns", 7` mặc định cho bước nguyên ns; dùng `-9, 2, " ns", 10` khi khảo sát phần lẻ `$realtime` như Bài 8.8b) và tự kiểm tra bằng `err_cnt` với toán tử `!==`.

---

### Phần A: Bài tập Cốt lõi (Bắt buộc)

#### Bài 8.1: Hiệu đính Cú pháp `function` và `task` Verilog-2001/2005 *(Bắt buộc — 30 phút)*
Cho đoạn mã `bai8_1_bug.v` chứa **5 lỗi chuẩn IEEE 1364-2001/2005** sau:
```verilog
module bai8_1_bug;
    function [7:0] calc_sum(input [7:0] a, b, output [7:0] c);
        #5;
        c = a + b;
        return c;
    endfunction
    initial begin
        for (integer i = 0; i < 4; i++) $display(calc_sum(i, 8'dD0));
    end
endmodule
```
1. **Làm trên giấy A4:** Tìm, khoanh tròn và giải thích chính xác **5 lỗi** trong đoạn mã trên (thuộc các nhóm: chiều cổng `function`, điều khiển thời gian, cách trả về giá trị, cú pháp `for`/toán tử SystemVerilog, và cú pháp hằng số).
2. **Kiểm chứng ModelSim (`<MSSV>_tb_bai8_1.v`):** Viết lại theo đúng chuẩn Verilog-2001/2005, thay `D0` bằng giá trị $D_0$ cá nhân và in bảng tổng `calc_sum(i, D_0)` cho `i = 0..7`.

#### Bài 8.2: Thực nghiệm Đối chiếu `$display`, `$strobe` và `$monitor`
1. **Làm trên giấy A4:** Dự đoán chính xác nội dung từng dòng in ra màn hình theo thứ tự thời gian cho đoạn mã sau với giá trị đầu `r_x = D_2 * 10 + D_1`, `r_y = D_0`:
   ```verilog
   #10;
   r_x <= r_x + r_y;
   r_y <= r_x;
   $display("A: t=%0t x=%0d y=%0d", $time, r_x, r_y);
   $strobe ("B: t=%0t x=%0d y=%0d", $time, r_x, r_y);
   #1;
   $display("C: t=%0t x=%0d y=%0d", $time, r_x, r_y);
   ```
   Giải thích vì sao dòng `A` khác dòng `B`, còn dòng `B` lại giống dòng `C`.
2. **Kiểm chứng ModelSim (`<MSSV>_tb_bai8_2.v`):** Thực thi đoạn mã kèm `$monitor`, đối chiếu Transcript với dự đoán trên giấy.

#### Bài 8.3: Constant Function & Tham số hóa Độ rộng Thanh ghi từ `DEPTH`
1. Thiết kế module `<MSSV>_depth_reg #(parameter DEPTH = 12 + D_0, parameter ADDR_W = (DEPTH > 1) ? $clog2(DEPTH) : 1)` có ngõ vào địa chỉ `input wire [ADDR_W-1:0] i_addr` (tránh gọi hàm tự viết trước khi khai báo trong danh sách cổng ANSI để tương thích với Quartus/Vivado), đồng thời viết hàm hằng `clog2_v2001(DEPTH)` trong thân module để đối chiếu khớp với `ADDR_W` cho mảng thanh ghi 8-bit ghi đồng bộ và đọc tổ hợp.
2. **Quy ước địa chỉ ngoài biên (khi `DEPTH` không phải lũy thừa của 2):** Khi `i_addr >= DEPTH`, thao tác ghi phải bị bỏ qua và ngõ ra đọc trả về cố định `8'h00`.
3. Trong Testbench `<MSSV>_tb_bai8_3.v`, khởi tạo hai bản sao với `DEPTH = 8 + D_0` và `DEPTH = 32 + D_1`, kiểm tra cả vùng địa chỉ hợp lệ lẫn địa chỉ ngoài biên (`i_addr >= DEPTH`), xác nhận `PASS`.

#### Bài 8.4: Hàm Tổ hợp Tính Bit Chẵn Lẻ và Đếm số bit 1
1. Viết module tổ hợp `<MSSV>_vec_stats #(parameter W = 8)` chứa hai `function` chuẩn:
   - `fn_popcount(input [W-1:0] v)`: đếm số bit `1` trả về 4-bit.
   - `fn_sel_parity(input [W-1:0] v)`: xuất bit Parity chẵn nếu $D_0$ chẵn, Parity lẻ nếu $D_0$ lẻ.
2. Trong Testbench `<MSSV>_tb_bai8_4.v`, quét toàn bộ 256 giá trị `0..255`, tự kiểm tra bằng `err_cnt` với toán tử `!==`, đạt `256/256 PASS`.

#### Bài 8.5: Nạp ROM Bảng tra cứu LED 7 đoạn từ tệp `.hex` bằng `$readmemh` *(Bắt buộc — 40 phút)*
1. Xây dựng module ROM `<MSSV>_seg7_lut_rom` 16 phần tử 7-bit lưu mã điều khiển LED 7 đoạn cho 16 chữ số Hex `0..F`.
2. **Làm trên giấy A4 & Tạo tệp `.hex`:** Trình bày bảng giá trị nhị phân 7-bit và mã Hex tương ứng trong tệp `<MSSV>_seg7_lut.hex` *(định dạng: đúng 16 dòng, mỗi dòng chứa 1 giá trị Hex 2 chữ số ứng với địa chỉ từ `0` đến `15`, đặt tệp cùng thư mục làm việc hiện hành khi chạy mô phỏng)*.
3. **Kiểm chứng ModelSim (`<MSSV>_bai8_5.v` + `<MSSV>_tb_bai8_5.v`):** Dùng `$readmemh` nạp tệp hex vào ROM, kiểm tra đủ 16 địa chỉ đối chiếu với hàm tham chiếu `fn_golden_seg7`, đạt `0 Errors`.

---

### Phần B: Bài tập Nâng cao (Khuyến khích)

#### Bài 8.6: Hàm Đệ quy `function automatic` cho Dãy số Fibonacci *(Nâng cao — Không bắt buộc)*
1. Trong `<MSSV>_tb_bai8_6.v`, viết hàm **`function automatic integer`** *(lưu ý: đệ quy chỉ dùng trong mô phỏng Testbench; không dùng làm kỹ năng thiết kế RTL tổng hợp bắt buộc vì công cụ tổng hợp có giới hạn chặt chẽ về khai triển đệ quy)*:
   - Nếu $D_1$ **chẵn**: tính số Fibonacci thứ $n$ (`fn_fibo(n)`).
   - Nếu $D_1$ **lẻ**: tính tổng bình phương đệ quy $S(n) = 1^2 + 2^2 + \dots + n^2$ (`fn_sum_sq(n)`).
2. Kiểm tra tự động trên các giá trị $n \in [0 .. (6 + D_0 \bmod 4)]$, đối chiếu hàm đệ quy với vòng lặp tham chiếu, xác nhận `PASS`.

#### Bài 8.7: Chứng minh Tác vụ `static` vs `automatic` qua `fork..join`
1. Sử dụng đúng khung thân `task` ghi biến cục bộ **trước** trễ và đọc lại **sau** trễ để hiện rõ xung đột vùng nhớ tĩnh:
   ```verilog
   task [automatic] run_delay;
       input  integer id, dly;
       output integer out_val;
       integer local_tmp;
       begin
           local_tmp = id * 10; // Ghi truoc tre
           #(dly);
           out_val = local_tmp; // Doc lai sau tre
       end
   endtask
   ```
2. Mô phỏng 3 luồng song song trong `fork ... join` gọi đồng thời với độ trễ khác nhau: luồng 1 (`id=1`, trễ `(D_2 + 3) ns`), luồng 2 (`id=2`, trễ `(D_1 + 1) ns`), luồng 3 (`id=3`, trễ `(D_0 + 2) ns`).
3. Chạy cả hai phiên bản `static` và `automatic`, in Transcript chứng minh bản `static` bị luồng gọi sau ghi đè `local_tmp` còn bản `automatic` bảo toàn đúng 3 giá trị độc lập `(10, 20, 30)`.

#### Bài 8.8 (Phần 8.8a & 8.8b): Thống kê Sinh số Ngẫu nhiên & Đối chiếu Độ phân giải Thời gian *(Nâng cao — 45 phút)*
- **Phần 8.8a — Thống kê phân bố `{$random(seed)} % N_MOD` và `$value$plusargs`:** Đặt mầm cá nhân mặc định `SEED_INIT = 32'h0000_0000 + D_2*100 + D_1*10 + D_0 + 1` (hỗ trợ ghi đè lúc chạy qua `$value$plusargs("SEED=%d", seed)`) và `N_MOD = 5 + (D_0 % 5)`. Giải thích trên giấy vì sao `{$random(seed)} % N_MOD` luôn nằm trong `[0 .. N_MOD - 1]`; chạy 1000 mẫu trên ModelSim và thống kê tần suất từng giá trị.
- **Phần 8.8b — Đối chiếu `$time`, `$realtime` và `$timeformat`:** Dùng `` `timescale 1ns/1ps `` và `$timeformat(-9, 2, " ns", 10);`, tạo các bước trễ lẻ `#4.35`, `#11.30` (tổng `15.65 ns`), in đối chiếu `$time` (làm tròn số nguyên `16`) với `$realtime` (`15.65`).

#### Bài 8.9: Kiểm thử Hướng tệp (`$fopen` / `$fscanf` / `$fdisplay`) cho Bộ đếm *(Nâng cao — 60 phút)*
Kế thừa `counter_updn_mod_n` từ Chương 6 với `MOD_N = 8 + D_1` ($\in [8..17]$) và độ rộng thanh ghi **`W = $clog2(MOD_N)`** (hoặc cố định `W = 5` — vì khi `D_1 = 9` thì `MOD_N = 17` và `MAX_VAL = 16` sẽ bị tràn về `0` nếu để mặc định `W = 4`):
1. Chuẩn bị tệp văn bản `<MSSV>_cmd.txt` gồm 20 dòng lệnh có dạng `<en> <up_dn> <cycles>`.
2. **Làm trên giấy A4:** Vẽ lưu đồ khối vòng lặp đọc tệp bằng `$fscanf`, giải thích điều kiện `if (scan_rc == 3)`.
3. **Kiểm chứng ModelSim (`<MSSV>_tb_bai8_9.v`):** Đọc tệp lệnh, thực thi qua BFM task, xuất kết quả và cờ lỗi ra tệp `<MSSV>_counter_report.txt` bằng `$fdisplay` / `$fclose`.

#### Bài 8.10: Đóng gói Thư viện BFM Task cho Thanh ghi dịch Đa năng
Kế thừa module `shift_reg_univ #(.W(8))` từ Chương 6:
1. Xây dựng bộ BFM 3 task: `reset_shreg`, `parallel_load`, và `serial_shift_byte`.
2. **Làm trên giấy A4:** Vẽ giản đồ thời gian chi tiết của 1 khung `serial_shift_byte` khi nạp byte cá nhân `{D_2[3:0], D_0[3:0]}`.
3. **Kiểm chứng ModelSim (`<MSSV>_tb_bai8_10.v`):** Chạy 20 lượt gọi BFM task với dữ liệu ngẫu nhiên; bảo đảm BFM quản lý rõ thời điểm gửi dữ liệu, thời điểm nhận dữ liệu, kiểm tra phản hồi, cơ chế **timeout** (tránh treo vô hạn) và báo lỗi (`err_cnt`), kiểm tra bit ra khớp 100% dữ liệu nạp trước đó.

---

### Phần C: Câu hỏi Phân tích mã nguồn và Suy luận Dạng sóng

#### Câu C8.1: Phân tích Sự khác biệt giữa Toán tử So sánh `!=` và `!==` trong Testbench *(Bắt buộc — 20 phút)*
Cho đoạn mã kiểm tra trong Testbench:
```verilog
reg [3:0] dut_out;
reg [3:0] exp_out;
initial begin
    dut_out = 4'b10xz;
    exp_out = 4'b1010;
    
    // Cách 1: Dùng toán tử logic !=
    if (dut_out != exp_out)
        $display("Cach 1: Phat hien sai!");
    else
        $display("Cach 1: Khong bao loi!");

    // Cách 2: Dùng toán tử case inequality !==
    if (dut_out !== exp_out)
        $display("Cach 2: Phat hien sai!");
    else
        $display("Cach 2: Khong bao loi!");
end
```
1. Phân tích kết quả in ra màn hình của Cách 1 và Cách 2 trong mô phỏng Verilog; giải thích rõ khi nào toán tử `!=` trả về `1'bx` và dự đoán kết quả nếu đổi `dut_out = 4'b00xz`.
2. Rút ra kết luận vì sao trong các khối Checker tự động của Testbench nên sử dụng toán tử `!==` thay vì `!=`.

#### Câu C8.2: Suy luận Dạng sóng và Trễ Pha Giao tiếp Bus trong Self-Checking Testbench *(Bắt buộc — 30 phút)*
Xét một BFM task điều khiển nút nhấn kích hoạt tính toán cho mạch tuần tự:
```verilog
task automatic drive_btn_pulse;
    begin
        @(negedge i_clk); // Moc T1: dung nut len 1
        i_exec_btn = 1'b1;
        @(negedge i_clk); // Moc T2 (da di qua canh len thu 1): ha nut xuong 0
        i_exec_btn = 1'b0;
    end
endtask
```
1. Giả sử DUT bên trong gồm một mạch phát hiện cạnh 2-FF (`edge_detector_2ff`) nối tiếp một tầng thanh ghi ngõ ra đồng bộ (*Output Register*). Hãy vẽ giản đồ thời gian chi tiết thể hiện tín hiệu `i_clk`, `i_exec_btn`, ngõ ra tầng 1 `r_d1`, ngõ ra tầng 2 `r_d2`, xung cạnh lên `w_rise`, và thời điểm thanh ghi ngõ ra cập nhật kết quả mới.
2. Từ giản đồ thời gian trên, phân biệt rõ mốc đếm cạnh:
   - Toàn bộ quá trình từ lúc nút nhấn `i_exec_btn = 1` bắt đầu được lấy mẫu cho tới khi thanh ghi ngõ ra cập nhật mất tổng cộng **đúng 2 cạnh lên `posedge i_clk`** (cạnh lên thứ 1 nằm *bên trong* `drive_btn_pulse` khiến `r_d1 = 1, w_rise = 1`; cạnh lên thứ 2 diễn ra ngay sau khi `drive_btn_pulse` trả về khiến thanh ghi ngõ ra chốt kết quả mới).
   - Vì vậy, **sau khi `drive_btn_pulse` trả về**, Testbench chỉ cần đợi thêm **đúng 1 cạnh lên `posedge i_clk`** (cộng `#1`) là đọc được kết quả mới — giải thích vì sao đợi 2 cạnh lên *sau khi task trả về* sẽ bị dư 1 chu kỳ.
