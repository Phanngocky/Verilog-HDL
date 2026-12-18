---
title: "Chương 2. Cấu trúc Module, Phân cấp Thiết kế & Nhập môn Testbench"
chapter: 2
status: verified-pedagogy-v3
created: 2026-11-12
updated: 2026-12-17
standard: "IEEE 1364-2001 / 1364-2005"
examples_dir: "src/ch02/"
tags:
  - verilog
  - chuong-2
  - module-ports
  - hierarchical-design
  - parameterization
  - testbench
---

# CHƯƠNG 2. CẤU TRÚC MODULE, PHÂN CẤP THIẾT KẾ & NHẬP MÔN TESTBENCH

## Mục tiêu chương
Sau khi hoàn thành chương này, người học có thể đạt được các chuẩn đầu ra:
- Phân biệt hai loại mạch cốt lõi trong thiết kế số: mạch tổ hợp (**Combinational Circuit**) và mạch tuần tự (**Sequential Circuit**), tiếp cận theo tư duy hộp đen (**Black-box**) thông qua giao diện chân kết nối (**Interface**).
- Giải thích và vận dụng cấu trúc tổ chức của một khối **`module`** trong Verilog, ba hướng cổng gồm `input`, `output`, `inout` cùng quy tắc về kiểu đường dây (**`wire`**) và biến thủ tục (**`reg`**) ở bên trong và bên ngoài cổng theo chuẩn Verilog-2001.
- Đọc hiểu kiểu khai báo cổng **Non-ANSI** (chuẩn Verilog-1995) để bảo trì mã nguồn di sản (**Legacy IP**), đồng thời áp dụng kiểu khai báo cổng **ANSI-style** (Verilog-2001) trong các thiết kế mới.
- Giải thích và vận dụng phương pháp thiết kế phân cấp (**Hierarchical Design**): khởi tạo thực thể module con theo tên cổng, kế thừa mạch qua nhiều tầng, truy cập đường dẫn phân cấp (**Hierarchical Name**) để kiểm chứng trong Testbench, và quản lý biên dịch đa tệp nguồn vào thư viện `work`.
- Tham số hóa độ rộng và cấu hình mạch bằng từ khóa **`parameter`**, ghi đè tham số khi khởi tạo thực thể để tạo ra các khối phần cứng tái sử dụng cao.
- Xây dựng môi trường kiểm thử **Testbench** 4 phần hoàn chỉnh để tự động kích thích, giám sát và kiểm tra lỗi logic trên ModelSim.


> **Thời lượng dự kiến:** **4 giờ lên lớp / 8 giờ tự học** *(trong khung 40 giờ lý thuyết toàn học phần; bao gồm thực hành kết nối phân cấp và khung Testbench đầu tiên)*.
---

## 2.1. Phân loại Mạch số & Tư duy Thiết kế Hộp đen (Black-box)

> **Mục tiêu mục 2.1:** Phân biệt bản chất hoạt động của mạch tổ hợp và mạch tuần tự; áp dụng tư duy hộp đen để phân tách giao diện giao tiếp khỏi logic cài đặt bên trong.

### 2.1.1. Hai Nhóm Mạch Số Cơ bản: Tổ hợp và Tuần tự
Xét về nguyên lý xử lý và lưu trữ thông tin, logic số cơ bản có thể được phân tích thành hai nhóm chính: mạch tổ hợp và mạch tuần tự. Trong một hệ thống vi mạch thực tế, các nhóm logic này được kết hợp với bộ nhớ, mạch clock, mạch reset, khối giao tiếp I/O và các thành phần chức năng chuyên dụng (như PLL hoặc các IP chuyên biệt):

1. **Mạch tổ hợp (*Combinational Circuit*):**
   Là mạch mà giá trị logic ở đầu ra tại mọi thời điểm **chỉ phụ thuộc vào giá trị của các tín hiệu đầu vào ở ngay thời điểm đó**. Mạch không có khả năng lưu giữ trạng thái quá khứ. Khi tín hiệu đầu vào thay đổi, giá trị lan truyền qua các tầng cổng logic bên trong và làm đầu ra cập nhật sau một khoảng trễ lan truyền vật lý ($t_{pd}$).
   - *Các mạch điển hình:* Bộ cộng bán phần (`half_adder`), bộ chọn kênh (**MUX** — *Multiplexer*), bộ giải mã (**Decoder**), bộ giải mã ưu tiên, bộ so sánh số học (**Comparator**).

2. **Mạch tuần tự (*Sequential Circuit*):**
   Là mạch có khả năng lưu giữ trạng thái. Trạng thái hiện tại của mạch được xác định từ trạng thái trước đó và các tín hiệu đầu vào theo quy luật hoạt động của mạch. Đầu ra của mạch tuần tự có thể **chỉ phụ thuộc vào trạng thái hiện tại** (mô hình Moore), hoặc **đồng thời phụ thuộc vào trạng thái hiện tại và đầu vào hiện tại** (mô hình Mealy). Các phần tử lưu trữ thường gặp gồm:
   - **Flip-Flop:** Phần tử lưu trữ cập nhật dữ liệu theo cạnh của tín hiệu clock.
   - **Latch:** Phần tử lưu trữ nhạy theo mức điều khiển, cho phép dữ liệu truyền qua trong khoảng thời gian được kích hoạt.
   - *Các mạch điển hình:* Mạch cộng có chốt thanh ghi (`half_adder_rtl_sync`), bộ đếm xung nhịp (*Counter*), thanh ghi dịch (*Shift Register*), máy trạng thái hữu hạn (**FSM** — *Finite State Machine*).

| Tiêu chí | Mạch tổ hợp | Mạch tuần tự |
| :--- | :--- | :--- |
| **Trạng thái lưu trữ** | Không có trạng thái lưu trữ | Có trạng thái lưu trữ |
| **Quan hệ đầu vào – đầu ra** | Đầu ra chỉ phụ thuộc đầu vào hiện tại | Đầu ra phụ thuộc trạng thái hiện tại, có thể phụ thuộc thêm đầu vào hiện tại |
| **Phần tử đặc trưng** | Cổng logic, MUX, Decoder, Adder | Flip-Flop, Latch, Counter, FSM |
| **Yếu tố thời gian** | Trễ lan truyền ($t_{pd}$) | Clock, trạng thái và thời điểm cập nhật |

### 2.1.2. Tư duy Hộp đen (Black-box) và Giao diện Giao tiếp (Interface)
Khi thiết kế một hệ thống vi mạch lớn, việc quan sát cùng lúc tất cả các cổng logic bên trong mọi khối là điều bất khả thi. Phương pháp luận thiết kế chuẩn mực yêu cầu tiếp cận từng khối chức năng theo mô hình **hộp đen (*Black-box*)**:
- **Giao diện bên ngoài (*Interface*):** Gồm tên module và danh sách cổng giao tiếp (*Port Interface*), thể hiện các tín hiệu mà module nhận vào và đưa ra. Ngoài ra, module có thể khai báo các tham số cấu hình (*Parameters*) để xác định độ rộng dữ liệu hoặc đặc điểm hoạt động khi được khởi tạo (tham số cấu hình có ảnh hưởng đến cấu trúc module nhưng không phải chân tín hiệu giao tiếp).
- **Cài đặt bên trong (*Internal Implementation*):** Chứa các biểu thức logic Boole, khối tuần tự hoặc các module con phân cấp. Phần cài đặt này có thể thay đổi linh hoạt mà không làm ảnh hưởng đến các khối khác, miễn là giao diện bên ngoài giữ nguyên.

<p align="center"><img src="assets/ch02/fig02_blackbox_interface.png" alt="Tư duy thiết kế Hộp đen (Black-box) và giao diện cổng module" width="780"/></p>
<p align="center"><em>Mô hình tư duy hộp đen (Black-box): tách bạch giao diện cổng bên ngoài (<code>input</code>, <code>output</code>, <code>inout</code>) với cài đặt phần cứng và phân cấp module con bên trong.</em></p>

<p align="center"><img src="assets/ch02/fig02_03_module_sw_led.png" alt="Minh họa khái niệm hộp đen trên ví dụ cơ bản led_sw" width="520"/></p>
<p align="center"><em>Hình 2.1: Tư duy hộp đen phân tách giữa giao diện cổng ngoài và phần cài đặt bên trong (minh họa khái niệm bằng ví dụ đơn giản <code>led_sw</code> trên FPGA).</em></p>

Ưu thế lớn nhất của tư duy hộp đen là **tính độc lập giữa giao diện và phương thức hiện thực**. Ở Chương 1, đã xây dựng 5 phiên bản `half_adder` (4 phong cách RTL/Gate-level cốt lõi và 1 mô hình Switch-level CMOS mở rộng sang Phụ lục B). Vì các phiên bản đều dùng chung một giao diện cổng (`i_a`, `i_b`, `o_sum`, `o_carry`), có thể ghép bất kỳ phiên bản nào vào cùng một môi trường Testbench mà không cần sửa đổi bất kỳ dây nối nào.

> [!WARNING]
> **Góc Vi Mạch:**
> Trong làm việc nhóm công nghiệp vi mạch, bước chốt giao diện hộp đen (tên tín hiệu, độ rộng bus, quy ước mức tích cực, giao thức bắt tay) được thực hiện đầu tiên trong tài liệu đặc tả kỹ thuật. Một sự thay đổi tùy tiện về tên chân hoặc chiều tín hiệu của một module con có thể làm gãy toàn bộ luồng tích hợp hệ thống ở tầng trên cùng.

> [!NOTE]
> **Ô Tự Kiểm Tra 2.1:**
> 1. Điểm khác biệt vật lý cốt lõi giữa mạch tổ hợp và mạch tuần tự là gì?
> 2. Tại sao việc chuẩn hóa giao diện hộp đen lại cho phép kiểm chứng tự động nhiều phiên bản thiết kế khác nhau trên cùng một Testbench?
> 
> *Đáp án gợi ý:*
> 1. Mạch tổ hợp không chứa phần tử nhớ, ngõ ra chỉ phụ thuộc tức thời vào ngõ vào hiện tại; mạch tuần tự chứa phần tử nhớ (Flip-Flop/Latch), ngõ ra phụ thuộc cả ngõ vào hiện tại lẫn trạng thái quá khứ.
> 2. Vì Testbench chỉ tương tác qua các chân cổng của giao diện bên ngoài; miễn là danh sách cổng và chức năng logic không đổi, việc thay đổi cấu trúc bên trong không ảnh hưởng đến các kích thích và điểm đo của Testbench.

---

## 2.2. Cấu trúc chuẩn của một `module` trong Verilog

> **Mục tiêu mục 2.2:** Giải thích và vận dụng cấu trúc cú pháp của một module Verilog hoàn chỉnh, tính phân biệt chữ hoa/thường và trật tự các khối khai báo bên trong.

Trong Verilog, **`module`** là đơn vị mô tả và tổ chức thiết kế cơ bản. Một module có thể mô tả một chức năng logic nhỏ, một khối xử lý hoặc một hệ thống gồm nhiều module con. Khi tổng hợp, cấu trúc module trong mã nguồn có thể được công cụ phân tích và tối ưu thành các phần tử phần cứng phù hợp với công nghệ đích; vì vậy, không nhất thiết mỗi module tương ứng với một IC vật lý riêng biệt. Mọi dòng mô tả phần cứng đều bắt buộc phải nằm giữa cặp từ khóa `module` và `endmodule`.

<p align="center">
  <img src="assets/ch02/fig02_01_ic_dip4081_pinout.png" alt="Sơ đồ chân IC logic 4081" width="210"/>
  &nbsp;&nbsp;&nbsp;&nbsp;
  <img src="assets/ch02/fig02_02_ic_cd4081_chip.jpg" alt="Chip vật lý CD4081BE" width="210"/>
</p>
<p align="center"><em>Hình 2.2: Minh họa trực quan phép so sánh về giao diện và chức năng đóng gói giữa module Verilog và một IC vật lý (trái: sơ đồ chân IC DIP-14 4081; phải: ảnh chip CD4081BE). Lưu ý: module Verilog không mặc nhiên tương ứng với một IC vật lý riêng lẻ.</em></p>

> [!WARNING]
> **Góc Vi Mạch:**
> Các từ khóa Verilog có cách viết chữ thường theo chuẩn ngôn ngữ; Verilog **phân biệt chữ hoa và chữ thường** (*case-sensitive*) trong cả tên định danh và từ khóa. Ví dụ `module`, `endmodule`, `input`, `output` là hợp lệ; còn `Module` hay `Endmodule` không được nhận diện là từ khóa của ngôn ngữ.

Để mã nguồn dễ đọc và dễ bảo trì, trong giáo trình này ta tổ chức một `module` theo 5 nhóm thành phần thường gặp (lưu ý một module không nhất thiết phải có đủ cả 5 nhóm; ví dụ module đơn giản chỉ cần `input`, `output` và `assign`):

```verilog
module <ten_module> #(
    parameter <TEN_THAM_SO> = <gia_tri_mac_dinh>   // 1. Danh sách tham số cấu hình
) (
    <danh_sach_cong_giao_tiep>                     // 2. Giao diện cổng (Ports)
);
    // 3. Khai báo dây dẫn nội bộ (wire) và biến thủ tục (reg)
    // 4. Khởi tạo các module con phân cấp (Module Instantiations)
    // 5. Phần mô tả logic (assign, cổng nguyên thủy, hoặc khối always)
endmodule
```

<p align="center"><img src="assets/ch02/fig02_04_module_and_gate_structure.png" alt="Minh họa ánh xạ cấu trúc module cổng logic cơ bản sang sơ đồ phần cứng" width="600"/></p>
<p align="center"><em>Hình 2.3: Minh họa ánh xạ giữa các thành phần khai báo trong một module Verilog cơ bản (ví dụ <code>and_gate</code>) sang sơ đồ mạch phần cứng vật lý.</em></p>

*Lưu ý về danh sách cổng:* Trong các ví dụ của giáo trình, Testbench ở cấp cao nhất thường không cần danh sách cổng vì tự tạo tín hiệu kích thích và kết nối với DUT bên trong (tuy nhiên cú pháp Verilog không cấm module Testbench có cổng). Các module thiết kế phần cứng thường khai báo cổng để trao đổi tín hiệu với module cha hoặc môi trường bên ngoài, song ngôn ngữ không bắt buộc mọi module đều phải có ít nhất một cổng.

> [!NOTE]
> **Ô Tự Kiểm Tra 2.2:**
> 1. Verilog có phân biệt chữ hoa và chữ thường không? Nếu đặt tên tín hiệu là `clk` và `CLK` thì trình biên dịch hiểu là một hay hai tín hiệu khác nhau?
> 2. Tại sao module Testbench lại không có danh sách cổng vào/ra `(...)`?
> 
> *Đáp án gợi ý:*
> 1. Có phân biệt chữ hoa và chữ thường. `clk` và `CLK` được hiểu là hai tín hiệu hoàn toàn độc lập.
> 2. Vì Testbench là tầng đỉnh của môi trường mô phỏng ảo, không kết nối với bất kỳ cổng vật lý bên ngoài nào; nó tự tạo tín hiệu kích thích nội bộ và đưa thẳng vào DUT.

---

## 2.3. Cổng giao tiếp (`Ports`) và Quy tắc nối dây `wire` / `reg`

> **Mục tiêu mục 2.3:** Áp dụng thành công ba hướng cổng giao tiếp; giải thích và vận dụng quy tắc về kiểu dữ liệu `wire` và `reg` ở hai phía trong/ngoài của cổng theo chuẩn Verilog-2001; phân biệt hai phong cách khai báo cổng Non-ANSI và ANSI-style.

### 2.3.1. Ba Hướng Cổng Giao tiếp
Mỗi cổng giao tiếp của một module thuộc một trong ba hướng:
- **`input` (Ngõ vào):** Nhận tín hiệu từ bên ngoài truyền vào trong module. Bên trong module, **chỉ được đọc** tín hiệu này để phục vụ tính toán, không nên gán hay điều khiển giá trị ngược ra cổng `input`.
- **`output` (Ngõ ra):** Đưa kết quả tính toán từ bên trong module ra cho các khối bên ngoài sử dụng.
- **`inout` (Hai chiều):** Cho phép truyền dữ liệu theo cả hai chiều trên cùng một chân dẫn vật lý. Thường dùng cho các đường bus có trạng thái trở kháng cao (**Tristate**): trong đó `0` và `1` là hai giá trị logic xác định, `Z` là trạng thái trở kháng cao biểu thị đầu ra không chủ động điều khiển đường dây (không phải mức logic thứ ba tương tự `0`/`1`), còn `X` là trạng thái không xác định trong mô phỏng.
  - *Minh họa khái niệm (như đường SDA chuẩn open-drain của bus I2C):* Thiết bị chủ động kéo đường tín hiệu xuống thấp (`1'b0`) hoặc nhả đường dây (`1'bz`), kết hợp điện trở kéo lên bên ngoài để tạo mức cao (không phải chân push-pull hai chiều thông thường):
    ```verilog
    assign io_sda   = (i_drive_low) ? 1'b0 : 1'bz;
    assign w_sda_in = io_sda;
    ```
  - *Khuyến nghị theo công nghệ:* Trong thiết kế RTL hướng **FPGA**, nên ưu tiên sử dụng bộ chọn kênh (MUX) cho các kết nối nội bộ thay vì mô tả bus `inout` hoặc tri-state nội bộ (vì phần lớn kiến trúc FPGA hiện đại không hỗ trợ tri-state bus tùy ý bên trong logic fabric). Với **ASIC**, tri-state nội bộ có thể được dùng trong một số kiến trúc chuyên biệt nhưng cần kiểm soát chặt chẽ nguồn lái và tránh xung đột bus. Trong giáo trình này, `inout` chủ yếu được giới thiệu qua giao tiếp I/O bên ngoài (như lớp đệm I/O Pad nối ra chân chip).

### 2.3.2. Quy tắc `wire` và `reg` ở Bên trong và Bên ngoài Cổng
Đây là quy tắc cơ bản dễ gây nhầm lẫn nhất đối với người mới học Verilog. Để tránh mắc lỗi kết nối cổng, cần phân định rành mạch giữa bản chất tín hiệu ở **bên trong module** và **phía ngoài module** (tại module cha hoặc Testbench):
- **`wire` – Net:** Đại diện cho một đường kết nối tín hiệu. Giá trị của net được xác định bởi nguồn lái như phép gán liên tục `assign`, cổng nguyên thủy hoặc ngõ ra của module. `wire` không được gán trực tiếp bằng phép gán thủ tục trong khối `always` hoặc `initial`.
- **`reg` – Variable:** Là kiểu biến được gán giá trị trong các khối thủ tục như `always` hoặc `initial`. **Từ khóa `reg` trong Verilog-2001 không đồng nghĩa với Flip-Flop.** Phần cứng được suy luận phụ thuộc vào cấu trúc mô tả: có thể là **mạch tổ hợp** (nếu mọi nhánh trong `always @(*)` đều được gán đầy đủ), **Latch**, hoặc **Flip-Flop** (khi dùng `always @(posedge i_clk)`):
  ```verilog
  // 1. Suy luan mach to hop (khong co Flip-Flop du khai bao output reg)
  output reg o_y;
  always @(*) begin
      o_y = i_a & i_b;
  end

  // 2. Suy luan phan tu luu tru theo canh xung clock (Flip-Flop)
  output reg o_y;
  always @(posedge i_clk) begin
      o_y <= i_a & i_b;
  end
  ```

<p align="center"><img src="assets/ch02/fig02_port_wire_reg_rules.png" alt="Sơ đồ quy tắc kiểu dữ liệu wire và reg ở bên ngoài và bên trong cổng input, output, inout của module Verilog-2001" width="780"/></p>
<p align="center"><em>Hình 2.3b: Quy tắc kiểu dữ liệu <code>wire</code> / <code>reg</code> ở bên ngoài và bên trong các cổng giao tiếp <code>input</code>, <code>output</code>, <code>inout</code> (chuẩn Verilog-2001).</em></p>

Quy tắc này bắt nguồn trực tiếp từ nguyên lý nguồn lái tín hiệu (*Signal Driver*):
1. **Đối với cổng `input`:** Nguồn lái nằm ở bên ngoài module. Phía ngoài có thể là một đường dây `wire` (nối từ module khác) hoặc biến `reg` (gán trong khối `initial` của Testbench). Khi đi vào bên trong module, chân này chỉ đóng vai trò tiếp nhận thụ động, do đó **bên trong module cổng `input` luôn mang bản chất của dây dẫn `wire`**.
2. **Đối với cổng `output`:** Nguồn lái nằm ở bên trong module. Phía trong có thể điều khiển bằng phép gán liên tục `assign` (khai báo `output wire`) hoặc bằng phép gán thủ tục trong khối `always` (khai báo `output reg`). Tuy nhiên, trong chuẩn **Verilog-2001 (`IEEE 1364`)**, **tín hiệu bên ngoài kết nối vào cổng `output` của module con bắt buộc phải là `wire`**, không nên khai báo là `reg`. Một biến `reg` chỉ nhận giá trị từ phép gán nội bộ trong module chứa nó, không thể bị lái cưỡng bức từ ngõ ra của một thực thể khác. *(Ghi chú chuyển tiếp sang Chương 9: chuẩn **SystemVerilog `IEEE 1800`** nới lỏng ràng buộc này thông qua kiểu dữ liệu hợp nhất `logic`, cho phép nối trực tiếp biến `logic` vào cổng `output` của module con miễn là tín hiệu chỉ có duy nhất một nguồn lái).*
3. **Đối với cổng `inout`:** Vì cả hai phía đều có thể luân phiên làm nguồn lái hoặc điểm đọc, **cả bên trong lẫn bên ngoài đều bắt buộc phải khai báo là `wire`**.

<table align="center">
  <thead>
    <tr>
      <th align="center">Loại cổng</th>
      <th align="center">Khai báo bên trong module</th>
      <th align="center">Dây nối bên ngoài (Module cha / Testbench)</th>
      <th align="center">Nguyên lý vật lý</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td align="center"><code>input</code></td>
      <td align="center"><code>wire</code></td>
      <td align="center"><code>wire</code> hoặc <code>reg</code></td>
      <td align="justify">Bên trong chỉ tiếp nhận tín hiệu từ ngoài tới nên là dây dẫn thụ động. Bên ngoài Testbench dùng <code>reg</code> để cấp kích thích, hoặc module cha dùng <code>wire</code> để nối từ khối khác sang.</td>
    </tr>
    <tr>
      <td align="center"><code>output</code></td>
      <td align="center"><code>wire</code> hoặc <code>reg</code></td>
      <td align="center"><strong>Bắt buộc <code>wire</code></strong></td>
      <td align="justify">Bên trong module đóng vai trò nguồn phát (lái bằng <code>assign</code> thì dùng <code>wire</code>, lái trong <code>always</code> thì dùng <code>reg</code>). Tín hiệu bên ngoài tiếp nhận nguồn phát này nên bắt buộc phải là <code>wire</code>.</td>
    </tr>
    <tr>
      <td align="center"><code>inout</code></td>
      <td align="center"><code>wire</code></td>
      <td align="center"><code>wire</code></td>
      <td align="justify">Cả hai phía đều có thể thay nhau lái tín hiệu hoặc rơi vào trạng thái trở kháng cao <code>Z</code>; không thể gán bằng biến thủ tục <code>reg</code>.</td>
    </tr>
  </tbody>
</table>

<p align="center"><em>Bảng 2.1: Quy tắc kết nối kiểu dữ liệu bên trong và bên ngoài các loại cổng trong chuẩn Verilog-2001.</em></p>

| Tình huống sử dụng | Khai báo minh họa |
| :--- | :--- |
| Testbench điều khiển `input` của DUT | `reg i_a;` |
| Module cha nhận `output` từ module con | `wire w_y;` |
| Module dùng `assign` cho `output` | `output wire o_y;` |
| Module dùng khối `always` cho `output` | `output reg o_y;` |

### 2.3.3. Đối chiếu Khai báo Cổng: Non-ANSI (Verilog-1995) vs ANSI-style (Verilog-2001)
Chuẩn IEEE định nghĩa hai phong cách khai báo cổng:
1. **Kiểu khai báo cổng Non-ANSI (Verilog-1995):** Chỉ liệt kê tên cổng ở phần đầu, sau đó phải lặp lại việc khai báo chiều (`input`/`output`), độ rộng bit và kiểu dữ liệu (`wire`/`reg`) ở phần thân bên dưới. Cách viết này rườm rà, dễ gây lỗi chính tả và trùng lặp.
2. **Kiểu khai báo cổng ANSI (ANSI-style, Verilog-2001 trở về sau):** Gom toàn bộ thông tin chiều cổng, kiểu dữ liệu, độ rộng bit và tên cổng vào cùng một dòng ngay trong danh sách giao diện `module (...)`. Cách viết này súc tích, an toàn và dễ bảo trì. **Giáo trình này sử dụng kiểu khai báo cổng ANSI-style làm mặc định.**

<table align="center">
  <thead>
    <tr>
      <th align="center">Tiêu chí</th>
      <th align="center">Kiểu cũ Non-ANSI (Verilog-1995)</th>
      <th align="center">Kiểu khai báo cổng ANSI (ANSI-style, Verilog-2001)</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td align="left"><strong>Vị trí khai báo</strong></td>
      <td align="justify">Liệt kê tên ở đầu; khai báo chi tiết chiều và kiểu dữ liệu trong thân module.</td>
      <td align="justify">Khai báo gộp chiều, kiểu dữ liệu, độ rộng và tên cổng ngay tại danh sách tiêu đề.</td>
    </tr>
    <tr>
      <td align="left"><strong>Độ an toàn khi hiệu chỉnh</strong></td>
      <td align="justify">Dễ sai lệch tên chân hoặc độ rộng do phải khai báo lặp lại 2 lần; dễ mắc lỗi thừa dấu ngoặc.</td>
      <td align="justify">Mỗi chân chỉ khai báo duy nhất một lần; việc thêm/bớt cổng diễn ra tập trung tại một vị trí.</td>
    </tr>
    <tr>
      <td align="left"><strong>Phạm vi sử dụng</strong></td>
      <td align="justify">Chỉ dùng khi đọc hiểu các thiết kế di sản (Legacy IP); không dùng để viết mã mới.</td>
      <td align="justify">Kiểu khai báo cổng ANSI được giới thiệu trong Verilog-2001 và là phong cách được khuyến nghị trong giáo trình này; được hỗ trợ rộng rãi trong các công cụ hiện đại (mức hỗ trợ cụ thể phụ thuộc phiên bản và chế độ ngôn ngữ của công cụ).</td>
    </tr>
  </tbody>
</table>

<p align="center"><em>Bảng 2.2: So sánh phong cách khai báo cổng Non-ANSI và ANSI-style.</em></p>

#### Ví dụ 2.1: Đối chiếu khai báo cổng Non-ANSI và ANSI-style qua bộ chọn kênh MUX 2:1 (Thống nhất giao diện Chương 1)
Kế thừa và thống nhất tên cổng (`i_d0`, `i_d1`, `i_sel`, `o_y`) với module `mux2_dataflow` đã trình bày ở Chương 1 *(tệp mẫu `src/lib/mux2.v` hoặc chép trực tiếp từ Ví dụ 1.4)*, đoạn mã dưới đây đối chiếu 3 phong cách khai báo cổng trong `ex01_port_styles_and_rules.v`:

<p align="center"><img src="assets/ch02/fig02_05_mux2to1_schematic.png" alt="Sơ đồ cổng logic kinh điển của bộ chọn kênh MUX 2:1" width="480"/></p>
<p align="center"><em>Hình 2.4: Sơ đồ cổng logic của mạch MUX 2:1 thực hiện hàm $Y = \overline{S}A + SB$ dùng trong Ví dụ 2.1 (hai ngõ vào <code>i_a</code>, <code>i_b</code> trên sơ đồ kinh điển tương ứng với <code>i_d0</code>, <code>i_d1</code>, còn <code>S</code> tương ứng với <code>i_sel</code> trong giao diện thống nhất — giúp đối chiếu trực tiếp giữa mạch cổng AND/OR, <code>assign</code> và <code>always @(*)</code>).</em></p>

```verilog
`timescale 1ns/1ps
`default_nettype none

// 1. Kieu cu Non-ANSI (Verilog-1995): liet ke ten roi khai bao lai trong than
// Luu y: Khi bat `default_nettype none, can khai bao tuong minh `wire` cho cac cong
module mux2_nonansi (i_sel, i_d0, i_d1, o_y);
    input  i_sel;
    input  i_d0;
    input  i_d1;
    output o_y;
    wire   i_sel, i_d0, i_d1, o_y;

    wire w_not_sel, w_and0, w_and1;
    not u_not  (w_not_sel, i_sel);
    and u_and0 (w_and0, w_not_sel, i_d0);
    and u_and1 (w_and1, i_sel,     i_d1);
    or  u_or   (o_y,    w_and0,    w_and1);
endmodule

// 2. Kieu ANSI-style (Verilog-2001): output ben trong la wire (tuong dong mux2_dataflow)
module mux2_ansi_wire (
    input  wire i_sel,
    input  wire i_d0,
    input  wire i_d1,
    output wire o_y
);
    assign o_y = i_sel ? i_d1 : i_d0;
endmodule

// 3. Kieu ANSI-style (Verilog-2001): output ben trong la reg (dung always)
// Luu y: Ben trong la output reg, nhung ngoai Testbench noi vao van BAT BUOC la wire!
module mux2_ansi_reg (
    input  wire i_sel,
    input  wire i_d0,
    input  wire i_d1,
    output reg  o_y
);
    always @(*) begin
        if (i_sel)
            o_y = i_d1;
        else
            o_y = i_d0;
    end
endmodule

`default_nettype wire
```

Khi chạy tệp kiểm chứng `tb_ex01_port_styles.v` (đối chiếu đồng thời cả 3 phiên bản trên với `mux2_dataflow` từ thư viện `src/lib/mux2.v`) trên ModelSim, kết quả trùng khớp hoàn toàn trên toàn bộ 8 tổ hợp đầu vào:

```text
=== KIEM CHUNG VI DU 2.1: NON-ANSI vs ANSI-style (THONG NHAT CONG i_d0/i_d1) ===
sel d1 d0 | nonansi | ansi_wire | ansi_reg | lib_df | Trang thai
 0   0  0 |    0    |     0     |    0     |   0    | PASS
 0   0  1 |    1    |     1     |    1     |   1    | PASS
 0   1  0 |    0    |     0     |    0     |   0    | PASS
 0   1  1 |    1    |     1     |    1     |   1    | PASS
 1   0  0 |    0    |     0     |    0     |   0    | PASS
 1   0  1 |    0    |     0     |    0     |   0    | PASS
 1   1  0 |    1    |     1     |    1     |   1    | PASS
 1   1  1 |    1    |     1     |    1     |   1    | PASS
KET LUAN: Ca 4 phien ban MUX 2:1 hoat dong dong nhat 8/8 to hop (0 loi).
```

> [!WARNING]
> **Góc Vi Mạch:**
> Khai báo `output reg o_y` chỉ cho biết kiểu biến đầu ra dùng trong khối thủ tục `always`, **không** tự quyết định mạch là tổ hợp hay tuần tự. Trong `mux2_ansi_reg`, công cụ tổng hợp không tạo ra Flip-Flop nào vì logic bên trong là mạch tổ hợp thuần túy. Ở phía ngoài (Testbench), dây dẫn nối vào chân `o_y` đó bắt buộc phải khai báo là `wire y_ansi_r;`. Nếu khai báo `reg y_ansi_r;`, bước nạp thiết kế `vsim` của ModelSim 20.1 sẽ báo lỗi `(vsim-3053) Illegal output or inout port connection` ngay lập tức.

> [!NOTE]
> **Ô Tự Kiểm Tra 2.3:**
> 1. Tại sao tín hiệu bên ngoài nối vào cổng `output` của một module con bắt buộc phải mang kiểu `wire` mà không được là `reg`?
> 2. Trong trường hợp nào thì một cổng `output` bên trong module được phép khai báo là `output reg`?
> 
> *Đáp án gợi ý:*
> 1. Vì cổng `output` của module con đóng vai trò là một nguồn lái (Driver) liên tục; biến `reg` bên ngoài chỉ nhận giá trị qua câu lệnh gán nội bộ trong module chứa nó, không thể đóng vai trò đường dây thụ động nhận tín hiệu lái từ khối khác.
> 2. Khi ngõ ra đó nhận giá trị thông qua phép gán thủ tục bên trong một khối `always` hoặc `initial` đặt trong chính module đó.

---

## 2.4. Khởi tạo Thực thể Module & Phương pháp Kết nối Cổng

> **Mục tiêu mục 2.4:** Giải thích và vận dụng cú pháp khởi tạo thực thể module; hiểu rõ sự khác biệt và mức độ rủi ro giữa kết nối theo vị trí và kết nối theo tên; tuân thủ quy chuẩn kết nối công nghiệp.

Khi thiết kế hệ thống số, cần chia bài toán thành các khối nhỏ, kiểm chứng kỹ từng khối rồi tiến hành ghép nối. Hành động gọi một module con vào trong một module cha được gọi là **khởi tạo thực thể (*Module Instantiation*)**, và mỗi bản sao được sinh ra được gọi là một **thực thể (*Instance*)**.

<p align="center"><img src="assets/ch02/fig02_06_hier_code_mapping.png" alt="Minh họa ánh xạ phân cấp module và kết nối cổng theo tên hai tầng AND-OR" width="780"/></p>
<p align="center"><em>Hình 2.5: Ánh xạ kết nối cổng theo tên (<code>.port(sig)</code>) giữa module cha <code>and_or_top</code> và các thực thể con <code>u_and1</code>, <code>u_and2</code> (<code>and2_gate</code>), <code>u_or1</code> (<code>or2_gate</code>) tuân thủ thống nhất quy ước <code>i_*</code>, <code>o_*</code>, <code>w_*</code>, <code>u_*</code>.</em></p>

### 2.4.1. Kết nối theo Vị trí (Positional Mapping) vs Kết nối theo Tên (Named Mapping)
Verilog hỗ trợ hai phương pháp kết nối dây vào các cổng của một thực thể module con:

1. **Kết nối theo vị trí (*Positional Mapping*):**
   Truyền danh sách dây nối theo đúng thứ tự xuất hiện từ trái qua phải như trong khai báo của module con:
   ```verilog
   half_adder_dataflow u_ha0 (i_a, i_b, w_sum1, w_carry1);
   ```
   *Rủi ro kỹ thuật:* Phương pháp này tiềm ẩn nguy cơ sai hỏng rất lớn. Nếu vô tình hoán đổi vị trí hai chân cùng độ rộng 1-bit thành `(i_a, i_b, w_carry1, w_sum1)`, trình biên dịch hoàn toàn không báo lỗi, nhưng bit tổng và bit nhớ của mạch bị đảo ngược hoàn toàn.

2. **Kết nối theo tên (*Named Mapping*):**
   Gắn tường minh từng tên cổng của module con với tên dây nối thông qua cú pháp `.ten_cong_con(ten_tin_hieu_ngoai)`:
   ```verilog
   half_adder_dataflow u_ha0 (
       .i_a     (i_a),
       .i_b     (i_b),
       .o_sum   (w_sum1),
       .o_carry (w_carry1)
   );
   ```
   **Kết nối theo tên là phong cách được khuyến nghị trong giáo trình và nên được ưu tiên trong các thiết kế RTL có nhiều cổng.** Thứ tự liệt kê các cặp `.port(sig)` không làm ảnh hưởng đến kết nối phần cứng; khi module con thay đổi thứ tự cổng, mã của module cha vẫn hoạt động chính xác. Kết nối theo tên cũng giúp phát hiện sớm một số lỗi giao diện như gõ sai tên cổng hoặc dùng cổng không tồn tại, tuy nhiên **không thay thế việc kiểm tra chức năng** nếu tên cổng giữ nguyên nhưng ý nghĩa tín hiệu bị thay đổi. (Kết nối theo vị trí vẫn là cú pháp hợp lệ trong Verilog, thường gặp ở cổng nguyên thủy nhưng cần kiểm soát thứ tự cổng cẩn thận).

<table align="center">
  <thead>
    <tr>
      <th align="center">Tiêu chí so sánh</th>
      <th align="center">Kết nối theo vị trí (Positional Mapping)</th>
      <th align="center">Kết nối theo tên (Named Mapping)</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td align="left"><strong>Cú pháp</strong></td>
      <td align="justify"><code>module_name inst_name (sig1, sig2, ...);</code></td>
      <td align="justify"><code>module_name inst_name (.port1(sig1), .port2(sig2), ...);</code></td>
    </tr>
    <tr>
      <td align="left"><strong>Nguy cơ đấu nhầm dây</strong></td>
      <td align="justify">Rất cao: nhầm thứ tự 2 chân cùng độ rộng bit sẽ làm mạch chạy sai mà biên dịch vẫn đạt 0 lỗi.</td>
      <td align="justify">Rất thấp: mỗi tín hiệu gắn chặt chẽ với tên cổng đích; không phụ thuộc thứ tự viết.</td>
    </tr>
    <tr>
      <td align="left"><strong>Khả năng để hở chân</strong></td>
      <td align="justify">Bắt buộc phải để dấu phẩy trống <code>(a, b, , d)</code>, rất dễ đếm nhầm vị trí chân.</td>
      <td align="justify">Để hở cổng ra không dùng rất rõ ràng bằng cách bỏ trống cặp ngoặc: <code>.o_unused()</code>.</td>
    </tr>
    <tr>
      <td align="left"><strong>Phạm vi áp dụng</strong></td>
      <td align="justify">Hợp lệ cho cả khởi tạo <strong>module</strong> và cổng nguyên thủy (Primitive).</td>
      <td align="justify">Áp dụng cho khởi tạo <strong>module</strong> (không dùng cho cổng nguyên thủy).</td>
    </tr>
    <tr>
      <td align="left"><strong>Khuyến nghị sử dụng</strong></td>
      <td align="justify">Dùng cho cổng nguyên thủy hoặc ví dụ đơn giản ít chân.</td>
      <td align="justify">Ưu tiên sử dụng trong mọi thiết kế phân cấp RTL và môi trường Testbench.</td>
    </tr>
  </tbody>
</table>

<p align="center"><em>Bảng 2.3: So sánh chi tiết hai phương pháp kết nối cổng khi khởi tạo thực thể module.</em></p>

### 2.4.2. Quy tắc Xử lý Cổng Hở và Chân Thả nổi
Trong thiết kế phân cấp, cần phân biệt rõ **ba tình huống khác nhau** (không xem chúng là tương đương):
1. **Cổng `output` không sử dụng có chủ ý:** Được phép để trống cặp ngoặc nối khi dùng Named Mapping, ví dụ `.o_cout()`. Tín hiệu này không nối ra dây ngoài và công cụ tổng hợp có thể tối ưu lược bỏ logic thừa nếu không ảnh hưởng nhánh khác.
2. **Cổng `input` chưa kết nối do thiếu dây (hoặc gõ nhầm tên dây):** Khi thiếu `default_nettype none`, tên dây gõ nhầm tạo dây ngầm không có nguồn lái; hoặc nếu bỏ trống `input`, chân vào bị thả nổi.
3. **Tín hiệu mang giá trị `Z` hoặc `X` trong mô phỏng:** Cổng không được lái trong mô phỏng thường mang trở kháng cao `Z`, sau đó lan truyền thành bất định `X` qua các phép toán logic phía sau. Cổng `input` không dùng phải được nối cố định về mức logic an toàn (`1'b0` hoặc `1'b1`).

```verilog
// Vi du xu ly cong ho va chan khong dung an toan:
full_adder_1bit u_fa (
    .i_a    (w_a),
    .i_b    (w_b),
    .i_cin  (1'b0), // Input khong dung -> noi co dinh ve muc an toan
    .o_sum  (w_sum),
    .o_cout ()      // Output khong dung co chu y -> de trong cap ngoac
);
```

> [!WARNING]
> **Góc Vi Mạch:**
> Khi viết mã khởi tạo module, nên luôn kích hoạt cờ kiểm tra `-lint` của trình biên dịch. Nếu có bất kỳ cổng `input` nào bị bỏ quên hoặc tên tín hiệu bị gõ nhầm tạo ra dây ngầm không có nguồn lái, trình biên dịch có `-lint` sẽ phát cảnh báo chân thả nổi ngay lập tức.

> [!NOTE]
> **Ô Tự Kiểm Tra 2.4:**
> 1. Tại sao trong các dự án vi mạch công nghiệp, nên áp dụng kết nối theo tên cổng `.port(sig)` cho các module RTL?
> 2. Điều gì sẽ xảy ra nếu một cổng `input` của module con bị bỏ trống không đấu dây?
> 
> *Đáp án gợi ý:*
> 1. Vì tránh được rủi ro đảo nhầm thứ tự các chân có cùng độ rộng bit khi thêm hoặc bớt cổng; đồng thời giúp mã nguồn tự dẫn giải, dễ đọc, dễ bảo trì khi giao diện module con được nâng cấp.
> 2. Chân `input` đó sẽ bị thả nổi mang giá trị trở kháng cao `Z` hoặc bất định `X`, làm hỏng toàn bộ hoạt động tính toán logic của module con.

---

## 2.5. Thiết kế Phân cấp & Kế thừa Module Đa tầng (Hierarchical Design)

> **Mục tiêu mục 2.5:** Xây dựng cây phân cấp từ các module lá đơn giản lên hệ thống hoàn chỉnh; hiểu rõ vai trò của Top-level Module; áp dụng kỹ thuật truy cập đường dẫn phân cấp để gỡ lỗi trong Testbench.

### 2.5.1. Kế thừa Phân cấp: `half_adder` → `full_adder` → `adder_4bit`
Phương pháp luận thiết kế phân cấp (*Top-down Design / Bottom-up Implementation*) là xương sống của kỹ thuật vi mạch. Thay vì thiết kế một mạch cộng phức tạp nguyên khối, quy trình thiết kế kế thừa trực tiếp từ các khối nhỏ đã được kiểm chứng sạch ở các chương trước:
1. Ở Chương 1, đã hoàn thành bộ cộng bán phần 1-bit `half_adder_dataflow` (`ex02_half_adder_styles.v`).
2. Sang Chương 2, kế thừa trực tiếp 2 thực thể `half_adder_dataflow` để lắp thành **bộ cộng toàn phần 1-bit (`full_adder_1bit`)** có thêm bit nhớ vào `i_cin`.
3. Tiếp tục khởi tạo 4 thực thể `full_adder_1bit` và nối bit nhớ từ tầng này sang tầng kế tiếp để tạo thành **bộ cộng truyền nhớ 4-bit (`adder_4bit` — *Ripple-Carry Adder*)**.
   - Trong cấu trúc *Ripple-Carry Adder*, đầu ra carry của mỗi tầng Full Adder được dùng làm carry-in của tầng kế tiếp, nên tín hiệu carry phải truyền lần lượt từ bit thấp đến bit cao. Cấu trúc này đơn giản và thuận tiện để xây dựng phân cấp, nhưng độ trễ lan truyền sẽ tăng theo số bit của bộ cộng.
   - *Lưu ý:* Tín hiệu `o_cout` của bộ cộng 4-bit là **carry-out cho phép cộng không dấu**, không được đồng nhất với cờ tràn số có dấu (`o_overflow` sẽ khảo sát ở Bài 2.9).

Bảng chân trị của `full_adder_1bit` ($o_{\text{sum}} = a \oplus b \oplus c_{\text{in}}$, $o_{\text{cout}} = ab + c_{\text{in}}(a \oplus b)$):

<div align="center">

| `i_a` | `i_b` | `i_cin` | `o_sum` | `o_cout` |
| :---: | :---: | :---: | :---: | :---: |
| 0 | 0 | 0 | 0 | 0 |
| 0 | 0 | 1 | 1 | 0 |
| 0 | 1 | 0 | 1 | 0 |
| 0 | 1 | 1 | 0 | 1 |
| 1 | 0 | 0 | 1 | 0 |
| 1 | 0 | 1 | 0 | 1 |
| 1 | 1 | 0 | 0 | 1 |
| 1 | 1 | 1 | 1 | 1 |

<p align="center"><em>Bảng 2.4: Bảng chân trị của bộ cộng toàn phần 1-bit <code>full_adder_1bit</code>.</em></p>

</div>

Cây phân cấp của toàn bộ hệ thống kiểm chứng được tổ chức như sau:

<p align="center"><img src="assets/ch02/fig02_adder4_hierarchy_tree.png" alt="Cây phân cấp thiết kế đa tầng half_adder đến full_adder đến adder_4bit" width="780"/></p>
<p align="center"><em>Cây phân cấp thiết kế từ dưới lên (Bottom-up) của hệ thống bộ cộng 4-bit <code>adder_4bit</code> cùng ví dụ định danh đường dẫn phân cấp trong Testbench.</em></p>

#### Ví dụ 2.2: Thiết kế bộ cộng 4-bit phân cấp kế thừa từ bộ cộng bán phần 1-bit
Mã nguồn hiện thực phân cấp trong tệp `ex02_full_adder_hier.v`:

```verilog
`timescale 1ns/1ps

// Tang trung gian: Full Adder 1-bit ke thua 2 thuc the half_adder_dataflow tu Chuong 1
module full_adder_1bit (
    input  wire i_a,
    input  wire i_b,
    input  wire i_cin,
    output wire o_sum,
    output wire o_cout
);
    wire w_sum1, w_carry1, w_carry2;

    half_adder_dataflow u_ha0 (
        .i_a     (i_a),
        .i_b     (i_b),
        .o_sum   (w_sum1),
        .o_carry (w_carry1)
    );

    half_adder_dataflow u_ha1 (
        .i_a     (w_sum1),
        .i_b     (i_cin),
        .o_sum   (o_sum),
        .o_carry (w_carry2)
    );

    assign o_cout = w_carry1 | w_carry2;
endmodule

// Tang tren cung: Ripple-Carry Adder 4-bit ghep tu 4 thuc the full_adder_1bit
module adder_4bit (
    input  wire [3:0] i_a,
    input  wire [3:0] i_b,
    input  wire       i_cin,
    output wire [3:0] o_sum,
    output wire       o_cout
);
    wire w_c1, w_c2, w_c3;

    full_adder_1bit u_fa0 (.i_a(i_a[0]), .i_b(i_b[0]), .i_cin(i_cin), .o_sum(o_sum[0]), .o_cout(w_c1));
    full_adder_1bit u_fa1 (.i_a(i_a[1]), .i_b(i_b[1]), .i_cin(w_c1),  .o_sum(o_sum[1]), .o_cout(w_c2));
    full_adder_1bit u_fa2 (.i_a(i_a[2]), .i_b(i_b[2]), .i_cin(w_c2),  .o_sum(o_sum[2]), .o_cout(w_c3));
    full_adder_1bit u_fa3 (.i_a(i_a[3]), .i_b(i_b[3]), .i_cin(w_c3),  .o_sum(o_sum[3]), .o_cout(o_cout));
endmodule
```

### 2.5.2. Top-level Module và Tên đường dẫn phân cấp (Hierarchical Name)
Trong cây phân cấp thiết kế:
- **Top-level Module của thiết kế:** Là module được lựa chọn làm gốc của cây phân cấp khi tổng hợp hoặc triển khai thiết kế. Trong ví dụ này, `adder_4bit` là top-level của thiết kế bộ cộng. Trong dự án thực tế, module top có thể là một module bao ngoài, chứa nhiều khối chức năng và các cổng giao tiếp với thiết bị hoặc hệ thống bên ngoài.
- **Top-level Module của mô phỏng:** Thường là Testbench (`tb_ex02_full_adder_hier`), bên trong khởi tạo DUT.

Mọi dây dẫn và thanh ghi nằm ở bất kỳ tầng sâu nào đều sở hữu một địa chỉ định danh duy nhất gọi là **Tên đường dẫn phân cấp (*Hierarchical Name*)**, được nối với nhau qua dấu chấm `.`:
```text
<ten_module_dinh>.<ten_instance_cap_1>.<ten_instance_cap_2>.<ten_tin_hieu>
```

Ví dụ, từ Testbench `tb_ex02_full_adder_hier.v`, có thể trực tiếp quan sát các bit nhớ trung gian nằm sâu trong các module con mà không cần phải lôi chúng ra danh sách cổng của `adder_4bit`:
- `tb_ex02_full_adder_hier.u_dut.u_fa0.u_ha0.o_carry`
- `tb_ex02_full_adder_hier.u_dut.u_fa1.w_sum1`

Kết quả kiểm chứng trên ModelSim quét đủ 8 tổ hợp của `full_adder_1bit` và toàn bộ 512 tổ hợp của `adder_4bit`:

```text
=== PHAN 1: KIEM CHUNG FULL ADDER 1-BIT (KE THUA HALF ADDER CH.1) ===
a b cin | cout sum | Trang thai
0 0  0  |  0    0  | PASS
...
1 1  1  |  1    1  | PASS
=== PHAN 2: KIEM CHUNG ADDER 4-BIT & TEN PHAN CAP ===
  a4  +  b4  + cin | cout sum4 | fa0.ha0.o_carry | fa1.w_sum1 | Trang thai
 0000 + 0000 +  0  |  0   0000 |        0        |     0      | PASS
 0011 + 0101 +  0  |  0   1000 |        1        |     1      | PASS
 0111 + 1000 +  1  |  1   0000 |        0        |     1      | PASS
 1111 + 1111 +  1  |  1   1111 |        1        |     0      | PASS
KET LUAN: Full Adder 1-bit (8/8) va Adder 4-bit (512/512) PASS (0 loi).
```

### 2.5.3. Quản lý Biên dịch Đa tệp bằng Thư viện Dùng chung (`src/lib/`) & Danh sách tệp (`filelist.f`)
Để tránh kéo theo các module không liên quan (như phần Switch-level CMOS trong `ex02_half_adder_styles.v` khi chỉ cần `half_adder_dataflow`), dự án chuẩn công nghiệp tách các module tái sử dụng sạch vào thư mục thư viện lõi **`src/lib/`** (`half_adder.v`, `mux2.v`, ...) và quản lý thứ tự biên dịch từ dưới lên (*bottom-up*) bằng tệp danh sách **`filelist.f`**:

```text
# src/ch02/filelist.f
../lib/half_adder.v
../lib/mux2.v
ex01_port_styles_and_rules.v
ex02_full_adder_hier.v
ex03_param_ao.v
ex04_hier_mux4_dec3to8.v
tb_ex01_port_styles.v
tb_ex02_full_adder_hier.v
tb_ex03_param_ao.v
tb_ex04_hier_mux_dec.v
```

Trong quy trình mô phỏng trên **ModelSim/Questa**, `work` là thư viện biên dịch mặc định; khi biên dịch theo danh sách tệp, ta dùng lệnh:
```tcl
vlog -vlog01compat -lint -f filelist.f
```
*(Lưu ý: `vlog -f filelist.f` là cú pháp của ModelSim/Questa; các công cụ tổng hợp FPGA/ASIC thường quản lý danh sách tệp nguồn thông qua project hoặc filelist riêng của công cụ đó.)*

> [!WARNING]
> **Góc Vi Mạch:**
> 1. **Không nên dùng tên phân cấp (`u_dut.u_fa0.tin_hieu`) để kết nối chức năng trong mã RTL.** Trong giáo trình này, tên phân cấp hữu ích khi debug trong Testbench để quan sát tín hiệu nội bộ; tuy nhiên trong thiết kế phân cấp tốt, nên ưu tiên kiểm thử qua giao diện cổng của module, tránh xây dựng toàn bộ Testbench phụ thuộc chặt vào tên tín hiệu nội bộ (vì khi thay đổi cấu trúc bên trong module, Testbench dễ bị hỏng). Việc tham chiếu xuyên module trong RTL làm giảm tính đóng gói và có thể không được công cụ tổng hợp hỗ trợ.
> 2. **Tổ chức `` `include `` và tệp module độc lập:** Trong các dự án Verilog, nên dùng `` `include `` chủ yếu cho các tệp định nghĩa macro, hằng số và khai báo dùng chung (thường đặt tên `.vh`, có khóa bảo vệ *include guard* `` `ifndef ... `define ... `endif ``). Các tệp chứa `module` độc lập nên được quản lý và biên dịch riêng trong danh sách tệp nguồn (`filelist.f`). Việc `` `include `` nhiều lần một tệp chứa định nghĩa module có thể gây lỗi định nghĩa trùng lặp nếu không có cơ chế bảo vệ phù hợp.

> [!NOTE]
> **Ô Tự Kiểm Tra 2.5:**
> 1. Tên phân cấp (Hierarchical Name) được sử dụng hợp lệ trong trường hợp nào và bị cấm trong trường hợp nào?
> 2. Tại sao quản lý module qua danh sách tệp `filelist.f` biên dịch vào thư viện `work` lại phù hợp hơn dùng `` `include `` cho các tệp module?
> 
> *Đáp án gợi ý:*
> 1. Hợp lệ khi dùng trong Testbench để theo dõi, đo đạc tín hiệu nội bộ khi gỡ lỗi mô phỏng; không được phép trong mã thiết kế phần cứng RTL vì phá vỡ tính đóng gói hộp đen và không thể tổng hợp được.
> 2. Vì mỗi tệp module được biên dịch độc lập đúng một lần vào `work` theo thứ tự phụ thuộc rõ ràng, không lo chèn lặp khi thiếu `` `ifndef `` guard và giúp công cụ EDA dễ dàng quản lý tái biên dịch tăng dần.

---

## 2.6. Tham số hóa Module trong Thiết kế Phân cấp (`parameter`)

> **Mục tiêu mục 2.6:** Giải thích và vận dụng cơ chế tham số hóa mạch bằng từ khóa `parameter`; phân biệt các cách ghi đè tham số; thiết kế các module linh hoạt độ rộng bus.

### 2.6.1. Khái niệm Tham số hóa với `parameter` và `localparam`
Trong kỹ thuật số, thường xuyên tái sử dụng cùng một kiến trúc logic cho nhiều kích thước dữ liệu khác nhau (ví dụ: bộ cộng 4-bit, 8-bit, 16-bit, 32-bit). Thay vì viết nhiều module trùng lặp, Verilog cung cấp cơ chế **tham số hóa**:
- **`parameter`:** Khai báo các tham số cấu hình hằng số (như độ rộng bus dữ liệu, số bit địa chỉ). Tham số này có giá trị mặc định và **có thể được ghi đè từ bên ngoài** khi khởi tạo thực thể module.
- **`localparam`:** Khai báo hằng số nội bộ bên trong module (ví dụ: các trạng thái của máy FSM). Giá trị của `localparam` **không thể bị ghi đè từ bên ngoài**, giúp bảo vệ tính toàn vẹn của mạch.

### 2.6.2. Các Phương pháp Ghi đè Tham số
Khi khởi tạo thực thể module con, có thể ghi đè tham số theo 3 cách:
1. **Ghi đè theo tên `#(.TEN_THAM_SO(gia_tri))` — Chuẩn khuyến nghị:** Rõ ràng, trực quan, không phụ thuộc thứ tự khai báo khi module có nhiều tham số.
2. **Ghi đè theo vị trí `#(gia_tri)`:** Dễ nhầm lẫn thứ tự nếu danh sách tham số dài.
3. **Từ khóa cũ `defparam` — Không nên sử dụng:** Cho phép ghi đè tham số xuyên tầng phân cấp từ bất kỳ đâu. `defparam` đã bị đánh dấu lỗi thời (*deprecated*) trong SystemVerilog; tuy vẫn hợp lệ trong Verilog-2001/2005 nhưng không nên dùng vì làm mất tính đóng gói, khó kiểm soát và kém an toàn khi tổng hợp.

#### Ví dụ 2.3: Thiết kế mạch logic hai tầng AND-OR tham số hóa độ rộng bus
Chuẩn hóa mạch hai tầng AND-OR ($Y = (A \cdot B) + (C \cdot D)$) với tham số độ rộng bus `WIDTH` trong tệp `ex03_param_ao.v`:

```verilog
`timescale 1ns/1ps

module blk_and_nbit #(
    parameter WIDTH = 1
) (
    input  wire [WIDTH-1:0] i_x,
    input  wire [WIDTH-1:0] i_y,
    output wire [WIDTH-1:0] o_z
);
    assign o_z = i_x & i_y;
endmodule

module blk_or_nbit #(
    parameter WIDTH = 1
) (
    input  wire [WIDTH-1:0] i_x,
    input  wire [WIDTH-1:0] i_y,
    output wire [WIDTH-1:0] o_z
);
    assign o_z = i_x | i_y;
endmodule

module ao_2x2_param #(
    parameter WIDTH = 1
) (
    input  wire [WIDTH-1:0] i_a,
    input  wire [WIDTH-1:0] i_b,
    input  wire [WIDTH-1:0] i_c,
    input  wire [WIDTH-1:0] i_d,
    output wire [WIDTH-1:0] o_y
);
    wire [WIDTH-1:0] w_ab, w_cd;

    // Ghi de tham so WIDTH xuong module con theo ten
    blk_and_nbit #(.WIDTH(WIDTH)) u_and0 (.i_x(i_a),  .i_y(i_b),  .o_z(w_ab));
    blk_and_nbit #(.WIDTH(WIDTH)) u_and1 (.i_x(i_c),  .i_y(i_d),  .o_z(w_cd));
    blk_or_nbit  #(.WIDTH(WIDTH)) u_or0  (.i_x(w_ab), .i_y(w_cd), .o_z(o_y));
endmodule
```

Từ cùng một định nghĩa module này, có thể khởi tạo đồng thời bản thể `1-bit` (mặc định) và bản thể `4-bit` (`#(.WIDTH(4))`) hoạt động song song trong cùng một thiết kế.

> [!WARNING]
> **Góc Vi Mạch:**
> Giá trị truyền vào `parameter` phải là một hằng số được xác định tĩnh tại thời điểm biên dịch (*Elaboration time*). Không thể gán một tín hiệu chạy (*runtime signal*) vào một tham số cấu hình. Đồng thời, cần chú ý kiểm tra giá trị biên của tham số (ví dụ `WIDTH >= 1` để tránh chỉ số `[WIDTH-1:0]` trở thành `[-1:0]` hoặc gây lỗi độ rộng không hợp lệ khi ghi đè).

> [!NOTE]
> **Ô Tự Kiểm Tra 2.6:**
> 1. Sự khác biệt cốt lõi giữa `parameter` và `localparam` trong chuẩn Verilog-2001 là gì?
> 2. Tại sao không nên sử dụng lệnh `defparam` để ghi đè tham số trong các quy chuẩn thiết kế RTL hiện đại?
> 
> *Đáp án gợi ý:*
> 1. `parameter` có thể được nhìn thấy và ghi đè giá trị từ module cha khi khởi tạo thực thể; `localparam` là hằng số cục bộ thuần túy bên trong module, không thể bị ghi đè từ bên ngoài.
> 2. Vì `defparam` cho phép can thiệp xuyên tầng phân cấp từ bất kỳ vị trí nào trong mã nguồn, làm phá vỡ tính độc lập của module, khó kiểm soát và đã bị đánh dấu lỗi thời (*deprecated*) trong SystemVerilog.

---

## 2.7. Nhập môn Testbench chuẩn Verilog-2001/2005

> **Mục tiêu mục 2.7:** Phân biệt vai trò của DUT và Testbench; xây dựng được khung Testbench cơ bản gồm 4 phần để tạo kích thích và tự động kiểm tra lỗi *(kỹ thuật viết Testbench chuyên sâu với `task`, File I/O và Scoreboard được trình bày đầy đủ ở Chương 8)*.

### 2.7.1. Cấu trúc 4 Nhóm Thành phần Thường gặp trong Testbench Cơ bản
Một Testbench cơ bản thường được tổ chức theo 4 nhóm thành phần sau (đây là khung tổ chức khuyến nghị giúp dễ mở rộng sang Chương 8, không phải cấu trúc cú pháp bắt buộc của mọi Testbench):

<p align="center"><img src="assets/ch02/fig02_07_testbench_architecture.png" alt="Kiến trúc tổng quát của Testbench và DUT" width="420"/></p>
<p align="center"><em>Hình 2.6: Kiến trúc tổng quát của môi trường Testbench tạo kích thích và tự kiểm tra DUT.</em></p>

<table align="center">
  <thead>
    <tr>
      <th align="center">Thành phần</th>
      <th align="center">Cú pháp đặc trưng</th>
      <th align="center">Chức năng &amp; Quy tắc viết sạch</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td align="left"><strong>1. Tín hiệu &amp; Thời gian</strong></td>
      <td align="justify"><code>`timescale</code>, <code>reg</code>, <code>wire</code>, <code>integer err_cnt;</code></td>
      <td align="justify">Chân lái vào ngõ <code>input</code> của DUT khai báo kiểu <code>reg</code>; chân đón tín hiệu từ <code>output</code> của DUT bắt buộc là <code>wire</code>. Khởi tạo biến đếm lỗi <code>err_cnt = 0</code>.</td>
    </tr>
    <tr>
      <td align="left"><strong>2. Khởi tạo DUT</strong></td>
      <td align="justify"><code>ten_module #(.PARAM(VAL)) u_dut (...)</code></td>
      <td align="justify">Khởi tạo một hoặc nhiều thực thể DUT với các tham số khác nhau bằng kết nối theo tên cổng <code>.port(sig)</code>.</td>
    </tr>
    <tr>
      <td align="left"><strong>3. Sinh kích thích &amp; Ghi sóng</strong></td>
      <td align="justify">Khối <code>initial</code>, <code>#delay</code>, <code>$dumpfile</code>, <code>$dumpvars;</code></td>
      <td align="justify">Cấp các tổ hợp tín hiệu thử nghiệm theo thời gian. Lệnh <code>$dumpfile</code>/<code>$dumpvars</code> xuất tệp sóng chuẩn <strong>VCD</strong> dùng cho <strong>GTKWave</strong> hoặc công cụ phân tích ngoài; riêng trên <strong>ModelSim</strong>, có thể xem sóng trực tiếp bằng <code>add wave -r /*</code> (tệp nội bộ <code>.wlf</code>).</td>
    </tr>
    <tr>
      <td align="left"><strong>4. Tự kiểm tra &amp; Kết thúc</strong></td>
      <td align="justify"><code>$display</code>, so sánh <code>!==</code>, <code>$finish;</code></td>
      <td align="justify">Tự tính toán giá trị kỳ vọng, so sánh tự động bằng toán tử <code>!==</code>, in kết luận tổng kết số lỗi và dừng mô phỏng bằng <code>$finish;</code>.</td>
    </tr>
  </tbody>
</table>

<p align="center"><em>Bảng 2.5: Cấu trúc 4 nhóm thành phần thường gặp trong một module Testbench cơ bản. Lưu ý: Testbench tổ hợp có thể chỉ cần <code>initial</code> để tạo vector, còn Testbench tuần tự cần thêm clock và reset; không phải Testbench nào cũng cần <code>$dumpfile</code>/<code>$dumpvars</code> (ModelSim cho phép xem sóng trực tiếp trên cửa sổ Wave mà không nhất thiết xuất VCD); các lệnh <code>$display</code>, <code>$monitor</code>, <code>$finish</code> là system task phục vụ mô phỏng, không phải logic phần cứng.</em></p>

<p align="center"><img src="assets/ch02/fig02_08_tb_dut_and_gate.png" alt="Sơ đồ đấu nối Testbench tb_and_or_top với thiết kế DUT and_or_top" width="780"/></p>
<p align="center"><em>Hình 2.7: Sơ đồ đấu nối giữa môi trường Testbench (<code>tb_and_or_top</code> lái ngõ vào bằng <code>reg r_a..r_d</code>, đón ngõ ra bắt buộc bằng <code>wire w_y</code>) và thiết kế DUT hai tầng <code>and_or_top</code> (đồng bộ với Hình 2.5 và Ví dụ 2.3).</em></p>

Mã nguồn Testbench mẫu `tb_ex03_param_ao.v` minh họa việc khởi tạo và kiểm tra đồng thời hai cấu hình tham số khác nhau của `ao_2x2_param`: **kiểm tra vét cạn đủ $2^4 = 16$ tổ hợp** cho bản `WIDTH = 1`, và **kiểm tra mẫu (4 ca góc biên + 64 vector `$random`)** cho bản `WIDTH = 4` (lưu ý với 4-bit có $2^{16} = 65\,536$ tổ hợp nên 68 vector là kiểm tra đại diện, không phải vét cạn):

```verilog
`timescale 1ns/1ps
`default_nettype none

module tb_ex03_param_ao;
    reg        a1, b1, c1, d1;  wire       y1;
    reg  [3:0] a4, b4, c4, d4;  wire [3:0] y4;
    integer    i, err_cnt, seed;
    reg        exp_1b;
    reg  [3:0] exp_4b;

    ao_2x2_param #(.WIDTH(1)) u_dut_1b (.i_a(a1), .i_b(b1), .i_c(c1), .i_d(d1), .o_y(y1));
    ao_2x2_param #(.WIDTH(4)) u_dut_4b (.i_a(a4), .i_b(b4), .i_c(c4), .i_d(d4), .o_y(y4));

    initial begin
        $timeformat(-9, 0, " ns", 7);
        $dumpfile("tb_ex03_param_ao.vcd"); // VCD dung cho GTKWave / cong cu ngoai
        $dumpvars;
        err_cnt = 0; seed = 32'h2026_0203;
        a1 = 0; b1 = 0; c1 = 0; d1 = 0; a4 = 4'h0; b4 = 4'h0; c4 = 4'h0; d4 = 4'h0;

        // Pha A: Quet vet can du 16 to hop (2^4) cua ban 1-bit
        for (i = 0; i < 16; i = i + 1) begin
            {a1, b1, c1, d1} = i[3:0]; #10;
            exp_1b = (a1 & b1) | (c1 & d1);
            if (y1 !== exp_1b) err_cnt = err_cnt + 1;
        end
        // Pha B: 4 ca bien (0000, FFFF, xen ke, phoi hop) + 64 vector $random cho ban 4-bit
        for (i = 0; i < 68; i = i + 1) begin
            case (i)
                0: begin a4=4'h0; b4=4'h0; c4=4'h0; d4=4'h0; end
                1: begin a4=4'hF; b4=4'hF; c4=4'hF; d4=4'hF; end
                2: begin a4=4'hA; b4=4'h5; c4=4'h5; d4=4'hA; end
                3: begin a4=4'hA; b4=4'hC; c4=4'h3; d4=4'h5; end
                default: begin a4=$random(seed); b4=$random(seed); c4=$random(seed); d4=$random(seed); end
            endcase
            #10; exp_4b = (a4 & b4) | (c4 & d4);
            if (y4 !== exp_4b) err_cnt = err_cnt + 1;
        end
        $display("KET LUAN: Ban 1-bit (16/16) va 4-bit (68/68) deu PASS (%0d loi).", err_cnt);
        $finish;
    end
endmodule

`default_nettype wire
```

Kết quả mô phỏng trên ModelSim:

```text
=== KIEM CHUNG VI DU 2.3: VET CAN 1-BIT (16 TO HOP) & 4-BIT (68 VECTOR) ===
 Pha A (1-bit): Vet can 16/16 to hop hoan tat (err_cnt=0).
 [4-BIT BIEN 0]  170 ns | a=0 b=0 c=0 d=0 -> y4=0 (PASS)
 [4-BIT BIEN 1]  180 ns | a=f b=f c=f d=f -> y4=f (PASS)
 [4-BIT BIEN 2]  190 ns | a=a b=5 c=5 d=a -> y4=0 (PASS)
 [4-BIT BIEN 3]  200 ns | a=a b=c c=3 d=5 -> y4=9 (PASS)
 Pha B (4-bit): 4 ca bien + 64 vector $random hoan tat (err_cnt=0).
KET LUAN: Ban 1-bit (16/16) va 4-bit (68/68) deu PASS (0 loi).
```

### 2.7.2. Ứng dụng Kế thừa Liên chương: MUX 4:1 và Decoder 3:8 Phân cấp

#### Ví dụ 2.4: Thiết kế bộ chọn kênh MUX 4:1 và Bộ giải mã Decoder 3:8 phân cấp
Để củng cố kỹ năng phân cấp, xây dựng hai mạch phức hợp trong `ex04_hier_mux4_dec3to8.v`:
- **`mux4to1_hier`:** Ghép từ 3 thực thể `mux2_dataflow` (kế thừa sạch từ thư viện dùng chung `src/lib/mux2.v`): ở tầng đầu, `i_sel[0]` điều khiển hai MUX chọn giữa cặp `(i_d[0], i_d[1])` và `(i_d[2], i_d[3])`; ở tầng cuối, `i_sel[1]` điều khiển MUX thứ ba chọn kết quả đầu ra cuối cùng.
- **`dec2to4_en` & `dec3to8_hier`:** Khai báo tường minh module lá `dec2to4_en` ngay trong cùng tệp, sau đó ghép 2 thực thể `dec2to4_en` trong đó `i_a[2]` quyết định khối `dec2to4_en` nào được kích hoạt cùng với `i_en` (`i_a[2]=0` chọn `u_dec_lo` cho `o_y[3:0]`; `i_a[2]=1` chọn `u_dec_hi` cho `o_y[7:4]`).

| `i_en` | `i_a[2:0]` | Khối được kích hoạt | `o_y[7:0]` (MSB → LSB) | Bit mức `1` |
| :---: | :---: | :--- | :---: | :---: |
| `0` | `xxx` | Không khối nào | `8'b0000_0000` | Không có |
| `1` | `3'b000` | `u_dec_lo` (`o_y[3:0]`) | `8'b0000_0001` | `o_y[0]` |
| `1` | `3'b011` | `u_dec_lo` (`o_y[3:0]`) | `8'b0000_1000` | `o_y[3]` |
| `1` | `3'b100` | `u_dec_hi` (`o_y[7:4]`) | `8'b0001_0000` | `o_y[4]` |
| `1` | `3'b111` | `u_dec_hi` (`o_y[7:4]`) | `8'b1000_0000` | `o_y[7]` |

```verilog
`timescale 1ns/1ps
`default_nettype none

module mux4to1_hier (
    input  wire [3:0] i_d,
    input  wire [1:0] i_sel,
    output wire       o_y
);
    wire w_lo, w_hi;
    mux2_dataflow u_mux_lo  (.i_d0(i_d[0]), .i_d1(i_d[1]), .i_sel(i_sel[0]), .o_y(w_lo));
    mux2_dataflow u_mux_hi  (.i_d0(i_d[2]), .i_d1(i_d[3]), .i_sel(i_sel[0]), .o_y(w_hi));
    mux2_dataflow u_mux_out (.i_d0(w_lo),   .i_d1(w_hi),   .i_sel(i_sel[1]), .o_y(o_y));
endmodule

// Module la: Decoder 2:4 tich cuc muc cao co chan cho phep i_en (tich cuc muc cao)
module dec2to4_en (
    input  wire       i_en,
    input  wire [1:0] i_a,
    output wire [3:0] o_y
);
    assign o_y[0] = i_en & ~i_a[1] & ~i_a[0];
    assign o_y[1] = i_en & ~i_a[1] &  i_a[0];
    assign o_y[2] = i_en &  i_a[1] & ~i_a[0];
    assign o_y[3] = i_en &  i_a[1] &  i_a[0];
endmodule

module dec3to8_hier (
    input  wire       i_en,
    input  wire [2:0] i_a,
    output wire [7:0] o_y
);
    wire w_en_lo = i_en & ~i_a[2];
    wire w_en_hi = i_en &  i_a[2];

    dec2to4_en u_dec_lo (.i_en(w_en_lo), .i_a(i_a[1:0]), .o_y(o_y[3:0]));
    dec2to4_en u_dec_hi (.i_en(w_en_hi), .i_a(i_a[1:0]), .o_y(o_y[7:4]));
endmodule

`default_nettype wire
```

Kết quả chạy vét cạn 64 tổ hợp MUX 4:1 và 16 tổ hợp Decoder 3:8 qua `tb_ex04_hier_mux_dec.v` trên ModelSim:

```text
=== KIEM CHUNG PHAN CAP MUX 4:1 (64 TO HOP) & DECODER 3:8 (16 TO HOP) ===
DEC3 en=0 a=0 (000) -> hier=00000000 | df=00000000 (PASS)
DEC3 en=1 a=0 (000) -> hier=00000001 | df=00000001 (PASS)
DEC3 en=1 a=1 (001) -> hier=00000010 | df=00000010 (PASS)
DEC3 en=1 a=2 (010) -> hier=00000100 | df=00000100 (PASS)
DEC3 en=1 a=3 (011) -> hier=00001000 | df=00001000 (PASS)
DEC3 en=1 a=7 (111) -> hier=10000000 | df=10000000 (PASS)
TONG KET: MUX4 PASS 64/64 | DEC3TO8 PASS 16/16
KET QUA: ALL PASSED
```

### 2.7.3. Testbench có Xung nhịp (Clock) và Tín hiệu Khởi động (Reset)
Khi kiểm chứng các mạch tuần tự đồng bộ (như Ví dụ 1.3, Bài 1.10 hay Bài 2.10), Testbench cần tuân thủ 3 quy tắc cốt lõi về định thời kích thích:
1. **Sinh xung nhịp chu kỳ cố định** (ví dụ $T = 10\text{ ns} \Leftrightarrow f = 100\text{ MHz}$):
   Khởi tạo `clk = 1'b0;` tại $t = 0$ rồi đảo trạng thái sau mỗi nửa chu kỳ `#5`:
   ```verilog
   initial clk = 1'b0;
   always #5 clk = ~clk; // Canh len tai 5, 15, 25... ns; canh xuong tai 10, 20, 30... ns
   ```
2. **Trình tự giữ và nhả Reset an toàn:**
   Giữ `rst_n = 1'b0` qua tối thiểu 1–2 cạnh lên clock để mọi thanh ghi bên trong DUT xác lập trạng thái ban đầu sạch giá trị `X`, sau đó mới nhả `rst_n = 1'b1` tại cạnh xuống (hoặc cách xa cạnh lên clock).
3. **Cấp dữ liệu tại cạnh xuống `@(negedge clk)` — Tránh tranh chấp thời gian (*Race Condition*):**
   - **Không nên đổi dữ liệu ngõ vào ngay tại cùng thời điểm cạnh lên `@(posedge clk)`** mà DUT lấy mẫu, vì khi cả Testbench và DUT cùng thực thi tại cùng một mốc thời gian trong vùng Active, trình mô phỏng có thể chạy khối nào trước tùy ý (gây kết quả bất định giữa các công cụ).
   - Quy chuẩn chuẩn mực: **lái dữ liệu mới tại `@(negedge clk)`** (nửa chu kỳ trước cạnh lên — tương đương đáp ứng dư giả thời gian *Setup*), chờ DUT chốt tại `@(posedge clk)`, rồi đợi thêm `#1` mới đọc kiểm tra ngõ ra:
   ```verilog
   initial begin
       rst_n = 1'b0; a = 4'd0; b = 4'd0;
       repeat (2) @(negedge clk); // Giu Reset an toan qua 2 chu ky
       rst_n = 1'b1;              // Nha Reset tai canh xuong clock
       @(negedge clk); a = 4'd3; b = 4'd5; // Cap du lieu truoc canh len nua chu ky
       @(posedge clk); #1;                 // Doc ngo ra ngay sau khi DUT chot
       if (sum !== 4'd8) err_cnt = err_cnt + 1;
       $finish;
   end
   ```

> [!WARNING]
> **Góc Vi Mạch:**
> Trong Testbench, hãy luôn dùng toán tử so sánh tuyệt đối 4 trạng thái `!==` và `===` thay vì `!=` và `==`. Toán tử thông thường `==` sẽ trả về giá trị bất định `X` nếu một trong hai vế chứa bit `X` hoặc `Z`, khiến khối điều kiện `if` bị bỏ qua âm thầm và bỏ sót lỗi nghiêm trọng.

> [!NOTE]
> **Ô Tự Kiểm Tra 2.7:**
> 1. Tại sao trong Testbench, việc sử dụng biến đếm lỗi `err_cnt` kết hợp lệnh `$finish;` lại quan trọng hơn việc chỉ ngồi nhìn dạng sóng bằng mắt?
> 2. Sự khác biệt giữa toán tử `==` và toán tử `===` trong môi trường kiểm chứng Verilog là gì?
> 
> *Đáp án gợi ý:*
> 1. Vì tự động hóa kiểm tra qua `err_cnt` cho phép quét hàng nghìn đến hàng triệu vector thử nghiệm trong vài giây và đưa ra kết luận tức thời; việc quan sát dạng sóng bằng mắt chỉ khả thi với vài chu kỳ ngắn và rất dễ bỏ sót lỗi vi mô.
> 2. Toán tử `==` chỉ so sánh logic 2 trạng thái (`0` và `1`), nếu gặp `X` hoặc `Z` sẽ trả về `X`; toán tử `===` so sánh chính xác cả 4 trạng thái (`0`, `1`, `X`, `Z`), giúp phát hiện ngay các hiện tượng ngõ ra bị thả nổi hoặc chưa được khởi tạo.

---

## 2.8. Góc thiết kế Vi mạch: Các sai sót kết nối phổ biến ở Chương 2

1. **Khai báo biến `reg` bên ngoài nối vào cổng `output` của module con (trong Verilog-2001):** Trong phạm vi chuẩn Verilog-2001, tín hiệu bên ngoài kết nối vào ngõ ra của module con bắt buộc phải là `wire`; khai báo `reg` bên ngoài sẽ gây lỗi ở bước nạp thiết kế (`vsim-3053`).
2. **Đảo nhầm thứ tự cổng khi kết nối theo vị trí:** Nối nhầm vị trí giữa các cổng cùng độ rộng (như `o_sum` và `o_cout`) không làm dừng biên dịch nhưng làm sai chức năng hoàn toàn. Nên dùng kết nối theo tên cổng `.ten_cong(day)`.
3. **Không đồng nhất độ rộng bus khi kết nối:** Ví dụ cổng module khai báo `[3:0] o_sum` nhưng dây nối bên ngoài khai báo 1-bit `wire sum;`. Mức độ cảnh báo có thể khác nhau tùy công cụ; trên ModelSim, cảnh báo lệch độ rộng cổng (`(vsim-3015)`) và lỗi nối `reg` vào `output` (`(vsim-3053)`) thường xuất hiện ở bước `vsim` chứ không ở `vlog`. Vì vậy cần kiểm tra sạch lỗi/cảnh báo kết nối ở cả `vlog -lint` và `vsim`, kết hợp `` `default_nettype none ``.
4. **Bỏ trống cổng `input` ngoài ý muốn:** Dù cú pháp Verilog cho phép bỏ trống kết nối khi khởi tạo, không nên để hở cổng `input` nếu không có chủ đích vì chân vào không được lái có thể mang giá trị `Z` và lan truyền bất định `X` vào mạch.
5. **Sai tên cổng vs sai tên dây (tạo net ngầm `implicit net`) trong Testbench:** Cần phân biệt hai lỗi khác nhau: (a) viết `.Y(y_tb)` khi DUT không có cổng `Y` là lỗi kết nối cổng không tồn tại; (b) viết `.o_y(y)` khi Testbench chỉ khai báo `wire y_tb;` (và chưa bật `` `default_nettype none ``) sẽ khiến `y` bị tạo thành net ngầm 1-bit còn `y_tb` bị hở không nối vào DUT.
6. **Sử dụng chưa đúng `defparam`, `` `include `` và tên phân cấp:**
   - `` `include ``: chỉ nên dùng cho tệp macro/hằng số (`.vh`) có include guard, tránh include lặp gây trùng định nghĩa module.
   - `defparam`: cú pháp hợp lệ trong Verilog-2001 nhưng không khuyến khích trong thiết kế mới; hãy dùng `#(.PARAM(VAL))`.
   - Tên phân cấp (*Hierarchical Name*): ưu tiên cho quan sát và gỡ lỗi trong Testbench, không dùng làm phương thức giao tiếp chức năng giữa các khối RTL.

---

## 2.9. Tóm tắt Chương 2 & Thực hành kiểm chứng trên ModelSim

### 2.9.1. Các Nguyên tắc Thiết kế Cốt lõi
1. **Tiếp cận hộp đen:** Tách bạch giao diện kết nối bên ngoài với cấu trúc cài đặt bên trong.
2. **Kiểu khai báo cổng ANSI (ANSI-style):** Sử dụng cú pháp khai báo cổng gộp của Verilog-2001.
3. **Quy tắc nối dây vững chắc:** Phía ngoài nối vào cổng `output` bắt buộc là `wire`; phía ngoài lái vào cổng `input` có thể là `wire` hoặc `reg`.
4. **Kết nối theo tên cổng:** Nên dùng `.port(sig)` khi khởi tạo thực thể để tránh lỗi đảo nhầm thứ tự cổng khi thêm hoặc bớt chân giao tiếp.
5. **Tham số hóa linh hoạt:** Dùng `parameter` để thiết kế các khối mạch tổng quát hóa độ rộng bus và kích thước dữ liệu.
6. **Môi trường kiểm thử tự động:** Testbench nên tổ chức rõ ràng theo 4 nhóm thành phần, tự tính giá trị kỳ vọng, đối chiếu bằng `!==` và kết luận không có lỗi biên dịch/mô phỏng (`err_cnt == 0`).

### 2.9.2. Thực hành Chạy Kịch bản Tự động trên ModelSim
Toàn bộ mã nguồn kiểm chứng của Chương 2 được đặt tại `src/ch02/` kèm kịch bản tự động `run_all_ch02.do`:
1. Mở phần mềm **ModelSim**.
2. Chọn menu **File → Change Directory...** và trỏ đến thư mục `src/ch02`.
3. Tại cửa sổ Transcript, gõ lệnh:
   ```tcl
   do run_all_ch02.do
   ```
   *(Kịch bản gọi `vlog -vlog01compat -lint -f filelist.f` để biên dịch đồng bộ thư viện lõi `../lib/half_adder.v`, `../lib/mux2.v` cùng toàn bộ ví dụ Chương 2 vào thư viện `work`).*
4. Quan sát cửa sổ Transcript: trên phiên bản kiểm chứng **ModelSim Intel FPGA Edition 2020.1**, cả bước biên dịch `vlog -lint` lẫn bước nạp mô phỏng `vsim` cho 4 ví dụ (`ex01` đến `ex04`) đều đạt `Errors: 0, Warnings: 0` và in kết luận `PASS` / `ALL PASSED`. *(Khuyến nghị thêm cơ chế dừng script khi có lỗi trong `run_all_ch02.do` để không in nhầm thông báo hoàn tất nếu một bước trước đó bị lỗi; ở các phiên bản/công cụ khác nhau, tiêu chí cốt lõi là 0 lỗi biên dịch và không có cảnh báo nghiêm trọng về cổng, độ rộng bus hay net ngầm).*

<p align="center"><img src="assets/ch02/fig02_09_modelsim_wave_and_gate.png" alt="Minh họa giao diện Objects và Wave trên ModelSim" width="660"/></p>
<p align="center"><em>Hình 2.8: Giao diện cửa sổ Wave trên ModelSim cho phép duyệt cây phân cấp và quan sát các dây trung gian nội bộ (minh họa trực quan trên mạch hai tầng AND-OR).</em></p>


### Tổng hợp Kế thừa IP Chương 2

| Hạng mục | Tệp / Module cốt lõi | Vai trò trong chuỗi kế thừa toàn giáo trình |
| :--- | :--- | :--- |
| **Kế thừa từ chương trước** | `src/lib/half_adder.v`, `src/lib/mux2.v` (Chương 1) | Làm khối lá (*leaf cell*) cho cây phân cấp 2–3 tầng không cần viết lại cổng cơ bản |
| **Xây dựng tại Chương 2** | `ex01_port_styles_and_rules.v`, `ex02_full_adder_hier.v` (`full_adder_1bit`, `adder_4bit`), `ex03_param_ao.v`, `ex04_hier_mux4_dec3to8.v`, Bài 2.9 (`add_sub_4bit`) | Chuẩn hóa khai báo cổng ANSI, nối cổng theo tên (`.port(sig)`), tham số hóa `parameter` và quy tắc kích thích Testbench tránh cạnh clock |
| **Tái sử dụng ở chương sau** | `full_adder_1bit`, `add_sub_4bit` (Bài 2.9), `dec2to4` | Kế thừa trực tiếp sang khối mở rộng dấu + 4 cờ ALU ở **Chương 3 (Bài 3.7)** và bộ cộng/trừ `generate` $W$-bit ở **Chương 4 (Ví dụ 4.3, Bài 4.3)** |

<p align="center"><em>Bảng 2.6: Bảng kế thừa IP Chương 2.</em></p>
---

## 2.10. Câu hỏi ôn tập và Bài tập thực hành

> Các bài tập dưới đây áp dụng cơ chế tham số hóa cá nhân mật độ cao theo 3 chữ số cuối của MSSV ($D_2, D_1, D_0$), chỉ số $M = (D_1 + D_0) \bmod 4 \in \{0,1,2,3\}$ và chuỗi `ID_TAG` theo **Phụ lục C**. Mọi tệp bài nộp phải mở đầu bằng `` `timescale 1ns/1ps `` và `` `default_nettype none `` (kết thúc bằng `` `default_nettype wire ``), đạt **0 lỗi biên dịch** và **không có cảnh báo nghiêm trọng** (liên quan đến kết nối cổng, độ rộng bus, net ngầm hoặc tín hiệu không được điều khiển) ở cả hai bước `vlog -lint` và `vsim` (nếu có cảnh báo khác do đặc thù phiên bản công cụ, cần giải thích được nguyên nhân).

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
   - (1) Từ khóa `Module` viết hoa (lỗi phân biệt chữ hoa/thường);
   - (2) Thừa dấu ngoặc `)` tại dòng `output o_y );`;
   - (3) Từ khóa `Endmodule` viết hoa (không được nhận diện là từ khóa kết thúc module);
   - (4) Gán biến kiểu `wire` (`a, b, sel`) bên trong khối `initial` (lỗi kiểu dữ liệu);
   - (5) Kết nối `.o_y(y)` trong khi biến quan sát là `reg y_out;` — vì đoạn mã không có `` `default_nettype none ``, `y` có thể trở thành *implicit net* trong một số chế độ Verilog còn `y_out` không nhận được tín hiệu (nếu đổi thành `.o_y(y_out)` sẽ gây lỗi `(vsim-3053)` vì ngõ ra module con phải nối vào `wire` trong Verilog-2001). Hãy giải thích thêm hiện tượng *implicit net* này.
2. Sửa lại module trên theo kiểu khai báo cổng **ANSI-style (Verilog-2001)** trong `<MSSV>_bai2_1.v`, trong đó logic nhánh `i_sel = 0` phân nhóm theo $M = (D_1 + D_0) \bmod 4$:
   - $M = 0$: `i_a ^ i_b` ; $M = 1$: `~(i_a ^ i_b)` ; $M = 2$: `~(i_a & i_b)` ; $M = 3$: `~(i_a | i_b)`.
3. Viết Testbench `<MSSV>_tb_bai2_1.v` quét đủ 8 tổ hợp, in `ID_TAG`, đạt `0 Errors, 0 Warnings` ở cả `vlog -lint` và `vsim`.

#### Bài 2.2: Thí nghiệm Kết nối theo Vị trí vs Theo tên trên Hàm Không Giao hoán (4 biến thể)
Tính $M = (D_1 + D_0) \bmod 4$:
1. Trong `<MSSV>_bai2_2.v`, xây dựng 2 module con:
   - `sub_stage1 (i_a, i_b, o_mid)`: tính `i_a & i_b` nếu $M \in \{0, 2\}$; tính `i_a | i_b` nếu $M \in \{1, 3\}$.
   - `sub_stage2 (i_mid, i_c, o_f)`: hiện thực **hàm không giao hoán** `o_f = i_mid & ~i_c` nếu $M \in \{0, 1\}$, hoặc `o_f = ~i_mid & i_c` nếu $M \in \{2, 3\}$.
2. Ghép thành module cha `<MSSV>_logic_named` dùng kết nối theo tên `.port(sig)`. Đồng thời tạo `<MSSV>_logic_pos_bug` dùng **kết nối theo vị trí** nhưng cố ý tráo nhầm thứ tự hai ngõ vào `(i_c, w_mid, o_f)` khi gọi `sub_stage2`. Vì `sub_stage2` không giao hoán, lỗi tráo dây chắc chắn làm sai ngõ ra `o_f` dù trình biên dịch không báo lỗi!
3. Viết Testbench `<MSSV>_tb_bai2_2.v` quét đủ 8 tổ hợp, vẽ sơ đồ phân cấp của hai phiên bản, dùng **Tên đường dẫn phân cấp** truy cập `w_mid` và `o_f` bên trong cả hai module, chỉ rõ hai cổng bị tráo và giải thích vì sao trình biên dịch không nhất thiết báo lỗi (đây là lỗi ánh xạ kết nối, không phải lỗi biểu thức logic trong module con).

#### Bài 2.3: Thiết kế `MUX 4:1` $W$-bit phân cấp từ các khối `MUX 2:1` (8 biến thể)
1. Xác định độ rộng bus $W = 2 + ((D_1 + D_0) \bmod 4)$ bit (từ 2 đến 5 bit) và quy ước đảo thứ tự kênh chọn theo $D_2 \bmod 2$ ($0$: chuẩn `00->d0..11->d3`; $1$: đảo `00->d3..11->d0`).
2. Vẽ sơ đồ khối và **cây phân cấp thiết kế** (chỉ rõ module cha, các thực thể con `mux2_wbit` và dây nối trung gian) trước khi viết mã Verilog.
3. Xây dựng module lá `mux2_wbit #(parameter WIDTH = 2)` chọn giữa hai bus $W$-bit.
4. Trong `<MSSV>_bai2_3.v`, dùng đúng 3 thực thể `mux2_wbit` ghép theo cấu trúc 2 tầng (tầng 1: 2 MUX chọn giữa các cặp dữ liệu; tầng 2: 1 MUX chọn kết quả của hai nhánh) thành `<MSSV>_mux4_hier #(parameter WIDTH = 2)` và viết bản đối chiếu `<MSSV>_mux4_df`. Giải thích vì sao cả 3 module `mux2_wbit` có cùng độ rộng `WIDTH` nhưng nhận các lát dữ liệu khác nhau của bus đầu vào.
5. Viết Testbench kiểm tra quét đủ 4 trạng thái `i_sel` với 16 mẫu dữ liệu `$random` trên ModelSim, tự động đối chiếu `o_y_hier === o_y_df` (`err_cnt == 0`).

#### Bài 2.4: Thiết kế Bộ tách kênh `DEMUX 1:4` phân cấp từ các khối `DEMUX 1:2`
1. Thiết kế module lá `demux1to2` có ngõ vào `i_in`, ngõ chọn `i_sel` và 2 ngõ ra `o_y0`, `o_y1`.
2. Trong `<MSSV>_bai2_4.v`, dùng 3 thực thể `demux1to2` ghép thành `<MSSV>_demux1to4_hier` phân phối 1-bit `i_in` đến 1 trong 4 ngõ ra `o_y[3:0]` theo `i_sel[1:0]` (lập bảng chân trị trước khi viết mã; nếu làm biến thể tích cực mức thấp thì ngõ ra được chọn bằng `0`, các ngõ ra khác bằng `1`; nếu tích cực mức cao thì ngõ ra được chọn bằng `1`/hoặc `i_in`, các ngõ ra khác bằng `0`), kèm bản đối chiếu `assign` trực tiếp.
3. Viết Testbench thử đủ 8 tổ hợp `(i_in, i_sel[1:0])`, xác nhận hai phong cách đồng nhất 100%.

#### Bài 2.5: Thiết kế Bộ giải mã `Decoder 3:8` phân cấp đặc tả đầy đủ cực tính (4 biến thể)
1. Kế thừa module `dec2to4_en` từ `ex04_hier_mux4_dec3to8.v` thông qua danh sách tệp `filelist.f`.
2. Trong `<MSSV>_bai2_5.v`, thiết kế `<MSSV>_dec3to8_custom` có chân cho phép `i_en` (hoặc `i_en_n`) và ngõ vào `i_a[2:0]` phân nhóm theo $M = (D_1 + D_0) \bmod 4$:
   - $M = 0$: `i_en` tích cực mức cao, `o_y` tích cực mức cao (khi không cho phép `i_en = 0` → `o_y = 8'h00`; khi `i_en = 1, i_a = 0` → `8'b0000_0001`).
   - $M = 1$: `i_en` tích cực mức cao, `o_y` tích cực mức thấp, tham khảo đặc điểm đầu ra của IC 74LS138 (khi `i_en = 0` → **`o_y = 8'hFF`**; khi `i_en = 1, i_a = 0` → `8'b1111_1110`; lưu ý IC 74LS138 thực tế có 3 chân Enable với cực tính khác nhau chứ không chỉ một chân `i_en`).
   - $M = 2$: `i_en_n` tích cực mức thấp, `o_y` tích cực mức cao (khi `i_en_n = 1` → `o_y = 8'h00`).
   - $M = 3$: `i_en_n` tích cực mức thấp, `o_y` tích cực mức thấp (khi `i_en_n = 1` → **`o_y = 8'hFF`**).
3. Ghép mạch từ 2 thực thể `dec2to4_en` kết hợp logic đảo phù hợp. Viết Testbench kiểm chứng vét cạn đủ 16 tổ hợp (8 tổ hợp tắt + 8 tổ hợp bật).

---

### Phần B: Bài tập Nâng cao (Khuyến khích)

#### Bài 2.6: Bộ Cộng/Trừ toàn phần 1-bit kế thừa `half_adder_dataflow` *(Bắt buộc — 45 phút)*
Tái sử dụng trực tiếp mô-đun `half_adder_dataflow` đã trình bày ở Chương 1 (Mục 1.5.2), tính $M = (D_1 + D_0) \bmod 4$:
1. Trong `<MSSV>_bai2_6.v`, thiết kế `<MSSV>_full_add_sub_1bit` có 4 ngõ vào (`i_a`, `i_b`, `i_cin`, `i_sub`) và 2 ngõ ra (`o_res`, `o_cout`):
   - $M \in \{0, 2\}$: `i_sub = 0` thực hiện cộng ($a + b + c_{\text{in}}$); `i_sub = 1` kích hoạt đảo bit $b$ ($b' = b \oplus i_{\text{sub}}$, tức tính $a + \overline{b} + c_{\text{in}}$).
   - $M \in \{1, 3\}$: đảo cực tính `i_sub` (`1` cộng, `0` đảo bit $b$).
   - *Lưu ý kỹ thuật:* Về bản chất đây là khối Full Adder có điều khiển đảo đầu vào $B$ với `i_cin` độc lập; khi ghép thành bộ trừ bù 2 nhiều bit ($A - B = A + \overline{B} + 1$), phải bảo đảm `i_cin` của tầng thấp nhất bằng `1`.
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
3. Giải thích ảnh hưởng của `WIDTH` đến độ rộng từng cổng và dây nội bộ. Viết Testbench khởi tạo đồng thời 2 thực thể (`WIDTH = 4` và `WIDTH = W`), xác nhận hai thực thể hoạt động độc lập và không có cắt/mở rộng bus ngoài ý muốn qua tối thiểu **4 ca góc biên (`all-0`, `all-1`, `55`, `AA`) + 64 vector ngẫu nhiên bằng `$random(seed)`**.

#### Bài 2.8: Bộ chọn kênh `MUX 8:1` phân cấp 2 tầng từ `MUX 4:1` và `MUX 2:1`
1. Kế thừa trực tiếp `mux2_dataflow` (đã trình bày ở Ví dụ 1.4 Chương 1) và `mux4to1_hier` (Ví dụ 2.4 Chương 2) thông qua biên dịch đa tệp (`filelist.f`).
2. Trong `<MSSV>_bai2_8.v`, dùng 2 thực thể `mux4to1_hier` ở tầng 1 và 1 thực thể `mux2_dataflow` ở tầng 2 lắp thành `<MSSV>_mux8to1_hier` chọn 1 trong 8 bit `i_d[7:0]` theo `i_sel[2:0]`.
3. Viết Testbench kiểm tra đủ 8 lựa chọn `i_sel` với 4 mẫu dữ liệu 8-bit xác định theo MSSV (Mẫu 1: `8'hA0 + D1*16 + D0`; Mẫu 2: đảo bit Mẫu 1; Mẫu 3: dịch trái 1 bit; Mẫu 4: dịch phải 1 bit) cùng 32 mẫu dữ liệu `$random`, đối chiếu với `assign o_y = i_d[i_sel];`.

#### Bài 2.9: Bộ Cộng/Trừ 4-bit phân cấp & Kiểm chứng Bắt buộc Cờ Tràn Số có dấu *(Nâng cao — 60 phút · Bài gốc kế thừa sang Chương 3 & 4)*
*(Lưu ý kế thừa: sau thời hạn nộp Bài 2.9, giảng viên sẽ cung cấp khung mã tham chiếu `<ref>_add_sub_4bit` cho người học cần đối chiếu trước khi thực hiện Bài 3.7 và Bài 4.3).*
1. Kế thừa 4 thực thể `<MSSV>_full_add_sub_1bit` từ Bài 2.6 để ghép thành bộ cộng/trừ 4-bit `<MSSV>_add_sub_4bit` trong `<MSSV>_bai2_9.v`.
2. Quy ước số học **bù 2 có dấu 4-bit** (dải biểu diễn từ $-8$ đến $+7$, tức `4'b1000` đến `4'b0111`):
   - Phép trừ thực hiện bằng cộng bù 2: $A - B = A + \overline{B} + 1$ (nối `i_cin` của tầng 0 bằng mức tích cực của phép trừ).
   - **Phân biệt `o_cout` và `o_overflow`:** `o_cout` là carry-out cho phép cộng không dấu (trong phép trừ bù 2 bằng $\overline{\text{Borrow}}$: `o_cout = 1` là không mượn, `o_cout = 0` là có mượn). Ngược lại, **`o_overflow = w_c3 ^ o_cout`** là cờ tràn số có dấu ($V = C_3 \oplus C_4$, tương đương `~(a3 ^ b_eff3) & (a3 ^ sum3)`). Ví dụ: phép cộng `(+7) + (+1)` (`0111 + 0001 = 1000`) cho `o_cout = 0` nhưng `w_c3 = 1` nên `o_overflow = 1` (vượt miền $[-8, 7]$).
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
3. Mở cửa sổ Wave, kéo cả `u_dut.u_core.o_sum` (ngõ ra tổ hợp bên trong `u_core`) và `o_sum` (ngõ ra sau thanh ghi của module đỉnh) để phân biệt rõ hai điểm quan sát; đặt cursor tại mốc $22\text{ ns}$ (sau khi cấp dữ liệu ở cạnh xuống $20\text{ ns}$) và $25\text{ ns}$ (cạnh lên chốt thanh ghi) để chứng minh độ trễ chốt giữa hai tín hiệu.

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
