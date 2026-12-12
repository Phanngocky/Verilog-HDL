# Lab 2. Mạch Số học và Khối Xây dựng Tổ hợp

> **Thông tin bài thực hành:**
> - **Môn học:** Thực hành Thiết kế Hệ thống Số và Vi mạch với Verilog HDL
> - **Thời lượng:** 4 giờ thực hành tại phòng lab.
> - **Nền tảng phần cứng & phần mềm:** Kit FPGA Intel DE25-Standard (Intel Agilex 5 SoC FPGA E-Series), Intel Quartus Prime Pro Edition Edition, ModelSim / QuestaSim 20.1.
> - **Mục tiêu bài thực hành:** 
>   - Thiết kế các khối số học nhị phân nền tảng trong Datapath: Bộ nửa cộng (**Half Adder**), Bộ cộng toàn phần 1-bit (**Full Adder**), Bộ cộng lan truyền cờ nhớ 4-bit (**Ripple-Carry Adder — RCA**).
>   - Thiết kế Bộ cộng/trừ 8-bit cho số bù 2, phân biệt bản chất cờ nhớ không dấu (**Carry**) và cờ tràn số có dấu (**Overflow**).
>   - Xây dựng thư viện các khối ghép nối tổ hợp chuẩn: Bộ so sánh độ lớn 8-bit, Bộ mã hóa ưu tiên 8 sang 3, Bộ dồn kênh tham số hóa (Parameterized MUX), và Bộ giải mã 3 sang 8.
>   - Kế thừa module giao tiếp phần cứng `board_io` từ Lab 1 để triển khai nghiệm thu trực tiếp trên board DE25-Standard.

---

## I. Danh mục Bài tập Phân cấp trong Lab 2

| Bài tập | Phân loại | Nội dung thực hành chi tiết | Yêu cầu chuẩn đầu ra |
| :---: | :---: | :--- | :--- |
| **Ex1** | Cốt lõi | Thiết kế module nửa cộng (`half_adder`) và module cộng toàn phần 1-bit (`full_adder`) ghép từ 2 nửa cộng. | Kiểm chứng bảng chân trị trên ModelSim với đầy đủ cờ nhớ ngõ vào `Cin` và ngõ ra `Cout`. |
| **Ex2** | Cốt lõi | Ghép nối 4 bộ Full Adder thành Bộ cộng lan truyền cờ nhớ 4-bit (`ripple_adder_4b`). | Module cộng hai số 4-bit hoạt động chuẩn xác; quan sát chuỗi lan truyền cờ nhớ trên RTL Schematic. |
| **Ex3** | Trọng tâm | Thiết kế Bộ cộng/trừ 8-bit số bù 2 (`add_sub_8b`) có chân chọn `i_sub` và cờ báo tràn `o_overflow`; tích hợp lên kit DE25-Standard. | Module tính toán chính xác trên cả số có dấu và không dấu; phát hiện đúng tràn số bù 2; nghiệm thu trên board DE25. |
| **Ex4** | Tiêu chuẩn | Thiết kế Bộ so sánh 8-bit (`comparator_8b`) hỗ trợ cờ dấu và Bộ mã hóa ưu tiên 8 sang 3 (`priority_encoder_8to3`). | Kiểm chứng so sánh độ lớn (lớn hơn, bằng, nhỏ hơn) và mã hóa ưu tiên bit cao nhất trên ModelSim. |
| **Ex5** | Thử thách | Thiết kế MUX tham số hóa (`mux_param`), Decoder 3:8 (`decoder_3to8`); viết Self-Checking Testbench quét các ca biên tràn số bù 2. | Testbench tự động kiểm chứng 109 ca (gồm ca biên cực trị) đạt `ALL PASS` trên ModelSim Transcript. |

> [!NOTE]
> **Quy định hoàn thành tại phòng thực hành:**
> - **Ex1 – Ex3:** Bắt buộc hoàn thành và nghiệm thu trực tiếp với Giảng viên tại bàn thực hành trong buổi học (chiếm 70% tổng điểm buổi thực hành).
> - **Ex4:** Thực hiện khi hoàn thành sớm phần cốt lõi (chiếm 15% điểm).
> - **Ex5:** Thử thách nâng cao, hoàn thiện kiểm chứng tự động và nộp báo cáo trong Post-lab (chiếm 15% điểm).

---

## II. Chuẩn bị Trước Giờ Thực hành (Pre-lab)

Người học hoàn thành các nội dung chuẩn bị lý thuyết sau vào vở chuẩn bị thí nghiệm trước khi vào phòng thực hành:

1. **Phép cộng nhị phân và kiến trúc Full Adder:**
   - Lập bảng chân trị của bộ cộng toàn phần 1-bit gồm 3 ngõ vào ($A, B, C_{\text{in}}$) và 2 ngõ ra ($S, C_{\text{out}}$).
   - Chứng minh rằng một Full Adder có thể được ghép nối hoàn chỉnh từ hai Half Adder và một cổng OR logic.
2. **Biểu diễn số bù 2 và nguyên lý mạch trừ:**
   - Trình bày cách biểu diễn số nguyên có dấu 8-bit theo chuẩn bù 2. Xác định dải giá trị biểu diễn được của số nguyên có dấu 8-bit.
   - Giải thích tại sao phép trừ $A - B$ trong hệ thống số bù 2 có thể quy đổi thành phép cộng $A + (\sim B) + 1$. Mạch phần cứng tận dụng chân cờ nhớ ngõ vào $C_{\text{in}}$ như thế nào để thực hiện số hạng $+1$?
3. **Phân biệt Cờ nhớ (Carry) và Cờ tràn (Overflow):**
   - Phân biệt sự khác nhau căn bản giữa cờ nhớ ngập $C_{\text{out}}$ trong phép toán số không dấu (*Unsigned*) và cờ tràn $V$ (*Overflow*) trong phép toán số có dấu bù 2 (*Signed*).
   - Cho hai số bù 2 8-bit:
     - Trường hợp 1: $A = 8'\text{h}7\text{F} \ (+127)$ và $B = 8'\text{h}01 \ (+1)$. Tính kết quả phép cộng $A + B$, xác định giá trị $C_{\text{out}}$ và $V$. Kết quả có bị tràn số không?
     - Trường hợp 2: $A = 8'\text{h}80 \ (-128)$ và $B = 8'\text{h}01 \ (+1)$. Tính kết quả phép trừ $A - B$, xác định giá trị $C_{\text{out}}$ và $V$.
4. **Bộ mã hóa ưu tiên:**
   - Lập bảng chân trị cho bộ mã hóa ưu tiên 8 sang 3 với quy ước ngõ vào có trọng số cao nhất (`i_req[7]`) có quyền ưu tiên cao nhất. Ngõ ra `o_valid` mang ý nghĩa gì khi không có yêu cầu nào được kích hoạt?


### Kiến trúc Hệ thống: Sơ đồ Chân Top I/O và Datapath Số học Tổ hợp

> [!NOTE]
> **Phân loại Kiến trúc (Lab 2 — Mạch Số học Tổ hợp):** Tương tự Lab 1, hệ thống là mạch tổ hợp thuần túy không có trạng thái tuần tự (chưa áp dụng FSM). Tín hiệu điều khiển phép toán `i_sub` lấy trực tiếp từ nút nhấn `KEY[0]` sau khi chuẩn hóa cực tính qua `board_io`.

```mermaid
%%{init: {"flowchart": {"minNodeWidth": 240}} }%%
flowchart LR
    subgraph IN_DE25 ["Chân Ngõ vào Kit DE25-Standard"]
        P_A["SW[7:4] - Toán hạng A 4-bit mở rộng dấu 8-bit"]
        P_B["SW[3:0] - Toán hạng B 4-bit mở rộng dấu 8-bit"]
        P_SUB["KEY[0] - Chọn phép Cộng/Trừ (Active-Low)"]
    end

    subgraph TOP_L2 ["Module top_lab02 (Datapath Số học)"]
        BIO["Tầng bọc board_io - Đảo cực tính KEY và LEDR"]
        ADD["Datapath: add_sub_8b - Cộng/Trừ bù 2 8-bit"]
        BIO -->|w_a[7:0], w_b[7:0]| ADD
        BIO -->|i_sub = w_key[0]| ADD
    end

    subgraph OUT_DE25 ["Chân Ngõ ra Kit DE25-Standard"]
        P_SUM["LEDR[7:0] - Kết quả 8-bit o_sum (Active-Low)"]
        P_FLG["LEDR[8]: Cờ nhớ o_cout - LEDR[9]: Cờ tràn o_overflow"]
    end

    P_A --> BIO
    P_B --> BIO
    P_SUB --> BIO
    ADD -->|o_sum, o_cout, o_overflow| BIO
    BIO --> P_SUM
    BIO --> P_FLG
```
---

## III. Hướng dẫn Thực hành Chi tiết Từng Bài tập

```mermaid
%%{init: {"flowchart": {"minNodeWidth": 620}} }%%
flowchart TD
    subgraph Flow ["Tiến trình Thực hiện Lab 2"]
        E1["Ex1: half_adder.v và full_adder.v - Mô phỏng bảng chân trị bộ cộng 1-bit số"] --> E2["Ex2: ripple_adder_4b.v - Ghép chuỗi bộ cộng 4-bit lan truyền cờ nhớ Ripple"]
        E2 --> E3["Ex3: add_sub_8b.v và top_lab02.v - Bộ cộng trừ 8-bit nạp kit DE25-Standard"]
        E3 --> E4["Ex4: comparator_8b.v và priority_encoder_8to3.v - So sánh và mã hóa ưu tiên"]
        E4 --> E5["Ex5: mux_param.v và tb_add_sub_8b_selfcheck.v - Tự động thử 109 ca góc biên"]
    end
```

---

### Ex1. Thiết kế Half Adder và Full Adder theo Cấu trúc Phân cấp

Bài tập Ex1 giúp người học xây dựng hai phần tử số học nguyên tử nền tảng của mọi bộ xử lý số, áp dụng phương pháp ghép nối phân cấp module trong Verilog-2001.

- **Đặc tả chức năng:**
  - `half_adder`: Cộng hai toán hạng 1-bit `i_a` và `i_b`, sinh ra tổng `o_sum = i_a ^ i_b` và cờ nhớ `o_cout = i_a & i_b`.
  - `full_adder`: Ghép nối phân cấp từ 2 bộ `half_adder` và 1 cổng logic OR để cộng 3 bit (`i_a`, `i_b`, `i_cin`).

- **Đoạn mã mẫu cốt lõi và Phân tích bản chất phần cứng:**
  ```verilog
  // Ghép nối phân cấp 2 Half Adder tạo thành Full Adder
  half_adder u_ha1 (
      .i_a    (i_a),
      .i_b    (i_b),
      .o_sum  (w_ha1_sum),
      .o_cout (w_ha1_cout)
  );

  half_adder u_ha2 (
      .i_a    (w_ha1_sum),
      .i_b    (i_cin),
      .o_sum  (o_sum),
      .o_cout (w_ha2_cout)
  );

  // Cờ nhớ tổng hợp từ cả 2 tầng
  assign o_cout = w_ha1_cout | w_ha2_cout;
  ```
  > [!NOTE]
  > **Cơ chế gộp cờ nhớ bằng cổng OR**
  > Trong bộ Full Adder, hai cờ nhớ trung gian `w_ha1_cout` và `w_ha2_cout` **không bao giờ đồng thời bằng 1**. Nếu `w_ha1_cout = 1` (nghĩa là cả $A$ và $B$ đều bằng 1), thì ngõ ra tổng của tầng 1 chắc chắn bằng 0 (`w_ha1_sum = 0`), do đó ngõ ra cờ nhớ của tầng 2 chắc chắn bằng 0 (`w_ha2_cout = 0` $\land\ C_{\text{in}} = 0$). Vì tính chất loại trừ lẫn nhau này, có thể dùng cổng OR đơn giản thay vì cổng XOR để tiết kiệm tài nguyên silicon.

- **Nhiệm vụ của người học:**
  1. Hoàn thành khai báo `half_adder.v` và ghép nối thành `full_adder.v`.
  2. Viết Testbench `tb_full_adder.v` quét 8 tổ hợp ngõ vào `{i_a, i_b, i_cin}` từ `3'b000` đến `3'b111` trên ModelSim.

*Mã nguồn tham chiếu hoàn chỉnh:* `src/lab02/half_adder.v`, `src/lab02/full_adder.v`, `src/lab02/tb_full_adder.v`

---

### Ex2. Bộ cộng Lan truyền Cờ nhớ 4-bit (Ripple-Carry Adder)

Ghép nối phân cấp 4 bộ Full Adder 1-bit để tạo thành bộ cộng số nhị phân 4-bit. Cờ nhớ ngõ ra của tầng trước nối trực tiếp vào cờ nhớ ngõ vào của tầng kế tiếp.

```mermaid
flowchart LR
    CIN["i_cin"] --> FA0["FA 0 - i_a[0], i_b[0]"]
    FA0 -->|w_c[1]| FA1["FA 1 - i_a[1], i_b[1]"]
    FA1 -->|w_c[2]| FA2["FA 2 - i_a[2], i_b[2]"]
    FA2 -->|w_c[3]| FA3["FA 3 - i_a[3], i_b[3]"]
    FA3 --> COUT["o_cout"]
    FA0 --> S0["o_sum[0]"]
    FA1 --> S1["o_sum[1]"]
    FA2 --> S2["o_sum[2]"]
    FA3 --> S3["o_sum[3]"]
```

- **Đoạn mã mẫu cốt lõi và Phân tích định thời:**
  ```verilog
  wire [3:1] w_c; // Bus nối chuỗi cờ nhớ giữa các tầng

  full_adder u_fa0 (.i_a(i_a[0]), .i_b(i_b[0]), .i_cin(i_cin),  .o_sum(o_sum[0]), .o_cout(w_c[1]));
  full_adder u_fa1 (.i_a(i_a[1]), .i_b(i_b[1]), .i_cin(w_c[1]), .o_sum(o_sum[1]), .o_cout(w_c[2]));
  full_adder u_fa2 (.i_a(i_a[2]), .i_b(i_b[2]), .i_cin(w_c[2]), .o_sum(o_sum[2]), .o_cout(w_c[3]));
  full_adder u_fa3 (.i_a(i_a[3]), .i_b(i_b[3]), .i_cin(w_c[3]), .o_sum(o_sum[3]), .o_cout(o_cout));
  ```
  > [!TIP]
  > **Điểm nghẽn định thời của bộ cộng Ripple-Carry**
  > Tầng $k$ không thể tính toán xong kết quả tổng $S_k$ cho đến khi cờ nhớ $C_k$ từ tầng $k-1$ lan truyền tới. Do đó, đường dẫn trễ dài nhất (*Critical Path*) có độ trễ tỷ lệ bậc nhất $O(N)$ với số bit $N$. Trong các vi xử lý hiện đại từ 32-bit trở lên, mạch cộng thường được thay thế bằng bộ cộng tính trước cờ nhớ (**Carry-Lookahead Adder — CLA**) để rút ngắn độ trễ về mức $O(\log_2 N)$.

- **Nhiệm vụ của người học:** Hoàn thành module `ripple_adder_4b.v` và chạy mô phỏng kiểm tra trên ModelSim.

*Mã nguồn tham chiếu hoàn chỉnh:* `src/lab02/ripple_adder_4b.v`

---

### Ex3 (Trọng tâm Bắt buộc). Bộ cộng/trừ 8-bit Số bù 2 và Triển khai Phần cứng trên DE25-Standard

Thiết kế mạch thực hiện cả hai phép toán cộng và trừ trên cùng một khối phần cứng số học bằng cách vận dụng tính chất của số bù 2: $A - B = A + (\sim B) + 1$.

```mermaid
flowchart LR
    B_IN["Toán hạng B[7:0]"] --> XOR_B["Cổng XOR đảo bit - i_b ^ {8{i_sub}}"]
    SUB["Chân chọn i_sub - (0: Cộng, 1: Trừ)"] --> XOR_B
    SUB -->|C_in = i_sub| ADDER["Mạch cộng 8-bit"]
    A_IN["Toán hạng A[7:0]"] --> ADDER
    XOR_B --> ADDER
    ADDER --> RES["o_result[7:0]"]
    ADDER --> COUT["o_cout (Cờ nhớ không dấu)"]
    ADDER & A_IN & XOR_B --> OVF_LOGIC["Logic phát hiện tràn số bù 2"]
    OVF_LOGIC --> OVF["o_overflow (Cờ tràn có dấu)"]
```

- **Đoạn mã mẫu cốt lõi và Phân tích cơ chế số bù 2:**
  ```verilog
  // 1. Khi i_sub=1: đảo bit B; khi i_sub=0: giữ nguyên B
  assign w_b_mod = i_b ^ {8{i_sub}};

  // 2. Phép cộng 9-bit mở rộng (cin = i_sub đóng vai trò số hạng +1 khi trừ)
  assign w_sum9  = {1'b0, i_a} + {1'b0, w_b_mod} + {{8{1'b0}}, i_sub};

  assign o_result = w_sum9[7:0];
  assign o_cout   = w_sum9[8]; // Cờ nhớ số học không dấu

  // 3. Phát hiện tràn số bù 2: hai toán hạng cùng dấu nhưng kết quả ra trái dấu
  assign o_overflow = (i_a[7] == w_b_mod[7]) && (o_result[7] != i_a[7]);
  ```

  > [!IMPORTANT]
  > **Phân biệt rõ Carry (`o_cout`) và Overflow (`o_overflow`)**
  > - **Carry Flag (`o_cout`):** Báo hiệu tràn kết quả trong **số học không dấu** (khi tổng vượt quá 255).
  > - **Overflow Flag (`o_overflow`):** Báo hiệu tràn kết quả trong **số học có dấu bù 2** (khi tổng vượt ra ngoài dải $[-128, +127]$).
  > - Không được nhầm lẫn hai cờ này: Một phép tính có thể có nhớ nhưng không tràn, hoặc bị tràn mà không có nhớ!

- **Nhiệm vụ của người học:**
  1. Hoàn thành module `add_sub_8b.v`.
  2. Tích hợp vào module tầng đỉnh `top_lab02.v` cùng tầng bọc `board_io`: `SW[7:4]` là toán hạng $A$, `SW[3:0]` là toán hạng $B$, phím `KEY[0]` chọn phép tính (thả là Cộng, nhấn là Trừ), `LEDR[7:0]` hiển thị kết quả, `LEDR[8]` báo cờ nhớ, `LEDR[9]` báo cờ tràn.
  3. Nạp bitstream lên kit DE25-Standard và thực hiện nghiệm thu các trường hợp cộng/trừ bình thường và trường hợp kích hoạt cờ tràn.

*Mã nguồn tham chiếu hoàn chỉnh:* `src/lab02/add_sub_8b.v` & `src/lab02/top_lab02.v`

---

### Ex4 (Tiêu chuẩn). Bộ so sánh 8-bit và Bộ mã hóa Ưu tiên 8 sang 3

- **Đoạn mã mẫu cốt lõi của Bộ so sánh hỗ trợ cả có dấu và không dấu:**
  ```verilog
  always @(*) begin
      o_eq = (i_a == i_b);
      if (i_is_signed) begin
          // Sử dụng hàm hệ thống $signed() để ép kiểu so sánh có dấu bù 2
          o_gt = ($signed(i_a) > $signed(i_b));
          o_lt = ($signed(i_a) < $signed(i_b));
      end else begin
          o_gt = (i_a > i_b);
          o_lt = (i_a < i_b);
      end
  end
  ```

- **Đoạn mã mẫu cốt lõi của Bộ mã hóa ưu tiên 8 sang 3 (`priority_encoder_8to3.v`):**
  Áp dụng cấu trúc `casex` với các bit không quan tâm `x` để suy luận mạch mã hóa ưu tiên theo chuẩn công nghiệp (bit 7 có quyền ưu tiên cao nhất):
  ```verilog
  always @(*) begin
      o_valid = 1'b1;
      casex (i_req)
          8'b1xxx_xxxx: o_code = 3'd7;
          8'b01xx_xxxx: o_code = 3'd6;
          // ...
          8'b0000_0001: o_code = 3'd0;
          default: begin
              o_code  = 3'd0;
              o_valid = 1'b0; // Không có yêu cầu nào tích cực
          end
      endcase
  end
  ```

*Mã nguồn tham chiếu hoàn chỉnh:* `src/lab02/comparator_8b.v` & `src/lab02/priority_encoder_8to3.v`

---

### Ex5 (Thử thách Nâng cao). Thư viện Tổ hợp Tham số hóa và Self-Checking Testbench Ca biên

1. **Bộ dồn kênh tham số hóa (`mux_param.v`):**
   Sử dụng cú pháp Part-Select biến đổi `[base +: width]` của Verilog-2001 để chọn kênh dữ liệu có độ rộng bất kỳ từ một bus gom.
2. **Bộ giải mã 3 sang 8 (`decoder_3to8.v`):**
   Dùng toán tử dịch bit `8'b0000_0001 << i_sel` tạo mã One-Hot.
3. **Self-Checking Testbench kiểm thử góc biên (`tb_add_sub_8b_selfcheck.v`):**
   - Kiểm tra tự động 9 ca biên khắc nghiệt nhất:
     - Tràn số dương cực đại: $127 + 1 = 128 \rightarrow \text{ovf}=1$.
     - Tràn số dương hai toán hạng lớn: $127 + 127 = 254 \rightarrow \text{ovf}=1$.
     - Tràn số âm cực đại: $-128 - 1 = +127 \rightarrow \text{ovf}=1$.
     - Trừ chính nó: $A - A = 0 \rightarrow \text{cout}=1$ (do bù 2 ngập cờ nhớ).
     - Tràn không dấu nhưng không tràn có dấu: $200 + 100 = 300 \rightarrow \text{cout}=1, \text{ovf}=0$.
   - Quét ngẫu nhiên thêm 100 ca thử nghiệm. Toàn bộ 109 ca đều được công cụ tự động đối chiếu với mô hình toán học và in xác nhận:
   ```text
   ==========================================================================
     START SELF-CHECKING TESTBENCH CHO BO CONG/TRU 8-BIT (Lab 2 - Ex5)
   ==========================================================================
   --------------------------------------------------------------------------
     >>> KET QUA: TOAN BO 109/109 CA KIEM THU DEU DAT CHUAN [ALL PASS]! <<<
   ==========================================================================
   === HOAN TAT KIEM CHUNG TOAN BO LAB 2: ALL PASS ===
   ```

---

## IV. Báo cáo Thu hoạch & Đánh giá Nghiệm thu (Post-lab)

### 1. Phiếu Nghiệm thu Thực hành tại Bàn

| Tiêu chí Đánh giá | Yêu cầu Kỹ thuật Cụ thể | Trọng số | Đánh giá (Đạt / Chưa đạt) |
| :--- | :--- | :---: | :---: |
| **1. Chuẩn bị Pre-lab** | Hoàn thành bảng chân trị Full Adder, phân tích bản chất Carry vs Overflow vào vở chuẩn bị. | 20% | [ ] Đạt &nbsp;&nbsp; [ ] Chưa đạt |
| **2. Chất lượng Mã RTL** | Mã nguồn chuẩn Verilog-2001, kế thừa IP `board_io` từ Lab 1, biên dịch `0 Errors, 0 Warnings`. | 20% | [ ] Đạt &nbsp;&nbsp; [ ] Chưa đạt |
| **3. Mô phỏng & Verification** | Dạng sóng Ex1 đúng bảng chân trị; Testbench Ex5 chạy tự động đạt `ALL PASS` 109/109 ca. | 25% | [ ] Đạt &nbsp;&nbsp; [ ] Chưa đạt |
| **4. Nghiệm thu Phần cứng** | Nạp board DE25-Standard; mạch cộng/trừ phản ứng chính xác theo SW và phím KEY; đèn báo tràn hoạt động đúng. | 25% | [ ] Đạt &nbsp;&nbsp; [ ] Chưa đạt |
| **5. Vấn đáp Kỹ thuật** | Giải thích cơ chế phát hiện tràn số bù 2 và sự khác biệt giữa RCA với bộ cộng Carry-Lookahead. | 10% | [ ] Đạt &nbsp;&nbsp; [ ] Chưa đạt |

### 2. Câu hỏi Thu hoạch Báo cáo
1. Tại sao công thức phát hiện tràn số bù 2 có thể viết dưới dạng `(i_a[7] == w_b_mod[7]) && (o_result[7] != i_a[7])`? Hãy chứng minh công thức này tương đương với điều kiện cờ nhớ đi vào bit MSB khác cờ nhớ đi ra khỏi bit MSB ($C_7 \ne C_8$).
2. Trong phép trừ số bù 2 $A - B$, tại sao khi $A \ge B$ (với $A, B$ là số không dấu) thì cờ ngõ ra `o_cout` luôn bằng 1, còn khi $A < B$ thì `o_cout` lại bằng 0?
3. So sánh cấu trúc phần cứng và tốc độ lan truyền tín hiệu giữa Bộ cộng lan truyền cờ nhớ (**Ripple-Carry Adder**) và Bộ cộng tính trước cờ nhớ (**Carry-Lookahead Adder — CLA**). Khi số bit tăng lên 32-bit hoặc 64-bit, tại sao các vi xử lý hiện đại không sử dụng RCA đơn thuần?

---

## V. Phụ lục: Khung Giao tiếp Module Khởi tạo (Starter Templates)

> [!NOTE]
> **Quy định Sử dụng Khung Giao tiếp (Starter Skeleton):**
> Phụ lục này chỉ cung cấp **khai báo tên module, tham số (`parameter`) và danh sách cổng giao tiếp (`input`/`output`)** nhằm giúp người học đồng bộ chuẩn tên tín hiệu với Dự án mẫu (*Golden Project Template*) trên kit DE25-Standard và kịch bản kiểm chứng của giảng viên.
> Người học tự xây dựng toàn bộ logic Datapath, Control Path (FSM) và Testbench dựa trên bản phân tích Pre-lab.

### 1. Khung Module `add_sub_8b` (`add_sub_8b.v`)

```verilog
`timescale 1ns/1ps
`default_nettype none

module add_sub_8b (
    input  wire [7:0] i_a,        // Toan hang A (8-bit)
    input  wire [7:0] i_b,        // Toan hang B (8-bit)
    input  wire       i_sub,      // 0: Cong, 1: Tru
    output wire [7:0] o_result,   // Ket qua 8-bit
    output wire       o_cout,     // Co nho ngap khong dau
    output wire       o_overflow  // Co tran so bu 2
);

    // Người học hoàn thiện khối Datapath / Control Path tại đây

endmodule

`default_nettype wire
```

### 2. Khung Module `comparator_8b` (`comparator_8b.v`)

```verilog
`timescale 1ns/1ps
`default_nettype none

module comparator_8b (
    input  wire [7:0] i_a,
    input  wire [7:0] i_b,
    input  wire       i_is_signed, // 0: So sanh khong dau, 1: So sanh co dau bu 2
    output reg        o_eq,        // A == B
    output reg        o_gt,        // A > B
    output reg        o_lt         // A < B
);

    // Người học hoàn thiện khối Datapath / Control Path tại đây

endmodule

`default_nettype wire
```

### 3. Khung Module `decoder_3to8` (`decoder_3to8.v`)

```verilog
`timescale 1ns/1ps
`default_nettype none

module decoder_3to8 (
    input  wire [2:0] i_sel,  // Ma ngo vao 3-bit
    input  wire       i_en,   // Chan cho phep tich cuc muc cao
    output wire [7:0] o_out   // 8 duong ngõ ra giai ma (One-hot khi i_en=1)
);

    // Người học hoàn thiện khối Datapath / Control Path tại đây

endmodule

`default_nettype wire
```

### 4. Khung Module `full_adder` (`full_adder.v`)

```verilog
`timescale 1ns/1ps
`default_nettype none

module full_adder (
    input  wire i_a,
    input  wire i_b,
    input  wire i_cin,
    output wire o_sum,
    output wire o_cout
);

    // Người học hoàn thiện khối Datapath / Control Path tại đây

endmodule

`default_nettype wire
```

### 5. Khung Module `half_adder` (`half_adder.v`)

```verilog
`timescale 1ns/1ps
`default_nettype none

module half_adder (
    input  wire i_a,
    input  wire i_b,
    output wire o_sum,
    output wire o_cout
);

    // Người học hoàn thiện khối Datapath / Control Path tại đây

endmodule

`default_nettype wire
```

### 6. Khung Module `mux_param` (`mux_param.v`)

```verilog
`timescale 1ns/1ps
`default_nettype none

module mux_param #(
    parameter DATA_W = 8,  // Do rong bit moi kenh du lieu
    parameter NUM_CH = 4,  // So kenh du lieu ngo vao (4 kenh)
    parameter SEL_W  = 2   // Do rong bit tin hieu chon: 2^SEL_W >= NUM_CH
)(
    input  wire [NUM_CH*DATA_W-1:0] i_data_bus, // Bus gop cac kenh du lieu
    input  wire [SEL_W-1:0]          i_sel,      // Tin hieu chon kenh
    output wire [DATA_W-1:0]         o_data_out  // Kenh du lieu duoc chon
);

    // Người học hoàn thiện khối Datapath / Control Path tại đây

endmodule

`default_nettype wire
```

### 7. Khung Module `priority_encoder_8to3` (`priority_encoder_8to3.v`)

```verilog
`timescale 1ns/1ps
`default_nettype none

module priority_encoder_8to3 (
    input  wire [7:0] i_req,   // 8 yeu cau ngo vao (i_req[7] cao nhat)
    output reg  [2:0] o_code,  // Ma 3-bit tuong ung voi yeu cau cao nhat
    output reg        o_valid  // Báo co it nhat 1 yeu cau hop le
);

    // Người học hoàn thiện khối Datapath / Control Path tại đây

endmodule

`default_nettype wire
```

### 8. Khung Module `ripple_adder_4b` (`ripple_adder_4b.v`)

```verilog
`timescale 1ns/1ps
`default_nettype none

module ripple_adder_4b (
    input  wire [3:0] i_a,
    input  wire [3:0] i_b,
    input  wire       i_cin,
    output wire [3:0] o_sum,
    output wire       o_cout
);

    // Người học hoàn thiện khối Datapath / Control Path tại đây

endmodule

`default_nettype wire
```

### 9. Khung Module `top_lab02` (`top_lab02.v`)

```verilog
`timescale 1ns/1ps
`default_nettype none

module top_lab02 (
    input  wire [3:0] KEY,      // 4 nut nhan tren board DE25 (Active-Low)
    input  wire [9:0] SW,       // 10 cong tac gat tren board DE25
    output wire [9:0] LEDR      // 10 den LED do tren board DE25
);

    // Người học hoàn thiện khối Datapath / Control Path tại đây

endmodule

`default_nettype wire
```

### Danh mục Tệp Kiểm chứng Cần Hoàn thiện

| STT | Tệp Testbench | Yêu cầu Kiểm chứng Tối thiểu |
| :---: | :--- | :--- |
| 1 | `tb_add_sub_8b_selfcheck.v` | Biên dịch `vlog -vlog01compat -lint` đạt `0 Errors, 0 Warnings`; tự động kiểm tra các ca biên và báo `ALL PASS`. |
| 2 | `tb_full_adder.v` | Biên dịch `vlog -vlog01compat -lint` đạt `0 Errors, 0 Warnings`; tự động kiểm tra các ca biên và báo `ALL PASS`. |
