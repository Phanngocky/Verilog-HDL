# Phụ lục D. Đề cương 10 Bài Lab Thực hành Thiết kế Số với Verilog HDL trên FPGA DE25-Standard

> **Thông tin Học phần Thực hành:**
> - **Tên học phần:** Thực hành Thiết kế Hệ thống Số và Vi mạch với Verilog HDL
> - **Thời lượng:** 10 bài Lab × 4 giờ = 40 giờ thực hành.
> - **Đối tượng:** Người học năm 2 chuyên ngành Thiết kế Vi mạch, đã hoàn thành phần lý thuyết Verilog HDL và có kỹ năng cơ bản về mô phỏng trên ModelSim/Questa.
> - **Môi trường phần mềm & phần cứng:** Intel Quartus Prime Pro / Standard Edition, ModelSim / QuestaSim, Kit phát triển FPGA **DE25-Standard** (Intel Cyclone V SoC / MAX 10).
> - **Định hướng cốt lõi:** Thiết kế RTL chuẩn công nghiệp, kiểm chứng tự động (Verification), tổng hợp logic (Synthesis) và hiện thực hóa phần cứng thực tế (FPGA Implementation).

---

## I. Nguyên tắc Xây dựng & Quy chuẩn Thực hiện

Hệ thống 10 bài Lab được xây dựng dựa trên **5 nguyên tắc sư phạm và kỹ thuật vi mạch**:

1. **Đi từ đơn giản đến phức tạp:** Mạch tổ hợp → Mạch tuần tự → Máy trạng thái hữu hạn (FSM) → Đường dữ liệu (Datapath) → Hệ thống tích hợp SoC thu nhỏ.
2. **Mỗi bài Lab tạo ra IP tái sử dụng được:** Toàn bộ các module thiết kế ở bài trước trở thành thư viện IP (*Intellectual Property*) sẵn sàng để gọi lại trong các bài tiếp theo, không viết lại từ đầu.
3. **Mô phỏng trước, triển khai phần cứng sau:** Kiểm chứng dạng sóng và viết Self-Checking Testbench để bắt hết lỗi logic trước khi nạp bitstream lên board FPGA; không dùng board mạch để dò lỗi thay cho Testbench.
4. **Phân tách thiết kế RTL và tầng giao tiếp phần cứng (Board I/O):** Người học tập trung hoàn thiện logic thuật toán bên trong; lớp bọc `board_io` và dự án mẫu (*Golden Project Template*) đảm nhận việc chuẩn hóa chân phần cứng, xử lý cực tính tích cực mức thấp (*Active-Low*) và phối hợp điện áp.
5. **Sản phẩm xuyên suốt:** Toàn bộ các IP xây dựng từ Lab 1 đến Lab 9 hội tụ thành sản phẩm Capstone ở Lab 10: **Trạm đo và cảnh báo cảm biến mini**.

```mermaid
%%{init: {"flowchart": {"minNodeWidth": 620}} }%%
flowchart TD
    subgraph Lab_Structure ["Cấu trúc Chuẩn hóa của Mỗi Bài Lab"]
        P1["Pre-lab (Chuẩn bị ở nhà) - Phân tích yêu cầu, vẽ sơ đồ khối, bảng chân trị/FSM"] --> P2["Ex1 - Ex2 (Nền tảng RTL) - Xây dựng và kiểm chứng các module thành phần cơ sở"]
        P2 --> P3["Ex3 (Trọng tâm bắt buộc) - Thiết kế tích hợp, mô phỏng và nạp kit FPGA DE25"]
        P3 --> P4["Ex4 (Mở rộng và Tối ưu) - Phân tích định thời STA và tối ưu tài nguyên ALM"]
        P4 --> P5["Ex5 (Thử thách nâng cao) - Tự động hóa kiểm thử hồi quy ca biên ngẫu nhiên"]
        P5 --> P6["Post-lab (Báo cáo tổng kết) - Dạng sóng ModelSim, tài nguyên và Timing Slack"]
    end
```

> [!NOTE]
> **Quy định Phân cấp Nhiệm vụ trong Buổi học:**
> - **Ex1 – Ex3:** Phần cốt lõi bắt buộc hoàn thành và nghiệm thu tại bàn thực hành trong buổi học.
> - **Ex4:** Phần tiêu chuẩn thực hiện khi hoàn thành sớm phần cốt lõi.
> - **Ex5:** Phần thử thách chuyên sâu, có thể thực hiện theo nhóm hoặc hoàn thiện tự học có hướng dẫn.

---

## II. Nội dung Chi tiết 10 Bài Lab Thực hành

> [!TIP]
> **Mục riêng Thực hành Vi mạch & FPGA:** Toàn bộ hệ thống 10 bài thực hành chi tiết, phiếu bài tập Pre-lab, kịch bản kiểm chứng tự động và toàn bộ mã nguồn Verilog / ModelSim được tổ chức trong thư mục chuyên biệt: [Thư mục PRACTICE](../PRACTICE/README.md).

---

### Lab 1. FPGA Design Flow và Mạch Tổ hợp Cơ bản ([Xem tài liệu chi tiết bài Lab 1](../PRACTICE/lab-01-fpga-flow-va-mach-to-hop.md))

> **Mục tiêu:** 
> - Nắm vững quy trình thiết kế số hoàn chỉnh trên FPGA: Soạn thảo RTL → Mô phỏng chức năng → Tổng hợp logic → Gán chân I/O → Phân tích định thời → Nạp file cấu hình lên chip.
> - Hiểu mối liên hệ giữa cú pháp Verilog, sơ đồ mạch sau tổng hợp (RTL Viewer) và trạng thái hiển thị vật lý trên board DE25-Standard.
> - Xây dựng các IP nền tảng dùng chung cho toàn bộ khóa học: tầng bọc phần cứng `board_io`, thư viện cổng logic cơ bản, và bộ dồn kênh MUX 4:1.

| Bài tập | Phân loại | Nội dung thực hành chi tiết | Yêu cầu chuẩn đầu ra |
| :---: | :---: | :--- | :--- |
| **Ex1** | Cốt lõi | Khởi động Intel Quartus, mở dự án mẫu DE25-Standard, biên dịch dự án nền và nạp file `.sof` qua USB-Blaster II. | Hoàn thành quy trình nạp bitstream lên board; kiểm tra các LEDR chớp tắt theo xung nhịp mẫu. |
| **Ex2** | Cốt lõi | Thiết kế các cổng logic cơ bản (AND, OR, NOT, XOR, NAND, NOR) sử dụng phép gán liên tục `assign`. | Module logic cổng cơ bản biên dịch sạch `Errors: 0, Warnings: 0`, kiểm chứng bảng chân trị trên ModelSim. |
| **Ex3** | Trọng tâm | Thiết kế mạch điều khiển chọn kênh tín hiệu (MUX 4:1) bằng cả hai phong cách: `assign` và `always @(*)`; tích hợp với `board_io` điều khiển LED theo SW. | Mạch chọn kênh điều khiển LEDR[0] theo 2 công tắc gạt chọn `SW[1:0]` và 4 công tắc dữ liệu `SW[5:2]`, nạp nghiệm thu trên board DE25. |
| **Ex4** | Tiêu chuẩn | Thiết kế mạch tổ hợp phân cấp: ghép nối 4 module MUX 4:1 1-bit để tạo thành bộ chọn dữ liệu 4-bit 4 kênh. | Sơ đồ phần cứng phân cấp rõ ràng trên RTL Viewer của Quartus; phân tích số lượng ALMs/LUTs tiêu thụ. |
| **Ex5** | Thử thách | Viết Testbench tự kiểm tra (Self-Checking Testbench) quét vét cạn 64 tổ hợp đầu vào của MUX 4:1; đối chiếu tự động với mô hình tham chiếu. | Testbench tự động báo `ALL PASS` trên Transcript ModelSim mà không cần quan sát dạng sóng bằng mắt. |

---

#### 1. Pre-lab (Chuẩn bị lý thuyết và công cụ)

Trước khi vào phòng thực hành, người học hoàn thành các câu hỏi và bài tập sau vào vở chuẩn bị thí nghiệm:

1. **Bảng chân trị và đại số Boolean:**
   - Lập bảng chân trị và viết phương trình logic ngõ ra cho 6 cổng logic cơ bản: AND, OR, NOT, XOR, NAND, NOR 2 ngõ vào $A$ và $B$.
   - Chứng minh bằng đại số Boolean rằng cổng NAND là cổng vạn năng (Universal Gate): hãy viết biểu thức thực hiện các hàm NOT, AND, OR chỉ sử dụng toán tử NAND.
2. **Phân biệt toán tử trong Verilog:**
   - Trình bày sự khác nhau giữa toán tử logic (`!`, `&&`, `||`) và toán tử theo bit (`~`, `&`, `|`, `^`).
   - Cho hai thanh ghi 4-bit `A = 4'b1010` và `B = 4'b0101`. Xác định giá trị ngõ ra (kèm độ rộng bit) của các biểu thức sau:
     - `w1 = A & B;`
     - `w2 = A && B;`
     - `w3 = ~A;`
     - `w4 = !A;`
3. **Phép gán liên tục vs Khối thủ tục tổ hợp:**
   - Khi nào ngõ ra trong Verilog phải khai báo kiểu `wire`, khi nào bắt buộc khai báo kiểu `reg`?
   - Một biến kiểu `reg` được gán trong khối `always @(*)` có bị tổng hợp thành Flip-Flop phần cứng không? Giải thích điều kiện để khối `always @(*)` tổng hợp ra mạch tổ hợp thuần túy (không chốt ngầm Latch).
4. **Khảo sát sơ đồ nguyên lý Kit FPGA DE25-Standard:**
   - Tra cứu tài liệu hướng dẫn sử dụng (*User Manual*) của board DE25-Standard: Xác định mã chân FPGA kết nối với các công tắc gạt `SW[9:0]`, nút nhấn `KEY[3:0]` và các đèn `LEDR[9:0]`.
   - Giải thích bản chất mạch điện của nút nhấn tích cực mức thấp (*Active-Low*): Tại sao khi thả nút nhấn, chân FPGA nhận mức logic 1, và khi bấm nút nhấn, chân FPGA nhận mức logic 0?

---

#### 2. Ex1: Quy trình Thiết kế FPGA trên Intel Quartus Prime và Nạp Kit DE25-Standard

Bài tập Ex1 giúp người học làm quen toàn bộ chu trình phát triển phần cứng từ dự án mẫu (*Golden Project Template*), quy trình biên dịch và thao tác nạp file cấu hình lên chip FPGA thực tế.

```mermaid
%%{init: {"flowchart": {"minNodeWidth": 220}} }%%
flowchart LR
    S1["1. Mở Project Template - Tệp .qpf và .qsf"] --> S2["2. Analysis và Synthesis - Kiểm tra logic RTL"]
    S2 --> S3["3. Fitter (Place và Route) - Định tuyến ALM"]
    S3 --> S4["4. Assembler - Xuất tệp bitstream .sof"]
    S4 --> S5["5. Programmer - Nạp cáp USB Blaster II"]
```

- **Bước 1: Mở dự án mẫu Quartus Prime:**
  - Khởi động phần mềm **Intel Quartus Prime Pro Edition** (hoặc Standard Edition).
  - Chọn `File -> Open Project...`, trỏ tới thư mục dự án mẫu `DE25_Standard_Golden_Top.qpf`.
  - Mở tệp cài đặt `DE25_Standard_Golden_Top.qsf` để quan sát cách công cụ gán chân (*Pin Assignment*) và chuẩn điện áp I/O Standard (`3.3-V LVTTL`).
- **Bước 2: Biên dịch toàn bộ thiết kế (Full Compilation):**
  - Nhấn tổ hợp phím `Ctrl + L` hoặc nhấn biểu tượng nút `Start Compilation` trên thanh công cụ.
  - Quan sát cửa sổ *Tasks* và *Processing*: Công cụ tuần tự thực hiện 4 giai đoạn cốt lõi:
    1. **Analysis & Synthesis:** Phân tích cú pháp RTL Verilog và suy luận các phần tử logic Look-Up Table (LUT), Flip-Flop, MUX.
    2. **Fitter (Place & Route):** Phân bổ vị trí các khối logic vào các ô Logic Array Blocks (LABs) và định tuyến đường dây kết nối vật lý trên chip Cyclone V / MAX 10.
    3. **Assembler:** Đóng gói sơ đồ đấu nối và bảng chân trị thành tệp nhị phân bitstream nạp trực tiếp vào bộ nhớ SRAM cấu hình của chip (`.sof` — *SRAM Object File*).
    4. **Timing Analyzer:** Phân tích định thời tĩnh STA để kiểm tra tần số hoạt động tối đa $f_{\text{max}}$ và các vi phạm trễ giữ (*Hold Time*) hay trễ thiết lập (*Setup Time*).
  - Đảm bảo thanh trạng thái báo xanh hoàn tất: `0 Errors, 0 Warnings`.
- **Bước 3: Nạp cấu hình lên kit FPGA DE25-Standard:**
  - Cắm cáp USB nối từ cổng USB-Blaster II của board DE25 vào cổng USB của máy tính. Bật công tắc nguồn của board (`POWER switch`).
  - Trên Quartus, chọn `Tools -> Programmer`.
  - Nhấp nút `Hardware Setup...`, chọn thiết bị nạp là **DE-SoC [USB-1]** (hoặc **USB-BlasterII**).
  - Nhấp nút `Auto Detect` để phần mềm quét chuỗi JTAG. Chọn đúng thiết bị FPGA mục tiêu.
  - Nhấp đúp vào dòng thiết bị FPGA, nhấp `Change File...` và chọn tệp `.sof` vừa tạo ra trong thư mục `output_files/`.
  - Tích chọn ô **Program/Configure**, sau đó nhấn nút **Start**.
  - Quan sát thanh tiến trình đạt $100\%$ (*Successful*). Các đèn LED trên board sẽ bắt đầu hoạt động theo chương trình mẫu.

---

#### 3. Ex2: Thiết kế Module Cổng Logic Cơ bản (`basic_gates.v`)

Thiết kế module tổ hợp cơ bản thực hiện đồng thời 6 phép toán logic nền tảng bằng ngôn ngữ Verilog-2001.

- **Đặc tả giao tiếp:**
  - Ngõ vào: Hai tín hiệu logic 1-bit `i_a` và `i_b`.
  - Ngõ ra: Sáu tín hiệu logic 1-bit tương ứng: `o_and`, `o_or`, `o_not_a`, `o_xor`, `o_nand`, `o_nor`.
- **Khung Giao tiếp RTL (`basic_gates.v` — Starter Skeleton):**

```verilog
`timescale 1ns/1ps
`default_nettype none

module basic_gates (
    input  wire i_a,
    input  wire i_b,
    output wire o_and,
    output wire o_or,
    output wire o_not_a,
    output wire o_xor,
    output wire o_nand,
    output wire o_nor
);

    // Người học hoàn thiện 6 phép gán liên tục (assign) cho các cổng cơ bản tại đây

endmodule
`default_nettype wire
```

- **Yêu cầu Testbench (`tb_basic_gates.v`):**
  - Người học tự viết Testbench quét đủ 4 tổ hợp đầu vào `{i_a, i_b} = 2'b00 .. 2'b11`, chờ `#10` sau mỗi tổ hợp và dùng `$display` in bảng chân trị kiểm tra đối chiếu. *(Mã nguồn đáp án đầy đủ được lưu riêng trong gói tài liệu Giảng viên).*

- **Thực hành trên ModelSim:**
  1. Khởi động ModelSim, chuyển thư mục làm việc về `src/lab01`.
  2. Biên dịch: `vlog -vlog01compat -lint basic_gates.v tb_basic_gates.v`.
  3. Mô phỏng: `vsim work.tb_basic_gates`.
  4. Mở cửa sổ Waveform (`view wave`), kéo các tín hiệu vào và chạy lệnh `run -all`. Quan sát bảng chân trị hiển thị trên màn hình Transcript.
- **Khảo sát sơ đồ mạch trên Quartus RTL Viewer:**
  - Sau khi tổng hợp `basic_gates.v` trên Quartus, chọn `Tools -> Netlist Viewers -> RTL Viewer`.
  - Người học chụp lại sơ đồ các cổng logic suy luận được và so sánh với sơ đồ trong `Technology Map Viewer` (nơi logic được gom vào ô Look-Up Table ALM).

---

#### 4. Ex3 (Bài tập Trọng tâm): Thiết kế Mạch Dồn kênh MUX 4:1 và Triển khai Phần cứng trên DE25-Standard

Bộ dồn kênh (Multiplexer — MUX) là khối tổ hợp cốt lõi xuất hiện khắp nơi trong các đường dẫn dữ liệu (Datapath). Bài tập này yêu cầu người học thiết kế module MUX 4:1, so sánh hai phong cách mô tả và tích hợp với tầng bọc phần cứng `board_io` để nạp chạy trực tiếp trên kit DE25-Standard.

```mermaid
%%{init: {"flowchart": {"minNodeWidth": 240}} }%%
flowchart LR
    SW_SEL["Công tắc SW[1:0] - (Tín hiệu chọn kênh)"] --> MUX["Bộ dồn kênh MUX 4:1 - (mux4_comb)"]
    SW_DATA["Công tắc SW[5:2] - (4 kênh dữ liệu d0..d3)"] --> MUX
    MUX --> LED_OUT["Đèn LEDR[0] - (Ngõ ra kết quả)"]
    SW_DATA --> LED_ECHO1["Đèn LEDR[5:2] - (Hiển thị dữ liệu vào)"]
    SW_SEL --> LED_ECHO2["Đèn LEDR[9:8] - (Hiển thị kênh chọn)"]
```

- **Khung Giao tiếp MUX 4:1 hai phong cách (`mux4_comb.v` — Starter Skeleton):**

```verilog
`timescale 1ns/1ps
`default_nettype none

// Cách 1: Phong cách thủ tục tổ hợp dùng always @(*) và case
module mux4_comb (
    input  wire [3:0] i_d,    // 4 kênh dữ liệu ngõ vào: d3, d2, d1, d0
    input  wire [1:0] i_sel,  // Tín hiệu điều khiển chọn kênh 2-bit
    output reg        o_y     // Ngõ ra chọn kênh
);

    // Người học hoàn thiện khối always @(*) với câu lệnh case và nhánh default tại đây

endmodule

// Cách 2: Phong cách luồng dữ liệu dùng assign và toán tử 3 ngôi
module mux4_assign (
    input  wire [3:0] i_d,
    input  wire [1:0] i_sel,
    output wire       o_y
);

    // Người học hoàn thiện biểu thức assign 3 ngôi tại đây

endmodule
`default_nettype wire
```

- **Tầng Giao tiếp Phần cứng Chuyên biệt (`board_io.v` — Cấp sẵn trong Golden Project Template):**
  - Trên board DE25-Standard, nút nhấn `KEY[3:0]` được thiết kế kiểu kéo lên (*Pull-Up*): Khi không nhấn, chân FPGA nhận mức 1; khi nhấn xuống nối mass, chân FPGA nhận mức 0 (*Active-Low*).
  - Tầng `board_io` tự động đảo cực tính `~i_key_raw`, giúp toàn bộ logic nội bộ bên trong hệ thống luôn làm việc với quy ước chuẩn: $1$ là kích hoạt (nhấn), $0$ là nhả nút.

```verilog
`timescale 1ns/1ps

module board_io (
    input  wire [3:0] i_key_raw,   // 4 nut nhan vat ly tren board DE25 (Active-Low)
    input  wire [9:0] i_sw_raw,    // 10 cong tac gat SW[9:0] (Active-High)
    output wire [3:0] o_key,       // Nut nhan da duoc dao cuc tinh (Active-High)
    output wire [9:0] o_sw         // Cong tac gat truyen thang
);

    assign o_key = ~i_key_raw;
    assign o_sw  = i_sw_raw;

endmodule
```

- **Khung Giao tiếp Module Tầng đỉnh Triển khai FPGA (`top_lab01.v`):**

```verilog
`timescale 1ns/1ps
`default_nettype none

module top_lab01 (
    input  wire [3:0] KEY,      // 4 nút nhấn trên board DE25 (Active-Low)
    input  wire [9:0] SW,       // 10 công tắc gạt trên board DE25
    output wire [9:0] LEDR      // 10 đèn LED đỏ trên board DE25
);

    // Người học gọi khởi tạo (instantiate) board_io và mux4_comb,
    // đồng thời ánh xạ w_mux_out -> LEDR[0], w_sw[5:2] -> LEDR[5:2], w_sw[1:0] -> LEDR[9:8]

endmodule
`default_nettype wire
```

- **Quy trình nghiệm thu trên board DE25-Standard:**
  1. Biên dịch dự án có module đỉnh là `top_lab01`.
  2. Nạp file `.sof` vào board qua Quartus Programmer.
  3. Gạt các công tắc `SW[5:2]` với giá trị mẫu, ví dụ `4'b1010` ($d_3=1, d_2=0, d_1=1, d_0=0$).
  4. Lần lượt gạt các công tắc chọn `SW[1:0]` từ `00` đến `11`, quan sát trạng thái của đèn `LEDR[0]`. Đèn phải sáng/tắt tương ứng đúng với giá trị của bit được chọn.

---

#### 5. Ex4 (Mở rộng & Tối ưu): Thiết kế Mạch Tổ hợp Phân cấp và Phân tích PPA

Trong thiết kế vi mạch công nghiệp, các khối chức năng lớn luôn được ghép nối phân cấp từ các module nhỏ đã được kiểm chứng nhằm tái sử dụng mã nguồn và giảm thiểu rủi ro thiết kế.

- **Yêu cầu kỹ thuật:** Thiết kế bộ dồn kênh 4 kênh cho bus dữ liệu 4-bit (`mux4_4b_hier.v`). Thay vì viết một khối `case` đơn lẻ, người học sử dụng vòng lặp `generate` để ghép nối phân cấp từ 4 thực thể của module `mux4_comb` 1-bit đã hoàn thành ở Ex3.
- **Khung Giao tiếp RTL (`mux4_4b_hier.v` — Starter Skeleton):**

```verilog
`timescale 1ns/1ps
`default_nettype none

module mux4_4b_hier (
    input  wire [3:0] i_d0,   // Kênh dữ liệu 0 (4-bit)
    input  wire [3:0] i_d1,   // Kênh dữ liệu 1 (4-bit)
    input  wire [3:0] i_d2,   // Kênh dữ liệu 2 (4-bit)
    input  wire [3:0] i_d3,   // Kênh dữ liệu 3 (4-bit)
    input  wire [1:0] i_sel,  // Tín hiệu chọn kênh 2-bit
    output wire [3:0] o_y     // Bus ngõ ra dữ liệu 4-bit
);

    // Người học dùng genvar và khối generate-for ghép 4 thực thể mux4_comb tại đây

endmodule
`default_nettype wire
```

- **Phân tích báo cáo PPA (Power - Performance - Area):**
  - Mở báo cáo tổng hợp Quartus: `Compilation Report -> Fitter -> Resource Section -> Resource Utilization by Entity`.
  - Xác định chính xác số lượng ALMs (*Adaptive Logic Modules*) hoặc LUTs tiêu thụ cho thiết kế phân cấp so với thiết kế viết trực tiếp bằng toán tử chọn bit.
  - Phân tích trễ truyền lan đường dẫn dài nhất (*Worst-Case Propagation Delay*) trong báo cáo `Timing Analyzer -> Report Datasheet`.

---

#### 6. Ex5 (Thử thách Nâng cao): Testbench Tự Kiểm tra Toàn diện (Self-Checking Testbench)

Khi thiết kế vi mạch có nhiều ngõ vào, việc quan sát thủ công bằng mắt trên cửa sổ Waveform là không khả thi và rất dễ bỏ sót lỗi. Kỹ sư vi mạch luôn phải viết **Self-Checking Testbench** để công cụ tự động so sánh ngõ ra RTL với một mô hình toán học tham chiếu (*Golden Reference Model*).

- **Yêu cầu Thiết kế Self-Checking Testbench (`tb_mux4_comb_selfcheck.v`):**
  1. Khởi tạo song song cả hai DUT `mux4_comb` và `mux4_assign` để đối chiếu chéo (*Cross-Checking*).
  2. Dùng vòng lặp `for` quét vét cạn toàn bộ $2^6 = 64$ tổ hợp của vector `{i_sel, i_d}`.
  3. Xây dựng mô hình tham chiếu chuẩn (*Golden Reference Model*) `w_expected = r_d[r_sel]` và dùng phép so sánh 4-trạng thái (`!==`) để phát hiện cả lỗi giá trị `X`/`Z`.
  4. Tự động đếm `err_count` và in kết luận `[ALL PASS]` khi đạt 64/64 ca kiểm thử.

- **Kịch bản Chạy Mô phỏng Tự động (`run_lab01.do`):**
  Người học tự xây dựng kịch bản `.do` biên dịch bằng `vlog -vlog01compat -lint` và gọi `vsim` kiểm chứng liên tiếp Ex2 và Ex5. *(Toàn văn mã nguồn đáp án và kịch bản chuẩn được quản lý riêng trong thư mục `PRACTICE/INSTRUCTOR_SOLUTIONS/` của giảng viên).*

---

#### 7. Post-lab & Báo cáo Nghiệm thu

- **Phiếu Nghiệm thu Thực hành tại Bàn (Dành cho Giảng viên hướng dẫn):**

| Tiêu chí Đánh giá | Yêu cầu Kỹ thuật Cụ thể | Trọng số | Đánh giá (Đạt / Chưa đạt) |
| :--- | :--- | :---: | :---: |
| **1. Chuẩn bị Pre-lab** | Hoàn thành đầy đủ bảng chân trị, giải thích Active-Low và trả lời các câu hỏi lý thuyết vào vở chuẩn bị. | 20% | [ ] Đạt &nbsp;&nbsp; [ ] Chưa đạt |
| **2. Chất lượng Mã RTL** | Mã nguồn viết chuẩn Verilog-2001, thụt đầu dòng rõ ràng, biên dịch `Errors: 0, Warnings: 0`. | 20% | [ ] Đạt &nbsp;&nbsp; [ ] Chưa đạt |
| **3. Mô phỏng & Verification** | Dạng sóng Ex2 hiển thị đúng bảng chân trị; Testbench tự kiểm tra Ex5 báo `ALL PASS` 64/64 ca. | 25% | [ ] Đạt &nbsp;&nbsp; [ ] Chưa đạt |
| **4. Nghiệm thu Phần cứng** | Nạp bitstream thành công lên board DE25-Standard; mạch MUX 4:1 phản ứng chính xác theo các công tắc SW. | 25% | [ ] Đạt &nbsp;&nbsp; [ ] Chưa đạt |
| **5. Vấn đáp Kỹ thuật** | Trả lời lưu loát các câu hỏi vấn đáp về kiến trúc LUT và quy trình thiết kế FPGA. | 10% | [ ] Đạt &nbsp;&nbsp; [ ] Chưa đạt |

- **Câu hỏi Thu hoạch Báo cáo:**
  1. Trình bày sự khác biệt giữa trễ mô phỏng chức năng (*Functional Simulation*) và trễ thực tế trên chip FPGA (*Gate-Level / Hardware Timing*). Yếu tố nào gây ra độ trễ trên phần cứng thực tế?
  2. Tại sao việc đưa trực tiếp các nút nhấn cơ khí không qua tầng `board_io` vào mạch số có thể gây ra hiện tượng logic không đồng nhất trong toàn hệ thống?
  3. Cấu trúc bảng tra cứu Look-Up Table (LUT) 4 ngõ vào hoặc 6 ngõ vào trên FPGA thực hiện các hàm logic tổ hợp theo cơ chế nào? So sánh ưu thế của LUT so với mạng cổng logic rời rạc (ASIC Standard Cells).

---

### Lab 2. Mạch Số học và Khối Xây dựng Tổ hợp ([Xem tài liệu chi tiết bài Lab 2](../PRACTICE/lab-02-mach-so-hoc-va-khoi-to-hop.md))

> **Mục tiêu:** 
> - Thiết kế các khối số học nhị phân nền tảng trong Datapath: Bộ cộng Ripple-Carry, Bộ cộng/trừ số bù 2 có cờ tràn số.
> - Xây dựng thư viện các khối ghép nối tổ hợp: Bộ so sánh độ lớn, Bộ dồn kênh (MUX), Bộ giải mã (Decoder), Bộ mã hóa ưu tiên (Priority Encoder).

| Bài tập | Nội dung thực hành chi tiết | Yêu cầu chuẩn đầu ra |
| :---: | :--- | :--- |
| **Ex1** | Thiết kế module nửa cộng (**Half Adder**) và module cộng toàn phần 1-bit (**Full Adder**). | Kiểm chứng bảng chân trị trên ModelSim với đầy đủ cờ nhớ ngõ vào `Cin` và ngõ ra `Cout`. |
| **Ex2** | Ghép nối 4 bộ Full Adder thành Bộ cộng lan truyền cờ nhớ 4-bit (**Ripple-Carry Adder — RCA**). | Module `ripple_adder_4b` thực hiện cộng hai số 4-bit, quan sát trễ lan truyền cờ nhớ trên RTL Schematic. |
| **Ex3** | Thiết kế Bộ cộng/trừ 8-bit cho số bù 2 có ngõ vào điều khiển `i_sub` (0: cộng, 1: trừ) và cờ báo tràn số `o_overflow`. | Module `add_sub_8b` tính toán chính xác trên cả số có dấu và không dấu; phát hiện đúng tràn số bù 2. |
| **Ex4** | Thiết kế Bộ so sánh 8-bit (báo lớn hơn, bằng nhau, nhỏ hơn) và Bộ mã hóa ưu tiên 8 sang 3 (**Priority Encoder**). | Module `comparator_8b` và `priority_encoder_8to3` kiểm chứng chính xác với các tổ hợp đầu vào ngẫu nhiên. |
| **Ex5** | Thiết kế Bộ dồn kênh tham số hóa MUX 4:1, MUX 8:1 và Bộ giải mã 3 sang 8; đối chiếu giữa cách viết `case` và toán tử dịch bit. | Thư viện khối tổ hợp hoàn chỉnh, đối chiếu số lượng LUT sử dụng trong báo cáo tổng hợp Quartus. |

- **Pre-lab:**
  - Ôn tập biểu diễn số nguyên bù 2, phép cộng và phép trừ bằng cách cộng số bù 2.
  - Phân biệt bản chất của cờ nhớ (**Carry Flag**) và cờ tràn số có dấu (**Overflow Flag**).
  - Lập bảng chân trị của bộ mã hóa ưu tiên 8 sang 3.
- **IP tạo ra:** `half_adder`, `full_adder`, `ripple_adder_4b`, `add_sub_8b`, `comparator_8b`, `mux_param`, `decoder_3to8`, `priority_encoder_8to3`.
- **Lưu ý thiết kế:** Bộ số học ALU hoàn chỉnh được đưa về Lab 5 để gắn liền với kiến trúc Datapath. Lab 2 tập trung hoàn thiện các khối thành phần vi mạch tổ hợp độc lập.

---

### Lab 3. Mạch Tuần tự Đồng bộ và Quản lý Xung nhịp ([Xem tài liệu chi tiết bài Lab 3](../PRACTICE/lab-03-mach-tuan-tu-va-quan-ly-clock.md))

> **Mục tiêu:** 
> - Hiểu rõ cơ chế lưu trữ trạng thái của phần tử nhớ Flip-Flop nhạy cạnh, phân biệt Reset đồng bộ và bất đồng bộ.
> - Thiết kế các bộ đếm Modulo-N và bộ tạo xung nhịp kích hoạt (**Clock Enable / Tick Generator**).
> - Nắm vững kỹ thuật xử lý tín hiệu ngõ vào bất đồng bộ: Mạch đồng bộ 2 tầng (**2-FF Synchronizer**), mạch chống dội tiếp điểm cơ khí (**Debouncer**) và mạch phát hiện cạnh (**Edge Detector**).

| Bài tập | Nội dung thực hành chi tiết | Yêu cầu chuẩn đầu ra |
| :---: | :--- | :--- |
| **Ex1** | Thiết kế D Flip-Flop hỗ trợ Reset bất đồng bộ tích cực mức thấp và D Flip-Flop hỗ trợ Reset đồng bộ. | Module `dff_async_rst` và `dff_sync_rst`, kiểm chứng sự khác biệt khi nhả tín hiệu Reset trên ModelSim. |
| **Ex2** | Thiết kế Thanh ghi 8-bit đa chức năng có tín hiệu cho phép nạp (`i_load`), giữ nguyên dữ liệu (`i_hold`) và xóa xóa (`i_clr`). | Module `register_8b` cập nhật đồng bộ theo cạnh lên xung nhịp `i_clk`. |
| **Ex3** | Thiết kế Bộ đếm lên/xuống Modulo-N tham số hóa (`counter_updn_mod_n`) có chân Enable và cờ báo tràn `o_tick`. | Bộ đếm đếm chu kỳ từ 0 đến N - 1, xuất xung `o_tick` rộng đúng 1 chu kỳ xung nhịp hệ thống. |
| **Ex4** | Thiết kế bộ chia tần số phát xung Clock Enable 1 kHz và 1 Hz từ xung nhịp gốc 50 MHz của board DE25. | Module `tick_gen` tạo nhịp chuẩn để điều khiển LED chớp tắt chu kỳ 1 s mà không tạo ra miền clock mới. |
| **Ex5** | Xây dựng mạch điều hòa tín hiệu nút nhấn hoàn chỉnh: Đồng bộ 2-FF → Lọc chống dội → Phát hiện cạnh lên. | Module `btn_conditioner` giúp nút bấm cơ khí phát đúng duy nhất 1 xung kích hoạt sạch nhiễu mỗi lần nhấn. |

- **Pre-lab:**
  - Ôn tập nguyên lý hoạt động của D-FF, bảng đặc tính và giản đồ thời gian.
  - Phân tích rủi ro của hiện tượng chuyển tiếp không đồng thời giữa các bit nhị phân.
  - Tính toán số chu kỳ xung nhịp 50 MHz cần đếm để tạo xung Enable 1 kHz và 1 Hz.
- **IP tạo ra:** `dff`, `register_8b`, `counter_updn_mod_n`, `tick_gen`, `sync2_cdc`, `debouncer`, `edge_detector_2ff`, `btn_conditioner`.
- **Quy ước thiết kế đồng bộ:** Nên tránh tạo xung clock chậm bằng cách đưa ngõ ra bộ đếm vào chân clock của Flip-Flop khác (`assign new_clk = cnt[N];`). Toàn bộ hệ thống chạy trên một xung nhịp duy nhất `CLOCK_50`, các khối làm việc theo nhịp chậm thông qua xung kích hoạt **Clock Enable** (`if (w_tick_1hz)`).

---

### Lab 4. Thiết kế Máy Trạng thái Hữu hạn (FSM) ([Xem tài liệu chi tiết bài Lab 4](../PRACTICE/lab-04-thiet-ke-fsm.md))

> **Mục tiêu:** 
> - Nắm vững phương pháp chuyển đổi từ mô tả chức năng sang đồ thị trạng thái (**State Diagram**), bảng chuyển trạng thái và mã RTL chuẩn.
> - Phân biệt mô hình **Moore FSM** và **Mealy FSM**, áp dụng kỹ thuật **Registered Output** để triệt tiêu xung nhiễu quá độ (*Glitch*).
> - Cài đặt máy trạng thái an toàn (**Safe FSM**) có khả năng tự động khôi phục khi rơi vào trạng thái không hợp lệ.

| Bài tập | Nội dung thực hành chi tiết | Yêu cầu chuẩn đầu ra |
| :---: | :--- | :--- |
| **Ex1** | Thiết kế FSM Moore 3 trạng thái điều khiển chuỗi sáng LED theo phong cách chuẩn **3-Always Style**. | Module FSM Moore hoạt động ổn định, chuyển trạng thái đúng theo xung kích hoạt. |
| **Ex2** | Thiết kế FSM Mealy tương đương bài Ex1; đối chiếu sự khác biệt về độ trễ ngõ ra và số trạng thái yêu cầu. | Bảng so sánh đặc tính định thời giữa Mealy và Moore trên cửa sổ Waveform. |
| **Ex3** | Thiết kế Bộ phát hiện chuỗi bit nối tiếp `"1011"` cho phép gối đầu (*Overlapping Sequence Detector*). | Module `seq_detector_1011` bật cờ `o_match = 1` chính xác mỗi khi chuỗi `"1011"` xuất hiện trên ngõ vào. |
| **Ex4** | Thiết kế Bộ điều khiển Đèn giao thông ngã tư 4 pha (Xanh, Vàng, Đỏ, Chờ) có thời gian chuyển pha điều khiển qua bộ đếm. | Module `traffic_light_fsm` điều khiển các bộ đèn giao thông hiển thị đúng chu kỳ giây trên LEDR. |
| **Ex5** | So sánh phương pháp mã hóa trạng thái Binary vs One-Hot; viết Testbench ép trạng thái lỗi bằng lệnh `force` để kiểm tra khả năng tự phục hồi. | Module `safe_fsm` tự động nhảy về trạng thái `S_IDLE` khi bị tác động nhiễu vào trạng thái không hợp lệ. |

```mermaid
stateDiagram-v2
    [*] --> S_IDLE
    S_IDLE --> S_1 : i_bit == 1
    S_IDLE --> S_IDLE : i_bit == 0
    S_1 --> S_10 : i_bit == 0
    S_1 --> S_1 : i_bit == 1
    S_10 --> S_101 : i_bit == 1
    S_10 --> S_IDLE : i_bit == 0
    S_101 --> S_MATCH : i_bit == 1
    S_101 --> S_10 : i_bit == 0
    S_MATCH --> S_10 : i_bit == 0
    S_MATCH --> S_1 : i_bit == 1
```

- **Pre-lab:**
  - Vẽ đồ thị trạng thái cho bộ phát hiện chuỗi `"1011"` theo cả hai mô hình Moore và Mealy.
  - Lập bảng chuyển trạng thái và xác định giá trị ngõ ra ứng với từng trạng thái.
  - Lập bảng mã hóa trạng thái theo mã Gray và mã One-Hot.
- **IP tạo ra:** `fsm_moore_3st`, `fsm_mealy_3st`, `seq_detector_1011`, `traffic_light_controller`, `safe_fsm_onehot`.
- **Lưu ý kiểm chứng:** Thử thách kiểm tra khả năng phục hồi của FSM được thực hiện trong môi trường mô phỏng Testbench thông qua lệnh gán cưỡng bức có thời hạn (`force ... #delay; release ...;`). Tuyệt đối không dùng cấu trúc `force` trong mã RTL phần cứng tổng hợp.

---

### Lab 5. Kiến trúc Đường dữ liệu và Đường điều khiển (FSMD) ([Xem tài liệu chi tiết bài Lab 5](../PRACTICE/lab-05-datapath-va-controller-fsmd.md))

> **Mục tiêu:** 
> - Bước chuyển cốt lõi từ thiết kế các module riêng lẻ sang thiết kế một hệ thống số hoàn chỉnh có sự phân tách rõ ràng giữa **Đường dữ liệu (*Datapath*)** và **Đường điều khiển (*Control Path*)**.
> - Thiết kế khối số học logic **ALU 8-bit** đa chức năng có đầy đủ cờ trạng thái.
> - Hiện thực hóa máy trạng thái kèm đường dữ liệu (**FSMD**) thực hiện chuỗi phép toán theo giao thức bắt tay `start`/`done`.

| Bài tập | Nội dung thực hành chi tiết | Yêu cầu chuẩn đầu ra |
| :---: | :--- | :--- |
| **Ex1** | Thiết kế khối số học ALU 8-bit thực hiện các phép toán: `ADD`, `SUB`, `AND`, `OR`, `XOR`, `NOT`, `SHL`, `SHR`. | Module `alu_8b` tính toán chính xác trên bus dữ liệu 8-bit theo mã lệnh `i_op[2:0]`. |
| **Ex2** | Tích hợp 4 cờ trạng thái chuẩn vào ALU: Cờ Zero (Z), Cờ Carry (C), Cờ Negative (N), và Cờ Overflow (V). | Bộ cờ trạng thái phản ánh chính xác tính chất kết quả phép tính của ALU. |
| **Ex3** | Xây dựng khối Datapath: Ghép nối tập thanh ghi toán hạng (Register File), các bộ MUX chọn kênh và thanh ghi tích lũy ngõ ra. | Datapath hoàn chỉnh tiếp nhận các tín hiệu điều khiển `ctrl_*` và trả về các cờ trạng thái `sts_*`. |
| **Ex4** | Thiết kế module Bộ tích lũy số học (**Accumulator**) hỗ trợ nạp dữ liệu (`load`), xóa (`clear`), tích lũy cộng dồn (`add`). | Module `accumulator_8b` duy trì kết quả cộng dồn đồng bộ qua nhiều nhịp xung nhịp. |
| **Ex5** | Xây dựng FSM Controller điều phối Datapath thực hiện chuỗi tính toán tự động: $R = (A \times 2) + B - C$; giao tiếp qua tín hiệu `i_start` và `o_done`. | Hệ thống FSMD tích hợp hoàn chỉnh; nạp lên board DE25 nhập dữ liệu qua SW và hiển thị kết quả trên HEX. |

```mermaid
%%{init: {"flowchart": {"minNodeWidth": 250}} }%%
flowchart LR
    subgraph Controller ["Khối Điều khiển (Control Path FSM)"]
        F1["Trạng thái FSM - ST_IDLE, ST_FETCH, ST_EXEC, ST_DONE"]
        F1 -->|Tín hiệu điều khiển: ctrl_load, ctrl_alu_op, ctrl_mux_sel| D_IN
    end

    subgraph Datapath ["Khối Đường dữ liệu (Datapath)"]
        D_IN["Bộ MUX chọn Toán hạng A/B"] --> REG["Tập thanh ghi trung gian 4x8"]
        REG --> ALU_B["Khối ALU số học logic 8-bit"]
        ALU_B --> ACC["Thanh ghi Tích lũy Accumulator"]
        ALU_B -->|Cờ trạng thái: sts_zero, sts_overflow| F1
    end
```

- **Pre-lab:**
  - Vẽ sơ đồ khối chi tiết của Datapath, thể hiện rõ bề rộng từng bus tín hiệu.
  - Liệt kê toàn bộ danh sách tín hiệu điều khiển (`ctrl_*`) và tín hiệu trạng thái (`sts_*`).
  - Lập bảng bước thực thi (ASM Chart hoặc State Table) của FSM điều khiển qua từng chu kỳ xung nhịp.
- **Chiến lược Kiểm chứng Đa tầng (Multi-tier Verification):**
  - **TB1 (Kiểm thử Datapath):** Ép trực tiếp các tín hiệu điều khiển `ctrl_*` từ Testbench để kiểm tra độc lập các thao tác cộng, xóa, nạp thanh ghi.
  - **TB2 (Kiểm thử Controller):** Tạo cờ trạng thái giả lập để kiểm tra chuỗi chuyển trạng thái của FSM.
  - **TB3 (Kiểm thử Tích hợp):** Chạy toàn bộ hệ thống FSMD trên các tập toán hạng ngẫu nhiên, tự động đối chiếu với mô hình tham chiếu C/Verilog.
  - **Triển khai FPGA:** Gán ngõ vào với các công tắc `SW[7:0]`, nút nhấn `KEY[0]` làm `start`, hiển thị kết quả và cờ trên LEDR và LED 7 đoạn.
- **IP tạo ra:** `alu_8b`, `register_file`, `accumulator_8b`, `datapath_fsmd`, `controller_fsmd`, `fsmd_system_top`.

---

### Lab 6. Điều chế Độ rộng Xung (PWM) và Điều khiển Số ([Xem tài liệu chi tiết bài Lab 6](../PRACTICE/lab-06-pwm-va-digital-control.md))

> **Mục tiêu:** 
> - Vận dụng bộ đếm, bộ so sánh và thanh ghi để thiết kế mạch điều chế độ rộng xung (**PWM — Pulse-Width Modulation**).
> - Nắm vững mối quan hệ toán học giữa tần số xung nhịp hệ thống, tần số sóng mang PWM, độ phân giải bit và chu kỳ nhiệm vụ (**Duty Cycle**).
> - Hiện thực hóa ứng dụng điều khiển độ sáng LED theo thời gian (**LED Breathing / Dimming**) và điều khiển góc quay động cơ RC Servo / âm thanh còi Buzzer.

| Bài tập | Nội dung thực hành chi tiết | Yêu cầu chuẩn đầu ra |
| :---: | :--- | :--- |
| **Ex1** | Thiết kế bộ tạo xung PWM cơ bản có chu kỳ cố định và thanh ghi cài đặt ngưỡng so sánh độ rộng xung. | Module `pwm_basic` xuất dạng sóng xung vuông có Duty Cycle xác định trên ModelSim. |
| **Ex2** | Tích hợp giao tiếp công tắc gạt `SW[7:0]` để điều chỉnh trực tiếp Duty Cycle từ 0% đến 100% (256 mức). | Độ sáng của LED trên board DE25 thay đổi mượt mà theo giá trị nhị phân gạt trên SW. |
| **Ex3** | Thiết kế khối tự động tăng/giảm Duty Cycle tuần hoàn theo thời gian tạo hiệu ứng LED "thở" (**Breathing LED**). | LEDR mờ dần rồi sáng dần đều đặn với chu kỳ điều chế khoảng 2 s. |
| **Ex4** | Thiết kế module PWM tham số hóa (`parameter RESOLUTION = 8`); phân tích sự đánh đổi giữa tần số PWM và số mức phân giải. | Module `pwm_parameterized` biên dịch thành công với các độ phân giải 8-bit, 10-bit và 12-bit. |
| **Ex5** | Ứng dụng điều khiển: Xây dựng bộ điều khiển góc quay động cơ Servo SG90 (50 Hz, độ rộng xung 1 ms – 2 ms) hoặc bộ phát nốt nhạc qua còi Buzzer. | Động cơ Servo quay đúng các góc 0°, 90°, 180° tương ứng khi bấm các nút nhấn `KEY[2:0]`. |

- **Pre-lab:**
  - Tính toán giá trị bộ đếm để tạo tần số sóng mang PWM 1 kHz từ xung nhịp gốc 50 MHz.
  - Xác định công thức tính giá trị nạp thanh ghi so sánh ứng với độ rộng xung 1,0 ms (góc 0°), 1,5 ms (góc 90°) và 2,0 ms (góc 180°) của Servo SG90.
- **IP tạo ra:** `pwm_core`, `pwm_controller`, `led_breathing_gen`, `servo_pwm_controller`.
- **Lưu ý phần cứng:** Khi kết nối động cơ Servo hoặc còi Buzzer ngoài qua cổng mở rộng GPIO của board DE25, bắt buộc cấp nguồn 5 V ngoài cho động cơ và nối chung Mass (**GND**). Tín hiệu điều khiển từ chân FPGA là chuẩn 3,3 V LVTTL.

---

### Lab 7. Giao tiếp Truyền dữ liệu Nối tiếp UART ([Xem tài liệu chi tiết bài Lab 7](../PRACTICE/lab-07-giao-tiep-uart.md))

> **Mục tiêu:** 
> - Nắm vững nguyên lý truyền dữ liệu bất đồng bộ chuẩn **UART (Universal Asynchronous Receiver/Transmitter)** cấu hình 8N1.
> - Thiết kế bộ tạo tốc độ Baud (**Baud Rate Generator**), bộ phát (**UART Transmitter**) và bộ thu (**UART Receiver**) có cơ chế lấy mẫu vượt tần số (**Oversampling 16×**).
> - Xây dựng bộ phân tích lệnh (**Command Parser**) cho phép máy tính điều khiển phần cứng FPGA qua cổng COM ảo Terminal.

| Bài tập | Nội dung thực hành chi tiết | Yêu cầu chuẩn đầu ra |
| :---: | :--- | :--- |
| **Ex1** | Thiết kế module tạo tốc độ Baud `baud_gen` hỗ trợ các tốc độ tiêu chuẩn (9600, 115200 bps) từ xung nhịp 50 MHz. | Xung kích hoạt lấy mẫu `o_baud_tick` phát ra đều đặn với sai số tần số < 1%. |
| **Ex2** | Thiết kế bộ phát UART TX 8N1 đóng gói khung truyền gồm 1 bit Start, 8 bit dữ liệu (LSB truyền trước), 1 bit Stop. | Module `uart_tx` truyền chính xác các ký tự ASCII ra đường truyền; kiểm tra cờ báo bận `o_busy`. |
| **Ex3** | Thiết kế bộ thu UART RX có mạch lọc nhiễu đồng bộ 2-FF và lấy mẫu ở giữa bit (chu kỳ nhịp thứ 8 của xung 16×). | Module `uart_rx` thu nhận dữ liệu tin cậy, bật cờ `o_rx_done = 1` khi nhận trọn vẹn 1 byte. |
| **Ex4** | Ghép nối bộ phát và bộ thu thành hệ thống lặp vòng (**UART Echo Loopback**): ký tự gửi từ máy tính được board gửi ngược lại ngay lập tức. | Kết nối phần mềm Terminal (Tera Term / PuTTY) trên máy tính gõ bàn phím và nhận lại ký tự phản hồi chuẩn xác. |
| **Ex5** | Xây dựng Bộ xử lý tập lệnh (**Command Parser**): Nhận chuỗi ký tự điều khiển (ví dụ: gõ `'L'` kèm mã số để bật/tắt LED; gõ `'S'` để máy tính đọc trạng thái công tắc SW). | Hệ thống giao tiếp máy tính — vi mạch hai chiều hoạt động trơn tru qua giao diện dòng lệnh. |

```mermaid
sequenceDiagram
    participant PC as Máy tính (Terminal)
    participant RX as Bộ thu UART RX (FPGA)
    participant CP as Bộ giải mã lệnh Command Parser
    participant TX as Bộ phát UART TX (FPGA)

    PC->>RX: Gửi ký tự mã ASCII (ví dụ 'S')
    RX->>CP: Báo o_rx_done kèm rx_data[7:0]
    CP->>CP: Giải mã lệnh 'S' -> Đọc giá trị SW[7:0]
    CP->>TX: Kích hoạt tx_start kèm tx_data[7:0]
    TX->>PC: Truyền chuỗi phản hồi trạng thái về màn hình Terminal
```

- **Pre-lab:**
  - Tính toán giá trị ước số chia tần cho tốc độ 115200 bps với bộ lấy mẫu 16×: $N = \frac{50\text{ MHz}}{16 \times 115200}$.
  - Vẽ đồ thị trạng thái FSM của bộ phát TX (IDLE → START → DATA → STOP).
  - Vẽ đồ thị trạng thái FSM của bộ thu RX, giải thích cơ chế tìm điểm giữa của bit truyền để chống lệch pha xung nhịp.
- **IP tạo ra:** `baud_gen`, `uart_tx`, `uart_rx`, `uart_loopback`, `uart_command_parser`.
- **Lưu ý phần cứng trên DE25-Standard:**
  - Cổng USB-UART tích hợp sẵn trên board DE25 thuộc quyền quản lý của phân hệ chip cứng **HPS (ARM Cortex-A9)**.
  - Để kết nối trực tiếp với logic phần cứng FPGA fabric do người học tự thiết kế, bài thực hành sử dụng 2 chân GPIO trên đầu cắm 40-pin (kèm GND) kết nối qua mạch chuyển đổi **USB-to-UART TTL 3,3 V** cắm vào máy tính. Tuyệt đối không nối trực tiếp cổng COM RS-232 mức điện áp ±12 V vào chân GPIO của FPGA.

---

### Lab 8. Giao tiếp Chuẩn SPI và Đọc Dữ liệu Cảm biến ADC ([Xem tài liệu chi tiết bài Lab 8](../PRACTICE/lab-08-giao-tiep-spi-va-adc.md))

> **Mục tiêu:** 
> - Nắm vững giao thức truyền thông đồng bộ nối tiếp tốc độ cao **SPI (Serial Peripheral Interface)** với các chế độ cực tính và pha xung nhịp (**CPOL / CPHA**).
> - Thiết kế module điều khiển **SPI Master** và mô hình kiểm chứng **SPI Slave Model** trong Testbench.
> - Xây dựng driver giao tiếp đọc dữ liệu từ chip chuyển đổi tương tự — số **ADC TLA2518** (tích hợp trên board DE25 hoặc module rời), áp dụng thuật toán lọc trung bình trượt (**Moving Average**) và bộ so sánh ngưỡng kèm trễ (**Hysteresis Threshold Controller**).

| Bài tập | Nội dung thực hành chi tiết | Yêu cầu chuẩn đầu ra |
| :---: | :--- | :--- |
| **Ex1** | Thiết kế bộ điều khiển SPI Master tham số hóa hỗ trợ truyền/nhận 8-bit hoặc 16-bit đồng thời (Full-Duplex), cấu hình được CPOL và CPHA. | Module `spi_master` xuất chuẩn các đường `SCLK`, `MOSI`, `CS_N` và lấy mẫu chính xác trên `MISO`. |
| **Ex2** | Xây dựng mô hình kiểm thử `spi_slave_model` bên trong Testbench mô phỏng hành vi phản hồi thanh ghi của một cảm biến SPI. | Testbench tự động bắt tay, truyền gói lệnh và kiểm tra tính toàn vẹn của dữ liệu thu hồi. |
| **Ex3** | Thiết kế Driver đọc dữ liệu tuần tự từ chip ADC 8 kênh 12-bit **TLA2518**: Gửi lệnh chọn kênh và đọc kết quả chuyển đổi điện áp. | Module `adc_tla2518_driver` đọc liên tục giá trị điện áp tương tự từ kênh ngõ vào chỉ định. |
| **Ex4** | Thiết kế module xử lý số liệu: Bộ lọc trung bình trượt 8 mẫu gần nhất (**8-tap Moving Average Filter**) và khối quy đổi giá trị mã ADC sang điện áp thực tế mV. | Tín hiệu điện áp sau lọc mượt mà, giảm thiểu dao động nhiễu ngẫu nhiên ở các bit trọng số thấp (LSB). |
| **Ex5** | Xây dựng khối phát cảnh báo ngưỡng có đặc tính trễ (**Hysteresis**): Bật cờ cảnh báo khi $V_{\text{in}} > V_{\text{high}}$, chỉ tắt cảnh báo khi $V_{\text{in}} < V_{\text{low}}$ để chống rung tín hiệu. | Hệ thống cảnh báo hoạt động ổn định khi điện áp cảm biến dao động sát vùng biên ngưỡng. |

```mermaid
%%{init: {"flowchart": {"minNodeWidth": 240}} }%%
flowchart LR
    SENS["Điện áp Cảm biến Analog - (Biến trở / Cảm biến NTC)"] --> ADC["Chip ADC TLA2518 - (12-bit Analog-to-Digital)"]
    ADC -->|Giao tiếp 4 dây SPI| DRV["Module spi_master / adc_driver"]
    DRV -->|Dữ liệu 12-bit thô| FLT["Bộ lọc Trung bình Trượt - (Moving Average Filter)"]
    FLT -->|Dữ liệu điện áp sạch| CMP["Bộ so sánh Ngưỡng Trễ - (Hysteresis Controller)"]
    CMP --> ALM["Đèn LED Cảnh báo / Còi Buzzer"]
    FLT --> DISP["Hiển thị Điện áp trên HEX"]
```

- **Pre-lab:**
  - Ôn tập nguyên lý truyền thông SPI, phân tích giản đồ thời gian của 4 chế độ Mode 0, 1, 2, 3.
  - Đọc sơ đồ chân giao tiếp của chip ADC trên board DE25-Standard.
  - Phân tích nguyên lý của mạch so sánh có trễ Hysteresis và giải thích tại sao cần dùng trễ trong các ứng dụng cảnh báo cảm biến công nghiệp.
- **IP tạo ra:** `spi_master`, `spi_slave_model`, `adc_tla2518_driver`, `moving_average_filter`, `threshold_hysteresis_ctrl`.
- **Hỗ trợ từ Giảng viên:** Tài liệu Lab cung cấp sẵn sơ đồ ánh xạ chân, trình tự gửi lệnh khởi tạo cấu hình thanh ghi nội của TLA2518 và mô hình Slave Testbench để người học tập trung vào tư duy thiết kế FSM giao tiếp và thuật toán xử lý dữ liệu.

---

### Lab 9. Kiến trúc Bộ nhớ và Bộ đệm Dữ liệu ([Xem tài liệu chi tiết bài Lab 9](../PRACTICE/lab-09-bo-nho-va-fifo-dong-bo.md))

> **Mục tiêu:** 
> - Hiểu rõ cấu trúc tài nguyên nhớ phần cứng trong FPGA: Phân biệt mảng logic phân tán (**Distributed LUT RAM**) và các khối bộ nhớ chuyên dụng (**Block RAM / M10K**).
> - Thiết kế các khối nhớ chuẩn tổng hợp: ROM khởi tạo trước, RAM đơn cổng (**Single-Port RAM**), RAM hai cổng (**Simple Dual-Port RAM**).
> - Thiết kế hàng đợi FIFO đồng bộ (**Synchronous FIFO**) hoàn chỉnh sử dụng con trỏ mở rộng MSB và tích hợp thành bộ thu thập lưu trữ dữ liệu cảm biến (**Data Logger Buffer**).

| Bài tập | Nội dung thực hành chi tiết | Yêu cầu chuẩn đầu ra |
| :---: | :--- | :--- |
| **Ex1** | Thiết kế bộ nhớ chỉ đọc ROM 16 × 8-bit đồng bộ, nạp nội dung khởi tạo từ tệp hex văn bản bằng lệnh `$readmemh`. | Module `rom_sync` tổng hợp thành phần tử Block RAM trên FPGA; kiểm tra đọc dữ liệu đồng bộ sau 1 chu kỳ. |
| **Ex2** | Thiết kế RAM đồng bộ một cổng (**Single-Port RAM** 256 × 8-bit) có tín hiệu cho phép ghi `i_we`. | Module `ram_single_port` đọc/ghi dữ liệu chính xác trên cùng một đường bus địa chỉ. |
| **Ex3** | Thiết kế RAM hai cổng đơn giản (**Simple Dual-Port RAM**): 1 cổng ghi dữ liệu độc lập và 1 cổng đọc dữ liệu độc lập chạy chung xung nhịp. | Module `ram_dual_port` cho phép ghi mẫu cảm biến mới ở cổng A đồng thời đọc mẫu cũ ra cổng B trong cùng chu kỳ. |
| **Ex4** | Thiết kế bộ đệm hàng đợi FIFO đồng bộ tham số hóa chiều sâu `2^W` ngăn; tính toán chính xác các cờ trạng thái `o_full`, `o_empty` và `o_data_count`. | Module `sync_fifo` bảo vệ toàn vẹn dữ liệu, chống ghi tràn (Overflow) và chống đọc rỗng (Underflow). |
| **Ex5** | Tích hợp Bộ ghi nhận dữ liệu (**Data Logger**): Tự động lưu các mẫu đo từ ADC vào FIFO/RAM, sau đó kích hoạt truyền hàng loạt dữ liệu lên máy tính qua UART. | Dữ liệu đo điện áp cảm biến được lưu đệm và đẩy lên hiển thị đầy đủ trên màn hình Terminal máy tính. |

```mermaid
%%{init: {"flowchart": {"minNodeWidth": 520}} }%%
flowchart TD
    subgraph Memory_Architecture ["Kiến trúc Bộ đệm Hàng đợi FIFO Đồng bộ"]
        WP["Con trỏ ghi: r_wr_ptr[W:0] - Kèm bit mở rộng MSB phân biệt cờ"]
        RP["Con trỏ đọc: r_rd_ptr[W:0] - Kèm bit mở rộng MSB phân biệt cờ"]
        RAM_CORE["Lõi mảng nhớ Dual-Port RAM - Kích thước 2^W ngăn x DATA_W bit"]
        
        WP -->|Địa chỉ ghi: wr_ptr[W-1:0]| RAM_CORE
        RP -->|Địa chỉ đọc: rd_ptr[W-1:0]| RAM_CORE
        
        WP & RP --> FLAG_LOGIC["Khối Logic So sánh Cờ - Giải mã trạng thái Full/Empty/Count"]
        FLAG_LOGIC --> F1["o_empty = (wr_ptr == rd_ptr)"]
        FLAG_LOGIC --> F2["o_full = (wr_msb != rd_msb) và (wr_addr == rd_addr)"]
        FLAG_LOGIC --> F3["o_count = wr_ptr - rd_ptr"]
    end
```

- **Pre-lab:**
  - Phân biệt sự khác nhau giữa hành vi đọc bất đồng bộ (ngõ ra tổ hợp tức thời) và đọc đồng bộ (ngõ ra trễ 1 nhịp sau Flip-Flop).
  - Giải thích nguyên lý dùng bit phụ MSB để phân biệt trạng thái FIFO Đầy và FIFO Rỗng khi các bit địa chỉ bên dưới trùng nhau.
  - Phân tích cơ chế hoạt động của các cờ báo ngưỡng phụ: `o_almost_full` và `o_almost_empty`.
- **IP tạo ra:** `rom_sync`, `ram_single_port`, `ram_dual_port`, `sync_fifo`, `data_logger_buffer`.
- **Lưu ý tổng hợp:** Người học phân tích bảng báo cáo sử dụng tài nguyên nhớ (*Memory Utilization Report*) trong Quartus để xác nhận module RAM được tổng hợp thành khối phần cứng M10K chuyên dụng thay vì tiêu tốn hàng trăm ô logic ALMs/LUTs.

---

### Lab 10. Đồ án Tích hợp Hệ thống Số Hoàn chỉnh (Integrated RTL System) ([Xem tài liệu chi tiết bài Lab 10](../PRACTICE/lab-10-capstone-tram-canh-bao-cam-bien.md))

> **Mục tiêu:** 
> - Tổng hợp và tích hợp toàn bộ các IP phần cứng đã phát triển từ Lab 1 đến Lab 9 thành một sản phẩm hệ thống số hoàn chỉnh: **Trạm đo và Cảnh báo Cảm biến Mini**.
> - Nắm vững quy trình thiết kế hệ thống phân tầng: Phân chia cấu trúc phân cấp, quy chuẩn hóa giao tiếp giữa các module, xây dựng Testbench kiểm thử hồi quy (**Regression Testbench**).
> - Tối ưu hóa định thời STA, phân tích tài nguyên phần cứng và báo cáo bảo vệ đồ án thực hành trực tiếp trên board FPGA DE25-Standard.

```mermaid
%%{init: {"flowchart": {"minNodeWidth": 260}} }%%
flowchart TB
    subgraph HW_INPUT ["Tầng Cảm biến và Giao tiếp Người dùng"]
        POT["Biến trở Analog / Cảm biến NTC"] --> ADC_CHIP["Chip ADC TLA2518"]
        KEYS["Nút nhấn KEY[3:0]"] --> COND["Mạch điều hòa nút nhấn - (Sync2 + Debounce + Edge)"]
        SWS["Công tắc SW[9:0]"] --> COND
    end

    subgraph SYSTEM_TOP ["HỆ THỐNG TRẠM ĐO và CẢNH BÁO CẢM BIẾN MINI (RTL TOP)"]
        ADC_CHIP -->|Giao tiếp SPI| M1["1. Khối Thu thập Dữ liệu - (spi_master và adc_driver)"]
        M1 -->|Điện áp 12-bit thô| M2["2. Khối Xử lý Số liệu Lọc - (Moving Average Filter)"]
        
        M2 -->|Dữ liệu đã lọc| M3["3. Khối So sánh Ngưỡng Trễ - (Hysteresis Comparator)"]
        COND -->|Ngưỡng cài đặt từ SW| M3
        
        M2 -->|Dữ liệu mẫu đo| M4["4. Khối Lưu trữ Đệm Hàng đợi - (sync_fifo 8 ngăn số)"]
        
        M3 -->|Tín hiệu vi phạm ngưỡng| M5["5. Khối Cảnh báo Tức thời - (PWM Buzzer và Đèn nháy)"]
        
        M2 -->|Hiển thị giá trị mV| M6["6. Khối Quét LED 7 đoạn - (Time-multiplexed 4 HEX)"]
        
        M4 -->|Rút dữ liệu đệm| M7["7. Khối Giao tiếp UART - (Truyền nhận 115200 bps)"]
        
        SYS_FSM["8. Khối FSMD Điều khiển Trung tâm - (Quản lý 5 trạng thái vận hành)"]
        SYS_FSM -.->|Điều phối hoạt động| M1 & M3 & M4 & M7
    end

    subgraph HW_OUTPUT ["Tầng Hiển thị và Truyền thông Ngoài"]
        M6 --> HEX_LEDS["4 LED 7 đoạn HEX[3:0]"]
        M5 --> BUZZER["Còi Buzzer và LEDR Cảnh báo"]
        M7 --> PC_TERM["Máy tính PC (Terminal UART / Python GUI)"]
    end
```

### 1. Đặc tả Kỹ thuật của Hệ thống Trạm đo Cảm biến
1. **Thu thập dữ liệu:** Đọc liên tục điện áp tương tự từ biến trở hoặc cảm biến nhiệt độ qua kênh ADC với chu kỳ lấy mẫu 10 ms (điều phối bởi `tick_gen`).
2. **Lọc và xử lý:** Triệt tiêu xung nhiễu quá độ bằng bộ lọc trung bình trượt 8 mẫu, quy đổi kết quả sang đơn vị mili-vôn (0 mV – 3300 mV).
3. **Hiển thị trực quan:** Hiển thị điện áp đo được theo thời gian thực trên 4 LED 7 đoạn (dùng kỹ thuật quét ghép kênh thời gian để tiết kiệm chân I/O).
4. **Cảnh báo thông minh:** So sánh điện áp với ngưỡng cài đặt từ công tắc `SW[7:0]`. Nếu vượt ngưỡng an toàn, kích hoạt bộ tạo âm thanh PWM ra còi Buzzer và nhấp nháy đèn LEDR màu đỏ.
5. **Lưu trữ & Truyền thông:** Nhấn nút `KEY[1]` để chụp lưu mẫu đo vào hàng đợi FIFO. Khi người dùng bấm nút `KEY[2]` (hoặc gửi lệnh `'T'` từ máy tính), hệ thống tự động rút các mẫu từ FIFO và truyền chuỗi dữ liệu bảng dạng text lên phần mềm Terminal máy tính qua giao tiếp UART 115200 bps.

### 2. Các Bài tập Triển khai trong Lab 10
| Bài tập | Nội dung thực hành chi tiết | Yêu cầu chuẩn đầu ra |
| :---: | :--- | :--- |
| **Ex1** | Phân tích yêu cầu, xây dựng lược đồ phân cấp module toàn hệ thống và định nghĩa tệp header chuẩn hóa kết nối bus. | Sơ đồ kiến trúc hệ thống phân tầng và bảng giao tiếp tín hiệu nội bộ hoàn chỉnh. |
| **Ex2** | Tích hợp đường dữ liệu chính: Ghép nối Driver ADC → Bộ lọc trung bình trượt → Khối FIFO đệm → Bộ quét 4 LED 7 đoạn. | Đường dữ liệu Datapath hoạt động thông suốt từ cổng vào cảm biến đến màn hình hiển thị. |
| **Ex3** | Thiết kế khối FSM Điều khiển trung tâm (**System Controller**) quản lý các trạng thái hoạt động: `ST_IDLE`, `ST_SAMPLE`, `ST_ALARM`, `ST_DUMP_UART`. | Hệ thống chuyển đổi chế độ làm việc nhịp nhàng, đáp ứng tức thời các lệnh điều khiển từ nút nhấn và UART. |
| **Ex4** | Xây dựng Testbench kiểm thử hồi quy (**Regression Testbench**) mô phỏng toàn diện chu trình thu thập, cảnh báo và truyền dữ liệu. | Toàn bộ các ca kiểm thử chức năng tự động báo `TEST PASSED` trên Transcript ModelSim. |
| **Ex5** | Tổng hợp toàn bộ hệ thống bằng Quartus, kiểm tra báo cáo định thời STA (Setup Slack > 0, Hold Slack > 0), nạp cấu hình và nghiệm thu trực tiếp trên kit DE25-Standard. | Bản báo cáo nghiệm thu kỹ thuật hoàn chỉnh; hệ thống chạy ổn định và trình diễn thành công trước hội đồng giảng viên. |

---

## III. Bảng Tổng hợp Quản lý Kế thừa IP Xuyên suốt 10 Lab

Một trong những tiêu chí quan trọng nhất của kỹ sư vi mạch là **tái sử dụng thiết kế (*Design Reuse*)**. Bảng dưới đây quy định chi tiết nguồn gốc tạo ra và các bài Lab tái sử dụng từng IP phần cứng:

| Tên Module IP | Chức năng Kỹ thuật của Khối | Nơi Thiết kế | Các Bài Lab Tái sử dụng |
| :--- | :--- | :---: | :--- |
| `board_io` | Chuẩn hóa tín hiệu phần cứng kit DE25, xử lý cực tính Active-Low | **Lab 1** | Tái sử dụng trong **toàn bộ Lab 2 → Lab 10** |
| `top_template` | Khung kết nối chân và cấu hình dự án Quartus Prime | **Lab 1** | Tái sử dụng trong **toàn bộ Lab 2 → Lab 10** |
| `gates_lib` | Thư viện các cổng logic nguyên sinh và bộ chọn kênh MUX | **Lab 1** | Tái sử dụng trong **Lab 2, 3, 5, 10** |
| `add_sub_8b` | Bộ cộng/trừ số học 8-bit có phát hiện cờ nhớ và tràn số bù 2 | **Lab 2** | Tái sử dụng trong **Lab 5, 8, 10** |
| `comparator_8b` | Bộ so sánh độ lớn nhị phân 8-bit (Lớn hơn, Nhỏ hơn, Bằng nhau) | **Lab 2** | Tái sử dụng trong **Lab 6, 8, 10** |
| `decoder_7seg` | Bộ giải mã LED 7 đoạn hiển thị các ký tự Hex từ `0` đến `F` | **Lab 2** | Tái sử dụng trong **Lab 3, 5, 8, 9, 10** |
| `dff` / `register_8b` | Thư viện phần tử nhớ Flip-Flop và thanh ghi dữ liệu có Enable | **Lab 3** | Tái sử dụng trong **Lab 4 → Lab 10** |
| `tick_gen` | Bộ phát xung nhịp Clock Enable định thời chuẩn (1 ms, 1 s) | **Lab 3** | Tái sử dụng trong **Lab 4, 6, 7, 8, 10** |
| `sync2_cdc` | Mạch đồng bộ 2 tầng Flip-Flop chống hiện tượng siêu ổn định | **Lab 3** | Tái sử dụng trong **Lab 4, 7, 8, 10** |
| `btn_conditioner` | Mạch điều hòa nút nhấn hoàn chỉnh: Lọc chống dội và bắt cạnh lên | **Lab 3** | Tái sử dụng trong **Lab 4, 5, 6, 7, 10** |
| `fsm_template` | Khung cấu trúc máy trạng thái chuẩn công nghiệp 3-Always Style | **Lab 4** | Tái sử dụng trong **Lab 5, 7, 8, 10** |
| `alu_8b` | Khối số học logic 8 phép toán tích hợp đầy đủ 4 cờ trạng thái | **Lab 5** | Tái sử dụng trong **Lab 10** |
| `pwm_core` | Lõi điều chế độ rộng xung PWM tham số hóa độ phân giải | **Lab 6** | Tái sử dụng trong **Lab 10** (Điều khiển còi cảnh báo Buzzer) |
| `baud_gen` | Bộ chia tần số tốc độ truyền thông nối tiếp UART chuẩn hóa | **Lab 7** | Tái sử dụng trong **Lab 9, 10** |
| `uart_tx` / `uart_rx` | Bộ truyền và nhận dữ liệu nối tiếp UART 8N1 có bộ lọc nhiễu | **Lab 7** | Tái sử dụng trong **Lab 9, 10** |
| `spi_master` | Bộ điều khiển giao tiếp nối tiếp đồng bộ 4 dây Master SPI | **Lab 8** | Tái sử dụng trong **Lab 10** (Giao tiếp chip ADC) |
| `moving_average` | Khối xử lý tín hiệu: Bộ lọc trung bình trượt khử nhiễu cảm biến | **Lab 8** | Tái sử dụng trong **Lab 10** |
| `threshold_ctrl` | Bộ so sánh phát hiện ngưỡng cảnh báo tích hợp vùng trễ Hysteresis | **Lab 8** | Tái sử dụng trong **Lab 10** |
| `ram_dual_port` | Bộ nhớ RAM hai cổng đơn giản chuẩn suy diễn phần cứng Block RAM | **Lab 9** | Tái sử dụng trong **Lab 10** |
| `sync_fifo` | Bộ đệm hàng đợi FIFO đồng bộ con trỏ mở rộng an toàn Full/Empty | **Lab 9** | Tái sử dụng trong **Lab 10** (Bộ đệm lưu mẫu đo) |

---

## IV. Quy trình Làm việc Mẫu tại Phòng Thực hành

Để đạt hiệu quả học tập cao nhất trong mỗi ca thực hành 4 giờ, tiến trình làm việc được chuẩn hóa theo 3 giai đoạn:

### 1. Đầu buổi thực hành (30 phút đầu)
- Giảng viên kiểm tra phần chuẩn bị **Pre-lab** (sơ đồ khối, bảng chân trị, giải thuật tính toán trên giấy A4).
- Người học trình bày ý tưởng thiết kế và nhận xét góp ý trước khi gõ mã nguồn.

### 2. Trong buổi thực hành (3 giờ tiếp theo)
- Soạn thảo mã nguồn RTL trên môi trường soạn thảo (VS Code / Quartus Text Editor).
- Biên dịch kiểm tra tĩnh bằng lệnh:
  ```tcl
  vlog -vlog01compat -lint ten_module.v tb_ten_module.v
  ```
  Phải sửa toàn bộ các cảnh báo biên dịch về độ rộng bit hoặc tín hiệu chưa kết nối.
- Thực hiện mô phỏng chức năng trên **ModelSim / QuestaSim**, quan sát giản đồ sóng và xác nhận Testbench báo `PASS`.
- Mở dự án Quartus Prime, thực hiện biên dịch tổng hợp (**Analysis & Synthesis**), kiểm tra sơ đồ cổng logic trên **RTL Viewer**.
- Tiến hành nạp file cấu hình `.sof` lên board FPGA **DE25-Standard**, kích thích ngõ vào qua nút nhấn/công tắc và nghiệm thu hoạt động thực tế với giảng viên hướng dẫn.

### 3. Sau buổi thực hành (Post-lab)
- Hoàn thiện báo cáo thực hành theo mẫu chuẩn: Chụp ảnh dạng sóng kiểm thử có gắn con trỏ thời gian (*cursor*), trích xuất bảng báo cáo tài nguyên tiêu thụ (**Flow Summary**) và kết quả phân tích định thời tĩnh (**TimeQuest Timing Analyzer**).
- Nộp mã nguồn và file log kết quả lên hệ thống quản lý học tập.

---

## V. Rubric Đánh giá Học phần Thực hành (Thang điểm 10)

<table align="center">
  <thead>
    <tr>
      <th align="center">Tiêu chí Đánh giá</th>
      <th align="center">Tỷ trọng</th>
      <th align="justify">Tiêu chuẩn Đạt điểm Tối đa (Giỏi — Xuất sắc)</th>
      <th align="justify">Các Lỗi Bị Trừ điểm</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td align="center"><strong>Kỷ luật Mã nguồn RTL &amp; Biên dịch -lint</strong></td>
      <td align="center">20%</td>
      <td align="justify">Tuân thủ nghiêm ngặt chuẩn Verilog-2001, có chỉ thị <code>`default_nettype none</code>, đặt tên tín hiệu có tiền tố chuẩn (<code>i_</code>, <code>o_</code>, <code>r_</code>, <code>w_</code>). Biên dịch đạt <code>0 Errors, 0 Warnings</code>.</td>
      <td align="justify">Thiếu bảo vệ nettype (-2đ), sót cảnh báo biên dịch (-2đ), trộn lẫn = và &lt;= trong khối tuần tự (-4đ), để sinh Latch ngoài ý muốn (-5đ).</td>
    </tr>
    <tr>
      <td align="center"><strong>Chức năng Mạch &amp; Kiểm chứng Testbench</strong></td>
      <td align="center">35%</td>
      <td align="justify">Mạch hoạt động đúng 100% yêu cầu đặc tả trên tất cả các ca kiểm thử biên (Corner Cases). Viết Self-Checking Testbench tự động so sánh ngõ ra bằng toán tử <code>!==</code> và báo kết quả rõ ràng.</td>
      <td align="justify">Sai chức năng logic (-5đ đến -10đ), Testbench chỉ xem sóng bằng mắt không tự kiểm tra (-4đ), không kiểm tra các ca kiểm thử biên (-3đ).</td>
    </tr>
    <tr>
      <td align="center"><strong>Kiến trúc Vi mạch &amp; Tối ưu Phần cứng</strong></td>
      <td align="center">20%</td>
      <td align="justify">Áp dụng đúng các kỹ thuật thiết kế chuyên sâu: Dùng Clock Enable thay cho tự cắt xung, Reset Bridge chống vi phạm recovery, Safe FSM có nhánh default, con trỏ mở rộng MSB cho FIFO, giao thức bắt tay đúng nguyên tắc dữ liệu tĩnh.</td>
      <td align="justify">Tự ý tạo Gated Clock bằng cổng logic (-5đ), tạo vòng lặp tổ hợp Combinational Loop (-5đ), thiết kế FSM bị treo khi gặp trạng thái lạ (-4đ).</td>
    </tr>
    <tr>
      <td align="center"><strong>Triển khai Thực tế trên FPGA DE25-Standard</strong></td>
      <td align="center">15%</td>
      <td align="justify">Nạp bitstream thành công lên board DE25; mạch chạy ổn định, các đèn LED, LED 7 đoạn hiển thị chuẩn xác, chống rung nút nhấn tốt, kết nối UART / ADC tin cậy.</td>
      <td align="justify">Nạp lên board không hoạt động (-10đ), nút bấm bị dập dờn do không lọc nhiễu (-3đ), hiển thị LED quét bị nhấp nháy hoặc lệch số (-3đ).</td>
    </tr>
    <tr>
      <td align="center"><strong>Báo cáo Kỹ thuật &amp; Trả lời Vấn đáp</strong></td>
      <td align="center">10%</td>
      <td align="justify">Báo cáo rõ ràng, ảnh chụp Waveform có chú thích cursor thời gian, giải thích cặn kẽ bản chất vật lý phần cứng của thiết kế khi giảng viên phỏng vấn vấn đáp tại bàn.</td>
      <td align="justify">Báo cáo sơ sài, sao chép mã nguồn của nhau (-10đ và hủy kết quả), không trả lời được nguyên lý hoạt động của đoạn mã do mình viết (-5đ).</td>
    </tr>
  </tbody>
</table>
