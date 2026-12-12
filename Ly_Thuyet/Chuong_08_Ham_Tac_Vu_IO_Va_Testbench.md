# Chương 8. Hàm, Tác vụ, Giao tiếp Tệp và Kỹ thuật viết Testbench Chuyên nghiệp

> **Mục tiêu Chương 8:** Sau khi hoàn thành chương này, người học có thể:
> 1. Cách đóng gói logic lặp lại bằng **Hàm (`function`)** (gồm **Hàm tổ hợp RTL** và **Hàm hằng — *Constant Function*** tính tham số lúc biên dịch) và **Tác vụ (`task`)** theo chuẩn **Verilog-2001 (IEEE 1364-2001)**; phân biệt rạch ròi cơ chế **`static`** và **`automatic`** khi chạy song song hoặc đệ quy.
> 2. Áp dụng các nhóm **Tác vụ và Hàm hệ thống (*System Tasks & System Functions*)**: điều khiển luồng in **`$display` / `$write` / `$strobe` / `$monitor`**, điều khiển phiên mô phỏng **`$stop` / `$finish`**, đo và định dạng thời gian **`$time` / `$realtime` / `$timeformat`**, sinh số giả ngẫu nhiên **`$random`**, tách bạch với các hàm mở rộng của **SystemVerilog**.
> 3. Sử dụng thuần thục giao tiếp tệp **File I/O** (**`$readmemh` / `$readmemb`**, **`$fopen` / `$fclose` / `$fscanf` / `$fdisplay` / `$fstrobe`**) để nạp vector kiểm thử từ ngoài và xuất báo cáo kiểm chứng tự động.
> 4. Xây dựng hoàn chỉnh **Testbench tự kiểm tra (*Self-Checking Testbench*)** chuyên nghiệp gồm 5 khối chức năng (**Stimulus Generator**, **BFM Task**, **DUT**, **Golden Reference Model**, **Scoreboard / Checker**) áp dụng kiểm chứng tự động hệ thống **MCU ALU Tuần tự Chương 6**, đạt `0 Errors, 0 Warnings` trên **ModelSim**.


> **Thời lượng dự kiến:** **4 giờ lên lớp / 8 giờ tự học** *(trong khung 40 giờ lý thuyết toàn học phần; trọng tâm `function`/`task`, File I/O và Self-Checking Testbench)*.
---

## 8.1. Đóng gói Logic với Hàm (function) và Hàm hằng (Constant Function)

> **Mục tiêu:** Giải thích và vận dụng cú pháp chuẩn IEEE 1364-2001 của hàm tổ hợp, quy tắc 0 đơn vị thời gian mô phỏng và ứng dụng Constant Function tính toán độ rộng bus tham số hóa.

Khi thiết kế các mạch số quy mô lớn hoặc xây dựng kịch bản kiểm thử lặp lại nhiều lần, việc sao chép cùng một đoạn mã làm mã nguồn cồng kềnh và dễ phát sinh lỗi khi chỉnh sửa. Verilog cung cấp cơ chế đóng gói mã dùng lại qua từ khóa **`function`** (*Hàm*).

Một **`function`** trong **Verilog-2001** hoạt động như một khối tính toán thuần tổ hợp, trả về **duy nhất một giá trị** ngay tại thời điểm gọi (**0 đơn vị thời gian mô phỏng**):
- **Cấm hoàn toàn lệnh thời gian:** Không được chứa `#delay`, `@(event)`, `wait` và **không được gọi bất kỳ `task` nào** (nhưng được phép gọi một `function` khác).
- **Cổng truyền vào:** Phải có ít nhất một ngõ vào (`input`), **không được khai báo `output` hay `inout`** trong chuẩn Verilog-2001. Giá trị trả về được gán trực tiếp vào chính **tên hàm** (`<ten_ham> = <bieu_thuc>;`), không dùng từ khóa `return` của SystemVerilog.
- **Khả năng tổng hợp:** Công cụ tổng hợp dịch `function` tổ hợp thành mạch logic tương đương (không chứa phần tử nhớ), hoặc tính toán thành **hằng số ngay lúc biên dịch** (**Constant Function**) khi truyền tham số tĩnh `parameter`.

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

Module `rom_lut_const_fn` sử dụng tham số cổng `ADDR_W = (DEPTH > 1) ? $clog2(DEPTH) : 1` (tránh gọi hàm người dùng trước khi khai báo trong danh sách cổng ANSI) và minh họa **Constant Function** `clog2_v2001` cùng hàm tổ hợp `fn_parity_even`:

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

> [!NOTE]
> **Góc Vi Mạch (Chuẩn `$clog2` và Thứ tự Định nghĩa Hàm hằng):**
> 1. **Thống nhất chuẩn giáo trình (IEEE 1364-2001/2005):** Trong toàn bộ giáo trình (Chương 3, 4, 7, 8), sử dụng hàm hệ thống chuẩn **`$clog2`** (từ Verilog-2005, đã kiểm chứng biên dịch sạch `0 Errors, 0 Warnings` trên ModelSim 20.1 với cờ `-vlog01compat -lint`) cho danh sách cổng, và nhớ bảo vệ ca biên `$clog2(1) = 0`. Hàm tự viết `clog2_v2001` ở trên minh họa cách xây dựng một **Constant Function** tổng quát (hoặc dùng cho công cụ cũ trước chuẩn 2005).
> 2. **Tránh gọi hàm trước khi khai báo ở danh sách cổng ANSI:** Một số công cụ tổng hợp (như Quartus hoặc Vivado) từ chối cú pháp `input wire [clog2_v2001(DEPTH)-1:0] i_addr` nếu `clog2_v2001` mới được định nghĩa ở phần thân phía dưới. Khi cần dùng hàm hằng tự viết cho kích thước cổng, hãy truyền qua tham số `ADDR_W` (dùng `$clog2`), hoặc tách hàm vào tệp tiêu đề `` `include `` đặt trước / dùng khai báo cổng Non-ANSI.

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

Khác với `function`, một **`task`** (*Tác vụ*) có quyền **tiêu tốn thời gian mô phỏng** (`#delay`, `@(posedge i_clk)`, `wait`), hỗ trợ số lượng tùy ý cổng **`input`**, **`output`**, **`inout`** (hoặc không có cổng nào), và gọi được cả `function` lẫn `task` khác. Nhờ đặc tính này, trong thiết kế vi mạch, `task` là công cụ cốt lõi để viết **BFM (*Bus Functional Model*)** trong Testbench.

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

<p align="center"><img src="assets/ch08/fig08_01_function_vs_task.png" alt="Đối chiếu Hàm (function), Tác vụ (task) và cơ chế static vs automatic" width="780"/></p>
<p align="center"><em>Hình 8.1: Bảng đối chiếu đặc tính thực thi giữa <code>function</code> và <code>task</code> cùng cơ chế cấp phát bộ nhớ <code>static</code> vs <code>automatic</code> trong Verilog-2001.</em></p>

### Cơ chế cấp phát bộ nhớ: `static` (mặc định) vs `automatic`

Mặc định trong Verilog, mọi biến cục bộ và tham số bên trong `function` và `task` được cấp phát kiểu **`static`** (dùng chung một vùng nhớ tĩnh duy nhất suốt phiên mô phỏng). Điều này gây lỗi nghiêm trọng trong hai tình huống:
1. **Gọi một `task` đồng thời từ hai luồng `fork ... join`:** Nếu luồng thứ nhất đang chờ `#delay`, luồng thứ hai được kích hoạt và **ghi đè lên biến nội bộ** của luồng thứ nhất.
2. **Hàm đệ quy (*Recursive Function*):** Hàm tự gọi lại chính nó (như tính giai thừa `fn_factorial(n)`).

Chuẩn **Verilog-2001** bổ sung từ khóa **`automatic`** để cấp phát vùng nhớ riêng trên ngăn xếp (*stack*) cho mỗi lần gọi:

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
        out_val = local_tmp; // Được bảo vệ an toàn trên stack riêng!
    end
endtask
```

| Tiêu chí đối chiếu | `function` | `task` |
| :--- | :--- | :--- |
| **Thời gian thực thi** | **0 đơn vị thời gian mô phỏng** (cấm `#`, `@`, `wait`) | Cho phép tiêu tốn thời gian mô phỏng (`#`, `@`, `wait`) |
| **Cổng tham số** | Tối thiểu 1 `input`; không có `output`/`inout` (V2001) | Tùy ý số lượng `input`, `output`, `inout` |
| **Giá trị trả về** | Đúng 1 giá trị thông qua tên hàm | Nhiều giá trị thông qua các đối số `output`/`inout` |
| **Khả năng lồng gọi** | Chỉ gọi được `function` khác | Gọi được cả `function` và `task` khác |
| **Khả năng tổng hợp RTL** | Tổng hợp được (thành mạch tổ hợp hoặc hằng) | `task` không chứa điều khiển thời gian (`#`/`@`/`wait`) có thể tổng hợp được; thực tế chủ yếu dùng viết BFM trong Testbench |

<p align="center"><em>Bảng 8.1: Đối chiếu đặc điểm thực thi và khả năng tổng hợp giữa <code>function</code> và <code>task</code>.</em></p>

> [!NOTE]
> **Góc Vi Mạch:**
> Trong các Testbench phức tạp có nhiều luồng phát dữ liệu song song (*multi-threaded verification*), luôn khai báo `task automatic` cho mọi BFM task để các luồng độc lập không ghi đè vùng nhớ biến nội bộ của nhau. Tuy nhiên, cần lưu ý một đặc điểm khi gỡ lỗi: các biến cục bộ của `task automatic` được cấp phát động trên ngăn xếp nên **không hiển thị được trực tiếp trong cửa sổ Wave** và **không thể truy cập từ ngoài bằng tên phân cấp**.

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

<p align="center"><img src="assets/ch08/fig08_02_display_strobe_monitor_timeline.png" alt="So sánh thời điểm thực thi của display, strobe và monitor trong Event Queue" width="780"/></p>
<p align="center"><em>Hình 8.2: Sự khác biệt về thời điểm lấy mẫu giá trị giữa <code>$display</code> (tại vùng Active) và <code>$strobe</code> / <code>$monitor</code> (tại vùng Monitor cuối bước thời gian).</em></p>

- **`$display(...)` / `$write(...)`:** Thực thi tức thì ngay khi gặp lệnh ở vùng **`Active`**. `$display` tự xuống dòng còn `$write` in nối tiếp trên cùng dòng. Nếu đặt ngay sau một phép gán không chặn (`r_b <= r_a + 1;`), `$display` sẽ in ra **giá trị CŨ** của `r_b` vì vùng **`NBA Update`** chưa chạy.
- **`$strobe(...)`:** Đợi đến cuối bước thời gian hiện tại (sau khi mọi phép gán `<=` và logic tổ hợp đã lắng xuống ổn định ở vùng **`Monitor`**) mới lấy giá trị và in ra đúng **1 lần duy nhất**.
- **`$monitor(...)`:** Hoạt động như `$strobe` tự động: theo dõi danh sách tín hiệu suốt phiên mô phỏng và tự động in mỗi khi bất kỳ tín hiệu nào trong danh sách thay đổi. **Tại một thời điểm chỉ có duy nhất một `$monitor` hoạt động** — gọi `$monitor` mới sẽ tự động ghi đè và vô hiệu hóa `$monitor` cũ.
- **`$stop` vs `$finish`:** `$stop` tạm dừng mô phỏng (như đặt điểm ngắt để quan sát dạng sóng); `$finish` kết thúc hoàn toàn phiên mô phỏng và thoát khỏi trình mô phỏng.

| Mã định dạng | Ý nghĩa hiển thị | Mã định dạng | Ý nghĩa hiển thị |
| :---: | :--- | :---: | :--- |
| `%b` / `%B` | Số nhị phân (`0`, `1`, `x`, `z`) | `%t` / `%T` | Thời gian theo cấu hình `$timeformat` |
| `%d` / `%D` | Số thập phân (`%0d` bỏ khoảng trắng thừa) | `%c` / `%C` | Ký tự ASCII 8-bit |
| `%h` / `%x` | Hệ thập lục phân (`%0h` in gọn) | `%s` / `%S` | Chuỗi ký tự lưu trong thanh ghi |
| `%o` / `%O` | Hệ bát phân (Octal) | `%m` / `%M` | Tên phân cấp module hiện tại |

<p align="center"><em>Bảng 8.2: Các mã định dạng chuỗi chuẩn dùng với <code>$display</code>, <code>$strobe</code> và <code>$monitor</code>.</em></p>

> [!NOTE]
> **Góc Vi Mạch:**
> Khi cần in kết quả của các Flip-Flop ngay tại cạnh xung nhịp `posedge clk`, luôn dùng `$strobe` thay vì `$display`. `$strobe` bảo đảm mọi giá trị in ra là giá trị mới đã được cập nhật ổn định sau vùng NBA Update.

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

<p align="center"><img src="assets/ch08/fig08_03_random_and_timeformat.png" alt="Cách dùng random có dấu hoặc không dấu và bộ hàm thời gian time, realtime, timeformat" width="780"/></p>
<p align="center"><em>Hình 8.3: Cách ép kiểu không dấu cho <code>$random(seed)</code> và sự khác nhau giữa <code>$time</code> (làm tròn số nguyên) với <code>$realtime</code> (giữ phần lẻ thực).</em></p>

### 8.4.1. Nhóm đo Thời gian (`$time`, `$realtime`, `$timeformat`)
- **`$time`:** Trả về thời gian mô phỏng dạng **số nguyên 64-bit** làm tròn theo đơn vị định mức `` `timescale `` (ví dụ tại `12.35 ns`, `$time` trả về `12`).
- **`$realtime`:** Trả về thời gian dạng **số thực (`real`)** giữ nguyên độ phân giải lẻ (`12.35`).
- **`$timeformat(units, precision, suffix, min_width)`:** Cấu hình chuẩn định dạng cho mã `%t`. Ví dụ `$timeformat(-9, 2, " ns", 10)` quy định đơn vị 10⁻⁹ s (`ns`), 2 chữ số thập phân sau dấu phẩy, chuỗi hậu tố `" ns"`, và độ rộng cột tối thiểu 10 ký tự.

### 8.4.2. Sinh số giả ngẫu nhiên `$random([seed])`
- Trả về số nguyên **32-bit có dấu** (nằm trong khoảng $[-2^{31} .. +2^{31}-1]$). Khi truyền biến `integer seed`, hàm tự động cập nhật `seed` sau mỗi lần gọi; do đó **chỉ gán giá trị mầm `seed` một lần duy nhất trước vòng lặp**.
- Vì `$random` là số có dấu, biểu thức `$random(seed) % N` cho kết quả có thể âm. Để thu được số ngẫu nhiên **không dấu trong đoạn `[0 .. N-1]`**, sử dụng toán tử ghép bit: **`{$random(seed)} % N`**.

| Nhóm chức năng | Chuẩn Verilog-2001 / 2005 (IEEE 1364) | Mở rộng SystemVerilog (IEEE 1800) |
| :--- | :--- | :--- |
| **Toán học & Độ rộng** | `$clog2(v)` (từ 2005), `$pow`, `$sqrt`, `$sin`, `$cos` | `$bits(expr)`, `$countones(v)`, `$onehot(v)` |
| **Chuyển đổi kiểu** | `$rtoi(r)`, `$itor(i)`, `$realtobits(r)`, `$sscanf(...)` | `$sformatf(...)`, `$cast(...)`, kiểu `string` |
| **Sinh ngẫu nhiên** | `$random([seed])` (32-bit có dấu) | `$urandom()`, `$urandom_range(max, min)` |

<p align="center"><em>Bảng 8.3: Đối chiếu các hàm và tác vụ hệ thống cốt lõi giữa Verilog (IEEE 1364-2001/2005) và SystemVerilog (IEEE 1800).</em></p>

> [!NOTE]
> **Góc Vi Mạch:**
> Khi viết mã cho bộ Testbench cần độ tương thích cao trên các công cụ chỉ hỗ trợ chuẩn Verilog-2001, không nên dùng cú pháp `$urandom_range` hay khai báo `for (int i = 0; ...)` của SystemVerilog vì sẽ gây lỗi biên dịch nghiêm ngặt.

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

<p align="center"><img src="assets/ch08/fig08_04_file_io_readmemh_pipeline.png" alt="Quy trình nạp vector bằng readmemh hoặc fscanf và ghi log bằng fdisplay và fclose" width="780"/></p>
<p align="center"><em>Hình 8.4: Chu trình khép kín nạp vector từ tệp ngoài và xuất tệp báo cáo kiểm chứng trong Testbench.</em></p>

### 8.5.1. Nạp mảng vector nhanh với `$readmemh` và `$readmemb`

Hai tác vụ **`$readmemh("<tep>", <mang>)`** (đọc số Hex) và **`$readmemb(...)`** (đọc số nhị phân) nạp dữ liệu từ tệp văn bản vào mảng nhớ `reg [W-1:0] mem [0:N-1];`. Có thể gom cả đầu vào kích thích lẫn kết quả mong đợi vào từng dòng của tệp hex:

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

### 8.5.2. Thao tác tệp định dạng với `$fopen`, `$fscanf`, `$fdisplay`, `$fclose`

- **Mở tệp:** `fd = $fopen("<ten_tep>", "<mode>");` (`"w"` tạo mới để ghi, `"r"` mở để đọc, `"a"` ghi nối tiếp). Trả về bộ mô tả tệp `integer fd`. Nếu `fd == 0` nghĩa là mở tệp thất bại.
- **Ghi tệp:** `$fdisplay(fd, ...)`, `$fstrobe(fd, ...)`, `$fwrite(fd, ...)` ghi dữ liệu ra tệp tương ứng.
- **Đọc định dạng:** `scan_rc = $fscanf(fd, "<dinh_dang>", bien1, ...);` kết hợp kiểm tra cuối tệp `$feof(fd)` (`while (!$feof(fd))`).
- **Đóng tệp:** nên đóng tệp tường minh bằng `$fclose(fd);` khi kết thúc để dữ liệu trong bộ đệm được ghi đầy đủ xuống đĩa cứng.

> [!NOTE]
> **Góc Vi Mạch:**
> Luôn kiểm tra giá trị trả về của `$fscanf` (ví dụ `if (scan_rc == 3)`) bên trong vòng lặp `while (!$feof(fd))`. Điều này giúp tránh hiện tượng đọc lặp lại dòng cuối cùng khi tệp văn bản có ký tự xuống dòng thừa ở cuối.

> [!TIP]
> **Ô Tự Kiểm Tra 8.5:**
> 1. Điểm khác biệt giữa hai tác vụ `$readmemh` và `$readmemb` là gì?
> 2. Tại sao nên gọi câu lệnh `$fclose(fd)` trước khi kết thúc phiên mô phỏng bằng `$finish`?
>
> *Đáp án gợi ý:*
> 1. `$readmemh` đọc dữ liệu biểu diễn ở hệ **thập lục phân (Hex)**, còn `$readmemb` đọc dữ liệu ở hệ **nhị phân (Binary)** để nạp trực tiếp vào mảng bộ nhớ `reg`.
> 2. Để hệ điều hành xả toàn bộ bộ đệm ghi (*flush buffer*) xuống tệp đĩa và giải phóng bộ mô tả tệp an toàn, tránh mất các dòng báo cáo cuối khi phiên mô phỏng đóng đột ngột.

---

## 8.6. Phương pháp Xây dựng Self-Checking Testbench Chuẩn Công nghiệp

> **Mục tiêu:** Áp dụng thành công kiến trúc 5 khối chức năng của Self-Checking Testbench và quy tắc so sánh tuyệt đối với toán tử !== để phát hiện lỗi logic và giá trị bất định.

#### Ví dụ 8.4: Xây dựng Testbench tự kiểm tra hoàn chỉnh cho hệ thống MCU ALU Tuần tự quét 3 LED 7 đoạn

Mã nguồn trong tệp `tb_ex04_self_checking_mcu_alu.v`.

<p align="center"><img src="assets/ch08/fig08_05_self_checking_tb_architecture.png" alt="Kiến trúc Self-Checking Testbench hoàn chỉnh kiểm chứng MCU ALU Tuần tự" width="780"/></p>
<p align="center"><em>Hình 8.5: Sơ đồ 5 khối của Self-Checking Testbench kiểm chứng toàn diện lõi MCU ALU Tuần tự Chương 6.</em></p>

Một **Self-Checking Testbench** chuyên nghiệp gồm 5 khối chức năng liên hoàn:
1. **Bộ tạo Xung nhịp & Reset (`reset_dut`):** Cấp xung nhịp liên tục `forever #5 i_clk = ~i_clk;` và tác vụ reset hệ thống đồng bộ tại `@(negedge i_clk)`.
2. **Bộ sinh kích thích lai ghép (*Hybrid Stimulus Generator*) & Tham số hóa lúc chạy (`$value$plusargs`):**
   - **Pha A (Ca biên có chủ đích):** Nạp từ tệp hex bằng `$readmemh`, bao phủ các trường hợp góc như tràn số, mượn âm, chia cho 0.
   - **Pha B (Ngẫu nhiên có kiểm soát):** Sinh hàng loạt vector qua `{$random(seed)}` quét rộng không gian ngõ vào.
   - **Đổi tham số lúc chạy hồi quy (`$value$plusargs` — chuẩn Verilog-2001):** Trong `tb_ex04_self_checking_mcu_alu.v`, sử dụng `if ($value$plusargs("SEED=%d", seed))` và `if ($value$plusargs("N_RAND=%d", n_rand))` cho phép chạy nhiều đợt hồi quy với hạt giống và số ca khác nhau (ví dụ `vsim +SEED=2027 +N_RAND=200 ...`) mà không cần sửa hay biên dịch lại mã nguồn.
3. **BFM Task (`drive` & `run_and_check_case`):** Đóng gói giao thức điều khiển chân phần cứng theo **quy tắc tránh Race ở cạnh xuống** (đã được thiết lập từ Mục 2.7.3 và Mục 6.2): cấp dữ liệu ở `@(negedge i_clk)`, nhấn nút điều khiển, đợi đúng số chu kỳ trễ theo đặc tả phần cứng rồi mới đọc mẫu sau `#1`.
4. **Mô hình tham chiếu chuẩn độc lập (*Independent Golden Reference Model*):** Viết các hàm `function` độc lập trong Testbench (`fn_golden_alu`, `fn_golden_bin2bcd`, `fn_golden_seg7`) tính toán giá trị ngõ ra kỳ vọng từ ngõ vào. *(Lưu ý quan trọng: khác với Testbench ở Chương 6 vốn tái sử dụng chính module RTL `mcu_alu_display_3digit_top` của Chương 5 làm tham chiếu — dễ mắc lỗi đồng thời cùng nguồn mã (*common-mode bug*) — mô hình tham chiếu ở đây được viết độc lập hoàn toàn với RTL của DUT.)*
5. **Bộ kiểm tra, Đếm Độ phủ (*Functional Coverage*) & Báo cáo (`Scoreboard / Checker`):**
   - Sử dụng toán tử so sánh tuyệt đối **`!==`** để bắt mọi bit `X` hoặc `Z`, cộng dồn `err_cnt`.
   - **Đếm độ phủ chức năng:** Ví dụ 8.4 mặc định chạy 72 ca (8 ca biên + 64 ca ngẫu nhiên), đồng thời đếm mảng `cov_op[0:7]` bảo đảm bao phủ đủ **8/8 mã lệnh ALU (`OpCov = 8/8`)** trên cả hai chế độ Hex/BCD (khi cần phủ sâu hơn, tăng `+N_RAND`).
   - Kết thúc bằng **một dòng tổng kết `PASS` / `FAIL` duy nhất** kèm **Watchdog Timeout** (`fork ... join` + `disable`, đã giới thiệu ở Mục 5.3) để chống treo khi chạy hồi quy tự động.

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

> [!NOTE]
> **Góc Vi Mạch:**
> Trong Verilog, toán tử so sánh logic `!=` sẽ trả về `1'bx` nếu một trong hai toán hạng chứa bit `x` hoặc `z`, khiến câu lệnh `if (a != b)` bị coi là sai và bỏ qua lỗi! Toán tử so sánh tuyệt đối `!==` (*Case Inequality*) so sánh chính xác cả 4 giá trị (`0`, `1`, `x`, `z`), bảo đảm phát hiện mọi trạng thái lỗi chưa khởi tạo.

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

Kịch bản `run_all_ch08.do` biên dịch nghiêm ngặt với `vlog -vlog01compat -lint` và thực thi lần lượt 4 Testbench:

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

- **Hàm (`function`) thuần tổ hợp:** Thực thi trong 0 đơn vị thời gian, không chứa `#`, `@`, `wait`, trả về đúng một giá trị bằng cách gán vào tên hàm; dùng tốt cho logic lặp lại và hàm hằng.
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
| **Xây dựng tại Chương 8** | `ex01_functions_and_tasks.v`, `ex02_display_strobe_random_time.v`, `ex03_file_io_and_readmem.v`, `tb_ex04_self_checking_mcu_alu.v`, `alu_corner_cases.hex`, `vectors_ch08.hex` | Đóng gói kiến trúc Testbench 5 khối chuẩn công nghiệp (Generator, BFM Task, DUT, Golden Reference, Scoreboard) và bộ sinh vector tệp `.hex` |
| **Tái sử dụng ở chương sau** | Khung Self-Checking Testbench, BFM Task & quy ước `$timeformat` | Áp dụng trực tiếp để kiểm chứng toàn bộ khối Pipelining, CDC 2-FF và hệ thống Capstone đa miền clock ở **Chương 9** và các tập bài tập kiểm chứng |

---

> **Học liệu đi kèm Chương 8:**  
> - **Bài tập chương:** [`Bai_Tap/Bai_Tap_Chuong_08.md`](../Bai_Tap/Bai_Tap_Chuong_08.md)  
> - **Slide bài giảng:** [`Slide_Chuong_08_Ham_Tac_Vu_IO_Va_Testbench.pptx`](../Slide_Bai_Giang/Slide_Chuong_08_Ham_Tac_Vu_IO_Va_Testbench.pptx) · [Bản Markdown](../Slide_Bai_Giang/Slide_Chuong_08_Ham_Tac_Vu_IO_Va_Testbench.md)
