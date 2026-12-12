# Lab 1. FPGA Design Flow và Mạch Tổ hợp Cơ bản

> **Thông tin bài thực hành:**
> - **Môn học:** Thực hành Thiết kế Hệ thống Số và Vi mạch với Verilog HDL
> - **Thời lượng:** 4 giờ thực hành tại phòng lab.
> - **Nền tảng phần cứng & phần mềm:** Kit FPGA Intel DE25-Standard (Intel Agilex 5 SoC FPGA E-Series), Intel Quartus Prime Pro Edition Edition, ModelSim / QuestaSim 20.1.
> - **Mục tiêu bài thực hành:** 
>   - Nắm vững quy trình thiết kế số hoàn chỉnh trên FPGA: Soạn thảo RTL → Mô phỏng chức năng → Tổng hợp logic → Gán chân I/O → Phân tích định thời → Nạp file cấu hình lên chip.
>   - Hiểu mối liên hệ giữa cú pháp Verilog, sơ đồ mạch sau tổng hợp (RTL Viewer) và trạng thái hiển thị vật lý trên board DE25-Standard.
>   - Xây dựng các IP nền tảng dùng chung cho toàn bộ khóa học: tầng bọc phần cứng `board_io`, thư viện cổng logic cơ bản, và bộ dồn kênh MUX 4:1.

---

## I. Danh mục Bài tập Phân cấp trong Lab 1

| Bài tập | Phân loại | Nội dung thực hành chi tiết | Yêu cầu chuẩn đầu ra |
| :---: | :---: | :--- | :--- |
| **Ex1** | Cốt lõi | Khởi động Intel Quartus, mở dự án mẫu DE25-Standard, biên dịch dự án nền và nạp file `.sof` qua Intel FPGA Download Cable II. | Hoàn thành quy trình nạp bitstream lên board; kiểm tra các LEDR chớp tắt theo xung nhịp mẫu. |
| **Ex2** | Cốt lõi | Thiết kế các cổng logic cơ bản (AND, OR, NOT, XOR, NAND, NOR) sử dụng phép gán liên tục `assign`. | Module logic cổng cơ bản biên dịch sạch `Errors: 0, Warnings: 0`, kiểm chứng bảng chân trị trên ModelSim. |
| **Ex3** | Trọng tâm | Thiết kế mạch điều khiển chọn kênh tín hiệu (MUX 4:1) bằng cả hai phong cách: `assign` và `always @(*)`; tích hợp với `board_io` điều khiển LED theo SW. | Mạch chọn kênh điều khiển LEDR[0] theo 2 công tắc gạt chọn `SW[1:0]` và 4 công tắc dữ liệu `SW[5:2]`, nạp nghiệm thu trên board DE25. |
| **Ex4** | Tiêu chuẩn | Thiết kế mạch tổ hợp phân cấp: ghép nối 4 module MUX 4:1 1-bit để tạo thành bộ chọn dữ liệu 4-bit 4 kênh. | Sơ đồ phần cứng phân cấp rõ ràng trên RTL Viewer của Quartus; phân tích số lượng ALMs/LUTs tiêu thụ. |
| **Ex5** | Thử thách | Viết Testbench tự kiểm tra (Self-Checking Testbench) quét vét cạn 64 tổ hợp đầu vào của MUX 4:1; đối chiếu tự động với mô hình tham chiếu. | Testbench tự động báo `ALL PASS` trên Transcript ModelSim mà không cần quan sát dạng sóng bằng mắt. |

> [!NOTE]
> **Quy định hoàn thành tại phòng thực hành:**
> - **Ex1 – Ex3:** Bắt buộc hoàn thành và nghiệm thu trực tiếp với Giảng viên tại bàn thực hành trong buổi học (chiếm 70% tổng điểm buổi thực hành).
> - **Ex4:** Thực hiện khi hoàn thành sớm phần cốt lõi (chiếm 15% điểm).
> - **Ex5:** Thử thách nâng cao, có thể hoàn thiện tại lớp hoặc theo nhóm báo cáo trong Post-lab (chiếm 15% điểm).

---

## II. Chuẩn bị Trước Giờ Thực hành (Pre-lab)

Trước khi vào phòng thực hành, người học hoàn thành các câu hỏi và bài tập sau vào vở chuẩn bị thí nghiệm:

1. **Bảng chân trị và đại số Boolean:**
   - Lập bảng chân trị và viết phương trình logic ngõ ra cho 6 cổng logic cơ bản: AND, OR, NOT, XOR, NAND, NOR 2 ngõ vào A và B.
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


### Kiến trúc Hệ thống: Sơ đồ Chân Top I/O và Luồng Dữ liệu Tổ hợp (Datapath)

> [!NOTE]
> **Phân loại Kiến trúc (Lab 1 — Mạch Tổ hợp Thuần túy):** Hệ thống hoàn toàn không sử dụng xung nhịp (`clock`) và không có phần tử nhớ trạng thái; do đó **chưa áp dụng khối FSM (Control Path)**. Đường điều khiển chỉ là tín hiệu chọn kênh tĩnh `SW[1:0]` cấp trực tiếp vào khối Datapath `mux4_comb`.

```mermaid
%%{init: {"flowchart": {"minNodeWidth": 230}} }%%
flowchart LR
    subgraph IN_DE25 ["Chân Ngõ vào Kit DE25-Standard"]
        P_SW_D["SW[5:2] - 4 kênh dữ liệu d0..d3 (Active-High)"]
        P_SW_S["SW[1:0] - Tín hiệu chọn kênh i_sel (Active-High)"]
        P_KEY["KEY[3:0] - 4 nút nhấn vật lý (Active-Low)"]
    end

    subgraph TOP_L1 ["Module top_lab01 (Datapath Tổ hợp)"]
        BIO["Tầng bọc board_io - Chuẩn hóa cực tính KEY và LEDR"]
        MUX["Datapath: mux4_comb - Khối dồn kênh 4:1"]
        BIO -->|w_sw[5:2] dữ liệu| MUX
        BIO -->|w_sw[1:0] điều khiển chọn| MUX
    end

    subgraph OUT_DE25 ["Chân Ngõ ra Kit DE25-Standard"]
        P_LED0["LEDR[0] - Ngõ ra o_y (Active-Low qua board_io)"]
        P_LEDM["LEDR[5:2], LEDR[9:8] - Phản hồi dữ liệu và kênh chọn"]
    end

    P_SW_D --> BIO
    P_SW_S --> BIO
    P_KEY --> BIO
    MUX -->|w_mux_out| BIO
    BIO --> P_LED0
    BIO --> P_LEDM
```
---

## III. Hướng dẫn Thực hành Chi tiết Từng Bài tập

```mermaid
%%{init: {"flowchart": {"minNodeWidth": 620}} }%%
flowchart TD
    subgraph Flow ["Tiến trình Thực hiện Lab 1"]
        E1["Ex1: Nạp Bitstream mẫu và làm quen Quartus Prime Pro trên kit DE25-Standard"] --> E2["Ex2: basic_gates.v - Khảo sát các cổng logic và phân tích sóng trên ModelSim"]
        E2 --> E3["Ex3: mux4_comb.v và top_lab01.v - Tích hợp bộ MUX 4:1 nạp kit DE25-Standard"]
        E3 --> E4["Ex4: mux4_4b_hier.v - Thiết kế MUX 4-bit phân cấp và báo cáo tài nguyên ALM"]
        E4 --> E5["Ex5: tb_mux4_comb_selfcheck.v - Kiểm chứng tự động 64 ca kiểm thử ALL PASS"]
    end
```

---

### Ex1. Quy trình Thiết kế FPGA trên Intel Quartus Prime và Nạp Kit DE25-Standard

Bài tập Ex1 giúp người học làm quen toàn bộ chu trình phát triển phần cứng từ dự án mẫu (*Golden Project Template*), quy trình biên dịch và thao tác nạp file cấu hình lên chip FPGA thực tế.

```mermaid
flowchart LR
    S1["1. Mở Project Template - (.qpf, .qsf)"] --> S2["2. Analysis và Synthesis - Kiểm tra cú pháp và logic"]
    S2 --> S3["3. Fitter (Place và Route) - Định vị ALM và định tuyến"]
    S3 --> S4["4. Assembler - Tạo file bitstream .sof"]
    S4 --> S5["5. Programmer - Nạp qua Intel FPGA Download Cable II"]
```

- **Bước 1: Mở dự án mẫu Quartus Prime:**
  - Khởi động phần mềm **Intel Quartus Prime Pro Edition** (hoặc Standard Edition).
  - Chọn `File -> Open Project...`, trỏ tới thư mục dự án mẫu `DE25_Standard_Golden_Top.qpf`.
  - Mở tệp cài đặt `DE25_Standard_Golden_Top.qsf` để quan sát cách công cụ gán chân (*Pin Assignment*) và chuẩn điện áp I/O Standard (`3.3-V LVTTL`).
- **Bước 2: Biên dịch toàn bộ thiết kế (Full Compilation):**
  - Nhấn tổ hợp phím `Ctrl + L` hoặc nhấn biểu tượng nút `Start Compilation` trên thanh công cụ.
  - Quan sát cửa sổ *Tasks* và *Processing*: Công cụ tuần tự thực hiện 4 giai đoạn cốt lõi:
    1. **Analysis & Synthesis:** Phân tích cú pháp RTL Verilog và suy luận các phần tử logic Look-Up Table (LUT), Flip-Flop, MUX.
    2. **Fitter (Place & Route):** Phân bổ vị trí các khối logic vào các ô Logic Array Blocks (LABs) và định tuyến đường dây kết nối vật lý trên chip Intel Agilex 5 SoC FPGA E-Series.
    3. **Assembler:** Đóng gói sơ đồ đấu nối và bảng chân trị thành tệp nhị phân bitstream nạp trực tiếp vào bộ nhớ SRAM cấu hình của chip (`.sof` — *SRAM Object File*).
    4. **Timing Analyzer:** Phân tích định thời tĩnh STA để kiểm tra tần số hoạt động tối đa $f_{\text{max}}$ và các vi phạm trễ giữ (*Hold Time*) hay trễ thiết lập (*Setup Time*).
  - Đảm bảo thanh trạng thái báo xanh hoàn tất: `0 Errors, 0 Warnings`.
- **Bước 3: Nạp cấu hình lên kit FPGA DE25-Standard:**
  - Cắm cáp USB nối từ cổng Intel FPGA Download Cable II của board DE25 vào cổng USB của máy tính. Bật công tắc nguồn của board (`POWER switch`).
  - Trên Quartus, chọn `Tools -> Programmer`.
  - Nhấp nút `Hardware Setup...`, chọn thiết bị nạp là **DE25-Standard [USB-1]** (hoặc **Intel FPGA Download Cable II**).
  - Nhấp nút `Auto Detect` để phần mềm quét chuỗi JTAG. Chọn đúng thiết bị FPGA mục tiêu.
  - Nhấp đúp vào dòng thiết bị FPGA, nhấp `Change File...` và chọn tệp `.sof` vừa tạo ra trong thư mục `output_files/`.
  - Tích chọn ô **Program/Configure**, sau đó nhấn nút **Start**.
  - Quan sát thanh tiến trình đạt 100% (*Successful*). Các đèn LED trên board sẽ bắt đầu hoạt động theo chương trình mẫu.

---

### Ex2. Thiết kế Module Cổng Logic Cơ bản (`basic_gates.v`)

Bài tập Ex2 yêu cầu người học hiện thực hóa 6 cổng logic cơ bản bằng ngôn ngữ Verilog-2001, hiểu rõ phương thức mô tả luồng dữ liệu (Dataflow Modeling) và phân biệt toán tử bitwise với toán tử logic.

- **Đặc tả giao tiếp I/O:**
  - Ngõ vào: Hai tín hiệu logic 1-bit `i_a` và `i_b`.
  - Ngõ ra: Sáu tín hiệu logic 1-bit tương ứng: `o_and`, `o_or`, `o_not_a`, `o_xor`, `o_nand`, `o_nor`.

- **Đoạn mã mẫu cốt lõi và Phân tích cơ chế phần cứng:**
  ```verilog
  // Mô tả luồng dữ liệu bằng các phép gán liên tục assign
  assign o_and   = i_a & i_b;
  assign o_or    = i_a | i_b;
  assign o_not_a = ~i_a;
  assign o_xor   = i_a ^ i_b;
  assign o_nand  = ~(i_a & i_b);
  assign o_nor   = ~(i_a | i_b);
  ```
  > [!NOTE]
  > **Phân tích bản chất phần cứng**
  > - **Toán tử Bitwise (`&`, `|`, `~`, `^`)** thao tác song song trên từng bit độc lập của toán hạng và giữ nguyên độ rộng vector. Đây là toán tử chuẩn mực dùng trong thiết kế RTL phần cứng.
  > - **Toán tử Logic (`&&`, `||`, `!`)** luôn ép kiểu toán hạng về giá trị chân lý Boolean 1-bit (`1'b0` hoặc `1'b1`), thường chỉ dùng trong các mệnh đề điều kiện điều khiển `if (...)`.
  > - Lệnh `assign` sinh ra mạch tổ hợp thuần túy (Combinational Logic). Bất cứ khi nào toán hạng ngõ vào thay đổi, ngõ ra được cập nhật tức thời theo trễ lan truyền vật lý của cổng logic.

- **Nhiệm vụ của người học:**
  1. Hoàn thiện khai báo module `basic_gates` và đóng gói tệp RTL.
  2. Xây dựng Testbench `tb_basic_gates.v` quét 4 tổ hợp ngõ vào `{i_a, i_b} = 2'b00, 2'b01, 2'b10, 2'b11`.
  3. Mở ModelSim, biên dịch bằng lệnh `vlog -vlog01compat -lint basic_gates.v tb_basic_gates.v`, quan sát bảng chân trị hiển thị trên màn hình Transcript và dạng sóng trên cửa sổ Waveform.
  4. Mở Quartus Prime, tổng hợp và xem sơ đồ các cổng logic suy luận được trên **RTL Viewer** (`Tools -> Netlist Viewers -> RTL Viewer`).

*Mã nguồn tham chiếu hoàn chỉnh:* `src/lab01/basic_gates.v` & `src/lab01/tb_basic_gates.v`

---

### Ex3 (Trọng tâm Bắt buộc). Mạch Dồn kênh MUX 4:1 và Triển khai Phần cứng trên DE25-Standard

Bộ dồn kênh (Multiplexer — MUX) là khối tổ hợp cốt lõi xuất hiện khắp nơi trong các đường dẫn dữ liệu (Datapath). Bài tập này yêu cầu người học thiết kế module MUX 4:1, so sánh hai phong cách mô tả và tích hợp với tầng bọc phần cứng `board_io` để nạp chạy trực tiếp trên kit DE25-Standard.

```mermaid
flowchart LR
    SW_SEL["Công tắc SW[1:0] - (Tín hiệu chọn kênh)"] --> MUX["Bộ dồn kênh MUX 4:1 - (mux4_comb)"]
    SW_DATA["Công tắc SW[5:2] - (4 kênh dữ liệu d0..d3)"] --> MUX
    MUX --> LED_OUT["Đèn LEDR[0] - (Ngõ ra kết quả)"]
    SW_DATA --> LED_ECHO1["Đèn LEDR[5:2] - (Hiển thị dữ liệu vào)"]
    SW_SEL --> LED_ECHO2["Đèn LEDR[9:8] - (Hiển thị kênh chọn)"]
```

- **Đoạn mã mẫu cốt lõi và So sánh hai phong cách mô tả:**

  *Cách 1: Phong cách thủ tục tổ hợp (`always @*` kết hợp `case`):*
  ```verilog
  always @(*) begin
      case (i_sel)
          2'b00:   o_y = i_d[0];
          2'b01:   o_y = i_d[1];
          2'b10:   o_y = i_d[2];
          2'b11:   o_y = i_d[3];
          default: o_y = 1'b0; // Bắt buộc có để phòng ngừa chốt Latch ngầm
      endcase
  end
  ```

  *Cách 2: Phong cách luồng dữ liệu (`assign` kết hợp toán tử điều kiện 3 ngôi lồng nhau):*
  ```verilog
  assign o_y = (i_sel == 2'b00) ? i_d[0] :
               (i_sel == 2'b01) ? i_d[1] :
               (i_sel == 2'b10) ? i_d[2] : i_d[3];
  ```

  > [!IMPORTANT]
  > **Quy tắc ngăn ngừa Latch ngầm trong mạch tổ hợp**
  > Trong khối `always @(*)`, nếu ngõ ra `o_y` không được gán giá trị ở mọi trường hợp có thể xảy ra của ngõ vào (thiếu nhánh `default` hoặc thiếu `else`), trình biên dịch Quartus sẽ buộc phải suy luận ra một phần tử lưu giữ trạng thái cũ (**Inferred Latch**). Chốt Latch ngầm làm tăng nguy cơ chạy sai định thời và méo xung điều khiển.

- **Tầng Giao tiếp Phần cứng Chuyên biệt (`board_io.v`):**
  Trên board DE25-Standard, ngoại vi có các đặc thù phân cực vật lý cần xử lý:
  - Nút nhấn `KEY[3:0]` được thiết kế dạng kéo lên (*Active-Low*): khi thả nút có mức 1, khi nhấn nút kéo xuống mức 0.
  - Dàn đèn đỏ `LEDR[9:0]` được kết nối mạch kéo xuống (*Active-Low*): ngõ ra FPGA mức 0 làm sáng LED, mức 1 làm tắt LED.
  Tầng `board_io` tự động chuẩn hóa mức logic hai chiều giúp toàn bộ hệ thống lõi bên trong làm việc thống nhất theo chuẩn quy ước **Active-High** trực quan (1 là kích hoạt/nhấn phím/sáng đèn, 0 là tắt):
  ```verilog
  assign o_key      = ~i_key_raw;   // Đảo cực tính nút nhấn Active-Low sang Active-High
  assign o_sw       = i_sw_raw;     // Công tắc SW giữ nguyên mức logic (Active-High sẵn)
  assign o_ledr_raw = ~i_ledr_core; // Đảo logic lõi (1: Sáng) sang mức vật lý Active-Low (0: Sáng)
  ```

- **Nhiệm vụ của người học:**
  1. Hoàn thiện module `mux4_comb.v` và module tầng bọc `board_io.v`.
  2. Tạo module tầng đỉnh `top_lab01.v` kết nối các chân vật lý `SW[5:2]` vào ngõ dữ liệu, `SW[1:0]` vào tín hiệu chọn kênh và ánh xạ ngõ ra ra đèn `LEDR[0]`.
  3. Biên dịch trên Quartus Prime, mở **Programmer** và nạp tệp `.sof` lên kit DE25-Standard.
  4. Thực hiện nghiệm thu tại bàn: Gạt giá trị dữ liệu mẫu `4'b1010` trên `SW[5:2]`, thay đổi `SW[1:0]` từ `00` đến `11` và kiểm tra đèn `LEDR[0]` sáng/tắt chính xác theo kênh được chọn.

*Mã nguồn tham chiếu hoàn chỉnh:* `src/lab01/mux4_comb.v`, `src/lab01/board_io.v`, `src/lab01/top_lab01.v`

---

### Ex4 (Tiêu chuẩn). Thiết kế Mạch Tổ hợp Phân cấp và Phân tích PPA

Trong thiết kế vi mạch công nghiệp, các khối chức năng lớn luôn được ghép nối phân cấp từ các module nhỏ đã được kiểm chứng nhằm tái sử dụng mã nguồn và giảm thiểu rủi ro thiết kế.

- **Yêu cầu kỹ thuật:** Thiết kế bộ dồn kênh 4 kênh cho bus dữ liệu 4-bit (`mux4_4b_hier.v`). Thay vì viết một khối `case` lớn, người học áp dụng cơ chế vòng lặp phát sinh phần cứng `generate for` kết hợp với `genvar` để tự động khởi tạo 4 lát cắt (slices) từ module `mux4_comb` 1-bit đã hoàn thiện ở Ex3.

- **Đoạn mã mẫu cốt lõi và Phân tích cơ chế phát sinh phần cứng:**
  ```verilog
  genvar bit_idx;
  generate
      for (bit_idx = 0; bit_idx < 4; bit_idx = bit_idx + 1) begin : gen_mux4_slice
          mux4_comb u_mux_slice (
              .i_d   ({i_d3[bit_idx], i_d2[bit_idx], i_d1[bit_idx], i_d0[bit_idx]}),
              .i_sel (i_sel),
              .o_y   (o_y[bit_idx])
          );
      end
  endgenerate
  ```
  > [!TIP]
  > **Bản chất của cấu trúc Generate trong Verilog**
  > Vòng lặp `generate for` **không phải là vòng lặp chạy theo thời gian thực (Runtime Loop)** như trong ngôn ngữ phần mềm C/Python. Đây là lệnh chỉ thị cho trình biên dịch tổng hợp tự động nhân bản cấu trúc phần cứng 4 lần tại giai đoạn tiền xử lý (Elaboration time).

- **Nhiệm vụ của người học:**
  1. Hoàn thành module `mux4_4b_hier.v` sử dụng khối `generate`.
  2. Mở báo cáo tổng hợp Quartus: `Compilation Report -> Fitter -> Resource Section -> Resource Utilization by Entity` để xác định chính xác số lượng ALMs/LUTs tiêu thụ.
  3. Mở `Timing Analyzer -> Report Datasheet` để xác định trễ lan truyền đường dẫn dài nhất (*Worst-Case Propagation Delay*).

*Mã nguồn tham chiếu hoàn chỉnh:* `src/lab01/mux4_4b_hier.v`

---

### Ex5 (Thử thách Nâng cao). Testbench Tự Kiểm tra Toàn diện (Self-Checking Testbench)

Khi thiết kế vi mạch có nhiều ngõ vào, việc quan sát thủ công bằng mắt trên cửa sổ Waveform rất dễ bỏ sót lỗi. Kỹ sư vi mạch luôn phải viết **Self-Checking Testbench** để công cụ tự động so sánh ngõ ra RTL với một mô hình toán học tham chiếu (*Golden Reference Model*).

- **Đoạn mã mẫu cốt lõi của Testbench Tự kiểm tra:**
  ```verilog
  // Quét vét cạn toàn bộ 64 tổ hợp của vector 6-bit {i_sel, i_d}
  for (i = 0; i < 64; i = i + 1) begin
      {r_sel, r_d} = i[5:0];
      #10; // Chờ mạch tổ hợp ổn định sau trễ lan truyền

      // Mô hình tham chiếu vàng (Golden Reference Model)
      w_expected = r_d[r_sel];

      // Tự động đối chiếu chéo (Cross-checking) ngõ ra của cả 2 phong cách mô tả
      if (w_y_case !== w_expected || w_y_assign !== w_expected) begin
          $display("[ERROR] Tại %0t ps: sel=%b, d=%b | Case=%b, Assign=%b | Expected=%b",
                   $time, r_sel, r_d, w_y_case, w_y_assign, w_expected);
          err_count = err_count + 1;
      end
  end

  // Kết luận kiểm thử
  if (err_count == 0)
      $display(">>> ALL PASS: 64/64 CA KIỂM THỬ ĐẠT CHUẨN TUYỆT ĐỐI! <<<");
  ```

- **Nhiệm vụ của người học:**
  1. Xây dựng hoàn chỉnh testbench `tb_mux4_comb_selfcheck.v`.
  2. Tạo tệp kịch bản mô phỏng `run_lab01.do` chứa các lệnh tự động hóa: `vlib`, `vlog`, `vsim -do "run -all; quit -f"`.
  3. Thực thi kiểm thử trên ModelSim bằng lệnh `do run_lab01.do` và chụp lại thông báo xác nhận `ALL PASS` vào báo cáo nghiệm thu.

*Mã nguồn tham chiếu hoàn chỉnh:* `src/lab01/tb_mux4_comb_selfcheck.v` & `src/lab01/run_lab01.do`

- **Kịch bản Chạy Mô phỏng Tự động (`run_lab01.do`):**
  Người học chỉ cần gõ lệnh `do run_lab01.do` trên cửa sổ dòng lệnh ModelSim để biên dịch toàn bộ và chạy liên tiếp hai bộ kiểm chứng Ex2 và Ex5.

---

## IV. Báo cáo Thu hoạch & Đánh giá Nghiệm thu (Post-lab)

### 1. Phiếu Nghiệm thu Thực hành tại Bàn

| Tiêu chí Đánh giá | Yêu cầu Kỹ thuật Cụ thể | Trọng số | Đánh giá (Đạt / Chưa đạt) |
| :--- | :--- | :---: | :---: |
| **1. Chuẩn bị Pre-lab** | Hoàn thành đầy đủ bảng chân trị, giải thích Active-Low và trả lời các câu hỏi lý thuyết vào vở chuẩn bị. | 20% | [ ] Đạt &nbsp;&nbsp; [ ] Chưa đạt |
| **2. Chất lượng Mã RTL** | Mã nguồn viết chuẩn Verilog-2001, thụt đầu dòng rõ ràng, biên dịch `Errors: 0, Warnings: 0`. | 20% | [ ] Đạt &nbsp;&nbsp; [ ] Chưa đạt |
| **3. Mô phỏng & Verification** | Dạng sóng Ex2 hiển thị đúng bảng chân trị; Testbench tự kiểm tra Ex5 báo `ALL PASS` 64/64 ca. | 25% | [ ] Đạt &nbsp;&nbsp; [ ] Chưa đạt |
| **4. Nghiệm thu Phần cứng** | Nạp bitstream thành công lên board DE25-Standard; mạch MUX 4:1 phản ứng chính xác theo các công tắc SW. | 25% | [ ] Đạt &nbsp;&nbsp; [ ] Chưa đạt |
| **5. Vấn đáp Kỹ thuật** | Trả lời lưu loát các câu hỏi vấn đáp về kiến trúc LUT và quy trình thiết kế FPGA. | 10% | [ ] Đạt &nbsp;&nbsp; [ ] Chưa đạt |

### 2. Câu hỏi Thu hoạch Báo cáo
1. Trình bày sự khác biệt giữa trễ mô phỏng chức năng (*Functional Simulation*) và trễ thực tế trên chip FPGA (*Gate-Level / Hardware Timing*). Yếu tố nào gây ra độ trễ trên phần cứng thực tế?
2. Tại sao việc đưa trực tiếp các nút nhấn cơ khí không qua tầng `board_io` vào mạch số có thể gây ra hiện tượng logic không đồng nhất trong toàn hệ thống?
3. Cấu trúc bảng tra cứu Look-Up Table (LUT) 4 ngõ vào hoặc 6 ngõ vào trên FPGA thực hiện các hàm logic tổ hợp theo cơ chế nào? So sánh ưu thế của LUT so với mạng cổng logic rời rạc (ASIC Standard Cells).

---

## V. Phụ lục: Khung Giao tiếp Module Khởi tạo (Starter Templates)

> [!NOTE]
> **Quy định Sử dụng Khung Giao tiếp (Starter Skeleton):**
> Phụ lục này chỉ cung cấp **khai báo tên module, tham số (`parameter`) và danh sách cổng giao tiếp (`input`/`output`)** nhằm giúp người học đồng bộ chuẩn tên tín hiệu với Dự án mẫu (*Golden Project Template*) trên kit DE25-Standard và kịch bản kiểm chứng của giảng viên.
> Người học tự xây dựng toàn bộ logic Datapath, Control Path (FSM) và Testbench dựa trên bản phân tích Pre-lab.

### 1. Khung Module `basic_gates` (`basic_gates.v`)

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

    // Người học hoàn thiện khối Datapath / Control Path tại đây

endmodule

`default_nettype wire
```

### 2. Khung Module `board_io` (`board_io.v`)

```verilog
`timescale 1ns/1ps
`default_nettype none

module board_io (
    // Cac chan vat ly ket noi truc tiep toi ngoai vi tren board DE25
    input  wire [3:0] i_key_raw,   // 4 nut nhan vat ly KEY[3:0] (Active-Low tren board DE25)
    input  wire [9:0] i_sw_raw,    // 10 cong tac gat SW[9:0] (Active-High tren board DE25)
    input  wire [9:0] i_ledr_core, // 10 tin hieu dieu khien tu loi logic (1: Sang, 0: Tat)
    
    // Cac tin hieu logic chuan hoa dua vao / lay ra tu loi he thong RTL ben trong
    output wire [3:0] o_key,       // 4 nut nhan da dao cuc tinh (1: Dang nhan)
    output wire [9:0] o_sw,        // 10 cong tac gat giu nguyen (1: Gat len)
    output wire [9:0] o_ledr_raw   // 10 chan vat ly dieu khien LEDR (Active-Low: 0 lam sang den)
);

    // Người học hoàn thiện khối Datapath / Control Path tại đây

endmodule

`default_nettype wire
```

### 3. Khung Module `mux4_4b_hier` (`mux4_4b_hier.v`)

```verilog
`timescale 1ns/1ps
`default_nettype none

module mux4_4b_hier (
    input  wire [3:0] i_d0,   // Kenh du lieu 0 (4-bit)
    input  wire [3:0] i_d1,   // Kenh du lieu 1 (4-bit)
    input  wire [3:0] i_d2,   // Kenh du lieu 2 (4-bit)
    input  wire [3:0] i_d3,   // Kenh du lieu 3 (4-bit)
    input  wire [1:0] i_sel,  // Tin hieu chon kenh 2-bit
    output wire [3:0] o_y     // Bus ngo ra du lieu 4-bit
);

    // Người học hoàn thiện khối Datapath / Control Path tại đây

endmodule

`default_nettype wire
```

### 4. Khung Module `mux4_comb` (`mux4_comb.v`)

```verilog
`timescale 1ns/1ps
`default_nettype none

module mux4_comb (
    input  wire [3:0] i_d,    // 4 kenh du lieu ngo vao: d3, d2, d1, d0
    input  wire [1:0] i_sel,  // Tin hieu dieu khien chon kenh 2-bit
    output reg        o_y     // Ngo ra chon kenh
);

    // Người học hoàn thiện khối Datapath / Control Path tại đây

endmodule

module mux4_assign (
    input  wire [3:0] i_d,
    input  wire [1:0] i_sel,
    output wire        o_y
);

    // Người học hoàn thiện khối Datapath / Control Path tại đây

endmodule

`default_nettype wire
```

### 5. Khung Module `top_lab01` (`top_lab01.v`)

```verilog
`timescale 1ns/1ps
`default_nettype none

module top_lab01 (
    input  wire [3:0] KEY,      // 4 nut nhan tren board DE25 (Active-Low)
    input  wire [9:0] SW,       // 10 cong tac gat tren board DE25 (Active-High)
    output wire [9:0] LEDR      // 10 den LED do tren board DE25 (Active-Low tren chan vat ly)
);

    // Người học hoàn thiện khối Datapath / Control Path tại đây

endmodule

`default_nettype wire
```

### Danh mục Tệp Kiểm chứng Cần Hoàn thiện

| STT | Tệp Testbench | Yêu cầu Kiểm chứng Tối thiểu |
| :---: | :--- | :--- |
| 1 | `tb_basic_gates.v` | Biên dịch `vlog -vlog01compat -lint` đạt `0 Errors, 0 Warnings`; tự động kiểm tra các ca biên và báo `ALL PASS`. |
| 2 | `tb_mux4_comb_selfcheck.v` | Biên dịch `vlog -vlog01compat -lint` đạt `0 Errors, 0 Warnings`; tự động kiểm tra các ca biên và báo `ALL PASS`. |
