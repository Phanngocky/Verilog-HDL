---
title: "Chương 4. Mô hình hóa Mức cổng & Luồng dữ liệu"
chapter: 4
status: verified-pedagogy-v2
created: 2026-11-12
updated: 2026-11-14
standard: "IEEE 1364-2001 / 1364-2005"
examples_dir: "src/ch04/"
tags:
  - verilog
  - chuong-4
  - gate-level
  - tristate-buffer
  - dataflow-modeling
  - parameter-generate
  - mcu-alu
---

# CHƯƠNG 4. MÔ HÌNH HÓA MỨC CỔNG & LUỒNG DỮ LIỆU

## Mục tiêu chương
Sau khi hoàn thành chương này, người học có thể đạt được các chuẩn đầu ra:
- Giải thích và vận dụng các cổng logic nguyên thủy (`and`, `nand`, `or`, `nor`, `xor`, `xnor`, `buf`, `not`), hiểu rõ quy tắc thứ tự chân và bảng chân trị 4 trạng thái (`0`, `1`, `x`, `z`).
- Phân tích hoạt động của các bộ đệm ba trạng thái (`bufif0`, `bufif1`, `notif0`, `notif1`); giải thích và vận dụng quy tắc kiến trúc vi mạch: **nên dùng MUX bên trong lõi chip** và chỉ dùng bộ đệm ba trạng thái tại các chân biên (**I/O Pad**).
- Áp dụng thành công phương pháp mô hình hóa luồng dữ liệu (**Dataflow Modeling**) bằng phép gán liên tục `assign` kết hợp toán tử điều kiện `?:` dưới sự bảo vệ chặt chẽ của chỉ thị `` `default_nettype none ``.
- Xây dựng chuẩn xác thư viện mạch tổ hợp kinh điển: bộ phân kênh (**DEMUX**), bộ giải mã (**Decoder**), bộ trừ toàn phần (**Full Subtractor**), bộ so sánh số học (**Comparator**), và bộ giải mã **BCD sang LED 7 đoạn**.
- Ứng dụng kỹ thuật tham số hóa (`parameter`, `localparam`, `$clog2`) kết hợp khối sinh phần cứng tĩnh (**`generate for / if / case`**) để xây dựng các khối IP mở rộng linh hoạt ở giai đoạn Elaboration.
- Thiết kế hoàn chỉnh dự án tổng hợp tổ hợp: lõi tính toán **ALU 4-bit của vi điều khiển (MCU)** kết hợp giải mã hiển thị trên cặp LED 7 đoạn.


> **Thời lượng dự kiến:** **4 giờ lên lớp / 8 giờ tự học** *(trong khung 40 giờ lý thuyết toàn học phần; trọng tâm Dataflow, `generate` và mở đầu chuỗi dự án MCU ALU)*.
---

## 4.1. Cổng logic nguyên thủy & Mô hình hóa mức cổng (Gate-Level Modeling)

> **Mục tiêu mục 4.1:** Giải thích và vận dụng cú pháp gọi cổng nguyên thủy; hiểu rõ quy tắc thứ tự tham số vào/ra; phân tích đặc tính triệt tiêu giá trị bất định và mô hình trễ cổng.

Trong Verilog, ngôn ngữ tích hợp sẵn các cổng logic cơ bản dưới dạng từ khóa nguyên thủy (**Primitives**). Mô tả mạch bằng cách kết nối trực tiếp các cổng này được gọi là **mô hình hóa mức cổng (*Gate-Level Modeling*)**. Đây là mô hình kết nối trực tiếp các phần tử nguyên thủy (*primitive*) trong ngôn ngữ Verilog; trong thiết kế thực tế, tệp danh sách liên kết cổng (**Netlist**) sau tổng hợp có thể được công cụ ánh xạ, tối ưu và biến đổi tùy theo thư viện công nghệ đích chứ không nhất thiết giữ nguyên ánh xạ 1-1 như sơ đồ ban đầu.

### 4.1.1. Cổng Đa Ngõ vào và Cổng Đệm/Đảo
Cú pháp tổng quát khi gọi một cổng nguyên thủy:

```verilog
<ten_cong> [#(do_tre)] <ten_thuc_the> (ngo_ra, ngo_vao_1, ngo_vao_2, ...);
```

Quy tắc kết nối cổng nguyên thủy tuân theo chuẩn IEEE 1364:
- **Nhóm cổng đa ngõ vào (`and`, `nand`, `or`, `nor`, `xor`, `xnor`):** **Tham số đầu tiên luôn là ngõ ra duy nhất**, tất cả các tham số phía sau đều là ngõ vào (hỗ trợ từ 2 ngõ vào trở lên).
- **Nhóm cổng đệm và đảo (`buf`, `not`):** **Tham số cuối cùng mới là ngõ vào duy nhất**, tất cả các tham số đứng trước đều là các ngõ ra độc lập (cho phép quạt một tín hiệu vào ra nhiều ngõ ra song song, ví dụ: `buf u_fanout (o_y1, o_y2, i_a);`).
- `<ten_thuc_the>` có thể đặt tường minh (khuyến nghị như `u_and1` để dễ truy vết trong Testbench) hoặc có thể lược bỏ đối với cổng nguyên thủy.

<p align="center"><img src="assets/ch04/fig04_01_gate_and_primitive.png" alt="Sơ đồ nguyên lý cổng AND nguyên thủy and_u1 nối o_c, i_a, i_b" width="460"/></p>
<p align="center"><em>Hình 4.1: Ánh xạ cổng nguyên thủy <code>and u1 (o_c, i_a, i_b);</code> sang phần tử logic AND 2 ngõ vào.</em></p>

<table align="center">
  <thead>
    <tr>
      <th align="center">Nhóm cổng</th>
      <th align="center">Từ khóa Verilog</th>
      <th align="center">Thứ tự tham số</th>
      <th align="center">Đặc tính logic 4 trạng thái</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td align="center">Đa ngõ vào cơ bản</td>
      <td align="center"><code>and</code>, <code>nand</code>, <code>or</code>, <code>nor</code></td>
      <td align="center"><code>(out, in1, in2, ...)</code></td>
      <td align="justify">Có giá trị khống chế triệt tiêu bất định: <code>0 &amp; x = 0</code> đối với <code>and</code>/<code>nand</code>; <code>1 | x = 1</code> đối với <code>or</code>/<code>nor</code>.</td>
    </tr>
    <tr>
      <td align="center">Đa ngõ vào XOR/XNOR</td>
      <td align="center"><code>xor</code>, <code>xnor</code></td>
      <td align="center"><code>(out, in1, in2, ...)</code></td>
      <td align="justify">Bất kỳ ngõ vào nào mang giá trị <code>x</code> hoặc <code>z</code> đều làm ngõ ra bằng <code>x</code> (không có giá trị khống chế). Các primitive logic không truyền nguyên trạng thái <code>z</code> như bộ đệm ba trạng thái; đầu vào <code>z</code> được xử lý như trạng thái không xác định trong phép tính logic.</td>
    </tr>
    <tr>
      <td align="center">Đệm &amp; Đảo logic</td>
      <td align="center"><code>buf</code>, <code>not</code></td>
      <td align="center"><code>(out1, ..., outN, in)</code></td>
      <td align="justify">Không truyền nguyên trạng thái <code>z</code>; ngõ vào <code>z</code> được xử lý như trạng thái không xác định và cho ngõ ra <code>x</code> vì cổng logic chuẩn luôn kéo mức điện áp chủ động.</td>
    </tr>
  </tbody>
</table>

<p align="center"><em>Bảng 4.1: Phân loại các cổng logic nguyên thủy trong chuẩn Verilog.</em></p>

### 4.1.2. Mô hình Độ trễ Cổng (Gate Delays) & Giới hạn khi Tổng hợp
Verilog cho phép gắn thêm **trễ quán tính (*Inertial Delay*)** ngay sau từ khóa cổng để mô phỏng đáp ứng quá độ của cổng logic: nếu xung ngõ vào có độ rộng hẹp hơn thời gian trễ khai báo (chẳng hạn một xung nhiễu rộng `2 ns` đi qua cổng có trễ `#(5)`), xung ngắn đó sẽ bị lọc bỏ và không xuất hiện ở ngõ ra:
- **1 thông số `#(d)`:** Trễ đối xứng cho mọi chuyển trạng thái (`0->1`, `1->0`, `->z`). *(Có thể khai báo tối đa ba giá trị `#(rise, fall, turn-off)` cho từng loại chuyển trạng thái; các giá trị trễ `#` chỉ có ý nghĩa trong mô phỏng và bị công cụ tổng hợp bỏ qua).*
- **2 thông số `#(d_rise, d_fall)`:** Tách riêng thời gian sườn lên (`0->1`) và thời gian sườn xuống (`1->0`).
- **3 thông số `#(d_rise, d_fall, d_turnoff)`:** Bổ sung thêm thời gian ngắt chuyển sang trở kháng cao `z`.

<table align="center">
  <tr>
    <td align="center" width="50%">
      <img src="assets/ch04/fig04_03_delay_symmetric.png" alt="Dạng sóng cổng có độ trễ đồng nhất #5" width="380"/><br/>
      <em>Hình 4.2: Đáp ứng trễ đối xứng <code>#(5)</code> (trễ 5 đơn vị thời gian theo <code>`timescale</code>, tức 5 ns khi <code>`timescale 1ns/1ps</code>).</em>
    </td>
    <td align="center" width="50%">
      <img src="assets/ch04/fig04_04_delay_rise_fall.png" alt="Dạng sóng cổng có độ trễ tăng 2, giảm 3" width="380"/><br/>
      <em>Hình 4.3: Đáp ứng trễ bất đối xứng <code>#(2, 3)</code> (sườn lên trễ 2 đơn vị, sườn xuống trễ 3 đơn vị theo <code>`timescale</code>).</em>
    </td>
  </tr>
</table>

Mọi chỉ thị trễ `#...` trong mã RTL **chỉ phục vụ mô phỏng hành vi theo thời gian** và không phải cách đặt thời gian trễ vật lý trên chip. Các công cụ tổng hợp ASIC và FPGA bỏ qua các chỉ thị trễ này; trên vi mạch thật, thời gian lan truyền phụ thuộc vào thư viện cell, kích thước transistor cùng điện trở/điện dung ký sinh sau công đoạn Placement & Routing và được nạp lại vào mô phỏng hậu tổng hợp qua tệp chuẩn **SDF** (*Standard Delay Format*).

> [!NOTE]
> **Ô Tự Kiểm Tra 4.1:**
> 1. Điểm khác biệt về thứ tự chân giữa nhóm cổng `and`/`or` và nhóm cổng `buf`/`not` là gì?
> 2. Nếu một cổng `and` hai ngõ vào có một chân ở mức `0` và chân còn lại mang giá trị bất định `x`, ngõ ra của cổng sẽ bằng bao nhiêu? Tại sao?
> 
> *Đáp án gợi ý:*
> 1. Nhóm `and`/`or` có chân ngõ ra đặt ở vị trí đầu tiên `(out, in1, in2, ...)`; nhóm `buf`/`not` có chân ngõ vào duy nhất đặt ở vị trí cuối cùng `(out1, out2, ..., in)`.
> 2. Ngõ ra bằng `0`. Vì logic `0` là giá trị khống chế (*Dominant Value*) của phép toán AND Boole; bất kể giá trị của chân còn lại (`0`, `1`, `x` hay `z`), tích Boole với `0` luôn luôn bằng `0`.

---

## 4.2. Bộ đệm ba trạng thái & Quy tắc kiến trúc I/O Pad

> **Mục tiêu mục 4.2:** Giải thích và vận dụng hoạt động của 4 bộ đệm ba trạng thái; hiểu sâu sắc nguyên tắc cấm bus ba trạng thái nội bộ trong vi mạch và cách dùng chân hai chiều I/O Pad.

### 4.2.1. Bốn Bộ đệm Ba trạng thái (`bufif0`, `bufif1`, `notif0`, `notif1`)
Khác với các cổng logic thông thường luôn kéo mức áp ra nguồn hoặc đất, **bộ đệm ba trạng thái (*Tristate Buffer*)** sở hữu một chân điều khiển cho phép ngắt kết nối điện học ngõ ra khỏi mạch, đưa ngõ ra về trạng thái **trở kháng cao (`z`)**.

Thứ tự tham số chuẩn của cả 4 cổng là **`(ngo_ra, ngo_vao, chan_dieu_khien)`**:
- `bufif1 (out, in, ctrl)`: Truyền thẳng `out = in` khi `ctrl == 1`; thả nổi `z` khi `ctrl == 0`.
- `bufif0 (out, in, ctrl)`: Truyền thẳng `out = in` khi `ctrl == 0` (**tích cực mức thấp**); thả nổi `z` khi `ctrl == 1`.
- `notif1 (out, in, ctrl)`: Truyền đảo `out = ~in` khi `ctrl == 1`; thả nổi `z` khi `ctrl == 0`.
- `notif0 (out, in, ctrl)`: Truyền đảo `out = ~in` khi `ctrl == 0`; thả nổi `z` khi `ctrl == 1`.

<p align="center"><img src="assets/ch04/fig04_02_bufif0_tristate.png" alt="Ký hiệu bộ đệm ba trạng thái tích cực mức thấp bufif0" width="460"/></p>
<p align="center"><em>Hình 4.4: Bộ đệm ba trạng thái tích cực mức thấp <code>bufif0 u3 (o_bufif0, i_a, i_g);</code> (vòng tròn đảo ở chân điều khiển biểu thị tích cực mức 0).</em></p>

<table align="center">
  <thead>
    <tr>
      <th align="center"><code>in</code></th>
      <th align="center"><code>ctrl</code></th>
      <th align="center"><code>bufif1</code></th>
      <th align="center"><code>bufif0</code></th>
      <th align="center"><code>notif1</code></th>
      <th align="center"><code>notif0</code></th>
      <th align="center">Ghi chú trạng thái</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td align="center"><code>0</code></td>
      <td align="center"><code>0</code></td>
      <td align="center"><code>z</code></td>
      <td align="center"><code>0</code></td>
      <td align="center"><code>z</code></td>
      <td align="center"><code>1</code></td>
      <td align="left"><code>bufif0</code>/<code>notif0</code> dẫn tín hiệu khi <code>ctrl = 0</code></td>
    </tr>
    <tr>
      <td align="center"><code>1</code></td>
      <td align="center"><code>0</code></td>
      <td align="center"><code>z</code></td>
      <td align="center"><code>1</code></td>
      <td align="center"><code>z</code></td>
      <td align="center"><code>0</code></td>
      <td align="left"><code>bufif1</code>/<code>notif1</code> ngắt mạch về <code>z</code></td>
    </tr>
    <tr>
      <td align="center"><code>0</code></td>
      <td align="center"><code>1</code></td>
      <td align="center"><code>0</code></td>
      <td align="center"><code>z</code></td>
      <td align="center"><code>1</code></td>
      <td align="center"><code>z</code></td>
      <td align="left"><code>bufif1</code>/<code>notif1</code> dẫn tín hiệu khi <code>ctrl = 1</code></td>
    </tr>
    <tr>
      <td align="center"><code>1</code></td>
      <td align="center"><code>1</code></td>
      <td align="center"><code>1</code></td>
      <td align="center"><code>z</code></td>
      <td align="center"><code>0</code></td>
      <td align="center"><code>z</code></td>
      <td align="left"><code>bufif0</code>/<code>notif0</code> ngắt mạch về <code>z</code></td>
    </tr>
  </tbody>
</table>

<p align="center"><em>Bảng 4.2: Bảng chân trị của nhóm cổng ba trạng thái <code>bufif</code> và <code>notif</code> khi ngõ vào dữ liệu và điều khiển là <code>0</code> hoặc <code>1</code>.</em></p>

*Lưu ý về ký hiệu `L`/`H` khi `ctrl` là `x` hoặc `z`:* Trong bảng trạng thái nguyên thủy chuẩn IEEE 1364, khi chân điều khiển `ctrl` mang giá trị bất định (`x` hoặc `z`) còn `in` xác định (`0` hoặc `1`), ngõ ra được biểu diễn bằng mức không xác định giữa kéo mức và trở kháng cao (`L` — bất định giữa `0` và `z`, hoặc `H` — bất định giữa `1` và `z`). Đây chỉ là ký hiệu phân giải mức yếu trong bảng đặc tả primitive, không phải giá trị logic thứ năm ngoài bộ bốn `0, 1, x, z`.

### 4.2.2. Quy tắc Kiến trúc Vi mạch: Phân định Lõi Chip & I/O Pad
Trong thiết kế vi mạch hiện đại, cần phân định rạch ròi hai vùng mạch:
1. **Bên trong lõi chip (Core Logic) — Nên tránh dùng bus ba trạng thái nội bộ:** Trong mô phỏng, nếu hai bộ đệm cùng lái các mức đối nghịch lên một đường dây, trình mô phỏng phân giải thành trạng thái bất định `X`; trên mạch vật lý thật, hai nguồn lái ngược mức có thể gây tranh chấp điện áp và dòng ngắn mạch lớn. Ngược lại, nếu mọi nguồn lái đều ngắt, dây rơi vào trạng thái trở kháng cao `Z`: đầu vào CMOS bị thả nổi có thể nhận mức điện áp không xác định, nhạy nhiễu và có thể làm tăng dòng tiêu thụ tĩnh. Do đó, mọi thao tác chọn bus bên trong lõi chip **nên dùng bộ chọn kênh MUX**.
2. **Tại biên chân chip (I/O Pad):** Sử dụng cấu trúc tri-state phù hợp với cực tính enable của giao tiếp (ví dụ `bufif1`, `bufif0` hoặc `assign io_pin = oe ? tx_data : 1'bz;`) ở tầng đỉnh (Top-level) kết nối với cổng `inout` để giao tiếp với các đường bus hai chiều ngoài bo mạch (như I2C, SPI 3 dây, bus dữ liệu SDRAM).

Cần phân biệt rõ tri-state qua ba góc độ:
- **Trong mô hình logic:** Cho phép mô phỏng cả trạng thái `0`, `1`, `z` và phân giải khi có nhiều nguồn lái.
- **Trong ASIC:** Tri-state nội bộ vẫn có thể tồn tại ở một số cấu trúc bus chuyên biệt hoặc tại chân I/O, nhưng đòi hỏi kiểm soát chặt chẽ tranh chấp nguồn lái.
- **Trong FPGA:** Thường chỉ được hỗ trợ tại khối chân I/O biên; bên trong logic lập trình, kết quả xử lý cấu trúc nhiều nguồn lái phụ thuộc vào kiến trúc FPGA và công cụ tổng hợp (thường chuyển thành MUX hoặc báo lỗi/không hỗ trợ).

<p align="center"><img src="assets/ch04/fig04_05_tristate_asic_vs_io.png" alt="So sánh kiến trúc bus Z nội bộ cần tránh và kiến trúc chuẩn MUX nội bộ cộng bufif ở biên I/O Pad" width="760"/></p>
<p align="center"><em>Hình 4.5: Quy tắc thiết kế vi mạch — thay thế bus ba trạng thái nội bộ bằng MUX và chỉ đặt <code>bufif</code> ở lớp đệm <code>I/O Pad</code> ngoài biên.</em></p>

*(Nội dung về phần tử tự định nghĩa UDP và cấp độ chuyển mạch bán dẫn Switch-level được trình bày chi tiết tại Phụ lục B).*

#### Ví dụ 4.1: Thiết kế mạch cổng nguyên thủy, bộ đệm ba trạng thái bufif0 và chân hai chiều I/O Pad
Mã nguồn trong `ex01_gate_primitives_tristate.v` cài đặt 3 khối:
- `gate_combo_demo`: Mạch $o_y = (i_a \cdot i_b) \oplus \overline{i_c}$ dùng cổng `and`, `not`, `xor`.
- `bufif0_tristate_demo`: Kiểm chứng `bufif0` dẫn khi `i_g = 0` và ngắt `z` khi `i_g = 1`.
- `tristate_pad_demo`: Mô hình chân hai chiều `inout wire io_pad` có chân cho phép phát `i_tx_oe`.

Kết quả mô phỏng trên ModelSim qua `tb_ex01_gate_primitives.v` (`0 Errors, 0 Warnings`):

```text
=== KIEM CHUNG VI DU 4.1: CONG NGUYEN THUY & TRISTATE ===
  55 ns | bufif0 (i_a=1, i_g=1) -> o_bufif0 = z
  65 ns | I/O Pad RX mode -> o_rx_data = 0
KET LUAN: Vi du 4.1 PASS (0 loi).
```

Khi viết mã cho chân hai chiều `inout`, hãy luôn tách thành hai đường rõ rệt: đường phát đi qua bộ đệm ba trạng thái `assign io_pad = tx_en ? tx_data : 1'bz;` và đường thu được nối liên tục về lõi `assign rx_data = io_pad;`.

> [!NOTE]
> **Ô Tự Kiểm Tra 4.2:**
> 1. Tại sao trong các thiết kế vi mạch ASIC và FPGA hiện đại, nên tránh sử dụng bus ba trạng thái `wire` dùng chung bên trong lõi chip?
> 2. Sự khác nhau giữa `bufif1` và `bufif0` là gì?
> 
> *Đáp án gợi ý:*
> 1. Vì bus ba trạng thái nội bộ dễ gây tranh chấp nguồn lái (ra `x`) khi nhiều bộ đệm cùng bật, gây rò dòng tĩnh khi thả nổi `z`, khó kiểm thử, và công cụ tổng hợp FPGA thường phải chuyển sang bộ chọn kênh MUX.
> 2. `bufif1` dẫn tín hiệu khi chân điều khiển ở mức `1` (tích cực mức cao); `bufif0` dẫn tín hiệu khi chân điều khiển ở mức `0` (tích cực mức thấp).

---

## 4.3. Mô hình hóa Luồng dữ liệu & Phép gán liên tục (`Dataflow Modeling`)

> **Mục tiêu mục 4.3:** Áp dụng thành công phép gán liên tục `assign` và toán tử điều kiện `?:`; bảo vệ toàn vẹn mạng dây bằng chỉ thị `` `default_nettype none ``.

Khi mạch số mở rộng lên hàng trăm cổng, việc ngồi đấu nối từng cổng nguyên thủy và đặt tên từng dây trung gian trở nên rườm rà. **Mô hình hóa luồng dữ liệu (*Dataflow Modeling*)** cho phép diễn đạt trực tiếp các phép biến đổi toán học và logic của dữ liệu thông qua các biểu thức Boole ở mức trừu tượng cao hơn.

### 4.3.1. Phép gán liên tục (`assign`) & Ba quy tắc bất biến
Trọng tâm của mô hình Dataflow là câu lệnh gán liên tục `assign`:

```verilog
assign <tin_hieu_net> = <bieu_thuc_to_hop>;
```

Ba quy tắc bất biến của phép gán `assign`:
1. **Vế trái (LHS) phải là kiểu đường dây (`wire`/`net`)**, không dùng `reg` (trong Verilog cổ điển, `wire` là net dùng cho kết nối liên tục còn `reg` là biến dùng trong khối thủ tục — bản thân từ khóa `reg` không đồng nghĩa với thanh ghi vật lý).
2. **Gán liên tục và thực thi song song (Concurrent):** `assign` tạo phép gán liên tục lên net chứ không phải một lệnh chạy tuần tự. Mọi câu lệnh `assign` trong cùng một module mô tả các mạch phần cứng độc lập cùng hoạt động đồng thời; thứ tự viết trước hay sau trong tệp văn bản không ảnh hưởng đến chức năng mạch.
3. **Kích hoạt theo sự kiện (Event-driven):** Bất cứ khi nào một biến ở vế phải (RHS) đổi trạng thái, trình mô phỏng sẽ tính toán lại biểu thức và cập nhật kết quả lên đường dây vế trái.

Luôn đặt chỉ thị `` `default_nettype none `` ở đầu tệp mã nguồn và hoàn lại bằng `` `default_nettype wire `` ở cuối tệp. Nếu gõ sai chính tả tên dây trong câu lệnh `assign`, trình biên dịch sẽ lập tức báo lỗi thiếu khai báo thay vì tự động tạo ra một dây 1-bit ngầm định làm sai lệch toàn bộ mạch.

### 4.3.2. Toán tử Điều kiện (`?:`) và Bộ dồn kênh MUX
Toán tử điều kiện ba ngôi `dieu_kien ? bieu_thuc_dung : bieu_thuc_sai` là công cụ trung tâm của Dataflow để tổng hợp nên **bộ chọn kênh MUX (*Multiplexer*)**:

```verilog
assign o_y = i_sel ? i_d1 : i_d0; // i_sel = 1 chon i_d1; i_sel = 0 chon i_d0
```

<p align="center"><img src="assets/ch04/fig04_06_mux2to1_rtl.png" alt="Sơ đồ phần cứng bộ dồn kênh MUX 2-1 tổng hợp từ toán tử ?:" width="480"/></p>
<p align="center"><em>Hình 4.6: Mạch chọn kênh MUX 2:1 suy ra từ biểu thức điều kiện <code>assign o_y = i_sel ? i_d1 : i_d0;</code>.</em></p>

Khi cần chọn 1 trong nhiều kênh (MUX 4:1 hoặc bộ giải mã ưu tiên), có thể lồng các toán tử `?:` theo chuỗi:

```verilog
assign o_bus = (i_sel == 2'b00) ? i_ch0 :
               (i_sel == 2'b01) ? i_ch1 :
               (i_sel == 2'b10) ? i_ch2 : i_ch3;
```

*Lưu ý khi đọc dạng sóng với điều kiện `x` hoặc `z`:* Theo chuẩn Verilog, nếu biểu thức điều khiển của `?:` có giá trị `x` hoặc `z`, trình mô phỏng không đơn giản chọn nhánh sai mà **so sánh từng bit giữa hai nhánh**: tại vị trí bit mà hai nhánh có giá trị giống nhau (`0` với `0` hoặc `1` với `1`), kết quả giữ nguyên giá trị đó; tại vị trí bit khác nhau, kết quả mang giá trị `x`.

> [!NOTE]
> **Ô Tự Kiểm Tra 4.3:**
> 1. Có thể đặt câu lệnh `assign` vào bên trong khối `always` hoặc khối `initial` được không? Tại sao?
> 2. Nếu hai câu lệnh `assign y1 = a & b;` và `assign y2 = y1 | c;` được viết đổi chỗ cho nhau, mạch phần cứng tổng hợp ra có bị thay đổi không?
> 
> *Đáp án gợi ý:*
> 1. Không dùng trong mã RTL tổng hợp. Theo chuẩn IEEE 1364, câu lệnh `assign` đặt trong khối thủ tục `always`/`initial` không phải là lỗi cú pháp (đó là *phép gán liên tục thủ tục — procedural continuous assignment* hợp lệ với biến `reg` trong mô phỏng cổ điển), nhưng cơ chế này đã lỗi thời và **không được công cụ tổng hợp RTL hỗ trợ**. Trong thiết kế vi mạch chuẩn, `assign` chỉ đặt trực tiếp ở mức thân module để lái đường dây `wire`.
> 2. Không thay đổi. Hai câu lệnh mô tả hai cụm cổng logic vật lý độc lập kết nối với nhau qua đường dây `y1`; tính song song của phần cứng không phụ thuộc thứ tự dòng văn bản.

---

## 4.4. Thư viện Mạch tổ hợp Chuẩn hóa bằng Dataflow

> **Mục tiêu mục 4.4:** Áp dụng thành công phương pháp thiết kế các mạch tổ hợp kinh điển bằng Dataflow; kiểm soát bảng chân trị và chuẩn hóa ngõ ra an toàn.

Dưới đây là 5 khối mạch tổ hợp nền tảng được chuẩn hóa bằng mô hình luồng dữ liệu `assign`:

### 4.4.1. Bộ phân kênh 1 sang 4 (`Demux 1:4`)
Mạch DEMUX thực hiện nhiệm vụ ngược lại của MUX: chuyển dữ liệu 1-bit `i_din` tới đúng một trong 4 ngõ ra `o_y[3:0]` theo địa chỉ chọn 2-bit `i_sel[1:0]` khi có chân cho phép `i_en = 1`. Lưu ý rằng khi `i_din = 0`, ngõ ra được chọn cũng có giá trị bằng `0`; tín hiệu cho phép `i_en` chỉ đóng vai trò mở đường truyền chứ không thay thế tín hiệu dữ liệu `i_din`.

<table align="center">
  <thead>
    <tr>
      <th align="center"><code>i_en</code></th>
      <th align="center"><code>i_sel[1:0]</code></th>
      <th align="center"><code>o_y[3]</code></th>
      <th align="center"><code>o_y[2]</code></th>
      <th align="center"><code>o_y[1]</code></th>
      <th align="center"><code>o_y[0]</code></th>
      <th align="center">Hoạt động</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td align="center"><code>0</code></td>
      <td align="center"><code>xx</code></td>
      <td align="center"><code>0</code></td>
      <td align="center"><code>0</code></td>
      <td align="center"><code>0</code></td>
      <td align="center"><code>0</code></td>
      <td align="left">Khóa ngõ ra về 0</td>
    </tr>
    <tr>
      <td align="center"><code>1</code></td>
      <td align="center"><code>2'b00</code></td>
      <td align="center"><code>0</code></td>
      <td align="center"><code>0</code></td>
      <td align="center"><code>0</code></td>
      <td align="center"><code>i_din</code></td>
      <td align="left">Dẫn tín hiệu ra kênh 0</td>
    </tr>
    <tr>
      <td align="center"><code>1</code></td>
      <td align="center"><code>2'b01</code></td>
      <td align="center"><code>0</code></td>
      <td align="center"><code>0</code></td>
      <td align="center"><code>i_din</code></td>
      <td align="center"><code>0</code></td>
      <td align="left">Dẫn tín hiệu ra kênh 1</td>
    </tr>
    <tr>
      <td align="center"><code>1</code></td>
      <td align="center"><code>2'b10</code></td>
      <td align="center"><code>0</code></td>
      <td align="center"><code>i_din</code></td>
      <td align="center"><code>0</code></td>
      <td align="center"><code>0</code></td>
      <td align="left">Dẫn tín hiệu ra kênh 2</td>
    </tr>
    <tr>
      <td align="center"><code>1</code></td>
      <td align="center"><code>2'b11</code></td>
      <td align="center"><code>i_din</code></td>
      <td align="center"><code>0</code></td>
      <td align="center"><code>0</code></td>
      <td align="center"><code>0</code></td>
      <td align="left">Dẫn tín hiệu ra kênh 3</td>
    </tr>
  </tbody>
</table>

<p align="center"><em>Bảng 4.3: Bảng chân trị chuẩn của bộ phân kênh Demux 1:4.</em></p>

### 4.4.2. Bộ giải mã 2 sang 4 có Enable (`Decoder 2:4`)
Decoder chuyển đổi mã nhị phân $n$-bit sang tối đa $2^n$ ngõ ra độc nhất dạng **One-hot**. Bằng biểu thức dịch bit `assign o_y = i_en ? (4'b0001 << i_sel) : 4'b0000;`, phần cứng được sinh ra rất tinh gọn (trong đó `o_y[0]` ứng với mã `2'b00`, `o_y[1]` ứng với `2'b01`, `o_y[2]` ứng với `2'b10` và `o_y[3]` ứng với `2'b11`).

### 4.4.3. Bộ trừ toàn phần 1-bit (`Full Subtractor 1-bit`)
Thực hiện phép trừ ba bit $i_a - i_b - i_{\text{bin}}$ (với `i_bin` là bit mượn từ hàng trước):
- Phương trình hiệu: $o_{\text{diff}} = i_a \oplus i_b \oplus i_{\text{bin}}$.
- Phương trình mượn: $o_{\text{borrow}} = (\overline{i_a} \cdot i_b) + (\overline{i_a \oplus i_b} \cdot i_{\text{bin}})$.

Khác với `carry-out` của bộ cộng (phát sinh khi tổng vượt quá khả năng biểu diễn một bit), `o_borrow` bật lên `1` khi bit bị trừ nhỏ hơn tổng bit trừ và bit mượn vào ($i_a < i_b + i_{\text{bin}}$). Khi ghép thành bộ trừ nhiều bit theo kiểu truyền mượn nối tiếp, `o_borrow` của tầng bit thấp được nối trực tiếp vào `i_bin` của tầng bit cao kế tiếp.

<table align="center">
  <thead>
    <tr>
      <th align="center"><code>i_a</code></th>
      <th align="center"><code>i_b</code></th>
      <th align="center"><code>i_bin</code></th>
      <th align="center"><code>o_diff</code></th>
      <th align="center"><code>o_borrow</code></th>
      <th align="center">Ý nghĩa số học</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td align="center">0</td><td align="center">0</td><td align="center">0</td>
      <td align="center">0</td><td align="center">0</td>
      <td align="left"><code>0 - 0 - 0 = 0</code>, mượn 0</td>
    </tr>
    <tr>
      <td align="center">0</td><td align="center">0</td><td align="center">1</td>
      <td align="center">1</td><td align="center">1</td>
      <td align="left"><code>0 - 0 - 1 = -1</code> (hiệu 1, mượn 1)</td>
    </tr>
    <tr>
      <td align="center">0</td><td align="center">1</td><td align="center">0</td>
      <td align="center">1</td><td align="center">1</td>
      <td align="left"><code>0 - 1 - 0 = -1</code> (hiệu 1, mượn 1)</td>
    </tr>
    <tr>
      <td align="center">0</td><td align="center">1</td><td align="center">1</td>
      <td align="center">0</td><td align="center">1</td>
      <td align="left"><code>0 - 1 - 1 = -2</code> (hiệu 0, mượn 1)</td>
    </tr>
    <tr>
      <td align="center">1</td><td align="center">0</td><td align="center">0</td>
      <td align="center">1</td><td align="center">0</td>
      <td align="left"><code>1 - 0 - 0 = 1</code>, mượn 0</td>
    </tr>
    <tr>
      <td align="center">1</td><td align="center">0</td><td align="center">1</td>
      <td align="center">0</td><td align="center">0</td>
      <td align="left"><code>1 - 0 - 1 = 0</code>, mượn 0</td>
    </tr>
    <tr>
      <td align="center">1</td><td align="center">1</td><td align="center">0</td>
      <td align="center">0</td><td align="center">0</td>
      <td align="left"><code>1 - 1 - 0 = 0</code>, mượn 0</td>
    </tr>
    <tr>
      <td align="center">1</td><td align="center">1</td><td align="center">1</td>
      <td align="center">1</td><td align="center">1</td>
      <td align="left"><code>1 - 1 - 1 = -1</code> (hiệu 1, mượn 1)</td>
    </tr>
  </tbody>
</table>

<p align="center"><em>Bảng 4.4: Bảng chân trị chuẩn của bộ trừ toàn phần 1-bit.</em></p>

### 4.4.4. Bộ giải mã BCD sang LED 7 đoạn (`BCD-to-7-Segment`)
Chuyển đổi số nhị phân 4-bit BCD (`0..9`) sang 7 thanh LED `{g, f, e, d, c, b, a}` (loại Common Cathode, mức `1` sáng LED). Vì đây là bộ giải mã **BCD**, các mã `10..15` không phải chữ số hợp lệ nên được chủ động ép tắt toàn bộ (`7'b000_0000`) để đảm bảo an toàn phần cứng (bộ giải mã hiển thị đủ 16 ký tự Hex `0..9, A..F` được thực hiện ở Ví dụ 4.4 và Bài 4.6).

<p align="center"><img src="assets/ch04/fig04_07_bcd_7seg_block.png" alt="Sơ đồ khối bộ giải mã BCD sang LED 7 đoạn" width="360"/></p>
<p align="center"><em>Hình 4.7: Sơ đồ khối bộ giải mã BCD 4-bit sang 7 thanh LED hiển thị.</em></p>

### 4.4.5. Bộ so sánh độ lớn 4-bit (`4-bit Magnitude Comparator`)
Thay vì viết hàng chục cổng logic, Dataflow giải quyết bài toán so sánh hai số 4-bit bằng 3 dòng trực quan (lưu ý phép so sánh mặc định là **không dấu** khi hai toán hạng là vector `wire` không khai báo `signed`; khi cần so sánh có dấu bù 2, phải khai báo `signed` hoặc ép kiểu `$signed()`):
```verilog
assign o_eq = (i_a == i_b);
assign o_lt = (i_a < i_b);
assign o_gt = (i_a > i_b);
```

<p align="center"><img src="assets/ch04/fig04_08_comparator_4bit_block.png" alt="Sơ đồ khối bộ so sánh 4-bit" width="460"/> <img src="assets/ch04/fig04_09_comparator_4bit_synth.png" alt="Mạch tổng hợp bộ so sánh 4-bit" width="460"/></p>
<p align="center"><em>Hình 4.8a: Sơ đồ khối và cấu trúc logic tổng hợp minh họa của bộ so sánh độ lớn 4-bit.</em></p>

### 4.4.6. Bộ mã hóa (`Encoder`) và Bộ mã hóa ưu tiên (`Priority Encoder`)
Nếu **Decoder** ($N \to 2^N$) giải mã từ mã nhị phân sang ngõ ra one-hot, thì **Encoder** ($2^N \to N$) thực hiện chiều ngược lại: nén $2^N$ đường yêu cầu đầu vào thành mã nhị phân $N$-bit.

- **Encoder 4:2 cơ bản:** Giả sử tại mỗi thời điểm chỉ có đúng một bit trong `i_req[3:0]` bằng `1` (one-hot). Khi đó:
  - Bảng chân trị rút gọn: `4'b0001 → 2'b00`, `4'b0010 → 2'b01`, `4'b0100 → 2'b10`, `4'b1000 → 2'b11`.
  - Phương trình logic: `o_code[1] = i_req[3] | i_req[2]`, `o_code[0] = i_req[3] | i_req[1]`.
- **Priority Encoder 4:2 và tín hiệu `Valid`:** Trong thực tế, nhiều đường `i_req` có thể tích cực đồng thời hoặc không có đường nào tích cực (`4'b0000`). **Priority Encoder** giải quyết bằng cách gán thứ tự ưu tiên (ví dụ bit trọng số cao nhất `i_req[3]` ưu tiên cao nhất) và bổ sung cờ hợp lệ `o_valid = |i_req` để phân biệt trạng thái hợp lệ `i_req = 4'b0001` với trạng thái rỗng `i_req = 4'b0000` (cùng cho `o_code = 2'b00`):

```verilog
assign o_valid = |i_req;
assign o_code  = i_req[3] ? 2'b11 :
                 i_req[2] ? 2'b10 :
                 i_req[1] ? 2'b01 : 2'b00;
```

| Tiêu chí | Decoder ($N \to 2^N$) | Priority Encoder ($2^N \to N$) |
| :--- | :--- | :--- |
| **Chức năng** | Giải mã nhị phân sang ngõ ra one-hot | Mã hóa ngõ vào có thứ tự ưu tiên thành mã nhị phân |
| **Số ngõ vào / ra** | Ít ngõ vào ($N$), nhiều ngõ ra ($2^N$) | Nhiều ngõ vào ($2^N$), ít ngõ ra ($N$ + `Valid`) |
| **Xử lý nhiều bit `1`** | Không xảy ra ở ngõ vào mã hóa | Chọn bit có độ ưu tiên cao nhất |

<p align="center"><em>Bảng 4.4b: So sánh Decoder và Priority Encoder.</em></p>

#### Ví dụ 4.2: Xây dựng thư viện mạch tổ hợp chuẩn hóa bằng mô hình luồng dữ liệu
Tệp mã nguồn `ex02_dataflow_comb_library.v` đóng gói toàn bộ 5 module trên hoàn toàn bằng `assign`. Testbench `tb_ex02_dataflow_comb.v` kiểm chứng toàn bộ 8 tổ hợp của Full Subtractor cùng các trường hợp kiểm tra đại diện cho DEMUX, Decoder, Comparator và BCD-to-7-Segment trên ModelSim (với DEMUX, Decoder, Comparator và BCD, có thể mở rộng thêm vòng lặp trong Testbench để quét hết không gian đầu vào nhỏ tương ứng):

```text
=== KIEM CHUNG VI DU 4.2: THU VIEN TO HOP DATAFLOW ===
7-segment digit 4 check -> seg={g..a} = 1100110 (PASS)
KET LUAN: Vi du 4.2 PASS (0 loi).
```

Không bao giờ tạo vòng lặp tổ hợp kín (*Combinational Feedback Loop*) trong câu lệnh `assign` mà không đi qua Flip-Flop (chẳng hạn: `assign w_x = w_x + 1'b1;`). Vòng lặp này sẽ khiến trình mô phỏng bị treo đứng ở cùng một thời điểm thời gian ảo (vòng lặp vô hạn bước trễ delta), và phần cứng thật sẽ dao động hỗn loạn không xác định.

> [!NOTE]
> **Ô Tự Kiểm Tra 4.4:**
> 1. Trong bộ giải mã Decoder One-hot 2 sang 4, tại sao biểu thức `4'b0001 << i_sel` lại tạo ra đúng bảng chân trị giải mã?
> 2. Khi thiết kế bộ giải mã BCD sang LED 7 đoạn, tại sao phải xử lý tường minh các giá trị ngõ vào từ 10 đến 15?
> 
> *Đáp án gợi ý:*
> 1. Vì bit `1` xuất phát từ vị trí bit 0; khi dịch trái `i_sel` bit, bit `1` sẽ nhảy chính xác tới vị trí chỉ số tương ứng với giá trị nhị phân của `i_sel`, các vị trí còn lại bằng `0`.
> 2. Để phủ đầy đủ toàn bộ không gian tổ hợp ngõ vào (`0..15`), qua đó ngăn ngừa suy luận mạch chốt (Latch) ngoài ý muốn khi chuyển sang mô hình hành vi và tránh lan truyền giá trị bất định `x` hoặc hiển thị ký tự sai lệch trên LED 7 đoạn.

---

## 4.5. Tham số hóa Thiết kế & Khối sinh phần cứng (`generate`)

> **Mục tiêu mục 4.5:** Áp dụng thành công kỹ thuật tham số hóa và khối sinh phần cứng lúc biên dịch; hiểu cơ chế tự động co giãn kích thước mạch bằng hàm `$clog2` và `generate for/if/case`.

Một khối thiết kế sở hữu trí tuệ (**IP Core**) chuyên nghiệp thường được tham số hóa kích thước bus thay vì đóng cứng ở mức 4-bit hay 8-bit. Việc kết hợp **tham số hóa** với các cấu trúc **sinh phần cứng `generate`** cho phép một tệp mã nguồn duy nhất có thể tự nhân bản thành mạch 4-bit, 16-bit hay 64-bit tùy theo cấu hình của dự án.

### 4.5.1. Phân biệt `parameter`, `localparam`, `` `define `` và hàm `$clog2`
- **`parameter`:** Tham số cấu hình cấp module, có thể được ghi đè từ module cha khi khởi tạo thực thể qua cú pháp `#(.PARAM(VAL))`.
- **`localparam`:** Hằng số dẫn xuất nội bộ (ví dụ: `localparam ADDR_W = $clog2(DEPTH);`). Không thể bị ghi đè từ bên ngoài, giúp bảo vệ tính toán an toàn cho cấu trúc mạch.
- **`` `define ``:** Macro tiền xử lý toàn cục, có hiệu lực trên toàn bộ các tệp biên dịch sau nó. Tránh dùng `` `define `` để cấu hình độ rộng bus vì dễ gây xung đột tên giữa các module.
- **Hàm hệ thống `$clog2(N)`:** Trả về số bit tối thiểu cần thiết để biểu diễn các giá trị từ `0` đến `N - 1` (ví dụ: `N = 4` cho `2`, `N = 5` cho `3`, `N = 16` cho `4`). Hàm này được chuẩn hóa từ Verilog-2005 / hệ sinh thái SystemVerilog (không thuộc tập tính năng nguyên bản của IEEE 1364-2001) và được nhiều công cụ hiện đại hỗ trợ cả trong chế độ tương thích Verilog-2001; khi yêu cầu tương thích nghiêm ngặt IEEE 1364-2001, cần kiểm tra khả năng hỗ trợ của công cụ hoặc tự khai báo hằng số độ rộng.
  - *Lưu ý ca biên:* Với `NUM_OPS = 1` (hoặc `N = 1`), `$clog2(N)` trả về `0`, dẫn đến khai báo vector `[-1:0]` không hợp lệ. Cần đặt điều kiện hợp lệ `NUM_OPS >= 2` (và dùng biểu thức bảo vệ `(N > 1) ? $clog2(N) : 1`, đồng thời lưu ý thêm các mã lệnh không dùng nếu `NUM_OPS` không phải lũy thừa của 2).

### 4.5.2. Khối Sinh Phần cứng `generate` (`for`, `if`, `case`)
Cần lưu ý rằng `generate` **không phải một kiểu mô tả mạch thứ tư** ngang hàng với Gate-level và Dataflow, mà là cơ chế **khai triển cấu trúc phần cứng tĩnh (Elaboration)** trước khi mô phỏng hoặc tổng hợp; các phần tử được sinh ra bên trong vẫn là cổng nguyên thủy, module con hoặc biểu thức Dataflow:

<table align="center">
  <thead>
    <tr>
      <th align="center">Cơ chế</th>
      <th align="center">Thời điểm tác động</th>
      <th align="center">Vai trò</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td align="center"><code>parameter</code></td>
      <td align="center">Elaboration</td>
      <td align="left">Cấu hình biến thể module từ bên ngoài</td>
    </tr>
    <tr>
      <td align="center"><code>localparam</code></td>
      <td align="center">Elaboration</td>
      <td align="left">Hằng số nội bộ, không cho module cha ghi đè</td>
    </tr>
    <tr>
      <td align="center"><code>`define</code></td>
      <td align="center">Preprocessing</td>
      <td align="left">Thay thế văn bản trên phạm vi tiền xử lý</td>
    </tr>
    <tr>
      <td align="center"><code>generate</code></td>
      <td align="center">Elaboration</td>
      <td align="left">Chọn hoặc nhân bản cấu trúc phần cứng</td>
    </tr>
    <tr>
      <td align="center"><code>for</code> trong Testbench</td>
      <td align="center">Simulation</td>
      <td align="left">Lặp các bước kích thích/kiểm tra theo thời gian mô phỏng</td>
    </tr>
  </tbody>
</table>

Khối `generate ... endgenerate` gồm ba dạng:
1. **`generate for` (Nhân bản mạch theo không gian):**
   - Biến đếm vòng lặp bắt buộc phải khai báo bằng từ khóa **`genvar`**. Nên viết vòng lặp theo chiều tăng (`k = 0; k < WIDTH; k = k + 1`) vì một số công cụ EDA kiểm tra chặt sẽ từ chối vòng lặp đếm giảm làm `genvar` nhận giá trị âm (`-1`) ở bước thoát vòng.
   - Quy ước bắt buộc của giáo trình là đặt thân vòng lặp trong cặp **`begin : <nhan_khoi> ... end`** để công cụ định danh phân cấp cố định cho từng bản thể con được sinh ra (ví dụ: `gen_fa[0].u_fa`, `gen_fa[1].u_fa`). Dù nhiều công cụ mô phỏng (như ModelSim) vẫn chấp nhận khối không tên bằng cách tự đặt nhãn mặc định kiểu `genblk1`, nhãn tự sinh không ổn định giữa các công cụ tổng hợp và gây khó khăn khi truy vết phân cấp.
   - Ứng dụng kinh điển: Ghép chuỗi bộ cộng truyền nhớ nối tiếp (RCA) $W$-bit từ các khối `full_adder_1bit`.
2. **`generate if` (Bật/tắt nhánh phần cứng theo điều kiện):**
   - Lựa chọn sinh nhánh mạch A hoặc nhánh mạch B dựa trên giá trị tham số tĩnh. Nhánh không thỏa điều kiện sẽ bị loại bỏ hoàn toàn khỏi Netlist, không tiêu tốn tài nguyên silicon.
3. **`generate case` (Chọn kiến trúc IP):**
   - Cho phép chọn 1 trong nhiều biến thể hiện thực phần cứng tối ưu khác nhau (ví dụ: phiên bản tiết kiệm diện tích vs phiên bản tốc độ cao).

<p align="center"><img src="assets/ch04/fig04_11_generate_for_if_case.png" alt="Sơ đồ cơ chế Elaboration của generate for, generate if và generate case" width="760"/></p>
<p align="center"><em>Hình 4.8: Cơ chế khai triển phần cứng tĩnh (Elaboration) của bộ ba cấu trúc <code>generate</code>.</em></p>

#### Ví dụ 4.3: Thiết kế khối tính toán số học ALU tham số hóa độ rộng bus kế thừa từ bộ cộng toàn phần
Trong `ex03_param_generate_alu.v`, kế thừa trực tiếp module `full_adder_1bit` từ Chương 2:

<p align="center"><img src="assets/ch04/fig04_10_ripple_carry_4bit.png" alt="Sơ đồ mạch cộng truyền nhớ Ripple-Carry 4-bit" width="660"/></p>
<p align="center"><em>Hình 4.9: Kiến trúc cộng truyền nhớ (Ripple-Carry) được nhân bản theo tham số <code>WIDTH</code> bằng <code>generate for</code>.</em></p>
1. Module `adder_sub_ovf_gen #(parameter WIDTH = 4, parameter SUPPORT_SUB = 1)` dùng `generate for` nhân bản `WIDTH` tầng `full_adder_1bit`, xuất cờ nhớ `o_cout` và cờ **tràn số có dấu bù 2** `o_ovf = w_carry[WIDTH] ^ w_carry[WIDTH-1]`.
2. Module `alu_param_gen` (với điều kiện `NUM_OPS >= 2`) dùng `localparam OP_W = $clog2(NUM_OPS);` và `generate case` để chọn chế độ sinh mạch. Lưu ý trong nhánh `gen_full_alu`, hai cờ `o_cout` và `o_ovf` chỉ có nghĩa ở phép `ADD` (`i_op == 2'd0`) và `SUB` (`i_op == 2'd1`); do đó cần đưa đầu ra từ bộ cộng/trừ qua dây trung gian `w_addsub_cout`, `w_addsub_ovf` rồi gán cổng điều kiện về `1'b0` khi thực hiện các phép logic `AND` (`2'd2`) và `XOR` (`2'd3`), tránh để cờ cộng phản ánh nhầm ra ngõ ra của phép toán logic.

Kết quả kiểm chứng trên ModelSim qua `tb_ex03_param_gen_alu.v` với cấu hình 8-bit (`DATA_W = 8`) phát hiện chính xác cả tràn số dương (`+100 + 50`) và tràn số âm (`-100 - 50`):

```text
=== KIEM CHUNG VI DU 4.3: PARAMETER, LOCALPARAM & GENERATE ALU ===
ADD: 25 + 17 = 42 | cout=0 ovf=0
ADD OVF: 100 + 50 -> raw=-106 | ovf=1 (Dung)
SUB: 15 - 40 = -25 | cout=0 ovf=0
SUB OVF: (-100) - 50 -> ovf=1 (Dung)
KET LUAN: Vi du 4.3 PASS (0 loi).
```

Vòng lặp `generate for` không phải là vòng lặp chạy theo thời gian như trong C. Mỗi bước lặp tạo ra một bản sao phần cứng vật lý độc lập tồn tại đồng thời trên chip.

> [!NOTE]
> **Ô Tự Kiểm Tra 4.5:**
> 1. Tại sao biến đếm trong vòng lặp `generate for` bắt buộc phải khai báo bằng kiểu `genvar` mà không được dùng `integer`?
> 2. Điều gì sẽ xảy ra nếu quên đặt nhãn khối `begin : <nhan_khoi>` trong vòng lặp `generate for`?
> 
> *Đáp án gợi ý:*
> 1. Vì `genvar` là biến tĩnh đặc thù chỉ tồn tại trong giai đoạn Elaboration để chỉ đạo trình biên dịch nhân bản phần cứng; nó biến mất hoàn toàn khi mạch bước vào mô phỏng hoặc tổng hợp.
> 2. Nhiều công cụ mô phỏng hiện đại (trong đó có ModelSim 20.1) vẫn biên dịch qua bằng cách tự sinh tên ngầm định như `genblk1`, nhưng tên tự sinh này không đồng nhất giữa các công cụ EDA khác nhau; do đó giáo trình quy định **bắt buộc đặt nhãn tường minh `begin : <nhan_khoi>`** để bảo đảm tên phân cấp ổn định khi kiểm chứng và ràng buộc định thời.

---

## 4.6. Đối chiếu Kiến trúc Tổ hợp & Dự án Lõi MCU ALU hiển thị LED 7 đoạn

> **Mục tiêu mục 4.6:** So sánh kiến trúc chuỗi nối tiếp $O(W)$ với cây cân bằng $O(\log_2 W)$ khai triển bằng `generate`; phân biệt rõ vai trò mô hình hóa (Gate-level vs Dataflow) với cấu trúc khai triển; áp dụng kiến trúc tầng thực thi (Execution Core) của vi điều khiển kết hợp hiển thị kết quả.

### 4.6.1. Đối chiếu Gate-level vs Dataflow và Kiến trúc Chuỗi XOR $O(W)$ vs Cây XOR $O(\log_2 W)$
Cần phân biệt rõ: **Gate-level** và **Dataflow** là hai phong cách mô hình hóa mạch tổ hợp, còn **`generate`** không phải là một phong cách mô hình hóa độc lập mà là **cấu trúc khai triển phần cứng tĩnh** cho phép nhân bản có quy luật các cổng nguyên thủy hoặc biểu thức Dataflow theo tham số `WIDTH`.

Trong `ex04_style_compare_and_mcu_alu_7seg.v`, đối chiếu trực tiếp hai khía cạnh:
1. **Gate-level vs Dataflow** trên mạch chuyển mã `bin2gray` và bộ giải mã `dec2to4`: cả hai cho kết quả hoàn toàn tương đương (`16/16` và `8/8`), trong đó Dataflow rút gọn mã nguồn tối đa còn Gate-level ánh xạ tường minh từng cổng vật lý.
2. **Kiến trúc Chuỗi XOR (`parity_xor_chain`) vs Cây XOR cân bằng (`parity_xor_tree`)** cùng được khai triển bằng `generate for` cho bus $W = 8$ bit:
   - **Chuỗi XOR nối tiếp:** Có độ sâu logic tuyến tính $O(W) = W - 1 = 7$ tầng cổng XOR liên tiếp — đường truyền tín hiệu dài, giới hạn tốc độ hoạt động khi $W$ lớn.
   - **Cây XOR cân bằng:** Ghép cặp song song qua $S = \log_2 W = 3$ tầng cổng (`4 → 2 → 1` cổng XOR), giúp giảm độ sâu tầng logic từ $O(W)$ xuống $O(\log_2 W)$ trong khi **tổng số cổng XOR vẫn là $O(W)$** ($W - 1 = 7$ cổng). *(Lưu ý: độ sâu và tài nguyên thực tế sau tổng hợp vẫn phụ thuộc vào cách tối ưu và ánh xạ vào LUT/carry chain của công cụ đích.)*

Cả hai kiến trúc đều đạt chuẩn khớp tuyệt đối `256/256` tổ hợp (`loi = 0`) với toán tử rút gọn `^i_data` trên ModelSim.

### 4.6.2. Dự án Tổ hợp: Lõi MCU ALU 4-bit Tích hợp Hiển thị LED 7 đoạn Kép
Trong kiến trúc máy tính, khối **ALU (Arithmetic Logic Unit)** là trung tâm thực thi mọi phép toán số học và logic của vi xử lý.

Xây dựng hệ thống **lõi ALU tổ hợp minh họa** `mcu_alu_display_top` (tập trung vào khối thực thi tổ hợp và giải mã hiển thị, chưa phải một vi điều khiển MCU hoàn chỉnh):
- **Khối tính toán `mcu_alu_4b_core`:** Nhận hai toán hạng 4-bit `i_a`, `i_b` và mã lệnh 3-bit `i_op` thực hiện 8 phép toán: `ADD`, `SUB`, `MUL`, `DIV` (bảo vệ chia cho 0), `AND`, `OR`, `XOR`, `XNOR`. Xuất kết quả 8-bit `o_res` cùng **5 cờ trạng thái độc lập**:
  - `o_zero` (`Z`): kết quả bằng `8'h00` (không có lỗi chia 0).
  - `o_neg_borrow` (`N`): **cờ mượn không dấu** của phép trừ `SUB` (bật `1` khi $A < B$ theo số không dấu; không phải cờ âm của số có dấu bù 2).
  - `o_carry` (`C`): cờ nhớ không dấu 4-bit của phép cộng `ADD` (`w_add[4]`, bật khi $A + B \ge 16$).
  - `o_ovf` (`V`): cờ tràn 4-bit tách riêng — báo tràn số có dấu bù 2 cho `ADD`/`SUB` (miền `[-8, +7]`), hoặc báo tích phép nhân `MUL` vượt quá 4 bit thấp (`|w_mul[7:4]`).
  - `o_div_zero` (`DZ`): phát hiện mẫu số bằng `0` ở phép chia `DIV`.
- **Khối hiển thị:** Hai bộ giải mã Hex sang LED 7 đoạn `hex_to_7seg_cc` giải mã 4 bit cao (`o_res[7:4]`) và 4 bit thấp (`o_res[3:0]`) xuất ra hai LED 7 đoạn hiển thị từ `00` đến `FF`.

<p align="center"><img src="assets/ch04/fig04_mcu_alu_dual7seg_arch.png" alt="Kiến trúc Mini-Project Chương 4: Lõi MCU ALU 4-bit và hiển thị kép 7 đoạn" width="780"/></p>
<p align="center"><em>Hình 4.10: Kiến trúc hệ thống <code>mcu_alu_display_top</code>: lõi ALU 4-bit thuần tổ hợp xuất 5 cờ trạng thái độc lập cùng kết quả 8-bit giải mã ra 2 LED 7 đoạn (00..FF).</em></p>

**Quy trình phân tích và triển khai MCU ALU (khuyến nghị vẽ sơ đồ khối trước khi đọc/viết mã):**
1. **Đặc tả & Phép toán:** Hỗ trợ 8 phép toán (`ADD`, `SUB`, `MUL`, `DIV`, `AND`, `OR`, `XOR`, `XNOR`) trên toán hạng 4-bit.
2. **Kiến trúc & Luồng tín hiệu:** Các khối tính toán song song đưa vào bộ chọn kết quả theo `i_op[2:0]`, tách 5 cờ trạng thái (`Z, N, C, V, DZ`) và đưa kết quả 8-bit qua 2 bộ giải mã `hex_to_7seg_cc`.
3. **Kiểm chứng & Tài nguyên dự kiến:** Viết mã RTL, xây dựng Testbench kiểm tra các ca biên (tràn số, chia `0`), phân tích dạng sóng và ước lượng tài nguyên LUT/bộ cộng/bộ nhân.

#### Ví dụ 4.4: Đối chiếu Chuỗi/Cây XOR và Thiết kế Hệ thống Lõi MCU ALU 4-bit Hiển thị LED 7 đoạn Kép
Testbench `tb_ex04_mcu_alu_7seg.v` kiểm chứng vét cạn `256/256` tổ hợp cho `parity_xor_chain` vs `parity_xor_tree`, cùng toàn bộ $8 \times 16 \times 16 = 2048$ tổ hợp ngõ vào cho hệ thống ALU + 7-Segment trên ModelSim (`0 Errors, 0 Warnings`). Lưu ý hai dòng mẫu `7 + 1` (`C=0, V=1`) và `15 + 1` (`C=1, V=0`) minh họa trực quan sự khác biệt giữa cờ nhớ không dấu `C` và cờ tràn có dấu `V`:

```text
=== PHAN A: PARITY CHAIN O(W) VS TREE O(log2 W) (256 TH) & GATE/DF ===
KET QUA PHAN A: Parity 256/256, Bin2Gray 16/16 & Dec2to4 8/8 | loi = 0
=== PHAN B: KIEM CHUNG VET CAN 2048 TO HOP MCU ALU + DUAL 7-SEG ===
Op  |  A   B | Res(Hex) | Z N C V DZ | seg_hi seg_lo
----+--------+----------+------------+--------------
000 |  7   1 |    08    | 0 0 0 1  0 |  0x3f   0x7f
000 | 12   9 |    15    | 0 0 1 1  0 |  0x06   0x6d
000 | 15   1 |    10    | 0 0 1 0  0 |  0x06   0x3f
001 |  2   5 |    0d    | 0 1 0 0  0 |  0x3f   0x5e
010 | 15  15 |    e1    | 0 0 0 1  0 |  0x79   0x06
011 |  9   0 |    ff    | 0 0 0 0  1 |  0x71   0x71
TONG KET PHAN B: 2048/2048 to hop ALU + 7-Segment dat chuan
KET QUA CHUNG: ALL PASSED (0 Errors)
```

Trong phép toán chia tổ hợp `/`, luôn phải bọc điều kiện kiểm tra mẫu số khác 0: `assign o_res = (i_b == 0) ? 8'hFF : (i_a / i_b);`. Nếu không kiểm tra, khi `i_b = 0` trình mô phỏng sẽ trả về kết quả bất định `X`, làm hỏng toàn bộ các phép so sánh kiểm chứng phía sau. Đồng thời, toán tử chia tổ hợp `/` ở đây được chấp nhận trong phạm vi 4-bit minh họa học thuật (kích thước bảng tra $16 \times 16$ rất nhỏ) và sẽ được phân tích lại đường tới hạn (*Critical Path*) cũng như kỹ thuật cắt tầng tối ưu ở Chương 9.

> [!NOTE]
> **Ô Tự Kiểm Tra 4.6:**
> 1. Tại sao trong các thiết kế vi xử lý thực tế với toán hạng rộng (16/32/64-bit), phép chia số nguyên không được thực hiện bằng toán tử chia tổ hợp `/` thuần túy?
> 2. Sự khác biệt bản chất giữa cờ `o_carry` (`C`) và cờ `o_ovf` (`V`) trong khối ALU là gì? Hãy nêu ví dụ với phép cộng 4-bit.
> 
> *Đáp án gợi ý:*
> 1. Vì mạch chia tổ hợp tiêu tốn diện tích silicon rất lớn và có đường trễ lan truyền tín hiệu cực dài; thực tế kỹ sư dùng bộ chia tuần tự nhiều chu kỳ xung nhịp theo kiến trúc FSMD (Chương 7) để tối ưu diện tích và tần số xung nhịp.
> 2. `o_carry` (`C`) là cờ nhớ của phép toán **không dấu** (ví dụ `15 + 1 = 16` bật `C = 1, V = 0`); `o_ovf` (`V`) là cờ tràn miền biểu diễn **có dấu bù 2** (ví dụ `+7 + 1 = -8` trong 4-bit bù 2 bật `C = 0, V = 1`) hoặc báo kết quả phép nhân vượt quá 4 bit thấp.

---

## 4.7. Góc thiết kế Vi mạch: 6 lỗi kinh điển ở Mức cổng và Luồng dữ liệu

<table align="center">
  <thead>
    <tr>
      <th align="center">STT</th>
      <th align="center">Lỗi thường gặp trong mã RTL</th>
      <th align="center">Hậu quả thực tế</th>
      <th align="center">Biện pháp phòng ngừa chuẩn IC</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td align="center">1</td>
      <td align="justify">Dùng bus <code>bufif</code> ba trạng thái nhiều nguồn lái bên trong lõi chip.</td>
      <td align="justify">Xung đột nguồn lái phân giải thành <code>X</code> trong mô phỏng và có thể gây tranh chấp điện áp trên mạch thật; đầu vào CMOS thả nổi (<code>Z</code>) có thể nhận mức áp bất định, nhạy nhiễu và làm tăng dòng tiêu thụ; bên trong FPGA công cụ thường chuyển thành MUX hoặc không hỗ trợ.</td>
      <td align="justify">Thay toàn bộ bus nội bộ bằng <code>MUX</code>; chỉ dùng <code>bufif</code>/<code>inout</code> tại biên <code>I/O Pad</code> ngoài cùng.</td>
    </tr>
    <tr>
      <td align="center">2</td>
      <td align="justify">Đưa chỉ thị trễ thời gian ảo <code>#5</code> vào mã thiết kế RTL tổng hợp.</td>
      <td align="justify">Trình mô phỏng trễ 5 ns nhưng công cụ tổng hợp phần cứng bỏ qua hoàn toàn, gây sai lệch định thời trên chip thật.</td>
      <td align="justify">Không nên dùng <code>#...</code> trong mã RTL; định thời và đồng bộ bằng thanh ghi xung nhịp clock.</td>
    </tr>
    <tr>
      <td align="center">3</td>
      <td align="justify">Quên đặt nhãn khối <code>begin : label</code> trong vòng lặp <code>generate for</code>.</td>
      <td align="justify">Theo quy tắc khối <code>generate</code> trong Verilog-2001, thiếu nhãn tường minh làm công cụ tự sinh tên mặc định không ổn định (như <code>genblk1</code>), gây khó định danh các bản thể được sinh ra khi truy vết phân cấp và ràng buộc định thời.</td>
      <td align="justify">Tuân thủ quy ước bắt buộc của giáo trình: luôn đặt nhãn khối tường minh <code>for (...) begin : gen_name ... end</code> và viết vòng lặp tăng dần.</td>
    </tr>
    <tr>
      <td align="center">4</td>
      <td align="justify">Gán <code>assign</code> mức module lên biến <code>reg</code>, hoặc dùng <code>assign</code> thủ tục bên trong khối <code>always</code>.</td>
      <td align="justify">Gán <code>assign</code> mức module lên <code>reg</code> gây lỗi biên dịch ngay; <code>assign</code> trong <code>always</code> là phép gán liên tục thủ tục lỗi thời, không tổng hợp được sang RTL.</td>
      <td align="justify">Vế trái của <code>assign</code> mức module bắt buộc là <code>wire</code>; trong <code>always</code> chỉ dùng gán thủ tục <code>=</code> (tổ hợp) hoặc <code>&lt;=</code> (tuần tự).</td>
    </tr>
    <tr>
      <td align="center">5</td>
      <td align="justify">Tạo vòng lặp tổ hợp kín (Combinational Loop) không có phần tử nhớ Flip-Flop.</td>
      <td align="justify">Trình mô phỏng treo cứng vô hạn ở mốc thời gian delta; mạch phần cứng thật dao động tự kích.</td>
      <td align="justify">Không bao giờ để đường dây <code>assign</code> tự phụ thuộc vào chính nó mà không đi qua xung nhịp đồng hồ.</td>
    </tr>
    <tr>
      <td align="center">6</td>
      <td align="justify">Quên kiểm tra chia cho 0 trong phép toán chia tổ hợp <code>/</code>.</td>
      <td align="justify">Trình mô phỏng xuất giá trị bất định <code>X</code> lan truyền làm hỏng các tầng mạch tiếp theo.</td>
      <td align="justify">Luôn bọc điều kiện kiểm tra mẫu số: <code>(b == 0) ? gia_tri_an_toan : (a / b)</code>.</td>
    </tr>
  </tbody>
</table>

<p align="center"><em>Bảng 4.5: Sáu lỗi thiết kế thường gặp ở mức cổng và luồng dữ liệu cùng giải pháp chuẩn công nghiệp.</em></p>

---

## 4.8. Tóm tắt Chương 4 & Hướng dẫn Thực hành ModelSim

### 4.8.1. Các Khái niệm Cốt lõi Cần Ghi nhớ
1. **Mức cổng (Gate-level):** Ánh xạ trực tiếp xuống cổng nguyên thủy; chú ý thứ tự tham số vào/ra và tính chất triệt tiêu giá trị bất định của cổng logic.
2. **Kỷ luật Tristate:** Nên dùng MUX trong lõi chip; chỉ dùng `bufif` tại biên chân I/O Pad.
3. **Mô hình Luồng dữ liệu (Dataflow):** Sử dụng `assign` kết hợp `?:` là phương pháp mô tả gọn, dễ đọc và thường thuận tiện cho RTL tổ hợp (công cụ tổng hợp có thể tối ưu nhiều phong cách mô tả khác nhau thành cùng một cấu trúc phần cứng).
4. **Tham số hóa & Generate:** Sử dụng `parameter`, `localparam`, `$clog2` và `generate for/if/case` để xây dựng thư viện IP mở rộng linh hoạt lúc Elaboration.
5. **Kỷ luật kiểm chứng:** Phân biệt rõ kiểm tra cú pháp/cảnh báo biên dịch (`vlog -lint`) với kiểm chứng chức năng bằng Testbench tự động có biến đếm lỗi.

### 4.8.2. Thực hành Chạy Kịch bản Tự động trên ModelSim
Toàn bộ mã nguồn kiểm chứng của Chương 4 nằm tại thư mục `src/ch04/` kèm kịch bản tự động `run_all_ch04.do`:
1. Mở phần mềm **ModelSim**.
2. Chọn menu **File → Change Directory...** và trỏ đến thư mục `src/ch04`.
3. Tại cửa sổ Transcript, gõ lệnh:
   ```tcl
   do run_all_ch04.do
   ```
4. Quan sát cửa sổ Transcript: nhật ký kiểm chứng với **ModelSim 20.1** cho thấy cả 4 ví dụ (`ex01` đến `ex04`) biên dịch với `Errors: 0, Warnings: 0` và in kết luận `ALL PASSED`.

Một lần kiểm chứng đạt yêu cầu trong phạm vi chương này cần thỏa mãn đồng thời: (1) các tệp RTL và Testbench biên dịch thành công với cấu hình ModelSim đã quy định; (2) Testbench hoàn thành mà không phát hiện sai khác so với kết quả tham chiếu; (3) các trường hợp kiểm tra quan trọng được quan sát và giải thích trên waveform. Kết quả này xác nhận tính đúng đắn chức năng trong miền kiểm tra, chưa thay thế cho bước tổng hợp và phân tích định thời (STA) trên phần cứng đích.


### Tổng hợp Kế thừa IP Chương 4

| Hạng mục | Tệp / Module cốt lõi | Vai trò trong chuỗi kế thừa toàn giáo trình |
| :--- | :--- | :--- |
| **Kế thừa từ chương trước** | `src/lib/half_adder.v`, `full_adder_1bit` (Chương 2), quy tắc toán tử & `$clog2` (Chương 3) | Nhân bản bộ cộng/trừ tham số hóa `WIDTH` bằng `generate for` và chuẩn hóa tính độ rộng địa chỉ |
| **Xây dựng tại Chương 4** | `ex01_gate_primitives_tristate.v`, `ex02_dataflow_comb_library.v`, `ex03_param_generate_alu.v`, `ex04_style_compare_and_mcu_alu_7seg.v` (`mcu_alu_4bit_df`, `seg7_hex_decoder`) | Xây dựng thư viện mạch tổ hợp Dataflow, kỷ luật Tristate chỉ ở I/O Pad, cây XOR $O(\log_2 W)$ và **Phiên bản 1 của MCU ALU + 2 LED 7 đoạn Hex** |
| **Tái sử dụng ở chương sau** | `mcu_alu_4bit_df`, `seg7_hex_decoder`, `alu_param_gen` | Đối chiếu và nâng cấp sang **Chương 5** (MCU ALU Behavioral + 3 LED BCD), **Chương 6** (MCU ALU Tuần tự) và **Chương 8** (Self-Checking Testbench) |

<p align="center"><em>Bảng 4.6: Bảng kế thừa IP Chương 4.</em></p>
---

## 4.9. Câu hỏi ôn tập và Bài tập thực hành

> Các bài tập dưới đây áp dụng cơ chế tham số hóa cá nhân theo 3 chữ số cuối của Mã số cá nhân (MSSV, ký hiệu $D_2, D_1, D_0$) và chuỗi nhận diện `ID_TAG` theo đúng quy định tại **Phụ lục C**. Hãy đối chiếu giá trị cá nhân trước khi thực hiện.

### Phần A: Bài tập Cốt lõi (Bắt buộc)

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

1. Chỉ ra và phân tích bản chất của **6 lỗi kỹ thuật độc lập** trong đoạn mã trên theo đúng 6 vị trí: (a) sai thứ tự chân cổng `bufif0` (`o_tri` phải đứng đầu); (b) dây `w_offset_err` chưa khai báo dưới `` `default_nettype none ``; (c) hai lệnh `assign` cùng lái `o_sum` (xung đột đa nguồn lái); (d) dùng `assign` thủ tục trong khối `always` lên `o_logic`; (e) thiếu nhãn `begin : gen_label` cho khối `generate for`; (f) dùng chỉ thị trễ `#5` trong mã RTL tổng hợp *(lưu ý tách biệt rõ lỗi đa nguồn lái trên `o_sum` và lỗi cú pháp `assign` trong `always`)*.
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
3. Thống nhất quy ước cực tính `i_en` giữa `dec_n_df`, `dec_n_gen` và Testbench; viết Testbench `<MSSV>_tb_bai4_2.v` quét vét cạn toàn bộ $2 \times 2^N$ tổ hợp `(i_en, i_sel)`, đối chiếu hai ngõ ra bằng toán tử `!==` (`err_cnt == 0`).

#### Bài 4.3: Tham số hóa Bộ Cộng/Trừ $W$-bit có Cờ nhớ & Cờ tràn bằng `generate for` *(Bắt buộc — 60 phút · Kế thừa Bài 2.9)*
Kế thừa trực tiếp kiến trúc bộ cộng/trừ 4-bit ở **Bài 2.9** và mô-đun `full_adder_1bit` đã trình bày ở **Chương 2** (hoặc khung mã tham chiếu do giảng viên cung cấp):
1. Vẽ sơ đồ khối kiến trúc bộ cộng/trừ $W$-bit trước khi viết mã RTL; xác định độ rộng bus dữ liệu cá nhân: $W = 5 + (D_1 \bmod 4) \in \{5, 6, 7, 8\}$ và tham số cấu hình `SUPPORT_SUB = 1`.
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
3. Định nghĩa rõ tín hiệu điều khiển hướng TX/RX và trạng thái thả nổi khi ngắt phát; viết Testbench mô phỏng hai chế độ phát (TX) và thu (RX), bảo đảm Testbench không vô tình lái đồng thời lên `io_bus` khi DUT đang ở chế độ TX (`err_cnt == 0`).

#### Bài 4.5: Thiết kế Bộ mã hóa ưu tiên `Priority Encoder 4→2` có cờ `Valid`
1. Vẽ sơ đồ logic (từ bảng chân trị/biểu thức ưu tiên) trước khi viết mã RTL; thiết kế module `<MSSV>_penc4to2` nhận `input wire [3:0] i_req`, xuất mã 2-bit `o_code[1:0]` và cờ hợp lệ `o_valid = |i_req`:
   - Nếu $D_0$ chẵn: Ưu tiên bit trọng số **cao nhất** (`i_req[3] > i_req[2] > i_req[1] > i_req[0]`).
   - Nếu $D_0$ lẻ: Ưu tiên bit trọng số **thấp nhất** (`i_req[0] > i_req[1] > i_req[2] > i_req[3]`).
2. Hiện thực hoàn toàn bằng biểu thức lồng nhau của toán tử điều kiện `?:` trong câu lệnh `assign`.
3. Quy định rõ giá trị mặc định của `o_code` khi `o_valid = 0` (đặt `o_code = 2'b00`); viết Testbench quét đủ 16 tổ hợp đầu vào, kiểm tra riêng trường hợp `i_req = 4'b0000` (`o_valid = 0, o_code = 2'b00`).

---

### Phần B: Bài tập Nâng cao (Khuyến khích)

#### Bài 4.6: Bộ giải mã LED 7 đoạn mở rộng `0..9, A..F` có chế độ Test
1. Thiết kế module `<MSSV>_seg7_hex` nhận `i_en`, `i_test_mode`, `i_hex[3:0]`, xuất `o_seg[6:0]` (`{g, f, e, d, c, b, a}`):
   - Cực tính theo $D_2$: $D_2$ chẵn dùng Common Cathode (`1` làm sáng LED); $D_2$ lẻ dùng Common Anode (`0` làm sáng LED).
   - Khi `i_en = 0`: tắt toàn bộ 7 thanh LED (xuất `7'b000_0000` với Common Cathode và `7'b111_1111` với Common Anode).
   - Khi `i_en = 1` và `i_test_mode = 1`: ép hiển thị chữ số cá nhân $K = (D_2 + D_1 + D_0) \bmod 10$.
   - Khi `i_en = 1` và `i_test_mode = 0`: giải mã đầy đủ 16 ký tự `0..9, A, b, C, d, E, F` bằng `assign`.
2. Viết Testbench kiểm chứng toàn bộ 16 ký tự ở các chế độ hoạt động.

#### Bài 4.7: Bộ so sánh có dấu & không dấu tham số hóa `WIDTH`
1. Độ rộng bus cá nhân: $W = 4 + (D_2 \bmod 5) \in \{4..8\}$.
2. Thiết kế module `<MSSV>_comp_multi #(parameter WIDTH = 4)` nhận `i_a`, `i_b`, và chân chọn chế độ `i_is_signed`:
   - Khi `i_is_signed = 0`: so sánh không dấu xuất 3 cờ (`o_eq`, `o_gt`, `o_lt`).
   - Khi `i_is_signed = 1`: so sánh có dấu bù 2 bằng ép kiểu `$signed()`.
   - Xuất thêm tín hiệu khoảng cách chênh lệch `o_diff_abs = o_gt ? (i_a - i_b) : (i_b - i_a)`.
3. Viết Testbench kiểm tra các trường hợp biên $-2^{W-1}$, $2^{W-1}-1$, $0$ và các cặp có cùng mẫu bit nhưng cho kết quả khác nhau giữa hai chế độ `signed`/`unsigned`.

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
   - Thực hiện phép quay vòng phải (Rotate Right) nếu $D_0$ chẵn, hoặc dịch logic trái (Shift Left) nếu $D_0$ lẻ (lưu ý đây là hai phép biến đổi khác nhau về cách xử lý các bit đẩy ra).
3. Viết Testbench kiểm tra đầy đủ mọi giá trị độ dịch từ `0` đến `W - 1`, đặc biệt xác nhận đúng hai ca biên dịch `0` bit và dịch `W - 1` bit.

#### Bài 4.10: Mở rộng Lõi MCU ALU 4-bit tích hợp hiển thị BCD Decimal và Hex
Nâng cấp từ Dự án ở Ví dụ 4.4 (`ex04_style_compare_and_mcu_alu_7seg.v`):
1. Thiết kế module đỉnh `<MSSV>_mcu_alu_system` gồm lõi 8 phép toán kết hợp hiển thị:
   - Bổ sung chân chuyển chế độ hiển thị `i_bcd_mode`: khi `i_bcd_mode = 0`, hiển thị 2 chữ số Hex (`00..FF`); khi `i_bcd_mode = 1` và kết quả $\le 99$, hiển thị số thập phân 2 chữ số (`o_res / 10` và `o_res % 10`). Nếu kết quả $> 99$ ở chế độ BCD, hiển thị ký tự cảnh báo lỗi `"Er"`.
   - Bổ sung tham số `parameter EN_MUL_DIV = 1` và dùng `generate if` để khi `EN_MUL_DIV = 0`, mạch tự động loại bỏ phần cứng nhân/chia nhằm tiết kiệm diện tích.
2. Phân tách rõ phần **bắt buộc** (tích hợp chế độ hiển thị Hex/BCD và cảnh báo `"Er"`) với phần **nâng cao/mở rộng** (tùy chọn `generate if (EN_MUL_DIV)` lược bỏ nhân/chia); viết Testbench quét vét cạn 2048 tổ hợp ngõ vào cho cấu hình chuẩn, xác nhận cờ báo và trạng thái LED 7 đoạn hoạt động chính xác.

---

### Phần C: Câu hỏi Phân tích mã nguồn và Suy luận Dạng sóng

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
3. Nếu trong Testbench (`tb_top`) khởi tạo thực thể này với tên `u_dut`, muốn quan sát dây trung gian `w_xor_out` của bước lặp `k = 2` (ứng với bit ngõ ra `o_y[0]`), cần viết Tên đường dẫn phân cấp (Hierarchical Name) như thế nào?
