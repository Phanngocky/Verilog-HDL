# CHƯƠNG 5. MÔ HÌNH HÓA HÀNH VI CƠ BẢN: KHỐI THỦ TỤC, RẼ NHÁNH & VÒNG LẶP

## Mục tiêu chương
Sau khi hoàn thành chương này, người học có thể đạt được các chuẩn đầu ra:
- Giải thích và vận dụng bản chất của **Mô hình hóa Hành vi (*Behavioral Modeling*)**; phân biệt rõ sự khác nhau giữa khối thủ tục chạy một lần **`initial`** và khối lặp liên tục **`always`**.
- Áp dụng thành công quy tắc sử dụng **`always @(*)`** cho mạch tổ hợp, quy ước sử dụng phép gán chặn (**Blocking `=`**), và hiểu rõ cơ chế phòng ngừa phát sinh chốt (**Latch**) ngoài ý muốn.
- Phân biệt cơ chế điều phối thời gian giữa khối tuần tự **`begin ... end`** (cộng dồn thời gian) và khối song song **`fork ... join`** (rào đồng bộ); áp dụng khối đặt tên (**Named Block**) với lệnh ngắt **`disable`** để chống treo Testbench.
- Giải thích và vận dụng cấu trúc rẽ nhánh **`if - else if - else`** (tổng hợp thành chuỗi bộ dồn kênh ưu tiên **Priority MUX**), **`case`** với nhãn loại trừ lẫn nhau (tổng hợp thành **Parallel MUX** cân bằng trễ), và **`casez`** cho bảng mã ưu tiên; hiểu chính xác hành vi của `casez` và `casex` với các giá trị `x` và `z`.
- Phân định ranh giới giữa vòng lặp **`for`** trải phẳng phần cứng tĩnh (**Loop Unrolling**) trong thiết kế RTL và các vòng lặp điều khiển thời gian mô phỏng (**`repeat`**, **`while`**, **`forever`**) trong Testbench.
- Ứng dụng thuật toán **Double Dabble (Shift-and-Add-3)** chuyển đổi nhị phân sang BCD không dùng toán tử chia `/`, đánh giá đánh đổi diện tích–độ trễ và nâng cấp hệ thống **MCU ALU** hiển thị trên 3 LED 7 đoạn.


> **Thời lượng dự kiến:** **4 giờ lên lớp / 8 giờ tự học** *(trong khung 40 giờ lý thuyết toàn học phần; Mục 5.3 `fork...join` / `disable` / `force` tổ chức theo hình thức tự học / micro-lab)*.
---

## 5.1. Bản chất Mô hình hóa Hành vi & Khối khởi tạo một lần (`initial`)

> **Mục tiêu mục 5.1:** Hiểu rõ bản chất cấp độ trừu tượng Behavioral; giải thích và vận dụng cú pháp, đặc tính và phạm vi áp dụng chuyên biệt của khối `initial` trong môi trường kiểm chứng.

Ở Chương 4, mô hình luồng dữ liệu (**Dataflow**) với phép gán `assign` đòi hỏi mọi quan hệ logic phải được nén gọn trong một biểu thức Boole. Khi mạch số có nhiều tầng điều kiện phức tạp, bảng giải mã nhiều ngõ vào hoặc cần thực hiện thuật toán lặp đi lặp lại, cách viết `assign` trở nên cồng kềnh. **Mô hình hóa Hành vi (*Behavioral Modeling*)** khắc phục giới hạn này bằng cách cho phép diễn đạt thuật toán xử lý dữ liệu thông qua các khối lệnh thủ tục (**Procedural Blocks**) tương tự như phong cách lập trình phần mềm.

Tuy nhiên, khác với phần mềm chạy trên CPU tuần tự, các khối thủ tục trong Verilog **hoạt động song song với nhau** ở mức toàn cục module, còn các câu lệnh bên trong từng khối mới được điều phối theo cấu trúc tuần tự hoặc song song cục bộ.

### 5.1.1. Cú pháp và Hoạt động của Khối `initial`
Khối **`initial`** định nghĩa một dãy các câu lệnh bắt đầu thực thi tại thời điểm mô phỏng $t = 0\text{ ns}$, chạy **đúng một lần duy nhất** rồi kết thúc vĩnh viễn:

```verilog
// Dạng khối nhiều câu lệnh (phổ biến nhất)
initial begin
    <cau_lenh_1>;
    <cau_lenh_2>;
    ...
end
```

Các đặc tính quan trọng của khối `initial`:
- Nếu một module chứa nhiều khối `initial`, tất cả đều được trình mô phỏng kích hoạt **đồng thời** tại $t = 0$ và chạy độc lập với nhau.
- Không được đặt khối `initial` lồng vào bên trong một khối thủ tục khác.
- Mọi biến nhận giá trị gán ở vế trái bên trong khối `initial` **bắt buộc phải là biến kiểu thủ tục (`reg`, `integer`, `time`)**, không nên là kiểu đường dây `wire`.

<p align="center"><img src="assets/ch05/fig05_01_initial_vs_always.png" alt="So sánh cơ chế thực thi giữa khối initial chạy một lần và khối always lặp theo sự kiện" width="760"/></p>
<p align="center"><em>Hình 5.1: So sánh dòng thực thi của khối <code>initial</code> (chỉ mô phỏng) và khối <code>always</code> (tổng hợp mạch tổ hợp và tuần tự).</em></p>

### 5.1.2. Giới hạn Tổng hợp của Khối `initial`
Trong công nghiệp vi mạch:
- Khối `initial` **không thể tổng hợp thành phần cứng trên chip ASIC**. Trên silicon thật, các Flip-Flop khi được cấp điện sẽ rơi vào trạng thái ngẫu nhiên phụ thuộc vào cấu trúc vật lý của bán dẫn, không có cơ chế nào để dòng lệnh `initial` nạp giá trị ban đầu nếu không có mạch Reset vật lý.
- Trên hầu hết dòng FPGA hiện đại, khối `initial` (hoặc khởi tạo trực tiếp tại dòng khai báo `reg`) được công cụ hỗ trợ để nạp giá trị khởi tạo ban đầu từ tệp Bitstream lúc cấu hình chip cho **cả các Flip-Flop lẫn khối nhớ tĩnh (BRAM)**; trái lại, chip ASIC không có cơ chế nạp Bitstream này.
- **Quy tắc chuẩn mực:** Để mã thiết kế RTL khả chuyển giữa FPGA và ASIC, mọi trạng thái xuất phát của hệ thống phải được xác lập thông qua **tín hiệu Reset** (đồng bộ hoặc bất đồng bộ). Khối `initial` được dành riêng cho **Testbench** để khởi tạo vector thử nghiệm, điều khiển chân Reset và gọi lệnh `$finish` kết thúc phiên chạy.

> [!WARNING]
> **Góc Vi Mạch:**
> Không nên dùng khối `initial` trong module RTL để thay thế cho tín hiệu Reset thật. Đoạn mã có `initial` có thể chạy mô phỏng rất đẹp trên ModelSim, nhưng khi chế tạo thành chip ASIC thật, mạch sẽ không thể khởi động về trạng thái mong muốn và dẫn đến lỗi hệ thống nghiêm trọng.

> [!NOTE]
> **Ô Tự Kiểm Tra 5.1:**
> 1. Tại sao một module Testbench có thể chứa nhiều khối `initial` cùng lúc mà không gây lỗi biên dịch?
> 2. Biến nào được phép nằm ở vế trái (LHS) của phép gán bên trong khối `initial`?
> 
> *Đáp án gợi ý:*
> 1. Vì mỗi khối `initial` đại diện cho một luồng tiến trình mô phỏng độc lập; trình mô phỏng khởi chạy song song tất cả các khối `initial` tại thời điểm $t = 0$.
> 2. Các biến kiểu dữ liệu thủ tục như `reg`, `integer`, `time`, `real`; không nên gán lên đường dây `wire`.

---

## 5.2. Khối thủ tục lặp liên tục (`always`) & Danh sách độ nhạy (`Sensitivity List`)

> **Mục tiêu mục 5.2:** Giải thích và vận dụng cơ chế kích hoạt của khối `always`; hiểu rõ quy tắc danh sách độ nhạy tự động `@(*)`; thiết kế mạch tổ hợp chuẩn mực bằng phép gán chặn `=`.

### 5.2.1. Cú pháp và Danh sách Độ nhạy
Khác với `initial`, khối **`always`** là một tiến trình lặp vô hạn xuyên suốt toàn bộ thời gian mô phỏng. Ngay khi thực thi xong câu lệnh cuối cùng, khối tự động quay lại trạng thái chờ sự kiện kích hoạt tiếp theo được khai báo trong **danh sách độ nhạy (*Sensitivity List*)** sau ký hiệu **`@(...)`**:

```verilog
always @(<danh_sach_do_nhay>) begin
    <cac_cau_lenh_thu_tuc>;
end
```

Tùy theo cấu trúc của danh sách độ nhạy, công cụ tổng hợp sẽ suy diễn ra hai loại phần cứng cơ bản:

1. **Khối `always` cho Mạch Tổ hợp (`always @(*)`):**
   - Ký hiệu đại diện **`@(*)`** (hoặc `@*`) trong chuẩn Verilog-2001 chỉ thị trình mô phỏng tự động đưa **tất cả các tín hiệu được đọc trực tiếp** ở vế phải hoặc trong các điều kiện rẽ nhánh vào danh sách kích hoạt. Bất kỳ khi nào một ngõ vào thay đổi, khối lập tức tính toán lại ngõ ra mà không phụ thuộc xung clock.
   - *Lưu ý giới hạn của `@(*)` trong Verilog-2001:* Nếu khối `always @(*)` gọi một `function` hoặc `task` mà bên trong hàm/tác vụ đó đọc trực tiếp tín hiệu toàn cục của module (không truyền qua tham số đầu vào), `@(*)` **sẽ không tự động đưa tín hiệu đó vào danh sách độ nhạy**. Sang **SystemVerilog (Chương 9)**, từ khóa **`always_comb`** khắc phục triệt để hạn chế này.
   - Thay thế cách viết liệt kê thủ công cũ kiểu `always @(a or b or c)` vì rất dễ bỏ sót tín hiệu gây sai lệch giữa mô phỏng và phần cứng thật.
   - Trong khối tổ hợp `always @(*)`, **bắt buộc sử dụng phép gán chặn (*Blocking Assignment* `=`)**.

2. **Khối `always` cho Mạch Tuần tự (`always @(posedge clk ...)`):**
   - Danh sách độ nhạy chứa các từ khóa cạnh xung như cạnh lên **`posedge`** hoặc cạnh xuống **`negedge`** của xung clock. Công cụ tổng hợp sẽ suy diễn ra các phần tử nhớ nhị phân **Flip-Flop** (nội dung này sẽ được khảo sát sâu ở Chương 6).

### 5.2.2. Nguy cơ Treo Trình Mô phỏng (Zero-delay Loop)
Nếu viết một khối `always` mà **không có danh sách độ nhạy `@(...)` và cũng không chứa lệnh trễ thời gian `#delay`** (ví dụ: `always a = ~a;`), trình mô phỏng sẽ rơi vào vòng lặp vô tận tại đúng thời điểm hiện tại, khiến phần mềm ModelSim bị treo cứng.

Cú pháp `always #5 clk = ~clk;` chỉ hợp lệ trong **Testbench** để tạo dao động xung clock vì có chỉ thị `#5` giúp thời gian mô phỏng tịnh tiến.

<p align="center"><img src="assets/ch05/fig05_02_always_comb_circuit.png" alt="Sơ đồ cổng logic tương ứng với mạch tổ hợp comb_always_gate" width="420"/></p>
<p align="center"><em>Hình 5.2: Cổng logic tổ hợp được suy ra từ khối <code>always @(*)</code> trong module <code>comb_always_gate</code>.</em></p>

Đoạn mã mẫu mạch tổ hợp $o_e = \overline{(i_a \cdot i_b) + (i_c \oplus i_d)}$ chuẩn mực trong tệp `ex01_proc_blocks_and_fork.v`:

```verilog
module comb_always_gate (
    input  wire i_a, i_b, i_c, i_d,
    output reg  o_e
);
    // Mach to hop dung always @(*) va phep gan blocking (=)
    always @(*) begin
        o_e = ~((i_a & i_b) | (i_c ^ i_d));
    end
endmodule
```

<table align="center">
  <thead>
    <tr>
      <th align="center">Tiêu chí so sánh</th>
      <th align="center">Phép gán <code>assign</code></th>
      <th align="center">Khối <code>initial</code></th>
      <th align="center">Khối <code>always</code></th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td align="center"><strong>Kiểu biến vế trái (LHS)</strong></td>
      <td align="center"><code>wire</code></td>
      <td align="center"><code>reg</code>, <code>integer</code>, <code>time</code></td>
      <td align="center"><code>reg</code>, <code>integer</code></td>
    </tr>
    <tr>
      <td align="center"><strong>Tần suất hoạt động</strong></td>
      <td align="justify">Liên tục theo sự kiện phần cứng.</td>
      <td align="justify">Đúng 1 lần từ <code>t = 0</code>.</td>
      <td align="justify">Lặp vô hạn mỗi khi kích hoạt độ nhạy.</td>
    </tr>
    <tr>
      <td align="center"><strong>Khả năng tổng hợp RTL</strong></td>
      <td align="center">Có (chỉ mạch tổ hợp)</td>
      <td align="center">Không (chỉ dùng Testbench)</td>
      <td align="justify">Có (cả mạch tổ hợp lẫn mạch tuần tự).</td>
    </tr>
  </tbody>
</table>

<p align="center"><em>Bảng 5.1: Đối chiếu giữa phép gán liên tục <code>assign</code> và hai khối thủ tục <code>initial</code>, <code>always</code>.</em></p>

> [!WARNING]
> **Góc Vi Mạch:**
> Khai báo `output reg o_e` ở ngõ ra của module mạch tổ hợp hoàn toàn **không đồng nghĩa với việc tạo ra thanh ghi phần cứng**. Từ khóa `reg` ở đây chỉ là đòi hỏi cú pháp của Verilog đối với biến nhận giá trị trong khối `always`. Miễn là biểu thức nằm trong `always @(*)` và được gán đầy đủ trên mọi nhánh, mạch tổng hợp ra luôn là cổng tổ hợp thuần túy.

> [!NOTE]
> **Ô Tự Kiểm Tra 5.2:**
> 1. Tại sao chuẩn Verilog-2001 khuyến nghị dùng `always @(*)` thay vì liệt kê tay danh sách tín hiệu như `always @(a or b)` trong mạch tổ hợp?
> 2. Phép gán chặn (Blocking `=`) hay không chặn (Non-blocking `<=`) là chuẩn mực bắt buộc khi mô tả mạch tổ hợp trong khối `always @(*)`?
> 
> *Đáp án gợi ý:*
> 1. Vì ký hiệu `@(*)` tự động đưa các tín hiệu được đọc trực tiếp trong khối vào danh sách độ nhạy nên giảm đáng kể nguy cơ thiếu tín hiệu gây sai lệch mô phỏng–tổng hợp; tuy nhiên cần lưu ý `@(*)` không bao quát tín hiệu chỉ đọc gián tiếp bên trong `function`/`task` (khắc phục bởi `always_comb` trong SystemVerilog).
> 2. Phép gán chặn (Blocking `=`) là quy tắc bắt buộc để đảm bảo các bước tính toán trung gian cập nhật tức thời theo đúng bản chất lan truyền điện thế của mạch tổ hợp.

---

## 5.3. Khối lệnh Tuần tự (`begin...end`), Song song (`fork...join`) & Điều phối Mô phỏng *(Tự học / Micro-lab)*

> **Mục tiêu mục 5.3:** Phân biệt cơ chế tích lũy thời gian của `begin...end` và `fork...join`; nắm bước đầu kỹ thuật dùng Named Block và `disable` (Watchdog) cùng lệnh `force/release` phục vụ kiểm chứng Testbench *(cấu trúc kiểm chứng tổng thể sẽ được gom chuyên sâu vào Chương 8)*.

### 5.3.1. Khối Tuần tự (`begin ... end`) vs Khối Song song (`fork ... join`)
Khi nhóm nhiều câu lệnh trong môi trường mô phỏng:

1. **Khối tuần tự (*Sequential Block* — `begin ... end`):**
   - Các câu lệnh thực thi lần lượt từ trên xuống dưới.
   - Mỗi độ trễ `#delay` được **tính cộng dồn** từ thời điểm câu lệnh ngay trước nó hoàn tất.

2. **Khối song song (*Parallel Block* — `fork ... join`):**
   - Mọi câu lệnh hoặc khối con bên trong `fork ... join` đều được **kích hoạt đồng thời** tại mốc thời gian luồng đi vào `fork`.
   - Độ trễ của mỗi nhánh được tính độc lập từ mốc bắt đầu vào `fork`.
   - Từ khóa `join` hoạt động như một rào cản đồng bộ: **luồng điều khiển chỉ đi tiếp câu lệnh sau `join` khi nhánh chậm nhất hoàn thành**.
   - *Khối `fork ... join` chỉ dùng cho Testbench, không tổng hợp được sang RTL.*

```verilog
// Tại mốc thời gian t_start = 19 ns:
begin : seq_blk
    #10 r_data_seq = 32'h0000_00FE; // Cập nhật tại 19 + 10 = 29 ns
    #20 r_data_seq = 32'h0000_0011; // Cập nhật tại 29 + 20 = 49 ns (cộng dồn)
end

// Tại mốc t_start = 49 ns:
fork : par_blk
    #20 r_data_par = 32'h0000_0011; // Cập nhật tại 49 + 20 = 69 ns
    #10 r_data_par = 32'h0000_00AA; // Cập nhật tại 49 + 10 = 59 ns (chạy trước)
join // Thoát khối tại max(59, 69) = 69 ns
```

### 5.3.2. Khối Đặt tên (Named Block) & Lệnh ngắt `disable`
Bằng cách thêm nhãn định danh sau `begin` hoặc `fork` (`begin : <ten_khoi>`, `fork : <ten_khoi>`), khối trở thành **khối đặt tên**:
- Cho phép khai báo biến cục bộ nội bộ bên trong khối.
- Cho phép gọi lệnh **`disable <ten_khoi>;`** từ một nhánh khác để **hủy tức thời toàn bộ tiến trình đang chờ trong khối mang tên đó**. Kỹ thuật này là trụ cột để xây dựng bộ giám sát quá thời gian (**Watchdog Timeout**) trong Testbench.

<p align="center"><img src="assets/ch05/fig05_03_begin_end_vs_fork_join.png" alt="Minh họa luồng thời gian của begin..end, fork..join và ngắt disable watchdog_blk" width="760"/></p>
<p align="center"><em>Hình 5.3: So sánh luồng thời gian giữa <code>begin...end</code>, <code>fork...join</code> và cơ chế ngắt watchdog bằng <code>disable</code>.</em></p>

### 5.3.3. Ép tín hiệu Gỡ lỗi trong Testbench (`force / release`)
Trong các tình huống kiểm thử chèn lỗi giả lập (*Fault Injection Debug*):
- **`force` / `release`:** Cho phép Testbench ghi đè cưỡng bức mức logic lên một đường dây `wire` hoặc biến `reg`. Khi gọi `force sig = 1'b0;`, tín hiệu bị khóa cứng tại mức `0`. Khi gọi `release sig;`, hành vi phụ thuộc vào kiểu dữ liệu:
  - Đối với đường dây **`wire`** (như `w_e` trong Ví dụ 5.1): đường dây **lập tức khôi phục** giá trị đang được nguồn lái phần cứng (`assign` hoặc cổng module con) điều khiển.
  - Đối với biến **`reg`**: biến **vẫn giữ nguyên giá trị vừa bị ép** sau khi `release` cho đến khi có một phép gán thủ tục tiếp theo cập nhật lại nó.

#### Ví dụ 5.1: Kiểm chứng khối thủ tục always @(*), ép tín hiệu force/release và điều phối luồng fork...join với disable
Toàn bộ các kỹ thuật trên được kiểm chứng trong `ex01_proc_blocks_and_fork.v` và `tb_ex01_proc_blocks_and_fork.v` trên ModelSim:

```text
=== KIEM CHUNG VI DU 5.1: KHOI THU TUC, FORK..JOIN & DISABLE ===
[1] Kiem chung comb_always_gate: 16/16 to hop (err=0)
[2] Tai t= 18 ns | Sau force w_e=0 -> w_e=0
    Tai t= 19 ns | Sau release w_e -> w_e=1 (khoi phuc tuc thi logic)
[3] Bat dau begin..end tai t= 19 ns -> seq_blk buoc 2 xong tai t= 49 ns
[4] Bat dau fork..join tai t= 49 ns -> thoat par_blk tai t= 69 ns
[5] timer_guard ngat watchdog_blk thanh cong tai t= 84 ns
KET LUAN: Vi du 5.1 PASS (0 loi).
```

> [!WARNING]
> **Góc Vi Mạch:**
> Khối `fork ... join` và các lệnh `force/release` là công cụ độc quyền của môi trường mô phỏng kiểm chứng. Không nên đưa các cấu trúc này vào module thiết kế RTL vì công cụ tổng hợp phần cứng không thể ánh xạ chúng thành mạch điện thật.

> [!NOTE]
> **Ô Tự Kiểm Tra 5.3:**
> 1. Điểm khác biệt cơ bản nhất về cách tính thời gian giữa khối `begin ... end` và khối `fork ... join` là gì?
> 2. Lệnh `disable <ten_khoi>;` thường được ứng dụng để giải quyết bài toán gì trong môi trường Testbench?
> 
> *Đáp án gợi ý:*
> 1. Trong `begin ... end`, các độ trễ `#delay` được tính cộng dồn nối tiếp nhau; trong `fork ... join`, các độ trễ được tính song song độc lập từ cùng một mốc thời gian bắt đầu vào `fork`.
> 2. Được ứng dụng để xây dựng cơ chế ngắt thời gian chờ (Watchdog Timeout), dừng tiến trình kiểm thử khi mạch DUT bị treo không phản hồi sau một khoảng thời gian quy định.

---

## 5.4. Câu lệnh Rẽ nhánh có điều kiện (`if`, `if-else`, `if-else if-else`)

> **Mục tiêu mục 5.4:** Giải thích và vận dụng cấu trúc rẽ nhánh `if-else`; hiểu rõ cơ chế ánh xạ phần cứng thành chuỗi MUX ưu tiên; thực hành quy tắc gán đủ mọi nhánh để chống sinh Latch.

### 5.4.1. Cú pháp và Quy tắc Đánh giá Điều kiện 4 Trạng thái
Cấu trúc rẽ nhánh tổng quát:

```verilog
if (<dieu_kien_1>) begin
    <nhom_lenh_1>;
end else if (<dieu_kien_2>) begin
    <nhom_lenh_2>;
end else begin
    <nhom_lenh_mac_dinh>;
end
```

Quy tắc đánh giá biểu thức `<dieu_kien>` theo hệ 4 giá trị logic:
- Nếu biểu thức cho kết quả xác định **khác 0** (mức `1`): nhánh tương ứng **được thực thi**, các nhánh phía sau bị bỏ qua.
- Nếu biểu thức bằng **`0`**, **`x`** hoặc **`z`**: nhánh đó **bị bỏ qua**, luồng điều khiển chuyển tiếp xuống nhánh `else if` hoặc `else` kế tiếp.

### 5.4.2. Ánh xạ Phần cứng: Chuỗi Bộ dồn kênh Ưu tiên (Priority MUX)
Vì các điều kiện được kiểm tra theo thứ bậc từ trên xuống dưới, công cụ tổng hợp dịch cấu trúc `if - else if - else` thành một **chuỗi bộ dồn kênh MUX mắc nối tầng (*Priority Multiplexer Chain*)**:
- Điều kiện nằm **trên cùng** nối vào tầng MUX gần ngõ ra nhất: có **độ ưu tiên cao nhất** và **độ trễ lan truyền ngắn nhất**.
- Các điều kiện ở tầng dưới lần lượt xếp nối tiếp về phía sau: **độ trễ lan truyền tăng dần** theo số lượng nhánh `else if`.

<p align="center"><img src="assets/ch05/fig05_04_if_priority_vs_case_parallel.png" alt="Đối chiếu ánh xạ phần cứng chuỗi MUX ưu tiên của if-else-if và MUX song song của case" width="760"/></p>
<p align="center"><em>Hình 5.4: Ánh xạ phần cứng: <code>if-else</code> tạo chuỗi MUX ưu tiên nối tầng, còn <code>case</code> tạo MUX song song cân bằng trễ.</em></p>

### 5.4.3. Nguyên tắc Thiết kế Bắt buộc: Phòng tránh Sinh Latch Ngoài Ý muốn
Trong mạch tổ hợp (`always @(*)`), nếu một biến `reg` không được gán giá trị ở mọi trường hợp ngõ vào có thể xảy ra, công cụ tổng hợp buộc phải tạo ra một **Latch (chốt mức)** để lưu giữ giá trị cũ của biến đó. Latch không đồng bộ là nguyên nhân hàng đầu gây lỗi định thời và xung nhọn trong vi mạch số.

**Biện pháp phòng ngừa chuẩn mực:** Luôn gán giá trị mặc định cho toàn bộ các ngõ ra ở ngay đầu khối `always @(*)` trước khi thực hiện các phép rẽ nhánh:

```verilog
always @(*) begin
    o_code  = 2'b00; // Gia tri mac dinh an toan -> triet tieu Latch
    o_valid = 1'b1;
    if (i_req[3])
        o_code = 2'd3;
    else if (i_req[2])
        o_code = 2'd2;
    else if (i_req[1])
        o_code = 2'd1;
    else if (i_req[0])
        o_code = 2'd0;
    else
        o_valid = 1'b0;
end
```

> [!WARNING]
> **Góc Vi Mạch:**
> Một khối `if` thiếu nhánh `else` trong khối `always @(*)` của mạch tổ hợp **nếu biến ngõ ra không được gán giá trị mặc định từ đầu khối** chắc chắn sẽ sinh ra Latch. Hãy luôn gán mặc định ở đầu khối và kiểm tra báo cáo tổng hợp (*Synthesis Report*) để bảo đảm số lượng Latch sinh ra luôn bằng 0.

> [!NOTE]
> **Ô Tự Kiểm Tra 5.4:**
> 1. Tại sao cấu trúc `if - else if - else` dài hàng chục nhánh có thể gây bất lợi cho đường găng định thời (Critical Path) của mạch?
> 2. Cách viết nào giúp tránh phát sinh Latch ngoài ý muốn khi dùng khối rẽ nhánh trong mạch tổ hợp?
> 
> *Đáp án gợi ý:*
> 1. Vì công cụ tổng hợp dịch thành chuỗi MUX nối tầng; các nhánh ở cuối chuỗi phải truyền qua nhiều tầng MUX liên tiếp, làm tăng tổng thời gian trễ lan truyền logic.
> 2. Gán giá trị mặc định cho mọi biến ngõ ra ở ngay đầu khối `always @(*)`, hoặc đảm bảo tất cả các nhánh điều kiện đều có nhánh `else` kết thúc vét cạn mọi trường hợp.

---

## 5.5. Câu lệnh Đa nhánh (`case`, `casez`, `casex`) & Bộ dồn kênh song song

> **Mục tiêu mục 5.5:** Áp dụng thành công cú pháp `case`; hiểu rõ cấu trúc MUX song song; phân biệt cơ chế so sánh Don't-Care giữa `casez` an toàn và `casex` tiềm ẩn rủi ro.

### 5.5.1. Cú pháp `case` và Bộ dồn kênh Song song (Parallel MUX)
Khi cần so sánh một biểu thức điều khiển duy nhất với nhiều giá trị hằng số ngang hàng, cấu trúc `case` mang lại mã nguồn trực quan và tối ưu hơn:

```verilog
case (<bieu_thuc_dieu_khien>)
    <gia_tri_1>: <cau_lenh_1>;
    <gia_tri_2>, <gia_tri_3>: begin
        <nhom_lenh>;
    end
    default: <cau_lenh_mac_dinh>;
endcase
```

Khác với chuỗi MUX nối tầng của `if-else`, khi các giá trị nhánh của `case` mang tính loại trừ lẫn nhau, công cụ tổng hợp ánh xạ cấu trúc này thành một **bộ dồn kênh song song (*Parallel Multiplexer*)**, giúp độ trễ lan truyền từ mọi kênh tới ngõ ra là hoàn toàn cân bằng nhau.

<table align="center">
  <thead>
    <tr>
      <th align="center">Tiêu chí so sánh</th>
      <th align="center">Cấu trúc <code>if - else if - else</code></th>
      <th align="center">Cấu trúc <code>case ... endcase</code></th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td align="left"><strong>Bản chất điều kiện</strong></td>
      <td align="justify">Kiểm tra nhiều biểu thức logic độc lập, phức hợp trên từng nhánh.</td>
      <td align="justify">So sánh một biểu thức duy nhất với tập hợp các hằng số mẫu.</td>
    </tr>
    <tr>
      <td align="left"><strong>Phần cứng suy diễn</strong></td>
      <td align="justify"><strong>Priority MUX</strong> (ngữ nghĩa ưu tiên từ trên xuống). <em>Lưu ý: cấu trúc mạch cụ thể sau tối ưu hóa do công cụ tổng hợp quyết định; khi các điều kiện loại trừ nhau, công cụ có thể sinh mạch tương đương với <code>case</code>.</em></td>
      <td align="justify"><strong>Parallel MUX</strong> (cân bằng trễ) <em>khi các nhãn loại trừ lẫn nhau</em>; nếu dùng <code>casez</code> có nhãn chồng lấn (bộ mã hóa ưu tiên), công cụ vẫn suy diễn ra logic ưu tiên.</td>
    </tr>
    <tr>
      <td align="left"><strong>Trường hợp áp dụng</strong></td>
      <td align="justify">Bộ mã hóa ưu tiên, điều kiện có thứ bậc, kiểm tra cờ trạng thái.</td>
      <td align="justify">Bộ giải mã lệnh (Opcode), bộ chọn kênh bus lớn, giải mã LED 7 đoạn.</td>
    </tr>
  </tbody>
</table>

<p align="center"><em>Bảng 5.2: Hướng dẫn lựa chọn giữa cấu trúc <code>if-else</code> và <code>case</code> trong thiết kế RTL.</em></p>

### 5.5.2. So sánh Don't-Care: Hành vi chính xác của `casez` và Lý do cấm `casex`
Trong các bộ mã hóa ưu tiên hoặc bộ giải mã địa chỉ, thường muốn bỏ qua (*Don't-Care*) một số bit trọng số thấp bằng ký tự `?`:
- **`casez`:** Coi ký tự **`?`** và giá trị **`z`** (ở cả nhãn nhánh lẫn **tín hiệu ngõ vào**) là bit không quan tâm (*Don't-Care*). Đối với giá trị **`x`** ở ngõ vào:
  - Nếu bit `x` nằm tại vị trí mà nhãn so sánh cứng với `0` hoặc `1` (ví dụ `i_req = 8'bx000_0000` so với `8'b1???_????`, `8'b01??_????`...), không nhánh nào khớp và mạch rơi về nhánh `default` (`o_valid = 0`).
  - Nếu bit `x` chỉ nằm tại vị trí dấu `?` (ví dụ `i_req = 8'b1xxx_xxxx`), nhánh `8'b1???_????` **vẫn khớp bình thường** (`o_code = 7, o_valid = 1`) vì dấu `?` bỏ qua các bit đó.
  - *Cảnh báo về `z`:* Vì `casez` cũng coi giá trị **`z`** trong tín hiệu ngõ vào là *Don't-Care* (ví dụ `i_req = 8'bz000_0000` sẽ khớp ngay `8'b1???_????`), nên `casez` **không an toàn với tín hiệu có thể mang trạng thái trở kháng cao `z`**; chỉ dùng `casez` cho các bus lõi chip không sử dụng tristate.
- **`casex`:** Coi cả **`x`**, **`z`**, và **`?`** là *Don't-Care* trên cả nhãn nhánh lẫn tín hiệu ngõ vào.

> [!WARNING]
> **Góc Vi Mạch:**
> **Không nên sử dụng `casex` trong thiết kế RTL.** Vì `casex` coi giá trị bất định `x` ở đầu vào là *Don't-Care* (ví dụ `8'bx000_0000` do chưa reset hoặc xung đột nguồn lái sẽ khớp ngay nhánh `8'b1???_????`), nhánh khớp có thể **che mất giá trị chưa xác định trong mô phỏng và dẫn tới kết quả khác với tổng hợp**. Nên dùng **`casez`** kèm ký tự **`?`** khi cần *Don't-Care*, đồng thời bảo đảm ngõ vào không thả nổi `z`.

<p align="center"><img src="assets/ch05/fig05_05_casez_vs_casex.png" alt="So sánh cơ chế đối sánh bit don't-care giữa casez và casex khi gặp X" width="760"/></p>
<p align="center"><em>Hình 5.5: So sánh đối sánh bit Don't-Care: <code>casez</code> không bỏ qua bit <code>x</code> ở vị trí so sánh <code>0/1</code>, trong khi <code>casex</code> bỏ qua mọi bit <code>x</code> gây rủi ro che giấu lỗi.</em></p>

#### Ví dụ 5.2: Đối chiếu bộ chọn kênh MUX 4:1 và Bộ mã hóa ưu tiên 8-sang-3 với `casez`
Trong tệp `ex02_branching_if_casez.v`, bộ mã hóa ưu tiên 8-sang-3 `penc8to3_casez` (lưu ý: các nhãn có dấu `?` chồng lấn nhau nên phần cứng tổng hợp là **logic ưu tiên**, không phải Parallel MUX):

```verilog
always @(*) begin
    o_valid = 1'b1;
    casez (i_req)
        8'b1???_????: o_code = 3'd7;
        8'b01??_????: o_code = 3'd6;
        8'b001?_????: o_code = 3'd5;
        8'b0001_????: o_code = 3'd4;
        8'b0000_1???: o_code = 3'd3;
        8'b0000_01??: o_code = 3'd2;
        8'b0000_001?: o_code = 3'd1;
        8'b0000_0001: o_code = 3'd0;
        default: begin
            o_code  = 3'd0;
            o_valid = 1'b0;
        end
    endcase
end
```

Kết quả mô phỏng trên ModelSim bằng `tb_ex02_branching_if_casez.v` quét đủ 256 tổ hợp và kiểm chứng rõ cả 3 tình huống với `x` và `z` (`[4a]`, `[4b]`, `[4c]`):

```text
=== KIEM CHUNG VI DU 5.2: IF-ELSE-IF, CASE & CASEZ ===
[1] Doi chieu mux4to1_if vs mux4to1_case: 64/64 PASS (err=0)
[2] Kiem chung penc4to2_if: 16/16 PASS (err=0)
    Mau PENC8: i_req=00000000 -> o_code=0, o_valid=0
    Mau PENC8: i_req=00001011 -> o_code=3, o_valid=1
    Mau PENC8: i_req=10100101 -> o_code=7, o_valid=1
[3] Kiem chung penc8to3_casez: 256/256 PASS (err=0)
[4a] casez voi X o vi tri 0/1: i_req=x0000000 -> o_code=0, o_valid=0
[4b] casez voi X o vi tri '?':  i_req=1xxxxxxx -> o_code=7, o_valid=1
[4c] casez voi Z o ngo vao:     i_req=z0000000 -> o_code=7, o_valid=1 (Z = don't-care)
KET LUAN: Vi du 5.2 PASS (0 loi).
```

> [!NOTE]
> **Ô Tự Kiểm Tra 5.5:**
> 1. Trong mạch tổ hợp dùng câu lệnh `case`, khi nào nhánh `default` là bắt buộc để tránh sinh Latch?
> 2. Phân tích sự khác nhau giữa `casez` và `casex` khi ngõ vào `i_req` lần lượt bằng `8'bx000_0000`, `8'b1xxx_xxxx` và `8'bz000_0000`.
> 
> *Đáp án gợi ý:*
> 1. Bắt buộc khi các biến ngõ ra **chưa được gán giá trị mặc định ở đầu khối `always @(*)`** và danh sách nhánh chưa vét cạn toàn bộ tổ hợp giá trị ngõ vào. (Kể cả khi đã gán mặc định ở đầu khối, viết thêm `default` tường minh vẫn là thói quen tốt để mã nguồn rõ ràng.)
> 2. Với `8'bx000_0000`, `casez` không khớp nhánh nào và rơi về `default` (`o_valid = 0`), còn `casex` khớp nhầm ngay nhánh đầu (`o_code = 7`); với `8'b1xxx_xxxx`, cả hai đều khớp `8'b1???_????` vì các bit `x` nằm tại vị trí `?`; với `8'bz000_0000`, cả `casez` lẫn `casex` đều coi `z` ở ngõ vào là don't-care nên cùng khớp nhánh đầu (`o_code = 7`).

---

## 5.6. Vòng lặp `for` trong RTL & Cơ chế Khai triển Tĩnh (Loop Unrolling)

> **Mục tiêu mục 5.6:** Hiểu rõ cơ chế trải phẳng phần cứng tĩnh của vòng lặp `for` trong mạch tổ hợp; phân biệt `for` thủ tục với `generate for`; ứng dụng thuật toán Double Dabble.

### 5.6.1. Bản chất Vật lý của Vòng lặp `for` trong RTL
Khác biệt lớn nhất giữa lập trình phần mềm và thiết kế vi mạch nằm ở vòng lặp `for`. Khi đặt vòng lặp `for` bên trong khối tổ hợp `always @(*)` của mã thiết kế RTL, công cụ tổng hợp **không tạo ra bất kỳ bộ đếm thời gian nào**.

Thay vào đó, công cụ thực hiện cơ chế **khai triển tĩnh (*Loop Unrolling*)**: nhân bản và ghép nối tiếp các tầng mạch tổ hợp bằng đúng số lần lặp trong không gian chip!

Vì lý do vật lý này, một vòng lặp `for` muốn tổng hợp được trong RTL **bắt buộc phải có cận lặp là hằng số tĩnh xác định lúc biên dịch** (`parameter` hoặc `localparam`, ví dụ: `k < WIDTH`). Không nên dùng một tín hiệu ngõ vào biến thiên lúc chạy làm điều kiện dừng (như `k < i_n`).

<p align="center"><img src="assets/ch05/fig05_06_for_loop_unrolling.png" alt="Cơ chế Loop Unrolling biến vòng lặp for thành chuỗi mạch tổ hợp" width="760"/></p>
<p align="center"><em>Hình 5.6: Cơ chế trải phẳng vòng lặp <code>for</code> tĩnh trong RTL (Loop Unrolling) thành chuỗi phần cứng tổ hợp liên tiếp.</em></p>

### 5.6.2. Phân biệt `for` Thủ tục và `generate for`
- **`generate for` (Chương 4):** Đặt bên ngoài khối `always`, biến đếm kiểu `genvar`, dùng để **nhân bản các thực thể module con hoặc các đường dây `wire`**.
- **`for` thủ tục (Chương 5):** Đặt bên trong khối `always @(*)`, biến đếm kiểu `integer`, dùng để **lặp lại các phép toán gán trên biến `reg`** trong cùng một chu kỳ tổ hợp.

### 5.6.3. Ứng dụng: Thuật toán Double Dabble (Shift-and-Add-3) và Đánh đổi Kiến trúc
Thuật toán **Double Dabble** chuyển đổi một số nhị phân 8-bit sang 3 chữ số BCD mà không cần dùng toán tử chia `/` hay chia dư `%`, chỉ bằng **8 bước lặp dịch-cộng thuần tổ hợp**:
1. Chuẩn bị thanh ghi nháp 20-bit `{12'd0, i_bin}`.
2. Lặp 8 lần (`for (idx = 0; idx < 8; idx = idx + 1)`): kiểm tra từng nhóm 4-bit BCD, nếu $\ge 5$ thì cộng thêm 3, sau đó dịch trái toàn bộ thanh ghi 1 bit.

*Đánh đổi kiến trúc cần lưu ý:* Mặc dù không dùng toán tử chia `/`, việc trải phẳng 8 tầng "so sánh $\ge 5$, cộng 3" nối tiếp nhau vẫn tạo ra **đường tổ hợp dài**; trong khi đó với dữ liệu 8-bit, phép chia cho hằng số `10` thường được công cụ tổng hợp hiện đại rút gọn sang nhân-dịch hoặc bảng LUT khá gọn. Do đó, lựa chọn giữa Double Dabble tổ hợp, phép chia hằng số hay **cắt 8 vòng lặp Double Dabble thành đường ống 2–4 tầng có bit `valid` (sẽ thực hành ở Mục 7.8 — Bài 7.11)** là một đánh đổi cần đo đạc trực tiếp trên báo cáo tổng hợp diện tích và đường tới hạn (*Critical Path*) ở Chương 9.

Mã nguồn trong `ex03_four_loops_and_bcd.v` hiện thực thuật toán này bằng vòng lặp `for` tĩnh có cận hằng.

> [!WARNING]
> **Góc Vi Mạch:**
> Trong chuẩn Verilog-2001, biến đếm vòng lặp `integer k;` phải được khai báo trước khối `always` hoặc bên trong một Named Block. Không được viết `for (int k = 0; ...)` theo kiểu SystemVerilog vì sẽ gây lỗi biên dịch trên các công cụ Verilog-2001 thuần túy.

> [!NOTE]
> **Ô Tự Kiểm Tra 5.6:**
> 1. Tại sao một vòng lặp `for` có điều kiện dừng phụ thuộc vào tín hiệu ngõ vào (ví dụ `for (i = 0; i < in_len; i = i + 1)`) lại bị công cụ tổng hợp từ chối?
> 2. Cơ chế Loop Unrolling của vòng lặp `for` trong khối `always @(*)` tạo ra loại phần cứng gì?
> 
> *Đáp án gợi ý:*
> 1. Vì phần cứng vật lý không thể tự động co giãn hay tạo thêm cổng logic trong lúc chip đang hoạt động; số lượng cổng phải cố định tĩnh ngay tại thời điểm tổng hợp.
> 2. Tạo ra chuỗi các tầng cổng logic tổ hợp mắc nối tiếp nhau trải dài trong không gian silicon.

---

## 5.7. Các cấu trúc Vòng lặp Điều khiển Thời gian trong Testbench (`repeat`, `while`, `forever`)

> **Mục tiêu mục 5.7:** Áp dụng thành công `forever` và `repeat` để tạo xung nhịp và nhả Reset an toàn (chuẩn bị trực tiếp cho Chương 6); nắm cơ bản vòng lặp `while` chờ điều kiện động trong Testbench *(các kỹ thuật Watchdog, BFM và Scoreboard nâng cao được gom chuyên sâu tại Chương 8)*.

Ngoài vòng lặp `for`, Verilog cung cấp ba cấu trúc vòng lặp chuyên dụng cho môi trường kiểm chứng mô phỏng:

### 5.7.1. Vòng lặp `repeat` (Lặp Cố định $N$ lần)
Cú pháp: `repeat (<so_lan>) <khoi_lenh>;`. Thực thi khối lệnh đúng số lần quy định rồi tự thoát. Để tránh tranh chấp thời gian (*race condition* giữa Testbench và DUT nhạy cạnh lên `posedge i_clk`), luôn nhả Reset tại **cạnh xuống `@(negedge i_clk)`** (hoặc sau `#1` kể từ cạnh lên):

```verilog
repeat (3) @(negedge i_clk); // Chờ đúng 3 cạnh xuống xung clock
r_rst_n = 1'b1;              // Nhả Reset an toàn, cách xa cạnh lên clock (tránh race)
```

Rất hữu ích trong Testbench để định thời chờ các chu kỳ clock mà không cần khai báo biến đếm phụ.

### 5.7.2. Vòng lặp `while` (Lặp theo Điều kiện Động)
Cú pháp: `while (<dieu_kien>) <khoi_lenh>;`. Kiểm tra điều kiện ở đầu mỗi vòng, nếu đúng thì tiếp tục thực thi:

```verilog
while (!w_done) @(posedge i_clk); // Chờ cờ hoàn thành từ DUT
```

Vì số chu kỳ chờ không cố định, `while` không thể tổng hợp thành phần cứng. Trong Testbench, luôn bọc `while` bên trong khối `fork : wait_guard ... join` kết hợp `disable` để tránh trường hợp DUT bị lỗi làm mô phỏng treo vĩnh viễn.

### 5.7.3. Vòng lặp `forever` (Vòng lặp Vô tận)
Cú pháp: `forever <khoi_lenh>;`. Lặp liên tục không bao giờ tự dừng cho đến khi gặp lệnh `$finish`.

Ứng dụng chuẩn mực nhất của `forever` là tạo xung nhịp Clock trong Testbench:

```verilog
initial begin
    r_clk = 1'b0;
    forever #5 r_clk = ~r_clk; // Tạo xung clock 100 MHz (chu kỳ 10 ns)
end
```

<table align="center">
  <thead>
    <tr>
      <th align="center">Vòng lặp</th>
      <th align="center">Tổng hợp RTL?</th>
      <th align="center">Ràng buộc sử dụng</th>
      <th align="center">Vai trò trong thiết kế vi mạch</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td align="center"><code>for</code></td>
      <td align="center"><strong>Có</strong> (tổ hợp)</td>
      <td align="justify">Số lần lặp cần xác định được lúc biên dịch (cận tĩnh), không chứa <code>#delay</code>.</td>
      <td align="justify">RTL: Popcount, Double Dabble (Binary sang BCD). Testbench: Quét vector thử nghiệm.</td>
    </tr>
    <tr>
      <td align="center"><code>repeat</code></td>
      <td align="center">Không</td>
      <td align="justify">Số lần lặp là số nguyên không âm.</td>
      <td align="justify">Testbench: Chờ <em>N</em> chu kỳ xung nhịp, phát chuỗi xung mẫu.</td>
    </tr>
    <tr>
      <td align="center"><code>while</code></td>
      <td align="center">Không</td>
      <td align="justify">Bắt buộc chứa sự kiện thời gian bên trong để không treo tại <code>t = 0</code>.</td>
      <td align="justify">Testbench: Chờ tín hiệu phản hồi hoàn tất (Done/Ack); cơ chế bắt tay đường ống Valid/Ready sẽ được học chi tiết ở Chương 7.</td>
    </tr>
    <tr>
      <td align="center"><code>forever</code></td>
      <td align="center">Không</td>
      <td align="justify">Bắt buộc chứa <code>#delay</code> hoặc <code>@(posedge clk)</code>.</td>
      <td align="justify">Testbench: Bộ sinh xung nhịp Clock chính của hệ thống.</td>
    </tr>
  </tbody>
</table>

<p align="center"><em>Bảng 5.3: Bảng ma trận đặc tính và ứng dụng của 4 vòng lặp trong Verilog.</em></p>

#### Ví dụ 5.3: Thực nghiệm 4 vòng lặp và Thuật toán Double Dabble chuyển đổi nhị phân sang BCD
Testbench `tb_ex03_four_loops_and_bcd.v` vận hành đồng thời cả 4 vòng lặp (`forever` tạo clock, `repeat(3) @(negedge r_clk)` nhả reset an toàn tránh race, `while` chờ phản hồi `r_ack`, `for` quét 256 vector) kiểm chứng thuật toán Double Dabble đạt độ chính xác 100%:

```text
=== KIEM CHUNG VI DU 5.3: 4 VONG LAP & DOUBLE DABBLE BCD ===
[1] Sau repeat(3) @(negedge clk) nha r_rst_n=1 tai t= 30 ns
[2] while (!r_ack) nhan duoc r_ack=1 tai t= 55 ns
    i=  0 (0x00, 00000000) -> popcount=0 | BCD=000
    i= 42 (0x2a, 00101010) -> popcount=3 | BCD=042
    i=199 (0xc7, 11000111) -> popcount=5 | BCD=199
    i=225 (0xe1, 11100001) -> popcount=4 | BCD=225
    i=255 (0xff, 11111111) -> popcount=8 | BCD=255
[3] Vet can Popcount & Double Dabble BCD: 256/256 PASS (err=0)
KET LUAN: Vi du 5.3 PASS (0 loi).
```

> [!WARNING]
> **Góc Vi Mạch:**
> Bất kỳ vòng lặp nào trong Testbench (`while`, `forever`) đều phải chứa một cơ chế tiêu tốn thời gian mô phỏng (như `#delay` hoặc `@(posedge clk)`). Một vòng lặp không tiêu tốn thời gian sẽ làm treo phần mềm mô phỏng ngay lập tức.

> [!NOTE]
> **Ô Tự Kiểm Tra 5.7:**
> 1. Tại sao vòng lặp `forever` không làm treo trình mô phỏng khi được dùng để sinh xung clock?
> 2. Sự khác nhau thực chất giữa `repeat (3) @(negedge clk);` và vòng lặp `for (i = 0; i < 3; i = i + 1)` trong Testbench là gì?
> 
> *Đáp án gợi ý:*
> 1. Vì bên trong thân vòng lặp luôn chứa chỉ thị trễ thời gian (ví dụ: `#5`), cho phép trục thời gian mô phỏng tiến lên sau mỗi nửa chu kỳ.
> 2. `repeat (3) @(negedge clk);` trực tiếp đếm đúng 3 sự kiện cạnh xung nhịp mà không cần khai báo biến đếm; trong khi vòng lặp `for` nếu thân không chứa điều khiển sự kiện thời gian (`@(...)` hoặc `#delay`) sẽ thực thi hết toàn bộ 3 bước ngay tại cùng một thời điểm mô phỏng $t$ (và khi dùng để chờ sự kiện vẫn cần thêm biến `integer i`).

---

## 5.8. Đối chiếu Đa mô hình & Nâng cấp Mini-Project: Lõi MCU ALU Behavioral + 3 LED 7 đoạn

> **Mục tiêu mục 5.8:** Kế thừa và nâng cấp toàn diện hệ thống tính toán tổ hợp từ Dataflow sang Behavioral; tích hợp giải mã hiển thị 3 chữ số thập phân hoàn chỉnh.

### 5.8.1. Chuyển đổi Thiết kế từ Dataflow sang Behavioral
Trong `ex04_behav_compare_and_mcu_alu_bcd.v`, hai khối tổ hợp từ Chương 4 được nâng cấp sang phong cách Behavioral chuẩn công nghiệp:
- `hex_to_7seg_beh`: Thay thế chuỗi 16 toán tử điều kiện `?:` bằng bảng tra `case (i_hex)` trực quan, dễ đọc và dễ bảo trì.
- `mcu_alu_4b_beh`: Gom toàn bộ 8 phép toán số học và logic cùng logic tạo 5 cờ trạng thái tách bạch (`o_zero`, `o_neg_borrow`, `o_carry`, `o_ovf`, `o_div_zero`) vào một khối `always @(*)` duy nhất với giá trị mặc định đặt ở đầu khối để triệt tiêu nguy cơ sinh Latch.

### 5.8.2. Nâng cấp Hệ thống Hiển thị 3 LED 7 đoạn (`mcu_alu_display_3digit_top`)
Kế thừa khối `bin8_to_bcd_beh` từ Ví dụ 5.3, hệ thống được mở rộng lên 3 bộ giải mã LED 7 đoạn (`o_seg_hun`, `o_seg_ten`, `o_seg_one`):
- Khi `i_bcd_mode = 0`: Hiển thị mã **Hex 2 chữ số (`00..FF`)** trên hai LED thấp và tắt LED hàng trăm, tương thích 100% với Chương 4.
- Khi `i_bcd_mode = 1`: Tự động chuyển đổi kết quả sang **Thập phân 3 chữ số (`000..255`)** bằng thuật toán Double Dabble, cho phép hiển thị trọn vẹn kết quả phép nhân lớn nhất $15 \times 15 = 225$ mà không bị lỗi tràn như hệ thống 2 LED cũ.

<p align="center"><img src="assets/ch05/fig05_mcu_alu_3digit_bcd_arch.png" alt="Kiến trúc nâng cấp Chương 5: MCU ALU Behavioral và bộ giải mã Double Dabble 3 LED 7 đoạn" width="780"/></p>
<p align="center"><em>Kiến trúc nâng cấp <code>mcu_alu_display_3digit_top</code>: chuyển đổi linh hoạt giữa chế độ Hex 2 LED (<code>i_bcd_mode = 0</code>) và thập phân BCD 3 LED qua thuật toán Double Dabble (<code>i_bcd_mode = 1</code>).</em></p>

#### Ví dụ 5.4: Thiết kế hệ thống lõi ALU vi điều khiển 4-bit Behavioral tích hợp hiển thị 3 LED 7 đoạn
Testbench `tb_ex04_mcu_alu_bcd.v` biên dịch chéo cùng tệp Chương 4, quét vét cạn 2048 tổ hợp ở chế độ Hex (đối chiếu từng bit với bản Dataflow Chương 4) và quét tiếp 2048 tổ hợp ở chế độ BCD trên ModelSim:

```text
=== KIEM CHUNG VI DU 5.4: DATAFLOW (CH4) VS BEHAVIORAL + BCD (CH5) ===
[1] Doi chieu Dataflow vs Behavioral (Hex): 2048/2048 PASS (err=0)
Op  |  A   B | Res(Dec) | BCD | seg_hun seg_ten seg_one
----+--------+----------+-----+------------------------
000 | 12   9 |    21    | 021 |  0x3f    0x5b    0x06
010 | 15  15 |   225    | 225 |  0x5b    0x5b    0x6d
011 |  9   0 |   255    | 255 |  0x5b    0x6d    0x6d
110 |  6   6 |     0    | 000 |  0x3f    0x3f    0x3f
[2] Kiem chung BCD 3 LED (Double Dabble): 2048/2048 PASS (err=0)
KET LUAN: Vi du 5.4 PASS (0 loi).
```

> [!WARNING]
> **Góc Vi Mạch:**
> Việc tách bạch rõ ràng giữa tầng tính toán (ALU Core), tầng chuyển đổi mã (Binary to BCD), và tầng hiển thị (7-Segment Driver) là minh chứng điển hình cho phương pháp thiết kế phân khối mô-đun hóa trong vi mạch hiện đại.

> [!NOTE]
> **Ô Tự Kiểm Tra 5.8:**
> 1. Ưu điểm lớn nhất của việc dùng bảng tra `case` thay cho chuỗi toán tử `?:` khi giải mã LED 7 đoạn là gì?
> 2. Nêu ưu điểm và mặt hạn chế định thời của thuật toán Double Dabble thuần tổ hợp so với phép chia hằng số `/ 10` khi chuyển số 8-bit sang 3 chữ số BCD.
> 
> *Đáp án gợi ý:*
> 1. Bảng tra `case` (với các nhãn loại trừ lẫn nhau `4'h0..4'hF`) trực quan, dễ rà soát từng ký tự Hex, dễ bảo trì và tổng hợp thành cấu trúc MUX song song có độ trễ đồng đều.
> 2. Double Dabble không dùng toán tử chia `/` và mở rộng tường minh bằng phép dịch–cộng 4-bit, nhưng 8 bước lặp nối tiếp tạo chuỗi tổ hợp dài; với độ rộng 8-bit, công cụ tổng hợp cũng có thể tối ưu phép chia hằng số `/ 10` khá gọn — vì vậy cần đo bằng báo cáo tổng hợp diện tích/định thời ở Chương 9 (hoặc cắt tầng đường ống ở Chương 7) trước khi kết luận phương án nào tốt hơn cho chip đích.

---

## 5.9. Góc thiết kế Vi mạch: 6 lỗi kinh điển ở Mô hình Hành vi cơ bản

<table align="center">
  <thead>
    <tr>
      <th align="center">STT</th>
      <th align="center">Lỗi thiết kế thường gặp</th>
      <th align="center">Hậu quả thực tế</th>
      <th align="center">Biện pháp phòng ngừa chuẩn IC</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td align="center">1</td>
      <td align="justify">Liệt kê thiếu tín hiệu trong danh sách độ nhạy (ví dụ: <code>always @(a) y = a &amp; b;</code>).</td>
      <td align="justify">Mô phỏng bỏ qua khi <code>b</code> thay đổi, nhưng tổng hợp vẫn ra cổng AND; gây sai lệch nghiêm trọng giữa mô phỏng và chip thật.</td>
      <td align="justify">Luôn sử dụng <code>always @(*)</code> cho mọi khối mạch tổ hợp.</td>
    </tr>
    <tr>
      <td align="center">2</td>
      <td align="justify">Viết khối <code>always</code> không có danh sách độ nhạy và không chứa <code>#delay</code>.</td>
      <td align="justify">Trình mô phỏng kẹt trong vòng lặp vô tận tại <code>t = 0</code>, phần mềm bị treo cứng.</td>
      <td align="justify">Mọi khối <code>always</code> trong RTL phải có danh sách nhạy phù hợp: <code>@(*)</code> cho mạch tổ hợp, hoặc cạnh xung nhịp (có thể kèm <code>or negedge i_rst_n</code>) cho mạch tuần tự; trong Testbench phải có điều khiển thời gian.</td>
    </tr>
    <tr>
      <td align="center">3</td>
      <td align="justify">Dùng phép gán không chặn <code>&lt;=</code> trong khối mạch tổ hợp <code>always @(*)</code>.</td>
      <td align="justify">Gây sai lệch giá trị biến trung gian khi thực hiện nhiều bước tính toán liên tiếp trong cùng khối tổ hợp.</td>
      <td align="justify">Thống nhất nguyên tắc chuẩn mực: dùng phép gán chặn <code>=</code> cho mọi khối tổ hợp <code>always @(*)</code>.</td>
    </tr>
    <tr>
      <td align="center">4</td>
      <td align="justify">Sử dụng <code>casex</code> trong bảng giải mã hoặc viết thiếu nhánh <code>else / default</code>.</td>
      <td align="justify"><code>casex</code> che giấu lỗi <code>X</code> nguy hiểm; thiếu nhánh mặc định làm công cụ tổng hợp tự sinh chốt <strong>Latch</strong>.</td>
      <td align="justify">Chỉ dùng <code>casez</code> với ký tự <code>?</code> và luôn gán giá trị mặc định ở đầu khối <code>always @(*)</code>.</td>
    </tr>
    <tr>
      <td align="center">5</td>
      <td align="justify">Đưa các vòng lặp <code>while</code>, <code>forever</code>, <code>repeat</code> hoặc <code>for</code> biến thiên vào mã RTL.</td>
      <td align="justify">Công cụ tổng hợp từ chối biên dịch vì phần cứng không thể thay đổi số lượng cổng logic động lúc chạy.</td>
      <td align="justify">Chỉ dùng <code>for</code> có cận tĩnh trong RTL; dành <code>repeat</code>, <code>while</code>, <code>forever</code> cho Testbench.</td>
    </tr>
    <tr>
      <td align="center">6</td>
      <td align="justify">Dùng khối <code>initial</code> trong module RTL để khởi tạo biến thay cho tín hiệu Reset thật.</td>
      <td align="justify">Mô phỏng chạy đúng nhưng chip ASIC thật khởi động với trạng thái ngẫu nhiên gây tê liệt hệ thống.</td>
      <td align="justify">Chỉ dùng <code>initial</code> trong Testbench; mọi trạng thái khởi đầu của RTL phải được điều khiển qua chân Reset.</td>
    </tr>
  </tbody>
</table>

<p align="center"><em>Bảng 5.4: Sáu lỗi thiết kế thường gặp ở mô hình hành vi cơ bản và biện pháp phòng ngừa chuẩn mực.</em></p>

---

## 5.10. Tóm tắt Chương 5 & Hướng dẫn Thực hành ModelSim

### 5.10.1. Các Khái niệm Cốt lõi Cần Ghi nhớ
1. **`initial` vs `always`:** `initial` chỉ chạy một lần trong Testbench; `always @(*)` mô tả mạch tổ hợp với phép gán chặn `=`.
2. **Điều phối thời gian mô phỏng:** `begin ... end` tích lũy thời gian tuần tự; `fork ... join` thực thi song song; Named Block kết hợp `disable` là công cụ chống treo Testbench.
3. **Rẽ nhánh phần cứng:** `if-else` suy diễn ra chuỗi MUX ưu tiên (trễ nối tầng); `case` với các nhãn loại trừ lẫn nhau suy diễn ra MUX song song cân bằng trễ; `casez` cho bảng mã ưu tiên có nhãn chồng lấn tạo logic ưu tiên (cần lưu ý hành vi với `x` ở vị trí `?` và tránh ngõ vào `z`).
4. **Vòng lặp trong vi mạch:** Vòng lặp `for` có cận hằng trong RTL được công cụ trải phẳng thành mạng cổng tổ hợp (*Loop Unrolling*); `repeat`, `while`, `forever` chỉ dùng trong Testbench (luôn nhả Reset ở `@(negedge clk)` để tránh race).
5. **Thuật toán Double Dabble:** Phương pháp chuyển đổi nhị phân sang BCD bằng dịch–cộng 4-bit không dùng toán tử `/`; cần cân nhắc đánh đổi độ dài đường tổ hợp 8 tầng và đối chiếu qua báo cáo tổng hợp (Chương 9) hoặc cắt tầng đường ống (Chương 7).

### 5.10.2. Thực hành Chạy Kịch bản Tự động trên ModelSim
Toàn bộ mã nguồn kiểm chứng của Chương 5 đặt tại `src/ch05/` kèm kịch bản tự động `run_all_ch05.do`:
1. Mở phần mềm **ModelSim**.
2. Chọn menu **File → Change Directory...** và trỏ đến thư mục `src/ch05`.
3. Tại cửa sổ Transcript, gõ lệnh:
   ```tcl
   do run_all_ch05.do
   ```
4. Quan sát cửa sổ Transcript: cả 4 ví dụ (`ex01` đến `ex04`) đều biên dịch sạch `Errors: 0, Warnings: 0` và in kết luận `ALL PASSED`.


### Bảng Kế thừa IP Chương 5

| Hạng mục | Tệp / Module cốt lõi | Vai trò trong chuỗi kế thừa toàn giáo trình |
| :--- | :--- | :--- |
| **Kế thừa từ chương trước** | `mcu_alu_4bit_df`, `seg7_hex_decoder` (Chương 4) | Làm mốc tham chiếu đối chiếu chức năng với lõi ALU Behavioral và tái sử dụng bộ giải mã LED 7 đoạn |
| **Xây dựng tại Chương 5** | `ex01_proc_blocks_and_fork.v`, `ex02_branching_if_casez.v`, `ex03_four_loops_and_bcd.v` (`bin8_to_bcd3_dabble`), `ex04_behav_compare_and_mcu_alu_bcd.v` (`mcu_alu_behav_top`) | Hoàn thiện bộ chuyển đổi **Double Dabble 8-bit → 3 chữ số BCD** (không dùng phép chia `/`) và **Phiên bản 2 của MCU ALU + 3 LED 7 đoạn** |
| **Tái sử dụng ở chương sau** | `ex03_four_loops_and_bcd.v`, `ex04_behav_compare_and_mcu_alu_bcd.v` | Biên dịch nối trực tiếp vào **Chương 6** (quét 3 LED tuần tự), **Chương 7** (MCU ALU + FIFO + FSMD) và **Chương 9** (MCU Capstone đa miền clock CDC) |

---

> **Học liệu đi kèm Chương 5:**  
> - **Bài tập chương:** [`Bai_Tap/Bai_Tap_Chuong_05.md`](../Bai_Tap/Bai_Tap_Chuong_05.md)  
> - **Slide bài giảng:** [`Slide_Chuong_05_Mo_Hinh_Hoa_Hanh_Vi_Co_Ban.pptx`](../Slide_Bai_Giang/Slide_Chuong_05_Mo_Hinh_Hoa_Hanh_Vi_Co_Ban.pptx) · [Bản Markdown](../Slide_Bai_Giang/Slide_Chuong_05_Mo_Hinh_Hoa_Hanh_Vi_Co_Ban.md)
