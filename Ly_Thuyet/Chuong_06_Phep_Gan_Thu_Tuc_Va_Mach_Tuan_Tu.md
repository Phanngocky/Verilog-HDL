# Chương 6. Phép gán thủ tục và Thiết kế Mạch Tuần tự chuẩn Vi mạch

> **Mục tiêu Chương 6:** Sau khi hoàn thành chương này, người học có thể:
> 1. Bản chất thực thi của phép gán chặn **Blocking Assignment (`=`)** và phép gán không chặn **Non-blocking Assignment (`<=`)** trong **Hàng đợi Sự kiện Phân tầng (*Stratified Event Queue*)**; lý giải nguyên nhân **Race Condition** (*điều kiện tranh chấp thời gian*) và giải thích và áp dụng **5 Nguyên tắc Thiết kế Chuẩn mực (Design Guidelines)** viết mã **RTL** (*Register Transfer Level*).
> 2. Phương pháp nhận diện và loại bỏ bốn lỗi tổng hợp kinh điển bên trong khối `always`: **Unintentional Latch** (*chốt mức ngoài ý muốn*), **Combinational Loop** (*vòng lặp tổ hợp*), **Multi-driver** (*đa nguồn lái*) và sai lệch mô phỏng từ chỉ dẫn `full_case` / `parallel_case`.
> 3. Cấu trúc chuẩn hóa của các phần tử nhớ cơ bản (**D-Latch**, **D-FF**, **D-FF có Enable**, **T-FF**, **JK-FF**) cùng ba chiến lược **Reset** trong vi mạch (**Synchronous Reset**, **Asynchronous Reset**, và cầu **Async-Assert, Sync-Release Reset Bridge**).
> 4. Thiết kế thư viện mạch tuần tự chuẩn công nghiệp gồm **Thanh ghi dịch (SISO/SIPO/PISO/PIPO)**, **Bộ đếm Up/Down Modulo-N xuất xung `tick`**, **Mạch phát hiện cạnh 2-FF (*Edge Detector*)**, và nâng cấp hệ thống **MCU ALU Tuần tự có Thanh ghi ngõ ra đồng bộ (*Output Register*) và Quét 3 LED 7 đoạn**, kiểm chứng đạt `0 Errors, 0 Warnings` trên **ModelSim**.


> **Thời lượng dự kiến:** **6 giờ lên lớp / 12 giờ tự học** *(trong khung 40 giờ lý thuyết toàn học phần — chương trọng tâm về Blocking/Non-blocking, Reset và Thư viện mạch tuần tự)*.
---

## 6.1. Phép gán Blocking và Non-blocking trong Stratified Event Queue

> **Mục tiêu:** Giải thích và vận dụng cơ chế phân tầng sự kiện giữa vùng Active và NBA Update, phân biệt rạch ròi thời điểm đánh giá biểu thức và thời điểm cập nhật biến của hai phép gán thủ tục.

Ở Chương 5, đã dùng khối `always @(*)` cho mạch tổ hợp. Sang mạch tuần tự có xung nhịp đồng bộ (`posedge i_clk`), việc chọn đúng toán tử gán bên trong khối `always` quyết định sự tương khớp giữa kết quả mô phỏng trên **ModelSim** với sơ đồ mạch phần cứng sau tổng hợp (**Synthesis**) trên **ASIC** (*Application-Specific Integrated Circuit*) hoặc **FPGA** (*Field-Programmable Gate Array*).

Trong khối thủ tục `always` và `initial`, **Verilog** cung cấp hai phép gán:
- **Phép gán chặn — *Blocking Assignment* (`=`):** Đánh giá vế phải (**RHS** — *Right-Hand Side*) và cập nhật ngay lập tức vào biến vế trái (**LHS** — *Left-Hand Side*) tại vùng **`Active`** của **Stratified Event Queue** trước khi câu lệnh kế tiếp trong cùng khối được thực thi. Quá trình này "chặn" các câu lệnh phía sau cho đến khi phép gán hoàn tất.
- **Phép gán không chặn — *Non-blocking Assignment* (`<=`):** Tại vùng **`Active`**, trình mô phỏng tính giá trị của toàn bộ các biểu thức **RHS** và lưu tạm vào bộ nhớ đệm mà **chưa cập nhật vào LHS**; câu lệnh kế tiếp vẫn được chuyển sang xử lý ngay mà không bị chặn. Khi hàng đợi `Active` cạn, trình mô phỏng chuyển sang vùng **`NBA Update`** (*Non-Blocking Assign Update*) để cập nhật đồng loạt toàn bộ các biến **LHS**. *(Đồng bộ với Mục 3.7: ngay sau khi vùng `NBA Update` cập nhật LHS, mọi mạch tổ hợp `assign` / `always @(*)` nhạy với các biến vừa đổi đó sẽ lập tức được xếp lịch quay lại **một vòng `Active` kế tiếp trong cùng mốc thời gian `t`** trước khi kết thúc tại vùng `Monitor Events` như `$strobe`.)*

<p align="center"><img src="assets/ch06/fig06_blocking_vs_nba_queue.png" alt="Lộ trình thực thi Blocking (=) và Non-blocking (<=) trong Stratified Event Queue" width="780"/></p>
<p align="center"><em>Sơ đồ cơ chế hai pha đọc–ghi của phép gán Blocking (<code>=</code>) và Non-blocking (<code>&lt;=</code>) giữa vùng Active và vùng NBA Update tại cùng mốc thời gian <code>t</code> (minh họa tổng quát trước khi phân tích Race Condition ở Hình 6.1).</em></p>

| Tiêu chí | Phép gán Blocking (`=`) | Phép gán Non-blocking (`<=`) |
| :--- | :--- | :--- |
| **Vùng thực thi cập nhật** | Vùng `Active` ngay tức thì | Vùng `NBA Update` (trước khi quay lại `Active` cho mạch tổ hợp nếu cần) |
| **Thời điểm có giá trị mới** | Tức thì, câu lệnh sau đọc giá trị mới | Trì hoãn, các câu lệnh song song đọc giá trị cũ |
| **Khuyến nghị dùng cho** | Mạch tổ hợp (`always @(*)`) | Mạch tuần tự (`always @(posedge i_clk)`) và D-Latch cố ý |
| **Lưu ý phần cứng** | *Loại phần cứng (tổ hợp hay Flip-Flop) do danh sách độ nhạy quyết định, không phải do dấu `=` hay `<=` (như Ví dụ 6.1(a) dùng `=` trong `always @(posedge i_clk)` vẫn tạo Flip-Flop).* | *Đảm bảo hành vi đồng bộ hai pha đọc–ghi trùng khớp giữa mô phỏng và phần cứng thật.* |

<p align="center"><em>Bảng 6.1: Đối chiếu hành vi thực thi và phạm vi khuyến nghị giữa phép gán Blocking (<code>=</code>) và Non-blocking (<code>&lt;=</code>).</em></p>

<p align="center"><img src="assets/ch06/fig06_01_event_queue_blocking_vs_nba.png" alt="Cơ chế Blocking và Non-blocking trong Stratified Event Queue" width="780"/></p>
<p align="center"><em>Hình 6.1: Lộ trình thực thi của phép gán Blocking (<code>=</code>) ở vùng Active so với Non-blocking (<code>&lt;=</code>) tách hai pha đọc-ghi qua vùng NBA Update.</em></p>

> [!NOTE]
> **Góc Vi Mạch:**
> Trong ngôn ngữ lập trình phần mềm (C/C++, Python), mọi dòng lệnh được thực thi tuần tự tuyến tính. Người mới học thường mang tư duy phần mềm này vào Verilog và lạm dụng phép gán `=`, dẫn đến việc trình mô phỏng hành xử như một bộ xử lý tuần tự thay vì một hệ thống phần cứng song song. Phép gán `<=` phản ánh chính xác bản chất vật lý của các Flip-Flop: tại cạnh xung nhịp, tất cả các tầng thanh ghi đồng thời chốt dữ liệu ngõ vào hiện có trước khi dữ liệu mới kịp lan truyền tới ngõ ra.

> [!TIP]
> **Ô Tự Kiểm Tra 6.1:**
> 1. Khi thực thi câu lệnh `q <= d;`, giá trị biểu thức `d` được tính toán tại vùng sự kiện nào và biến `q` được cập nhật tại vùng sự kiện nào?
> 2. Phép gán nào chặn đứng việc thực thi câu lệnh kế tiếp cho đến khi biến vế trái nhận xong giá trị mới?
>
> *Đáp án gợi ý:*
> 1. Biểu thức vế phải `d` được đánh giá ở vùng **Active**; biến vế trái `q` được cập nhật đồng loạt ở vùng **NBA Update** của cùng bước thời gian.
> 2. Phép gán chặn (**Blocking Assignment `=`**), vì vế phải được tính và gán ngay vào vế trái trước khi chuyển sang dòng lệnh tiếp theo.

---

## 6.2. Phân tích Thực nghiệm Thanh ghi dịch và Hiện tượng Tranh chấp Thời gian (Race Condition)

> **Mục tiêu:** Giải thích nguyên nhân sai hỏng phần cứng khi dùng sai phép gán qua mô hình thanh ghi dịch 2 tầng và hiện tượng Race Condition giữa nhiều khối `always`.

#### Ví dụ 6.1: Phân tích thực nghiệm phép gán Blocking và Non-blocking trên thanh ghi dịch 2 tầng

Xét bài toán thiết kế thanh ghi dịch 2 tầng gồm hai Flip-Flop nối tiếp (`o_q2` nhận giá trị trước đó một chu kỳ của `o_q1`, `o_q1` nhận ngõ vào `i_d`). So sánh hai mô tả trong tệp `ex01_blocking_nba_race.v`:

```verilog
// (a) CACH VIET SAI: Dung Blocking (=) trong khoi always @(posedge i_clk)
module shift2_blocking_bad (
    input  wire i_clk, i_rst_n, i_d,
    output reg  o_q1, o_q2
);
    always @(posedge i_clk or negedge i_rst_n) begin
        if (!i_rst_n) begin
            o_q1 <= 1'b0;
            o_q2 <= 1'b0;
        end else begin
            o_q1 = i_d;   // Cap nhat ngay o_q1 bang i_d trong vung Active
            o_q2 = o_q1;  // Doc ngay gia tri MOI cua o_q1 -> o_q2 cung lay i_d!
        end
    end
endmodule

// (b) CACH VIET CHUAN: Dung Non-blocking (<=) trong khoi tuan tu
module shift2_nonblocking_good (
    input  wire i_clk, i_rst_n, i_d,
    output reg  o_q1, o_q2
);
    always @(posedge i_clk or negedge i_rst_n) begin
        if (!i_rst_n) begin
            o_q1 <= 1'b0;
            o_q2 <= 1'b0;
        end else begin
            o_q1 <= i_d;  // Tinh RHS truoc, cho vung NBA Update moi ghi vao o_q1
            o_q2 <= o_q1; // Doc gia tri CU cua o_q1 -> tao dung 2 tang thanh ghi!
        end
    end
endmodule
```

Khi đưa hai module trên qua công cụ tổng hợp (**Quartus RTL Viewer**) và mô phỏng dạng sóng trên **ModelSim**, sự khác biệt phần cứng hiện ra rất rõ:

- Với `shift2_blocking_bad`, vì `o_q2` đọc đúng giá trị vừa được gán cho `o_q1` tại cùng một cạnh xung nhịp, công cụ tổng hợp loại bỏ đường nối từ `o_q1` sang `o_q2` và đấu song song cả hai chân `D` trực tiếp vào `i_d` (**Hình 6.2**). Trên dạng sóng **ModelSim** (**Hình 6.4**), `o_q1` và `o_q2` lật đồng thời ở cùng một cạnh lên `i_clk`, mất chức năng dịch 1 chu kỳ *(lưu ý thêm: đoạn mã lỗi này còn cố ý trộn `<=` ở nhánh Reset với `=` ở nhánh `else` — bản thân việc trộn hai phép gán trong cùng một khối `always` cũng vi phạm Nguyên tắc 4 bên dưới)*.
- Với `shift2_nonblocking_good`, ở pha đầu trình mô phỏng đánh giá RHS của cả hai lệnh bằng giá trị *trước cạnh xung nhịp* (`i_d` mới và `o_q1` cũ), rồi đồng loạt cập nhật ở vùng **`NBA Update`**. Phần cứng sinh ra là chuỗi hai Flip-Flop nối tiếp `o_q1 → o_q2` chuẩn xác (**Hình 6.3**), và trên dạng sóng `o_q2` trễ đúng 1 chu kỳ xung nhịp sau `o_q1` (**Hình 6.5**).

<p align="center"><img src="assets/ch06/fig06_02_blocking_rtl_schematic.png" alt="Lược đồ RTL khi dùng Blocking tạo ra 2 Flip-Flop song song nối chung ngõ vào i_D" width="520"/></p>
<p align="center"><em>Hình 6.2: Lược đồ tổng hợp từ mã Blocking sai chuẩn — cả hai Flip-Flop bị nối song song vào <code>i_D</code>, mất tầng dịch thứ hai.</em></p>

<p align="center"><img src="assets/ch06/fig06_03_nonblocking_rtl_schematic.png" alt="Lược đồ RTL chuẩn khi dùng Non-blocking tạo thanh ghi dịch 2 tầng nối tiếp" width="600"/></p>
<p align="center"><em>Hình 6.3: Lược đồ tổng hợp chuẩn khi dùng Non-blocking (<code>&lt;=</code>) — ngõ ra <code>o_Q1</code> nối đúng vào chân <code>D</code> của tầng <code>o_Q2</code>.</em></p>

<p align="center"><img src="assets/ch06/fig06_04_blocking_wave.png" alt="Dạng sóng ModelSim của mã Blocking bị trùng pha o_Q1 và o_Q2" width="620"/></p>
<p align="center"><em>Hình 6.4: Dạng sóng Blocking trên ModelSim — <code>o_Q1</code> và <code>o_Q2</code> đổi trạng thái cùng lúc tại một cạnh <code>i_clk</code>.</em></p>

<p align="center"><img src="assets/ch06/fig06_05_nonblocking_wave.png" alt="Dạng sóng ModelSim của mã Non-blocking với o_Q2 trễ 1 chu kỳ sau o_Q1" width="560"/></p>
<p align="center"><em>Hình 6.5: Dạng sóng Non-blocking trên ModelSim — <code>o_Q2</code> giữ đúng độ trễ 1 chu kỳ xung nhịp sau <code>o_Q1</code>.</em></p>

Ngoài thanh ghi dịch, phép gán `<=` còn cho phép **hoán đổi giá trị hai thanh ghi mà không cần biến trung gian** tại cạnh xung nhịp:

```verilog
else if (i_swap) begin
    o_x <= o_y; // Ca hai doc gia tri CU o vung Active roi ghi moi o vung NBA
    o_y <= o_x;
end
```

### Hiện tượng Tranh chấp Thời gian (Race Condition) giữa nhiều khối `always`

Một ngộ nhận thường gặp là: *"Nếu đảo ngược thứ tự `o_q2 = o_q1; o_q1 = i_d;` hoặc tách sang hai khối `always @(posedge i_clk)` riêng biệt thì vẫn dùng `=` được."* Thực tế, tách hai thanh ghi phụ thuộc lẫn nhau sang hai khối `always @(posedge i_clk)` dùng `=` tạo ra **Race Condition** (*điều kiện tranh chấp thời gian*):

```verilog
always @(posedge i_clk or negedge i_rst_n) begin
    if (!i_rst_n) o_stage1 = 1'b0;
    else          o_stage1 = i_in;     // Khối 1 ghi o_stage1 tại vùng Active
end

always @(posedge i_clk or negedge i_rst_n) begin
    if (!i_rst_n) o_stage2 = 1'b0;
    else          o_stage2 = o_stage1; // Khối 2 đọc o_stage1 cũng tại vùng Active!
end
```

Theo chuẩn IEEE 1364, hai khối `always` cùng nhạy cạnh lên `i_clk` được kích hoạt **song song và không quy định thứ tự thực thi bắt buộc** trong vùng **`Active`**. Nếu trình mô phỏng chạy Khối 1 trước, `o_stage2` nhận giá trị mới của `i_in` ngay trong chu kỳ đó; nếu chạy Khối 2 trước, `o_stage2` nhận giá trị cũ của `o_stage1`. Hành vi mô phỏng trở nên bất định giữa các phiên bản công cụ hoặc khác hẳn phần cứng sau tổng hợp. Khi dùng **`<=`**, cả hai khối bắt buộc hoàn tất việc đọc RHS ở **`Active`** rồi mới đồng loạt cập nhật ở **`NBA Update`**, loại bỏ nguy cơ tranh chấp thời gian.

> [!WARNING]
> **Góc Vi Mạch (Tránh Race cả trong DUT lẫn trong Testbench):**
> - Trong **DUT**, lỗi Race Condition do dùng `=` giữa các khối tuần tự có thể **PASS** trong mô phỏng RTL nhưng **FAIL** ở mô phỏng hậu tổng hợp hoặc trên chip thật; vì vậy luôn dùng `<=` cho mọi tín hiệu cập nhật theo xung nhịp.
> - Trong **Testbench**, cần tuân thủ quy tắc kích thích tránh Race (đã nêu ở Mục 2.7.3): **luôn đổi dữ liệu ngõ vào và nhả Reset tại cạnh xuống `@(negedge i_clk)`** (hoặc sau `#1` / dùng `<=`), không nên gán chặn ngay tại cạnh lên `@(posedge i_clk)` trùng với cạnh lấy mẫu của DUT.

> [!TIP]
> **Ô Tự Kiểm Tra 6.2:**
> 1. Tại sao đoạn mã `shift2_blocking_bad` lại bị công cụ tổng hợp nhận dạng thành hai Flip-Flop mắc song song thay vì nối tiếp?
> 2. Nếu hai khối `always @(posedge i_clk)` trao đổi dữ liệu với nhau qua phép gán `=`, điều gì quyết định khối nào được đọc trước trong chuẩn Verilog IEEE 1364?
>
> *Đáp án gợi ý:*
> 1. Vì lệnh `o_q1 = i_d;` cập nhật ngay `o_q1` trước khi lệnh `o_q2 = o_q1;` chạy trong cùng chu kỳ, nên `o_q2` thực chất nhận đúng giá trị mới của `i_d`; bộ tổng hợp rút gọn thành hai Flip-Flop cùng nối chân `D` vào `i_d`.
> 2. Chuẩn IEEE 1364 **không quy định thứ tự thực thi** giữa các tiến trình cùng kích hoạt ở vùng Active; thứ tự chạy phụ thuộc hoàn toàn vào trình mô phỏng, gây ra hiện tượng **Race Condition**.

---

## 6.3. Năm Nguyên tắc Thiết kế RTL Chuẩn mực (Bản rút gọn từ Cummings, SNUG 2000)

> **Mục tiêu:** Giải thích và áp dụng 5 nguyên tắc cốt lõi viết mã RTL chuẩn công nghiệp rút gọn từ bài báo kinh điển của Clifford E. Cummings.

Để mã nguồn chạy nhất quán trên các trình mô phỏng và công cụ tổng hợp, cần tuân thủ **5 nguyên tắc cốt lõi** dưới đây (rút gọn từ **8 nguyên tắc gốc** của *C. E. Cummings, "Nonblocking Assignments in Verilog Synthesis, Coding Styles That Kill!", SNUG 2000* — hai nguyên tắc còn lại về dùng `$strobe` hiển thị giá trị `<=` và tránh dùng `#0` được trình bày riêng ở Chương 3 và Chương 8; đồng thời nguyên tắc gốc về tách tổ hợp/tuần tự được gộp vào Nguyên tắc 4):

| STT | Nguyên tắc thiết kế RTL | Ánh xạ tới Cummings (SNUG 2000) | Lý do kỹ thuật phần cứng |
| :---: | :--- | :--- | :--- |
| **1** | Mạch tuần tự (`always @(posedge i_clk ...)`) **nên dùng Non-blocking (`<=`)**, kể cả nhánh Reset. | Guideline #1 (*Sequential logic → NBA*) | Đảm bảo mọi thanh ghi đọc dữ liệu cũ ở vùng Active và cập nhật đồng loạt ở vùng NBA, tránh Race Condition. |
| **2** | Mạch chốt nhạy mức (`D-Latch` cố ý) dùng **Non-blocking (`<=`)** hoặc tách module riêng biệt. | Guideline #2 (*Latches → NBA*) | Tránh lỗi tranh chấp khi các tầng Latch truyền nối tiếp trong mô phỏng hậu tổng hợp. |
| **3** | Mạch tổ hợp trong khối thủ tục (`always @(*)`) **nên dùng Blocking (`=`)**. | Guideline #3 (*Combinational logic → Blocking*) | Các biến trung gian tính theo thứ tự từ trên xuống cập nhật tức thời cho biểu thức phía sau trong cùng lần kích hoạt. |
| **4** | Không trộn `=` và `<=` trong cùng một khối `always` hoặc trên cùng một tín hiệu. | Guideline #4 & #5 (*Do not mix blocking & NBA*) | Trộn lẫn toán tử gán phá vỡ giả định đồng bộ hai pha, tạo sai khác giữa mô phỏng RTL và netlist. |
| **5** | **Không gán cùng một biến `reg` từ nhiều khối `always` độc lập**. | Guideline #6 (*No multi-always assignments*) | Mỗi thanh ghi chỉ có duy nhất một nguồn lái; hai khối cùng ghi vào một biến gây đa nguồn lái (*Multi-driver*) khi tổng hợp. |

<p align="center"><em>Bảng 6.2: Năm nguyên tắc thiết kế RTL chuẩn mực và ánh xạ tới 8 nguyên tắc của C. E. Cummings (SNUG 2000).</em></p>

Khi kiểm chứng kịch bản `tb_ex01_blocking_nba_race.v` trên ModelSim, kết quả đối chiếu tại hai nhịp xung nhịp cho thấy sự khác biệt tức thì giữa bản sai và bản chuẩn:

```text
# [T=  26 ns] Nhip 1: Bad=(1,1) Good=(1,0) Swap=(a,5) Race=(1,1)
# [T=  36 ns] Nhip 2: Bad=(0,0) Good=(0,1) Swap=(5,a) Race=(0,0)
# PASS: ex01_blocking_nba_race verified cleanly (0 Errors).
```
*(Ghi chú thực nghiệm: Kết quả `Race=(1,1)` rồi `(0,0)` ở trên là **hành vi cụ thể quan sát được trên ModelSim 20.1** khi Khối 1 tình cờ được xếp lịch trước Khối 2; theo chuẩn IEEE 1364 đây không phải kết quả bắt buộc — một trình mô phỏng khác hoàn toàn có thể cho `(1,0)` rồi `(0,1)`.)*

> [!NOTE]
> **Góc Vi Mạch:**
> Các chỉ dẫn cưỡng bức mô phỏng như cặp lệnh `assign`/`deassign` (phép gán liên tục thủ tục dùng cho biến `reg`, đã lưu ý đồng bộ ở Chương 4) và `force`/`release` (dùng cho cả `wire` và `reg`) chỉ phục vụ mục đích kiểm thử tạm thời trong Testbench, không nên bao giờ được xuất hiện trong mã RTL dùng để tổng hợp phần cứng.

> [!TIP]
> **Ô Tự Kiểm Tra 6.3:**
> 1. Nguyên tắc thiết kế nào không cho phép gán giá trị cho cùng một biến `reg` từ hai khối `always` độc lập?
> 2. Tại sao trong khối `always @(*)` thiết kế mạch tổ hợp, nên dùng phép gán `=` thay vì `<=`?
>
> *Đáp án gợi ý:*
> 1. **Nguyên tắc 5** (mỗi biến `reg` chỉ được gán từ duy nhất một khối `always`), nhằm tránh lỗi đa nguồn lái (*Multi-driver*) khi tổng hợp và tránh ghi đè không xác định khi mô phỏng.
> 2. Vì mạch tổ hợp cần giá trị trung gian cập nhật tức thời theo thứ tự tính toán; dùng `<=` trong khối tổ hợp có thể làm các biểu thức đọc lại biến tạm ngay sau đó nhận giá trị cũ, gây sai lệch giữa mô phỏng và phần cứng sau tổng hợp.

---

## 6.4. Bốn lỗi tổng hợp RTL kinh điển khi dùng khối `always`

> **Mục tiêu:** Nhận diện bản chất, phân tích hậu quả và áp dụng giải pháp khắc phục cho 4 lỗi tổng hợp: Latch ngoài ý muốn, Vòng lặp tổ hợp, Đa nguồn lái và Pragma tổng hợp ẩn.

Viết mã chạy qua trình biên dịch Verilog chưa đủ bảo đảm mạch sẽ hoạt động đúng trên vi mạch. Dưới đây là bốn lỗi phổ biến nhất cần phòng tránh:

### 6.4.1. Suy diễn Chốt mức ngoài ý muốn (Unintentional Latch)

Trong khối mạch tổ hợp `always @(*)`, công cụ tổng hợp yêu cầu **mọi biến ngõ ra phải được xác định giá trị trên mọi đường đi điều kiện có thể xảy ra**. Nếu một nhánh `if` thiếu `else`, hoặc một lệnh `case` thiếu `default` và không liệt kê đủ toàn bộ tổ hợp bit, phần cứng buộc phải tạo ra **D-Latch** (*phần tử chốt nhạy mức*) để giữ lại giá trị cũ khi rơi vào nhánh bị bỏ sót.

```verilog
// LOI: Thieu nhanh else -> sinh D-Latch giu gia tri cu khi i_en == 0
always @(*) begin
    if (i_en)
        o_y = i_d;
end

// CHUAN: Gan gia tri mac dinh ngay dau khoi always @(*) hoac viet du else
always @(*) begin
    o_y = 1'b0; // Mac dinh truoc -> tranh sot nhanh sinh Latch
    if (i_en)
        o_y = i_d;
end
```

<p align="center"><img src="assets/ch06/fig06_06_unintentional_latch_vs_ff.png" alt="Phân biệt mạch tổ hợp chuẩn, D-Latch ngoài ý muốn và D-FF có Enable" width="780"/></p>
<p align="center"><em>Hình 6.6: Đối chiếu cấu trúc phần cứng giữa mạch tổ hợp đủ nhánh, D-Latch ngoài ý muốn khi thiếu nhánh và D-FF có Enable chuẩn vi mạch.</em></p>

Trong thiết kế vi mạch đồng bộ (**ASIC/FPGA**), **D-Latch** ngoài ý muốn rất nguy hại:
- Ở trạng thái mở chốt, mọi xung nhiễu (*glitch*) trên đường dữ liệu hoặc đường `i_en` truyền thẳng qua ngõ ra.
- Các công cụ **STA** (*Static Timing Analysis* — phân tích định thời tĩnh) rất khó kiểm soát đường truyền xuyên chốt (*time borrowing*), dễ gây sai định thời toàn hệ thống.

### 6.4.2. Vòng lặp Tổ hợp (Combinational Loop)

Khi tín hiệu đầu ra của một mạch tổ hợp hồi tiếp trực tiếp trở lại đầu vào mà không đi qua phần tử nhớ đồng bộ (Flip-Flop), mạch tạo ra **vòng lặp tổ hợp kín (*Combinational Loop*)**:

```verilog
// LOI 1: Vong lap to hop qua assign lien tuc
wire w_osc;
assign w_osc = ~w_osc;

// LOI 2: Vong lap hoi tiep cheo giua hai khoi always @(*)
always @(*) r_a = ~r_b;
always @(*) r_b =  r_a;
```

- **Hậu quả trên phần cứng thật:** Tạo mạch dao động vòng tự kích không kiểm soát (tần số phụ thuộc nhiệt độ/điện áp) hoặc mức điện áp trung gian bất định, phá hỏng hoàn toàn phân tích định thời tĩnh (STA) và tiêu tán công suất động bất thường.
- **Hậu quả trên trình mô phỏng (ví dụ ModelSim 20.1):** Hai quá trình liên tục kích hoạt lẫn nhau tại cùng mốc thời gian $t$ (*Zero-delay Oscillation*), khiến trình mô phỏng dừng với cảnh báo/lỗi vòng lặp (ví dụ thông báo **`(vsim-3601) Iteration limit reached`** trên ModelSim). *(Lưu ý kỹ thuật theo chuẩn IEEE 1364: một khối đơn tự đọc mình như `always @(*) r_cnt = r_cnt + 4'd1;` sẽ không tự kích hoạt lại khi đang thực thi và giữ `r_cnt = x` trong mô phỏng, nhưng vẫn là thiết kế tổ hợp sai bản chất vì không có Flip-Flop ngắt vòng hồi tiếp!)* Mọi phép tự cộng/tích lũy (`r_cnt <= r_cnt + 4'd1;`) cần đặt trong khối tuần tự đồng bộ `always @(posedge i_clk ...)`.

### 6.4.3. Đa nguồn lái (Multi-driver Contention)

Theo Nguyên tắc thiết kế số 5, **một tín hiệu không được gán giá trị từ hai khối `always` độc lập**, và tương tự một đường dây `wire` không được lái đồng thời bởi hai lệnh `assign` (hay hai ngõ ra module con):
- **Trong mô phỏng:**
  - Nếu hai nguồn lái (hai `assign` hoặc hai bộ đệm) cùng lái hai mức trái ngược nhau lên cùng một đường dây **`wire`**, đường dây xung đột thành giá trị bất định **`X`**.
  - Nếu hai khối `always` độc lập cùng gán vào cùng một biến **`reg`** (`r_bus_out`), trình mô phỏng **không tự sinh `X`** mà **phép gán thực thi sau sẽ ghi đè phép gán thực thi trước** (tạo lỗi tranh chấp thứ tự thực thi khó phát hiện).
- **Trong tổng hợp phần cứng:** Công cụ tổng hợp sẽ báo lỗi hoặc cảnh báo đa nguồn lái (ví dụ *Multiple constant drivers*, thông báo cụ thể tùy công cụ như Quartus/Vivado) và từ chối tạo mạch.

Giải pháp chuẩn là gộp mọi điều kiện cập nhật `r_bus_out` vào chung một khối `always` duy nhất phân cấp bằng `if - else if` hoặc `case`.

### 6.4.4. Rủi ro tổng hợp từ chỉ dẫn pragma ẩn (`full_case`, `parallel_case`)

Một số mã nguồn cũ dùng các chú thích đặc biệt (*synthesis pragmas*) như `// synopsys full_case` hoặc `// synopsys parallel_case`. Những chỉ dẫn này **không có tác dụng với trình mô phỏng** (trình mô phỏng coi là dòng chú thích bình thường nên bỏ qua) nhưng lại làm thay đổi cấu trúc mạch của công cụ tổng hợp. Hậu quả là **kết quả mô phỏng trước tổng hợp (RTL Simulation) và mạch sau tổng hợp (Gate-Level Netlist) có thể lệch nhau**.

Trong chuẩn Verilog-2001/2005, thay vì dùng pragma ẩn, nên viết tường minh **`default`** (hoặc gán mặc định đầu khối) để chống Latch và viết biểu thức logic loại trừ rõ ràng thay cho `parallel_case`. Trong SystemVerilog hiện đại, các chỉ dẫn này được thay thế bởi `unique case` và `priority case` (xem Chương 9, Mục 9.6).

> [!NOTE]
> **Góc Vi Mạch:**
> Khi kiểm tra báo cáo tổng hợp (Synthesis Report), luôn tìm kiếm từ khóa `Latch` hoặc `inferring latch`. Nếu thiết kế không chủ ý dùng Latch mà báo cáo xuất hiện dòng này, đó là dấu hiệu 100% mã RTL đang thiếu nhánh rẽ điều kiện.

> [!TIP]
> **Ô Tự Kiểm Tra 6.4:**
> 1. Hiện tượng "Vòng lặp tổ hợp" (*Combinational Loop*) gây ra hậu quả nguy hiểm gì trên mạch phần cứng thật và trên trình mô phỏng?
> 2. Tại sao việc dùng chỉ dẫn `// synopsys full_case` lại bị coi là thực hành xấu trong thiết kế vi mạch hiện đại?
>
> *Đáp án gợi ý:*
> 1. Trên phần cứng thật, vòng phản hồi không qua Flip-Flop tạo mạch dao động tự do gây tăng công suất, nhiễu và làm công cụ STA không phân tích được định thời; trên trình mô phỏng, phản hồi đảo (`assign w = ~w`) hoặc hai khối tổ hợp gọi qua lại sẽ lặp vô hạn ở cùng mốc thời gian (ví dụ ModelSim dừng với cảnh báo `Iteration limit`).
> 2. Vì trình mô phỏng coi dòng chú thích đó là comment bình thường nên bỏ qua, còn công cụ tổng hợp lại cắt bỏ logic mặc định dựa trên chỉ dẫn đó, dẫn tới nguy cơ mô phỏng khác với mạch phần cứng thật (SystemVerilog thay thế bằng `unique case` / `priority case`).

---

## 6.5. Thư viện Phần tử Nhớ Cơ bản: D-Latch, D-FF, T-FF và JK-FF

> **Mục tiêu:** Xây dựng và kiểm chứng các module chuẩn hóa cho D-Latch, D-FF có chân Enable, T-FF và JK-FF đồng bộ; nắm bước đệm dữ liệu kèm cờ `valid` cho đường ống.

Hiểu rõ từng phần tử nhớ sơ cấp là nền tảng để lắp ghép mọi hệ thống tuần tự phức tạp.

#### Ví dụ 6.2: Xây dựng thư viện phần tử nhớ cơ bản D-Latch, D-FF có Enable, T-FF và JK-FF
Tệp `ex02_rtl_pitfalls_and_ff_lib.v` đóng gói đầy đủ 4 phần tử nhớ chuẩn cùng `mux2_comb_good` (minh họa tránh Latch) và được kiểm chứng tự động bằng `tb_ex02_rtl_pitfalls_and_ff_lib.v` trên ModelSim (`0 Errors, 0 Warnings`).

### 6.5.1. D-Latch nhạy mức vs D-FF có chân Cho phép (`i_en`)

- **D-Latch (nhạy mức):** Khi chân cho phép `i_en == 1`, ngõ ra `o_q` thay đổi liên tục bám theo `i_d` (trạng thái *transparent*); khi `i_en == 0`, `o_q` chốt giữ trạng thái trước đó. Theo **Nguyên tắc 2 của Cummings**, khi mô hình hóa D-Latch có chủ đích sử dụng phép gán **`<=`** trong module tách riêng:
  ```verilog
  module d_latch (
      input  wire i_en, i_d,
      output reg  o_q
  );
      always @(*) begin
          if (i_en) o_q <= i_d; // Dung <= theo Nguyen tac 2 Cummings cho Latch co chu dich
      end
  endmodule
  ```
- **D-FF có Enable (nhạy cạnh):** Chỉ chốt `i_d` vào `o_q` tại cạnh lên `posedge i_clk` **khi và chỉ khi** `i_en == 1`. Khi `i_en == 0`, bộ dồn kênh MUX 2:1 đặt trước chân `D` đưa ngược `o_q` quay lại nạp cho chính nó nên giá trị cũ được bảo toàn đồng bộ với xung nhịp hệ thống.

```verilog
// Chuẩn vi mạch: Tuyệt đối KHÔNG tự cắt xung bằng cổng AND: assign gated_clk = i_clk & i_en;
// Dùng D-FF có Enable đồng bộ:
module d_ff_en (
    input  wire i_clk, i_rst_n, i_en, i_d,
    output reg  o_q
);
    always @(posedge i_clk or negedge i_rst_n) begin
        if (!i_rst_n)  o_q <= 1'b0;
        else if (i_en) o_q <= i_d;
    end
endmodule
```

### 6.5.2. Flip-Flop T (Toggle Flip-Flop) đồng bộ

Flip-Flop T đảo trạng thái ngõ ra khi có xung nhịp và ngõ vào `i_t = 1`:

```verilog
module t_ff_sync_en (
    input  wire i_clk, i_rst_n, i_t,
    output reg  o_q
);
    always @(posedge i_clk or negedge i_rst_n) begin
        if (!i_rst_n) o_q <= 1'b0;
        else if (i_t) o_q <= ~o_q; // Đảo trạng thái khi i_t = 1
    end
endmodule
```

| `i_rst_n` | Cạnh `i_clk` | `i_t` | $Q_{n+1}$ | Hành vi chức năng |
| :---: | :---: | :---: | :---: | :--- |
| `0` | Bất kỳ | Bất kỳ | `0` | Reset bất đồng bộ, xóa tức thì `o_q = 0` |
| `1` | `↑` (*posedge*) | `0` | $Q_n$ | Giữ nguyên trạng thái cũ |
| `1` | `↑` (*posedge*) | `1` | $\overline{Q_n}$ | Đảo trạng thái (*Toggle*) |

<p align="center"><em>Bảng 6.3: Bảng đặc tính trạng thái của T Flip-Flop đồng bộ có Reset tích cực mức thấp.</em></p>

### 6.5.3. Flip-Flop JK đồng bộ

Thay cho cấu trúc bất đồng bộ cổ điển, **JK-FF** dùng trong thiết kế số hiện đại được mô tả hoàn toàn đồng bộ theo cạnh xung nhịp bằng câu lệnh `case ({i_j, i_k})`:

```verilog
module jk_ff_sync_en (
    input  wire i_clk, i_rst_n, i_j, i_k,
    output reg  o_q
);
    always @(posedge i_clk or negedge i_rst_n) begin
        if (!i_rst_n) begin
            o_q <= 1'b0;
        end else begin
            case ({i_j, i_k})
                2'b00: o_q <= o_q;  // Hold: giữ nguyên
                2'b01: o_q <= 1'b0; // Reset đồng bộ
                2'b10: o_q <= 1'b1; // Set đồng bộ
                2'b11: o_q <= ~o_q; // Toggle: đảo trạng thái
            endcase
        end
    end
endmodule
```

| `{i_j, i_k}` | $Q_{n+1}$ (tại `↑ i_clk` khi `i_rst_n = 1`) | Chế độ hoạt động |
| :---: | :---: | :--- |
| `2'b00` | $Q_n$ | Giữ trạng thái (*Hold*) |
| `2'b01` | `0` | Xóa đồng bộ (*Synchronous Clear*) |
| `2'b10` | `1` | Đặt mức 1 đồng bộ (*Synchronous Set*) |
| `2'b11` | $\overline{Q_n}$ | Đảo trạng thái (*Toggle*) |

<p align="center"><em>Bảng 6.4: Bảng đặc tính hoạt động của JK Flip-Flop (<code>jk_ff</code>).</em></p>

### 6.5.4. Tiền đề Điều khiển Đường ống: Dữ liệu đi kèm `valid`, Chỉ Reset `valid` và Enable thay Gated Clock
Từ cấu trúc `d_ff_en` ở Mục 6.5.1, rút ra mẫu thiết kế trực tiếp dẫn sang **Điều khiển Đường ống (Mục 7.8)**:
- Dùng chân cho phép đồng bộ (`i_en`) thay vì cắt xung clock bằng cổng AND (*Gated Clock*).
- Ghép một **bit cờ `o_valid` đi song song với thanh ghi dữ liệu `o_data`**: chỉ nối Reset vào `o_valid <= 1'b0;`, còn thanh ghi dữ liệu rộng chỉ cập nhật khi `i_en && i_valid` mà không cần Reset (giảm diện tích và tải mạng Reset).

```verilog
always @(posedge i_clk or negedge i_rst_n) begin
    if (!i_rst_n) o_valid <= 1'b0;      // Chi reset bit valid
    else if (i_en) o_valid <= i_valid;
end
always @(posedge i_clk) begin
    if (i_en && i_valid) o_data <= i_data; // Khong can reset thanh ghi du lieu
end
```

> [!NOTE]
> **Góc Vi Mạch:**
> Không tự ý tạo **Gated Clock** bằng cổng logic rời (`assign gated_clk = i_clk & i_en;`) trong mã RTL vì dễ gây nhiễu cạnh xung (*clock glitch*) và lệch pha cây xung nhịp (*clock skew*). Dùng chân Enable `i_en` là phương pháp chuẩn: trên **FPGA**, công cụ tổng hợp ánh xạ trực tiếp `i_en` vào chân **Clock Enable (`CE`)** phần cứng có sẵn của Flip-Flop; còn trong thiết kế **ASIC** khi bật tùy chọn tối ưu *clock gating*, công cụ tổng hợp sẽ tự động thay thế bằng cell **ICG** (*Integrated Clock Gating*) chuẩn của thư viện bán dẫn.

> [!TIP]
> **Ô Tự Kiểm Tra 6.5:**
> 1. Điểm khác biệt căn bản giữa chân `i_en` trong D-Latch và chân `i_en` trong D-FF có Enable là gì?
> 2. Trong bảng đặc tính của JK-FF, tổ hợp ngõ vào `{i_j, i_k} = 2'b11` tại cạnh lên xung nhịp dẫn đến hành vi gì?
>
> *Đáp án gợi ý:*
> 1. Trong **D-Latch**, `i_en` nhạy theo mức (trong suốt khi `i_en = 1`, mọi biến động của `i_d` đều xuyên thẳng ra `o_q`); trong **D-FF có Enable**, `i_en` chỉ đóng vai trò tín hiệu chọn dữ liệu đồng bộ và ngõ ra `o_q` chỉ thay đổi duy nhất tại cạnh xung nhịp `posedge i_clk`.
> 2. Tổ hợp `{i_j, i_k} = 2'b11` thực hiện **đảo trạng thái (*Toggle*)**: `o_q <= ~o_q` tại cạnh lên xung nhịp.

---

## 6.6. Chiến lược Reset trong Thiết kế Vi mạch và Hiện tượng Siêu ổn định (Metastability)

> **Mục tiêu:** Phân tích ưu nhược điểm của Synchronous Reset và Asynchronous Reset; giải thích bản chất hiện tượng Metastability khi vi phạm định thời Recovery/Removal và cấu trúc Cầu đồng bộ Reset 2-FF chuẩn công nghiệp.

Đưa toàn bộ thanh ghi về trạng thái xác định khi khởi động là yêu cầu bắt buộc để chip không rơi vào trạng thái treo hoặc xung đột bus. Có ba phương án thiết kế tín hiệu **Reset** (`ex03_reset_shift_counter_edge.v`):

<p align="center"><img src="assets/ch06/fig06_07_reset_strategies_sync_async_bridge.png" alt="So sánh Synchronous Reset, Asynchronous Reset và Reset Bridge 2-FF" width="780"/></p>
<p align="center"><em>Hình 6.7: Ba chiến lược Reset trong thiết kế số đồng bộ và cấu trúc phần cứng Cầu đồng bộ Reset 2 Flip-Flop.</em></p>

1. **Reset Đồng bộ (*Synchronous Reset*):** `always @(posedge i_clk)` — tín hiệu `i_rst_n` chỉ được kiểm tra tại cạnh lên `i_clk`. Về phần cứng, công cụ tổng hợp chèn thêm cổng logic trước chân `D` của Flip-Flop. Nếu mất xung nhịp `i_clk`, mạch hoàn toàn không thể Reset.
2. **Reset Bất đồng bộ (*Asynchronous Reset*):** `always @(posedge i_clk or negedge i_rst_n)` — kéo `i_rst_n` xuống `0` xóa ngay Flip-Flop mà không cần chờ xung nhịp `i_clk`. Tuy nhiên, nếu thời điểm **nhả Reset** (cạnh lên `0 → 1` của `i_rst_n`) rơi quá sát cạnh lên `i_clk`, Flip-Flop vi phạm thời gian **Recovery / Removal** (*thời gian phục hồi / giữ xung xóa*), dẫn tới trạng thái **Metastability** (*siêu ổn định* — ngõ ra lơ lửng giữa `0` và `1` trong một khoảng thời gian, khiến một số Flip-Flop thoát Reset sớm hơn các Flip-Flop khác).
3. **Kích Bất đồng bộ, Nhả Đồng bộ (*Asynchronous Assert, Synchronous Release* — Reset Bridge 2-FF):** Giải pháp chuẩn công nghiệp trong **ASIC/SoC**. Tín hiệu `i_async_rst_n` từ chân ngoài chip được đưa vào chân xóa `CLRN` của hai Flip-Flop nối tiếp nạp cố định mức `1'b1`:
   - Khi kích hoạt Reset (`i_async_rst_n = 0`): cả hai tầng lập tức về `0` (*Async Assert*), xóa an toàn cho toàn bộ chip ngay cả khi xung nhịp chưa hoạt động.
   - Khi nhả Reset (`i_async_rst_n = 1`): giá trị `1'b1` phải đi qua **2 tầng Flip-Flop đồng bộ** theo `posedge i_clk`, đưa cạnh nhả Reset thành hoàn toàn đồng bộ với xung nhịp hệ thống (*Sync Release*), giúp kéo dài thời gian phân giải, giảm xác suất xảy ra lỗi siêu ổn định xuống mức rất nhỏ và nâng cao mạnh thời gian trung bình giữa các lỗi (**MTBF** — *Mean Time Between Failures*, giá trị cụ thể phụ thuộc vào tần số xung nhịp và đặc tính công nghệ bán dẫn).

```verilog
module reset_sync_bridge (
    input  wire i_clk,
    input  wire i_async_rst_n,
    output wire o_sync_rst_n
);
    reg r_rst_meta, r_rst_sync;

    always @(posedge i_clk or negedge i_async_rst_n) begin
        if (!i_async_rst_n) begin
            r_rst_meta <= 1'b0;
            r_rst_sync <= 1'b0;
        end else begin
            r_rst_meta <= 1'b1;       // Tầng 1 hấp thu nguy cơ vi phạm Recovery
            r_rst_sync <= r_rst_meta; // Tầng 2 cung cấp ngõ ra Reset đồng bộ sạch
        end
    end
    assign o_sync_rst_n = r_rst_sync;
endmodule
```

| Tiêu chí so sánh | Synchronous Reset | Asynchronous Reset | Reset Bridge (2-FF) |
| :--- | :--- | :--- | :--- |
| **Danh sách độ nhạy** | `always @(posedge i_clk)` | `always @(posedge i_clk or negedge i_rst_n)` | Bridge dùng `negedge i_async_rst_n`, lõi dùng `negedge o_sync_rst_n` |
| **Khi mất xung nhịp** | Không thể Reset | Reset tức thì không cần xung nhịp | Reset tức thì không cần xung nhịp |
| **Độ an toàn khi nhả Reset** | Hoàn toàn đồng bộ | Dễ vi phạm Recovery/Removal sinh Metastability | Nhả đồng bộ, MTBF được cải thiện đáng kể (phụ thuộc công nghệ) |
| **Chi phí diện tích/định thời** | Thêm logic vào đường dữ liệu `D` | Dùng chân xóa chuyên dụng của Flip-Flop | Tốn thêm đúng 2 Flip-Flop toàn cục cho cả khối |

<p align="center"><em>Bảng 6.5: So sánh ba chiến lược thiết kế Reset trong hệ thống đồng bộ.</em></p>

> [!WARNING]
> **Góc Vi Mạch:**
> Trong một số tài liệu sơ cấp, thường có cách diễn đạt chưa chuẩn rằng "mạch 2-FF loại bỏ hoàn toàn Metastability". Về mặt vật lý bán dẫn, hiện tượng siêu ổn định mang tính xác suất và **không thể loại bỏ hết về mặt lý thuyết**. Mạch đồng bộ 2 tầng Flip-Flop giúp tăng thời gian phân giải (*Resolution Time*) cho tầng đầu tiên, làm giảm xác suất lỗi theo hàm mũ và tăng mạnh **MTBF** (giá trị MTBF phụ thuộc vào tần số xung nhịp, tần suất chuyển trạng thái ngõ vào và công nghệ bán dẫn), bảo đảm độ tin cậy thực tế cho sản phẩm thương mại.

> [!TIP]
> **Ô Tự Kiểm Tra 6.6:**
> 1. Thời gian Recovery và Removal của một Flip-Flop tương ứng với thông số định thời nào trên đường dữ liệu thông thường?
> 2. Tại sao cầu Reset Bridge lại đạt được ưu điểm kích hoạt tức thì nhưng vẫn bảo đảm nhả Reset an toàn?
>
> *Đáp án gợi ý:*
> 1. **Recovery Time** tương ứng với **Setup Time** (khoảng tối thiểu trước cạnh clock mà cạnh nhả reset phải hoàn tất), còn **Removal Time** tương ứng với **Hold Time** (khoảng tối thiểu sau cạnh clock mà reset phải giữ nguyên).
> 2. Khi `i_rst_async_n` kéo xuống `0`, hai Flip-Flop của cầu Reset lập tức xóa bất đồng bộ về `0` mà không cần chờ clock (kích hoạt tức thì); khi nhả về `1`, tín hiệu `1'b1` được dịch đồng bộ qua 2 tầng Flip-Flop theo `posedge i_clk`, giúp cạnh nhả toàn chip đồng bộ với cây clock và tránh vi phạm Recovery/Removal.

---

## 6.7. Thư viện Mạch Tuần tự chuẩn Vi mạch

> **Mục tiêu:** Thiết kế và tham số hóa các khối tuần tự nền tảng: Thanh ghi dịch đa năng, Bộ đếm Modulo-N phát xung `o_tick` và Mạch phát hiện cạnh 2-FF.

Ba khối mạch tuần tự cơ bản dưới đây xuất hiện trong hầu hết các dự án thiết kế vi mạch và giao tiếp ngoại vi (tệp `ex03_reset_shift_counter_edge.v`):

#### Ví dụ 6.3: Thiết kế thư viện mạch tuần tự chuẩn vi mạch gồm thanh ghi dịch đa năng, bộ đếm Modulo-N và mạch phát hiện cạnh

<p align="center"><img src="assets/ch06/fig06_08_shift_reg_counter_edge_detect.png" alt="Thanh ghi dịch, Bộ đếm Modulo-N xuất tick và Mạch phát hiện cạnh 2-FF" width="780"/></p>
<p align="center"><em>Hình 6.8: Kiến trúc phần cứng ba khối tuần tự chuẩn: Thanh ghi dịch 4-bit (SISO/SIPO), Bộ đếm Modulo-N xuất xung <code>o_tick</code> và Mạch phát hiện cạnh 2-FF.</em></p>

### 6.7.1. Thanh ghi dịch đa năng (`shift_reg_univ`) — SISO / SIPO / PISO / PIPO

Nhờ toán tử ghép bit `{...}`, một module tham số hóa `parameter W = 4` đảm nhiệm được cả bốn kiểu truyền dịch dữ liệu qua tín hiệu chọn chế độ `i_mode[1:0]`:
- **SISO** (*Serial-In Serial-Out*): Nạp từng bit qua `i_ser_in` khi `i_mode = 2'b01` (dịch phải `{i_ser_in, o_pout[W-1:1]}`), đọc bit ra nối tiếp tại `o_ser_right_out = o_pout[0]`.
- **SIPO** (*Serial-In Parallel-Out*): Nạp nối tiếp từng bit, sau $W$ chu kỳ đọc đồng thời toàn bộ bus `o_pout[W-1:0]`.
- **PISO** (*Parallel-In Serial-Out*): Nạp song song cả bus `i_pin` trong 1 chu kỳ (`i_mode = 2'b11`), sau đó chuyển sang `2'b01` hoặc `2'b10` để đẩy từng bit ra chân nối tiếp.
- **PIPO** (*Parallel-In Parallel-Out*): Nạp `2'b11` và giữ nguyên trạng thái khi `2'b00`.

### 6.7.2. Bộ đếm Up/Down Modulo-N và Kỹ thuật tạo xung Enable (`o_tick`)

Trong thiết kế vi mạch, khi cần làm chậm nhịp hoạt động của một khối mạch xuống $N$ lần (ví dụ quét LED 7 đoạn mỗi $1\text{ ms}$ từ xung hệ thống $50\text{ MHz}$), **không nên lấy ngõ ra của bộ đếm nối thẳng làm xung Clock cho tầng Flip-Flop phía sau** (cách làm chia xung bằng logic tạo ra nhiều miền xung nhịp lệch pha và nhiễu định thời). 

Thay vào đó, tất cả các Flip-Flop trong hệ thống dùng chung **một `i_clk` duy nhất**, còn bộ đếm Modulo-N tạo ra một **xung cho phép `o_tick` rộng đúng 1 chu kỳ xung nhịp**:

```verilog
module counter_updn_mod_n #(
    parameter MOD_N = 10,
    parameter W     = 4
)(
    input  wire         i_clk, i_rst_n, i_en, i_up_dn,
    output reg  [W-1:0] o_cnt,
    output wire         o_tick
);
    localparam [W-1:0] MAX_VAL  = MOD_N - 1;
    localparam [W-1:0] ZERO_VAL = {W{1'b0}};
    localparam [W-1:0] ONE_VAL  = {{(W-1){1'b0}}, 1'b1};

    always @(posedge i_clk or negedge i_rst_n) begin
        if (!i_rst_n) begin
            o_cnt <= ZERO_VAL;
        end else if (i_en) begin
            if (i_up_dn)
                o_cnt <= (o_cnt == MAX_VAL)  ? ZERO_VAL : (o_cnt + ONE_VAL);
            else
                o_cnt <= (o_cnt == ZERO_VAL) ? MAX_VAL  : (o_cnt - ONE_VAL);
        end
    end

    // Xung tick to hop: chi rong dung 1 chu ky o gia tri bien KHI i_en giu on dinh o muc 1
    assign o_tick = i_en && (i_up_dn ? (o_cnt == MAX_VAL) : (o_cnt == ZERO_VAL));
endmodule
```

*Lưu ý thiết kế quan trọng về độ rộng `W` và `o_tick` đăng ký:*
- Tham số mặc định `W = 4` chỉ biểu diễn được tối đa 2⁴ − 1 = 15; khi đặt `MOD_N` lớn (ví dụ `SCAN_DIV = 50_000` trên bo FPGA 50 MHz), bắt buộc ghi đè `W = $clog2(MOD_N)` (tối thiểu 16 bit).
- Tín hiệu `o_tick` tổ hợp trên có thể sinh *glitch* khi `o_cnt` chuyển bit và nối thêm một tầng so sánh vào đường tới hạn chân Enable (`CE`) của khối phía sau. Vì vậy trong thiết kế tốc độ cao, `ex03_reset_shift_counter_edge.v` cung cấp thêm phiên bản **đăng ký qua Flip-Flop (`counter_mod_n_reg_tick`)**: chốt `o_tick <= (o_cnt == MAX_VAL)` ngay trong `always @(posedge i_clk)` khi `i_en == 1` (và `o_tick <= 1'b0` khi `i_en == 0`), giúp xung `o_tick` hoàn toàn sạch nhiễu và cô lập đường tổ hợp.

### 6.7.3. Mạch phát hiện cạnh 2 Flip-Flop (`edge_detector_2ff`)

Khi nút nhấn hoặc tín hiệu điều khiển bên ngoài giữ mức `1` kéo dài hàng triệu chu kỳ `i_clk` nhưng mạch bên trong chỉ được phép thực thi **đúng 1 lần duy nhất** mỗi khi nút chuyển từ `0 → 1`, cần mắc nối tiếp hai Flip-Flop lưu giá trị chu kỳ hiện tại (`r_d1`) và chu kỳ trước đó (`r_d2`):
- **Phát hiện cạnh lên (*Rising Edge*):** `o_rise_pulse = r_d1 & ~r_d2;` (chỉ bằng `1` trong đúng 1 chu kỳ `i_clk`).
- **Phát hiện cạnh xuống (*Falling Edge*):** `o_fall_pulse = ~r_d1 & r_d2;`.

> [!NOTE]
> **Góc Vi Mạch:**
> Nếu tín hiệu ngoài `i_sig` (như nút nhấn cơ khí `i_exec_btn` trong Ví dụ 6.4 hoặc Bài 6.9) là bất đồng bộ hoàn toàn với `i_clk`, trên chip thực tế cần đặt một bộ đồng bộ 2-FF chống siêu ổn định ở đầu vào kết hợp 1 FF tạo trễ phát hiện cạnh — trong đó **FF thứ hai của bộ đồng bộ được dùng chung làm FF đầu tiên (`r_d1`) của mạch phát hiện cạnh**, nên tổng cộng chỉ cần **3 Flip-Flop** nối tiếp (`r_sync1 → r_sync2/r_d1 → r_d2`).

> [!TIP]
> **Ô Tự Kiểm Tra 6.7:**
> 1. Tại sao trong thiết kế vi mạch đồng bộ, nên dùng xung `o_tick` đưa vào chân Enable thay vì dùng bộ chia tần cấp Clock trực tiếp? Nêu ưu điểm của `o_tick` đăng ký qua Flip-Flop (`counter_mod_n_reg_tick`) so với `o_tick` tổ hợp.
> 2. Biểu thức logic nào xác định một xung phát hiện cạnh xuống trong mạch `edge_detector_2ff`?
>
> *Đáp án gợi ý:*
> 1. Dùng `o_tick` làm Clock Enable giữ toàn mạch chạy chung một cây xung nhịp sạch, tránh lệch pha (*Clock Skew*) và gai nhiễu (*Glitch*) do cổng chia tần sinh ra. Bản `o_tick` đăng ký qua Flip-Flop cho xung rộng đúng 1 chu kỳ, không có glitch tổ hợp và cắt ngắn đường tới hạn sang khối nhận.
> 2. Cạnh xuống xảy ra khi mẫu trước đó bằng `1` và mẫu hiện tại bằng `0`: `assign o_fall = r_d2 & ~r_d1;` (với `r_d1` là giá trị mới đồng bộ và `r_d2` là giá trị trễ 1 chu kỳ).

---

## 6.8. Ví dụ Thiết kế Tổng hợp: MCU ALU Tuần tự có Thanh ghi Phân tầng Ngõ ra và Quét hiển thị 3 LED 7 đoạn

> **Mục tiêu:** Tích hợp tầng thanh ghi đồng bộ phân tách `ALU | (BCD + 7-đoạn)` chặn lan truyền xung nhiễu tổ hợp và bộ quét hiển thị ghép kênh thời gian 3 LED 7 đoạn, giảm số chân I/O từ 21 xuống còn 10 chân.

Để khép lại mạch nối từ Chương 4 (**Dataflow 2 LED 7 đoạn**) qua Chương 5 (**Behavioral + Double Dabble 3 LED 7 đoạn = 21 chân I/O**) sang **Mạch Tuần tự chuẩn Vi mạch**, tệp `ex04_seq_mcu_alu_mux7seg.v` nâng cấp toàn diện hệ thống:

#### Ví dụ 6.4: Thiết kế hệ thống vi điều khiển MCU ALU tuần tự có thanh ghi phân tầng ngõ ra và quét hiển thị 3 LED 7 đoạn

1. **Kế thừa lõi tính toán & chuyển mã từ Chương 5:** Tái sử dụng hai module `mcu_alu_4b_beh` (Ví dụ 5.4) và `bin8_to_bcd_beh` (Ví dụ 5.3) mà không cần viết lại mã nguồn.
2. **Tạo ranh giới tầng thanh ghi `ALU | (BCD + 7-đoạn)` và Kích hoạt theo nút nhấn:** Kết hợp `edge_detector_2ff` bắt cạnh lên nút `i_exec_btn` *(lưu ý: trên bo FPGA thật cần thêm 1 tầng đồng bộ đầu vào tạo chuỗi 3-FF như Mục 6.7.3)* hoặc chạy liên tục khi `i_auto_run = 1` để chốt kết quả `o_res_reg[7:0]` và 5 cờ trạng thái (`o_zero_reg`, `o_neg_reg`, `o_carry_reg`, `o_ovf_reg`, `o_div_zero_reg`) qua phép gán `<=`.
   - **Vai trò hai mặt của tầng thanh ghi này:** Về mặt sạch tín hiệu, ranh giới Flip-Flop **chặn lan truyền xung nhiễu tổ hợp (*glitch*)** từ lõi ALU sang bộ chuyển đổi BCD và khối quét LED. Về mặt định thời, đây thực chất là một **ranh giới phân tầng thật giữa `ALU` và `(BCD + 7-đoạn)`** có khả năng tăng $f_{\max}$ nếu chia cân bằng đường tổ hợp (sẽ đo trực tiếp $T_{\text{alu}}$ và $T_{\text{bcd}}$ từ báo cáo STA ở Chương 9 để kiểm chứng).
   - **Phân định với Đường ống có Điều khiển:** Tuy nhiên, tầng chốt này mới là một **thanh ghi ngõ ra / phân tầng đơn** — chưa có bit `valid` lan truyền, chưa có áp ngược `stall`/`ready` hay `flush`, do đó kiến trúc **Điều khiển Đường ống (*Pipeline Control*)** hoàn chỉnh sẽ được xây dựng có hệ thống tại **Mục 7.8 (Chương 7)**.
3. **Giảm 21 chân LED xuống còn 10 chân bằng Bộ quét ghép kênh thời gian (*Time-Multiplexed 7-Seg Scanner*):** Thay vì tốn 3 bộ giải mã chạy song song chiếm `3 × 7 = 21` chân, sử dụng bộ đếm `counter_updn_mod_n #(.MOD_N(SCAN_DIV))` *(lưu ý tăng `W` khi `SCAN_DIV > 15` trên phần cứng thật)* tạo `w_scan_tick` luân chuyển chỉ số `r_scan_idx` (`0 → 1 → 2 → 0`), tái sử dụng **duy nhất một bộ giải mã `hex_to_7seg_beh`** điều khiển bus chung `o_seg_scan[6:0]` cùng 3 chân chọn LED `o_digit_sel[2:0]` (`3'b001`, `3'b010`, `3'b100`).

Trong tệp kiểm chứng `tb_ex04_seq_mcu_alu_mux7seg.v`, khởi tạo song song bộ tổ hợp `mcu_alu_display_3digit_top` (Chương 5) để đối chiếu tính tương đương hành vi qua tầng thanh ghi và bộ quét LED, kiểm tra độ trễ chốt nút nhấn **2 chu kỳ** (chu kỳ 1 bắt cạnh lên, chu kỳ 2 thanh ghi ngõ ra chốt kết quả), kiểm chứng giữ nguyên kết quả khi giữ nút nhấn, và đối chiếu toàn bộ 8 phép toán qua cả 3 pha quét hiển thị. *(Lưu ý kiểm chứng: việc dùng lại chính RTL Chương 5 làm tham chiếu chỉ nhằm kiểm tra tương đương khi nâng cấp kiến trúc, có thể cùng mắc một lỗi thiết kế nếu lõi ALU gốc bị sai; sang **Mục 8.6 (Chương 8)** sẽ xây dựng mô hình tham chiếu **Golden Reference Model độc lập** bằng `function` trong Testbench.)*

> [!NOTE]
> **Góc Vi Mạch (Xem trước cho Chương 7 & Chương 9):**
> Tách rõ **thanh ghi ngõ ra đơn lẻ** (chốt kết quả theo `w_capture_en`) với **đường ống nhiều tầng có điều khiển** (`valid`/`ready`, `skid_buffer`, `flush` ở Mục 7.8) giúp người học đánh giá đúng cả thông lượng lẫn đường tới hạn khi thực hiện tối ưu $f_{\max}$ tại Chương 9.

> [!TIP]
> **Ô Tự Kiểm Tra 6.8:**
> 1. Kỹ thuật ghép kênh thời gian (Time-Multiplexing) giúp tiết kiệm được bao nhiêu chân I/O khi hiển thị 3 LED 7 đoạn?
> 2. Hàng thanh ghi `o_res_reg` trong Ví dụ 6.4 phân tách hai khối tổ hợp nào, và còn thiếu những cơ chế điều khiển nào để trở thành một đường ống hoàn chỉnh theo Mục 7.8?
>
> *Đáp án gợi ý:*
> 1. Điều khiển rời 3 LED 7 đoạn cần $3 \times 7 = 21$ chân; ghép kênh thời gian chỉ cần $7$ chân đoạn dùng chung + $3$ chân chọn chữ số = $10$ chân, tiết kiệm được **11 chân I/O**.
> 2. `o_res_reg` phân tách khối tổ hợp **MCU ALU** phía trước với khối **Double Dabble + giải mã 7 đoạn** phía sau; để thành đường ống hoàn chỉnh còn thiếu cờ `valid` đi kèm dữ liệu, cơ chế dừng truyền áp ngược (`ready` / `stall`) và tín hiệu xóa tầng (`flush`).

---

## 6.9. Kiểm chứng trọn bộ Chương 6 trên ModelSim

Mở **ModelSim** → `File → Change Directory` trỏ vào `01 - Projects/chinh-sua-giao-trinh-verilog/src/ch06` và thực thi:

```tcl
do run_all_ch06.do
```

Kịch bản `run_all_ch06.do` tự động kiểm tra quy tắc nghiêm ngặt `vlog -vlog01compat -lint` (bao gồm biên dịch liên chương từ thư mục `../ch05/`) và thực thi lần lượt 4 Testbench `tb_ex01`–`tb_ex04`:

```text
# vlog -vlog01compat -lint ex01_blocking_nba_race.v tb_ex01_blocking_nba_race.v
# Errors: 0, Warnings: 0
# vlog -vlog01compat -lint ex02_rtl_pitfalls_and_ff_lib.v tb_ex02_rtl_pitfalls_and_ff_lib.v
# Errors: 0, Warnings: 0
# vlog -vlog01compat -lint ex03_reset_shift_counter_edge.v tb_ex03_reset_shift_counter_edge.v
# Errors: 0, Warnings: 0
# vlog -vlog01compat -lint ../ch05/ex03_four_loops_and_bcd.v ../ch05/ex04_behav_compare_and_mcu_alu_bcd.v ex03_reset_shift_counter_edge.v ex04_seq_mcu_alu_mux7seg.v tb_ex04_seq_mcu_alu_mux7seg.v
# Errors: 0, Warnings: 0
# PASS: ex01_blocking_nba_race verified cleanly (0 Errors).
# PASS: ex02_rtl_pitfalls_and_ff_lib verified cleanly (0 Errors).
# PASS: ex03_reset_shift_counter_edge verified cleanly (0 Errors).
# PASS: ex04_seq_mcu_alu_mux7seg verified cleanly (0 Errors).
```


### Tóm tắt Chương 6 & Nguyên tắc Cốt lõi

- **Phép gán tuần tự dùng `<=`:** Trong khối `always @(posedge i_clk ...)`, dùng phép gán không chặn (`<=`) để mô phỏng khớp phần cứng Flip-Flop và tránh *Race Condition*.
- **Phép gán tổ hợp dùng `=`:** Trong khối `always @(*)`, dùng phép gán chặn (`=`) để giá trị trung gian cập nhật tức thời đúng bản chất mạch tổ hợp.
- **Không trộn `=` và `<=`:** Tránh dùng đồng thời cả hai loại phép gán trong cùng một khối `always` hoặc cho cùng một tín hiệu.
- **Một nguồn lái duy nhất:** Mỗi biến `reg` chỉ được gán trong một khối `always` duy nhất để tránh lỗi *Multi-driver*.
- **Phòng tránh Latch và vòng lặp tổ hợp:** Gán giá trị mặc định ở đầu khối `always @(*)` (hoặc phủ đủ mọi nhánh) và không tạo đường phản hồi tổ hợp không qua Flip-Flop.
- **Chiến lược Reset chuẩn vi mạch:** Ưu tiên cầu Reset Bridge (*Async-Assert, Sync-Release*) kết hợp 2 Flip-Flop để kích hoạt tức thì và nhả Reset đồng bộ tránh vi phạm Recovery/Removal.
- **Chia tần bằng xung `o_tick`:** Giữ một miền xung nhịp gốc sạch, đưa `o_tick` vào chân Clock Enable thay vì tạo clock từ logic tổ hợp; đồng bộ tín hiệu nút nhấn bất đồng bộ bằng bộ 2-FF trước khi phát hiện cạnh.

### Bảng Kế thừa IP Chương 6

| Hạng mục | Tệp / Module cốt lõi | Vai trò trong chuỗi kế thừa toàn giáo trình |
| :--- | :--- | :--- |
| **Kế thừa từ chương trước** | Event Queue (Mục 3.7), `bin8_to_bcd3_dabble` và `mcu_alu_behav_top` (Chương 5) | Chứng minh cơ chế `=` vs `<=` từ Event Queue và bọc tầng thanh ghi ngõ ra đồng bộ cho lõi MCU ALU |
| **Xây dựng tại Chương 6** | `ex01_blocking_nba_race.v`, `ex02_rtl_pitfalls_and_ff_lib.v`, `ex03_reset_shift_counter_edge.v` (`reset_bridge_async_sync`, `counter_updn_mod_n`, `edge_detector_sync`), `ex04_seq_mcu_alu_mux7seg.v` | Cung cấp cầu Reset Bridge, bộ đếm Modulo-N xuất `tick`, mạch phát hiện cạnh 2-FF/3-FF và **Phiên bản 3 của MCU ALU Tuần tự quét 3 LED 7 đoạn** |
| **Tái sử dụng ở chương sau** | `ex03_reset_shift_counter_edge.v`, `ex04_seq_mcu_alu_mux7seg.v` | Tái sử dụng làm nhân xử lý trong **Chương 7** (FSMD + FIFO), làm DUT cho **Chương 8** (Self-Checking Testbench) và làm miền lõi 100 MHz trong **Chương 9** (Capstone CDC) |

---

> **Học liệu đi kèm Chương 6:**  
> - **Bài tập chương:** [`Bai_Tap/Bai_Tap_Chuong_06.md`](../Bai_Tap/Bai_Tap_Chuong_06.md)  
> - **Slide bài giảng:** [`Slide_Chuong_06_Phep_Gan_Thu_Tuc_Va_Mach_Tuan_Tu.pptx`](../Slide_Bai_Giang/Slide_Chuong_06_Phep_Gan_Thu_Tuc_Va_Mach_Tuan_Tu.pptx) · [Bản Markdown](../Slide_Bai_Giang/Slide_Chuong_06_Phep_Gan_Thu_Tuc_Va_Mach_Tuan_Tu.md)
