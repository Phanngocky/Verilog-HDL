# CHƯƠNG 1. TỔNG QUAN VỀ QUY TRÌNH THIẾT KẾ VI MẠCH & NGÔN NGỮ VERILOG

## Mục tiêu chương
Sau khi hoàn thành chương này, người học có thể đạt được các chuẩn đầu ra:
- Phân biệt rõ hai con đường hiện thực phần cứng số: vi mạch chuyên dụng (**ASIC** — *Application-Specific Integrated Circuit*) và mạch mảng phần tử logic khả trình (**FPGA** — *Field-Programmable Gate Array*).
- Phân định ranh giới cốt lõi giữa **Mô phỏng (Simulation)** và **Tổng hợp (Synthesis)**, nhận thức sâu sắc nguyên lý: mã chạy đúng trong môi trường mô phỏng chưa chắc đã tổng hợp được thành phần cứng.
- Chuyển đổi tư duy lập trình tuần tự (như ngôn ngữ C/Python) sang **tư duy phần cứng song song** dựa trên các khối mạch vật lý và đường truyền tín hiệu đồng thời.
- Giải thích và vận dụng các cấp độ trừu tượng phần cứng và áp dụng **5 phong cách mô hình hóa Verilog** (*Behavioral*, *Dataflow*, *Gate-level*, *Structural*, *Switch-level*) qua cùng một mạch mẫu kế thừa xuyên suốt.
- Thiết lập quy trình làm việc chuẩn mực trên công cụ kiểm chứng ModelSim bằng tệp kịch bản tự động hóa.


> **Thời lượng dự kiến:** **3 giờ lên lớp / 6 giờ tự học** *(trong khung 40 giờ lý thuyết toàn học phần; Mục 1.2.3–1.2.4 đọc thêm, Switch-level tham khảo chi tiết tại Phụ lục B)*.
---

## 1.1. Luồng thiết kế Vi mạch số (ASIC & FPGA Flow)

> **Mục tiêu mục 1.1:** Giải thích và vận dụng toàn bộ các bước từ bản đặc tả kỹ thuật đến khi ra phần cứng thật, phân biệt sự giống và khác nhau giữa luồng thiết kế FPGA và ASIC.

### 1.1.1. Khái quát và Thách thức trong Thiết kế Phần cứng
Trong công nghệ phần mềm, khi phát hiện lỗi cú pháp hoặc logic, người lập trình có thể chỉnh sửa mã nguồn và biên dịch lại chỉ trong vài giây. Ngược lại, trong kỹ thuật thiết kế vi mạch, quy trình chế tạo phần cứng đòi hỏi tính chính xác ngay từ đầu. 

Một con chip ASIC khi hoàn tất bản vẽ và gửi đến xưởng đúc (*tape-out*) sẽ tiêu tốn hàng triệu đô-la cho bộ mặt nạ quang học cùng chu kỳ chế tạo kéo dài nhiều tháng. Chỉ cần một sai sót nhỏ làm ngắn mạch hoặc sai lệch logic bên trong, toàn bộ lô chip sản xuất có thể trở thành phế phẩm mà không có cách nào nạp vá lỗi như phần mềm. Đối với công nghệ FPGA — cho phép nạp lại cấu hình linh hoạt — nếu thiết kế không tuân thủ nghiêm ngặt quy trình kiểm chứng chuẩn mực, việc dò tìm và khoanh vùng lỗi trong một hệ thống hàng trăm nghìn phần tử logic cũng tiêu tốn rất nhiều thời gian.

Vì vậy, ngành công nghiệp bán dẫn xây dựng quy trình thiết kế dựa trên các công cụ tự động hóa thiết kế điện tử (**EDA** — *Electronic Design Automation*). Luồng thiết kế số đi qua nhiều chặng kiểm tra chặt chẽ trên máy tính trước khi chuyển sang phần cứng vật lý. Phần đầu của luồng thiết kế (từ mô tả RTL đến kiểm chứng chức năng) hoàn toàn tương đồng giữa FPGA và ASIC, sau đó mới rẽ nhánh ở các công đoạn vật lý chuyên biệt.

<p align="center"><img src="assets/ch01/fig01_fpga_asic_design_flow.png" alt="Luồng thiết kế vi mạch số chuẩn công nghiệp cho hướng FPGA và ASIC" width="780"/></p>
<p align="center"><em>Sơ đồ luồng thiết kế vi mạch số chuẩn công nghiệp (tách bạch kiểm chứng chức năng tiền tổng hợp, tổng hợp logic và hiện thực vật lý theo hai nhánh FPGA/ASIC).</em></p>

<p align="center"><img src="assets/ch01/fig01_01_digital_design_flow.png" alt="Quy trình thiết kế vi mạch số tổng quát" width="520"/></p>
<p align="center"><em>Hình 1.1: Sơ đồ tổng quát quy trình thiết kế vi mạch số (Digital Design Flow).</em></p>

### 1.1.2. Bản đặc tả và Khâu nhập thiết kế RTL
Mọi dự án phần cứng đều bắt đầu từ **Bản đặc tả kỹ thuật (Specification)**. Tài liệu này xác định rõ: chức năng hoạt động, danh sách cổng vào/ra, giao thức truyền thông, tần số xung nhịp tối đa, giới hạn diện tích và công suất tiêu thụ cho phép.

Từ bản đặc tả, kỹ sư bước vào khâu **Nhập thiết kế (Design Entry)** bằng cách sử dụng ngôn ngữ Verilog để diễn đạt các khối chức năng ở mức chuyển thanh ghi (**RTL** — *Register Transfer Level*). Trong phương pháp luận thiết kế phân cấp (*Top-down Design*), một hệ thống phức tạp luôn được phân rã thành các module con có giao tiếp rõ ràng.

Để làm trục tham chiếu kế thừa xuyên suốt tài liệu, chọn mạch **bộ cộng bán phần 1-bit (`half_adder`)**:
- Ngõ vào: hai bit `i_a`, `i_b`.
- Ngõ ra: bit tổng `o_sum = i_a ^ i_b` và bit nhớ `o_carry = i_a & i_b`.

<div align="center">

| `i_a` | `i_b` | `o_sum` | `o_carry` |
| :---: | :---: | :---: | :---: |
| 0 | 0 | 0 | 0 |
| 0 | 1 | 1 | 0 |
| 1 | 0 | 1 | 0 |
| 1 | 1 | 0 | 1 |

<p align="center"><em>Bảng 1.1: Bảng chân trị của mạch mẫu <code>half_adder</code>.</em></p>

</div>

### 1.1.3. Khâu kiểm chứng Testbench và Xác minh chức năng
Sau khi hoàn thành module RTL, cần xây dựng một module độc lập gọi là **Testbench** để kiểm chứng chức năng. Testbench **không phải là phần cứng và không dùng để tổng hợp**, mà là môi trường mô phỏng ảo trên máy tính:
1. Kết nối các đường tín hiệu vào thiết kế cần kiểm tra (**DUT** — *Device Under Test*).
2. Tạo xung nhịp đồng hồ, tín hiệu khởi động (Reset) và cấp tuần tự các tổ hợp tín hiệu kích thích (*Stimuli*).
3. Đọc dữ liệu ngõ ra của DUT và so sánh tự động với giá trị kỳ vọng để phát hiện lỗi logic.

<p align="center"><img src="assets/ch01/fig01_02_testbench_flow.png" alt="Vai trò của Testbench và tập kích thích trong trình mô phỏng" width="440"/></p>
<p align="center"><em>Hình 1.2: Cấu trúc môi trường kiểm chứng Testbench và thiết kế DUT trong trình mô phỏng.</em></p>

Quá trình này gọi là **mô phỏng chức năng trước tổng hợp (*Pre-synthesis Functional Simulation*)**. Ở giai đoạn này, các cổng logic được coi là phản ứng tức thời không trễ, giúp kiểm tra nhanh tính đúng đắn của thuật toán và kết nối dây.

Trong các thiết kế quy mô lớn (SoC), trong thực tế thường áp dụng thêm hai kỹ thuật kiểm chứng hiện đại:
- **Assertion Verification:** Nhúng các phát biểu kiểm tra tính chất logic trực tiếp vào mã nguồn. Nếu có điều kiện bất thường (ví dụ: hai tín hiệu cấp quyền bus đồng thời tích cực), trình mô phỏng lập tức dừng lại và báo vị trí vi phạm.
- **Formal Verification (Kiểm chứng hình thức):** Sử dụng các công cụ toán học chứng minh thiết kế thỏa mãn đặc tả dưới mọi tổ hợp ngõ vào có thể mà không cần chạy quét từng vector thử nghiệm.

<p align="center"><img src="assets/ch01/fig01_04_assertion_verification.png" alt="Kiểm chứng bằng Assertion trên DUT SoC" width="430"/></p>
<p align="center"><em>Hình 1.3: Mô hình kiểm chứng bằng phát biểu khẳng định nhúng (RTL Assertions) và kiểm chứng giao thức.</em></p>

### 1.1.4. Các công đoạn vật lý và Hiện thực phần cứng đích
Khi mô phỏng chức năng đã đạt chuẩn, thiết kế được đưa qua công cụ tổng hợp và rẽ nhánh theo đích phần cứng:
- **Hướng FPGA:** Công cụ thực hiện ánh xạ công nghệ vào các khối logic khả trình (**LUT** — *Look-Up Table*), thanh ghi Flip-Flop và khối nhớ nhúng (**BRAM**). Sau đó, bước **Place & Route** sẽ xếp đặt các khối vào vị trí vật lý trên chip và nối dây ma trận liên kết. Cuối cùng, công cụ xuất ra tệp cấu hình nhị phân (**Bitstream**, ví dụ định dạng `.sof`, `.bit`) để nạp trực tiếp vào chip FPGA qua giao diện JTAG.
- **Hướng ASIC:** Thiết kế đi qua bước lập mặt bằng (**Floorplan**), sắp xếp các ô chuẩn (**Standard Cells**) từ thư viện công nghệ của xưởng đúc (TSMC, Samsung, GlobalFoundries) và đi dây kim loại nhiều lớp. Thiết kế vật lý phải vượt qua hai bước kiểm tra khắt khe: kiểm tra quy tắc hình học chế tạo (**DRC** — *Design Rule Check*) và kiểm tra tính tương đương giữa bản vẽ layout với sơ đồ nguyên lý (**LVS** — *Layout Versus Schematic*). Kết quả cuối cùng là tệp layout định dạng **GDSII** bàn giao cho xưởng đúc chế tạo mặt nạ quang học.

<table align="center">
  <thead>
    <tr>
      <th align="center">Tiêu chí so sánh</th>
      <th align="center">Hướng thiết kế FPGA</th>
      <th align="center">Hướng thiết kế ASIC</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td align="left"><strong>Linh kiện đích</strong></td>
      <td align="justify">Bảng tra LUT, Flip-Flop, BRAM và DSP có sẵn trên chip mảng khả trình.</td>
      <td align="justify">Thư viện ô chuẩn (Standard Cell) và đi dây kim loại trực tiếp trên tấm bán dẫn silicon.</td>
    </tr>
    <tr>
      <td align="left"><strong>Chi phí khởi đầu (NRE)</strong></td>
      <td align="justify">Rất thấp; chỉ cần trang bị bo mạch thí nghiệm dùng lại được cho nhiều dự án.</td>
      <td align="justify">Rất cao; chi phí bản quyền công cụ EDA và bộ mặt nạ quang học lên tới hàng triệu USD.</td>
    </tr>
    <tr>
      <td align="left"><strong>Khả năng sửa lỗi sau chế tạo</strong></td>
      <td align="justify">Rất linh hoạt; chỉ cần sửa mã nguồn Verilog và nạp lại tệp Bitstream mới trong vài giây.</td>
      <td align="justify">Không thể sửa đổi phần cứng đã đúc; sai sót nghiêm trọng đòi hỏi phải sửa thiết kế và đúc lại đợt mới.</td>
    </tr>
    <tr>
      <td align="left"><strong>Hiệu năng &amp; Công suất tiêu thụ</strong></td>
      <td align="justify">Tần số hoạt động trung bình, diện tích và công suất tiêu thụ lớn hơn do tải ký sinh của mạng chuyển mạch lập trình.</td>
      <td align="justify">Đạt mức tối ưu cao nhất về tần số xung nhịp, kích thước vi mạch nhỏ gọn và tiêu thụ năng lượng tối thiểu.</td>
    </tr>
    <tr>
      <td align="left"><strong>Chu kỳ đưa sản phẩm ra thị trường</strong></td>
      <td align="justify">Rất ngắn (tính bằng tuần hoặc tháng), phù hợp làm sản phẩm mẫu (prototyping) hoặc sản xuất số lượng vừa.</td>
      <td align="justify">Dài (từ 12 đến 24 tháng), chỉ mang lại hiệu quả kinh tế cao khi sản xuất với số lượng hàng triệu chip.</td>
    </tr>
  </tbody>
</table>

<p align="center"><em>Bảng 1.2: So sánh toàn diện giữa hai định hướng hiện thực FPGA và ASIC.</em></p>

> [!WARNING]
> **Góc Vi Mạch:**
> Mọi sai sót thiết kế trên chip ASIC sau khi *tape-out* đều dẫn đến tổn thất tài chính rất lớn và làm chậm tiến độ dự án nhiều tháng. Theo các khảo sát phổ biến trong ngành công nghiệp vi mạch (như Wilson Research Group Functional Verification Study), thời gian và nhân lực dành cho khâu kiểm chứng thiết kế (*Verification*) thường chiếm khoảng 60% – 70% tổng nguồn lực của dự án.

> [!NOTE]
> **Ô Tự Kiểm Tra 1.1:**
> 1. Mã nguồn module Testbench có được chuyển đổi thành mạch phần cứng vật lý trong chip ASIC hoặc FPGA không? Tại sao?
> 2. Sự khác biệt lớn nhất giữa tệp cấu hình Bitstream của FPGA và tệp bản vẽ GDSII của ASIC là gì?
> 3. Trong trường hợp nào một dự án nên chọn đích triển khai là FPGA thay vì ASIC?
> 
> *Đáp án gợi ý:*
> 1. Không. Testbench chỉ chạy trên phần mềm mô phỏng để tạo kích thích và đo tín hiệu; công cụ tổng hợp sẽ bỏ qua hoặc báo lỗi nếu nếu cố tổng hợp Testbench.
> 2. Bitstream là chuỗi bit nhị phân nạp cấu hình nối dây và bảng LUT trên chip có sẵn; GDSII là dữ liệu hình học phân lớp chứa bản vẽ các lớp bán dẫn để sản xuất mặt nạ đúc chip.
> 3. Khi cần thử nghiệm nhanh, sản xuất số lượng ít, kinh phí đầu tư ban đầu thấp, hoặc hệ thống cần nâng cấp thuật toán định kỳ sau khi triển khai.

---

## 1.2. Sự khác biệt cốt lõi giữa Mô phỏng (Simulation) và Tổng hợp (Synthesis)

> **Mục tiêu mục 1.2:** Hiểu rõ ranh giới giữa mô hình tính toán sự kiện phần mềm và mạch phần cứng vật lý; nhận diện 3 tình huống quan hệ giữa mô phỏng và tổng hợp.

### 1.2.1. Bản chất sự kiện ảo so với Phần cứng vật lý
Khái niệm quan trọng nhất cần ghi nhớ khi bắt đầu học Verilog là: **Mô phỏng chạy ra kết quả đúng KHÔNG đồng nghĩa với việc đoạn mã đó có thể tổng hợp thành phần cứng hoạt động được.**

- **Trình mô phỏng (Simulator, ví dụ: ModelSim):** Là một phần mềm máy tính diễn giải mã Verilog theo mô hình **hàng đợi sự kiện (Event Queue)** trải dài trên trục thời gian ảo. Các chỉ thị như khai báo trễ `#10`, khối khởi tạo `initial`, hay hàm in ký tự `$display` đều được phần mềm thực thi bình thường theo thời gian mô phỏng.
- **Công cụ tổng hợp (Logic Synthesizer, ví dụ: Quartus, Vivado, Design Compiler):** Là công cụ phân tích cấu trúc ngôn ngữ để **suy diễn và ánh xạ thành phần cứng thật**. Phần cứng này bao gồm các cổng logic cơ bản (AND, OR, XOR), bộ dồn kênh (MUX), và các phần tử nhớ nhị phân (Flip-Flop, Latch). Công cụ tổng hợp không có linh kiện phần cứng tương ứng cho các chỉ thị trễ thời gian ảo (`#`) hay câu lệnh in văn bản (`$display`), nên chúng sẽ bị bỏ qua hoặc báo lỗi không tổng hợp được.

### 1.2.2. Ba tình huống giữa Mô phỏng và Tổng hợp
Một đoạn mã Verilog khi đối diện với hai công cụ này thường rơi vào một trong 3 tình huống điển hình:
1. **Mô phỏng đúng và tổng hợp được (Synthesizable RTL):** Đoạn mã tuân thủ đúng quy tắc mô hình hóa phần cứng; mô phỏng ra đúng dạng sóng và phần cứng tổng hợp ra hoạt động đúng như mô phỏng.
2. **Cấu trúc hướng mô phỏng (Simulation-Only / Non-Synthesizable Constructs):** Đoạn mã dùng các chỉ thị thời gian ảo (`#delay`), khối `initial`, hoặc vòng lặp không xác định biên. Với các chỉ thị trễ như `#5`, công cụ tổng hợp sẽ **bỏ qua trễ kèm cảnh báo** (nên phần cứng thật không hề có độ trễ 5 ns như khi mô phỏng); còn các cấu trúc như `initial` (trong luồng ASIC) hay `$display` bị bỏ qua hoặc báo lỗi không tổng hợp được.
3. **Tổng hợp được nhưng kết quả mô phỏng sai lệch với phần cứng thật (Simulation-Synthesis Mismatch):** Đây là tình huống nguy hiểm nhất trong thiết kế số. Nguyên nhân phổ biến nhất là do người viết khai báo thiếu tín hiệu trong danh sách độ nhạy (*sensitivity list*) của khối thủ tục `always`.

#### Ví dụ 1.1: Phân tích sự khác biệt giữa mô phỏng và tổng hợp logic qua 3 tình huống RTL điển hình
Để bảo đảm kỷ luật **0 Errors, 0 Warnings** trên mã thiết kế sạch, tách riêng mã chuẩn thành tệp `ex01_rtl_good.v` và gom hai tình huống cố ý sai thành tệp phản mẫu (*anti-patterns*) `ex01_antipatterns.v` (lưu ý trước khi biên dịch/tổng hợp rằng công cụ tổng hợp và bộ kiểm tra lint chuyên sâu sẽ phát cảnh báo dự kiến đối với chỉ thị `#5` và danh sách độ nhạy thiếu tín hiệu ở tệp phản mẫu này):

```verilog
// --- Tep A: ex01_rtl_good.v (Ma sach chuan RTL: 0 Errors, 0 Warnings) ---
`timescale 1ns/1ps
`default_nettype none

module ex01_rtl_good (
    input  wire i_a,
    input  wire i_b,
    output wire o_y
);
    assign o_y = i_a & i_b;
endmodule

`default_nettype wire
```

```verilog
// --- Tep B: ex01_antipatterns.v (Tep PHAN MAU - co y chua loi minh hoa) ---
`timescale 1ns/1ps
`default_nettype none

// Tinh huong 2: Dung tre thoi gian ao #5 (assign #5 - inertial delay).
// Simulator giu tre 5 ns, nhung cong cu tong hop se BO QUA #5 (kem canh bao).
module ex01_sim_only (
    input  wire i_a,
    input  wire i_b,
    output wire o_y
);
    assign #5 o_y = i_a & i_b;
endmodule

// Tinh huong 3: Tong hop duoc, NHUNG mo phong lech voi mach that (Mismatch).
// Ly do: thieu i_b trong danh sach do nhay @(i_a).
// Cong cu tong hop van tao cong XOR (i_a ^ i_b), con mo phong bo qua luc i_b doi.
module ex01_mismatch (
    input  wire i_a,
    input  wire i_b,
    output reg  o_sum
);
    always @(i_a) begin
        o_sum = i_a ^ i_b;
    end
endmodule

`default_nettype wire
```

> [!NOTE]
> **Ghi chú kỹ thuật về cơ chế trễ `#5` trong `assign` so với trong `always`:**
> Trong `ex01_sim_only`, sử dụng `assign #5 o_y = i_a & i_b;` (*inertial delay*): mọi thay đổi kéo dài đủ $5\text{ ns}$ sẽ lan truyền ra `o_y` sau đúng $5\text{ ns}$. Nếu viết trễ thủ tục ở đầu khối `always @(i_a or i_b) #5 o_y = i_a & i_b;`, lệnh `#5` sẽ **chặn (block) toàn bộ tiến trình `always`** suốt cửa sổ $5\text{ ns}$: mọi sự kiện thay đổi ngõ vào xảy ra bên trong cửa sổ $5\text{ ns}$ đó đều bị bỏ qua không kích hoạt lại khối, và biểu thức `i_a & i_b` chỉ được lấy mẫu tại thời điểm kết thúc cửa sổ $t + 5\text{ ns}$ (ví dụ `a` đổi lúc $20\text{ ns}$ thì giá trị được lấy mẫu lúc $25\text{ ns}$). Trong cả hai cách viết, công cụ tổng hợp đều bỏ qua `#5` khi tạo phần cứng thật.

Khi chạy kịch bản kiểm chứng `tb_ex01_sim_vs_synth.v` trên ModelSim, kết quả in ra màn hình Transcript như sau:

```text
=== KIEM CHUNG VI DU 1.1: SIMULATION vs SYNTHESIS ===
 Thoi diem | a b | y_good | y_sim(#5) | sum_mismatch | XOR_dung
   10 ns   | 0 0 |   0    |     0     |      0       |    0
   20 ns   | 0 1 |   0    |     0     |      0       |    1  <-- LECH!
   22 ns   | 1 1 |   1    |     0     |      0       |    0  <-- y_sim tre #5
   30 ns   | 1 1 |   1    |     1     |      0       |    0
   40 ns   | 1 0 |   0    |     0     |      0       |    1  <-- LECH!
```

Phân tích kết quả thực nghiệm:
- **Tại thời điểm 22 ns:** Ngay sau khi in mốc `20 ns`, Testbench đổi `a` từ `0 → 1` tại chính `t = 20 ns` rồi đợi `#2` để lấy mẫu tại `22 ns`. Tín hiệu chuẩn `y_good` lập tức phản ứng ra `1`, trong khi `y_sim(#5)` vẫn giữ giá trị `0` vì còn chờ hết trễ mô phỏng `5 ns` (tới mốc `20 + 5 = 25 ns` mới đổi lên `1`, thể hiện ở lần in `30 ns`). Khi tổng hợp sang FPGA/ASIC, công cụ bỏ qua chỉ thị `#5` kèm cảnh báo, nên phần cứng thật không có độ trễ 5 ns này.
- **Tại thời điểm 20 ns và 40 ns:** Chỉ có tín hiệu `i_b` thay đổi còn `i_a` giữ nguyên. Do danh sách độ nhạy `always @(i_a)` thiếu `i_b`, trình mô phỏng không kích hoạt lại khối lệnh và giữ nguyên giá trị cũ `sum_mismatch = 0`. Ngược lại, công cụ tổng hợp phân tích biểu thức logic bên trong và vẫn tạo ra cổng XOR thực tế giữa `i_a` và `i_b`, dẫn đến ngõ ra mạch thật bằng `1`. Đây chính là sự sai lệch nghiêm trọng giữa mô phỏng và phần cứng thật.

### 1.2.3. Các công đoạn bên trong Công cụ Tổng hợp Logic *(Đọc thêm)*
Quá trình biến đổi từ văn bản mã RTL sang sơ đồ cổng diễn ra qua các chặng xử lý nội tại:
1. **Analysis & Elaboration (Phân tích cú pháp & Khai triển):** Kiểm tra ngữ pháp, liên kết các tham số và phân rã các khối cấu trúc phân cấp.
2. **Generic Technology Independent Synthesis (Tổng hợp phần cứng tổng quát):** Chuyển đổi mã nguồn thành lưới cổng logic lý thuyết độc lập công nghệ (mạng logic Boole và Flip-Flop tổng quát).
3. **Logic Optimization (Tối ưu hóa logic):** Áp dụng các định lý đại số Boole để loại bỏ phần tử dư thừa, tối thiểu hóa diện tích và rút ngắn số tầng logic trên đường truyền dữ liệu.
4. **Technology Mapping (Ánh xạ công nghệ):** Thay thế các cổng lý thuyết bằng các phần tử vật lý cụ thể trong thư viện đích (LUT của FPGA hoặc Standard Cell của ASIC).

<p align="center"><img src="assets/ch01/fig01_05_synthesis_stages.png" alt="Các công đoạn bên trong công cụ tổng hợp logic" width="520"/></p>
<p align="center"><em>Hình 1.4: Tiến trình biến đổi từ mã RTL đến mạng cổng công nghệ bên trong bộ tổng hợp.</em></p>

### 1.2.4. Phân tích định thời tĩnh (STA) và Mô phỏng hậu tổng hợp *(Đọc thêm)*
Mô phỏng chức năng ban đầu không hề phản ánh độ trễ dây dẫn và cổng bán dẫn. Sau khi mạch đã được bố trí và đi dây vật lý, các thông số trễ ký sinh thực tế được trích xuất:
- **Phân tích định thời tĩnh (STA — Static Timing Analysis):** Công cụ toán học tính toán thời gian lan truyền trên mọi đường dẫn từ Flip-Flop phát sang Flip-Flop thu, xác định đường chậm nhất (**Critical Path** — đường găng) để kết luận tần số xung nhịp tối đa $f_{\max}$ mà mạch có thể vận hành ổn định *(chi tiết hai bất đẳng thức Setup và Hold được trình bày ở Chương 9, Mục 9.2)*. STA kiểm tra hai điều kiện ràng buộc cốt lõi:
  - **Thời gian thiết lập** (*Setup time*, $T_{su}$): Dữ liệu phải đến và ổn định trước cạnh xung nhịp một khoảng thời gian tối thiểu.
  - **Thời gian duy trì** (*Hold time*, $T_h$): Dữ liệu phải được giữ ổn định sau cạnh xung nhịp một khoảng thời gian tối thiểu.
- **Mô phỏng hậu tổng hợp (Post-synthesis Timing Simulation):** Chạy lại bộ Testbench với tệp danh sách cổng (**Netlist**) kết hợp tệp trễ chuẩn (**SDF** — *Standard Delay Format*) nhằm phát hiện các hiện tượng xung nhọn tạm thời (**Glitch/Hazard**) do lệch thời gian đến giữa các đường tín hiệu.

> [!WARNING]
> **Góc Vi Mạch:**
> Để triệt tiêu nguy cơ sai lệch giữa mô phỏng và tổng hợp đối với mạch tổ hợp, chuẩn Verilog-2001 đưa ra cú pháp `always @(*)` hoặc `always @*`. Cú pháp này yêu cầu trình mô phỏng tự động đưa tất cả các tín hiệu xuất hiện ở vế phải của các phép gán vào danh sách độ nhạy.

> [!NOTE]
> **Ô Tự Kiểm Tra 1.2:**
> 1. Tại sao chỉ thị `#10` rất hữu ích khi viết Testbench nhưng lại bị cấm đưa vào khối mã thiết kế mạch RTL?
> 2. Hiện tượng sai lệch giữa mô phỏng và tổng hợp (Simulation-Synthesis Mismatch) nguy hiểm hơn lỗi không tổng hợp được như thế nào?
> 3. Trong phân tích định thời tĩnh (STA), đường găng (Critical Path) quyết định tham số vật lý quan trọng nào của vi mạch?
> 
> *Đáp án gợi ý:*
> 1. Vì phần cứng vật lý không có linh kiện nào tạo ra trễ nano-giây cố định độc lập với công nghệ và nhiệt độ; trễ phần cứng do điện dung và điện trở ký sinh quyết định, không thể tạo ra bằng dòng lệnh mô phỏng.
> 2. Lỗi không tổng hợp được sẽ bị công cụ EDA phát hiện và chặn lại ngay lập tức. Sai lệch mô phỏng - tổng hợp cho phép mã vượt qua cả hai khâu nhưng mạch thật sản xuất ra hoạt động sai chức năng.
> 3. Đường găng quyết định chu kỳ xung nhịp tối thiểu ($T_{\min}$) và từ đó xác định tần số hoạt động tối đa ($f_{\max} = 1 / T_{\min}$) của con chip.

---

## 1.3. Ngôn ngữ mô tả phần cứng (HDL) & Tư duy phần cứng song song

> **Mục tiêu mục 1.3:** Định hình tư duy thiết kế phần cứng số, nhận biết sự khác biệt bản chất giữa luồng thực thi tuần tự của phần mềm và hoạt động đồng thời của các mạch vật lý.

### 1.3.1. Tư duy Phần cứng Song song khác Lập trình Tuần tự
Rào cản tư duy lớn nhất của người bắt đầu tiếp cận Verilog là thói quen suy nghĩ theo mô hình thực thi tuần tự của các bộ xử lý Von Neumann (ngôn ngữ C, C++, Java, Python): các câu lệnh được thực thi lần lượt từng dòng từ trên xuống dưới, câu lệnh trước kết thúc thì câu lệnh sau mới bắt đầu.

Trong một hệ thống mạch số, mỗi khối logic được hiện thực bằng một vùng silicon chứa các cổng bán dẫn và dây dẫn kim loại thật. Khi toàn mạch được cấp nguồn điện:
- Khối tính toán số học thực hiện phép cộng trên một cụm cổng logic.
- Khối đếm xung nhịp thực hiện chuyển trạng thái trên một cụm Flip-Flop khác.
- Đường dây truyền dữ liệu liên tục lan truyền điện thế theo các định luật vật lý.

Tất cả các thành phần này hoạt động **hoàn toàn đồng thời và liên tục**. Một phép gán ngoài khối thủ tục (như câu lệnh `assign`) tương đương với việc hàn một đường dây nối cố định giữa hai điểm mạch. Do đó, khi viết Verilog, không điều khiển bộ vi xử lý thực thi một chuỗi mệnh lệnh; người thiết kế đang **mô tả cấu trúc vật lý của một cỗ máy phần cứng**.

### 1.3.2. Vai trò của HDL trong Công nghiệp Bán dẫn
Trước khi ngôn ngữ HDL xuất hiện, các kỹ sư phải vẽ sơ đồ nguyên lý từng cổng logic trên giấy hoặc phần mềm đồ họa. Khi số lượng transistor trên một vi mạch tăng từ vài nghìn lên hàng tỷ phần tử theo định luật Moore, phương pháp vẽ sơ đồ trở nên bất khả thi. Ngôn ngữ HDL mang lại các ưu thế vượt trội:
- Cho phép mô hình hóa hệ thống ở nhiều cấp độ: từ giải thuật trừu tượng cấp cao xuống tới mức cổng bán dẫn chi tiết.
- Cho phép kiểm chứng tự động toàn diện bằng mô phỏng máy tính trước khi gửi sản xuất.
- Độc lập với công nghệ chế tạo: cùng một tệp mã RTL có thể tổng hợp sang nhiều công nghệ FPGA hoặc thư viện ASIC khác nhau.
- Tạo điều kiện thuận lợi cho việc đóng gói và tái sử dụng các khối tài sản trí tuệ bán dẫn (**IP Core**).

### 1.3.3. Các Ngôn ngữ Mô tả Phần cứng Phổ biến
Trong nền công nghiệp thiết kế vi mạch toàn cầu, các ngôn ngữ HDL chính bao gồm:
- **Verilog HDL (IEEE 1364):** Có cú pháp súc tích gần gũi với ngôn ngữ C, chu kỳ học tập nhanh, được áp dụng sâu rộng trong thiết kế mạch số thương mại và viễn thông.
- **VHDL (IEEE 1076):** Phát triển từ chương trình VHSIC của Bộ Quốc phòng Hoa Kỳ, hệ thống kiểu dữ liệu rất chặt chẽ, kiểm tra lỗi nghiêm ngặt khi biên dịch, phổ biến ở thị trường châu Âu và các hệ thống quân sự hàng không vũ trụ.
- **SystemVerilog (IEEE 1800):** Sự tiến hóa hợp nhất của Verilog, vừa tăng cường tính an toàn cho mã thiết kế RTL, vừa tích hợp mô hình hướng đối tượng (OOP) và kiểm chứng ngẫu nhiên có ràng buộc theo phương pháp luận UVM.
- **SystemC / Chisel:** Các ngôn ngữ bậc cao dựa trên C++ hoặc Scala, dùng trong mô hình hóa kiến trúc hệ thống cấp cao hoặc thiết kế các bộ vi xử lý mã nguồn mở (RISC-V).

> [!WARNING]
> **Góc Vi Mạch:**
> Đừng bao giờ viết code Verilog như một chuỗi thuật toán xử lý dữ liệu. Trước khi viết bất kỳ một dòng mã nào, cần phác họa được cấu trúc phần cứng tương ứng: có bao nhiêu cổng logic, bao nhiêu thanh ghi chốt dữ liệu, và tín hiệu đồng hồ nào điều khiển chuyển mạch.

> [!NOTE]
> **Ô Tự Kiểm Tra 1.3:**
> 1. Nếu trong cùng một module Verilog khi viết hai câu lệnh `assign y1 = a & b;` và `assign y2 = c | d;`, thứ tự câu nào viết trước câu nào viết sau có làm thay đổi hoạt động của mạch phần cứng không? Tại sao?
> 2. Điểm khác biệt lớn nhất về mục đích sử dụng giữa Verilog và SystemVerilog trong quy trình công nghiệp là gì?
> 
> *Đáp án gợi ý:*
> 1. Không thay đổi. Hai câu lệnh `assign` mô tả hai cổng logic độc lập tồn tại song song trong phần cứng; thứ tự viết trong văn bản không quyết định thứ tự thực thi vật lý.
> 2. Verilog chủ yếu dùng mô tả phần cứng ở mức RTL; SystemVerilog vừa mở rộng mạnh cho **thiết kế RTL an toàn hơn** (bổ sung `logic`, `always_comb`, `always_ff`, `enum`, `interface` — xem Chương 9, Mục 9.6), vừa bổ sung lập trình hướng đối tượng (OOP), kiểm chứng ngẫu nhiên có ràng buộc và chuẩn **UVM** phục vụ xác minh chức năng chuyên sâu.

---

## 1.4. Tổng quan về Verilog HDL và các chuẩn IEEE

> **Mục tiêu mục 1.4:** Nắm bắt lịch sử tiến hóa của các chuẩn Verilog và kiểm soát các lỗi suy diễn ngầm định nguy hiểm của ngôn ngữ.

### 1.4.1. Lịch sử Tiến hóa và Các Mốc Chuẩn hóa IEEE
Verilog được tạo ra vào giữa thập niên 1980 bởi Phil Moorby tại Gateway Design Automation ban đầu như một ngôn ngữ phục vụ bộ mô phỏng Verilog-XL. Sau khi được mở công khai cho cộng đồng, ngôn ngữ được tổ chức IEEE chuẩn hóa qua các mốc:
1. **IEEE 1364-1995 (Verilog-95):** Bản chuẩn hóa đầu tiên. Khai báo cổng vào/ra còn rời rạc và rườm rà, chưa hỗ trợ mảng đa chiều cho bộ nhớ.
2. **IEEE 1364-2001 (Verilog-2001):** Bản nâng cấp mang tính bước ngoặt, đưa Verilog trở thành ngôn ngữ thiết kế RTL chủ lực. Các bổ sung cốt lõi gồm: khai báo cổng gộp chuẩn kiểu ANSI-C, danh sách độ nhạy tự động `always @(*)`, từ khóa hằng số phạm vi cục bộ `localparam`, cấu trúc `generate` để sinh phần cứng lặp lại, xử lý toán học có dấu `signed`, và mảng 2 chiều.
3. **IEEE 1364-2005 (Verilog-2005):** Bản hiệu đính kỹ thuật, bổ sung hàm tính logarit cơ số 2 `$clog2` (phục vụ tính độ rộng bus tham số hóa) và kiểu dây đơn nguồn lái `uwire`.
4. **IEEE 1800 (SystemVerilog):** SystemVerilog được chuẩn hóa lần đầu là **IEEE 1800-2005**. Từ **IEEE 1800-2009**, chuẩn Verilog (`IEEE 1364`) được hợp nhất vào `IEEE 1800` và `IEEE 1364` không còn được duy trì độc lập.

*Toàn bộ giáo trình này sử dụng thống nhất tập con chuẩn **Verilog (IEEE Std 1364-2001/2005)**.*

### 1.4.2. Các Lỗi Ngầm định Dễ Gặp trong Verilog
Verilog là một ngôn ngữ "lỏng" về mặt kiểu dữ liệu (*weakly typed language*). Ngôn ngữ cho phép một số cơ chế suy diễn tự động nhằm tạo sự linh hoạt, nhưng đây cũng chính là nguồn gốc của các lỗi thiết kế tiềm ẩn:
- **Ngầm định tạo dây dẫn 1-bit (`implicit wire`):** Nếu một tín hiệu chưa được khai báo trước đó mà xuất hiện ở ngõ ra của một phép khởi tạo module hoặc phép gán, trình biên dịch Verilog sẽ tự động tạo ra một đường dây kiểu `wire` có độ rộng mặc định 1-bit. Nếu tín hiệu đó thực tế là một bus dữ liệu nhiều bit (ví dụ 8-bit hoặc 32-bit), các bit cao sẽ bị cắt bỏ âm thầm mà không làm dừng biên dịch.
- **Tự động ép kiểu độ rộng bit và dấu:** Khi gán giữa hai bus khác độ rộng, các bit cao bị cắt bỏ nếu bus đích hẹp hơn; ngược lại, nếu bus đích rộng hơn, biểu thức chỉ được **mở rộng bit dấu (*sign-extension*) khi mọi toán hạng trong biểu thức đều có dấu (`signed`)**, còn nếu có bất kỳ toán hạng không dấu nào thì biểu thức được mở rộng bù `0`. Độ rộng trung gian tính theo ngữ cảnh biểu thức (bao gồm vế trái của phép gán), không phụ thuộc vào kiểu `signed`/`unsigned` của biến đích (chi tiết tại Chương 3, Mục 3.5.6 và Phụ lục A).

Để phòng tránh triệt để hai nhóm lỗi này, kỹ sư thiết kế cần tuân thủ hai quy tắc kỷ luật:
1. Đặt chỉ thị biên dịch `` `default_nettype none `` ở đầu các tệp mã nguồn để bắt buộc mọi tín hiệu phải được khai báo tường minh.
2. Luôn bật cờ kiểm tra nghiêm ngặt `-lint` của công cụ biên dịch để phát hiện sớm các cảnh báo về không đồng nhất độ rộng bit.

> [!WARNING]
> **Góc Vi Mạch:**
> Trong môi trường công nghiệp, cảnh báo (Warning) trong khâu biên dịch RTL được xử lý nghiêm ngặt như lỗi (Error). Mục tiêu của mọi tệp thiết kế chuẩn là đạt **`0 Errors, 0 Warnings`** (ngoại lệ duy nhất là các tệp phản mẫu `_bug` / `_antipatterns` cố ý tạo lỗi để minh họa — xem Phụ lục C).

> [!NOTE]
> **Ô Tự Kiểm Tra 1.4:**
> 1. Việc đưa khai báo danh sách cổng theo kiểu ANSI-C trong chuẩn Verilog-2001 mang lại lợi ích gì so với chuẩn Verilog-95 cũ?
> 2. Nếu bỏ qua chỉ thị `` `default_nettype none ``, điều gì sẽ xảy ra khi khi gõ nhầm tên một tín hiệu bus 8-bit trong một module?
> 
> *Đáp án gợi ý:*
> 1. Cho phép gộp khai báo chiều (input/output), kiểu dữ liệu (wire/reg) và độ rộng bit vào cùng một dòng ngay tại danh sách cổng, giúp mã ngắn gọn, trực quan và loại bỏ trùng lặp dễ gây lỗi.
> 2. Tên gõ nhầm tạo một đường dây `wire` ngầm định rộng **1 bit** nối vào cổng 8 bit; **7 bit còn lại** của cổng không có nguồn lái (trạng thái trở kháng cao `z`), và trình biên dịch thường chỉ phát cảnh báo lệch độ rộng cổng mà không dừng báo lỗi, gây sai chức năng khó truy vết.

---

## 1.5. Các cấp độ trừu tượng và 5 phong cách mô hình hóa Verilog

> **Mục tiêu mục 1.5:** Phân biệt các tầng trừu tượng phần cứng; áp dụng cú pháp và ứng dụng của 5 phong cách viết Verilog thông qua các mạch mẫu kế thừa.

### 1.5.1. Tháp Cấp độ Trừu tượng Phần cứng (Levels of Abstraction)
Trong kỹ thuật số, một thiết kế phức tạp được nhìn nhận dưới nhiều mức độ chi tiết khác nhau:

<p align="center"><img src="assets/ch01/fig01_abstraction_levels_pyramid.png" alt="Tháp 6 cấp độ trừu tượng phần cứng từ System Level xuống Physical Layout" width="780"/></p>
<p align="center"><em>Tháp 6 cấp độ trừu tượng phần cứng (Levels of Abstraction), trong đó cấp <strong>Register Transfer Level (RTL)</strong> là trọng tâm của thiết kế vi mạch số bằng Verilog.</em></p>

Tầng **RTL (Register Transfer Level)** là trung tâm của kỹ thuật vi mạch hiện đại: thiết kế được đặc tả thông qua trạng thái lưu trữ của các thanh ghi và các hàm logic tổ hợp biến đổi dữ liệu giữa các thanh ghi theo từng chu kỳ xung nhịp.

### 1.5.2. Mạch cộng bán phần 1-bit (`half_adder`) theo 5 Phong cách Mô hình hóa
Nếu "cấp độ trừu tượng" phản ánh mức độ chi tiết phần cứng, thì **Phong cách mô hình hóa (Modeling Style)** thể hiện cú pháp và cấu trúc ngữ pháp Verilog được sử dụng để diễn đạt mạch đó.

Xét mạch `half_adder` (Bảng 1.1) được hiện thực bằng 5 phong cách khác nhau trong cùng tệp `ex02_half_adder_styles.v`:

#### 1. Phong cách Mức cổng (Gate-level Modeling)
Mô tả mạch bằng cách gọi trực tiếp các phần tử cổng nguyên thủy (*built-in primitives*) của Verilog (`xor`, `and`, `or`, `not`). Cách viết này ánh xạ 1-1 với sơ đồ nguyên lý mạch logic:

```verilog
`timescale 1ns/1ps
`default_nettype none

module half_adder_gate (
    input  wire i_a,
    input  wire i_b,
    output wire o_sum,
    output wire o_carry
);
    xor u_xor (o_sum,   i_a, i_b);
    and u_and (o_carry, i_a, i_b);
endmodule

`default_nettype wire
```

#### 2. Phong cách Mức luồng dữ liệu (Dataflow Modeling)
Sử dụng câu lệnh gán liên tục `assign` kết hợp các toán tử logic và số học. Phong cách này diễn tả trực tiếp cách tín hiệu chạy qua các phép toán logic, rất gọn gàng và tối ưu cho các biểu thức tổ hợp:

```verilog
module half_adder_dataflow (
    input  wire i_a,
    input  wire i_b,
    output wire o_sum,
    output wire o_carry
);
    assign o_sum   = i_a ^ i_b;
    assign o_carry = i_a & i_b;
endmodule
```

#### 3. Phong cách Mức hành vi (Behavioral Modeling)
Mô tả mạch thông qua giải thuật xử lý bên trong khối thủ tục `always`. Với mạch tổ hợp, sử dụng danh sách độ nhạy tự động `always @(*)` và các biến ngõ ra phải được khai báo kiểu `reg`:

```verilog
module half_adder_behav (
    input  wire i_a,
    input  wire i_b,
    output reg  o_sum,
    output reg  o_carry
);
    always @(*) begin
        o_sum   = i_a ^ i_b;
        o_carry = i_a & i_b;
    end
endmodule
```

#### 4. Phong cách Mức cấu trúc phân cấp (Structural Modeling)
Không trực tiếp tính toán biểu thức logic bên trong, mà đóng vai trò liên kết: khởi tạo (*instantiate*) các module con đã thiết kế sẵn và kết nối dây dẫn giữa chúng. Đây là phương pháp chủ đạo để ghép nối các khối lớn trong thiết kế vi mạch:

```verilog
module cell_xor2 (input wire i_x, i_y, output wire o_z);
    assign o_z = i_x ^ i_y;
endmodule

module cell_and2 (input wire i_x, i_y, output wire o_z);
    assign o_z = i_x & i_y;
endmodule

module half_adder_struct (
    input  wire i_a,
    input  wire i_b,
    output wire o_sum,
    output wire o_carry
);
    cell_xor2 u_sum   (.i_x(i_a), .i_y(i_b), .o_z(o_sum));
    cell_and2 u_carry (.i_x(i_a), .i_y(i_b), .o_z(o_carry));
endmodule
```

#### 5. Phong cách Mức chuyển mạch transistor (Switch-level Modeling — Tham khảo)
Mô tả mạch ở tầng vật lý thấp nhất bằng các khóa chuyển mạch transistor **PMOS** và **NMOS** công nghệ CMOS gắn vào đường cấp nguồn `supply1` (Vdd) và `supply0` (Gnd) — ví dụ ghép 4 cổng `cmos_nand2` và 1 cổng đảo `cmos_inv` để hiện thực `half_adder_switch`. Vì phong cách này không dùng trong luồng tổng hợp RTL hiện đại, toàn văn mã nguồn cài đặt (`src/appB/ex01_switch_level_cmos.v`), phân tích bán dẫn và các toán tử độ mạnh tín hiệu được tách gọn sang **[Phụ lục B](Phu_Luc_B_Switch_Level_UDP_Va_Strength.md)** để tập trung tối đa thời lượng Chương 1 cho bốn phong cách cốt lõi trên.

<table align="center">
  <thead>
    <tr>
      <th align="center">Phong cách mô hình</th>
      <th align="center">Từ khóa đặc trưng</th>
      <th align="center">Mức trừu tượng</th>
      <th align="center">Khả năng tổng hợp RTL</th>
      <th align="center">Ứng dụng điển hình</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td align="left"><strong>Behavioral</strong></td>
      <td align="center"><code>always</code>, <code>if-else</code>, <code>case</code></td>
      <td align="center">Cao</td>
      <td align="center">Rất tốt (khi tuân thủ chuẩn)</td>
      <td align="justify">Mô tả mạch tuần tự, máy trạng thái FSM, logic có điều kiện phức tạp.</td>
    </tr>
    <tr>
      <td align="left"><strong>Dataflow</strong></td>
      <td align="center"><code>assign</code>, toán tử <code>^ &amp; | ?:</code></td>
      <td align="center">Trung bình - Cao</td>
      <td align="center">Tổng hợp tốt khi không dùng trễ (<code>#delay</code>) và tránh toán tử không tổng hợp được (<code>/</code>, <code>%</code>, <code>**</code> với biến)</td>
      <td align="justify">Mô tả mạch tổ hợp, biểu thức Boole, dồn kênh MUX, phép toán số học bus.</td>
    </tr>
    <tr>
      <td align="left"><strong>Gate-level</strong></td>
      <td align="center"><code>and</code>, <code>or</code>, <code>xor</code>, <code>not</code></td>
      <td align="center">Trung bình - Thấp</td>
      <td align="center">Tổng hợp được (netlist)</td>
      <td align="justify">Xuất hiện trong tệp Netlist sau tổng hợp hoặc khi cần chèn cell chuyên biệt.</td>
    </tr>
    <tr>
      <td align="left"><strong>Structural</strong></td>
      <td align="center">Khởi tạo module <code>u_name (...)</code></td>
      <td align="center">Mọi mức</td>
      <td align="center">Rất tốt</td>
      <td align="justify">Tích hợp hệ thống phân cấp tầng trên cùng (Top-level Integration).</td>
    </tr>
    <tr>
      <td align="left"><strong>Switch-level</strong></td>
      <td align="center"><code>pmos</code>, <code>nmos</code>, <code>cmos</code></td>
      <td align="center">Rất thấp (Transistor)</td>
      <td align="center">Không dùng cho tổng hợp RTL</td>
      <td align="justify">Thiết kế thư viện ô chuẩn tùy biến (Custom Standard Cell Library).</td>
    </tr>
  </tbody>
</table>

<p align="center"><em>Bảng 1.3: Bảng đối chiếu tổng hợp 5 phong cách mô hình hóa Verilog.</em></p>

#### Ví dụ 1.2: Thiết kế mạch cộng bán phần 1-bit theo 5 phong cách mô hình hóa Verilog
Để xác minh 5 phong cách trên mô tả hoàn toàn cùng một chức năng logic, đưa cả 5 module vào cùng một Testbench `tb_ex02_half_adder_compare.v`. Kết quả chạy trên ModelSim:

```text
=== DOI CHIEU 5 PHONG CACH HALF ADDER ===
a b | Behav | Dataflow | Gate | Struct | Switch | Trang thai
0 0 |  0 0  |   0 0    | 0 0  |  0 0   |  0 0   | PASS
0 1 |  1 0  |   1 0    | 1 0  |  1 0   |  1 0   | PASS
1 0 |  1 0  |   1 0    | 1 0  |  1 0   |  1 0   | PASS
1 1 |  0 1  |   0 1    | 0 1  |  0 1   |  0 1   | PASS
KET LUAN: Ca 5 phong cach khop nhau 100% (0 loi).
```

### 1.5.3. Kế thừa Mạch Tổ hợp thành Thiết kế RTL Đồng bộ
Trong hệ thống số thực tế, các khối tổ hợp không đứng cô lập mà luôn được chốt ngõ ra bằng các thanh ghi Flip-Flop theo xung đồng hồ (*Clock*). Mô hình chuẩn của vi mạch số là: **Logic tổ hợp + Thanh ghi lưu trạng thái**.

#### Ví dụ 1.3: Thiết kế mạch cộng bán phần đồng bộ chốt ngõ ra qua Flip-Flop
Kế thừa trực tiếp module `half_adder_dataflow` của Ví dụ 1.2 làm lõi tính toán, và chốt ngõ ra bằng cặp Flip-Flop đồng bộ hoạt động theo cạnh lên `posedge i_clk` và chân xóa bất đồng bộ `negedge i_rst_n` (`ex03_half_adder_rtl_sync.v`):

<p align="center"><img src="assets/ch01/fig01_half_adder_rtl_sync_arch.png" alt="Kiến trúc bộ cộng bán phần đồng bộ half_adder_rtl_sync" width="780"/></p>
<p align="center"><em>Sơ đồ khối phần cứng của module <code>half_adder_rtl_sync</code>: lõi tổ hợp <code>half_adder_dataflow</code> kết nối tới cặp D-FF chốt ngõ ra đồng bộ theo <code>posedge i_clk</code> và xóa bất đồng bộ mức thấp <code>negedge i_rst_n</code>.</em></p>

```verilog
`timescale 1ns/1ps
`default_nettype none

module half_adder_rtl_sync (
    input  wire i_clk,
    input  wire i_rst_n,
    input  wire i_a,
    input  wire i_b,
    output reg  o_sum,
    output reg  o_carry
);
    wire w_sum_comb;
    wire w_carry_comb;

    // Ke thua truc tiep loi to hop tu Vi du 1.2
    half_adder_dataflow u_comb (
        .i_a     (i_a),
        .i_b     (i_b),
        .o_sum   (w_sum_comb),
        .o_carry (w_carry_comb)
    );

    // Thanh ghi ngo ra dong bo theo xung clock, Reset bat dong bo muc thap
    always @(posedge i_clk or negedge i_rst_n) begin
        if (!i_rst_n) begin
            o_sum   <= 1'b0;
            o_carry <= 1'b0;
        end else begin
            o_sum   <= w_sum_comb;
            o_carry <= w_carry_comb;
        end
    end
endmodule

`default_nettype wire
```

Kết quả mô phỏng trên ModelSim qua tệp `tb_ex03_half_adder_rtl_sync.v` (chu kỳ clock $10\text{ ns}$, cạnh lên tại $25, 35, 45, 55, 65\text{ ns}$) khẳng định ngõ ra cập nhật đúng sau mỗi cạnh lên xung clock **và bị xóa về `0` tức thời tại mốc `59 ns` khi hạ `rst_n = 0` giữa chu kỳ clock** (chưa đến cạnh lên `65 ns`), chứng minh trực tiếp bản chất **Reset bất đồng bộ** (mở đường cho Bài 1.10):

```text
=== KIEM CHUNG VI DU 1.3: HALF ADDER RTL DONG BO ===
Thoi diem | rst_n a b | o_sum o_carry | Ghi chu
   26 ns  |   1   0 0 |   0     0     | Chot tai canh len clk
   36 ns  |   1   0 1 |   1     0     | Chot tai canh len clk
   46 ns  |   1   1 0 |   1     0     | Chot tai canh len clk
   56 ns  |   1   1 1 |   0     1     | Chot tai canh len clk
   59 ns  |   0   1 1 |   0     0     | Reset bat dong bo giua chu ky!
KET LUAN: Mach dong bo RTL chot dung va xoa Reset bat dong bo tuc thoi (0 loi).
```

### 1.5.4. Ôn tập Kỹ thuật Số: Bộ chọn kênh MUX 2:1 theo 4 Phong cách Thiết kế

#### Ví dụ 1.4: Thiết kế bộ chọn kênh MUX 2:1 theo 4 phong cách mô hình hóa
Để củng cố kỹ năng mô hình hóa, xây dựng bộ chọn kênh 1-bit MUX 2:1 ($y = sel \cdot d_1 + \overline{sel} \cdot d_0$) bằng 4 phong cách song song trong `ex04_mux2_styles_compare.v`:
1. **`mux2_gate` (Mức cổng cơ bản):** Cổng `not`, `and`, `or`.
2. **`mux2_nand` (Cổng phổ quát NAND2):** Biến đổi De Morgan chỉ dùng đúng 4 cổng `nand`.
3. **`mux2_dataflow` (Mức luồng dữ liệu):** Dùng toán tử điều kiện `assign o_y = i_sel ? i_d1 : i_d0;`.
4. **`mux2_behav` (Mức hành vi):** Dùng `always @(*)` kết hợp rẽ nhánh `if-else`.

```verilog
`timescale 1ns/1ps
`default_nettype none

module mux2_gate (input wire i_d0, i_d1, i_sel, output wire o_y);
    wire w_sel_n, w_t0, w_t1;
    not u_inv  (w_sel_n, i_sel);
    and u_and0 (w_t0, i_d0, w_sel_n);
    and u_and1 (w_t1, i_d1, i_sel);
    or  u_or   (o_y, w_t0, w_t1);
endmodule

module mux2_nand (input wire i_d0, i_d1, i_sel, output wire o_y);
    wire w_sel_n, w_n0, w_n1;
    nand u_inv (w_sel_n, i_sel, i_sel);
    nand u_n0  (w_n0, i_d0, w_sel_n);
    nand u_n1  (w_n1, i_d1, i_sel);
    nand u_out (o_y, w_n0, w_n1);
endmodule

module mux2_dataflow (input wire i_d0, i_d1, i_sel, output wire o_y);
    assign o_y = i_sel ? i_d1 : i_d0;
endmodule

module mux2_behav (input wire i_d0, i_d1, i_sel, output reg o_y);
    always @(*) begin
        if (i_sel)
            o_y = i_d1;
        else
            o_y = i_d0;
    end
endmodule

`default_nettype wire
```

Kết quả kiểm chứng vét cạn cả 8 tổ hợp trên ModelSim bằng `tb_ex04_mux2_compare.v` đạt tính tương đương 100% (`PASS 8/8 tổ hợp`). Module `mux2_dataflow` sẽ được kế thừa trực tiếp sang Chương 2 để ghép thành MUX 4:1 phân cấp.

> [!WARNING]
> **Góc Vi Mạch:**
> Trong thiết kế vi mạch hiện đại, hơn 90% mã nguồn RTL được xây dựng từ sự phối hợp giữa phong cách **Dataflow** (cho các phép toán bus và điều kiện ngắn) và **Behavioral** (cho máy trạng thái và logic rẽ nhánh phức tạp). Phong cách **Structural** được sử dụng ở tầng đỉnh để liên kết các khối lại với nhau.

> [!NOTE]
> **Ô Tự Kiểm Tra 1.5:**
> 1. Tại sao trong phong cách Behavioral, ngõ ra `o_sum` của module `half_adder_behav` bắt buộc phải được khai báo bằng từ khóa `reg`, mặc dù mạch tổng hợp ra hoàn toàn là mạch tổ hợp không có Flip-Flop?
> 2. Phong cách mô hình hóa nào trong 5 phong cách trên không được các công cụ tổng hợp RTL thương mại chấp nhận để sinh mạch ASIC/FPGA?
> 3. Mô hình RTL chuẩn mực kết hợp giữa thành phần nào và thành phần nào?
> 
> *Đáp án gợi ý:*
> 1. Vì quy tắc cú pháp Verilog bắt buộc mọi biến nhận giá trị gán bên trong khối thủ tục (`always`, `initial`) phải mang kiểu `reg`; từ khóa `reg` ở đây chỉ là quy ước ngữ pháp, không đồng nghĩa với thanh ghi vật lý.
> 2. Phong cách Switch-level (sử dụng `pmos`, `nmos`, `cmos`).
> 3. Kết hợp giữa khối mạch logic tổ hợp (tính toán hàm Boole) và khối thanh ghi đồng bộ (Flip-Flop chốt trạng thái theo nhịp xung clock).

---

## 1.6. Thực hành biên dịch và kiểm chứng trên ModelSim

> **Mục tiêu mục 1.6:** Áp dụng thành công quy trình thao tác trên công cụ kiểm chứng ModelSim, tự động hóa quy trình chạy và biết cách khai thác cửa sổ dạng sóng.

### 1.6.1. Tự động hóa kiểm chứng bằng Kịch bản `.do`
Để loại bỏ các thao tác chuột lặp đi lặp lại và đảm bảo tính tái lập kết quả, mọi ví dụ của Chương 1 được đóng gói trong thư mục `src/ch01/` kèm tệp kịch bản `run_all_ch01.do`.

Quy trình thực hiện:
1. Mở phần mềm **ModelSim**.
2. Chọn menu **File → Change Directory...** và trỏ đến thư mục `src/ch01`.
3. Tại cửa sổ **Transcript**, gõ lệnh:
   ```tcl
   do run_all_ch01.do
   ```
   *(Hoặc thực thi nhanh từ cửa sổ dòng lệnh PowerShell/Command Prompt: `vsim -c -do "do run_all_ch01.do; quit -f"`).*
4. Trình mô phỏng tự động biên dịch riêng nhóm tệp mã sạch (`ex01_rtl_good.v`, `ex02`–`ex04` và các Testbench) với cờ chuẩn `-vlog01compat -lint` đạt `Errors: 0, Warnings: 0`, sau đó biên dịch riêng tệp phản mẫu `ex01_antipatterns.v` (nơi các cảnh báo về trễ `#5` hoặc thiếu độ nhạy là dự kiến) và in toàn bộ kết quả kiểm chứng các Ví dụ 1.1 đến 1.4 lên cửa sổ Transcript.

### 1.6.2. Quy trình 4 bước Mở và Phân tích Dạng sóng (Waveform)
Khi làm bài tập thực hành hoặc xử lý lỗi logic phức tạp, cần quan sát diễn biến tín hiệu trên trục thời gian:

```tcl
# Bước 1: Khởi tạo thư viện làm việc chuẩn
vlib work
vmap work work

# Bước 2: Biên dịch tệp mã sạch, tệp phản mẫu và tệp testbench với cờ kiểm tra nghiêm ngặt
vlog -vlog01compat -lint ex01_rtl_good.v ex01_antipatterns.v tb_ex01_sim_vs_synth.v

# Bước 3: Nạp Testbench vào trình mô phỏng, bảo toàn tín hiệu nội bộ
vsim -voptargs=+acc work.tb_ex01_sim_vs_synth

# Bước 4: Đưa tín hiệu lên cửa sổ sóng, chạy hết mô phỏng và căn chỉnh góc nhìn
add wave -r /*
run -all
wave zoom full
```

Khi chỉnh sửa mã Verilog, không cần tắt phần mềm. Chỉ cần gõ lại lệnh biên dịch `vlog` cho tệp vừa sửa, rồi gõ `restart -f; run -all`, dạng sóng sẽ lập tức cập nhật trạng thái mới.

> [!WARNING]
> **Góc Vi Mạch:**
> Cờ `-voptargs=+acc` trong lệnh `vsim` chỉ thị công cụ tối ưu hóa giữ lại đầy đủ khả năng truy cập các nút tín hiệu nội bộ. Nếu không có cờ này, bộ tối ưu hóa có thể lược bỏ các dây trung gian, khiến cửa sổ Wave không hiển thị được tín hiệu cần khảo sát.

> [!NOTE]
> **Ô Tự Kiểm Tra 1.6:**
> 1. Tệp kịch bản `.do` trong ModelSim sử dụng ngôn ngữ kịch bản nào?
> 2. Lệnh nào trong ModelSim cho phép xóa trạng thái mô phỏng hiện tại để chạy lại từ thời điểm 0 ns mà không cần nạp lại môi trường từ đầu?
> 
> *Đáp án gợi ý:*
> 1. Ngôn ngữ kịch bản Tcl (Tool Command Language).
> 2. Lệnh `restart -f`.

---

## 1.7. Tóm tắt Chương 1 & Nguyên tắc Cốt lõi trong Thiết kế Vi mạch

1. **Quy trình vi mạch đòi hỏi tính toàn vẹn:** Đi đúng luồng: Bản đặc tả → Mã RTL → Mô phỏng chức năng → Tổng hợp logic & Pre-layout STA → Place & Route → Sign-off STA & Mô phỏng hậu định tuyến (SDF) → Hiện thực vật lý (Bitstream cho FPGA hoặc DRC/LVS + GDSII cho ASIC).
2. **Ranh giới Simulation vs Synthesis:** Mã chạy đúng trên simulator chưa chắc tổng hợp được thành phần cứng. Không nên dùng các chỉ thị thời gian ảo (`#delay`, `initial`) trong mã thiết kế RTL.
3. **Danh sách độ nhạy đầy đủ:** Sử dụng `always @(*)` cho mạch tổ hợp để tránh hiện tượng mô phỏng chạy lệch so với phần cứng thật.
4. **Tư duy phần cứng song song:** Mạch số là tập hợp các khối vật lý cùng chạy đồng thời. Thứ tự các câu lệnh `assign` hoặc các khối `always` trong văn bản không quyết định thứ tự thực thi vật lý.
5. **Bộ đôi phong cách RTL chủ lực:** Kết hợp **Dataflow** (`assign`) và **Behavioral** (`always`) để mô tả chức năng lõi; sử dụng **Structural** để ghép nối phân cấp ở tầng đỉnh.
6. **Kỷ luật thiết kế sạch:** Luôn khai báo tường minh kiểu tín hiệu, sử dụng cờ biên dịch `-lint` và duy trì mục tiêu **0 Errors, 0 Warnings**.


### Bảng Kế thừa IP Chương 1

| Hạng mục | Tệp / Module cốt lõi | Vai trò trong chuỗi kế thừa toàn giáo trình |
| :--- | :--- | :--- |
| **Kế thừa từ chương trước** | *(Chương nền tảng mở đầu)* | Khởi lập kỷ luật `` `timescale 1ns/1ps ``, `` `default_nettype none `` và biên dịch `vlog -vlog01compat -lint` |
| **Xây dựng tại Chương 1** | `ex01_rtl_good.v`, `ex01_antipatterns.v`, `ex02_half_adder_styles.v`, `ex03_half_adder_rtl_sync.v`, `ex04_mux2_styles_compare.v` | Đóng gói 4 phong cách thiết kế cho `half_adder` và `mux2`; chuẩn hóa mô-đun dùng chung sang `src/lib/half_adder.v` và `src/lib/mux2.v` |
| **Tái sử dụng ở chương sau** | `src/lib/half_adder.v`, `src/lib/mux2.v` | Ghép phân cấp `full_adder_1bit`, `adder_4bit`, `mux4_from_mux2`, `dec3to8` ở **Chương 2** và **Chương 4** |

---

> **Học liệu đi kèm Chương 1:**  
> - **Bài tập chương:** [`Bai_Tap/Bai_Tap_Chuong_01.md`](../Bai_Tap/Bai_Tap_Chuong_01.md)  
> - **Slide bài giảng:** [`Slide_Chuong_01_Tong_Quan_Vi_Mach_Va_Verilog.pptx`](../Slide_Bai_Giang/Slide_Chuong_01_Tong_Quan_Vi_Mach_Va_Verilog.pptx) · [Bản Markdown](../Slide_Bai_Giang/Slide_Chuong_01_Tong_Quan_Vi_Mach_Va_Verilog.md)
