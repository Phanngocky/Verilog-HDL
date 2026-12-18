# Bài tập Chương 2. Cấu trúc Module, Phân cấp Thiết kế & Nhập môn Testbench

> **Nguồn trích xuất:** Phần Bài tập từ [Chương 2 (`THEORY/chuong-02-cau-truc-module-phan-cap-va-testbench.md`)](../THEORY/chuong-02-cau-truc-module-phan-cap-va-testbench.md)  
> **Mã nguồn mẫu & kịch bản mô phỏng:** [`src/ch02/`](../src/ch02/) · **Tra cứu nhanh:** [Phụ lục A](../THEORY/phu-luc-a-bang-tra-cuu-nhanh-verilog-2001.md) · [Phụ lục C (ModelSim)](../THEORY/phu-luc-c-huong-dan-modelsim-va-danh-muc-ma-nguon.md)

---

## 2.10. Câu hỏi ôn tập và Bài tập thực hành

> Các bài tập dưới đây áp dụng cơ chế tham số hóa cá nhân mật độ cao theo 3 chữ số cuối của MSSV ($D_2, D_1, D_0$), chỉ số $M = (D_1 + D_0) \bmod 4 \in \{0,1,2,3\}$ và chuỗi `ID_TAG` theo **Phụ lục C**. Mọi tệp bài nộp phải mở đầu bằng `` `timescale 1ns/1ps `` và `` `default_nettype none `` (kết thúc bằng `` `default_nettype wire ``), đạt `0 Errors, 0 Warnings` ở **cả hai bước `vlog -lint` và `vsim`**.

### Phần A: Bài tập Cốt lõi (Bắt buộc)

#### Bài 2.1: Bắt lỗi cú pháp cổng & Quy tắc kiểu dữ liệu `wire` / `reg` (4 biến thể)
Cho đoạn mã sau chứa cố ý **đúng 5 nhóm lỗi kỹ thuật nghiêm trọng**:

```verilog
Module bai2_1_gate_bug (i_a, i_b, i_sel, o_y );
    input  i_a, i_b, i_sel;
    output o_y );
    assign o_y = i_sel ? (i_a & i_b) : (i_a | i_b);
Endmodule

module tb_bai2_1_bug;
    wire a, b, sel;
    reg  y_out;

    bai2_1_gate_bug dut (.i_a(a), .i_b(b), .i_sel(sel), .o_y(y));
    initial begin
        a = 0; b = 1; sel = 1;
        #10 $display("y = %b", y_out);
        $finish;
    end
endmodule
```

1. **Rà lỗi bằng mắt trước khi biên dịch** *(lưu ý: trình biên dịch sẽ dừng ngay tại lỗi cú pháp đầu tiên, nên người học cần phân tích đủ cả 5 nhóm lỗi rồi mới sửa tuần tự)*:
   - (1) Từ khóa `Module` / `Endmodule` viết hoa (Verilog phân biệt chữ hoa/thường);
   - (2) Thừa dấu ngoặc `)` tại dòng `output o_y );`;
   - (3) Gán biến kiểu `wire` (`a, b, sel`) bên trong khối `initial`;
   - (4) Tín hiệu `y` tại `.o_y(y)` chưa được khai báo (tạo dây ngầm 1-bit và lệch tên so với `y_out`);
   - (5) `y_out` khai báo kiểu `reg` không có nguồn lái (và nếu nối thẳng vào `.o_y(y_out)` sẽ gây lỗi `(vsim-3053)` vì ngõ ra module con phải nối vào `wire`).
2. Sửa lại module trên theo chuẩn khai báo **ANSI-style (Verilog-2001)** trong `<MSSV>_bai2_1.v`, trong đó logic nhánh `i_sel = 0` phân nhóm theo $M = (D_1 + D_0) \bmod 4$:
   - $M = 0$: `i_a ^ i_b` ; $M = 1$: `~(i_a ^ i_b)` ; $M = 2$: `~(i_a & i_b)` ; $M = 3$: `~(i_a | i_b)`.
3. Viết Testbench `<MSSV>_tb_bai2_1.v` quét đủ 8 tổ hợp, in `ID_TAG`, đạt `0 Errors, 0 Warnings` ở cả `vlog -lint` và `vsim`.

#### Bài 2.2: Thí nghiệm Kết nối theo Vị trí vs Theo tên trên Hàm Không Giao hoán (4 biến thể)
Tính $M = (D_1 + D_0) \bmod 4$:
1. Trong `<MSSV>_bai2_2.v`, xây dựng 2 module con:
   - `sub_stage1 (i_a, i_b, o_mid)`: tính `i_a & i_b` nếu $M \in \{0, 2\}$; tính `i_a | i_b` nếu $M \in \{1, 3\}$.
   - `sub_stage2 (i_mid, i_c, o_f)`: hiện thực **hàm không giao hoán** `o_f = i_mid & ~i_c` nếu $M \in \{0, 1\}$, hoặc `o_f = ~i_mid & i_c` nếu $M \in \{2, 3\}$.
2. Ghép thành module cha `<MSSV>_logic_named` dùng kết nối theo tên `.port(sig)`. Đồng thời tạo `<MSSV>_logic_pos_bug` dùng **kết nối theo vị trí** nhưng cố ý tráo nhầm thứ tự hai ngõ vào `(i_c, w_mid, o_f)` khi gọi `sub_stage2`. Vì `sub_stage2` không giao hoán, lỗi tráo dây chắc chắn làm sai ngõ ra `o_f` dù trình biên dịch không báo lỗi!
3. Viết Testbench `<MSSV>_tb_bai2_2.v` quét đủ 8 tổ hợp, dùng **Tên đường dẫn phân cấp** truy cập `w_mid` bên trong cả hai module và chỉ rõ các tổ hợp làm hai ngõ ra sai lệch.

#### Bài 2.3: Thiết kế `MUX 4:1` $W$-bit phân cấp từ các khối `MUX 2:1` (8 biến thể)
1. Xác định độ rộng bus $W = 2 + ((D_1 + D_0) \bmod 4)$ bit (từ 2 đến 5 bit) và quy ước đảo thứ tự kênh chọn theo $D_2 \bmod 2$ ($0$: chuẩn `00->d0..11->d3`; $1$: đảo `00->d3..11->d0`).
2. Vẽ sơ đồ khối và **cây phân cấp thiết kế** (chỉ rõ module cha, các thực thể con `mux2_wbit` và dây nối trung gian) trước khi viết mã Verilog.
3. Xây dựng module lá `mux2_wbit #(parameter WIDTH = 2)` chọn giữa hai bus $W$-bit.
4. Trong `<MSSV>_bai2_3.v`, dùng đúng 3 thực thể `mux2_wbit` ghép thành `<MSSV>_mux4_hier #(parameter WIDTH = 2)` và viết bản đối chiếu `<MSSV>_mux4_df`.
5. Viết Testbench kiểm tra quét đủ 4 trạng thái `i_sel` với 16 mẫu dữ liệu `$random` trên ModelSim, tự động đối chiếu `o_y_hier === o_y_df` (`err_cnt == 0`).

#### Bài 2.4: Thiết kế Bộ tách kênh `DEMUX 1:4` phân cấp từ các khối `DEMUX 1:2`
1. Thiết kế module lá `demux1to2` có ngõ vào `i_in`, ngõ chọn `i_sel` và 2 ngõ ra `o_y0`, `o_y1`.
2. Trong `<MSSV>_bai2_4.v`, dùng 3 thực thể `demux1to2` ghép thành `<MSSV>_demux1to4_hier` phân phối 1-bit `i_in` đến 1 trong 4 ngõ ra `o_y[3:0]` theo `i_sel[1:0]`, kèm bản đối chiếu `assign` trực tiếp.
3. Viết Testbench thử đủ 8 tổ hợp `(i_in, i_sel[1:0])`, xác nhận hai phong cách đồng nhất 100%.

#### Bài 2.5: Thiết kế Bộ giải mã `Decoder 3:8` phân cấp đặc tả đầy đủ cực tính (4 biến thể)
1. Kế thừa module `dec2to4_en` từ `ex04_hier_mux4_dec3to8.v` thông qua danh sách tệp `filelist.f`.
2. Trong `<MSSV>_bai2_5.v`, thiết kế `<MSSV>_dec3to8_custom` có chân cho phép `i_en` (hoặc `i_en_n`) và ngõ vào `i_a[2:0]` phân nhóm theo $M = (D_1 + D_0) \bmod 4$:
   - $M = 0$: `i_en` tích cực mức cao, `o_y` tích cực mức cao (khi không cho phép `i_en = 0` → `o_y = 8'h00`; khi `i_en = 1, i_a = 0` → `8'b0000_0001`).
   - $M = 1$: `i_en` tích cực mức cao, `o_y` tích cực mức thấp như IC 74LS138 (khi `i_en = 0` → **`o_y = 8'hFF`**; khi `i_en = 1, i_a = 0` → `8'b1111_1110`).
   - $M = 2$: `i_en_n` tích cực mức thấp, `o_y` tích cực mức cao (khi `i_en_n = 1` → `o_y = 8'h00`).
   - $M = 3$: `i_en_n` tích cực mức thấp, `o_y` tích cực mức thấp (khi `i_en_n = 1` → **`o_y = 8'hFF`**).
3. Ghép mạch từ 2 thực thể `dec2to4_en` kết hợp logic đảo phù hợp. Viết Testbench kiểm chứng vét cạn đủ 16 tổ hợp (8 tổ hợp tắt + 8 tổ hợp bật).

---

### Phần B: Bài tập Nâng cao (Khuyến khích)

#### Bài 2.6: Bộ Cộng/Trừ toàn phần 1-bit kế thừa `half_adder_dataflow` *(Bắt buộc — 45 phút)*
Tái sử dụng trực tiếp mô-đun `half_adder_dataflow` đã trình bày ở Chương 1 (Mục 1.5.2), tính $M = (D_1 + D_0) \bmod 4$:
1. Trong `<MSSV>_bai2_6.v`, thiết kế `<MSSV>_full_add_sub_1bit` có 4 ngõ vào (`i_a`, `i_b`, `i_cin`, `i_sub`) và 2 ngõ ra (`o_res`, `o_cout`):
   - $M \in \{0, 2\}$: `i_sub = 0` thực hiện cộng ($a + b + c_{\text{in}}$); `i_sub = 1` thực hiện trừ ($a + \overline{b} + c_{\text{in}}$).
   - $M \in \{1, 3\}$: đảo cực tính `i_sub` (`1` cộng, `0` trừ).
   - Ngoài ra, nếu $M \in \{2, 3\}$, bổ sung thêm ngõ ra cờ lan truyền `o_prop = i_a ^ (i_b ^ sub_eff)` và cờ sinh nhớ `o_gen = i_a & (i_b ^ sub_eff)`.
2. Ghép từ 2 thực thể `half_adder_dataflow`. Viết Testbench quét đủ 16 tổ hợp.

#### Bài 2.7: Tham số hóa Module nhiều tầng & Kiểm thử Ngẫu nhiên (4 biến thể, không trùng `WIDTH=4`)
Kế thừa cấu trúc tham số hóa từ Ví dụ 2.3:
1. Xác định độ rộng bus cá nhân $W = 5 + (D_0 \bmod 4)$ (nhận giá trị từ **5 đến 8 bit**, luôn khác với bản chuẩn `WIDTH = 4`) và chọn nhóm phép toán theo $M = (D_1 + D_0) \bmod 4$:
   - $M = 0$: `i_sel=1` → `(i_a & i_b) | (i_c & i_d)` ; `i_sel=0` → `(i_a ^ i_b) & (i_c ^ i_d)`.
   - $M = 1$: `i_sel=1` → `~((i_a & i_b) | (i_c & i_d))` ; `i_sel=0` → `(i_a | i_b) ^ (i_c | i_d)`.
   - $M = 2$: `i_sel=1` → `(i_a | i_b) & (i_c | i_d)` ; `i_sel=0` → `(i_a & i_b) ^ (i_c & i_d)`.
   - $M = 3$: `i_sel=1` → `(i_a ^ i_b) | (i_c ^ i_d)` ; `i_sel=0` → `~((i_a | i_b) & (i_c | i_d))`.
2. Bắt buộc ghép từ các module con có tham số và ghi đè theo tên `#(.WIDTH(WIDTH))`.
3. Viết Testbench khởi tạo đồng thời 2 thực thể (`WIDTH = 4` và `WIDTH = W`), kiểm chứng tối thiểu **4 ca góc biên (`all-0`, `all-1`, `55`, `AA`) + 64 vector ngẫu nhiên bằng `$random(seed)`**.

#### Bài 2.8: Bộ chọn kênh `MUX 8:1` phân cấp 2 tầng từ `MUX 4:1` và `MUX 2:1`
1. Kế thừa trực tiếp `mux2_dataflow` (đã trình bày ở Ví dụ 1.4 Chương 1) và `mux4to1_hier` (Ví dụ 2.4 Chương 2) thông qua biên dịch đa tệp (`filelist.f`).
2. Trong `<MSSV>_bai2_8.v`, dùng 2 thực thể `mux4to1_hier` ở tầng 1 và 1 thực thể `mux2_dataflow` ở tầng 2 lắp thành `<MSSV>_mux8to1_hier` chọn 1 trong 8 bit `i_d[7:0]` theo `i_sel[2:0]`.
3. Viết Testbench quét đủ 8 kênh chọn với 32 mẫu dữ liệu `$random`, đối chiếu với `assign o_y = i_d[i_sel];`.

#### Bài 2.9: Bộ Cộng/Trừ 4-bit phân cấp & Kiểm chứng Bắt buộc Cờ Tràn Số có dấu *(Nâng cao — 60 phút · Bài gốc kế thừa sang Chương 3 & 4)*
*(Lưu ý kế thừa: sau thời hạn nộp Bài 2.9, giảng viên sẽ cung cấp khung mã tham chiếu `<ref>_add_sub_4bit` cho người học cần đối chiếu trước khi thực hiện Bài 3.7 và Bài 4.3).*
1. Kế thừa 4 thực thể `<MSSV>_full_add_sub_1bit` từ Bài 2.6 để ghép thành bộ cộng/trừ 4-bit `<MSSV>_add_sub_4bit` trong `<MSSV>_bai2_9.v`.
2. Quy ước số học **bù 2 có dấu 4-bit** (dải biểu diễn từ $-8$ đến $+7$, tức `4'b1000` đến `4'b0111`):
   - Phép trừ thực hiện bằng cộng bù 2: $A - B = A + \overline{B} + 1$ (nối `i_cin` của tầng 0 bằng mức tích cực của phép trừ).
   - **Lưu ý cờ nhớ phép trừ:** Khi hiểu không dấu, cờ `o_cout` trong phép trừ bù 2 bằng $\overline{\text{Borrow}}$ (`o_cout = 1` nghĩa là không mượn, `o_cout = 0` nghĩa là có mượn).
   - Xuất cờ báo tràn số có dấu **`o_overflow = w_c3 ^ o_cout`** (cờ này tương đương biểu thức theo bit dấu: `~(a3 ^ b_eff3) & (a3 ^ sum3)`).
3. Viết Testbench kiểm chứng gồm **2 nhóm bắt buộc**:
   - **Nhóm 1 — 4 ca góc biên tràn bắt buộc:** `(+7) + (+1)` (tràn dương, `o_overflow = 1`), `(-8) + (-1)` (tràn âm, `o_overflow = 1`), `(-8) - (+1)` (tràn âm phép trừ, `o_overflow = 1`), `(+7) - (-1)` (tràn dương phép trừ, `o_overflow = 1`).
   - **Nhóm 2 — 2 phép tính cá nhân hóa từ MSSV:**
     - $A_{\text{riêng}} = ((D_2 \times 10 + D_1) \bmod 15) + 1$ (trong dải $1..15$, tránh tầm thường bằng `0`)
     - $B_{\text{riêng}} = ((D_1 \times 10 + D_0) \bmod 15) + 1$
     Thực hiện cả $A_{\text{riêng}} + B_{\text{riêng}}$ và $A_{\text{riêng}} - B_{\text{riêng}}$, dùng tên phân cấp in rõ các bit nhớ nội bộ `w_c1..w_c3` lên Transcript.

#### Bài 2.10: Kết hợp Thiết kế Phân cấp với Thanh ghi Đồng bộ RTL (Áp dụng Mục 2.7.3)
Kế thừa trực tiếp module `adder_4bit` từ Ví dụ 2.2 mà không sửa đổi tệp gốc:
1. Thiết kế module đỉnh `<MSSV>_adder_4bit_sync` (trong `<MSSV>_bai2_10.v`) có thêm `i_clk`, `i_rst_n` (hoặc `i_rst`). Khởi tạo lõi `adder_4bit u_core (...)` bên trong và chốt `o_sum`, `o_cout` qua Flip-Flop theo `posedge i_clk`, tùy biến 4 kiểu Reset theo $M = (D_1 + D_0) \bmod 4$ (tương tự Bài 1.10).
2. Áp dụng đúng kỹ thuật ở **Mục 2.7.3**: tạo xung clock chu kỳ $10\text{ ns}$ (`always #5 clk = ~clk;`), giữ Reset qua 2 chu kỳ, và **cấp dữ liệu ngõ vào tại cạnh xuống `@(negedge clk)`** để tránh Race Condition.
3. Mở cửa sổ Wave, kéo cả `u_dut.u_core.o_sum` (tổ hợp) và `o_sum` (thanh ghi), đặt cursor chỉ rõ độ trễ chốt nửa chu kỳ đến một chu kỳ giữa hai tín hiệu.

---

### Phần C: Câu hỏi Phân tích mã nguồn và Suy luận Dạng sóng

#### Câu C2.1: Phân tích Xung đột Nguồn lái giữa `reg` và `output` trên ModelSim 20.1
Một người viết mã khai báo Testbench như sau để kiểm tra module `adder_4bit`:

```verilog
`timescale 1ns/1ps
`default_nettype none

module tb_adder_bug;
    reg  [3:0] a, b;
    reg        cin;
    reg  [3:0] sum;   // <-- Khai báo reg cho ngõ ra
    wire       cout;

    adder_4bit u_dut (
        .i_a    (a),
        .i_b    (b),
        .i_cin  (cin),
        .o_sum  (sum), // <-- Nối reg vào output
        .o_cout (cout)
    );

    initial begin
        a = 4'd3; b = 4'd5; cin = 1'b0;
        #10;
        $display("sum = %d", sum);
        $finish;
    end
endmodule

`default_nettype wire
```

**Yêu cầu:**
1. Trên **ModelSim 20.1**, hãy cho biết lỗi xảy ra ở bước biên dịch (`vlog`) hay bước nạp khai triển (`vsim`), và trích dẫn chính xác thông báo lỗi chuẩn:
   `# ** Error (suppressible): (vsim-3053) Illegal output or inout port connection for port 'o_sum'.`
2. Phân tích nguyên lý vật lý trong Verilog-2001: Bản chất của biến `reg` là gì, tại sao nó không thể tiếp nhận tín hiệu từ cổng `output` của module con, và chuẩn SystemVerilog (`logic`) xử lý tình huống này khác như thế nào?

#### Câu C2.2: Phân tích Tính Đóng gói Hộp đen và Giới hạn Tổng hợp của Tên phân cấp
Xét đoạn mã RTL sau:

```verilog
`timescale 1ns/1ps
`default_nettype none

module block_b (
    input  wire i_clk,
    input  wire i_data,
    output reg  o_q
);
    always @(posedge i_clk) begin
        // Đọc trực tiếp dây trung gian nằm sâu trong module khác
        o_q <= i_data ^ top_chip.u_block_a.u_sub.w_internal_node;
    end
endmodule

`default_nettype wire
```

**Yêu cầu:**
1. Đoạn mã trên có thể chạy mô phỏng bình thường trên ModelSim được không?
2. Khi đưa đoạn mã trên vào công cụ tổng hợp logic (Quartus, Vivado, Design Compiler), kết quả sẽ ra sao?
3. Việc dùng tên phân cấp xuyên tầng phá vỡ nguyên tắc thiết kế nào? Trình bày **giải pháp thiết kế RTL chuẩn mực** (đưa tín hiệu `w_internal_node` ra tường minh qua danh sách cổng `output` của `u_sub`/`block_a` rồi nối sang `input` của `block_b` ở tầng đỉnh) và phân biệt với **giải pháp chỉ dành cho gỡ lỗi/kiểm chứng mô phỏng** (đọc từ Testbench hoặc dùng chỉ thị `bind` trong SystemVerilog — Chương 9).
