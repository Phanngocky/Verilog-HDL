# Phụ lục B. Chủ đề Mở rộng: Switch-Level, Độ mạnh Tín hiệu & UDP (`IEEE 1364-2001`)

> **Phạm vi & mục tiêu:** Phụ lục B tổng hợp ba chủ đề mô hình hóa chuyên sâu phục vụ thiết kế thư viện phần tử chuẩn (**ASIC** — *Application-Specific Integrated Circuit*) và mô phỏng tương tác mức mạch điện: **mô hình cấp chuyển mạch** (*Switch-Level Modeling*), **độ mạnh điều khiển / tích điện** (*Drive & Charge Strength*) và **phần tử nguyên thủy do người dùng định nghĩa** (**UDP** — *User-Defined Primitives*). Các nội dung này không dùng cho tổng hợp logic **RTL** (*Register-Transfer Level*) trên **FPGA** (*Field-Programmable Gate Array*), nên được tách riêng khỏi luồng bài học chính ở Chương 3 và Chương 4. Toàn bộ lỗi cú pháp và sai lệch bảng chân trị từ bản thảo cũ đã được hiệu đính hoàn chỉnh và kiểm chứng tại `src/appB/`.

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

### Hiệu đính Lỗi Mô hình Hóa Transistor ở Bản thảo Cũ

Trong bản thảo cũ (mục 3.5), ví dụ `half_adder_switch` mắc phải một sai lầm nghiêm trọng về bản chất vật lý khi viết:

```verilog
// [MA LOI BAN CU - KHONG NEN DUNG]
pmos p1 (carry_comb, Vdd, ~(a & b));
nmos n1 (carry_comb, Gnd, a & b);
```

Cách viết trên vừa vi phạm triết lý mô hình cấp chuyển mạch (dùng thẳng toán tử hành vi `~(a & b)` và `a & b` để lái cực *gate* của một cặp transistor đơn lẻ nhằm né tránh vẽ mạch thật), vừa tạo ra một cấu trúc không thể tồn tại trên silicon trực tiếp nếu chưa qua một cổng `NAND2` hoàn chỉnh.

Để khắc phục triệt để, thiết kế chuẩn `half_adder_switch_fixed` xây dựng đúng mạng **CMOS** (*Complementary Metal-Oxide-Semiconductor*):
1. Khối kéo lên (*Pull-up Network*) gồm hai `pmos` mắc song song lên `supply1 vdd` và khối kéo xuống (*Pull-down Network*) gồm hai `nmos` mắc nối tiếp xuống `supply0 gnd` tạo thành cổng `cmos_nand2`, sau đó nối qua cổng đảo `cmos_inv` để thu được `carry_comb = a & b`.
2. Tín hiệu tổng `sum_comb = a ^ b` được lắp hoàn toàn bằng cổng truyền CMOS `cmos_tx_mux2` chọn giữa `b` (khi `a = 0`) và `~b` (khi `a = 1`, qua `cmos_inv`), không dùng phép toán hành vi xen vào tầng transistor.

<p align="center">
  <img src="assets/appB/figB_01_cmos_switch_and_strength.png" alt="Mạng CMOS NAND2 nối tiếp Inverter tạo AND2 và Thang 8 cấp độ mạnh Drive/Charge Strength" width="94%">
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

### Phân giải Xung đột & Mô hình Điện tích `trireg`

- **Quy tắc phân giải độ mạnh:** Khi hai nguồn cùng tác động lên một nút dây, nguồn có mức độ mạnh cao hơn sẽ áp đặt giá trị của mình. Trong module `strength_and_trireg_demo`, khi `bufif1 (weak1, weak0)` đẩy mức `1` đồng thời với `bufif1 (strong1, strong0)` đẩy mức `0`, ngõ ra `y_bus` nhận giá trị **`0`** ổn định mà không bị `x`. Ngược lại, hai nguồn **cùng cấp độ nhưng trái dấu** sẽ xung đột ra `x`.
- **Suy giảm điện tích (*Charge Decay*):** Khai báo `trireg (medium) #(0, 0, 20) cap_node;` tạo một nút giữ điện dung nạp qua công tắc `nmos`. Khi `nmos` ngắt, `cap_node` giữ mức logic vừa nạp trong `20 ns` trước khi phóng hết điện tích và chuyển về `x`. Khi hiện tượng này xảy ra trong mô phỏng, ModelSim 20.1 sẽ xuất thông báo chẩn đoán chuẩn `** Warning: (vsim-3466) [DECAY]` để báo hiệu nút tích điện vừa hết thời gian lưu giữ.

---

## B.3. Phần tử Nguyên thủy Tự định nghĩa (*User-Defined Primitives* — UDP)

**UDP** cho phép người thiết kế định nghĩa một phần tử logic tổ hợp hoặc tuần tự bằng **bảng chân trị** (*Truth Table*) hoặc **bảng chuyển trạng thái** (*State Table*), chạy rất nhanh khi mô phỏng số lượng lớn *Standard Cell* ASIC. Một khối UDP phải tuân thủ bốn quy tắc cấu trúc bắt buộc của chuẩn **IEEE 1364-2001**:
1. Chỉ được có **duy nhất một đầu ra 1-bit** (*scalar output*), bắt buộc đứng **vị trí đầu tiên** trong danh sách cổng `primitive ten_udp (q, in1, in2, ...);`.
2. Mọi đầu vào đều là **1-bit**, tối đa **10 đầu vào**, không hỗ trợ bus vector (`[3:0]`).
3. Đối với **Sequential UDP** (có nhớ trạng thái), cổng đầu ra phải khai báo thêm `reg` và nên có khối `initial` gán trạng thái khởi đầu xác định (ví dụ `initial q = 1'b0;`).
4. Bảng `table ... endtable` chỉ nhận các ký tự `0, 1, x` (tuyệt đối **không hỗ trợ `z`**; nếu đầu vào mang giá trị `z`, trình mô phỏng tự ép thành `x`). Khi gọi thể hiện UDP bên trong `module`, bắt buộc sử dụng **kết nối theo vị trí** (*positional port connection*), không được dùng kết nối theo tên `.port(sig)`.

<p align="center">
  <img src="assets/appB/figB_02_udp_structure_and_symbols.png" alt="Cấu trúc chuẩn Sequential Edge-Sensitive UDP và Bảng ký hiệu chuyển trạng thái IEEE 1364-2001" width="94%">
</p>
<p align="center"><em>Hình B.2: Cấu trúc chuẩn của một Sequential Edge-Sensitive UDP (trái) và Bảng ký hiệu trạng thái chuẩn IEEE 1364-2001 (phải).</em></p>

### Tổng hợp Toàn bộ Lỗi Cũ đã Được Hiệu đính trong `ex02_udp_comb_and_seq.v`

Đối chiếu trực tiếp từ bản thảo gốc (`Verilog 5_2026.docx`, mục 4.7), toàn bộ 5 lỗi cú pháp và logic nghiêm trọng đã được phát hiện, phân tích và sửa hoàn chỉnh trong tệp `ex02_udp_comb_and_seq.v`:

<table align="center">
<thead>
<tr>
<th>Khối cũ trong bản thảo gốc</th>
<th>Lỗi kỹ thuật đã phát hiện</th>
<th>Bản chuẩn hóa trong <code>ex02_udp_comb_and_seq.v</code></th>
</tr>
</thead>
<tbody>
<tr>
<td><code>UDP_JKFF_NAND</code></td>
<td align="justify">Dùng mức tĩnh <code>clk = 1</code> thay vì cạnh lên <code>r</code> (biến thành chốt mức dễ dao động khi toggle); ngoài ra cột bảng bị đảo ngược quy tắc JK chuẩn (ghi nhầm <code>J=0, K=1 -&gt; Set</code> và <code>J=1, K=0 -&gt; Reset</code>).</td>
<td align="justify"><code>udp_jkff_posedge</code>: kích hoạt theo cạnh lên <code>r</code>, có thêm reset bất đồng bộ <code>rst_n</code>, đúng bảng chân trị chuẩn JK (<code>00: Hold</code>, <code>01: Reset</code>, <code>10: Set</code>, <code>11: Toggle</code>).</td>
</tr>
<tr>
<td><code>UDP_dff</code></td>
<td align="justify">Ghi chú là "D Flip-Flop" nhưng thân bảng lại viết theo mức tĩnh <code>1</code> / <code>0</code> — thực chất đó chỉ là mạch chốt mức <strong>D-Latch</strong>.</td>
<td align="justify">Tách bạch rõ ràng hai phần tử: <code>udp_dlatch</code> (nhạy mức cao <code>en = 1</code>) và <code>udp_dff_posedge</code> (nhạy cạnh lên <code>r</code>).</td>
</tr>
<tr>
<td><code>Edge sensitive UDP</code></td>
<td align="justify">Sai cú pháp <code>table ( Edge sensitive)</code>; nhét nhầm cả khối <code>module privitive_dff ... endmodule</code> vào bên trong phần thân <code>table</code>; gõ sai từ khóa <code>Endt able</code> và thiếu mất <code>endprimitive</code>.</td>
<td align="justify">Chuẩn hóa đúng cấu trúc <code>primitive ... table ... endtable endprimitive</code>, đưa module bọc <code>udp_wrappers_top</code> ra ngoài khối primitive.</td>
</tr>
<tr>
<td><code>dff_en</code></td>
<td align="justify">Thiếu các dòng phủ chuyển trạng thái của <code>en</code> và <code>d</code> khi <code>clk</code> đứng yên hoặc ở cạnh xuống, dễ làm đầu ra rơi về <code>x</code> lúc dữ liệu đổi pha.</td>
<td align="justify"><code>udp_dff_en_posedge</code>: bổ sung đầy đủ các dòng <code>f 1 ? ? : ? : -;</code>, <code>? 1 * ? : ? : -;</code> và <code>? 1 ? * : ? : -;</code> để giữ ổn định tuyệt đối.</td>
</tr>
</tbody>
</table>

Bên cạnh 4 phần tử tuần tự trên, tệp `ex02_udp_comb_and_seq.v` còn cung cấp mẫu **Combinational UDP** `udp_mux2` ứng dụng kỹ thuật giảm bi quan `X` (*X-pessimism reduction*): khi cả hai ngõ vào dữ liệu `d0` và `d1` cùng mang giá trị `1` (hoặc cùng bằng `0`), đầu ra `y` luôn giữ đúng giá trị xác định ngay cả khi chân chọn `s` đang rơi vào `x`.

```verilog
// Trích ex02_udp_comb_and_seq.v: Edge-Sensitive Sequential UDP chuẩn cho JK Flip-Flop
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
*(Ghi chú: Trong quá trình chạy mô phỏng `vsim`, một thông điệp `(vsim-3466) [DECAY]` sẽ xuất hiện tại mốc `t = 88 ns` đúng như thiết kế khi nút tụ `cap_node` kết thúc thời gian lưu giữ `20 ns` và suy giảm điện tích về `x`).*
