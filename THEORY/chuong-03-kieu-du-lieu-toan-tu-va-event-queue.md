# Chương 3. Kiểu Dữ liệu, Hệ thống Toán tử & Mô hình Sự kiện Mô phỏng

> **Mục tiêu Chương 3:** Sau khi hoàn thành chương này, người học có thể:
> 1. Giải thích và vận dụng quy tắc từ vựng, tính phân biệt chữ hoa/chữ thường (*case-sensitivity*) và kỷ luật an toàn với chỉ thị `` `default_nettype none `` trong thiết kế vi mạch (**IC** — *Integrated Circuit*).
> 2. Trình bày bản chất hệ logic bốn trạng thái (`0`, `1`, `x`, `z`), áp dụng quy tắc viết hằng số không lỗi cắt bit, phân biệt rạch ròi nhóm đường dây (`wire`, `wor`, `wand`) với nhóm biến (`reg`, `integer`, `real`, `time`), chuỗi **ASCII** và mảng đa chiều chuẩn Verilog-2001.
> 3. Vận dụng hệ thống toán tử RTL (*Register Transfer Level*) gồm toán tử rút gọn (*Reduction*), dịch bit số học/logic, phép ghép–lặp chuỗi, thứ tự ưu tiên và phòng tránh hai lỗi vi mạch thường gặp: lệch độ rộng biểu thức tự xác định và mất dấu khi trộn `signed`/`unsigned`.
> 4. Mô tả cơ chế vận hành bốn vùng của Hàng đợi Sự kiện Phân tầng (*Stratified Event Queue*) chuẩn IEEE 1364 để giải thích thứ tự thực thi trong trình mô phỏng.


> **Thời lượng dự kiến:** **4 giờ lên lớp / 8 giờ tự học** *(trong khung 40 giờ lý thuyết toàn học phần; Mục 3.7 Hàng đợi Sự kiện là phần xem trước chuẩn bị trực tiếp cho Chương 6)*.
---

## 3.1. Cú pháp Cơ sở & Kỷ luật Khai báo An toàn

> **Mục tiêu mục 3.1:** Giải thích và vận dụng quy tắc đặt tên định danh, từ khóa và chỉ thị `` `default_nettype none `` để chặn lỗi sinh dây ngầm định.

### 3.1.1. Định danh (`Identifier`) và Tính phân biệt chữ hoa/chữ thường
**Định danh** là tên do người thiết kế đặt cho `module`, cổng giao tiếp, dây dẫn, biến, tham số hoặc nhãn khối. Trong chuẩn **IEEE 1364**, định danh tuân theo bốn quy tắc cú pháp:
1. Chỉ được chứa chữ cái (`a–z`, `A–Z`), chữ số (`0–9`), dấu gạch dưới (`_`) và ký hiệu đô-la (`$`).
2. Ký tự đầu tiên bắt buộc là **chữ cái** hoặc **dấu gạch dưới `_`**; không được bắt đầu bằng chữ số hoặc dấu `$` (ký hiệu `$` đứng đầu được dành riêng cho các tác vụ hệ thống như `$display`, `$finish`).
3. Không được chứa khoảng trắng và không được trùng với từ khóa dành riêng của ngôn ngữ (như `module`, `wire`, `reg`, `input`).
4. **Verilog phân biệt chặt chẽ chữ hoa và chữ thường (*case-sensitive*):** Ba định danh `clk`, `Clk` và `CLK` là **ba tín hiệu hoàn toàn khác nhau**; các từ khóa bắt buộc viết chữ thường (`module`, `endmodule`, `begin`, `end`). Các từ khóa viết hoa chữ cái đầu như `Endmodule`, `End` đều bị trình biên dịch chuẩn báo lỗi cú pháp ngay lập tức.

> **Lưu ý về định danh thoát (*Escaped Identifier*):** Khi cần đặt tên chứa ký tự đặc biệt (như `-`, `.`, `*`, thường sinh ra tự động trong tệp **Netlist** sau tổng hợp), chuẩn Verilog cho phép bắt đầu bằng dấu gạch chéo ngược `\` và kết thúc bằng một khoảng trắng (ví dụ `\bus_a+b `). Trong mã RTL tự viết, không dùng dạng này để đảm bảo tính rõ ràng.

<table align="center">
  <thead>
    <tr>
      <th align="center">Đối tượng đặt tên</th>
      <th align="center">Quy ước khuyến nghị (IC Coding Convention)</th>
      <th align="center">Ví dụ chuẩn hóa</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td align="left"><strong>Cổng vào / Cổng ra</strong></td>
      <td align="justify">Dùng tiền tố <code>i_</code> cho ngõ vào, <code>o_</code> cho ngõ ra (hoặc hậu tố <code>_i</code>/<code>_o</code>).</td>
      <td align="center"><code>i_clk</code>, <code>i_data</code>, <code>o_sum</code></td>
    </tr>
    <tr>
      <td align="left"><strong>Tín hiệu tác động mức thấp</strong></td>
      <td align="justify">Thêm hậu tố <code>_n</code> (active-low) để nhận diện tín hiệu kích hoạt ở mức logic 0.</td>
      <td align="center"><code>i_rst_n</code>, <code>o_cs_n</code>, <code>w_we_n</code></td>
    </tr>
    <tr>
      <td align="left"><strong>Dây nối &amp; Biến nội bộ</strong></td>
      <td align="justify">Dùng tiền tố <code>w_</code> cho đường dây <code>wire</code> tổ hợp và <code>r_</code> cho thanh ghi <code>reg</code> (Flip-Flop).</td>
      <td align="center"><code>w_sum1</code>, <code>w_carry1</code>, <code>r_cnt</code></td>
    </tr>
    <tr>
      <td align="left"><strong>Tham số &amp; Hằng số</strong></td>
      <td align="justify">Viết toàn bộ bằng chữ IN HOA (<code>UPPER_SNAKE_CASE</code>) cho <code>parameter</code>, <code>localparam</code> và macro <code>`define</code>.</td>
      <td align="center"><code>WIDTH</code>, <code>IDLE_ST</code>, <code>MAX_DEPTH</code></td>
    </tr>
    <tr>
      <td align="left"><strong>Thực thể, Testbench &amp; Khối lặp</strong></td>
      <td align="justify">Dùng tiền tố <code>u_</code> cho thực thể module con (instance), <code>tb_</code> cho Testbench và <code>g_</code> (hoặc <code>gen_</code>) cho nhãn khối <code>generate</code>.</td>
      <td align="center"><code>u_add4</code>, <code>tb_ex01</code>, <code>g_bit</code></td>
    </tr>
  </tbody>
</table>

<p align="center"><em>Bảng 3.1: Quy ước đặt tên tín hiệu chuẩn trong dự án thiết kế vi mạch RTL.</em></p>

### 3.1.2. Từ khóa (`Keywords`) và Chuyển tiếp Verilog-1995 → Verilog-2001
**Từ khóa** là tập các từ vựng được ngôn ngữ định nghĩa sẵn để mô tả cấu trúc phần cứng và luồng điều khiển (mọi từ khóa đều viết bằng chữ thường). Bản nâng cấp **IEEE 1364-2001 (Verilog-2001)** đã khắc phục triệt để các hạn chế của **Verilog-1995** (cho phép khai báo cổng kiểu **ANSI** / *ANSI-style* ngay tại tiêu đề module, hỗ trợ mảng đa chiều, bổ sung từ khóa `signed` và danh sách nhạy `@(*)`).

<p align="center"><img src="assets/ch03/fig03_01_verilog_keywords.png" alt="Danh sách các từ khóa thông dụng trong Verilog HDL" width="460"/></p>
<p align="center"><em>Hình 3.1: Các từ khóa thường gặp trong ngôn ngữ mô tả phần cứng Verilog.</em></p>

<p align="center"><img src="assets/ch03/fig03_02_v95_vs_v2001.png" alt="So sánh tính năng mở rộng từ Verilog-1995 lên Verilog-2001" width="600"/></p>
<p align="center"><em>Hình 3.2: Các tính năng bổ sung cốt lõi từ chuẩn Verilog-1995 lên Verilog-2001.</em></p>

### 3.1.3. Chú thích (`Comments`) và Khung tiêu đề tệp chuẩn
- **Chú thích một dòng (`//`):** mọi ký tự từ `//` đến hết dòng là chú thích (`wire i_rst_n; // Reset muc thap`).
- **Chú thích nhiều dòng (`/* ... */`):** dùng cho phần giải thích đầu tệp; lưu ý **không được lồng** hai khối chú thích `/* ... /* ... */ ... */`.

```verilog
`timescale 1ns/1ps
`default_nettype none
/* ============================================================================
 * Module   : uart_tx_ctrl
 * Chuc nang: Dong goi va truyen khung du lieu noi tiep 8-bit (kem Parity)
 * Chuan    : Verilog-2001 (IEEE 1364-2001) - Chu thich ASCII chuan da nen tang
 * ============================================================================ */
module uart_tx_ctrl #(
    parameter BAUD_DIV = 104        // Tham so chia tan so xung nhip
) (
    input  wire       i_clk,        // Xung nhip he thong
    input  wire       i_rst_n,      // Reset tac dong muc thap (_n)
    input  wire       i_tx_start,   // Tin hieu bat dau truyen
    input  wire [7:0] i_tx_byte,    // Byte du lieu ngo vao
    output reg        o_tx_busy,    // Co bao trang thai ban
    output wire       o_tx_serial   // Ngo ra noi tiep
);
    // Than module thiet ke RTL
endmodule
`default_nettype wire
```

### 3.1.4. Chỉ thị bảo vệ khai báo dây dẫn: `` `default_nettype none ``
Theo mặc định của chuẩn Verilog, khi gặp một tên dây chưa từng được khai báo xuất hiện ở **cổng kết nối module con** (`.port(ten_chua_khai_bao)`) hoặc **vế trái lệnh `assign`**, trình biên dịch tự động tạo ngầm một dây dẫn **1-bit kiểu `wire`** (*Implicit Net Declaration*). Cơ chế này rất nguy hiểm: nếu người thiết kế gõ nhầm tên một bus nhiều bit, trình biên dịch vẫn báo thành công (`Errors: 0`), làm bus bị cắt cụt về 1 bit khiến mạch chạy sai chức năng mà rất khó dò tìm trên giản đồ sóng.

Kỷ luật thiết kế RTL an toàn áp dụng cặp chỉ thị sau:
- **Đầu tệp — đặt `` `default_nettype none ``:** Vô hiệu hóa việc tự tạo dây ngầm định; mọi tín hiệu chưa khai báo tường minh đều bị báo lỗi biên dịch dừng ngay lập tức.
- **Cuối tệp — đặt `` `default_nettype wire ``:** Khôi phục lại chế độ mặc định sau `endmodule` để không ảnh hưởng đến các tệp thư viện IP khác trong dự án.

```verilog
// Có `default_nettype none -> ModelSim dừng và báo lỗi chính tả ngay lập tức:
`default_nettype none
module top_guarded (input wire [3:0] i_bus, output wire [3:0] o_bus);
    wire [3:0] w_inv_bus;
    inv1 u0 (.a(i_bus[0]), .y(w_inv));  // Lỗi: w_inv chưa được khai báo
    assign w_tmp_typo = &i_bus;         // Lỗi: w_tmp_typo chưa được khai báo
    assign o_bus = w_inv_bus;
endmodule
`default_nettype wire
```

Trong các dự án thiết kế vi mạch, việc thiếu `` `default_nettype none `` là nguyên nhân phổ biến gây ra các lỗi ngầm (*silent bugs*) do tạo dây 1-bit ngoài ý muốn. Toàn bộ mã nguồn chuẩn của giáo trình từ Chương 1 đến Chương 9 (bao gồm `src/lib/`) đều bọc nhất quán cặp chỉ thị `` `default_nettype none `` và `` `default_nettype wire `` ở đầu và cuối mỗi tệp.

> [!NOTE]
> **Ô Tự Kiểm Tra 3.1:**
> 1. Hai định danh `Data_bus` và `DATA_BUS` trong Verilog có trỏ đến cùng một đường dây không? Vì sao?
> 2. Điều gì xảy ra nếu viết nhầm tên dây nối ở vế trái lệnh `assign` khi tệp mã nguồn KHÔNG có chỉ thị `` `default_nettype none ``?
>
> *Đáp án gợi ý:* (1) Không, vì Verilog phân biệt chữ hoa/thường; (2) Trình biên dịch tự tạo một dây `wire` ngầm định 1 bit, che giấu lỗi đánh máy và gây sai lệch độ rộng bus.

---

## 3.2. Hệ Logic Bốn Giá trị & Biểu diễn Hằng số

> **Mục tiêu mục 3.2:** Hiểu bản chất vật lý của bốn giá trị logic; giải thích và vận dụng cú pháp biểu diễn hằng số có kích thước, số âm bù 2 và cách mở rộng bit an toàn.

### 3.2.1. Bản chất phần cứng của 0, 1, X (Unknown) và Z (High-Z)
Trong mạch điện tử số và môi trường mô phỏng vi mạch, mỗi bit mang một trong bốn trạng thái logic:

<div align="center">

| Ký hiệu | Tên gọi | Ý nghĩa vật lý trong phần cứng &amp; mô phỏng |
| :---: | :--- | :--- |
| `0` | Logic thấp (*Low*) | Mức điện áp thấp (`GND` / 0 V) hoặc điều kiện sai (*False*). |
| `1` | Logic cao (*High*) | Mức điện áp nguồn (`VDD`) hoặc điều kiện đúng (*True*). |
| `x` / `X` | Bất định (*Unknown*) | Trạng thái mô phỏng khi chưa khởi tạo (Flip-Flop trước khi có Reset), hoặc **xung đột nguồn lái** (hai cổng logic cùng kéo một đường dây về `0` và `1` đối kháng). |
| `z` / `Z` | Trở kháng cao (*High-Z*) | Trạng thái ngắt kết nối vật lý (cổng ra bộ đệm ba trạng thái bị khóa). |

<p align="center"><em>Bảng 3.2: Hệ bốn giá trị logic cơ bản trong Verilog.</em></p>

</div>

<p align="center"><img src="assets/ch03/fig03_03_four_value_logic.png" alt="Minh họa dạng sóng bốn mức logic 0, 1, X, Z" width="560"/></p>
<p align="center"><em>Hình 3.3: Minh họa dạng sóng của bốn trạng thái logic <code>0</code>, <code>1</code>, <code>X</code> và <code>Z</code> trong trình mô phỏng.</em></p>

**Lưu ý vật lý vi mạch về trạng thái `Z`:** Trong mô phỏng, một cổng `input` chưa được nối có thể nhận giá trị `z`. Tuy nhiên, trên **phần cứng silicon CMOS thực tế**, không nên để chân vào ở trạng thái thả nổi (*floating*), vì cực cổng MOSFET thả nổi có thể tích lũy điện tích tĩnh trôi vào vùng điện áp ngưỡng ($V_{th}$), kích dẫn đồng thời cả transistor PMOS và NMOS, gây dòng rò xuyên qua lớn làm nóng hoặc hư hỏng chip.

### 3.2.2. Biểu diễn hằng số (`Integer Constants` / `Literals`)
Cú pháp chuẩn của một hằng số nguyên trong Verilog-2001:

$$
\text{[dấu]}\ \text{[kích thước]}\ '\text{[s]}\ \langle\text{cơ số}\rangle\ \langle\text{giá trị}\rangle
$$

Dấu gạch dưới `_` được phép chèn tùy ý giữa các chữ số để tăng tính dễ đọc (ví dụ `16'h1F_A0`):

<p align="center"><img src="assets/ch03/fig03_07_literal_anatomy.png" alt="Phân tích cú pháp hằng số Verilog-2001 và các quy tắc mở rộng, cắt bit, số âm" width="680"/></p>
<p align="center"><em>Hình 3.4: Cấu trúc hằng số Verilog-2001, quy tắc điền bit bên trái, cắt bit tràn và biểu diễn số âm có dấu.</em></p>

1. **Hằng số có kích thước (*Sized*):** Trình biên dịch tạo chính xác số bit quy định bởi `kích_thước`. Nếu giá trị viết vượt quá kích thước, các bit cao bên trái bị cắt bỏ:
   - `4'd9` → `4'b1001` (đủ 4 bit).
   - `4'd19` → giá trị 19 là `5'b10011`, bị cắt mất bit cao còn `4'b0011` (tương đương 3).
2. **Hằng số không có kích thước (*Unsized*):** Bỏ trống phần kích thước (như `1`, `'b1`, `'hA0`), chuẩn IEEE 1364 quy định độ rộng **tối thiểu 32 bit** (thường là 32 bit, tùy trình biên dịch):
   - `1` (số nguyên trần không có nháy `'`) là số có dấu (`signed`), rộng tối thiểu 32 bit.
   - `'b1` là số không dấu (`unsigned`), rộng tối thiểu 32 bit.
3. **Quy tắc điền bit mở rộng bên trái:** Khi số lượng bit biểu diễn ít hơn kích thước khai báo, bit cao nhất bên trái (**MSB**) quyết định giá trị điền:
   - Nếu MSB là `0` hoặc `1`: điền số `0` bên trái (`8'b101` → `8'b0000_0101`).
   - Nếu MSB là `x` hoặc `z`: điền tương ứng `x` hoặc `z` (`4'bx1` → `4'bxxx1`; `8'bz1` → `8'bzzzz_zzz1`; `8'hz` → `8'bzzzz_zzzz`).
4. **Hằng số có dấu âm:** Đặt dấu trừ `-` ở phía trước kích thước (`-6'sd9`) hoặc biểu diễn mã bù 2 có ký tự `'s` (`6'sb11_0111 = -9`). Không nên đặt dấu trừ sau dấu nháy như `8'd-4` (sai cú pháp).

```verilog
reg        [3:0] r_baud_cnt;
reg signed [7:0] r_temp_c;      // Nhiet do cam bien (-128 .. +127 do C)
wire             w_freeze_alarm;

// Viet dung: hang so khop kich thuoc 4 bit (hoac 1'b1 khi tham so hoa)
always @(posedge i_clk or negedge i_rst_n) begin
    if (!i_rst_n) r_baud_cnt <= 4'd0;
    else          r_baud_cnt <= r_baud_cnt + 4'd1;
end

// So sanh nguong am: dung hang so co dau (-8'sd5); tranh tuyet doi dang khong dau -8'd5!
// (Luu y: so nguyen tran -5 la 32-bit signed van so sanh dung, nhung -8'sd5 khop ro do rong 8 bit)
assign w_freeze_alarm = (r_temp_c < -8'sd5);
```

> [!NOTE]
> **Ô Tự Kiểm Tra 3.2:**
> 1. Giá trị của biểu thức `4'b1011` sau khi được gán vào thanh ghi `reg [7:0] r_val;` là bao nhiêu?
> 2. Sự khác biệt giữa hai hằng số `6'b11_0111` và `6'sb11_0111` là gì?
>
> *Đáp án gợi ý:* (1) `8'b0000_1011` (điền 4 bit `0` vào bên trái); (2) `6'b11_0111` là số không dấu có giá trị $+55$; `6'sb11_0111` là số có dấu bù 2 mang giá trị âm $-9$.

---

## 3.3. Bản chất Phần cứng của Kiểu Dữ liệu: Net vs Variable

> **Mục tiêu mục 3.3:** Phân biệt rõ bản chất phần cứng giữa kiểu đường dây (`Net`) và kiểu biến thủ tục (`Variable`), hiểu khi nào `reg` tổng hợp thành dây dẫn, khi nào suy diễn ra Flip-Flop.

### 3.3.1. Nhóm đường dây (`Net`: `wire`, `wor`, `wand`)
Đường dây **không có khả năng lưu trữ trạng thái**. Giá trị trên đường dây luôn phản ánh liên tục trạng thái được điều khiển từ nguồn lái (*driver*):
- `wire`: Kiểu kết nối tiêu chuẩn trong vi mạch ASIC/FPGA. Một đường dây có thể được lái bởi cổng logic nguyên thủy, lệnh gán liên tục `assign`, hoặc nối từ cổng `output` của module con.
- `wor` (*Wired-OR*) và `wand` (*Wired-AND*): Dùng để mô hình hóa đường dây đấu chung kiểu cực thu hở / cực máng hở (*open-collector* / *open-drain*) nơi phần cứng tự thực hiện phép OR hoặc AND vật lý khi nhiều nguồn cùng lái. Trong thiết kế RTL hiện đại, các kiểu này ít dùng; sử dụng cổng logic `|` hoặc `&` tường minh.

<p align="center"><img src="assets/ch03/fig03_04_net_interconnect.png" alt="Mô hình đường dây net liên kết giữa các phần tử logic" width="440"/></p>
<p align="center"><em>Hình 3.5a: Đường dây kiểu <code>net</code> đóng vai trò liên kết vật lý truyền dẫn liên tục giữa các khối logic.</em></p>

<p align="center"><img src="assets/ch03/fig03_05_wire_vector.png" alt="Minh họa khai báo đường dây wire và bus vector" width="560"/></p>
<p align="center"><em>Hình 3.5b: Minh họa đường dây đơn <code>wire</code> và bus vector nhiều bit.</em></p>

### 3.3.2. Nhóm biến thủ tục (`Variable`: `reg`, `integer`, `time`, `real`)
Biến thủ tục **giữ nguyên giá trị được gán** bên trong các khối thủ tục `always` hoặc `initial` cho đến khi có một phép gán mới xảy ra:
- `reg`: Biến lưu trữ tổng quát, mặc định là **không dấu (`unsigned`)** trừ khi khai báo thêm `signed` (`reg signed [7:0] r_val;`).
- `integer`: Biến số nguyên **cố định 32-bit có dấu (`signed`)**, chủ yếu dùng làm biến đếm cho vòng lặp `for` lúc sinh phần cứng. Kiểu `integer` có độ rộng cố định 32-bit và cú pháp Verilog không cho phép khai báo thêm khoảng bit `[MSB:LSB]` (ví dụ `integer [15:0] x;` là sai cú pháp).
- `time`: Biến **64-bit không dấu**, lưu trữ thời gian mô phỏng trả về từ `$time` trong Testbench (không tổng hợp được).
- `real`: Biến dấu phẩy động 64-bit IEEE 754, chỉ dùng trong mô phỏng hoặc tính toán giá trị tham số lúc biên dịch (không tổng hợp thành phần cứng).

<p align="center"><img src="assets/ch03/fig03_06_reg_vectors.png" alt="Minh họa khai báo biến reg và vector dữ liệu" width="560"/></p>
<p align="center"><em>Hình 3.5c: Minh họa biến thủ tục <code>reg</code> dạng vô hướng và vector nhiều bit.</em></p>

<table align="center">
  <thead>
    <tr>
      <th align="center">Đặc điểm</th>
      <th align="center">Kiểu đường dây <code>wire</code></th>
      <th align="center">Kiểu biến thủ tục <code>reg</code></th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td align="left"><strong>Bản chất ngôn ngữ</strong></td>
      <td align="center">Net (kết nối vật lý)</td>
      <td align="center">Variable (biến lưu trữ thủ tục)</td>
    </tr>
    <tr>
      <td align="left"><strong>Phương thức gán giá trị</strong></td>
      <td align="justify">Gán liên tục qua <code>assign</code> hoặc nối từ ngõ ra cổng/module con.</td>
      <td align="justify">Gán thủ tục trong thân khối <code>always</code> hoặc <code>initial</code>.</td>
    </tr>
    <tr>
      <td align="left"><strong>Có nhất thiết tạo Flip-Flop?</strong></td>
      <td align="center"><strong>Không</strong> (luôn là dây dẫn)</td>
      <td align="justify"><strong>Không nhất thiết:</strong> phụ thuộc vào danh sách độ nhạy và cấu trúc rẽ nhánh của khối <code>always</code>.</td>
    </tr>
    <tr>
      <td align="left"><strong>Mô tả mạch tổ hợp</strong></td>
      <td align="justify">Được (dùng với lệnh <code>assign</code>).</td>
      <td align="justify">Được (khi dùng trong <code>always @(*)</code> và gán đủ mọi nhánh).</td>
    </tr>
    <tr>
      <td align="left"><strong>Mô tả mạch tuần tự</strong></td>
      <td align="justify">Làm dây kết nối trung gian giữa các tầng thanh ghi.</td>
      <td align="justify">Bắt buộc dùng (trong <code>always @(posedge clk ...)</code>).</td>
    </tr>
  </tbody>
</table>

<p align="center"><em>Bảng 3.3: Đối chiếu bản chất ngôn ngữ giữa kiểu dữ liệu <code>wire</code> và <code>reg</code>.</em></p>

| Cách khai báo và sử dụng | Phần cứng có thể suy diễn |
| :--- | :--- |
| `reg` được gán trong `always @(*)`, đủ mọi nhánh | **Logic tổ hợp** |
| `reg` được gán trong `always @(*)`, thiếu nhánh | **Latch** (phần tử nhớ nhạy mức) |
| `reg` được gán trong `always @(posedge clk)` | **Flip-Flop** (phần tử nhớ theo cạnh) |
| `wire` được gán bằng `assign` | **Logic tổ hợp hoặc kết nối dây** |

<p align="center"><em>Bảng 3.3b: Bảng ánh xạ suy diễn phần cứng từ cách khai báo và sử dụng <code>wire</code> / <code>reg</code> (phân loại <code>Net</code>/<code>Variable</code> là theo ngữ nghĩa ngôn ngữ, không phải phân loại trực tiếp theo linh kiện vật lý).</em></p>

> [!NOTE]
> **Ô Tự Kiểm Tra 3.3:**
> 1. Có thể sử dụng lệnh gán `assign o_y = i_a & i_b;` khi `o_y` được khai báo là `output reg o_y;` không?
> 2. Khai báo `reg [7:0] r_data;` trong khối `always @(*)` có tự động tạo ra 8 Flip-Flop không?
>
> *Đáp án gợi ý:* (1) Không, vế trái của lệnh `assign` bắt buộc phải là kiểu `wire`/`net`; (2) Không, trong `always @(*)` nếu gán đầy đủ giá trị ở mọi nhánh rẽ, công cụ tổng hợp sẽ ánh xạ thành mạch tổ hợp thuần túy (cổng logic hoặc MUX).

---

## 3.4. Cấu trúc Dữ liệu Phức hợp: Vector, Mảng & Khởi tạo Bộ nhớ

> **Mục tiêu mục 3.4:** Áp dụng khai báo vector, trích lát bit trượt, tổ chức mảng 1D/2D chuẩn Verilog-2001 và phân biệt `parameter` với `localparam`.

### 3.4.1. Vô hướng (`Scalar`), Vector và Cắt lát bit chỉ số trượt (`Indexed Part-Select`)
- **Tín hiệu 1-bit** là vô hướng (`wire w_en;`). Nhóm nhiều bit cùng tên là **vector**:
  - Dạng chuẩn theo **chỉ số giảm dần `[MSB:LSB]`**: `wire [3:0] n0;` (bit 3 là MSB có trọng số cao nhất, bit 0 là LSB có trọng số thấp nhất). Tránh gọi cách đánh số bit này là *Little-Endian* để không nhầm với thứ tự sắp xếp byte trong bộ nhớ.
- **Cắt lát bit cố định:** `n0[2:1]` trích ra 2 bit ở vị trí 2 và 1.
- **Cắt lát bit chỉ số trượt (*Indexed Part-Select*):** Khi vị trí cắt phụ thuộc vào một biến chỉ số `idx`, cú pháp `d1[idx+3 : idx]` bị báo lỗi vì độ rộng không phải hằng số biên dịch. Chuẩn Verilog-2001 cung cấp hai toán tử:
  - `[base_expr +: width]`: Bắt đầu từ bit `base_expr`, quét tăng lên đủ `width` bit.
  - `[base_expr -: width]`: Bắt đầu từ bit `base_expr`, quét giảm xuống đủ `width` bit.

```verilog
wire [31:0] w_pkt_data;    // Gói dữ liệu 32 bit
wire [1:0]  w_byte_sel;    // Chỉ số byte cần trích xuất (0, 1, 2, 3)
wire [7:0]  w_byte_out;

// Trích xuất đúng 8 bit từ vị trí w_byte_sel * 8:
// w_byte_sel = 0 -> w_pkt_data[0 +: 8] tương đương w_pkt_data[7:0]
// w_byte_sel = 1 -> w_pkt_data[8 +: 8] tương đương w_pkt_data[15:8]
assign w_byte_out = w_pkt_data[w_byte_sel * 8 +: 8];
```

<p align="center"><img src="assets/ch03/fig03_08_array_part_select.png" alt="Minh họa cắt lát bit chỉ số trượt +: và khối thanh ghi 2 chiều mem2d" width="680"/></p>
<p align="center"><em>Hình 3.6: Cơ chế cắt lát bit chỉ số trượt (<code>+: 8</code>) trên bus 32-bit và tổ chức khối thanh ghi 2 chiều <code>mem2d[0:1][0:3]</code>.</em></p>

### 3.4.2. Mảng 1 chiều, Mảng đa chiều & Chuỗi ký tự ASCII
- **Chuỗi ký tự (*String*):** Lưu trữ dưới dạng chuỗi byte ASCII 8 bit. Một chuỗi có $K$ ký tự yêu cầu vector kích thước đúng `reg [8*K-1:0]`. Chuỗi `"FPGA"` (4 ký tự) cần `reg [31:0]`, chuỗi `"Ch3"` cần `reg [23:0]`.
- **Mảng 1 chiều (Bộ nhớ RAM/ROM):** Khai báo theo cú pháp `reg [DATA_W-1:0] mem [0:DEPTH-1];`.
- **Mảng đa chiều (Verilog-2001):** Hỗ trợ nhiều chiều liên tiếp, ví dụ khối thanh ghi **hai bank** `reg [7:0] mem2d [0:1][0:3];` (2 bank $\times$ 4 ô nhớ $\times$ 8 bit). Luôn ghi rõ hai cận `[min:max]` theo cú pháp mảng Verilog-2001 (không viết tắt `[4]`).

### 3.4.3. Tham số cấu hình: `parameter` vs `localparam`

- `parameter`: Định nghĩa tham số có thể ghi đè từ module cha bằng `#(.PARAM(val))`.
- `localparam`: Hằng số nội bộ, **không thể bị ghi đè từ bên ngoài**. Dùng để tính toán các giá trị dẫn xuất từ `parameter` hoặc mã hóa trạng thái FSM.
- Hàm hệ thống `$clog2(N)` (chuẩn **IEEE 1364-2005 / Verilog-2005**): tính số nguyên trần của logarit cơ số 2 ngay lúc biên dịch để tự động ấn định độ rộng bit địa chỉ từ kích thước bộ nhớ (đã kiểm chứng biên dịch sạch `0 Errors, 0 Warnings` trên ModelSim 20.1 ngay cả với cờ `-vlog01compat -lint`).
- **Lưu ý ca biên:** Khi `DEPTH = 1`, hàm trả về `0` (gây khai báo bus âm `[-1:0]`), do đó cần bảo vệ bằng biểu thức điều kiện:

```verilog
parameter  integer DEPTH  = 64;
localparam integer ADDR_W = (DEPTH <= 1) ? 1 : $clog2(DEPTH); // DEPTH=64 -> ADDR_W=6
```

#### Ví dụ 3.1: Thiết kế khối thanh ghi 2 chiều 2x4 và kiểm chứng hằng số có dấu, chuỗi ASCII
Tệp `ex01_datatypes_literals_arrays.v` cài đặt khối thanh ghi 2 chiều `regfile_2x4_v2001`, còn phần kiểm chứng hằng số có dấu/không dấu và chuỗi ASCII nằm trong Testbench `tb_ex01_datatypes.v`:

```verilog
`timescale 1ns/1ps
`default_nettype none

module regfile_2x4_v2001 #(
    parameter WIDTH = 8
) (
    input  wire             i_clk,
    input  wire             i_rst_n,
    input  wire             i_we,
    input  wire             i_bank,
    input  wire [1:0]       i_addr,
    input  wire [WIDTH-1:0] i_wdata,
    output wire [WIDTH-1:0] o_rdata
);
    // Mang 2 chieu chuan Verilog-2001: 2 bank x 4 o nho x WIDTH bit
    reg [WIDTH-1:0] r_mem2d [0:1][0:3];
    integer i_bank_idx, i_elem_idx;

    always @(posedge i_clk or negedge i_rst_n) begin
        if (!i_rst_n) begin
            for (i_bank_idx = 0; i_bank_idx < 2; i_bank_idx = i_bank_idx + 1)
                for (i_elem_idx = 0; i_elem_idx < 4; i_elem_idx = i_elem_idx + 1)
                    r_mem2d[i_bank_idx][i_elem_idx] <= {WIDTH{1'b0}};
        end else if (i_we) begin
            r_mem2d[i_bank][i_addr] <= i_wdata;
        end
    end

    assign o_rdata = r_mem2d[i_bank][i_addr];
endmodule
`default_nettype wire
```

Trích đoạn kiểm chứng hằng số có dấu và chuỗi ký tự ASCII trong `tb_ex01_datatypes.v`:
```verilog
reg        [5:0] u_6b    = 6'b11_0111;   // Khong dau = +55
reg signed [5:0] s_6b    = 6'sb11_0111;  // Co dau bu 2 = -9
reg     [8*3-1:0] str_ch3 = "Ch3";       // 3 ky tu ASCII = 24'h436833
```

Kết quả mô phỏng trên ModelSim qua `tb_ex01_datatypes.v` (thống nhất xuất log chuẩn ASCII):
```text
=== KIEM CHUNG VI DU 3.1: KIEU DU LIEU, HANG SO & MANG 2D ===
6'b11_0111 (unsigned) = 55 | 6'sb11_0111 (signed) = -9
Chuoi 24-bit str_ch3  = "Ch3" (hex = 0x436833)
v_x == 4'b1x01 -> x | v_x === 4'b1x01 -> 1 | v_x === v_z -> 0
   62 ns | mem2d[1][0] = 0xa0 | PASS
   64 ns | mem2d[1][1] = 0xa1 | PASS
KET LUAN: Vi du 3.1 PASS (0 loi).
```

> [!NOTE]
> **Ô Tự Kiểm Tra 3.4:**
> 1. Bus `wire [15:0] w_data;` muốn trích xuất 4 bit bắt đầu từ vị trí `idx = 8` theo hướng giảm dần thì dùng cú pháp gì?
> 2. Sự khác nhau cơ bản giữa `parameter` và `localparam` là gì?
>
> *Đáp án gợi ý:* (1) `w_data[8 -: 4]`, tương đương `w_data[8:5]`; (2) `parameter` cho phép module cha ghi đè cấu hình lúc khởi tạo thực thể, `localparam` bị khóa cố định trong nội bộ module.

---

## 3.5. Hệ thống Toán tử RTL & Kỷ luật Tính toán Số học

> **Mục tiêu mục 3.5:** Giải thích và vận dụng các nhóm toán tử có thể tổng hợp, phân biệt `==` với `===`, áp dụng toán tử rút gọn, dịch số học `>>>` và phòng tránh hai lỗi tính toán vi mạch: mất bit tràn và sai dấu.

### 3.5.1. Toán tử Số học, Quan hệ & So sánh bằng (`==` vs `===`)
1. **Số học (`+`, `-`, `*`, `/`, `%`, `**`):** `+`, `-`, `*` tổng hợp trực tiếp thành bộ cộng, trừ, nhân phần cứng. Phép chia `/`, chia dư `%` và lũy thừa `**` **chỉ nên dùng với số chia là lũy thừa của 2** ($2^k$) hoặc dùng với hằng số tham số biên dịch để tránh suy diễn ra khối chia tổ hợp rất lớn kéo dài đường tới hạn (*Critical Path*).
2. **Quan hệ (`<`, `>`, `<=`, `>=`):** So sánh độ lớn hai toán hạng, trả về 1 bit (`1` hoặc `0`).
3. **So sánh bằng Logic (`==`, `!=`) vs So sánh Tuyệt đối (`===`, `!==`):**
   - **`==` và `!=` (Synthesizable):** Tổng hợp thành bộ so sánh tổ hợp phần cứng. Nếu một trong hai toán hạng chứa bit `x` hoặc `z`, kết quả trả về **`x`** (trong lệnh điều kiện `if`, trạng thái `x` bị xử lý như sai).
   - **`===` và `!==` (Simulation Only):** So sánh khớp chính xác cả 4 giá trị (`0`, `1`, `x`, `z`), luôn trả về dứt khoát `1` hoặc `0`. **Chỉ được dùng trong Testbench** để kiểm tra bắt lỗi tín hiệu thả nổi hoặc mất nguồn lái.

<div align="center">

| Toán hạng `a` | Toán hạng `b` | `a == b` (RTL) | `a === b` (Testbench) | Nhận xét phân biệt |
| :---: | :---: | :---: | :---: | :--- |
| `4'b1010` | `4'b1010` | `1` | `1` | Hai toán hạng khớp tuyệt đối mức 0/1. |
| `4'b1x01` | `4'b1x01` | `x` | `1` | `==` thấy `x` trả về bất định; `===` khớp đúng mẫu bit `x`. |
| `4'b1z11` | `4'b1011` | `x` | `0` | `===` phân biệt rạch ròi trạng thái trở kháng cao `z` khác mức `0`. |

<p align="center"><em>Bảng 3.4: Đối chiếu kết quả giữa phép so sánh bằng <code>==</code> và <code>===</code>.</em></p>

</div>

### 3.5.2. Toán tử Logic (`&&`, `||`, `!`) vs Toán tử Thao tác Bit (`~`, `&`, `|`, `^`, `~^`)
- **Toán tử Logic (`!`, `&&`, `||`):** Đánh giá **toàn bộ giá trị** của toán hạng (khác 0 là Đúng, bằng 0 là Sai), luôn cho ra kết quả **1 bit duy nhất**.
- **Toán tử Thao tác Bit (*Bitwise*):** Thực hiện phép toán logic độc lập song song trên **từng cặp bit tương ứng** có cùng trọng số của hai vector.

```verilog
wire [3:0] a = 4'b0100;
wire [3:0] b = 4'b0010;

wire w_log_and = a && b; // Kết quả = 1'b1 (vì cả a khác 0 và b khác 0)
wire [3:0] w_bit_and = a & b;  // Kết quả = 4'b0000 (từng cặp bit AND với nhau)
```

### 3.5.3. Toán tử Rút gọn (`Reduction Operators`)
Toán tử rút gọn nhận **một toán hạng vector**, thực hiện phép toán lũy kế qua toàn bộ các bit để trả về **kết quả 1 bit**:
- `&v`: Reduction AND — kiểm tra **tất cả các bit đều bằng 1** (ví dụ cờ báo toàn bộ thanh ghi mặt nạ sẵn sàng `all_ready = &w_rdy_vec`, hoặc bộ đếm chạm giá trị cực đại `cnt_max = &r_cnt`).
- `|v`: Reduction OR — kiểm tra **có ít nhất một bit bằng 1** (ngược lại: `~|v` báo cờ bằng không `is_zero`).
- `^v`: Reduction XOR — tính **bit chẵn lẻ (*Parity*)**, tổng hợp thành cây cổng XOR phân cấp.

```verilog
wire [7:0] w_byte;
wire       w_parity = ^w_byte;     // Parity chẵn: bằng 1 nếu số bit '1' là lẻ
wire       w_is_zero = ~|w_byte;   // Bằng 1 khi toàn bộ 8 bit đều là 0
```

### 3.5.4. Toán tử Dịch bit Logic (`<<`, `>>`) vs Dịch bit Số học (`<<<`, `>>>`)
- **Dịch logic (`<<`, `>>`):** Luôn chèn bit `0` vào các vị trí trống.
- **Dịch số học (`<<<`, `>>>`):** Dịch trái `<<<` hoạt động giống `<<`. Riêng **dịch phải số học (`>>>`) chỉ bảo toàn bit dấu (MSB)** khi **cả biểu thức (vế trái của `>>>`) mang kiểu `signed`** (nhân bản bit 1 ở phía trái khi số âm). **Lưu ý quan trọng:** Chỉ cần trong biểu thức đem dịch có **một toán hạng không dấu** (ví dụ `(s_val + u_off) >>> 2`) hoặc biến thiếu từ khóa `signed`, cả biểu thức lập tức bị ép về không dấu và `>>>` thoái hóa hoàn toàn thành dịch logic chèn `0`!

```verilog
input  wire signed [7:0] i_adc_raw;  // Ví dụ: -16 (8'b1111_0000)
output wire signed [7:0] o_div4;
assign o_div4 = i_adc_raw >>> 2;     // Cho -4 (8'b1111_1100). Nếu dùng >> sẽ cho ra +60!
```

### 3.5.5. Ghép chuỗi (`{}`), Lặp chuỗi (`{{}}`) & Mở rộng Dấu tường minh
- **Ghép chuỗi (`{A, B, C}`):** Nối các vector lại theo thứ tự từ trái sang phải.
- **Lặp chuỗi (`{N{A}}`):** Nhân bản tín hiệu `A` đúng `N` lần.
- Kỹ thuật **Mở rộng dấu (*Sign Extension*)**: Để cộng/trừ an toàn giữa các số có độ rộng khác nhau, mở rộng MSB của số ngắn bằng phép lặp:

```verilog
wire signed [3:0]  w_val4;          // Số có dấu 4 bit
wire signed [15:0] w_val16_clean;   // Mở rộng thành 16 bit
// Nhân bản bit dấu w_val4[3] thêm 12 lần lên phía trước:
assign w_val16_clean = {{12{w_val4[3]}}, w_val4};
```

<p align="center"><img src="assets/ch03/fig03_09_operators_hardware.png" alt="Cấu trúc phần cứng tổng hợp từ các toán tử Verilog" width="680"/></p>
<p align="center"><em>Hình 3.7: Cấu trúc phần cứng tổng hợp từ các toán tử rút gọn, dịch số học, ghép–lặp chuỗi và toán tử điều kiện trong Verilog-2001.</em></p>

### 3.5.6. Thứ tự Ưu tiên Toán tử & Hai Lỗi RTL Thường gặp (Bit-width & Signed/Unsigned)

Khi một biểu thức chứa nhiều toán tử mà thiếu dấu ngoặc đơn `()`, trình biên dịch đánh giá theo **thứ tự ưu tiên từ cao xuống thấp** (Bảng 3.4b):

<div align="center">

| Mức ưu tiên | Nhóm toán tử | Ký hiệu | Lỗi ưu tiên hay gặp nếu thiếu ngoặc `()` |
| :---: | :--- | :---: | :--- |
| **1 (Cao nhất)** | Một ngôi & Rút gọn | `+ - ! ~ & ~& \| ~\| ^ ~^` | Luôn gắn chặt toán hạng đứng ngay sau |
| **2** | Lũy thừa & Nhân / Chia | `**` rồi `* / %` | Tính trước cộng trừ |
| **3** | Cộng & Trừ | `+ -` | **`x << 1 + 2` bị hiểu là `x << (1 + 2)`** (dịch 3 bit, không phải `(x << 1) + 2`!) |
| **4** | Dịch bit | `<< >> <<< >>>` | Thấp hơn phép cộng `+`! |
| **5** | Quan hệ | `< <= > >=` | Trả về 1 bit |
| **6** | So sánh bằng | `== != === !==` | **Cao hơn bitwise `&`!** |
| **7** | Thao tác bit (*Bitwise*) | `&` → `^ ~^` → `\|` | **`a & b == c` bị hiểu là `a & (b == c)`**, KHÔNG phải `(a & b) == c`! |
| **8** | Logic ngắn mạch | `&&` → `\|\|` | Thấp hơn bitwise |
| **9 (Thấp nhất)** | Điều kiện 3 ngôi | `?:` | Kết hợp từ phải sang trái |

<p align="center"><em>Bảng 3.4b: Thứ tự ưu tiên toán tử chuẩn IEEE 1364-2001/2005 và hai lỗi ngoặc đơn thường gặp.</em></p>

</div>

> **Kỷ luật viết RTL an toàn:** Luôn dùng dấu ngoặc đơn tường minh cho mọi biểu thức hỗn hợp (ví dụ `((a & b) == c)` và `((x << 1) + 2)`) thay vì phụ thuộc trí nhớ bảng ưu tiên.

<p align="center"><img src="assets/ch03/fig03_10_rtl_errors_bitview.png" alt="Phân tích từng bit lỗi độ rộng tự xác định và lỗi trộn signed/unsigned trong Verilog-2001" width="680"/></p>
<p align="center"><em>Hình 3.8: Minh họa từng bit hai lỗi RTL thường gặp — cắt tràn biểu thức tự xác định <code>|(x4 + y4)</code> và ép kiểu không dấu khi trộn <code>signed</code>/<code>unsigned</code>.</em></p>

- **Quy trình 7 bước phân tích độ rộng bit và dấu (`signed`/`unsigned`) cho mọi biểu thức RTL:**
  1. Xác định độ rộng của từng toán hạng.
  2. Xác định thuộc tính `signed`/`unsigned` của từng toán hạng.
  3. Xác định quy tắc độ rộng biểu thức: phân biệt **biểu thức phụ thuộc ngữ cảnh** (*context-determined*, như `sum5 = a4 + b4;` xét cả độ rộng vế trái) và **biểu thức tự xác định** (*self-determined*, như `|(a4 + b4)` chỉ xét độ rộng toán hạng bên trong).
  4. Xác định độ rộng kết quả trung gian.
  5. Kiểm tra khả năng mất bit nhớ (*carry*) hoặc tràn số (*overflow*).
  6. Xác định phép mở rộng dấu (*sign-extension*) hay mở rộng bù `0` (*zero-extension*).
  7. Kiểm chứng kết quả bằng mô phỏng các ca biên.

1. **Lỗi 1 — Biểu thức tự xác định độ rộng (*Self-determined Expression*):**
   Trong phép gán `sum5 = a4 + b4;`, công cụ mở rộng phép cộng lên 5 bit theo biến đích vế trái. Tuy nhiên, khi đặt phép cộng bên trong toán tử rút gọn `|(a4 + b4)` hoặc bên trong dấu ghép `{a4 + b4}`, độ rộng của phép cộng bị tự bó hẹp đúng bằng độ rộng lớn nhất của toán hạng thành phần (**4 bit**), khiến bit nhớ bị cắt mất (`4'd15 + 4'd1` ra `4'b0000`, dẫn tới kết quả `0` thay vì `1`!).
   - *Cách phòng ngừa:* Chủ động mở rộng độ rộng trước khi thực hiện phép tính: `|({1'b0, a4} + {1'b0, b4})`.
2. **Lỗi 2 — Trộn lẫn biến có dấu (`signed`) và không dấu (`unsigned`):**
   Theo quy định của chuẩn IEEE 1364, **chỉ cần một toán hạng trong biểu thức là `unsigned`, toàn bộ biểu thức bị ép ngầm định sang phép tính không dấu**.
   - Biểu thức `(-4'sd3 < 4'd2)`: do `4'd2` không có dấu, `-4'sd3` (mã nhị phân `4'b1101` = 13) bị coi là số không dấu $13$. Phép so sánh $13 < 2$ cho ra kết quả `0` (Sai)!
   - *Cách phòng ngừa:* Luôn ép kiểu tường minh bằng `$signed({1'b0, u_val})`.

#### Ví dụ 3.2: Thiết kế bộ cộng 4-bit có dấu mở rộng 8-bit và phòng tránh lỗi tính toán RTL
Tệp `ex02_operators_alu_traps.v` kế thừa bộ cộng `adder_4bit` từ Chương 2 để thực nghiệm:

```verilog
`timescale 1ns/1ps
`default_nettype none

module signed_adder_inspector (
    input  wire signed [3:0] i_a,
    input  wire signed [3:0] i_b,
    input  wire              i_cin,
    output wire signed [3:0] o_sum4,
    output wire              o_cout,
    output wire signed [7:0] o_sum8_sext,
    output wire signed [7:0] o_sum8_asr1,
    output wire        [7:0] o_sum8_lsr1,
    output wire              o_red_and,
    output wire              o_red_or,
    output wire              o_red_xor
);
    wire [3:0] w_sum4_u;
    adder_4bit u_add4 (
        .i_a(i_a), .i_b(i_b), .i_cin(i_cin),
        .o_sum(w_sum4_u), .o_cout(o_cout)
    );

    assign o_sum4      = $signed(w_sum4_u);
    assign o_sum8_sext = $signed({{4{w_sum4_u[3]}}, w_sum4_u}); // Mở rộng dấu
    assign o_sum8_asr1 = o_sum8_sext >>> 1;                      // Dịch phải số học
    assign o_sum8_lsr1 = w_sum4_u >> 1;                         // Dịch phải logic
    assign o_red_and   = &w_sum4_u;
    assign o_red_or    = |w_sum4_u;
    assign o_red_xor   = ^w_sum4_u;
endmodule
`default_nettype wire
```

Kết quả mô phỏng trên ModelSim qua `tb_ex02_operators.v`:
```text
=== KIEM CHUNG VI DU 3.2: TOAN TU & LOI THUONG GAP SIGNED/WIDTH ===
a=-3, b=-3 -> sum4=-6 (1010), sext=-6 (11111010), asr1=-3 (11111101), red(&|^)=010
a=7, b=-8  -> sum4=-1 (1111), lsr1=00000111, red(&|^)=110
Loi tron signed/unsigned: (-3 < 2_unsigned) = 0 | Sua bang $signed({0,u}) = 1
Loi bit-width tu xac dinh: 4'd15 + 4'd1 -> trong |(x4+y4) bi cat 4-bit = 0
KET LUAN: Vi du 3.2 PASS (0 loi).
```

> [!NOTE]
> **Ô Tự Kiểm Tra 3.5:**
> 1. Cho `a = 4'b1100`. Kết quả của `&a`, `|a` và `^a` lần lượt là gì?
> 2. Tại sao biểu thức `(-3'sd2 < 3'd1)` lại trả về giá trị `0` (Sai) trong Verilog?
>
> *Đáp án gợi ý:* (1) `&a = 0`, `|a = 1`, `^a = 0`; (2) Do toán hạng `3'd1` không có dấu nên toàn bộ phép toán bị ép sang kiểu không dấu; số `-2` (`3'b110` = 6) bị so sánh thành $6 < 1$ (Sai). Lưu ý cú pháp đúng là `-3'sd2` (không viết `3'sd-2`).

---

## 3.6. Chỉ thị Biên dịch (`Compiler Directives`)

> **Mục tiêu mục 3.6:** Giải thích chức năng và vận dụng các chỉ thị tiền xử lý quan trọng: `` `timescale ``, `` `define ``, `` `ifdef `` và `` `include ``.

Mọi dòng lệnh bắt đầu bằng dấu nháy huyền (`` ` ``) là chỉ thị tiền xử lý cho trình biên dịch, không kết thúc bằng dấu chấm phẩy `;`:

<table align="center">
  <thead>
    <tr>
      <th align="center">Chỉ thị</th>
      <th align="center">Ví dụ cú pháp</th>
      <th align="center">Chức năng &amp; Kỷ luật Vi mạch</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td align="center"><code>`timescale</code></td>
      <td align="center"><code>`timescale 1ns/1ps</code></td>
      <td align="justify">Quy định <code>&lt;đơn vị thời gian&gt;/&lt;độ chính xác&gt;</code> cho bước trễ <code>#</code>. Phải đồng nhất giữa các tệp trong cùng một dự án mô phỏng.</td>
    </tr>
    <tr>
      <td align="center"><code>`define</code> / <code>`undef</code></td>
      <td align="center"><code>`define DATA_W 8</code></td>
      <td align="justify">Thay thế chuỗi văn bản toàn cục. Trong thiết kế module, nên ưu tiên dùng <code>parameter</code> để tránh xung đột tên macro giữa các khối.</td>
    </tr>
    <tr>
      <td align="center"><code>`ifdef</code> / <code>`else</code> / <code>`endif</code></td>
      <td align="center"><code>`ifdef SIM_MODE ... `endif</code></td>
      <td align="justify">Biên dịch có điều kiện: bật/tắt các đoạn mã gỡ lỗi hoặc chọn cấu hình FPGA vs ASIC từ lệnh biên dịch.</td>
    </tr>
    <tr>
      <td align="center"><code>`include</code></td>
      <td align="center"><code>`include "params.vh"</code></td>
      <td align="justify">Chèn nội dung tệp tiêu đề chứa tham số chung (đuôi <code>.vh</code>). Không nên dùng <code>`include</code> để chèn cả tệp chứa khai báo module.</td>
    </tr>
  </tbody>
</table>

<p align="center"><em>Bảng 3.5: Các chỉ thị biên dịch cốt lõi trong chuẩn Verilog-2001.</em></p>

---

## 3.7. Mô hình Hàng đợi Sự kiện Phân tầng (`Stratified Event Queue` — Xem trước cho Chương 6)

> [!NOTE]
> **Nội dung xem trước nâng cao:** Mục này giới thiệu cơ chế nền tảng của trình mô phỏng để giải thích `$display` so với `$strobe`; người học **khuyến nghị đọc lại mục này song hành khi học Chương 6** (cơ chế `=` vs `<=` và *Race Condition*).

> **Mục tiêu mục 3.7:** Giới thiệu cơ chế phần mềm mô phỏng xử lý tính đồng thời của phần cứng qua bốn vùng sự kiện; kiến thức này sẽ được khai thác trực tiếp để chứng minh cơ chế `=` vs `<=` và Race Condition ở đầu **Chương 6**.

### 3.7.1. Bốn vùng sự kiện chuẩn IEEE 1364
Để xử lý hàng nghìn khối logic phần cứng chạy song song trong cùng một bước thời gian mô phỏng $t$, trình mô phỏng (**Simulator**) chia thời gian $t$ thành **bốn vùng sự kiện tuần tự** *(Lưu ý: đây là mô hình Event Queue giản lược phục vụ Verilog cơ bản, không phải toàn bộ mô hình Event Queue mở rộng của SystemVerilog. Chuẩn Verilog `IEEE 1364` gọi vùng thứ tư là **Monitor Events**, còn **Postponed** là tên gọi tương đương trong SystemVerilog `IEEE 1800`. Đồng thời, **thứ tự thực thi giữa các tiến trình nằm cùng trong vùng Active không được bảo đảm cố định**, phụ thuộc từng trình mô phỏng)*:

<p align="center"><img src="assets/ch03/fig03_event_queue_4regions.png" alt="Mô hình Hàng đợi Sự kiện Phân tầng 4 vùng chuẩn IEEE 1364" width="780"/></p>
<p align="center"><em>Sơ đồ 4 vùng sự kiện trong Stratified Event Queue (IEEE 1364) cùng vòng lặp phản hồi Active ↔ NBA trong cùng mốc thời gian mô phỏng <code>t</code>.</em></p>

- **Vùng 1 (`Active`):** Thực thi lệnh gán liên tục `assign`, đánh giá vế phải (**RHS**) của các phép gán, thực thi phép gán chặn (`=`), và in kết quả bằng `$display`.
- **Vùng 2 (`Inactive`):** Xử lý các sự kiện có trễ `#0` (chỉ dùng minh họa thứ tự sự kiện; **không phải cách khắc phục Race Condition** và không viết `#0` trong RTL).
- **Vùng 3 (`NBA` — *Non-Blocking Assignment Update*):** Đồng loạt cập nhật giá trị vào vế trái (**LHS**) của tất cả phép gán không chặn `<=`. Khi một thanh ghi vừa đổi giá trị ở Vùng 3, trình mô phỏng **quay vòng trở lại Vùng 1 (`Active` lần 2)** để tính lại mọi câu lệnh `assign` và khối tổ hợp phụ thuộc vào thanh ghi đó (ví dụ dây `assign o_and = o_q1 & o_q2;` trong Ví dụ 3.3) cho đến khi toàn bộ mạch ổn định.
- **Vùng 4 (`Monitor Events` / `Postponed`):** Khi mọi vòng lặp Active–NBA trong bước thời gian `t` đã kết thúc hoàn toàn, các tác vụ `$strobe` và `$monitor` lấy mẫu giá trị ổn định cuối cùng để hiển thị lên màn hình.

> [!TIP]
> **Điểm kết nối kiến thức quan trọng:** 
> - Cơ chế tách rời giữa việc tính vế phải (Vùng 1) và cập nhật vế trái (Vùng 3) của toán tử `<=` chính là nền tảng giúp mạch tuần tự ở **Chương 6** triệt tiêu hiện tượng tranh chấp thời gian (*Race Condition*) giữa các Flip-Flop.
> - Trong Testbench ở **Chương 8**, sử dụng `$display` để xem giá trị tức thời ở Vùng 1 và dùng `$strobe` để xem giá trị chốt ổn định ở Vùng 4.

#### Ví dụ 3.3 (Xem trước cho Chương 6): Mạch dịch 2 tầng Flip-Flop và thứ tự cập nhật qua 4 vùng Event Queue
Mô-đun `pipe2_and_demo` (`ex03_event_queue_demo.v`) gồm 2 tầng Flip-Flop nối tiếp:

```verilog
`timescale 1ns/1ps
`default_nettype none

module pipe2_and_demo (
    input  wire i_clk,
    input  wire i_rst_n,
    input  wire i_din,
    output reg  o_q1,
    output reg  o_q2,
    output wire o_and
);
    always @(posedge i_clk or negedge i_rst_n) begin
        if (!i_rst_n) begin
            o_q1 <= 1'b0;
            o_q2 <= 1'b0;
        end else begin
            o_q1 <= i_din;
            o_q2 <= o_q1;
        end
    end

    assign o_and = o_q1 & o_q2;
endmodule
`default_nettype wire
```

Trong `tb_ex03_event_queue.v`, Testbench cấp `i_din = 1'b1` tại **cạnh xuống `t = 10 ns`** (trước cạnh lên `5 ns` để tránh *Race Condition* theo quy chuẩn Mục 2.7.3). Khi đến cạnh lên xung clock `t = 15 ns`, Testbench gọi đồng thời `$display` (Vùng 1), `#0 $display` (Vùng 2 — chỉ dùng minh họa hàng đợi, không dùng `#0` trong mã RTL hay Testbench sản xuất) và `$strobe` (Vùng 4):

```text
=== KIEM CHUNG VI DU 3.3: STRATIFIED EVENT QUEUE ===
   15 ns | [Vung 1 - Active   ] Chu ky 1: q1=0, q2=0, y_and=0
   15 ns | [Vung 2 - Inactive ] Chu ky 1: q1=0, q2=0, y_and=0
   15 ns | [Vung 4 - Postponed] Chu ky 1: q1=1, q2=0, y_and=0
   25 ns | [Vung 1 - Active   ] Chu ky 2: q1=1, q2=0, y_and=0
   25 ns | [Vung 4 - Postponed] Chu ky 2: q1=1, q2=1, y_and=1
KET LUAN: Vi du 3.3 PASS (0 loi).
```

<p align="center"><img src="assets/ch03/fig03_11_event_queue_timeline.png" alt="Dạng sóng pipe2_and_demo và diễn biến 4 vùng hàng đợi sự kiện tại t = 15 ns" width="680"/></p>
<p align="center"><em>Hình 3.9: Dạng sóng <code>pipe2_and_demo</code> và thứ tự cập nhật tín hiệu qua bốn vùng hàng đợi sự kiện tại mốc <code>t = 15 ns</code> (<code>i_din</code> đã ổn định từ cạnh xuống <code>10 ns</code>).</em></p>

Tại `t = 15 ns`, Vùng 1 chỉ mới đánh giá vế phải nên `$display` thấy `q1 = 0`. Sau khi Vùng 3 (`NBA`) cập nhật `o_q1 <= 1` (và ở mốc `25 ns` cập nhật `o_q2 <= 1`), trình mô phỏng quay lại **vòng Active thứ hai** để tính lại dây tổ hợp `assign o_and = o_q1 & o_q2;`, nhờ vậy `$strobe` ở Vùng 4 đọc được trạng thái cuối cùng đã ổn định (`q1=1, q2=1, y_and=1`).

#### Ví dụ 3.4: Thiết kế mạch chuyển đổi mã Binary ↔ Gray và BCD → Excess-3 bằng toán tử RTL
Tệp `ex04_code_converters_ops.v` minh họa ứng dụng tổng hợp của toán tử dịch (`>>`), rút gọn (`^`), so sánh (`>`) và cộng (`+`):
- **Binary ↔ Gray 4-bit:**
  ```verilog
  // Binary -> Gray:
  assign o_gray = i_bin ^ (i_bin >> 1);

  // Gray -> Binary dung toan tu rut gon XOR (^):
  assign o_bin[3] = i_gray[3];
  assign o_bin[2] = ^i_gray[3:2];
  assign o_bin[1] = ^i_gray[3:1];
  assign o_bin[0] = ^i_gray[3:0];
  ```
- **BCD (0..9) → Excess-3 kèm cờ báo lỗi cho 6 mã không hợp lệ (`4'd10 .. 4'd15`):**
  ```verilog
  module bcd_to_excess3 (
      input  wire [3:0] i_bcd,
      output wire [3:0] o_xs3,
      output wire       o_err
  );
      assign o_err = (i_bcd > 4'd9);              // 6 ma 10..15 khong hop le
      assign o_xs3 = o_err ? 4'hF : (i_bcd + 4'd3);
  endmodule
  ```

Mô phỏng vét cạn toàn bộ 16 tổ hợp trên ModelSim qua `tb_ex04_code_converters.v` xác nhận khớp 16/16 ca cho Binary ↔ Gray và kiểm tra đủ 10 mã BCD hợp lệ cùng 6 mã lỗi `o_err = 1` cho `bcd_to_excess3`.

> [!NOTE]
> **Ô Tự Kiểm Tra 3.7:**
> 1. Vế trái của phép gán không chặn `<=` được cập nhật giá trị ở vùng nào trong hàng đợi sự kiện?
> 2. Lệnh `$display` và lệnh `$strobe` cùng đặt tại một thời điểm mô phỏng thì lệnh nào đọc được giá trị sau cùng khi mạch đã ổn định?
>
> *Đáp án gợi ý:* (1) Vùng 3 (`NBA`); (2) Lệnh `$strobe` (thực thi ở Vùng 4 `Monitor Events` / `Postponed`).

---

## 3.8. Góc Thiết kế Vi Mạch: 6 Lỗi Dữ liệu & Toán tử Cần Tránh

| STT | Lỗi thường gặp | Nguyên nhân | Hậu quả | Cách khắc phục |
| :---: | :--- | :--- | :--- | :--- |
| **1** | Quên `` `default_nettype none `` | Cho phép khai báo dây ngầm định | Lỗi đánh máy tạo dây 1-bit cắt cụt bus mà không báo lỗi | Bọc đầu/cuối tệp bằng `` `default_nettype none `` / `` `default_nettype wire `` |
| **2** | Dùng hằng số không kích thước (`cnt + 1`) | Hằng nguyên trần mặc định 32-bit | Cảnh báo `-lint` lệch độ rộng, nguy cơ cắt bit | Dùng hằng có kích thước (`1'b1` hoặc `{{(WIDTH-1){1'b0}}, 1'b1}`) |
| **3** | Khai báo `integer [N-1:0]` | Nhầm `integer` (32-bit cố định) với vector | Sai cú pháp Verilog | Dùng `reg signed [N-1:0]` |
| **4** | Dùng `==` kiểm tra `x`/`z` | Phép `==` trả về `x` khi gặp `x`/`z` | Nhánh `if` bị bỏ qua, Testbench sót lỗi | Dùng `===` hoặc `!==` trong Testbench |
| **5** | Không khai báo `signed` đồng bộ | Trộn toán hạng `signed` và `unsigned` | Toàn biểu thức bị ép thành không dấu, sai so sánh số âm | Khai báo `signed` nhất quán hoặc ép `$signed({1'b0, u_val})` |
| **6** | Dùng sai toán tử dịch `>>>` | Có toán hạng `unsigned` ở vế trái `>>>` | `>>>` thoái hóa thành dịch logic chèn `0` | Bảo đảm biểu thức dịch hoàn toàn có dấu (`signed`) |

<p align="center"><em>Bảng 3.6: Tổng hợp 6 lỗi dữ liệu và toán tử RTL thường gặp.</em></p>

---

## 3.9. Tóm tắt Chương 3 & Kịch bản Mô phỏng Tự động

### 3.9.1. Các quy tắc cốt lõi cần nhớ
- Mọi định danh phân biệt chữ hoa/thường; luôn bọc mã nguồn bằng cặp chỉ thị `` `default_nettype none `` và `` `default_nettype wire ``.
- Kiểu `wire` dùng cho đường dây liên kết liên tục; kiểu `reg` dùng cho biến được gán trong khối thủ tục (`always`, `initial`) và không đồng nghĩa với Flip-Flop.
- Khi tính toán số học có dấu, luôn khai báo tường minh `signed`, mở rộng bit dấu đầy đủ và dùng `$signed(...)` khi kết hợp với toán hạng không dấu.
- Trong Event Queue: Vùng 1 (`Active`) đánh giá biểu thức, Vùng 3 (`NBA`) cập nhật vế trái gán không chặn (`<=`), Vùng 4 (`Monitor Events` / `Postponed`) lấy mẫu ổn định.

### 3.9.2. Kịch bản chạy kiểm chứng tự động
Mở ModelSim, chuyển thư mục làm việc về `src/ch03` và thực thi:
```tcl
do run_all_ch03.do
```
Kịch bản tự động biên dịch và kiểm tra toàn bộ 4 ví dụ (`ex01` đến `ex04`), đạt `0` lỗi biên dịch và không có cảnh báo nghiêm trọng về cổng/độ rộng/net ngầm (đã đối chiếu kết quả `Errors: 0, Warnings: 0` và `PASS` toàn bộ ca kiểm thử trên ModelSim Intel FPGA Edition 2020.1).


### Tổng hợp Kế thừa IP Chương 3

| Hạng mục | Tệp / Module cốt lõi | Vai trò trong chuỗi kế thừa toàn giáo trình |
| :--- | :--- | :--- |
| **Kế thừa từ chương trước** | `add_sub_4bit` (Bài 2.9), khung Testbench 4 phần (Chương 2) | Tái sử dụng khối cộng/trừ 4-bit để nâng cấp cờ trạng thái có dấu `N, Z, C, V` và mở rộng dấu 8-bit |
| **Xây dựng tại Chương 3** | `ex01_datatypes_literals_arrays.v`, `ex02_operators_alu_traps.v`, `ex03_event_queue_demo.v`, `ex04_code_converters_ops.v` (Binary ↔ Gray, BCD → Excess-3) | Chuẩn hóa quy ước đặt tên tín hiệu (`i_/o_/w_/r_/u_/tb_/g_`), số học có dấu (`signed`/`>>>`), `$clog2` và mô hình 4 vùng Event Queue |
| **Tái sử dụng ở chương sau** | Mạch Binary ↔ Gray, quy tắc `signed`, 4 vùng Event Queue | Dùng cho bài toán phép gán `=` vs `<=` ở **Chương 6**, con trỏ Gray cho Async FIFO ở **Chương 9 (Mục 9.8)** và datapath có dấu ở **Chương 9 (Mục 9.4)** |

<p align="center"><em>Bảng 3.7: Bảng kế thừa IP Chương 3.</em></p>
---

## 3.10. Hệ thống Bài tập Chương 3

> **Quy định tham số hóa cá nhân:** Người học lấy các chữ số $D_2, D_1, D_0$ từ ba số cuối của Mã số cá nhân (MSSV), chỉ số $M = (D_1 + D_0) \bmod 4$ và khai báo chuỗi định danh `ID_TAG = "<MSSV>_<HoTenKhongDau>"` theo hướng dẫn thống nhất tại **Phụ lục C**. Mọi tệp bài nộp phải mở đầu bằng `` `timescale 1ns/1ps `` và `` `default_nettype none ``.

---

### Phần A: Bài tập Cốt lõi (Bắt buộc)

#### Bài 3.1: Bắt lỗi cú pháp dữ liệu & Toán tử kinh điển *(Bắt buộc — 30 phút)*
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
1. **Làm trên giấy:** Tìm, khoanh tròn và giải thích cơ chế của đủ **6 nhóm lỗi** trong đoạn mã trên (gồm các nhóm: khai báo kiểu/độ rộng biến, độ rộng chuỗi & cắt bit, cú pháp hằng số âm, toán tử so sánh với bit `x`, hằng không kích thước/khởi tạo/cổng bỏ quên, từ khóa phân biệt hoa thường & khối không tổng hợp).
2. **Kiểm chứng ModelSim:** Viết lại module chuẩn tổng hợp `<MSSV>_bai3_1_clean.v` có chức năng cụ thể: ghép 8-bit ngõ ra `o_res = {i_a, i_b}` (khi $M$ chẵn) hoặc `o_res = {1'b0, i_a} + {1'b0, i_b}` mở rộng 8-bit (khi $M$ lẻ), kèm Testbench quét đủ 256 tổ hợp đạt `0` lỗi biên dịch, không có cảnh báo nghiêm trọng về cổng/độ rộng/net ngầm (hoặc giải thích được nếu công cụ có cảnh báo khác) và `PASS`.

#### Bài 3.2: Thực nghiệm bảo vệ khai báo dây dẫn bằng `` `default_nettype none `` *(Bắt buộc — 30 phút)*
1. Viết module có hai câu lệnh gán liên tục: `wire w_mid; assign w_mid = i_a & i_b; assign o_y = w_mid ^ i_b;`.
2. **Cố ý gõ nhầm tên dây ở VẾ TRÁI của `assign` thứ nhất** thành `assign w_mids = i_a & i_b;` (hoặc ở cổng kết nối module con `.o_y(w_mids)`). *(Lưu ý: dây ngầm định chỉ sinh ra ở vế trái `assign` hoặc cổng module con; tên lạ ở vế phải luôn bị báo lỗi biên dịch dù có hay không có `` `default_nettype none ``).*
3. Biên dịch khi chưa có `` `default_nettype none ``: quan sát hiện tượng ModelSim cho qua (`Errors: 0`) nhưng `w_mid` không có nguồn lái (`z`) khiến `o_y` ra `x`.
4. Thêm `` `default_nettype none `` ở đầu tệp và kiểm chứng trên ModelSim 20.1: trình biên dịch lập tức chặn lại bằng thông báo chính xác `(vlog-2892) Net type of 'w_mids' was not explicitly declared`.

#### Bài 3.3: Phân tích số bù 2: Phép dịch số học `>>>` so với Phép chia `/` trên số âm *(Bắt buộc — 45 phút)*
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

#### Bài 3.4: Quan sát bốn vùng Event Queue trên giản đồ sóng *(Bắt buộc — 30 phút)*
1. Mở lại mô-đun `pipe2_and_demo` (Ví dụ 3.3).
2. Chạy mô phỏng trên ModelSim, đặt con trỏ thời gian (*cursor*) tại đúng mốc cạnh lên xung nhịp $15\text{ ns}$ và $25\text{ ns}$ (khi `i_din` đã ổn định từ cạnh xuống $10\text{ ns}$).
3. Chụp ảnh cửa sổ **Wave** và **Transcript**, giải thích vì sao cùng tại `15 ns` mà `$display` (Vùng 1) in `q1 = 0`, `$strobe` (Vùng 4) in `q1 = 1`, và tại `25 ns` dây `assign o_and` được tính lại trong vòng Active thứ hai sau khi NBA hoàn tất.

---

### Phần B: Bài tập Nâng cao (Khuyến khích)

#### Bài 3.5: Thiết kế Bộ chuyển mã Binary ↔ Gray tham số hóa $W$-bit *(Nâng cao — 45 phút)*
1. Thiết kế module `<MSSV>_gray_conv #(parameter WIDTH = 4)` hỗ trợ chuyển đổi hai chiều:
   - Chiều xuôi: `assign o_gray = i_bin ^ (i_bin >> 1);`.
   - Chiều ngược (Gray → Binary tham số hóa): tự suy luận công thức tổng quát cho từng bit $k = 0 \dots \text{WIDTH}-1$ và hiện thực bằng vòng lặp `for` trong `always @(*)` (hoặc `genvar` + `generate` ở Chương 4).
2. Viết Testbench vét cạn toàn bộ $2^W$ tổ hợp với $W = 4 + ((D_1 + D_0) \bmod 4)$ (từ 4 đến 7 bit), kiểm tra khép kín `gray2bin(bin2gray(x)) === x` và khoảng cách Hamming giữa hai mã kế tiếp luôn bằng 1.

#### Bài 3.6: Bộ phát hiện cờ trạng thái rút gọn (Reduction Flag Unit) *(Nâng cao — 30 phút)*
Thiết kế module `<MSSV>_flag_unit #(parameter WIDTH = 8)` có ngõ vào `i_data[WIDTH-1:0]` và các ngõ ra cờ:
- `o_zero`: Bằng 1 khi toàn bộ các bit bằng 0 (`~|i_data`).
- `o_all_ones`: Bằng 1 khi toàn bộ các bit bằng 1 (`&i_data`).
- `o_parity`: Bit kiểm tra chẵn lẻ (Even/Odd Parity theo $D_1 \bmod 2$).
Testbench quét vét cạn mọi tổ hợp đầu vào (với $W = 6 + (D_0 \bmod 3)$) và tự động báo lỗi nếu có.

#### Bài 3.7: Khối Mở rộng Dấu 8-bit & Sinh 4 Cờ ALU (`N, Z, C, V`) kế thừa Bài 2.9 *(Nâng cao — 60 phút)*
Kế thừa trực tiếp module `<MSSV>_add_sub_4bit` đã xây dựng ở **Bài 2.9** (tránh viết lại bộ cộng/trừ từ đầu; đây là bước đệm trực tiếp cho khối ALU ở Chương 4 & 6):
1. Thiết kế module `<MSSV>_signed_alu_4b_ext8` nhận hai toán hạng có dấu 4-bit `i_a`, `i_b` và chân chọn `i_sub`.
2. Gọi thực thể `<MSSV>_add_sub_4bit` bên trong, sau đó tính và xuất đồng thời:
   - Kết quả 4-bit `o_res4` và kết quả mở rộng dấu tường minh 8-bit `o_res8 = {{4{o_res4[3]}}, o_res4}`;
   - Đủ 4 cờ trạng thái ALU: **Negative** (`o_flag_n = o_res4[3]`), **Zero** (`o_flag_z = ~|o_res4`), **Carry** (`o_flag_c = w_cout`), và **Overflow** (`o_flag_v`). *(Gợi ý kiểm tra chéo cờ tràn từ bit dấu mà không cần truy cập dây nội bộ: `o_flag_v = ~(i_a[3] ^ b_eff[3]) & (i_a[3] ^ o_res4[3])` với `b_eff = i_sub ? ~i_b : i_b`).*
3. Kiểm thử đủ các ca biên có dấu ($-8, -1, 0, +7$) và 4 ca tràn trên ModelSim.

#### Bài 3.8: Khối Register File 2 chiều 2 cổng đọc song song *(Nâng cao — 45 phút)*
Mở rộng Ví dụ 3.1: thiết kế một **Register File** nhỏ dựa trên mảng 2 chiều `mem2d [0:1][0:3]` hỗ trợ **hai cổng đọc bất đồng bộ độc lập song song**: `(i_rd_bank_a, i_rd_addr_a) -> o_rdata_a` và `(i_rd_bank_b, i_rd_addr_b) -> o_rdata_b`. Trước khi viết mã, xác định rõ bảng đặc tả kiến trúc gồm: số từ nhớ, độ rộng từ, số cổng đọc, số cổng ghi, độ trễ đọc (`0` chu kỳ bất đồng bộ) và kiểu đọc (đồng bộ hay bất đồng bộ). Testbench nạp dữ liệu cá nhân hóa theo MSSV và kiểm chứng đọc chéo đồng thời giữa hai cổng.

---

### Phần C: Câu hỏi Phân tích mã nguồn và Suy luận Dạng sóng

#### Câu C3.1: Phân tích phần cứng từ đoạn mã RTL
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

#### Câu C3.2: Dự đoán dạng sóng trước khi mô phỏng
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
