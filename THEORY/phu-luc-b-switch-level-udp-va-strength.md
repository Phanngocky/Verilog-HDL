# Phụ lục B. Chủ đề Mở rộng: Switch-Level, Độ mạnh Tín hiệu & UDP (`IEEE 1364-2001/2005`)

> **Phạm vi & mục tiêu:** Phụ lục B tổng hợp ba chủ đề mô hình hóa chuyên sâu phục vụ thiết kế thư viện phần tử chuẩn (**ASIC** — *Application-Specific Integrated Circuit*) và mô phỏng tương tác mức mạch điện: **mô hình cấp chuyển mạch** (*Switch-Level Modeling*), **độ mạnh điều khiển / tích điện** (*Drive & Charge Strength*) và **phần tử nguyên thủy do người dùng định nghĩa** (**UDP** — *User-Defined Primitives*). Các nội dung này không dùng cho tổng hợp logic **RTL** (*Register-Transfer Level*) trên **FPGA** (*Field-Programmable Gate Array*), nên được tách riêng khỏi luồng bài học chính ở Chương 1–4.

---

## B.1. Mô hình hóa Cấp Chuyển mạch (*Switch-Level Modeling*)

Ở mức chuyển mạch, mạch số được biểu diễn trực tiếp bằng các linh kiện **MOSFET** (*Metal-Oxide-Semiconductor Field-Effect Transistor* — transistor hiệu ứng trường kim loại-oxit-bán dẫn) lý tưởng đóng/mở như những công tắc hai chiều hoặc một chiều kết nối tới nguồn nuôi `supply1` (`Vdd`) và đất `supply0` (`Gnd`).

<table align="center">
<thead>
<tr>
<th>Phần tử nguyên thủy</th>
<th>Cú pháp kết nối theo vị trí</th>
<th>Quy luật dẫn dòng</th>
</tr>
</thead>
<tbody>
<tr>
<td><code>nmos</code> / <code>rnmos</code></td>
<td><code>nmos u1 (drain, source, gate);</code></td>
<td align="justify">Dẫn từ <code>source</code> sang <code>drain</code> khi chân điều khiển <code>gate = 1</code>; ngắt trở kháng cao <code>z</code> khi <code>gate = 0</code> (tiền tố <code>r</code> là dạng có điện trở làm suy giảm độ mạnh).</td>
</tr>
<tr>
<td><code>pmos</code> / <code>rpmos</code></td>
<td><code>pmos u2 (drain, source, gate);</code></td>
<td align="justify">Dẫn khi chân điều khiển <code>gate = 0</code>; ngắt trở kháng cao <code>z</code> khi <code>gate = 1</code>.</td>
</tr>
<tr>
<td><code>cmos</code> / <code>rcmos</code></td>
<td><code>cmos u3 (out, in, n_ctrl, p_ctrl);</code></td>
<td align="justify">Cổng truyền bổ sung (<em>Transmission Gate</em>) kết hợp song song một <code>nmos</code> và một <code>pmos</code> (dẫn khi <code>n_ctrl = 1</code> và <code>p_ctrl = 0</code>).</td>
</tr>
<tr>
<td><code>tran</code>, <code>tranif1</code>, <code>tranif0</code></td>
<td><code>tranif1 u4 (io_a, io_b, ctrl);</code></td>
<td align="justify">Công tắc hai chiều kết nối trực tiếp hai dây <code>io_a</code> và <code>io_b</code>; <code>tran</code> luôn dẫn, <code>tranif1</code> dẫn khi <code>ctrl = 1</code>, <code>tranif0</code> dẫn khi <code>ctrl = 0</code>.</td>
</tr>
</tbody>
</table>
<p align="center"><em>Bảng B.1: Các phần tử chuyển mạch nguyên thủy mức transistor trong Verilog (IEEE 1364).</em></p>

### Sai lầm Thường gặp khi Mô hình hóa Transistor

Một sai lầm phổ biến khi viết mô hình cấp chuyển mạch là đưa thẳng biểu thức logic hành vi vào cực điều khiển *gate* của một cặp transistor đơn lẻ để rút gọn mạch:

```verilog
// [PHẢN MẪU — Không dùng toán tử hành vi ở cực gate trong mô hình Switch-Level]
pmos p1 (carry_comb, Vdd, ~(a & b));
nmos n1 (carry_comb, Gnd, a & b);
```

Cách viết trên vừa vi phạm triết lý mô hình cấp chuyển mạch (dùng thẳng toán tử hành vi `~(a & b)` và `a & b` thay vì dựng mạng kéo lên/kéo xuống bằng transistor), vừa tạo ra một cấu trúc không thể ánh xạ trực tiếp sang tế bào CMOS vật lý nếu chưa qua một cổng `NAND2` hoàn chỉnh.

Thiết kế chuẩn `half_adder_switch_fixed` xây dựng đúng mạng **CMOS** (*Complementary Metal-Oxide-Semiconductor*):
1. Khối kéo lên (*Pull-up Network*) gồm hai `pmos` mắc song song lên `supply1 vdd` và khối kéo xuống (*Pull-down Network*) gồm hai `nmos` mắc nối tiếp xuống `supply0 gnd` tạo thành cổng `cmos_nand2`, sau đó nối qua cổng đảo `cmos_inv` để thu được `carry_comb = a & b`.
2. Tín hiệu tổng `sum_comb = a ^ b` được lắp hoàn toàn bằng cổng truyền CMOS `cmos_tx_mux2` chọn giữa `b` (khi `a = 0`) và `~b` (khi `a = 1`, qua `cmos_inv`), không dùng phép toán hành vi xen vào tầng transistor.

<p align="center">
  <img src="../assets/appB/figB_01_cmos_switch_and_strength.png" alt="Mạng CMOS NAND2 nối tiếp Inverter tạo AND2 và Thang 8 cấp độ mạnh Drive/Charge Strength" width="94%">
</p>
<p align="center"><em>Hình B.1: Mạng CMOS chuẩn hóa thay thế biểu thức hành vi ở cực gate (trái) và Thang 8 cấp độ mạnh tín hiệu IEEE 1364 (phải).</em></p>

```verilog
// Trích ex01_switch_level_cmos.v: Cổng NAND2 CMOS & bộ cộng bán phần chuẩn chuyển mạch
module cmos_nand2 (
    output wire y,
    input  wire a,
    input  wire b
);
    supply1 vdd;
    supply0 gnd;
    wire    n_mid;

    pmos p_a (y, vdd, a);       // Pull-up song song
    pmos p_b (y, vdd, b);
    nmos n_top (y,     n_mid, a); // Pull-down nối tiếp
    nmos n_bot (n_mid, gnd,   b);
endmodule
```

---

## B.2. Độ mạnh Điều khiển (*Drive Strength*) & Độ mạnh Tích điện (*Charge Strength*)

Khi nhiều cổng hoặc bộ đệm cùng nối vào một dây `tri`, chuẩn **IEEE 1364-2001** dùng thang **8 cấp độ mạnh** (từ mức `7` mạnh nhất tới mức `0` yếu nhất) để phân giải xung đột logic trong mô phỏng (xem `Hình B.1` bên phải):

<table align="center">
<thead>
<tr>
<th>Giá trị độ mạnh</th>
<th>Từ khóa mức 0 / mức 1</th>
<th>Nhóm sử dụng</th>
<th>Ý nghĩa mô phỏng</th>
</tr>
</thead>
<tbody>
<tr>
<td><strong>7</strong> (mạnh nhất)</td>
<td><code>supply0</code> / <code>supply1</code></td>
<td>Nguồn nuôi / <em>Drive</em></td>
<td align="justify">Đường nguồn <code>Vdd</code> và đất <code>Gnd</code> lý tưởng; không nguồn nào thắng được.</td>
</tr>
<tr>
<td><strong>6</strong></td>
<td><code>strong0</code> / <code>strong1</code></td>
<td>Mặc định / <em>Drive</em></td>
<td align="justify">Độ mạnh mặc định của các cổng logic chuẩn và phép gán <code>assign</code>.</td>
</tr>
<tr>
<td><strong>5</strong></td>
<td><code>pull0</code> / <code>pull1</code></td>
<td>Điện trở kéo / <em>Drive</em></td>
<td align="justify">Cổng <code>pullup</code> / <code>pulldown</code> hoặc đầu ra bộ đệm yếu cấp điện trở kéo.</td>
</tr>
<tr>
<td><strong>4</strong></td>
<td><code>large</code></td>
<td>Tụ điện / <em>Charge</em></td>
<td align="justify">Dùng riêng cho dây <code>trireg</code> mô phỏng nút mạch có điện dung lớn.</td>
</tr>
<tr>
<td><strong>3</strong></td>
<td><code>weak0</code> / <code>weak1</code></td>
<td>Nguồn yếu / <em>Drive</em></td>
<td align="justify">Dùng cho mạch giữ trạng thái bus (<em>Bus Keeper</em>) để nguồn <code>strong</code> dễ dàng ghi đè.</td>
</tr>
<tr>
<td><strong>2</strong></td>
<td><code>medium</code></td>
<td>Tụ điện / <em>Charge</em></td>
<td align="justify">Dùng riêng cho dây <code>trireg</code> có điện dung trung bình.</td>
</tr>
<tr>
<td><strong>1</strong></td>
<td><code>small</code></td>
<td>Tụ điện / <em>Charge</em></td>
<td align="justify">Dùng riêng cho dây <code>trireg</code> có điện dung nhỏ.</td>
</tr>
<tr>
<td><strong>0</strong> (yếu nhất)</td>
<td><code>highz0</code> / <code>highz1</code></td>
<td>Trở kháng cao</td>
<td align="justify">Chỉ dùng khai báo độ mạnh khi một cực bị tắt (ví dụ <code>(strong1, highz0)</code> cho mạch cực thu hở <em>Open-Drain</em>).</td>
</tr>
</tbody>
</table>
<p align="center"><em>Bảng B.2: Thang 8 cấp độ mạnh điều khiển (Drive Strength) và tích điện (Charge Strength) trong IEEE 1364.</em></p>

### Phân giải Xung đột & Mô hình Điện tích `trireg`

- **Quy tắc phân giải độ mạnh:** Khi hai nguồn cùng tác động lên một nút dây, nguồn có mức độ mạnh cao hơn sẽ áp đặt giá trị của mình. Trong module `strength_and_trireg_demo`, khi `bufif1 (weak1, weak0)` đẩy mức `1` đồng thời với `bufif1 (strong1, strong0)` đẩy mức `0`, ngõ ra `y_bus` nhận giá trị **`0`** ổn định mà không bị `x`. Ngược lại, hai nguồn **cùng cấp độ nhưng trái dấu** sẽ xung đột ra `x`.
- **Suy giảm điện tích (*Charge Decay*):** Khai báo `trireg (medium) #(0, 0, 20) cap_node;` tạo một nút giữ điện dung nạp qua công tắc `nmos`. Khi `nmos` ngắt, `cap_node` giữ mức logic vừa nạp trong `20 ns` trước khi phóng hết điện tích và chuyển về `x` (trên ModelSim 20.1, trình mô phỏng phát thông báo chẩn đoán `(vsim-3466) [DECAY]` khi nút tụ hết thời gian lưu giữ).

---

## B.3. Phần tử Nguyên thủy Tự định nghĩa (*User-Defined Primitives* — UDP)

**UDP** cho phép định nghĩa một phần tử logic tổ hợp hoặc tuần tự bằng **bảng chân trị** (*Truth Table*) hoặc **bảng chuyển trạng thái** (*State Table*), chạy nhanh khi mô phỏng số lượng lớn *Standard Cell* ASIC. Một khối UDP phải tuân thủ bốn quy tắc cấu trúc của chuẩn **IEEE 1364-2001/2005**:
1. Chỉ được có **duy nhất một đầu ra 1-bit** (*scalar output*), đứng **vị trí đầu tiên** trong danh sách cổng `primitive ten_udp (q, in1, in2, ...);`.
2. Mọi đầu vào đều là **1-bit**, tối đa **10 đầu vào**, không hỗ trợ bus vector (`[3:0]`).
3. Đối với **Sequential UDP** (có nhớ trạng thái), cổng đầu ra phải khai báo thêm `reg` và nên có khối `initial` gán trạng thái khởi đầu xác định (ví dụ `initial q = 1'b0;`).
4. Bảng `table ... endtable` sử dụng bộ ký hiệu chuẩn trong **Bảng B.3** (không hỗ trợ giá trị `z`: nếu đầu vào mang mức `z`, trình mô phỏng tự ép thành `x`, và đầu ra UDP không thể bằng `z`). Khi gọi thể hiện UDP bên trong `module`, phải dùng **kết nối theo vị trí** (*positional port connection*), không dùng kết nối theo tên `.port(sig)`.

| Ký hiệu UDP | Ý nghĩa theo chuẩn IEEE 1364-2005 | Phạm vi sử dụng trong bảng `table` |
| :---: | :--- | :--- |
| `0`, `1`, `x` | Mức logic `0`, `1` và không xác định `x` | Đầu vào, trạng thái hiện tại, đầu ra kế tiếp |
| `?` | Ký hiệu rút gọn cho bất kỳ giá trị nào trong `{0, 1, x}` | Đầu vào, trạng thái hiện tại |
| `b` | Ký hiệu rút gọn cho mức nhị phân xác định `{0, 1}` | Đầu vào, trạng thái hiện tại |
| `-` | Giữ nguyên trạng thái không đổi (*no change*) | Chỉ dùng ở cột đầu ra kế tiếp của Sequential UDP |
| `(vw)` | Cạnh chuyển đổi tường minh từ mức `v` sang `w` (ví dụ `(01)`, `(10)`, `(0x)`) | Đầu vào của Edge-Sensitive Sequential UDP |
| `r`, `f` | Rút gọn cho cạnh lên `(01)` (*rising*) và cạnh xuống `(10)` (*falling*) | Đầu vào của Edge-Sensitive Sequential UDP |
| `p`, `n` | Cạnh dương gồm `(01), (0x), (x1)` và cạnh âm gồm `(10), (1x), (x0)` | Đầu vào của Edge-Sensitive Sequential UDP |
| `*` | Bất kỳ thay đổi trạng thái nào `(??)` | Đầu vào của Edge-Sensitive Sequential UDP |

<p align="center"><em>Bảng B.3: Bộ ký hiệu đầy đủ cho bảng chân trị và chuyển trạng thái UDP (theo IEEE Std 1364-2005).</em></p>

<p align="center">
  <img src="../assets/appB/figB_02_udp_structure_and_symbols.png" alt="Cấu trúc chuẩn Sequential Edge-Sensitive UDP và Bảng ký hiệu chuyển trạng thái IEEE 1364" width="94%">
</p>
<p align="center"><em>Hình B.2: Cấu trúc chuẩn của một Sequential Edge-Sensitive UDP (trái) và Bảng ký hiệu trạng thái chuẩn IEEE 1364 (phải).</em></p>

### Các Lỗi Thường gặp khi Viết UDP

Bảng B.4 tổng hợp các sai sót cú pháp và logic phổ biến khi tự định nghĩa UDP cùng phương án viết chuẩn hóa:

<table align="center">
<thead>
<tr>
<th>Nhóm phần tử</th>
<th>Lỗi kỹ thuật thường gặp</th>
<th>Cách viết chuẩn hóa</th>
</tr>
</thead>
<tbody>
<tr>
<td><strong>JK Flip-Flop</strong></td>
<td align="justify">Dùng mức tĩnh <code>clk = 1</code> thay vì cạnh lên <code>r</code> (biến thành chốt mức dễ dao động khi toggle), hoặc đảo nhầm quy tắc Set/Reset của bảng chân trị JK.</td>
<td align="justify"><code>udp_jkff_posedge</code>: kích hoạt theo cạnh lên <code>r</code>, có thêm reset bất đồng bộ <code>rst_n</code>, đúng bảng chân trị chuẩn JK (<code>00: Hold</code>, <code>01: Reset</code>, <code>10: Set</code>, <code>11: Toggle</code>).</td>
</tr>
<tr>
<td><strong>D-Latch vs D-FF</strong></td>
<td align="justify">Đặt tên là "D Flip-Flop" nhưng thân bảng viết theo mức tĩnh <code>1</code> / <code>0</code> — thực chất chỉ mô tả mạch chốt mức <strong>D-Latch</strong>.</td>
<td align="justify">Tách bạch rõ hai phần tử: <code>udp_dlatch</code> (nhạy mức cao <code>en = 1</code>) và <code>udp_dff_posedge</code> (nhạy cạnh lên <code>r</code>).</td>
</tr>
<tr>
<td><strong>Cấu trúc <code>primitive</code></strong></td>
<td align="justify">Lồng khai báo <code>module ... endmodule</code> vào bên trong phần thân <code>table</code>, ghi sai cú pháp <code>endtable</code> hoặc thiếu <code>endprimitive</code>.</td>
<td align="justify">Tuân thủ khung <code>primitive ... table ... endtable endprimitive</code>, đặt module bọc (<code>udp_wrappers_top</code>) tách riêng bên ngoài khối <code>primitive</code>.</td>
</tr>
<tr>
<td><strong>D-FF có Enable</strong></td>
<td align="justify">Thiếu các dòng phủ chuyển trạng thái của <code>en</code> và <code>d</code> khi <code>clk</code> đứng yên hoặc ở cạnh xuống, khiến đầu ra rơi về <code>x</code> lúc dữ liệu đổi pha.</td>
<td align="justify"><code>udp_dff_en_posedge</code>: bổ sung đầy đủ các dòng <code>f 1 ? ? : ? : -;</code>, <code>? 1 * ? : ? : -;</code> và <code>? 1 ? * : ? : -;</code> để giữ ổn định đầu ra.</td>
</tr>
</tbody>
</table>
<p align="center"><em>Bảng B.4: Tổng hợp các lỗi thường gặp khi định nghĩa UDP và cách khắc phục chuẩn.</em></p>

Bên cạnh 4 phần tử tuần tự trên, mẫu **Combinational UDP** `udp_mux2` ứng dụng kỹ thuật giảm bi quan `X` (*X-pessimism reduction*): khi cả hai ngõ vào dữ liệu `d0` và `d1` cùng mang giá trị `1` (hoặc cùng bằng `0`), đầu ra `y` vẫn giữ đúng giá trị xác định ngay cả khi chân chọn `s` đang rơi vào `x`.

```verilog
// Edge-Sensitive Sequential UDP chuẩn cho JK Flip-Flop
primitive udp_jkff_posedge (q, clk, rst_n, j, k);
    output q;
    reg    q;
    input  clk, rst_n, j, k;

    initial q = 1'b0;

    table
        // clk   rst_n   j   k : q : q_next
            ?      0     ?   ? : ? : 0; // Async active-low reset
            ?      r     ?   ? : ? : -; // Nhả reset -> giữ nguyên
            r      1     0   0 : ? : -; // Hold
            r      1     0   1 : ? : 0; // Reset
            r      1     1   0 : ? : 1; // Set
            r      1     1   1 : 0 : 1; // Toggle 0 -> 1
            r      1     1   1 : 1 : 0; // Toggle 1 -> 0
            f      1     ?   ? : ? : -; // Bỏ qua cạnh xuống clk
            ?      1     *   ? : ? : -; // j đổi khi clk tĩnh -> giữ nguyên
            ?      1     ?   * : ? : -; // k đổi khi clk tĩnh -> giữ nguyên
    endtable
endprimitive
```

---

## B.4. Kiểm chứng Thực thi trên ModelSim 20.1

Tệp kiểm thử `tb_appB_switch_and_udp.v` và kịch bản `run_all_appB.do` thực hiện tự động các phép kiểm tra:
1. Quét vét cạn 4 tổ hợp ngõ vào của `half_adder_switch_fixed` (`sum = a ^ b`, `carry = a & b`).
2. Kiểm tra phân giải độ mạnh `drive_strength` trên dây `y_bus` (trở kháng cao `z` khi cả hai tắt; `strong0` thắng `weak1`; `strong1` thắng `weak0`).
3. Kiểm tra `trireg` giữ giá trị `1` trong khoảng trễ nạp và suy giảm đúng về `x` sau `20 ns`.
4. Kiểm tra `udp_mux2` (bao gồm 2 trường hợp chống bi quan `s = x`), `udp_dlatch`, `udp_dff_posedge`, `udp_dff_en_posedge` và chuỗi `Set -> Hold -> Toggle -> Toggle -> Reset -> Hold` của `udp_jkff_posedge`.

```text
vlog -vlog01compat -lint ex01_switch_level_cmos.v   -> Errors: 0, Warnings: 0
vlog -vlog01compat -lint ex02_udp_comb_and_seq.v    -> Errors: 0, Warnings: 0
vlog -vlog01compat -lint tb_appB_switch_and_udp.v   -> Errors: 0, Warnings: 0
vsim -c work.tb_appB_switch_and_udp                 -> PASS tb_appB_switch_and_udp: all checks passed.
```
*(Ghi chú: Trên ModelSim 20.1, quá trình chạy `vsim` phát thông điệp `(vsim-3466) [DECAY]` tại mốc `t = 88 ns` đúng như thiết kế khi nút tụ `cap_node` kết thúc thời gian lưu giữ `20 ns` và suy giảm điện tích về `x`; các công cụ mô phỏng khác có thể in thông báo khác hoặc không in cảnh báo này).*
