# Chương 8. Hàm, Tác vụ, Giao tiếp Tệp và Kỹ thuật viết Testbench Chuyên nghiệp

> **Mục tiêu Chương 8:** Sau khi hoàn thành chương này, người học có thể:
> 1. Cách đóng gói logic lặp lại bằng **Hàm (`function`)** (gồm **Hàm tổ hợp RTL** và **Hàm hằng — *Constant Function*** tính tham số lúc biên dịch) và **Tác vụ (`task`)** theo chuẩn **Verilog-2001 (IEEE 1364-2001)**; phân biệt rạch ròi cơ chế **`static`** và **`automatic`** khi chạy song song hoặc đệ quy.
> 2. Áp dụng các nhóm **Tác vụ và Hàm hệ thống (*System Tasks & System Functions*)**: điều khiển luồng in **`$display` / `$write` / `$strobe` / `$monitor`**, điều khiển phiên mô phỏng **`$stop` / `$finish`**, đo và định dạng thời gian **`$time` / `$realtime` / `$timeformat`**, sinh số giả ngẫu nhiên **`$random`**, tách bạch với các hàm mở rộng của **SystemVerilog**.
> 3. Áp dụng thành công giao tiếp tệp **File I/O** (**`$readmemh` / `$readmemb`**, **`$fopen` / `$fclose` / `$fscanf` / `$fdisplay` / `$fstrobe`**) để nạp vector kiểm thử từ ngoài và xuất báo cáo kiểm chứng tự động.
> 4. Xây dựng **Testbench tự kiểm tra (*Self-Checking Testbench*)** có cấu trúc gồm 5 khối chức năng (**Clock/Reset & Stimulus Generator**, **BFM / Driver**, **DUT**, **Golden Reference Model**, **Checker / Scoreboard & Report**) áp dụng kiểm chứng hệ thống **MCU ALU Tuần tự Chương 6**, biên dịch sạch trên **ModelSim**.
> 5. Phân biệt rõ các cơ chế của môi trường mô phỏng (`function`, `task`, `$display`, `$random`, `$fopen`) với phần mã **RTL tổng hợp được**.


> **Thời lượng dự kiến:** **4 giờ lên lớp / 8 giờ tự học** *(trong khung 40 giờ lý thuyết toàn học phần; trọng tâm `function`/`task`, File I/O và Self-Checking Testbench)*.
---

## 8.1. Đóng gói Logic với Hàm (function) và Hàm hằng (Constant Function)

> **Mục tiêu:** Giải thích và vận dụng cú pháp chuẩn IEEE 1364-2001 của hàm tổ hợp, quy tắc 0 đơn vị thời gian mô phỏng và ứng dụng Constant Function tính toán độ rộng bus tham số hóa.

Khi thiết kế các mạch số quy mô lớn hoặc xây dựng kịch bản kiểm thử lặp lại nhiều lần, việc sao chép cùng một đoạn mã làm mã nguồn cồng kềnh và dễ phát sinh lỗi khi chỉnh sửa. Verilog cung cấp cơ chế đóng gói mã dùng lại qua từ khóa **`function`** (*Hàm*).

Trong **Verilog-2001**, **`function`** là cơ chế đóng gói phép tính trả về **duy nhất một giá trị** và hoàn tất trong cùng thời điểm mô phỏng với lời gọi (**0 đơn vị thời gian mô phỏng**):
- **Cấm hoàn toàn lệnh thời gian:** Không được chứa `#delay`, `@(event)`, `wait` và **không được gọi bất kỳ `task` nào** (nhưng được phép gọi một `function` khác).
- **Đối số truyền vào:** Phải có ít nhất một đối số đầu vào (`input`), **không được khai báo `output` hay `inout`** trong chuẩn Verilog-2001. Giá trị trả về được gán trực tiếp vào chính **tên hàm** (`<ten_ham> = <bieu_thuc>;`), không dùng từ khóa `return` của SystemVerilog.
- **Sử dụng trong RTL và Testbench:** Trong thiết kế RTL, `function` thường được dùng để mô tả phép tính tổ hợp (khả năng tổng hợp phụ thuộc cách viết, ngữ cảnh gọi và công cụ) hoặc tính toán **hằng số tĩnh lúc biên dịch** (**Constant Function**) khi truyền tham số `parameter`. Trong Testbench, `function` còn được dùng để xây dựng mô hình tham chiếu và tính giá trị kỳ vọng.

```verilog
// Cú pháp chuẩn IEEE 1364-2001
function [automatic] [signed] [range | integer | real | time] <ten_ham> (
    input ...
);
    // Khai báo biến cục bộ
    begin
        <ten_ham> = <gia_tri_tra_ve>;
    end
endfunction
```

#### Ví dụ 8.1: Đóng gói hàm hằng clog2, hàm tổ hợp parity và kiểm chứng tác vụ static vs automatic

Mã nguồn trong tệp `ex01_functions_and_tasks.v`.

Module `rom_lut_const_fn` sử dụng tham số cổng `ADDR_W = (DEPTH > 1) ? $clog2(DEPTH) : 1` (tránh gọi hàm người dùng trước khi khai báo trong danh sách cổng ANSI) và minh họa **Constant Function** `clog2_v2001` (áp dụng với `DEPTH >= 2`; nếu `DEPTH = 1` cần giữ `ADDR_W >= 1`) cùng hàm tổ hợp `fn_parity_even`. Lưu ý trong ví dụ này, mảng `r_rom` được khởi tạo bằng `initial` (chủ yếu cho mô phỏng hoặc công cụ FPGA hỗ trợ) với mặt nạ `(1 << DATA_W) - 1` phù hợp cho `DATA_W` nhỏ (như `8` bit) và đọc bất đồng bộ `assign o_data = r_rom[i_addr];` (khác với ROM đọc đồng bộ BRAM ở Chương 7); khi `DEPTH` không phải lũy thừa của 2 cần quy định rõ miền địa chỉ hợp lệ `0 .. DEPTH-1`:

```verilog
module rom_lut_const_fn #(
    parameter DEPTH  = 16,
    parameter DATA_W = 8,
    parameter ADDR_W = (DEPTH > 1) ? $clog2(DEPTH) : 1
)(
    input  wire [ADDR_W-1:0] i_addr,
    output wire [DATA_W-1:0] o_data,
    output wire              o_parity_even
);
    // Constant Function: tính ceil(log2(DEPTH)) ngay tại giai đoạn elaboration
    // Luôn định nghĩa TRƯỚC chỗ gọi để tương thích với Quartus / Vivado
    function integer clog2_v2001;
        input integer value;
        integer v;
        begin
            v = value - 1;
            for (clog2_v2001 = 0; v > 0; clog2_v2001 = clog2_v2001 + 1)
                v = v >> 1;
        end
    endfunction

    localparam integer CALC_ADDR_W = clog2_v2001(DEPTH);

    // Hàm tổ hợp tính chẵn lẻ chẵn (Even Parity) tổng hợp thành mạng cổng XOR
    function fn_parity_even;
        input [DATA_W-1:0] din;
        begin
            fn_parity_even = ^din;
        end
    endfunction
    // ...
```

**Lưu ý thiết kế về `$clog2` và thứ tự định nghĩa hàm hằng:**
1. **Thống nhất chuẩn giáo trình:** `$clog2` được bổ sung từ **Verilog-2005 (IEEE 1364-2005)**; toàn bộ giáo trình sử dụng `$clog2` (đã đối chiếu biên dịch sạch trên ModelSim 20.1 với cờ `-vlog01compat -lint`) cho danh sách cổng và bảo vệ ca biên `DEPTH <= 1`. Hàm tự viết `clog2_v2001` minh họa cách xây dựng một **Constant Function** tổng quát (hoặc dùng cho công cụ cũ trước chuẩn 2005).
2. **Tránh gọi hàm trước khi khai báo ở danh sách cổng ANSI:** Một số công cụ tổng hợp (như Quartus hoặc Vivado) từ chối cú pháp `input wire [clog2_v2001(DEPTH)-1:0] i_addr` nếu `clog2_v2001` mới được định nghĩa ở phần thân phía dưới. Khi cần dùng hàm hằng tự viết cho kích thước cổng, hãy truyền qua tham số `ADDR_W` (dùng `$clog2`), hoặc tách hàm vào tệp tiêu đề `` `include `` đặt trước / dùng khai báo cổng Non-ANSI.

> [!TIP]
> **Ô Tự Kiểm Tra 8.1:**
> 1. Tại sao bên trong một `function` Verilog-2001/2005 không được phép sử dụng các câu lệnh điều khiển thời gian như `#10` hay `@(posedge clk)`?
> 2. Giá trị trả về của một hàm trong chuẩn IEEE 1364-2001/2005 được gán vào đâu?
>
> *Đáp án gợi ý:*
> 1. Vì `function` được thiết kế để mô hình hóa **logic tổ hợp thuần túy thực thi trong 0 đơn vị thời gian mô phỏng** và có thể dùng trực tiếp bên trong biểu thức toán học hoặc `assign`.
> 2. Gán trực tiếp cho **biến ẩn mang trùng tên với chính tên hàm** (ví dụ `fn_parity_even = ^din;`), không dùng từ khóa `return` của SystemVerilog.

---

## 8.2. Tác vụ (task) và Cơ chế Cấp phát Bộ nhớ static vs automatic

> **Mục tiêu:** Phân biệt rạch ròi sự khác nhau giữa function và task; giải thích và vận dụng cơ chế cấp phát bộ nhớ static và automatic khi chạy đa luồng hoặc đệ quy.

Khác với `function`, một **`task`** (*Tác vụ*) có quyền **tiêu tốn thời gian mô phỏng** (`#delay`, `@(posedge i_clk)`, `wait`), hỗ trợ số lượng tùy ý đối số **`input`**, **`output`**, **`inout`** (hoặc không có đối số nào), và gọi được cả `function` lẫn `task` khác. Nhờ đặc tính này, `task` là một trong những công cụ thuận tiện để đóng gói các thao tác **BFM (*Bus Functional Model*)** trong Testbench, chẳng hạn phát giao dịch, chờ bắt tay, tạo Reset hoặc kiểm tra phản hồi.

```verilog
task compute_ops;
    input  [7:0]  in_a;
    input  [7:0]  in_b;
    output [7:0]  out_sum;
    output [15:0] out_product;
    begin
        #1; // Cho phép tiêu tốn thời gian mô phỏng (KHÔNG làm được trong function)
        out_sum     = in_a + in_b;
        out_product = in_a * in_b;
    end
endtask
```
*(Lưu ý: `compute_ops` có chứa lệnh trễ `#1`, vì vậy đây là tác vụ chỉ dùng trong mô phỏng, không được dùng như một khối RTL tổng hợp thông thường.)*

<p align="center"><img src="../assets/ch08/fig08_01_function_vs_task.png" alt="Đối chiếu Hàm (function), Tác vụ (task) và cơ chế static vs automatic" width="780"/></p>
<p align="center"><em>Hình 8.1: Bảng đối chiếu đặc tính thực thi giữa <code>function</code> và <code>task</code> cùng cơ chế cấp phát bộ nhớ <code>static</code> vs <code>automatic</code> trong Verilog-2001.</em></p>

### Cơ chế cấp phát bộ nhớ: `static` (mặc định) vs `automatic`

Mặc định trong Verilog, mọi biến cục bộ và tham số bên trong `function` và `task` được cấp phát kiểu **`static`** (dùng chung một vùng nhớ tĩnh duy nhất suốt phiên mô phỏng). Điều này gây lỗi nghiêm trọng trong hai tình huống:
1. **Gọi một `task` đồng thời từ hai luồng `fork ... join`:** Nếu luồng thứ nhất đang chờ `#delay`, luồng thứ hai được kích hoạt và **ghi đè lên biến nội bộ** của luồng thứ nhất.
2. **Hàm đệ quy (*Recursive Function*):** Hàm tự gọi lại chính nó (như tính giai thừa `fn_factorial(n)`).

Chuẩn **Verilog-2001** bổ sung từ khóa **`automatic`** để cấp phát vùng lưu trữ riêng cho mỗi lần gọi (có thể hình dung như một *stack frame* trong các ngôn ngữ lập trình — đây là mô hình khái niệm giúp hiểu ngữ nghĩa, không phải yêu cầu bắt buộc về cách simulator cài đặt nội bộ):

```verilog
// Hàm đệ quy tính giai thừa n! (bắt buộc dùng 'automatic')
function automatic integer fn_factorial;
    input integer n;
    begin
        if (n <= 1) fn_factorial = 1;
        else        fn_factorial = n * fn_factorial(n - 1);
    end
endfunction

// Tác vụ dùng 'automatic' để chạy an toàn khi gọi đồng thời trong fork..join
task automatic run_auto_delay;
    input  integer id;
    input  integer dly;
    output integer out_val;
    integer local_tmp;
    begin
        local_tmp = id * 10;
        #(dly);
        out_val = local_tmp; // Vùng lưu trữ cục bộ riêng cho mỗi lần gọi
    end
endtask
```
*(Lưu ý trong `tb_ex01_functions_and_tasks.v`: phiên bản `static` chỉ in kết quả ra màn hình để quan sát hiện tượng ghi đè dữ liệu khi gọi đồng thời — thứ tự thực thi phụ thuộc lịch của simulator nên không dùng giá trị `static` làm tiêu chí PASS cố định; chỉ phiên bản `automatic` được kiểm tra bằng `err_cnt`.)*

| Tiêu chí đối chiếu | `function` | `task` |
| :--- | :--- | :--- |
| **Thời gian thực thi** | **0 đơn vị thời gian mô phỏng** (cấm `#`, `@`, `wait`) | Cho phép tiêu tốn thời gian mô phỏng (`#`, `@`, `wait`) |
| **Cổng tham số** | Tối thiểu 1 `input`; không có `output`/`inout` (V2001) | Tùy ý số lượng `input`, `output`, `inout` |
| **Giá trị trả về** | Đúng 1 giá trị thông qua tên hàm | Nhiều giá trị thông qua các đối số `output`/`inout` |
| **Khả năng lồng gọi** | Chỉ gọi được `function` khác | Gọi được cả `function` và `task` khác |
| **Sử dụng trong RTL và Testbench** | Dùng cho phép tính tổ hợp / Constant Function (khả năng tổng hợp phụ thuộc ngữ cảnh và công cụ) hoặc mô hình tham chiếu trong Testbench | `task` không chứa điều khiển thời gian (`#`/`@`/`wait`) có thể được tổng hợp tùy công cụ; thực tế chủ yếu dùng đóng gói thao tác BFM trong Testbench |

<p align="center"><em>Bảng 8.1: Đối chiếu đặc điểm thực thi và khả năng tổng hợp giữa <code>function</code> và <code>task</code>.</em></p>

Trong các Testbench có nhiều luồng phát dữ liệu song song (*multi-threaded verification*), nên khai báo `task automatic` cho các BFM task để **giảm nguy cơ xung đột biến cục bộ giữa các lần gọi đồng thời**. Tuy nhiên, `automatic` không tự động loại bỏ mọi *race condition* nếu các luồng vẫn cùng truy cập một biến toàn cục hoặc cùng điều khiển một tín hiệu DUT dùng chung. Ngoài ra, các biến cục bộ của `task automatic` được cấp phát riêng cho từng lần gọi nên thường **không hiển thị trực tiếp trong cửa sổ Wave** và **không thể truy cập từ ngoài bằng tên phân cấp**.

> [!TIP]
> **Ô Tự Kiểm Tra 8.2:**
> 1. Hiện tượng gì sẽ xảy ra nếu một hàm đệ quy không được khai báo với từ khóa `automatic`?
> 2. Một `function` có thể gọi một `task` bên trong thân hàm được không? Vì sao?
>
> *Đáp án gợi ý:*
> 1. Mặc định các tham số và biến cục bộ được cấp phát tĩnh (**`static`** — dùng chung một ô nhớ duy nhất), nên các lần gọi đệ quy lồng nhau sẽ **ghi đè dữ liệu của nhau**, dẫn đến kết quả sai lệch.
> 2. **Không được phép**, vì `task` có thể chứa điều khiển thời gian (`#`, `@`, `wait`) trong khi `function` phải hoàn tất tức thời trong 0 đơn vị thời gian (ngược lại, một `task` có thể gọi `function`).

---

## 8.3. Các Tác vụ Hệ thống In Thông tin và Điều khiển Mô phỏng

> **Mục tiêu:** Phân tích sự khác biệt về thời điểm lấy mẫu giữa display, strobe và monitor trong Event Queue; áp dụng các mã định dạng chuỗi và tác vụ dừng mô phỏng.

Các tác vụ bắt đầu bằng ký tự **`$`** là các công cụ do trình mô phỏng cung cấp. Ngoại trừ `$clog2`, toàn bộ các lệnh `$` chỉ phục vụ mục đích kiểm thử và không tổng hợp thành mạch phần cứng.

#### Ví dụ 8.2: Thực nghiệm đối chiếu thời điểm lấy mẫu `$display`, `$strobe`, `$monitor` và định dạng thời gian

Mã nguồn trong `ex02_display_strobe_random_time.v` và `tb_ex02_display_strobe_random_time.v`.

<p align="center"><img src="../assets/ch08/fig08_02_display_strobe_monitor_timeline.png" alt="So sánh thời điểm thực thi của display, strobe và monitor trong Event Queue" width="780"/></p>
<p align="center"><em>Hình 8.2: Sự khác biệt về thời điểm lấy mẫu giá trị giữa <code>$display</code> (tại vùng Active) và <code>$strobe</code> / <code>$monitor</code> (tại vùng Monitor cuối bước thời gian).</em></p>

- **`$display(...)` / `$write(...)`:** Thực thi tức thì ngay khi gặp lệnh ở vùng **`Active`**. `$display` tự xuống dòng còn `$write` in nối tiếp trên cùng dòng. Nếu đặt ngay sau một phép gán không chặn (`r_b <= r_a + 1;`), `$display` sẽ in ra **giá trị CŨ** của `r_b` vì vùng **`NBA Update`** chưa chạy.
- **`$strobe(...)`:** Lấy giá trị các đối số và in tại vùng **`Monitor`** ở cuối bước thời gian hiện tại, sau khi các cập nhật `NBA` (và các vòng xử lý sự kiện tương ứng) của bước đó đã được xử lý.
- **`$monitor(...)`:** Hoạt động theo cơ chế tương tự `$strobe` nhưng tự động in mỗi khi một hoặc nhiều đối số được theo dõi thay đổi. **Tại một thời điểm chỉ có duy nhất một `$monitor` hoạt động** — gọi `$monitor` mới sẽ tự động ghi đè và vô hiệu hóa `$monitor` cũ. Có thể tạm tắt/bật lại việc in của `$monitor` đang hoạt động bằng **`$monitoroff;`** và **`$monitoron;`**.
- **`$stop` vs `$finish`:** Khác nhau về mục đích điều khiển phiên chạy: `$stop` đưa trình mô phỏng vào trạng thái tạm dừng tương tác (cách tiếp tục phụ thuộc giao diện và lệnh của simulator); `$finish` kết thúc hoàn toàn phiên mô phỏng.

| Mã định dạng | Ý nghĩa hiển thị | Mã định dạng | Ý nghĩa hiển thị |
| :---: | :--- | :---: | :--- |
| `%b` / `%B` | Số nhị phân (`0`, `1`, `x`, `z`) | `%t` / `%T` | Thời gian theo cấu hình `$timeformat` |
| `%d` / `%D` | Số thập phân (`%0d` bỏ khoảng trắng thừa) | `%c` / `%C` | Ký tự ASCII 8-bit |
| `%h` / `%x` | Hệ thập lục phân (`%0h` in gọn) | `%s` / `%S` | Chuỗi ký tự lưu trong thanh ghi |
| `%o` / `%O` | Hệ bát phân (Octal) | `%m` / `%M` | Tên phân cấp module hiện tại |
| `%v` / `%V` | Cường độ lái (*Strength*) của tín hiệu | — | *(Các định dạng nâng cao khác tùy chuẩn và công cụ)* |

<p align="center"><em>Bảng 8.2: Các mã định dạng chuỗi chuẩn dùng với <code>$display</code>, <code>$strobe</code> và <code>$monitor</code>.</em></p>

Khi cần in kết quả của các Flip-Flop ngay tại cạnh xung nhịp `posedge clk`, nên dùng `$strobe` thay vì `$display` để giá trị in ra phản ánh trạng thái đã được cập nhật sau vùng NBA Update.

> [!TIP]
> **Ô Tự Kiểm Tra 8.3:**
> 1. Tại sao câu lệnh `$display` đặt ngay sau một phép gán `<=` tại cạnh lên xung nhịp lại in ra giá trị cũ của biến?
> 2. Điều gì xảy ra đối với lệnh `$monitor` thứ nhất nếu trong kịch bản mô phỏng tiếp tục gọi một lệnh `$monitor` thứ hai?
>
> *Đáp án gợi ý:*
> 1. Vì `$display` thực thi ngay tại vùng **Active** của Hàng đợi Sự kiện, trong khi vế trái của phép gán không chặn `<=` chỉ được cập nhật sau đó tại vùng **NBA Update** (cần dùng `$strobe` hoặc chờ `#1` để đọc giá trị mới).
> 2. Lệnh `$monitor` thứ hai sẽ **ghi đè và hủy bỏ hiệu lực** của lệnh `$monitor` thứ nhất, vì chuẩn Verilog chỉ cho phép duy nhất một tiến trình `$monitor` hoạt động tại cùng một thời điểm.

---

## 8.4. Đo lường Thời gian, Định dạng và Sinh Số Giả Ngẫu nhiên

> **Mục tiêu:** Giải thích và vận dụng cách dùng `$time`, `$realtime`, cấu hình `$timeformat` chuẩn xác và kỹ thuật ép kiểu không dấu cho hàm sinh ngẫu nhiên `$random`.

<p align="center"><img src="../assets/ch08/fig08_03_random_and_timeformat.png" alt="Cách dùng random có dấu hoặc không dấu và bộ hàm thời gian time, realtime, timeformat" width="780"/></p>
<p align="center"><em>Hình 8.3: Cách ép kiểu không dấu cho <code>$random(seed)</code> và sự khác nhau giữa <code>$time</code> (làm tròn số nguyên) với <code>$realtime</code> (giữ phần lẻ thực).</em></p>

### 8.4.1. Nhóm đo Thời gian (`$time`, `$realtime`, `$timeformat`)
- **`$time`:** Trả về giá trị thời gian mô phỏng đã quy đổi sang đơn vị thời gian của module gọi và biểu diễn dưới dạng **số nguyên 64-bit**, trong đó phần lẻ được **làm tròn** theo quy tắc của Verilog (ví dụ với `` `timescale 1ns/1ps ``, tại `12.35 ns` thì `$time` làm tròn thành `12`, còn tại `16.85 ns` làm tròn thành `17`). Lưu ý quan trọng: khi đo hiệu giữa hai mốc thời gian có phần lẻ cách nhau `4.50 ns` (từ `12.35 ns` đến `16.85 ns`), hai giá trị `$time` được làm tròn riêng trước khi trừ nên hiệu có thể cho `17 - 12 = 5 ns`, khác với hiệu thực `4.50 ns`!
- **`$realtime`:** Trả về thời gian dạng **số thực (`real`)** giữ nguyên phần lẻ (`12.35` và `16.85`), do đó hiệu hai lần đọc phản ánh chính xác `4.50 ns`.
- **`$timeformat(units, precision, suffix, min_width)`:** Cấu hình chuẩn định dạng cho mã `%t`. Ví dụ `$timeformat(-9, 2, " ns", 10)` quy định đơn vị 10⁻⁹ s (`ns`), 2 chữ số thập phân sau dấu phẩy, chuỗi hậu tố `" ns"`, và độ rộng cột tối thiểu 10 ký tự.

### 8.4.2. Sinh số giả ngẫu nhiên `$random([seed])`
- Trả về số nguyên **32-bit có dấu** (nằm trong khoảng $[-2^{31} .. +2^{31}-1]$). Khi truyền biến `integer seed`, hàm tự động cập nhật `seed` sau mỗi lần gọi; do đó **chỉ gán giá trị mầm `seed` một lần duy nhất trước vòng lặp**.
- Vì `$random` là số có dấu và phép `%` giữ dấu của toán hạng bên trái, biểu thức `$random(seed) % N` có thể cho kết quả âm (trong khoảng `[-(N-1) .. +(N-1)]`). Để thu được số trong đoạn `[0 .. N-1]` (với `N > 0`), thường bọc trong phép ghép bit không dấu **`{$random(seed)} % N`** trước khi chia dư. Tuy nhiên, đây chỉ là phép ánh xạ đơn giản có thể tồn tại sai lệch phân bố (*modulo bias*, không bảo đảm đồng đều tuyệt đối) và `$random` không phải nguồn ngẫu nhiên dùng cho mục đích mật mã/bảo mật. *(Lưu ý trong `tb_ex02_display_strobe_random_time.v`: mỗi lần gọi `$random(seed)` tự cập nhật `seed`, nên hai lời gọi liên tiếp cho `rand_signed` và `rand_u3` nhận hai mẫu ngẫu nhiên khác nhau, không phải hai cách biểu diễn cùng một mẫu.)*

| Nhóm chức năng | Chuẩn Verilog-2001 / 2005 (IEEE 1364) | Mở rộng SystemVerilog (IEEE 1800) | Ghi chú hỗ trợ simulator / tổng hợp |
| :--- | :--- | :--- | :--- |
| **Toán học & Độ rộng** | `$clog2(v)` (bổ sung từ **2005**), `$pow`, `$sqrt`, `$sin`, `$cos` | `$bits(expr)`, `$countones(v)`, `$onehot(v)` | `$clog2` dùng tính tham số tĩnh lúc *elaboration*; các hàm số thực (`$sqrt`, `$sin`, `$cos`) phục vụ mô phỏng/tính tham số, không tự tổng hợp thành mạch phần cứng |
| **Chuyển đổi kiểu** | `$rtoi(r)`, `$itor(i)`, `$realtobits(r)` (chuyển biểu diễn bit), `$sscanf(...)` | `$sformatf(...)`, `$cast(...)`, kiểu `string` | Chủ yếu phục vụ Testbench và xử lý văn bản mô phỏng; `$realtobits` đổi biểu diễn bit IEEE 754 chứ không phải ép kiểu số học |
| **Sinh ngẫu nhiên** | `$random([seed])` (32-bit có dấu) | `$urandom()`, `$urandom_range(max, min)` | Chỉ dùng trong mô phỏng Testbench, không tổng hợp được |

<p align="center"><em>Bảng 8.3: Đối chiếu các hàm và tác vụ hệ thống cốt lõi giữa Verilog (IEEE 1364-2001/2005) và SystemVerilog (IEEE 1800).</em></p>

Khi viết mã Testbench yêu cầu tương thích chuẩn Verilog-2001/2005, tránh dùng cú pháp `$urandom_range` hay khai báo `for (int i = 0; ...)` của SystemVerilog vì trình biên dịch Verilog thuần túy sẽ báo lỗi cú pháp.

> [!TIP]
> **Ô Tự Kiểm Tra 8.4:**
> 1. Tại sao phép chia dư `$random % 10` có thể trả về giá trị âm, và cách khắc phục trong Verilog chuẩn là gì?
> 2. Khi chạy với `` `timescale 1ns/1ps ``, tại thời điểm `t = 15.65 ns`, `$time` và `$realtime` trả về chính xác những giá trị nào?
>
> *Đáp án gợi ý:*
> 1. Vì `$random` trả về số nguyên **32-bit có dấu** nên `$random % 10` nằm trong khoảng `[-9 .. +9]`. Cách khắc phục chuẩn là bọc trong phép ghép `{}` để ép thành không dấu: `{$random(seed)} % 10` (cho kết quả `[0 .. 9]`).
> 2. `$time` làm tròn đến số nguyên gần nhất theo đơn vị `1ns` nên trả về **`16`**, còn `$realtime` giữ nguyên phần thập phân số thực nên trả về **`15.65`**.

---

## 8.5. Kỹ thuật Giao tiếp Tệp Tin (File I/O) và Nạp Vector Kiểm thử

> **Mục tiêu:** Áp dụng quy trình nạp vector từ tệp hex bằng `$readmemh` và đọc ghi tệp văn bản định dạng qua `$fopen`, `$fscanf`, `$fdisplay`, `$fclose`.

Khi số lượng ca kiểm thử lên tới hàng nghìn vector, đọc/ghi trực tiếp tệp văn bản từ đĩa cứng.

#### Ví dụ 8.3: Giao tiếp tệp tin nhị phân và thập lục phân bằng `$readmemh`, `$fopen`, `$fscanf` và `$fdisplay`

Mã nguồn trong `ex03_file_io_and_readmem.v` và `tb_ex03_file_io_and_readmem.v`.

<p align="center"><img src="../assets/ch08/fig08_04_file_io_readmemh_pipeline.png" alt="Quy trình nạp vector bằng readmemh hoặc fscanf và ghi log bằng fdisplay và fclose" width="780"/></p>
<p align="center"><em>Hình 8.4: Chu trình khép kín nạp vector từ tệp ngoài và xuất tệp báo cáo kiểm chứng trong Testbench.</em></p>

### 8.5.1. Nạp mảng vector nhanh với `$readmemh` và `$readmemb`

Hai tác vụ **`$readmemh("<tep>", <mang>)`** (đọc số Hex) và **`$readmemb(...)`** (đọc số nhị phân) nạp dữ liệu từ tệp văn bản vào mảng nhớ `reg [W-1:0] mem [0:N-1];`. Trong `vectors_ch08.hex`, mỗi dòng là một từ 20-bit đóng gói theo cấu trúc `[op(4b)][a(4b)][b(4b)][exp_y(8b)]` — trong đó mã lệnh `i_op` dùng 2 bit thấp `[17:16]` của trường `op` 4-bit và kết quả mở rộng không dấu `exp_y` dùng 5 bit thấp `[4:0]` của trường 8-bit:

```verilog
reg [19:0] vec_mem [0:7];
initial begin
    $readmemh("vectors_ch08.hex", vec_mem);
    for (k = 0; k < 8; k = k + 1) begin
        i_op  = vec_mem[k][17:16];
        i_a   = vec_mem[k][15:12];
        i_b   = vec_mem[k][11:8];
        exp_y = vec_mem[k][4:0];
        #5;
        if (o_y !== exp_y) err_cnt = err_cnt + 1;
    end
end
```
*(Lưu ý thực hành: đường dẫn tương đối như `"vectors_ch08.hex"` được phân giải theo **thư mục làm việc hiện tại của trình mô phỏng**, không nhất thiết theo thư mục chứa tệp `.v`. Trước khi mô phỏng, nên mở thử tệp bằng `$fopen` để kiểm tra tệp tồn tại, dùng chỉ số bắt đầu/kết thúc `$readmemh("...", vec_mem, 0, 7)` khi cần kiểm soát số lượng và kiểm tra dữ liệu không chứa `X`/`Z` trước khi đưa vào DUT; lưu ý phép trừ `i_a - i_b` trong `ex03_file_io_and_readmem.v` xuất kết quả mở rộng 5-bit không dấu chứ không phải cờ borrow tách riêng.)*

### 8.5.2. Thao tác tệp định dạng với `$fopen`, `$fscanf`, `$fdisplay`, `$fclose`

- **Mở tệp:** Khi gọi `$fopen("<ten_tep>", "<mode>")` dạng 2 đối số (`"w"` tạo mới để ghi, `"r"` mở để đọc, `"a"` ghi nối tiếp), hàm trả về một **file descriptor** kiểu `integer` (khác với dạng 1 đối số trả về *multi-channel descriptor*); nếu `fd == 0` nghĩa là mở tệp thất bại.
- **Ghi tệp:** `$fdisplay(fd, ...)`, `$fstrobe(fd, ...)`, `$fwrite(fd, ...)` ghi dữ liệu ra tệp tương ứng.
- **Đọc định dạng:** `scan_rc = $fscanf(fd, "<dinh_dang>", bien1, ...);` kết hợp kiểm tra cuối tệp `$feof(fd)` (`while (!$feof(fd))`). Lưu ý `$feof(fd)` thường chỉ được xác lập sau khi thao tác đọc chạm tới EOF, nên **luôn kiểm tra `scan_rc`** (ví dụ `if (scan_rc == 5)`): nếu `scan_rc != 5` (khác EOF) cần xử lý báo lỗi hoặc dừng đọc để phân biệt dòng trống cuối tệp với dòng sai định dạng, tránh dùng lại dữ liệu cũ.
- **Đóng tệp:** Nên đóng tệp tường minh bằng `$fclose(fd);` ở mọi nhánh kết thúc phù hợp để giải phóng file descriptor và bảo đảm dữ liệu ghi được hoàn tất an toàn.

> [!TIP]
> **Ô Tự Kiểm Tra 8.5:**
> 1. Điểm khác biệt giữa hai tác vụ `$readmemh` và `$readmemb` là gì?
> 2. Tại sao nên gọi câu lệnh `$fclose(fd)` trước khi kết thúc phiên mô phỏng bằng `$finish`?
>
> *Đáp án gợi ý:*
> 1. `$readmemh` đọc dữ liệu biểu diễn ở hệ **thập lục phân (Hex)**, còn `$readmemb` đọc dữ liệu ở hệ **nhị phân (Binary)** để nạp trực tiếp vào mảng bộ nhớ `reg`.
> 2. Để hệ điều hành xả toàn bộ bộ đệm ghi (*flush buffer*) xuống tệp đĩa và giải phóng bộ mô tả tệp an toàn, tránh mất các dòng báo cáo cuối khi phiên mô phỏng đóng đột ngột.

---

## 8.6. Phương pháp Xây dựng Self-Checking Testbench Có Cấu trúc

> **Mục tiêu:** Áp dụng kiến trúc 5 khối chức năng của Self-Checking Testbench, nguyên tắc độc lập của Golden Model và quy tắc so sánh tuyệt đối với toán tử `!==` để phát hiện lỗi logic và giá trị bất định.

#### Ví dụ 8.4: Xây dựng Testbench tự kiểm tra hoàn chỉnh cho hệ thống MCU ALU Tuần tự quét 3 LED 7 đoạn

Mã nguồn trong tệp `tb_ex04_self_checking_mcu_alu.v`.

<p align="center"><img src="../assets/ch08/fig08_05_self_checking_tb_architecture.png" alt="Kiến trúc Self-Checking Testbench hoàn chỉnh kiểm chứng MCU ALU Tuần tự" width="780"/></p>
<p align="center"><em>Hình 8.5: Sơ đồ 5 khối của Self-Checking Testbench có cấu trúc kiểm chứng lõi MCU ALU Tuần tự Chương 6.</em></p>

Một **Self-Checking Testbench** có cấu trúc gồm 5 khối chức năng liên hoàn:
1. **Clock/Reset & Stimulus Generator (`reset_dut`, Pha A/B & `$value$plusargs`):** Cấp xung nhịp `forever #5 i_clk = ~i_clk;` và reset tại `@(negedge i_clk)`; kết hợp bộ sinh kích thích lai ghép giữa **Pha A** (8 ca biên từ `alu_corner_cases.hex` qua `$readmemh`) và **Pha B** (64 ca ngẫu nhiên qua `{$random(seed)}`), hỗ trợ đổi hạt giống/số ca lúc chạy hồi quy bằng `$value$plusargs` (ví dụ `vsim +SEED=2027 +N_RAND=200 ...`).
2. **BFM / Driver (`drive` & `run_and_check_case`):** Đóng gói giao thức điều khiển chân phần cứng theo **quy tắc tránh Race ở cạnh xuống** (Mục 2.7.3 và Mục 6.2): cấp dữ liệu ở `@(negedge i_clk)`, tạo xung nút nhấn và chờ đúng độ trễ đặc thù của `mcu_alu_seq_scan_top` (với `edge_detector_2ff` + thanh ghi ngõ ra thì tổng độ trễ lấy mẫu là 2 cạnh lên khi dùng `i_exec_btn`, hoặc 1 cạnh lên khi dùng `i_auto_run = 1`; cần kiểm tra lại nếu thay đổi độ sâu pipeline).
3. **DUT (*Design Under Test*):** Khối `mcu_alu_seq_scan_top` kế thừa trực tiếp từ Chương 5 và Chương 6.
4. **Golden Reference Model độc lập:** Viết các hàm `function` độc lập trong Testbench (`fn_golden_alu` tuân theo đúng quy ước 5 cờ ALU đã thống nhất ở Chương 5/6, `fn_golden_bin2bcd` và `fn_golden_seg7`). Lưu ý nguyên tắc: Golden Model **nên độc lập về thuật toán tính toán** (ví dụ tính BCD bằng phép chia `/ 100`, `/ 10`, `% 10` và kiểm tra các mốc `0, 9, 10, 99, 100, 255` thay vì sao chép nguyên thuật toán Double Dabble của DUT) để tránh lỗi đồng thời cùng nguồn mã (*common-mode bug*).
5. **Checker / Scoreboard & Report:**
   - Dùng toán tử **`!==`** so sánh kết quả, 5 cờ trạng thái và mã LED quét qua 6 chu kỳ (với `SCAN_DIV = 2`, đủ quét hết 3 pha digit); nên kèm cờ đếm `seen_one`, `seen_ten`, `seen_hun` để xác nhận cả 3 digit LED đều đã được quan sát hợp lệ trong mỗi ca.
   - **Đếm độ phủ chức năng:** Ví dụ 8.4 thực hiện kiểm chứng tự động trên tập **72 vector đã chọn** (8 ca biên + 64 ca ngẫu nhiên trong tổng số 4096 tổ hợp có thể có) và đếm `cov_op[0:7]` bảo đảm đủ 8/8 mã lệnh ALU (`OpCov = 8/8`).
   - Xuất báo cáo ra tệp `mcu_alu_verify_report.txt` tại thư mục làm việc, kết thúc bằng dòng tổng kết `PASS` / `FAIL` kèm **Watchdog Timeout** (`fork ... join` + `disable`) chống treo.

### 8.6.1. Mở rộng cho DUT Đường ống: Scoreboard theo Độ trễ, BFM Back-Pressure & Kiểm tra Giao thức
Đối với mạch có nhiều giao dịch đồng thời đang bay trong đường ống `valid`/`ready` (Mục 7.8 — áp dụng trực tiếp cho các bài **P1–P4** ở Chương 7 và đã cài đặt hoàn chỉnh trong `src/ch07/tb_ex05_pipeline_control.v`), Testbench không thể cấp 1 gói rồi chờ cố định $K$ chu kỳ vì độ trễ thực tế biến thiên theo áp ngược `i_ready`. Khi đó, kiến trúc kiểm chứng mở rộng gồm 4 trụ cột:
1. **Scoreboard dạng hàng đợi FIFO theo độ trễ (`sb_queue[0:N-1]`):**
   - Tại mỗi cạnh lên `posedge i_clk` có giao dịch đầu vào (`i_valid && o_ready`): tính trước kết quả kỳ vọng bằng *Golden Model* và đẩy vào cuối hàng đợi (`sb_queue[sb_wr_ptr] = exp_val; sb_wr_ptr = sb_wr_ptr + 1;`).
   - Tại mỗi cạnh lên `posedge i_clk` có giao dịch đầu ra (`o_valid && i_ready`): rút phần tử đầu hàng đợi (`exp_out = sb_queue[sb_rd_ptr]; sb_rd_ptr = sb_rd_ptr + 1;`) và đối chiếu bằng toán tử `!==`. Khi có `i_flush`, đồng bộ xóa các gói bị xả khỏi hàng đợi.
2. **BFM Bắt tay & Sinh Áp ngược Ngẫu nhiên (*Randomized Valid/Ready BFM*):**
   - Dùng `{$random(seed)}` phát ngẫu nhiên đồng thời cả `i_valid` phía phát lẫn `i_ready` phía nhận (tạo các đợt *back-pressure* ngắn, dài và luân phiên).
   - **Kỷ luật Driver:** Phía phát trong Testbench chỉ được phép thay đổi gói đầu vào tại `@(negedge i_clk)` khi `!i_valid || o_ready`, không nên đổi dữ liệu khi DUT đang kéo `o_ready == 0`.
3. **Bộ kiểm tra Bất biến Giao thức (*Protocol Assertion Monitor*):**
   - Ghi nhận trạng thái nghẽn ở chu kỳ trước (`o_valid && !i_ready`); sang chu kỳ kế tiếp lập tức xác minh `o_valid === 1'b1` và `o_data === prev_data` (nếu sai, tăng `err_cnt` ngay lập tức).
   - Cuối phiên mô phỏng, sau khi xả hết đường ống, kiểm tra `tx_count === rx_count` (chứng minh không mất gói, không trùng gói, đúng thứ tự).
4. **Đếm Độ phủ & Tổng kết `PASS/FAIL` kèm Watchdog Timeout:**
   - Theo dõi số lượt nghẽn (`stall_cnt`), số giao dịch thành công (`tx_count`, `rx_count`), bọc phiên chờ xả đường ống bằng Watchdog Timeout (giới hạn chu kỳ tối đa, tránh treo vô hạn nếu DUT kẹt `o_ready = 0`) và in một dòng kết luận `PASS` / `FAIL` duy nhất.

Trong Verilog, toán tử so sánh logic `!=` sẽ trả về `1'bx` nếu một trong hai toán hạng chứa bit `x` hoặc `z` ở vị trí không xác định khác nhau, khiến câu lệnh `if (a != b)` bị coi là sai và bỏ qua lỗi. Toán tử so sánh tuyệt đối `!==` (*Case Inequality*) so sánh chính xác cả 4 giá trị (`0`, `1`, `x`, `z`), bảo đảm phát hiện mọi trạng thái lỗi chưa khởi tạo.

> [!TIP]
> **Ô Tự Kiểm Tra 8.6:**
> 1. Tại sao trong khối Checker của Testbench, nên sử dụng toán tử `!==` thay vì `!=`?
> 2. Năm khối chức năng chính tạo nên một Self-Checking Testbench chuẩn công nghiệp là những khối nào?
>
> *Đáp án gợi ý:*
> 1. Vì `!=` khi gặp bit `x` hoặc `z` ở các vị trí không có bit xác định khác nhau sẽ trả về `x` (khiến nhánh `if` bị bỏ qua và lọt lỗi); ngược lại, `!==` so sánh đủ 4 trạng thái `0, 1, x, z` và luôn trả về `1` khi có bất kỳ sai khác nào.
> 2. Gồm 5 khối: **Stimulus Generator** (bộ sinh kích thích), **BFM Task** (tác vụ lái giao thức), **DUT** (mạch cần kiểm chứng), **Golden Reference Model** (mô hình tham chiếu độc lập) và **Scoreboard / Checker** (bộ so sánh, đếm lỗi và tổng hợp báo cáo).

---

## 8.7. Kiểm chứng trọn bộ Chương 8 trên ModelSim

Mở **ModelSim** → `File → Change Directory` trỏ vào thư mục `01 - Projects/chinh-sua-giao-trinh-verilog/src/ch08` và chạy lệnh:

```tcl
do run_all_ch08.do
```

Kịch bản `run_all_ch08.do` biên dịch với chế độ tương thích Verilog-2001 `vlog -vlog01compat -lint` (nên bổ sung kiểm tra mã lỗi dừng script nếu biên dịch thất bại; các tệp báo cáo `sim_report_ex03.txt` và `mcu_alu_verify_report.txt` được ghi vào thư mục làm việc hiện tại) và thực thi lần lượt 4 Testbench — kết quả đối chiếu từ nhật ký **ModelSim 2020.1** trong gói tài liệu:

```text
# vlog -vlog01compat -lint ex01_functions_and_tasks.v tb_ex01_functions_and_tasks.v
# Errors: 0, Warnings: 0
# vlog -vlog01compat -lint ex02_display_strobe_random_time.v tb_ex02_display_strobe_random_time.v
# Errors: 0, Warnings: 0
# vlog -vlog01compat -lint ex03_file_io_and_readmem.v tb_ex03_file_io_and_readmem.v
# Errors: 0, Warnings: 0
# vlog -vlog01compat -lint ../ch05/ex03_four_loops_and_bcd.v ../ch05/ex04_behav_compare_and_mcu_alu_bcd.v ../ch06/ex03_reset_shift_counter_edge.v ../ch06/ex04_seq_mcu_alu_mux7seg.v tb_ex04_self_checking_mcu_alu.v
# Errors: 0, Warnings: 0
# PASS: ex01_functions_and_tasks verified cleanly (0 Errors).
# PASS: ex02_display_strobe_random_time verified cleanly (0 Errors).
# PASS: ex03_file_io_and_readmem verified 8 vectors via $readmemh & $fscanf (0 Errors).
# PASS: ex04_self_checking_tb_mcu_alu verified 72/72 cases | OpCov=8/8 (0 Errors).
```


### Tóm tắt Chương 8 & Nguyên tắc Cốt lõi

- **Hàm (`function`) 0-delay:** Thực thi trong 0 đơn vị thời gian mô phỏng, không chứa `#`, `@`, `wait`, trả về đúng một giá trị bằng cách gán vào tên hàm. Cần phân biệt `function` dùng cho phép tính tổ hợp trong RTL (khả năng tổng hợp phụ thuộc ngữ cảnh và công cụ), *Constant Function* tính tham số lúc elaboration, và `function` làm mô hình tham chiếu (Golden Reference Model độc lập với DUT) trong Testbench.
- **Tác vụ (`task`) đóng gói giao thức:** Hỗ trợ điều khiển thời gian và nhiều cổng `input`/`output`/`inout`, là nền tảng xây dựng BFM trong Testbench.
- **Cấp phát `automatic`:** Cần khai báo `automatic` cho hàm đệ quy hoặc tác vụ gọi đồng thời qua `fork...join` để mỗi luồng có ngăn xếp biến cục bộ riêng.
- **Tác vụ in & đo thời gian:** `$display` in tức thì ở vùng Active, `$strobe` in cuối bước thời gian sau NBA, `$monitor` chỉ hoạt động một lệnh duy nhất; chuẩn hóa `$timeformat(-9, 0, " ns", 7);`.
- **Sinh số ngẫu nhiên tái lập được:** Dùng `{$random(seed)} % N` để ép kiểu không dấu và cho phép đổi `seed` bằng `$value$plusargs` khi chạy hồi quy.
- **File I/O an toàn:** Kiểm tra `fd != 0` ngay sau `$fopen` và đóng tệp tường minh bằng `$fclose(fd)` trước `$finish`.
- **Self-Checking Testbench 5 khối:** Đối chiếu DUT với mô hình tham chiếu độc lập bằng toán tử `!==`, tích hợp Scoreboard hàng đợi và bộ kiểm tra giao thức khi kiểm chứng đường ống `valid`/`ready`.

### Bảng Kế thừa IP Chương 8

| Hạng mục | Tệp / Module cốt lõi | Vai trò trong chuỗi kế thừa toàn giáo trình |
| :--- | :--- | :--- |
| **Kế thừa từ chương trước** | `mcu_alu_4bit_df` (Chương 4), `ex04_seq_mcu_alu_mux7seg.v` (Chương 6), `pipe_stage`/`skid_buffer` (Mục 7.8) | Đưa trực tiếp các khối RTL từ Chương 4–7 làm DUT vào môi trường kiểm chứng tự kiểm tra và Scoreboard có độ trễ |
| **Xây dựng tại Chương 8** | `ex01_functions_and_tasks.v`, `ex02_display_strobe_random_time.v`, `ex03_file_io_and_readmem.v`, `tb_ex04_self_checking_mcu_alu.v`, `alu_corner_cases.hex`, `vectors_ch08.hex` | Đóng gói kiến trúc Self-Checking Testbench 5 khối có cấu trúc (Generator, BFM Task, DUT, Golden Reference, Scoreboard) và bộ sinh vector tệp `.hex` |
| **Tái sử dụng ở chương sau** | Khung Self-Checking Testbench, BFM Task & quy ước `$timeformat` | Áp dụng trực tiếp để kiểm chứng toàn bộ khối Pipelining, CDC 2-FF và hệ thống Capstone đa miền clock ở **Chương 9** và các tập bài tập kiểm chứng |
---

## 8.8. Bài tập và Thực hành Kiểm chứng trên ModelSim

### Quy định chung
Mọi bài tập dưới đây tiếp tục **gắn tham số theo 3 chữ số cuối của Mã số cá nhân (MSSV)**:
- Gọi 3 chữ số cuối MSSV lần lượt là $D_2, D_1, D_0$ (ví dụ MSSV mẫu giả định `2000123` thì $D_2 = 1, D_1 = 2, D_0 = 3$).
- Chuỗi định danh bắt buộc in ngay đầu tệp log / cửa sổ Transcript trong mọi Testbench: `ID_TAG = "<MSSV>_<HoTenKhongDau>"`.
- Mọi tệp thiết kế và Testbench **bắt buộc bọc bởi `` `default_nettype none `` ở đầu tệp và `` `default_nettype wire `` ở cuối tệp**, biên dịch bằng `vlog -vlog01compat -lint` đạt `Errors: 0, Warnings: 0`, chuẩn hóa `$timeformat` theo quy ước tại **Phụ lục C** (`-9, 0, " ns", 7` mặc định cho bước nguyên ns; dùng `-9, 2, " ns", 10` khi khảo sát phần lẻ `$realtime` như Bài 8.8b) và tự kiểm tra bằng `err_cnt` với toán tử `!==`.

---

### Phần A: Bài tập Cốt lõi (Bắt buộc)

#### Bài 8.1: Hiệu đính Cú pháp `function` và `task` Verilog-2001/2005 *(Bắt buộc — 30 phút)*
Cho đoạn mã `bai8_1_bug.v` chứa **5 lỗi chuẩn IEEE 1364-2001/2005** sau:
```verilog
module bai8_1_bug;
    function [7:0] calc_sum(input [7:0] a, b, output [7:0] c);
        #5;
        c = a + b;
        return c;
    endfunction
    initial begin
        for (integer i = 0; i < 4; i++) $display(calc_sum(i, 8'dD0));
    end
endmodule
```
1. **Làm trên giấy A4:** Tìm, khoanh tròn và giải thích chính xác **5 lỗi** trong đoạn mã trên: (1) `function` không có đối số `output`; (2) `function` không được chứa `#5`; (3) Verilog-2001 không dùng `return`, phải gán vào tên hàm; (4) khai báo `integer i` trong `for` và `i++` thuộc cú pháp SystemVerilog; (5) hằng số `8'dD0` chứa ký tự `D` không hợp lệ trong hệ thập phân.
2. **Kiểm chứng ModelSim (`<MSSV>_tb_bai8_1.v`):** Viết lại theo đúng chuẩn Verilog-2001/2005, thay `D0` bằng giá trị $D_0$ cá nhân và in bảng tổng `calc_sum(i, D_0)` cho `i = 0..7`.

#### Bài 8.2: Thực nghiệm Đối chiếu `$display`, `$strobe` và `$monitor`
1. **Làm trên giấy A4:** Với `` `timescale 1ns/1ps `` và giá trị khởi tạo tại `t = 0` là `r_x = D_2 * 10 + D_1`, `r_y = D_0` (cùng `$monitor` theo dõi `r_x, r_y`), dự đoán chính xác nội dung và thời điểm các dòng in ra (kể cả khi `$monitor` kích hoạt lúc `t = 0` và sau khi `r_x, r_y` đổi):
   ```verilog
   #10;
   r_x <= r_x + r_y;
   r_y <= r_x;
   $display("A: t=%0t x=%0d y=%0d", $time, r_x, r_y);
   $strobe ("B: t=%0t x=%0d y=%0d", $time, r_x, r_y);
   #1;
   $display("C: t=%0t x=%0d y=%0d", $time, r_x, r_y);
   ```
   Giải thích vì sao dòng `A` khác dòng `B`, còn dòng `B` lại giống dòng `C`.
2. **Kiểm chứng ModelSim (`<MSSV>_tb_bai8_2.v`):** Thực thi đoạn mã kèm `$monitor`, đối chiếu Transcript với dự đoán trên giấy.

#### Bài 8.3: Constant Function & Tham số hóa Độ rộng Thanh ghi từ `DEPTH`
1. Thiết kế module `<MSSV>_depth_reg #(parameter DEPTH = 12 + D_0, parameter ADDR_W = (DEPTH > 1) ? $clog2(DEPTH) : 1)` có ngõ vào địa chỉ `input wire [ADDR_W-1:0] i_addr` (tránh gọi hàm tự viết trước khi khai báo trong danh sách cổng ANSI để tương thích với Quartus/Vivado), đồng thời viết hàm hằng `clog2_v2001(DEPTH)` trong thân module để đối chiếu khớp với `ADDR_W` cho mảng thanh ghi 8-bit ghi đồng bộ và đọc tổ hợp.
2. **Quy ước địa chỉ ngoài biên (khi `DEPTH` không phải lũy thừa của 2):** Khi `i_addr >= DEPTH`, thao tác ghi phải bị bỏ qua và ngõ ra đọc trả về cố định `8'h00`.
3. Trong Testbench `<MSSV>_tb_bai8_3.v`, khởi tạo hai bản sao với `DEPTH = 8 + D_0` và `DEPTH = 32 + D_1`, kiểm tra cả vùng địa chỉ hợp lệ lẫn địa chỉ ngoài biên (`i_addr >= DEPTH`), xác nhận `PASS`.

#### Bài 8.4: Hàm Tổ hợp Tính Bit Chẵn Lẻ và Đếm số bit 1
1. Viết module tổ hợp `<MSSV>_vec_stats #(parameter W = 8)` (áp dụng cho $W \le 15$ để đủ biểu diễn 4-bit) chứa hai `function` chuẩn:
   - `fn_popcount(input [W-1:0] v)`: đếm số bit `1` trả về 4-bit.
   - `fn_sel_parity(input [W-1:0] v)`: xuất bit Parity cần ghép để tạo tổng số bit `1` chẵn (Even Parity) nếu $D_0$ chẵn, hoặc lẻ (Odd Parity) nếu $D_0$ lẻ.
2. Trong Testbench `<MSSV>_tb_bai8_4.v`, quét toàn bộ 256 giá trị `0..255`, tự kiểm tra bằng `err_cnt` với toán tử `!==`, đạt `256/256 PASS`.

#### Bài 8.5: Nạp ROM Bảng tra cứu LED 7 đoạn từ tệp `.hex` bằng `$readmemh` *(Bắt buộc — 40 phút)*
1. Xây dựng module ROM `<MSSV>_seg7_lut_rom` 16 phần tử 7-bit lưu mã điều khiển LED 7 đoạn theo thứ tự `{g, f, e, d, c, b, a}` (quy ước Common Cathode `1 = sáng`, hoặc đảo bit nếu dùng Common Anode) cho 16 chữ số Hex `0..F`.
2. **Làm trên giấy A4 & Tạo tệp `.hex`:** Trình bày bảng giá trị nhị phân 7-bit và mã Hex tương ứng trong tệp `<MSSV>_seg7_lut.hex` *(định dạng: đúng 16 dòng, mỗi dòng chứa 1 giá trị Hex 2 chữ số ứng với địa chỉ từ `0` đến `15`, đặt tệp cùng thư mục làm việc hiện hành khi chạy mô phỏng)*.
3. **Kiểm chứng ModelSim (`<MSSV>_bai8_5.v` + `<MSSV>_tb_bai8_5.v`):** Dùng `$readmemh` nạp tệp hex vào ROM, kiểm tra đủ 16 địa chỉ đối chiếu với hàm tham chiếu `fn_golden_seg7`, đạt `0 Errors`.

---

### Phần B: Bài tập Nâng cao (Khuyến khích)

#### Bài 8.6: Hàm Đệ quy `function automatic` cho Dãy số Fibonacci *(Nâng cao — Không bắt buộc)*
1. Trong `<MSSV>_tb_bai8_6.v`, viết hàm **`function automatic integer`** *(lưu ý: đệ quy chỉ dùng trong mô phỏng Testbench; không dùng làm kỹ năng thiết kế RTL tổng hợp bắt buộc vì công cụ tổng hợp có giới hạn chặt chẽ về khai triển đệ quy)*:
   - Nếu $D_1$ **chẵn**: tính số Fibonacci thứ $n$ (`fn_fibo(n)`).
   - Nếu $D_1$ **lẻ**: tính tổng bình phương đệ quy $S(n) = 1^2 + 2^2 + \dots + n^2$ (`fn_sum_sq(n)`).
2. Kiểm tra tự động trên các giá trị $n \in [0 .. (6 + D_0 \bmod 4)]$, đối chiếu hàm đệ quy với vòng lặp tham chiếu, xác nhận `PASS`.

#### Bài 8.7: Chứng minh Tác vụ `static` vs `automatic` qua `fork..join`
1. Sử dụng đúng khung thân `task` ghi biến cục bộ **trước** trễ và đọc lại **sau** trễ để hiện rõ xung đột vùng nhớ tĩnh:
   ```verilog
   task [automatic] run_delay;
       input  integer id, dly;
       output integer out_val;
       integer local_tmp;
       begin
           local_tmp = id * 10; // Ghi truoc tre
           #(dly);
           out_val = local_tmp; // Doc lai sau tre
       end
   endtask
   ```
2. Mô phỏng 3 luồng song song trong `fork ... join` gọi đồng thời với độ trễ khác nhau: luồng 1 (`id=1`, trễ `(D_2 + 3) ns`), luồng 2 (`id=2`, trễ `(D_1 + 1) ns`), luồng 3 (`id=3`, trễ `(D_0 + 2) ns`).
3. Chạy cả hai phiên bản `static` và `automatic`: đối với bản `static`, in Transcript và phân tích nguyên nhân xung đột ghi đè `local_tmp` (không bắt buộc một giá trị cố định vì thứ tự lập lịch phụ thuộc simulator); đối với bản `automatic`, kiểm tra tự động bằng `err_cnt` bảo toàn đúng 3 giá trị độc lập `(10, 20, 30)`.

#### Bài 8.8 (Phần 8.8a & 8.8b): Thống kê Sinh số Ngẫu nhiên & Đối chiếu Độ phân giải Thời gian *(Nâng cao — 45 phút)*
- **Phần 8.8a — Thống kê phân bố `{$random(seed)} % N_MOD` và `$value$plusargs`:** Đặt mầm cá nhân mặc định `SEED_INIT = 32'h0000_0000 + D_2*100 + D_1*10 + D_0 + 1` (hỗ trợ ghi đè lúc chạy qua `$value$plusargs("SEED=%d", seed)`) và `N_MOD = 5 + (D_0 % 5)`. Giải thích trên giấy vì sao `{$random(seed)} % N_MOD` luôn nằm trong `[0 .. N_MOD - 1]` (và lưu ý khả năng có *modulo bias*); chạy 1000 mẫu trên ModelSim, xác nhận toàn bộ mẫu thuộc `[0 .. N_MOD - 1]` và thống kê tần suất từng giá trị (không bắt buộc mọi giá trị đều phải xuất hiện).
- **Phần 8.8b — Đối chiếu `$time`, `$realtime` và `$timeformat`:** Dùng `` `timescale 1ns/1ps `` và `$timeformat(-9, 2, " ns", 10);`, tạo các bước trễ lẻ `#4.35`, `#11.30` (tổng `15.65 ns`), in đối chiếu `$time` (làm tròn số nguyên `16`) với `$realtime` (`15.65`).

#### Bài 8.9: Kiểm thử Hướng tệp (`$fopen` / `$fscanf` / `$fdisplay`) cho Bộ đếm *(Nâng cao — 60 phút)*
Kế thừa `counter_updn_mod_n` từ Chương 6 với `MOD_N = 8 + D_1` ($\in [8..17]$) và độ rộng thanh ghi **`W = $clog2(MOD_N)`** (hoặc cố định `W = 5` — vì khi `D_1 = 9` thì `MOD_N = 17` và `MAX_VAL = 16` sẽ bị tràn về `0` nếu để mặc định `W = 4`):
1. Chuẩn bị tệp văn bản `<MSSV>_cmd.txt` gồm 20 dòng lệnh có dạng `<en> <up_dn> <cycles>` (quy ước rõ: khi `en = 0` bộ đếm giữ nguyên giá trị; khi `cycles = 0` bỏ qua không chờ cạnh clock; `o_tick` là xung tổ hợp báo đạt giá trị biên khi `en = 1`).
2. **Làm trên giấy A4:** Vẽ lưu đồ khối vòng lặp đọc tệp bằng `$fscanf`, giải thích điều kiện `if (scan_rc == 3)` và cách xử lý nếu gặp dòng sai định dạng (`scan_rc != 3` mà chưa tới EOF).
3. **Kiểm chứng ModelSim (`<MSSV>_tb_bai8_9.v`):** Đọc tệp lệnh, thực thi qua BFM task, xuất kết quả và cờ lỗi ra tệp `<MSSV>_counter_report.txt` bằng `$fdisplay` / `$fclose`.

#### Bài 8.10: Đóng gói Thư viện BFM Task cho Thanh ghi dịch Đa năng
Kế thừa module `shift_reg_univ #(.W(8))` từ Chương 6:
1. Xây dựng bộ BFM 3 task: `reset_shreg`, `parallel_load`, và `serial_shift_byte`.
2. **Làm trên giấy A4:** Vẽ giản đồ thời gian chi tiết của 1 khung `serial_shift_byte` khi nạp byte cá nhân `{D_2[3:0], D_0[3:0]}` (ghi rõ thứ tự bit truyền/dịch phải LSB-first qua `o_ser_right_out` hay dịch trái MSB-first qua `o_ser_left_out` và thời điểm lấy mẫu từng bit).
3. **Kiểm chứng ModelSim (`<MSSV>_tb_bai8_10.v`):** Chạy 20 lượt gọi BFM task với dữ liệu ngẫu nhiên; bảo đảm BFM quản lý rõ thời điểm gửi dữ liệu, thời điểm nhận dữ liệu, kiểm tra phản hồi, cơ chế **timeout** (tránh treo vô hạn) và báo lỗi (`err_cnt`), kiểm tra bit ra khớp 100% dữ liệu nạp trước đó.

---

### Phần C: Câu hỏi Phân tích mã nguồn và Suy luận Dạng sóng

#### Câu C8.1: Phân tích Sự khác biệt giữa Toán tử So sánh `!=` và `!==` trong Testbench *(Bắt buộc — 20 phút)*
Cho đoạn mã kiểm tra trong Testbench:
```verilog
reg [3:0] dut_out;
reg [3:0] exp_out;
initial begin
    dut_out = 4'b10xz;
    exp_out = 4'b1010;
    
    // Cách 1: Dùng toán tử logic !=
    if (dut_out != exp_out)
        $display("Cach 1: Phat hien sai!");
    else
        $display("Cach 1: Khong bao loi!");

    // Cách 2: Dùng toán tử case inequality !==
    if (dut_out !== exp_out)
        $display("Cach 2: Phat hien sai!");
    else
        $display("Cach 2: Khong bao loi!");
end
```
1. Phân tích kết quả in ra màn hình của Cách 1 và Cách 2 trong mô phỏng Verilog; giải thích rõ khi nào toán tử `!=` trả về `1'bx` và dự đoán kết quả nếu đổi `dut_out = 4'b00xz`.
2. Rút ra kết luận vì sao trong các khối Checker tự động của Testbench nên sử dụng toán tử `!==` thay vì `!=`.

#### Câu C8.2: Suy luận Dạng sóng và Trễ Pha Giao tiếp Bus trong Self-Checking Testbench *(Bắt buộc — 30 phút)*
Xét một BFM task điều khiển nút nhấn kích hoạt tính toán cho mạch tuần tự:
```verilog
task automatic drive_btn_pulse;
    begin
        @(negedge i_clk); // Moc T1: dung nut len 1
        i_exec_btn = 1'b1;
        @(negedge i_clk); // Moc T2 (da di qua canh len thu 1): ha nut xuong 0
        i_exec_btn = 1'b0;
    end
endtask
```
1. Giả sử DUT bên trong gồm một mạch phát hiện cạnh 2-FF (`edge_detector_2ff`) nối tiếp một tầng thanh ghi ngõ ra đồng bộ (*Output Register*). Hãy vẽ giản đồ thời gian chi tiết thể hiện tín hiệu `i_clk`, `i_exec_btn`, ngõ ra tầng 1 `r_d1`, ngõ ra tầng 2 `r_d2`, xung cạnh lên `w_rise`, và thời điểm thanh ghi ngõ ra cập nhật kết quả mới.
2. Từ giản đồ thời gian trên, phân biệt rõ mốc đếm cạnh:
   - Toàn bộ quá trình từ lúc nút nhấn `i_exec_btn = 1` bắt đầu được lấy mẫu cho tới khi thanh ghi ngõ ra cập nhật mất tổng cộng **đúng 2 cạnh lên `posedge i_clk`** (cạnh lên thứ 1 nằm *bên trong* `drive_btn_pulse` khiến `r_d1 = 1, w_rise = 1`; cạnh lên thứ 2 diễn ra ngay sau khi `drive_btn_pulse` trả về khiến thanh ghi ngõ ra chốt kết quả mới).
   - Vì vậy, **sau khi `drive_btn_pulse` trả về**, Testbench chỉ cần đợi thêm **đúng 1 cạnh lên `posedge i_clk`** (cộng `#1`) là đọc được kết quả mới — giải thích vì sao đợi 2 cạnh lên *sau khi task trả về* sẽ bị dư 1 chu kỳ.
