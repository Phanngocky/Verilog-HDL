# Bài tập Chương 1. Tổng quan về Quy trình Thiết kế Vi mạch & Ngôn ngữ Verilog

> **Nguồn trích xuất:** Phần Bài tập từ [Chương 1 (`THEORY/chuong-01-tong-quan-vi-mach-va-verilog.md`)](../THEORY/chuong-01-tong-quan-vi-mach-va-verilog.md)  
> **Mã nguồn mẫu & kịch bản mô phỏng:** [`src/ch01/`](../src/ch01/) · **Tra cứu nhanh:** [Phụ lục A](../THEORY/phu-luc-a-bang-tra-cuu-nhanh-verilog-2001.md) · [Phụ lục C (ModelSim)](../THEORY/phu-luc-c-huong-dan-modelsim-va-danh-muc-ma-nguon.md)

---

## 1.8. Câu hỏi ôn tập và Bài tập thực hành

> Các bài tập dưới đây áp dụng cơ chế tham số hóa cá nhân mật độ cao theo 3 chữ số cuối của Mã số cá nhân (MSSV, ký hiệu $D_2, D_1, D_0$), chỉ số phân nhóm $M = (D_1 + D_0) \bmod 4 \in \{0, 1, 2, 3\}$ và chuỗi nhận diện `ID_TAG` theo quy định tại **Phụ lục C**. Mọi tệp mã nguồn bài nộp phải mở đầu bằng `` `timescale 1ns/1ps `` và `` `default_nettype none `` (kết thúc bằng `` `default_nettype wire ``), biên dịch `vlog -vlog01compat -lint` đạt `0 Errors, 0 Warnings`.

### Phần A: Bài tập Cốt lõi (Bắt buộc)

#### Bài 1.1: Luồng thiết kế vi mạch & So sánh bản chất thực thi C vs Verilog
1. Vẽ lại sơ đồ luồng thiết kế số định hướng từ Đặc tả kỹ thuật đến phần cứng đích (theo Hình 1.1), phân định rõ chặng chung (Đặc tả, RTL, Functional Simulation & Verification, RTL Synthesis + Equivalence Check) và hai nhánh triển khai riêng cho **FPGA** (Technology Mapping, Place & Route, Timing Analysis, Bitstream) và **ASIC** (Floorplan, Placement & CTS, Routing, STA/DRC/LVS, GDSII & Tape-out).
2. Cho đoạn mã tính toán:
   - Trong C: `y = a + b; z = y * c;`
   - Trong Verilog: `assign y = a + b; assign z = y * c;`
   
   Phân tích chi tiết sự khác nhau về cơ chế hoạt động bên trong: CPU thực thi đoạn mã C như thế nào (thanh ghi lệnh, ALU, chu kỳ máy) và mạch phần cứng Verilog vận hành ra sao (cổng logic, dây dẫn lan truyền tín hiệu).

#### Bài 1.2: Xây dựng cổng logic cơ bản từ Cổng phổ quát NAND2 / NOR2 *(Bắt buộc — 45 phút)*
Tính $M = (D_1 + D_0) \bmod 4$ và độ rộng vector $W = 1 + (D_2 \bmod 2)$ bit ($1$-bit hoặc $2$-bit) trong tệp `<MSSV>_bai1_2.v`. Bộ 3 hàm logic và loại cổng phổ quát được quy định theo bảng sau:

| Chỉ số $M$ | Loại cổng phổ quát | 3 hàm logic cần hiện thực |
| :---: | :---: | :--- |
| $M = 0$ | Chỉ dùng `nand` | `NOT`, `AND2`, `OR2` |
| $M = 1$ | Chỉ dùng `nor` | `NOT`, `AND2`, `OR2` |
| $M = 2$ | Chỉ dùng `nand` | `NOT`, `OR2`, `XOR2` |
| $M = 3$ | Chỉ dùng `nor` | `NOT`, `AND2`, `XNOR2` |

1. **Module 1 (Dataflow):** Dùng phép gán liên tục `assign` hiện thực đúng 3 hàm logic tương ứng với chỉ số $M$ trong bảng trên (áp dụng từng bit nếu $W = 2$).
2. **Module 2 (Universal Gate):** Chỉ sử dụng duy nhất loại cổng nguyên thủy (`nand` hoặc `nor`) theo bảng trên để ghép lại đúng 3 hàm logic đó.
3. Viết Testbench `<MSSV>_tb_bai1_2.v` quét vét cạn toàn bộ $2^{2W}$ tổ hợp ngõ vào bằng phép so sánh 4-trạng thái `!==`, in thông báo `PASS` lên Transcript.

#### Bài 1.3: Hiện thực hàm logic 2 biến có chân cho phép theo 3 phong cách (8 biến thể)
Xác định hàm mục tiêu theo $M = (D_1 + D_0) \bmod 4$ và cực tính chân cho phép `i_en` theo $D_2$:
- Hàm mục tiêu:
  - $M = 0$: **`XOR2`** ($y = a \oplus b$)
  - $M = 1$: **`XNOR2`** ($y = \overline{a \oplus b}$)
  - $M = 2$: **Hàm kéo theo ngược** ($y = a \cdot \overline{b}$)
  - $M = 3$: **Hàm kéo theo** ($y = \overline{a} + b$)
- Chân cho phép `i_en`: $D_2$ chẵn → tích cực mức cao (`i_en = 0` ép ngõ ra về `0`); $D_2$ lẻ → tích cực mức thấp (`i_en_n = 1` ép ngõ ra về `0`).

Yêu cầu thực hiện trong `<MSSV>_bai1_3.v` bằng 3 module độc lập (Gate-level, Dataflow `assign`, Behavioral `always @(*)` với `if-else`) và viết Testbench đối chiếu song song cả 3 module trên đủ 8 tổ hợp ngõ vào.

#### Bài 1.4: Thiết kế MUX 2:1 đa bit và Bộ giải mã 1-sang-2 có Enable (8 biến thể)
Xác định $M = (D_1 + D_0) \bmod 4$ và độ rộng dữ liệu MUX $W = 1 + (D_2 \bmod 2)$ bit:
1. **MUX 2:1 (`mux2_custom`, độ rộng** $W$ **bit):** Hiện thực theo 2 phong cách (Gate-level và Dataflow):
   - $M \in \{0, 2\}$: `i_sel = 1` chọn `i_d1`, `i_sel = 0` chọn `i_d0`.
   - $M \in \{1, 3\}$: `i_sel = 0` chọn `i_d1`, `i_sel = 1` chọn `i_d0`.
2. **Bộ giải mã 1-sang-2 (`dec1to2_en`, ngõ vào `i_en`, `i_a`; ngõ ra `o_y[1:0]`):**
   - $M = 0$: `i_en` tích cực mức cao, `o_y` tích cực mức cao (khi tắt: `2'b00`).
   - $M = 1$: `i_en` tích cực mức cao, `o_y` tích cực mức thấp (khi tắt: `2'b11`).
   - $M = 2$: `i_en` tích cực mức thấp (`i_en_n`), `o_y` tích cực mức cao (khi tắt: `2'b00`).
   - $M = 3$: `i_en` tích cực mức thấp (`i_en_n`), `o_y` tích cực mức thấp (khi tắt: `2'b11`).
3. Viết Testbench quét vét cạn toàn bộ trạng thái cho cả hai module trên ModelSim.

#### Bài 1.5: Rút gọn Bìa Karnaugh cá nhân hóa không suy biến *(Bắt buộc — 45 phút)*
1. Xét các hàm Boole 2 biến $f(a, b)$ có bảng chân trị 4-bit $N = (b_3 b_2 b_1 b_0)_2$. Loại bỏ toàn bộ 6 hàm suy biến ($N \in \{0, 15\}$ là hàm hằng; $N \in \{3, 5, 10, 12\}$ chỉ phụ thuộc 1 biến $a$ hoặc $b$), tập 10 giá trị hợp lệ là:

$$
\mathcal{S} = \{1,\; 2,\; 4,\; 6,\; 7,\; 8,\; 9,\; 11,\; 13,\; 14\}
$$

2. Tính chỉ số $k = (D_2 \times 3 + D_1 \times 2 + D_0) \bmod 10$ (kết hợp cả 3 chữ số cuối MSSV) và chọn $N_{\text{dung}} = \mathcal{S}[k]$ (đánh chỉ số từ $0$ đến $9$); chọn dạng rút gọn chuẩn theo $D_2$: $D_2$ chẵn rút gọn dạng **SOP** (*Sum of Products*), $D_2$ lẻ rút gọn dạng **POS** (*Product of Sums*) → tạo 20 biến thể.
3. Biểu diễn $N_{\text{dung}}$ thành 4 bit $b_3 b_2 b_1 b_0$ và lập bảng chân trị $f(a, b)$ theo thứ tự:
   - $(a=0, b=0) \rightarrow b_3$, $(a=0, b=1) \rightarrow b_2$, $(a=1, b=0) \rightarrow b_1$, $(a=1, b=1) \rightarrow b_0$.
4. Sau khi xác định giá trị hàm theo thứ tự bảng chân trị (`00 → 01 → 10 → 11`), chuyển các giá trị tương ứng vào bản đồ Karnaugh 2 biến theo thứ tự **Gray Code** (`00 → 01 → 11 → 10`), rồi rút gọn biểu thức tối thiểu theo dạng đã chọn ở bước 2.
5. Từ biểu thức Boole rút gọn ở bước 4, vẽ sơ đồ cổng logic tương ứng, sau đó viết 2 module trong `<MSSV>_bai1_5.v`: một module dùng `assign` theo biểu thức rút gọn, một module lắp từ các cổng `and`, `or`, `not`. Viết Testbench kiểm chứng đối chiếu hai ngõ ra bằng `!==`.

---

### Phần B: Bài tập Nâng cao (Khuyến khích)

#### Bài 1.6: Thí nghiệm đối chiếu Sai lệch Mô phỏng và Tổng hợp (4 biến thể chắc chắn lệch)
Mở rộng từ Ví dụ 1.1 trong tệp phản mẫu `<MSSV>_bai1_6.v`, tính $M = (D_1 + D_0) \bmod 4$:
1. Thiết kế module cố ý thiếu danh sách độ nhạy và kịch bản kích thích 4 bước (mỗi bước $10\text{ ns}$) tương ứng:
   - $M = 0$: `always @(i_a) o_y = i_a | i_b;` (thiếu `i_b`) — Bước 1 `(0,0)` → Bước 2 `(0,1)` → Bước 3 `(1,1)` → Bước 4 `(0,1)`.
   - $M = 1$: `always @(i_b) o_y = i_a & i_b;` (thiếu `i_a`) — Bước 1 `(1,1)` → Bước 2 `(0,1)` → Bước 3 `(0,0)` → Bước 4 `(0,1)`.
   - $M = 2$: `always @(i_a) o_y = i_a ^ i_b;` (thiếu `i_b`) — Bước 1 `(0,0)` → Bước 2 `(0,1)` → Bước 3 `(1,0)` → Bước 4 `(0,0)`.
   - $M = 3$: `always @(i_b) o_y = ~(i_a | i_b);` (thiếu `i_a`) — Bước 1 `(0,0)` → Bước 2 `(1,0)` → Bước 3 `(1,1)` → Bước 4 `(1,0)`.
2. Chạy trên ModelSim, đặt cursor tại **Bước 2** để xác định thời điểm đầu tiên mà kết quả mô phỏng không còn phù hợp với hàm logic mong đợi, giải thích nguyên nhân do danh sách độ nhạy không đầy đủ và dự đoán cấu trúc logic mà công cụ tổng hợp có thể suy luận.
3. Sửa lại bằng `always @(*)` và chứng minh sai lệch biến mất hoàn toàn trên cả 4 bước.

#### Bài 1.7: Bộ Cộng/Trừ bán phần kế thừa `half_adder_dataflow` (4 biến thể)
Kế thừa trực tiếp module `half_adder_dataflow` của Ví dụ 1.2, tính $M = (D_1 + D_0) \bmod 4$:
1. Thiết kế module `<MSSV>_half_add_sub` có 3 ngõ vào (`i_a`, `i_b`, `i_mode`) và 3 ngõ ra: `o_res` (Sum/Diff), `o_cb` (Carry/Borrow), và cờ so sánh `o_cmp`.
2. Cực tính `i_mode`: $M \in \{0, 2\}$ thì `i_mode = 0` là Cộng ($a+b$), `i_mode = 1` là Trừ ($a-b$, $\text{Borrow} = \overline{a}\cdot b$); $M \in \{1, 3\}$ đảo ngược lại.
3. Cờ so sánh `o_cmp`: $M = 0 \rightarrow (a == b)$; $M = 1 \rightarrow (a > b)$; $M = 2 \rightarrow (a < b)$; $M = 3 \rightarrow (a \ne b)$.
4. Tận dụng ngõ ra của `half_adder_dataflow`, viết Testbench kiểm tra đủ 8 tổ hợp.

#### Bài 1.8: Thiết kế mức chuyển mạch Switch-level CMOS *(Tự chọn / Nâng cao — Đọc thêm)*
Dựa trên `cmos_inv` và `cmos_nand2` của Ví dụ 1.2, tính $M = (D_1 + D_0) \bmod 4$:
1. Xây dựng thêm cell `cmos_nor2` chỉ dùng `pmos`, `nmos`, `supply1`, `supply0` (2 PMOS nối tiếp kéo lên `vdd`, 2 NMOS song song kéo xuống `gnd`).
2. Hiện thực mạch đích tương ứng: $M = 0 \rightarrow$ `OR2` từ `cmos_nor2` + `cmos_inv`; $M = 1 \rightarrow$ `AND2` từ `cmos_nand2` + `cmos_inv`; $M = 2 \rightarrow$ `XOR2` từ 4 `cmos_nand2`; $M = 3 \rightarrow$ `XNOR2` từ 4 `cmos_nand2` + `cmos_inv`.
3. Chạy ModelSim với `add wave -r /*` và khảo sát các nút nội bộ `w_mid`.

#### Bài 1.9: Mạch tạo bit Chẵn - Lẻ (Parity Generator — 4 biến thể)
*(Lưu ý: Cần phân biệt **Parity bit** là bit được thêm vào dữ liệu để tổng số bit 1 thỏa mãn quy tắc chẵn/lẻ: $p_{\text{even}} = d_{W-1} \oplus \dots \oplus d_0$, $p_{\text{odd}} = \overline{d_{W-1} \oplus \dots \oplus d_0}$, với **Parity checker** là mạch kiểm tra dữ liệu nhận được có vi phạm quy tắc parity hay không. Trong bài này, `o_parity` là bit parity được tạo ra, không phải tín hiệu báo lỗi parity.)*
Tính $M = (D_1 + D_0) \bmod 4$:
1. Độ rộng dữ liệu $W = 3$ bit nếu $M \in \{0, 1\}$, $W = 4$ bit nếu $M \in \{2, 3\}$.
2. Kiểu Parity: Even Parity nếu $M \in \{0, 2\}$, Odd Parity nếu $M \in \{1, 3\}$.
3. Hiện thực đồng thời bằng 3 phong cách (Gate-level `xor`/`xnor`, Dataflow toán tử rút gọn `^`, Behavioral `always @(*)`) và viết Testbench quét vét cạn $2^W$ tổ hợp.

#### Bài 1.10: Kế thừa RTL có thanh ghi và Phân tích xung Reset giữa chu kỳ *(Mở rộng — Liên kết Chương 6, 45 phút)*
Kế thừa `half_adder_rtl_sync` từ Ví dụ 1.3, tính $M = (D_1 + D_0) \bmod 4$ và $P = D_2 \bmod 2$:
1. Cạnh lấy mẫu clock: $P = 0 \rightarrow$ `posedge i_clk`; $P = 1 \rightarrow$ `negedge i_clk`.
2. Tùy biến kiểu Reset theo $M$:
   - $M = 0$: Reset bất đồng bộ mức thấp (`negedge i_rst_n`).
   - $M = 1$: Reset đồng bộ mức thấp (`if (!i_rst_n)` trong khối `always @(posedge i_clk)` khi $P=0$ hoặc `always @(negedge i_clk)` khi $P=1$).
   - $M = 2$: Reset bất đồng bộ mức cao (`posedge i_rst`).
   - $M = 3$: Reset đồng bộ mức cao (`if (i_rst)` trong khối `always @(posedge i_clk)` khi $P=0$ hoặc `always @(negedge i_clk)` khi $P=1$).
3. Thiết lập chu kỳ clock $10\text{ ns}$ (xem thêm hướng dẫn chi tiết tạo clock/reset trong Testbench tại Mục 2.7.3 Chương 2). Sau khi chốt ngõ ra lên mức `1`, tạo xung Reset ngắn rộng $2\text{ ns}$ nằm hoàn toàn giữa hai cạnh tích cực liên tiếp của clock và giải thích phản ứng của `o_sum`, `o_carry`.

*(Ghi chú: Kiến thức nền tảng đầy đủ về cạnh xung nhịp, Flip-Flop và Reset đồng bộ/bất đồng bộ sẽ được học ở **Chương 6**; sinh viên thực hiện bài này ở mức quan sát trước và quay lại giải thích sâu cơ chế phần cứng khi học Chương 6.)*

---

### Phần C: Câu hỏi Phân tích mã nguồn và Suy luận Dạng sóng

#### Câu C1.1: Phân tích danh sách độ nhạy và Dự đoán dạng sóng
Xét đoạn mã Verilog sau mô tả một mạch tổ hợp:

```verilog
`timescale 1ns/1ps
`default_nettype none

module mystery_comb (
    input  wire in_a,
    input  wire in_b,
    output reg  out_y
);
    always @(in_a) begin
        out_y = in_a & in_b;
    end
endmodule

`default_nettype wire
```

Giả sử tại thời điểm $t = 0\text{ ns}$, Testbench thực hiện phép gán khởi tạo `in_a = 1'b0; in_b = 1'b0;` (làm `in_a` chuyển từ `x` sang `0` nên khối `always @(in_a)` kích hoạt lần đầu và gán `out_y = 0`). Tiến trình kích thích tiếp theo diễn ra như sau:
- Tại $t = 10\text{ ns}$: `in_b` chuyển từ `0` lên `1`, `in_a` giữ nguyên mức `0`.
- Tại $t = 20\text{ ns}$: `in_a` chuyển từ `0` lên `1`, `in_b` giữ nguyên mức `1`.
- Tại $t = 30\text{ ns}$: `in_b` chuyển từ `1` xuống `0`, `in_a` giữ nguyên mức `1`.
- Tại $t = 40\text{ ns}$: `in_a` chuyển từ `1` xuống `0`, `in_b` giữ nguyên mức `0`.

**Yêu cầu:**
1. Vẽ dạng sóng của `out_y` theo thời gian mô phỏng (ModelSim). Nhận xét thêm: nếu trước $t = 0\text{ ns}$ khối `always @(in_a)` chưa từng được kích hoạt (không có sự kiện trên `in_a`), giá trị ban đầu của `out_y` là gì (`x`)?
2. Vẽ dạng sóng của `out_y` trên mạch phần cứng thực tế sau khi đoạn mã trên được đưa qua công cụ tổng hợp logic (cổng AND 2 ngõ vào).
3. Chứng minh rằng tại $10\text{–}20\text{ ns}$ kết quả mô phỏng chỉ *ngẫu nhiên trùng khớp* với mạch thật, còn khoảng sai lệch thực sự duy nhất xảy ra trong $30\text{ ns} \le t < 40\text{ ns}$ (mô phỏng giữ `1` trong khi phần cứng thật ra `0`), và giải thích nguyên nhân gốc rễ.

#### Câu C1.2: Phân tích Phần cứng Suy diễn từ Phép gán
Cho hai đoạn mã Verilog sau:

```verilog
// Đoạn mã 1:
module code_opt1 (
    input  wire       clk,
    input  wire [3:0] in_a,
    input  wire [3:0] in_b,
    output wire [3:0] out_s
);
    assign out_s = in_a + in_b;
endmodule

// Đoạn mã 2:
module code_opt2 (
    input  wire       clk,
    input  wire [3:0] in_a,
    input  wire [3:0] in_b,
    output reg  [3:0] out_s
);
    always @(posedge clk) begin
        out_s <= in_a + in_b;
    end
endmodule
```

**Yêu cầu:**
1. Vẽ sơ đồ khối phần cứng tương ứng được sinh ra bởi công cụ tổng hợp cho Đoạn mã 1 và Đoạn mã 2. Chỉ rõ các khối tổ hợp và các phần tử nhớ nhị phân nếu có.
2. Giả sử tần số xung clock `clk` là 100 MHz. Ở Đoạn mã 1, nếu ngõ vào `in_a` thay đổi ở giữa chu kỳ clock, ngõ ra `out_s` phản ứng như thế nào? Ở Đoạn mã 2, ngõ ra `out_s` phản ứng như thế nào?
3. Trong hai đoạn mã trên, đoạn mã nào có khả năng chống lan truyền xung nhọn tạm thời (Glitch) sang tầng mạch tiếp theo tốt hơn? Tại sao?
