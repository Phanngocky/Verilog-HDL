# Bài tập Chương 3. Kiểu dữ liệu, hệ thống toán tử và mô hình sự kiện mô phỏng

> **Tài liệu lý thuyết tương ứng:** [Chương 3 (`Ly_Thuyet/Chuong_03_Kieu_Du_Lieu_Toan_Tu_Va_Event_Queue.md`)](../Ly_Thuyet/Chuong_03_Kieu_Du_Lieu_Toan_Tu_Va_Event_Queue.md)  
> **Tra cứu nhanh:** [Phụ lục A — Cú pháp Verilog-2001/2005](../Ly_Thuyet/Phu_Luc_A_Bang_Tra_Cuu_Nhanh_Verilog_2001.md) · [Phụ lục C — Hướng dẫn ModelSim](../Ly_Thuyet/Phu_Luc_C_Huong_Dan_ModelSim_Va_Danh_Muc_Ma_Nguon.md)

---

## 3.10. Hệ thống Bài tập Chương 3

> **Quy định tham số hóa cá nhân:** Người học lấy các chữ số $D_2, D_1, D_0$ từ ba số cuối của Mã số cá nhân (MSSV), chỉ số $M = (D_1 + D_0) \bmod 4$ và khai báo chuỗi định danh `ID_TAG = "<MSSV>_<HoTenKhongDau>"` theo hướng dẫn thống nhất tại **Phụ lục C**. Mọi tệp bài nộp phải mở đầu bằng `` `timescale 1ns/1ps `` và `` `default_nettype none ``.

---

### PHẦN A: BÀI TẬP CỐT LÕI (Bắt buộc hoàn thành)

#### Bài 3.1. Bắt lỗi cú pháp dữ liệu & Toán tử kinh điển (Mức 1 — Đọc hiểu & Gỡ lỗi)
Cho đoạn mã sau chứa **6 nhóm lỗi kỹ thuật vi mạch nghiêm trọng**:
```verilog
module bai3_1_bug (
    input  wire [3:0] i_a,
    input  wire [3:0] i_b,
    output reg  [7:0] o_str
);
    integer [15:0] cnt_bad;
    reg [8*4:0]    tag_str;
    reg [3:0]      v_val;

    initial begin
        tag_str = "FPGA";
        v_val   = 8'd-4;
        if (4'b1x01 == 4'b1x01)
            o_str = cnt_bad + 'b1;
        else
            o_str = {tag_str};
    end
Endmodule
```
1. **Làm trên giấy:** Chỉ rõ và giải thích đủ **6 nhóm lỗi**: (1) khai báo sai `integer [15:0]`; (2) sai độ rộng chuỗi `reg [8*4:0]` (33 bit thay vì 32 bit) và cắt 33 bit xuống 8 bit khi gán `o_str = {tag_str}`; (3) sai cú pháp hằng âm `8'd-4` kèm lệch độ rộng 8 bit vào `v_val[3:0]`; (4) phép so sánh `==` với bit `x` luôn trả về `x`; (5) hằng `'b1` không kích thước và biến `cnt_bad` chưa khởi tạo (đồng thời bỏ quên không dùng `i_a, i_b`); (6) viết hoa từ khóa `Endmodule` và dùng khối `initial` trong module RTL tổng hợp.
2. **Kiểm chứng ModelSim:** Viết lại module chuẩn tổng hợp `<MSSV>_bai3_1_clean.v` có chức năng cụ thể: ghép 8-bit ngõ ra `o_res = {i_a, i_b}` (khi $M$ chẵn) hoặc `o_res = {1'b0, i_a} + {1'b0, i_b}` mở rộng 8-bit (khi $M$ lẻ), kèm Testbench quét đủ 256 tổ hợp đạt `0 Errors, 0 Warnings` và `PASS`.

#### Bài 3.2. Thực nghiệm bảo vệ khai báo dây dẫn bằng `` `default_nettype none `` (Mức 1 — Thực hành)
1. Viết module có hai câu lệnh gán liên tục: `wire w_mid; assign w_mid = i_a & i_b; assign o_y = w_mid ^ i_b;`.
2. **Cố ý gõ nhầm tên dây ở VẾ TRÁI của `assign` thứ nhất** thành `assign w_mids = i_a & i_b;` (hoặc ở cổng kết nối module con `.o_y(w_mids)`). *(Lưu ý: dây ngầm định chỉ sinh ra ở vế trái `assign` hoặc cổng module con; tên lạ ở vế phải luôn bị báo lỗi biên dịch dù có hay không có `` `default_nettype none ``).*
3. Biên dịch khi chưa có `` `default_nettype none ``: quan sát hiện tượng ModelSim cho qua (`Errors: 0`) nhưng `w_mid` không có nguồn lái (`z`) khiến `o_y` ra `x`.
4. Thêm `` `default_nettype none `` ở đầu tệp và kiểm chứng trên ModelSim 20.1: trình biên dịch lập tức chặn lại bằng thông báo chính xác `(vlog-2892) Net type of 'w_mids' was not explicitly declared`.

#### Bài 3.3. Phân tích số bù 2: Phép dịch số học `>>>` so với Phép chia `/` trên số âm (Mức 2 — Tính toán & Mô phỏng)
Cho số nguyên có dấu 8-bit cá nhân **lẻ âm** (bảo đảm chia cho 4 có phần dư khác 0, ví dụ $-37$):

$$
K_{\text{riêng}} = -\bigl(11 + 2 \times ((D_2 \times 3 + D_1 \times 2 + D_0) \bmod 25)\bigr)
$$

1. **Làm trên giấy:** Biểu diễn mã nhị phân bù 2 của $K_{\text{riêng}}$. Tính tay và **đối chiếu 4 phép toán**:
   - `K_u >> 2` (dịch logic không dấu — hỏng dấu âm);
   - `K_s >>> 2` (dịch phải số học có dấu — làm tròn về $-\infty$, ví dụ $-37 \ggg 2 = -10$);
   - `K_s / 4` (phép chia số nguyên có dấu trong Verilog — làm tròn về $0$, ví dụ $-37 / 4 = -9$);
   - Mở rộng dấu sang 12 bit `{{4{K_s[7]}}, K_s}`.
   Giải thích rõ vì sao `K_s >>> 2` và `K_s / 4` **khác nhau đúng 1 đơn vị** với số âm không chia hết cho 4!
2. **Mô phỏng ModelSim:** Viết `<MSSV>_bai3_shift.v` thực hiện 4 phép toán trên và Testbench tự động đối chiếu kết quả tính tay.

#### Bài 3.4. Quan sát bốn vùng Event Queue trên giản đồ sóng (Mức 2 — Kiểm chứng)
1. Mở lại mô-đun `pipe2_and_demo` (Ví dụ 3.3).
2. Chạy mô phỏng trên ModelSim, đặt con trỏ thời gian (*cursor*) tại đúng mốc cạnh lên xung nhịp $15\text{ ns}$ và $25\text{ ns}$ (khi `i_din` đã ổn định từ cạnh xuống $10\text{ ns}$).
3. Chụp ảnh cửa sổ **Wave** và **Transcript**, giải thích vì sao cùng tại `15 ns` mà `$display` (Vùng 1) in `q1 = 0`, `$strobe` (Vùng 4) in `q1 = 1`, và tại `25 ns` dây `assign o_and` được tính lại trong vòng Active thứ hai sau khi NBA hoàn tất.

---

### PHẦN B: BÀI TẬP NÂNG CAO & ỨNG DỤNG (Khuyến khích)

#### Bài 3.5. Thiết kế Bộ chuyển mã Binary ↔ Gray tham số hóa $W$-bit (Mức 2–3 — Thiết kế)
1. Thiết kế module `<MSSV>_gray_conv #(parameter WIDTH = 4)` hỗ trợ chuyển đổi hai chiều:
   - Chiều xuôi: `assign o_gray = i_bin ^ (i_bin >> 1);`.
   - Chiều ngược (Gray → Binary tham số hóa): gợi ý dùng vòng lặp `for` bên trong khối tổ hợp `always @(*)` (hoặc `genvar` + `generate` sẽ học sâu ở Chương 4) theo công thức `o_bin[k] = ^(i_gray >> k);` với $k = 0 \dots \text{WIDTH}-1$.
2. Viết Testbench vét cạn toàn bộ $2^W$ tổ hợp với $W = 4 + ((D_1 + D_0) \bmod 4)$ (từ 4 đến 7 bit), kiểm tra khép kín `gray2bin(bin2gray(x)) === x` và khoảng cách Hamming giữa hai mã kế tiếp luôn bằng 1.

#### Bài 3.6. Bộ phát hiện cờ trạng thái rút gọn (Reduction Flag Unit) (Mức 2–3 — Thiết kế)
Thiết kế module `<MSSV>_flag_unit #(parameter WIDTH = 8)` có ngõ vào `i_data[WIDTH-1:0]` và các ngõ ra cờ:
- `o_zero`: Bằng 1 khi toàn bộ các bit bằng 0 (`~|i_data`).
- `o_all_ones`: Bằng 1 khi toàn bộ các bit bằng 1 (`&i_data`).
- `o_parity`: Bit kiểm tra chẵn lẻ (Even/Odd Parity theo $D_1 \bmod 2$).
Testbench quét vét cạn mọi tổ hợp đầu vào (với $W = 6 + (D_0 \bmod 3)$) và tự động báo lỗi nếu có.

#### Bài 3.7. Khối Mở rộng Dấu 8-bit & Sinh 4 Cờ ALU (`N, Z, C, V`) kế thừa Bài 2.9 (Mức 3 — Tích hợp)
Kế thừa trực tiếp module `<MSSV>_add_sub_4bit` đã xây dựng ở **Bài 2.9** (tránh viết lại bộ cộng/trừ từ đầu; đây là bước đệm trực tiếp cho khối ALU ở Chương 4 & 6):
1. Thiết kế module `<MSSV>_signed_alu_4b_ext8` nhận hai toán hạng có dấu 4-bit `i_a`, `i_b` và chân chọn `i_sub`.
2. Gọi thực thể `<MSSV>_add_sub_4bit` bên trong, sau đó tính và xuất đồng thời:
   - Kết quả 4-bit `o_res4` và kết quả mở rộng dấu tường minh 8-bit `o_res8 = {{4{o_res4[3]}}, o_res4}`;
   - Đủ 4 cờ trạng thái ALU: **Negative** (`o_flag_n = o_res4[3]`), **Zero** (`o_flag_z = ~|o_res4`), **Carry** (`o_flag_c = w_cout`), và **Overflow** (`o_flag_v`). *(Gợi ý kiểm tra chéo cờ tràn từ bit dấu mà không cần truy cập dây nội bộ: `o_flag_v = ~(i_a[3] ^ b_eff[3]) & (i_a[3] ^ o_res4[3])` với `b_eff = i_sub ? ~i_b : i_b`).*
3. Kiểm thử đủ các ca biên có dấu ($-8, -1, 0, +7$) và 4 ca tràn trên ModelSim.

#### Bài 3.8. Khối thanh ghi 2 chiều 2 cổng đọc song song (Mức 3–4 — Bộ nhớ & Mảng)
Mở rộng Ví dụ 3.1: thiết kế khối thanh ghi 2 chiều `mem2d [0:1][0:3]` hỗ trợ **hai cổng đọc bất đồng bộ độc lập song song**: `(i_rd_bank_a, i_rd_addr_a) -> o_rdata_a` và `(i_rd_bank_b, i_rd_addr_b) -> o_rdata_b`. Testbench nạp dữ liệu cá nhân hóa theo MSSV và kiểm chứng đọc chéo đồng thời giữa hai cổng.

---

### PHẦN C: CÂU HỎI PHÂN TÍCH MÃ & DỰ ĐOÁN DẠNG SÓNG (Dành cho thảo luận trên lớp)

#### Câu 3.1. Phân tích phần cứng từ đoạn mã RTL
Cho đoạn mã Verilog sau:
```verilog
module mystery_circuit (
    input  wire [3:0] i_x,
    input  wire [3:0] i_y,
    input  wire       i_sel,
    output wire [4:0] o_z
);
    wire [3:0] w_op = i_sel ? i_x : ~i_y;
    assign o_z = {1'b0, w_op} + 5'd1;
endmodule
```
1. Không dùng phần mềm mô phỏng, hãy vẽ sơ đồ khối phần cứng tương ứng ở mức cổng logic / MUX / bộ cộng mà công cụ tổng hợp sẽ tạo ra.
2. Khi `i_sel = 0` và `i_y = 4'b0011`, giá trị đầu ra `o_z` bằng bao nhiêu (biểu diễn dưới dạng thập phân và nhị phân 5-bit)?

#### Câu 3.2. Dự đoán dạng sóng trước khi mô phỏng
Cho đoạn mã thủ tục sau chạy với xung clock chu kỳ $10\text{ ns}$ (cạnh lên tại $10\text{ ns}, 20\text{ ns}, 30\text{ ns}$):
```verilog
always @(posedge i_clk) begin
    r_a <= i_d;
    r_b <= r_a;
end
```
Giả sử ban đầu tại $t = 0$, `r_a = 0`, `r_b = 0`. Tín hiệu đầu vào `i_d` chuyển từ 0 lên 1 tại thời điểm $t = 12\text{ ns}$ và giữ nguyên mức 1.
1. Hãy vẽ tay dạng sóng của `i_clk`, `i_d`, `r_a` và `r_b` từ $t = 0$ đến $t = 40\text{ ns}$.
2. Tại thời điểm $t = 20\text{ ns}$, `r_b` nhận giá trị 0 hay 1? Giải thích nguyên nhân dựa vào cơ chế hoạt động của vùng Active và vùng NBA trong Event Queue.
