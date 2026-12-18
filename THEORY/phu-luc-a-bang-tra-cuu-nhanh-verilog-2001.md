# Phụ lục A. Bảng tra cứu Nhanh Verilog-2001/2005 (`IEEE 1364-2001/2005`)

> **Mục tiêu sử dụng:** Phụ lục A đóng vai trò sổ tay tra cứu kỹ thuật nhanh về toàn bộ từ khóa chuẩn **Verilog (IEEE Std 1364-2001/2005)** (đã được hợp nhất vào **IEEE Std 1800** từ năm 2009), kèm bảng thứ tự ưu tiên toán tử, quy tắc xác định độ rộng bit, hệ thống tác vụ (*System Tasks*) và chỉ thị trình biên dịch (*Compiler Directives*). Khi thiết kế ở mức **RTL** (*Register-Transfer Level* — mức chuyển giao thanh ghi) hoặc viết **Testbench** kiểm chứng, người học có thể đối chiếu trực tiếp khả năng **Tổng hợp logic** (*Logic Synthesis*) lên phần cứng **FPGA** (*Field-Programmable Gate Array*) hay **ASIC** (*Application-Specific Integrated Circuit*) của từng thành phần cú pháp.

---

## A.1. Bảng Toàn bộ Từ khóa Chuẩn IEEE 1364-2001/2005 & Khả năng Tổng hợp

Theo **IEEE Std 1364-2005, Annex B**, ngôn ngữ mô tả phần cứng Verilog có tổng cộng **124 từ khóa** viết thường (*lowercase*): gồm **102 từ khóa** từ chuẩn gốc IEEE 1364-1995, **21 từ khóa** bổ sung trong Verilog-2001 (`automatic`, `cell`, `config`, `design`, `endconfig`, `endgenerate`, `generate`, `genvar`, `incdir`, `include`, `instance`, `liblist`, `library`, `localparam`, `noshowcancelled`, `pulsestyle_ondetect`, `pulsestyle_onevent`, `showcancelled`, `signed`, `unsigned`, `use`) và **1 từ khóa** bổ sung trong Verilog-2005 (`uwire` — *unresolved wire*, dây chỉ cho phép một nguồn lái duy nhất). *(Lưu ý: `or` xuất hiện ở cả hai vai trò: từ khóa ngăn cách sự kiện trong danh sách nhạy và cổng nguyên thủy `or`).*

Mỗi từ khóa trong bảng dưới đây được phân loại theo ba mức:
- **Tổng hợp được (Synthesizable):** Công cụ tổng hợp ánh xạ trực tiếp thành phần tử logic/thanh ghi trên phần cứng.
- **Có điều kiện / Một phần (Conditional):** Tổng hợp được nếu tuân theo đúng mẫu thiết kế RTL (ví dụ: vòng lặp `for` có số lần lặp tĩnh, phép `assign` không gắn độ mạnh hay trễ `#`).
- **Chỉ mô phỏng (Simulation-Only):** Công cụ tổng hợp bỏ qua hoặc báo lỗi; chỉ dùng trong Testbench, mô hình định thời cell hoặc mô phỏng mức chuyển mạch (*Switch-Level*).

### 1. Nhóm Cấu trúc Module, Phân cấp & Sinh mạch (Structural & Hierarchy)

<table align="center">
<thead>
<tr>
<th>Từ khóa</th>
<th>Phiên bản</th>
<th>Khả năng tổng hợp</th>
<th>Vai trò &amp; Ghi chú sử dụng</th>
</tr>
</thead>
<tbody>
<tr>
<td><code>module</code>, <code>endmodule</code></td>
<td>1995</td>
<td>Tổng hợp được</td>
<td align="justify">Khai báo ranh giới đơn vị thiết kế phần cứng cơ bản.</td>
</tr>
<tr>
<td><code>macromodule</code></td>
<td>1995</td>
<td>Tổng hợp được</td>
<td align="justify">Tương đương <code>module</code>, gợi ý công cụ giữ phẳng cấu trúc một khối thống nhất.</td>
</tr>
<tr>
<td><code>input</code>, <code>output</code>, <code>inout</code></td>
<td>1995</td>
<td>Tổng hợp được</td>
<td align="justify">Khai báo hướng cổng vào, ra và hai chiều (<em>Tri-state</em> hai chiều chỉ dùng ở chân vào/ra ngoài chip).</td>
</tr>
<tr>
<td><code>parameter</code></td>
<td>1995</td>
<td>Tổng hợp được</td>
<td align="justify">Hằng số cấu hình cấp module, có thể ghi đè khi gọi thể hiện (<em>Instantiation</em>).</td>
</tr>
<tr>
<td><code>localparam</code></td>
<td>2001</td>
<td>Tổng hợp được</td>
<td align="justify">Hằng số cục bộ nội bộ module (thường dùng mã hóa trạng thái FSM), không cho phép ghi đè từ bên ngoài.</td>
</tr>
<tr>
<td><code>defparam</code></td>
<td>1995</td>
<td>Có điều kiện</td>
<td align="justify">Ghi đè <code>parameter</code> theo đường dẫn phân cấp; không khuyến khích vì gây khó khăn cho tổng hợp, nên truyền qua <code>#(.PARAM(VAL))</code>.</td>
</tr>
<tr>
<td><code>generate</code>, <code>endgenerate</code>, <code>genvar</code></td>
<td>2001</td>
<td>Tổng hợp được</td>
<td align="justify">Sinh phần cứng lặp hoặc có điều kiện lúc biên dịch (<code>for</code>, <code>if</code>, <code>case</code> với chỉ số <code>genvar</code> hằng).</td>
</tr>
<tr>
<td><code>cell</code>, <code>config</code>, <code>endconfig</code>, <code>design</code>, <code>instance</code>, <code>liblist</code>, <code>library</code>, <code>incdir</code>, <code>include</code>, <code>use</code></td>
<td>2001</td>
<td>Chỉ mô phỏng</td>
<td align="justify">Quản lý ánh xạ thư viện cell và phiên bản module ở mức trình biên dịch/mô phỏng, không phải phần tử RTL.</td>
</tr>
</tbody>
</table>
<p align="center"><em>Bảng A.1: Từ khóa nhóm cấu trúc module, phân cấp và sinh mạch (theo IEEE Std 1364-2005, Annex B).</em></p>

### 2. Nhóm Kiểu dữ liệu, Dải bit & Độ mạnh (Data Types & Strengths)

<table align="center">
<thead>
<tr>
<th>Từ khóa</th>
<th>Phiên bản</th>
<th>Khả năng tổng hợp</th>
<th>Vai trò &amp; Ghi chú sử dụng</th>
</tr>
</thead>
<tbody>
<tr>
<td><code>wire</code>, <code>tri</code></td>
<td>1995</td>
<td>Tổng hợp được</td>
<td align="justify">Dây nối (<em>Net</em>) truyền tín hiệu liên tục từ cổng hoặc lệnh <code>assign</code>.</td>
</tr>
<tr>
<td><code>uwire</code></td>
<td>2005</td>
<td>Tổng hợp được</td>
<td align="justify">Dây nối chỉ cho phép một nguồn điều khiển duy nhất, giúp phát hiện lỗi đa nguồn lái (<em>Multi-driven net</em>) ngay khi biên dịch.</td>
</tr>
<tr>
<td><code>reg</code></td>
<td>1995</td>
<td>Tổng hợp được</td>
<td align="justify">Biến lưu giá trị gán trong <code>always</code>; tổng hợp thành Flip-Flop, Latch hoặc dây tổ hợp tùy danh sách nhạy.</td>
</tr>
<tr>
<td><code>integer</code></td>
<td>1995</td>
<td>Có điều kiện</td>
<td align="justify">Số nguyên có dấu 32-bit; thường làm biến đếm vòng lặp tĩnh <code>for</code> trong RTL hoặc biến đếm trong Testbench.</td>
</tr>
<tr>
<td><code>signed</code>, <code>unsigned</code></td>
<td>2001</td>
<td>Tổng hợp được</td>
<td align="justify">Khai báo vector <code>wire</code>, <code>reg</code> hoặc cổng dùng số học bù 2 có dấu hay không dấu.</td>
</tr>
<tr>
<td><code>wand</code>, <code>wor</code>, <code>triand</code>, <code>trior</code></td>
<td>1995</td>
<td>Có điều kiện</td>
<td align="justify">Dây nối có logic AND/OR nối dây tự động; ít được công cụ tổng hợp FPGA hỗ trợ trực tiếp bên trong lõi chip.</td>
</tr>
<tr>
<td><code>tri0</code>, <code>tri1</code></td>
<td>1995</td>
<td>Chỉ mô phỏng</td>
<td align="justify">Mô hình hóa điện trở kéo xuống 0 hoặc kéo lên 1 khi dây ở trạng thái trở kháng cao <code>Z</code>.</td>
</tr>
<tr>
<td><code>trireg</code></td>
<td>1995</td>
<td>Chỉ mô phỏng</td>
<td align="justify">Dây giữ điện tích dùng trong mô phỏng cấp chuyển mạch (xem Phụ lục B).</td>
</tr>
<tr>
<td><code>supply0</code>, <code>supply1</code></td>
<td>1995</td>
<td>Có điều kiện</td>
<td align="justify">Nguồn cấp <code>0</code> và <code>1</code> mạnh nhất (mức 7); trong RTL thông thường nên thay bằng hằng số <code>1'b0</code>, <code>1'b1</code>.</td>
</tr>
<tr>
<td><code>real</code>, <code>realtime</code>, <code>time</code></td>
<td>1995</td>
<td>Chỉ mô phỏng</td>
<td align="justify">Kiểu dấu chấm động 64-bit và biến lưu mốc thời gian mô phỏng; không tổng hợp được thành mạch số trực tiếp.</td>
</tr>
<tr>
<td><code>event</code></td>
<td>1995</td>
<td>Chỉ mô phỏng</td>
<td align="justify">Biến đồng bộ sự kiện trừu tượng (kích hoạt bằng <code>-&gt;</code>) phục vụ phối hợp trong Testbench.</td>
</tr>
<tr>
<td><code>scalared</code>, <code>vectored</code></td>
<td>1995</td>
<td>Chỉ mô phỏng</td>
<td align="justify">Kiểm soát truy xuất từng bit riêng lẻ trên bus net trong mô phỏng.</td>
</tr>
<tr>
<td><code>strong0</code>, <code>strong1</code>, <code>pull0</code>, <code>pull1</code>, <code>weak0</code>, <code>weak1</code>, <code>highz0</code>, <code>highz1</code>, <code>large</code>, <code>medium</code>, <code>small</code></td>
<td>1995</td>
<td>Chỉ mô phỏng</td>
<td align="justify">Các mức độ mạnh điều khiển (<em>Drive Strength</em>) và độ mạnh tích điện (<em>Charge Strength</em>); bị bỏ qua khi tổng hợp.</td>
</tr>
</tbody>
</table>
<p align="center"><em>Bảng A.2: Từ khóa nhóm kiểu dữ liệu, dải bit và độ mạnh tín hiệu.</em></p>

### 3. Nhóm Khối Thủ tục, Điều khiển luồng & Hàm/Tác vụ (Procedural & Control)

<table align="center">
<thead>
<tr>
<th>Từ khóa</th>
<th>Phiên bản</th>
<th>Khả năng tổng hợp</th>
<th>Vai trò &amp; Ghi chú sử dụng</th>
</tr>
</thead>
<tbody>
<tr>
<td><code>assign</code></td>
<td>1995</td>
<td>Có điều kiện</td>
<td align="justify">Gán liên tục (<em>Continuous Assignment</em>) tổng hợp thành mạch tổ hợp; dạng <code>assign</code>/<code>deassign</code> bên trong khối thủ tục chỉ dùng mô phỏng.</td>
</tr>
<tr>
<td><code>deassign</code>, <code>force</code>, <code>release</code></td>
<td>1995</td>
<td>Chỉ mô phỏng</td>
<td align="justify">Ghi đè hoặc giải phóng cưỡng bức giá trị tín hiệu từ Testbench.</td>
</tr>
<tr>
<td><code>always</code></td>
<td>1995</td>
<td>Tổng hợp được</td>
<td align="justify">Khối thủ tục lặp vô hạn tạo mạch tổ hợp (<code>always @(*)</code>) hoặc mạch tuần tự (<code>always @(posedge clk)</code>).</td>
</tr>
<tr>
<td><code>initial</code></td>
<td>1995</td>
<td>Chỉ mô phỏng*</td>
<td align="justify">Chạy một lần tại <code>t = 0</code>; dùng trong Testbench (một số dòng FPGA cho phép khởi tạo nội dung RAM bằng <code>initial</code>).</td>
</tr>
<tr>
<td><code>begin</code>, <code>end</code></td>
<td>1995</td>
<td>Tổng hợp được</td>
<td align="justify">Bao bọc khối lệnh thực thi tuần tự.</td>
</tr>
<tr>
<td><code>fork</code>, <code>join</code></td>
<td>1995</td>
<td>Chỉ mô phỏng</td>
<td align="justify">Thực thi song song nhiều nhánh lệnh theo thời gian mô phỏng trong Testbench.</td>
</tr>
<tr>
<td><code>if</code>, <code>else</code></td>
<td>1995</td>
<td>Tổng hợp được</td>
<td align="justify">Nhánh điều kiện có thứ tự ưu tiên; tạo mạch MUX ưu tiên (<em>Priority Encoder/MUX</em>).</td>
</tr>
<tr>
<td><code>case</code>, <code>casez</code>, <code>casex</code>, <code>default</code>, <code>endcase</code></td>
<td>1995</td>
<td>Có điều kiện</td>
<td align="justify">Nhánh chọn song song; cần tránh <code>casex</code> trong RTL tổng hợp vì coi cả giá trị bất định <code>x</code> là "không quan tâm" (nên dùng <code>casez</code>).</td>
</tr>
<tr>
<td><code>for</code></td>
<td>1995</td>
<td>Có điều kiện</td>
<td align="justify">Tổng hợp được khi giới hạn lặp xác định tĩnh tại thời điểm biên dịch (trải phẳng thành mạch lặp).</td>
</tr>
<tr>
<td><code>while</code>, <code>repeat</code>, <code>forever</code></td>
<td>1995</td>
<td>Chỉ mô phỏng</td>
<td align="justify">Các vòng lặp phụ thuộc điều kiện động hoặc vô tận phục vụ tạo xung nhịp và kiểm chứng Testbench.</td>
</tr>
<tr>
<td><code>disable</code></td>
<td>1995</td>
<td>Chỉ mô phỏng</td>
<td align="justify">Ngắt khối lệnh hoặc tác vụ đang chạy theo tên nhãn (tương tự cơ chế thoát sớm).</td>
</tr>
<tr>
<td><code>function</code>, <code>endfunction</code></td>
<td>1995</td>
<td>Tổng hợp được</td>
<td align="justify">Hàm tổ hợp không chứa trễ <code>#</code> hay <code>@</code>, trả về một giá trị duy nhất tại thời điểm 0 đơn vị.</td>
</tr>
<tr>
<td><code>task</code>, <code>endtask</code></td>
<td>1995</td>
<td>Có điều kiện</td>
<td align="justify">Chỉ tổng hợp được nếu không chứa điều khiển thời gian (<code>#</code>, <code>@</code>, <code>wait</code>); chủ yếu dùng viết tác vụ kiểm tra trong Testbench.</td>
</tr>
<tr>
<td><code>automatic</code></td>
<td>2001</td>
<td>Chỉ mô phỏng</td>
<td align="justify">Cấp phát vùng nhớ riêng cho mỗi lần gọi hàm/tác vụ để hỗ trợ đệ quy và thực thi tái nhập song song.</td>
</tr>
<tr>
<td><code>posedge</code>, <code>negedge</code>, <code>or</code></td>
<td>1995</td>
<td>Tổng hợp được</td>
<td align="justify">Bắt cạnh lên, cạnh xuống hoặc ghép nhiều sự kiện trong danh sách nhạy <code>always @(...)</code>.</td>
</tr>
<tr>
<td><code>wait</code></td>
<td>1995</td>
<td>Chỉ mô phỏng</td>
<td align="justify">Tạm dừng thực thi đến khi biểu thức điều kiện đúng (nhạy theo mức logic).</td>
</tr>
</tbody>
</table>
<p align="center"><em>Bảng A.3: Từ khóa nhóm khối thủ tục, điều khiển luồng và hàm/tác vụ.</em></p>

### 4. Nhóm Cổng Cơ bản, UDP, Chuyển mạch & Định thời Cell

<table align="center">
<thead>
<tr>
<th>Từ khóa</th>
<th>Phiên bản</th>
<th>Khả năng tổng hợp</th>
<th>Vai trò &amp; Ghi chú sử dụng</th>
</tr>
</thead>
<tbody>
<tr>
<td><code>and</code>, <code>nand</code>, <code>or</code>, <code>nor</code>, <code>xor</code>, <code>xnor</code>, <code>not</code>, <code>buf</code></td>
<td>1995</td>
<td>Tổng hợp được</td>
<td align="justify">Cổng logic dựng sẵn (<em>Gate Primitives</em>) mô tả cấu trúc mức cổng.</td>
</tr>
<tr>
<td><code>bufif0</code>, <code>bufif1</code>, <code>notif0</code>, <code>notif1</code></td>
<td>1995</td>
<td>Có điều kiện</td>
<td align="justify">Bộ đệm 3 trạng thái; tổng hợp thành chân I/O ngoài chip hoặc bus ngoài (tránh dùng 3 trạng thái nội bộ ASIC/FPGA).</td>
</tr>
<tr>
<td><code>nmos</code>, <code>pmos</code>, <code>cmos</code>, <code>rnmos</code>, <code>rpmos</code>, <code>rcmos</code>, <code>tran</code>, <code>rtran</code>, <code>tranif0</code>, <code>tranif1</code>, <code>rtranif0</code>, <code>rtranif1</code>, <code>pullup</code>, <code>pulldown</code></td>
<td>1995</td>
<td>Chỉ mô phỏng</td>
<td align="justify">Phần tử cấp chuyển mạch mức transistor và điện trở kéo (chi tiết tại Phụ lục B).</td>
</tr>
<tr>
<td><code>primitive</code>, <code>endprimitive</code>, <code>table</code>, <code>endtable</code></td>
<td>1995</td>
<td>Chỉ mô phỏng</td>
<td align="justify">Định nghĩa phần tử nguyên thủy do người dùng tự tạo (<em>User-Defined Primitive</em> — UDP) mô tả thư viện cell ASIC.</td>
</tr>
<tr>
<td><code>specify</code>, <code>endspecify</code>, <code>specparam</code>, <code>ifnone</code>, <code>pulsestyle_onevent</code>, <code>pulsestyle_ondetect</code>, <code>showcancelled</code>, <code>noshowcancelled</code></td>
<td>1995 / 2001</td>
<td>Chỉ mô phỏng</td>
<td align="justify">Khối mô tả trễ đường truyền từ chân tới chân và kiểm tra vi phạm <em>Setup</em>/<em>Hold</em> (<em>SDF Back-Annotation</em>) sau đặt tuyến.</td>
</tr>
<tr>
<td><code>edge</code></td>
<td>1995</td>
<td>Chỉ mô phỏng</td>
<td align="justify">Dùng để chỉ định cạnh chuyển đổi tùy biến trong khối kiểm tra định thời <code>specify</code>.</td>
</tr>
</tbody>
</table>
<p align="center"><em>Bảng A.4: Từ khóa nhóm cổng nguyên thủy, UDP, chuyển mạch và định thời cell.</em></p>

---

## A.2. Bảng Toán tử, Thứ tự Ưu tiên & Quy tắc Xác định Độ rộng Bit

Khi kết hợp nhiều toán tử trên một dòng lệnh, trình biên dịch Verilog phân tích theo thứ tự ưu tiên giảm dần từ **bậc 1 (cao nhất) đến bậc 13 (thấp nhất)** (theo IEEE Std 1364-2005, Bảng 5-4). Nguyên tắc an toàn là nên dùng dấu ngoặc đơn `()` cho mọi biểu thức phức tạp để tránh nhầm lẫn.

<table align="center">
<thead>
<tr>
<th>Bậc ưu tiên</th>
<th>Nhóm toán tử</th>
<th>Ký hiệu</th>
<th>Quy tắc kết hợp</th>
<th>Ghi chú độ rộng bit kết quả</th>
</tr>
</thead>
<tbody>
<tr>
<td><strong>1</strong> (cao nhất)</td>
<td>Đảo bit, Đảo logic, Toán tử một ngôi, Rút gọn bit</td>
<td><code>+</code>, <code>-</code>, <code>!</code>, <code>~</code>, <code>&amp;</code>, <code>~&amp;</code>, <code>|</code>, <code>~|</code>, <code>^</code>, <code>~^</code>, <code>^~</code></td>
<td>— (một ngôi)</td>
<td align="justify"><code>!</code>, toán tử rút gọn (<em>Reduction</em>) luôn trả về <strong>1 bit</strong>; <code>~</code>, <code>-</code> một ngôi có độ rộng phụ thuộc ngữ cảnh (<em>Context-Determined</em>).</td>
</tr>
<tr>
<td><strong>2</strong></td>
<td>Lũy thừa (Verilog-2001)</td>
<td><code>**</code></td>
<td>Trái sang phải</td>
<td align="justify">Không dùng cho phần cứng tổng hợp trừ khi cơ số là lũy thừa của 2 hoặc các hằng số tính sẵn.</td>
</tr>
<tr>
<td><strong>3</strong></td>
<td>Nhân, Chia, Chia lấy dư</td>
<td><code>*</code>, <code>/</code>, <code>%</code></td>
<td>Trái sang phải</td>
<td align="justify">Phép chia <code>/</code> và <code>%</code> chỉ nên tổng hợp khi số chia là hằng số lũy thừa của 2.</td>
</tr>
<tr>
<td><strong>4</strong></td>
<td>Cộng, Trừ hai ngôi</td>
<td><code>+</code>, <code>-</code></td>
<td>Trái sang phải</td>
<td align="justify">Độ rộng lấy bằng <code>max(W_trái, W_phải, W_đích)</code>; để giữ bit nhớ <em>Carry</em> phải cộng với biến đích đủ rộng hơn 1 bit.</td>
</tr>
<tr>
<td><strong>5</strong></td>
<td>Dịch bit logic &amp; số học</td>
<td><code>&lt;&lt;</code>, <code>&gt;&gt;</code>, <code>&lt;&lt;&lt;</code>, <code>&gt;&gt;&gt;</code></td>
<td>Trái sang phải</td>
<td align="justify"><strong>Toán hạng số lượng dịch là Self-Determined!</strong> Toán tử <code>&gt;&gt;&gt;</code> chỉ chèn bit dấu khi toán hạng trái có kiểu <code>signed</code>.</td>
</tr>
<tr>
<td><strong>6</strong></td>
<td>So sánh quan hệ</td>
<td><code>&lt;</code>, <code>&lt;=</code>, <code>&gt;</code>, <code>&gt;=</code></td>
<td>Trái sang phải</td>
<td align="justify">Hai vế tự đồng bộ về độ rộng lớn hơn; trả về <strong>1 bit</strong> (hoặc <code>1'bx</code> nếu chứa <code>x</code>/<code>z</code>).</td>
</tr>
<tr>
<td><strong>7</strong></td>
<td>So sánh bằng &amp; bằng tuyệt đối</td>
<td><code>==</code>, <code>!=</code>, <code>===</code>, <code>!==</code></td>
<td>Trái sang phải</td>
<td align="justify"><code>===</code> và <code>!==</code> so sánh cả 4 trạng thái <code>0, 1, x, z</code> (<strong>chỉ mô phỏng</strong>); trả về <strong>1 bit</strong>.</td>
</tr>
<tr>
<td><strong>8</strong></td>
<td>AND từng bit</td>
<td><code>&amp;</code></td>
<td>Trái sang phải</td>
<td align="justify">Độ rộng bằng giá trị lớn nhất giữa các toán hạng và vế trái phép gán.</td>
</tr>
<tr>
<td><strong>9</strong></td>
<td>XOR, XNOR từng bit</td>
<td><code>^</code>, <code>^~</code>, <code>~^</code></td>
<td>Trái sang phải</td>
<td align="justify">Độ rộng phụ thuộc ngữ cảnh.</td>
</tr>
<tr>
<td><strong>10</strong></td>
<td>OR từng bit</td>
<td><code>|</code></td>
<td>Trái sang phải</td>
<td align="justify">Độ rộng phụ thuộc ngữ cảnh.</td>
</tr>
<tr>
<td><strong>11</strong></td>
<td>AND logic</td>
<td><code>&amp;&amp;</code></td>
<td>Trái sang phải</td>
<td align="justify">Mỗi vế là <em>Self-Determined</em> (khác 0 coi là đúng); trả về <strong>1 bit</strong>.</td>
</tr>
<tr>
<td><strong>12</strong></td>
<td>OR logic</td>
<td><code>||</code></td>
<td>Trái sang phải</td>
<td align="justify">Mỗi vế là <em>Self-Determined</em>; trả về <strong>1 bit</strong>.</td>
</tr>
<tr>
<td><strong>13</strong> (thấp nhất)</td>
<td>Toán tử điều kiện ba ngôi</td>
<td><code>?:</code></td>
<td>Phải sang trái</td>
<td align="justify">Điều kiện là <em>Self-Determined</em>; nhánh đúng/sai lấy theo độ rộng lớn nhất giữa hai nhánh và vế đích.</td>
</tr>
</tbody>
</table>
<p align="center"><em>Bảng A.5: Thứ tự ưu tiên 13 bậc của các toán tử Verilog (theo IEEE Std 1364-2005). Chỉ toán tử điều kiện <code>?:</code> kết hợp phải sang trái.</em></p>

*(Ghi chú: Ghép nối `{a, b}` và lặp `{N{a}}` có độ rộng **Self-Determined**, bằng tổng độ rộng các thành phần bên trong ngoặc nhọn).*

### Nguyên tắc Chuẩn hóa về Độ rộng Bit & Dấu (*Bit-Width & Signedness Rules*)

1. **Biểu thức Tự xác định (*Self-Determined*):** Độ rộng tính toán chỉ phụ thuộc vào bản thân biểu thức đó, không bị giãn theo vế trái phép gán (`LHS`). Ví dụ điển hình:
   - Biểu thức bên trong `{...}` luôn tính theo đúng khai báo từng thành phần; **không được** đặt số nguyên không khai báo độ rộng (như `{3, a}`) trong ghép chuỗi vì chuẩn quy định hằng nguyên trần có độ rộng tối thiểu 32 bit.
   - Phép so sánh, toán tử rút gọn (`&a`), và vế đếm bước dịch (`a << shamt`).
2. **Biểu thức Phụ thuộc Ngữ cảnh (*Context-Determined*):** Phép cộng `+`, trừ `-`, toán tử bit `&`, `|`, `^` sẽ mở rộng **tất cả các toán hạng** lên bằng kích thước lớn nhất trong các toán hạng và vế trái phép gán (`LHS`) *trước khi* thực hiện phép tính.
   - Ví dụ: với `reg [7:0] a, b; reg [8:0] sum; assign sum = a + b;`, cả `a` và `b` được mở rộng thành 9 bit trước khi cộng nên `sum[8]` thu được bit nhớ *Carry* chính xác. Ngược lại, nếu viết `assign sum = (a + b) >> 1;` trong khi `sum` chỉ 8 bit còn `(a + b)` cần 9 bit để giữ tràn, thì vì biểu thức `a + b` đứng trong ngữ cảnh rộng 8 bit nên bit tràn bị cắt mất trước khi dịch phải!
3. **Quy tắc Lan truyền Dấu (*Signedness Propagation*):** Trong một biểu thức có nhiều toán hạng, kết quả chỉ mang dấu (`signed`) khi **tất cả mọi toán hạng tham gia đều là `signed`**. Chỉ cần một toán hạng là `unsigned` (kể cả hằng số dạng `4'd5` không có chữ `s`), toàn bộ biểu thức bị ép về **không dấu (`unsigned`)**, dẫn tới mở rộng chèn số `0` (*Zero-extension*) thay vì chèn bit dấu (*Sign-extension*). Cần viết tường minh `4'sd5` hoặc bọc `$signed(x)` khi làm việc với phần tử không dấu xen kẽ có dấu.

---

## A.3. Bảng Hệ thống Tác vụ & Hàm Hệ thống (*System Tasks & Functions*)

Toàn bộ các lệnh bắt đầu bằng ký hiệu `$` chủ yếu dùng cho **mô phỏng, kiểm thử và đọc dữ liệu**, ngoại trừ hai hàm chuyển đổi định dạng `$signed()`, `$unsigned()` và hàm tính logarit cơ số 2 làm tròn lên `$clog2()` (Verilog-2005) có thể dùng để tính tham số tĩnh lúc tổng hợp.

<table align="center">
<thead>
<tr>
<th>Lệnh hệ thống</th>
<th>Nhóm</th>
<th>Tổng hợp</th>
<th>Chức năng &amp; Khác biệt quan trọng</th>
</tr>
</thead>
<tbody>
<tr>
<td><code>$display</code>, <code>$write</code></td>
<td>Hiển thị màn hình</td>
<td>Không</td>
<td align="justify">In tức thời tại vùng <em>Active</em> của hàng đợi sự kiện (<code>$display</code> tự xuống dòng, <code>$write</code> không xuống dòng). Các mã định dạng: <code>%b</code>, <code>%d</code>, <code>%h</code>, <code>%o</code>, <code>%s</code>, <code>%t</code>, <code>%0d</code> (bỏ khoảng trắng thừa).</td>
</tr>
<tr>
<td><code>$strobe</code></td>
<td>Hiển thị màn hình</td>
<td>Không</td>
<td align="justify">Hoãn việc in tới cuối bước thời gian hiện tại (vùng <em>Postponed/Monitor</em>), sau khi toàn bộ phép gán <code>&lt;=</code> đã cập nhật xong.</td>
</tr>
<tr>
<td><code>$monitor</code></td>
<td>Hiển thị màn hình</td>
<td>Không</td>
<td align="justify">Tự động in ở cuối mỗi bước thời gian bất cứ khi nào một biến trong danh sách tham số thay đổi giá trị (chỉ 1 lệnh có hiệu lực tại một thời điểm).</td>
</tr>
<tr>
<td><code>$time</code>, <code>$stime</code>, <code>$realtime</code></td>
<td>Thời gian</td>
<td>Không</td>
<td align="justify">Trả về thời gian mô phỏng hiện tại theo đơn vị <code>`timescale</code> (64-bit nguyên, 32-bit nguyên, hoặc số thực chấm động).</td>
</tr>
<tr>
<td><code>$finish</code>, <code>$stop</code></td>
<td>Điều khiển mô phỏng</td>
<td>Không</td>
<td align="justify"><code>$stop</code> tạm dừng mô phỏng vào chế độ tương tác (giữ cửa sổ Wave); <code>$finish</code> kết thúc hoàn toàn phiên mô phỏng.</td>
</tr>
<tr>
<td><code>$fopen</code>, <code>$fclose</code>, <code>$fdisplay</code>, <code>$fwrite</code>, <code>$fscanf</code>, <code>$fgets</code>, <code>$feof</code></td>
<td>Đọc / Ghi tệp (File I/O)</td>
<td>Không</td>
<td align="justify">Mở, ghi báo cáo kiểm chứng và đọc vector kiểm thử tự động từ tệp văn bản (chi tiết ở Chương 8).</td>
</tr>
<tr>
<td><code>$readmemh</code>, <code>$readmemb</code></td>
<td>Nạp bộ nhớ</td>
<td>Có điều kiện*</td>
<td align="justify">Nạp dữ liệu hệ 16 hoặc hệ 2 từ tệp ngoài vào mảng bộ nhớ <code>reg</code> (dùng cho mô phỏng ROM/RAM và khởi tạo bộ nhớ FPGA trong khối <code>initial</code>).</td>
</tr>
<tr>
<td><code>$random</code></td>
<td>Ngẫu nhiên</td>
<td>Không</td>
<td align="justify">Sinh số giả ngẫu nhiên có dấu 32-bit (nên truyền hạt giống cố định để tái lập lỗi: <code>$random(seed)</code>).</td>
</tr>
<tr>
<td><code>$dumpfile</code>, <code>$dumpvars</code>, <code>$dumpall</code>, <code>$dumpoff</code>, <code>$dumpon</code></td>
<td>Xuất sóng VCD</td>
<td>Không</td>
<td align="justify">Ghi dạng sóng ra tệp chuẩn <strong>VCD</strong> (<em>Value Change Dump</em>) để xem bằng các công cụ ngoại tuyến.</td>
</tr>
<tr>
<td><code>$signed(x)</code>, <code>$unsigned(x)</code></td>
<td>Ép kiểu dấu</td>
<td><strong>Có</strong></td>
<td align="justify">Chuyển đổi cách hiểu bit giữa có dấu bù 2 và không dấu mà không làm thay đổi chuỗi bit vật lý bên trong.</td>
</tr>
<tr>
<td><code>$clog2(N)</code></td>
<td>Toán học (2005)</td>
<td><strong>Có (tĩnh)</strong></td>
<td align="justify">Trả về giá trị nguyên làm tròn lên của log2(N); chuẩn hóa tính độ rộng bus địa chỉ từ chiều sâu bộ nhớ lúc biên dịch.</td>
</tr>
</tbody>
</table>
<p align="center"><em>Bảng A.6: Các tác vụ và hàm hệ thống thường dùng trong Verilog-2001/2005.</em></p>

---

## A.4. Bảng Chỉ thị Trình biên dịch (*Compiler Directives*)

Chỉ thị trình biên dịch bắt đầu bằng dấu nháy ngược `` ` `` (*backtick*), được bộ tiền xử lý xử lý tuần tự theo thứ tự đọc file *trước khi* phân tích cú pháp Verilog. Chỉ thị có hiệu lực xuyên suốt các file biên dịch sau đó cho tới khi gặp chỉ thị ghi đè hoặc `` `resetall ``.

<table align="center">
<thead>
<tr>
<th>Chỉ thị</th>
<th>Cú pháp mẫu</th>
<th>Chức năng &amp; Lưu ý quan trọng</th>
</tr>
</thead>
<tbody>
<tr>
<td><code>`timescale</code></td>
<td><code>`timescale 1ns/1ps</code></td>
<td align="justify">Định nghĩa đơn vị thời gian (<code>1ns</code>) cho trễ <code>#</code> và độ phân giải làm tròn mô phỏng (<code>1ps</code>). Mọi module trong một hệ thống cần thống nhất độ phân giải.</td>
</tr>
<tr>
<td><code>`define</code>, <code>`undef</code></td>
<td><code>`define WIDTH 8</code></td>
<td align="justify">Khai báo và hủy macro văn bản toàn cục (gọi lại bằng <code>`WIDTH</code>). Trong RTL hiện đại, ưu tiên dùng <code>parameter</code> / <code>localparam</code> thay cho macro để tránh rò rỉ phạm vi toàn cục.</td>
</tr>
<tr>
<td><code>`ifdef</code>, <code>`ifndef</code>, <code>`else</code>, <code>`elsif</code>, <code>`endif</code></td>
<td><code>`ifdef SIM ... `endif</code></td>
<td align="justify">Biên dịch có điều kiện; thường dùng tách mã mô phỏng với mã tổng hợp, hoặc viết <em>Include Guard</em> chống nạp trùng tệp tiêu đề.</td>
</tr>
<tr>
<td><code>`include</code></td>
<td><code>`include "defs.vh"</code></td>
<td align="justify">Chèn nguyên văn nội dung tệp văn bản (thường chứa định nghĩa macro) vào vị trí đặt chỉ thị.</td>
</tr>
<tr>
<td><code>`default_nettype</code></td>
<td><code>`default_nettype none</code></td>
<td align="justify">Quan trọng để chống dây ngầm định: buộc trình biên dịch báo lỗi ngay nếu một tín hiệu chưa khai báo tường minh thay vì tự tạo dây <code>wire</code> 1-bit. Nên khôi phục bằng <code>`default_nettype wire</code> ở cuối tệp.</td>
</tr>
<tr>
<td><code>`resetall</code></td>
<td><code>`resetall</code></td>
<td align="justify">Đưa toàn bộ chỉ thị biên dịch đang có hiệu lực về trạng thái mặc định ban đầu.</td>
</tr>
<tr>
<td><code>`celldefine</code>, <code>`endcelldefine</code></td>
<td><code>`celldefine ... `endcelldefine</code></td>
<td align="justify">Đánh dấu các module nằm giữa là cell thư viện chuẩn phục vụ phân tích trễ PLI/SDF.</td>
</tr>
<tr>
<td><code>`unconnected_drive</code>, <code>`nounconnected_drive</code></td>
<td><code>`unconnected_drive pull1</code></td>
<td align="justify">Gán mức kéo mặc định (<code>pull0</code> hoặc <code>pull1</code>) cho các chân <code>input</code> bỏ trống của module nằm trong cặp chỉ thị này.</td>
</tr>
</tbody>
</table>
<p align="center"><em>Bảng A.7: Các chỉ thị trình biên dịch (Compiler Directives) chuẩn IEEE 1364-2001/2005.</em></p>

---

## A.5. Bảng Thang 4 Trạng thái Giá trị Logic (*Four-Value Logic System*)

Mọi phần tử lưu trữ hoặc đường dây cơ bản trong mô phỏng Verilog đều mang một trong bốn giá trị logic sau:

<table align="center">
<thead>
<tr>
<th>Giá trị</th>
<th>Ý nghĩa vật lý / logic</th>
<th>Nguyên nhân phát sinh thường gặp khi mô phỏng</th>
</tr>
</thead>
<tbody>
<tr>
<td><code>0</code></td>
<td>Mức logic thấp (<em>Low / False</em>)</td>
<td align="justify">Nối đất <code>Gnd</code>, kết quả phép logic sai hoặc được reset về 0.</td>
</tr>
<tr>
<td><code>1</code></td>
<td>Mức logic cao (<em>High / True</em>)</td>
<td align="justify">Nối nguồn <code>Vdd</code>, kết quả phép logic đúng hoặc được đặt lên 1.</td>
</tr>
<tr>
<td><code>x</code> (hoặc <code>X</code>)</td>
<td>Không xác định (<em>Unknown</em>)</td>
<td align="justify">Thanh ghi <code>reg</code> chưa reset ở đầu mô phỏng; hai nguồn cùng độ mạnh lái trái dấu lên một dây; vi phạm thời gian <em>Setup</em>/<em>Hold</em>; vượt quá phạm vi mảng.</td>
</tr>
<tr>
<td><code>z</code> (hoặc <code>Z</code>)</td>
<td>Trở kháng cao (<em>High Impedance</em>)</td>
<td align="justify">Dây <code>wire</code> không có nguồn lái nào kết nối; ngõ ra bộ đệm 3 trạng thái khi chân cho phép đang tắt.</td>
</tr>
</tbody>
</table>
<p align="center"><em>Bảng A.8: Bốn trạng thái giá trị logic cơ bản trong mô phỏng Verilog.</em></p>
