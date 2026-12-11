# Bài tập Chương 4. Mô hình hóa mức cổng (Gate-Level) và luồng dữ liệu (Dataflow)

> **Tài liệu lý thuyết tương ứng:** [Chương 4 (`Ly_Thuyet/Chuong_04_Mo_Hinh_Hoa_Muc_Cong_Va_Luong_Du_Lieu.md`)](../Ly_Thuyet/Chuong_04_Mo_Hinh_Hoa_Muc_Cong_Va_Luong_Du_Lieu.md)  
> **Tra cứu nhanh:** [Phụ lục A — Cú pháp Verilog-2001/2005](../Ly_Thuyet/Phu_Luc_A_Bang_Tra_Cuu_Nhanh_Verilog_2001.md) · [Phụ lục C — Hướng dẫn ModelSim](../Ly_Thuyet/Phu_Luc_C_Huong_Dan_ModelSim_Va_Danh_Muc_Ma_Nguon.md)

---

## 4.9. Câu hỏi ôn tập và Bài tập thực hành

> Các bài tập dưới đây áp dụng cơ chế tham số hóa cá nhân theo 3 chữ số cuối của Mã số cá nhân (MSSV, ký hiệu $D_2, D_1, D_0$) và chuỗi nhận diện `ID_TAG` theo đúng quy định tại **Phụ lục C**. Hãy đối chiếu giá trị cá nhân trước khi thực hiện.

### PHẦN A: BÀI TẬP CỐT LÕI (Bắt buộc hoàn thành)

#### Bài 4.1: Bắt lỗi cú pháp Mức cổng & Luồng dữ liệu
Cho đoạn mã sau chứa cố ý **6 lỗi kỹ thuật điển hình** (biên dịch dưới `` `default_nettype none ``):

```verilog
module bai4_1_bug #(parameter W = 4) (
    input  wire [W-1:0] i_a,
    input  wire [W-1:0] i_b,
    input  wire         i_en,
    output wire [W-1:0] o_sum,
    output reg  [W-1:0] o_logic,
    output wire         o_tri
);
    bufif0 u_tri (i_a[0], i_en, o_tri);
    assign o_sum = i_a + w_offset_err;
    assign o_sum = i_a | i_b;

    always @(*) begin
        assign o_logic = i_a ^ i_b;
    end

    genvar k;
    generate
        for (k = 0; k < W; k = k + 1) begin
            wire #5 w_dly = i_a[k] & i_b[k];
        end
    endgenerate
endmodule
```

1. Chỉ ra và phân tích bản chất của đúng **6 lỗi kỹ thuật** trong đoạn mã trên:
   - (a) Sai thứ tự chân cổng `bufif0` (chân ngõ ra `o_tri` phải đứng đầu);
   - (b) Dây `w_offset_err` chưa khai báo (bị chặn dưới `` `default_nettype none ``);
   - (c) Xung đột nhiều nguồn lái (*multi-driver*) trên cùng một đường dây `wire o_sum` (hai câu lệnh `assign` đồng thời lái `o_sum`);
   - (d) Dùng phép gán liên tục thủ tục `assign` bên trong `always @(*)` cho biến `o_logic` (không dùng được cho RTL tổng hợp);
   - (e) Vi phạm quy ước đặt nhãn khối tường minh `begin : <label>` trong `generate for`;
   - (f) Đưa chỉ thị trễ ảo `#5` vào mã RTL tổng hợp.
2. Sửa lại thành module sạch `<MSSV>_bai4_1_clean` trong tệp `<MSSV>_bai4_1.v` (có `` `timescale 1ns/1ps `` và `` `default_nettype none ``), giữ các cổng `o_sum` (xuất tổng `i_a + i_b`), `o_tri` (đệm `bufif0` đúng thứ tự chân) và cá nhân hóa ngõ ra tổ hợp `o_logic` theo $M = (D_1 + D_0) \bmod 4$:
   - $M = 0$: `o_logic = i_en ? (i_a ^ i_b) : (i_a & i_b)`.
   - $M = 1$: `o_logic = i_en ? (i_a | i_b) : ~(i_a ^ i_b)`.
   - $M = 2$: `o_logic = i_en ? ~(i_a & i_b) : (i_a ^ i_b)`.
   - $M = 3$: `o_logic = i_en ? ~(i_a | i_b) : (i_a | i_b)`.
3. Viết Testbench kiểm tra tối thiểu 16 vector thử nghiệm trên ModelSim (`Errors: 0, Warnings: 0`).

#### Bài 4.2: Thiết kế Bộ giải mã tham số hóa `Decoder N→2^N` bằng `generate for`
1. Xác định độ rộng địa chỉ cá nhân: $N = 2 + (D_1 \bmod 3) \in \{2, 3, 4\}$ (tương ứng giải mã 2:4, 3:8 hoặc 4:16), cực tính chân cho phép `i_en` tích cực mức cao nếu $D_2$ chẵn và tích cực mức thấp nếu $D_2$ lẻ.
2. Trong tệp `<MSSV>_bai4_2.v`, thiết kế song song hai biến thể để đối chiếu:
   - `dec_n_df #(parameter N = 3)`: Dùng biểu thức Dataflow dịch bit `<<` kết hợp `i_en`.
   - `dec_n_gen #(parameter N = 3)`: Dùng vòng lặp tăng dần `generate for (m = 0; m < (1 << N); m = m + 1) begin : gen_dec` khai triển tường minh từng đường ngõ ra one-hot `o_y[m]`.
3. Viết Testbench `<MSSV>_tb_bai4_2.v` quét vét cạn toàn bộ $2 \times 2^N$ tổ hợp `(i_en, i_sel)`, đối chiếu hai ngõ ra bằng toán tử `!==` (`err_cnt == 0`).

#### Bài 4.3: Tham số hóa Bộ Cộng/Trừ $W$-bit có Cờ nhớ & Cờ tràn bằng `generate for` (Kế thừa Bài 2.9)
Kế thừa trực tiếp kiến trúc bộ cộng/trừ 4-bit ở **Bài 2.9** và module `full_adder_1bit` (Chương 2, dùng chung `src/lib/half_adder.v`):
1. Xác định độ rộng bus dữ liệu cá nhân: $W = 5 + (D_1 \bmod 4) \in \{5, 6, 7, 8\}$ và tham số cấu hình `SUPPORT_SUB = 1`.
2. Trong `<MSSV>_bai4_3.v`, thiết kế module `<MSSV>_add_sub_gen #(parameter WIDTH = 6, parameter SUPPORT_SUB = 1)`:
   - Dùng `generate if (SUPPORT_SUB == 1)` để sinh khối đảo bit `i_b ^ {WIDTH{i_sub}}` khi hỗ trợ trừ, hoặc lược bỏ hoàn toàn khi `SUPPORT_SUB = 0`.
   - Dùng vòng lặp **tăng dần** `generate for (k = 0; k < WIDTH; k = k + 1) begin : gen_fa` nhân bản `WIDTH` thực thể `full_adder_1bit`. *(Lưu ý: không viết vòng lặp `genvar` đếm giảm `k >= 0; k = k - 1` vì một số công cụ EDA sẽ báo lỗi khi biến `genvar` nhận giá trị âm `-1` ở bước kết thúc; khi cần duyệt ngược chỉ số hãy luôn dùng biến tăng `k` kết hợp ánh xạ `j = WIDTH - 1 - k`.)*
   - Xuất tách bạch cờ nhớ không dấu `o_cout = w_carry[WIDTH]` và cờ tràn có dấu bù 2 `o_ovf = w_carry[WIDTH] ^ w_carry[WIDTH - 1]`.
3. Viết Testbench kiểm chứng tối thiểu 64 vector ngẫu nhiên (`$random`) cộng thêm 4 ca biên bắt buộc gây tràn dương, tràn âm và tràn không dấu ở cấu hình độ rộng `W` cá nhân (`err_cnt == 0`).

#### Bài 4.4: Thiết kế Giao tiếp `I/O Pad` đa bit kết hợp MUX nội bộ
1. Xác định độ rộng bus cá nhân: $W_{\text{pad}} = 2 + (D_0 \bmod 3)$.
2. Thiết kế module `<MSSV>_pad_ctrl` gồm:
   - Một MUX 2:1 nội bộ chọn giữa hai nguồn phát dữ liệu `i_tx_a` và `i_tx_b` theo chân chọn `i_tx_sel`.
   - Dàn $W_{\text{pad}}$ bộ đệm ba trạng thái (`bufif1` nếu $D_1$ chẵn, `bufif0` nếu $D_1$ lẻ) điều khiển ngõ ra chân hai chiều `inout wire [W_pad-1:0] io_bus`.
   - Đường đọc liên tục từ chân ngoài về lõi: `assign o_rx_data = io_bus;`.
3. Viết Testbench mô phỏng hai chế độ phát (TX) và thu (RX), chứng minh không xảy ra xung đột nguồn lái trên đường bus (`err_cnt == 0`).

#### Bài 4.5: Thiết kế Bộ mã hóa ưu tiên `Priority Encoder 4→2` có cờ `Valid`
1. Thiết kế module `<MSSV>_penc4to2` nhận `input wire [3:0] i_req`, xuất mã 2-bit `o_code[1:0]` và cờ hợp lệ `o_valid = |i_req`:
   - Nếu $D_0$ chẵn: Ưu tiên bit trọng số **cao nhất** (`i_req[3] > i_req[2] > i_req[1] > i_req[0]`).
   - Nếu $D_0$ lẻ: Ưu tiên bit trọng số **thấp nhất** (`i_req[0] > i_req[1] > i_req[2] > i_req[3]`).
2. Hiện thực hoàn toàn bằng biểu thức lồng nhau của toán tử điều kiện `?:` trong câu lệnh `assign`.
3. Viết Testbench quét đủ 16 tổ hợp đầu vào, kiểm tra riêng trường hợp `i_req = 4'b0000` (`o_valid = 0`).

---

### PHẦN B: BÀI TẬP NÂNG CAO & ỨNG DỤNG (Khuyến khích)

#### Bài 4.6: Bộ giải mã LED 7 đoạn mở rộng `0..9, A..F` có chế độ Test
1. Thiết kế module `<MSSV>_seg7_hex` nhận `i_en`, `i_test_mode`, `i_hex[3:0]`, xuất `o_seg[6:0]` (`{g, f, e, d, c, b, a}`):
   - Cực tính theo $D_2$: $D_2$ chẵn dùng Common Cathode (`1` làm sáng LED); $D_2$ lẻ dùng Common Anode (`0` làm sáng LED).
   - Khi `i_en = 0`: tắt toàn bộ 7 thanh LED.
   - Khi `i_en = 1` và `i_test_mode = 1`: ép hiển thị chữ số cá nhân $K = (D_2 + D_1 + D_0) \bmod 10$.
   - Khi `i_en = 1` và `i_test_mode = 0`: giải mã đầy đủ 16 ký tự `0..9, A, b, C, d, E, F` bằng `assign`.
2. Viết Testbench kiểm chứng toàn bộ 16 ký tự ở các chế độ hoạt động.

#### Bài 4.7: Bộ so sánh có dấu & không dấu tham số hóa `WIDTH`
1. Độ rộng bus cá nhân: $W = 4 + (D_2 \bmod 5) \in \{4..8\}$.
2. Thiết kế module `<MSSV>_comp_multi #(parameter WIDTH = 4)` nhận `i_a`, `i_b`, và chân chọn chế độ `i_is_signed`:
   - Khi `i_is_signed = 0`: so sánh không dấu xuất 3 cờ (`o_eq`, `o_gt`, `o_lt`).
   - Khi `i_is_signed = 1`: so sánh có dấu bù 2 bằng ép kiểu `$signed()`.
   - Xuất thêm tín hiệu khoảng cách chênh lệch `o_diff_abs = o_gt ? (i_a - i_b) : (i_b - i_a)`.
3. Viết Testbench thử nghiệm các cặp số biên âm/dương ở cả hai chế độ.

#### Bài 4.8: Cây XOR cân bằng $O(\log_2 W)$ cho bộ tính bit chẵn lẻ (`Parity Tree`) bằng `generate for`
Mở rộng trực tiếp từ Mục 4.6.1 để tối ưu độ sâu đường tới hạn tổ hợp:
1. Xác định độ rộng dữ liệu cá nhân: $W = 8$ nếu $D_1$ chẵn, hoặc $W = 16$ nếu $D_1$ lẻ; chọn chế độ chẵn lẻ (`Even Parity` nếu $D_0$ chẵn, `Odd Parity` nếu $D_0$ lẻ).
2. Thiết kế module `<MSSV>_parity_tree #(parameter WIDTH = 8)` dùng hai vòng lặp lồng nhau `generate for` (tầng `s = 0..$clog2(WIDTH)-1` và nút `n`) xây dựng cây cổng `xor` cân bằng có độ sâu đúng log₂(W) tầng cổng.
3. Lập bảng so sánh số tầng cổng trễ (độ sâu đường tới hạn) và tổng số cổng XOR giữa `<MSSV>_parity_tree` và kiến trúc chuỗi nối tiếp $O(W)$ ứng với độ rộng $W$ cá nhân.
4. Viết Testbench kiểm chứng vét cạn (với $W = 8$: 256 tổ hợp) hoặc 1000 vector ngẫu nhiên (với $W = 16$), đối chiếu bằng toán tử rút gọn `^i_data` (`err_cnt == 0`).

#### Bài 4.9: Bộ dịch thùng tham số hóa `Barrel Shifter` bằng `generate for`
1. Chọn độ rộng dữ liệu `W = 8` (khi D₂ chẵn) hoặc `W = 16` (khi D₂ lẻ); tính số tầng dịch `localparam STAGES = $clog2(W);`.
2. Thiết kế `<MSSV>_barrel_shifter #(parameter WIDTH = 8)` nhận `i_data[WIDTH-1:0]` và độ dịch `i_shamt[STAGES-1:0]`:
   - Sử dụng chuỗi các tầng MUX 2:1 được sinh tự động bằng `generate for`.
   - Thực hiện phép quay vòng phải (Rotate Right) nếu $D_0$ chẵn, hoặc dịch logic trái (Shift Left) nếu $D_0$ lẻ.
3. Viết Testbench kiểm tra đầy đủ mọi giá trị độ dịch từ 0 đến $W-1$.

#### Bài 4.10: Mở rộng Lõi MCU ALU 4-bit tích hợp hiển thị BCD Decimal và Hex
Nâng cấp từ Dự án ở Ví dụ 4.4 (`ex04_style_compare_and_mcu_alu_7seg.v`):
1. Thiết kế module đỉnh `<MSSV>_mcu_alu_system` gồm lõi 8 phép toán kết hợp hiển thị:
   - Bổ sung chân chuyển chế độ hiển thị `i_bcd_mode`: khi `i_bcd_mode = 0`, hiển thị 2 chữ số Hex (`00..FF`); khi `i_bcd_mode = 1` và kết quả $\le 99$, hiển thị số thập phân 2 chữ số (`o_res / 10` và `o_res % 10`). Nếu kết quả $> 99$ ở chế độ BCD, hiển thị ký tự cảnh báo lỗi `"Er"`.
   - Bổ sung tham số `parameter EN_MUL_DIV = 1` và dùng `generate if` để khi `EN_MUL_DIV = 0`, mạch tự động loại bỏ phần cứng nhân/chia nhằm tiết kiệm diện tích.
2. Viết Testbench quét vét cạn 2048 tổ hợp ngõ vào, xác nhận cờ báo và trạng thái LED 7 đoạn hoạt động chính xác tuyệt đối.

---

### PHẦN C: CÂU HỎI PHÂN TÍCH MÃ & DỰ ĐOÁN DẠNG SÓNG

#### Câu C4.1: Phân tích Xung đột Nguồn lái trên Bus Ba trạng thái
Xét đoạn mã mô tả bus dùng chung sau:

```verilog
module bus_conflict_demo (
    input  wire i_en_a,
    input  wire i_en_b,
    input  wire i_data_a,
    input  wire i_data_b,
    output wire o_shared_bus
);
    bufif1 u_drv_a (o_shared_bus, i_data_a, i_en_a);
    bufif1 u_drv_b (o_shared_bus, i_data_b, i_en_b);
endmodule
```

Giả sử tại thời điểm $t = 10\text{ ns}$, ngõ vào có giá trị: `i_en_a = 1, i_data_a = 1` và `i_en_b = 1, i_data_b = 0`.
1. Trình mô phỏng ModelSim sẽ gán giá trị nào cho đường dây `o_shared_bus` tại thời điểm 10 ns? Tại sao?
2. Trong mạch phần cứng vi mạch thật (ASIC), hiện tượng vật lý gì sẽ xảy ra khi hai bộ đệm cùng lái hai mức logic đối nghịch nhau vào một đường dây kim loại?
3. Hãy vẽ lại sơ đồ mạch chuẩn mực bằng cách sử dụng bộ dồn kênh MUX để thay thế hoàn toàn bus ba trạng thái trên.

#### Câu C4.2: Phân tích Cơ chế Sinh Phần cứng của `generate for`
Cho đoạn mã Verilog-2001 sau (lưu ý chỉ số tăng dần `k` kết hợp ánh xạ `j = WIDTH - 2 - k` để duyệt từ MSB xuống LSB an toàn):

```verilog
module gen_logic_demo #(
    parameter WIDTH = 4
) (
    input  wire [WIDTH-1:0] i_x,
    output wire [WIDTH-1:0] o_y
);
    assign o_y[WIDTH-1] = i_x[WIDTH-1];

    genvar k;
    generate
        for (k = 0; k < WIDTH - 1; k = k + 1) begin : gen_g2b
            wire w_xor_out;
            assign w_xor_out             = o_y[WIDTH - 1 - k] ^ i_x[WIDTH - 2 - k];
            assign o_y[WIDTH - 2 - k]    = w_xor_out;
        end
    endgenerate
endmodule
```

**Yêu cầu:**
1. Vẽ sơ đồ phần cứng chi tiết tương ứng với cấu trúc mạch được sinh ra khi tham số `WIDTH = 4` (ghi rõ chỉ số bit `o_y[3..0]` và `i_x[3..0]`).
2. Mạch trên thực hiện chức năng chuyển đổi mã gì trong kỹ thuật số? Tại sao đoạn mã phải dùng biến đếm tăng `k = 0..WIDTH-2` kết hợp `WIDTH - 2 - k` thay vì viết trực tiếp `for (j = WIDTH - 2; j >= 0; j = j - 1)`?
3. Nếu trong Testbench (`tb_top`) khởi tạo thực thể này với tên `u_dut`, muốn quan sát dây trung gian `w_xor_out` của bước lặp `k = 2` (ứng với bit ngõ ra `o_y[0]`), ta phải viết Tên đường dẫn phân cấp (Hierarchical Name) như thế nào?
