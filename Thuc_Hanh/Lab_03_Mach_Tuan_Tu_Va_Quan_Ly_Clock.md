# Lab 3. Mạch Tuần tự Đồng bộ và Quản lý Xung nhịp

> **Thông tin bài thực hành:**
> - **Môn học:** Thực hành Thiết kế Hệ thống Số và Vi mạch với Verilog HDL
> - **Thời lượng:** 4 giờ thực hành tại phòng lab.
> - **Nền tảng phần cứng & phần mềm:** Kit FPGA Intel DE25-Standard (Intel Agilex 5 SoC FPGA E-Series), Intel Quartus Prime Pro Edition Edition, ModelSim / QuestaSim 20.1.
> - **Mục tiêu bài thực hành:** 
>   - Hiểu rõ cơ chế lưu trữ trạng thái của phần tử nhớ Flip-Flop nhạy cạnh, phân biệt Reset bất đồng bộ (**Asynchronous Reset**) và Reset đồng bộ (**Synchronous Reset**).
>   - Thiết kế Thanh ghi 8-bit đa chức năng: Cho phép nạp (`i_load`), giữ nguyên dữ liệu (`i_hold`) và xóa xóa đồng bộ (`i_clr`).
>   - Thiết kế Bộ đếm lên/xuống Modulo-N tham số hóa (`counter_updn_mod_n`) và Bộ tạo xung kích hoạt định thời chuẩn (**Clock Enable / Tick Generator**).
>   - Nắm vững quy tắc vi mạch cốt lõi: Không tạo xung clock mới bằng logic tổ hợp hay bộ đếm; điều phối nhịp hoạt động bằng xung **Clock Enable**.
>   - Xây dựng chuỗi xử lý tín hiệu ngõ vào bất đồng bộ hoàn chỉnh: Mạch đồng bộ 2 tầng (**2-FF Synchronizer**), Mạch lọc chống dội tiếp điểm cơ khí (**Debouncer**) và Mạch phát hiện cạnh xung (**Edge Detector**).

---

## I. Danh mục Bài tập Phân cấp trong Lab 3

| Bài tập | Phân loại | Nội dung thực hành chi tiết | Yêu cầu chuẩn đầu ra |
| :---: | :---: | :--- | :--- |
| **Ex1** | Cốt lõi | Thiết kế D Flip-Flop Reset bất đồng bộ (`dff_async_rst`) và D-FF Reset đồng bộ (`dff_sync_rst`). | Phân biệt hành vi ngõ ra khi kích hoạt và nhả Reset giữa chu kỳ xung nhịp trên ModelSim Waveform. |
| **Ex2** | Cốt lõi | Thiết kế Thanh ghi 8-bit đa chức năng (`register_8b`) hỗ trợ nạp dữ liệu, giữ dữ liệu và xóa đồng bộ. | Module thanh ghi cập nhật đồng bộ theo cạnh lên xung nhịp `i_clk`, biên dịch sạch `Errors: 0, Warnings: 0`. |
| **Ex3** | Trọng tâm | Thiết kế Bộ đếm lên/xuống Modulo-N tham số hóa (`counter_updn_mod_n`); tích hợp lên kit DE25-Standard qua module `top_lab03`. | Bộ đếm đếm từ 0 đến N - 1 (mặc định Modulo-10); hỗ trợ đảo chiều đếm qua SW và chọn chế độ tự động 1 Hz hoặc thủ công. |
| **Ex4** | Tiêu chuẩn | Thiết kế Bộ phát xung kích hoạt định thời (`tick_gen`) tạo xung rộng đúng 1 chu kỳ clock gốc ở tần số 1 Hz và 1 kHz. | Module `tick_gen` tạo nhịp chuẩn để điều khiển LED chớp tắt 1 Hz mà không sinh ra miền clock mới. |
| **Ex5** | Thử thách | Xây dựng mạch điều hòa nút nhấn hoàn chỉnh (`btn_conditioner` gồm `sync2_cdc` + `debouncer` + `edge_detector_2ff`). | Self-Checking Testbench mô phỏng dội nhiễu cơ khí phức tạp, xác nhận ngõ ra phát đúng duy nhất 1 xung kích hoạt sạch. |

> [!NOTE]
> **Quy định hoàn thành tại phòng thực hành:**
> - **Ex1 – Ex3:** Bắt buộc hoàn thành và nghiệm thu trực tiếp với Giảng viên tại bàn thực hành trong buổi học (chiếm 70% tổng điểm buổi thực hành).
> - **Ex4:** Thực hiện khi hoàn thành sớm phần cốt lõi (chiếm 15% điểm).
> - **Ex5:** Thử thách nâng cao, hoàn thiện kiểm chứng tự động và nộp báo cáo trong Post-lab (chiếm 15% điểm).

---

## II. Chuẩn bị Trước Giờ Thực hành (Pre-lab)

Người học hoàn thành các nội dung chuẩn bị lý thuyết sau vào vở chuẩn bị thí nghiệm trước khi vào phòng thực hành:

1. **Nguyên lý D Flip-Flop và thời gian định thời STA:**
   - Vẽ bảng trạng thái và giản đồ thời gian của D-FF nhạy cạnh lên xung nhịp (*posedge*).
   - Định nghĩa thời gian thiết lập (*Setup Time* $t_{\text{su}}$) và thời gian giữ (*Hold Time* $t_{\text{h}}$). Điều gì xảy ra khi tín hiệu dữ liệu ngõ vào thay đổi bên trong vùng cửa sổ bảo vệ này?
   - Hiện tượng bất ổn định (**Metastability**) là gì? Tại sao mạch đồng bộ 2 tầng Flip-Flop (2-FF Synchronizer) có thể làm giảm xác suất lan truyền trạng thái bất ổn định vào logic nội bộ?
2. **So sánh Reset đồng bộ vs Reset bất đồng bộ:**
   - Phân biệt cú pháp Verilog trong danh sách độ nhạy (`sensitivity list`) của khối `always` giữa D-FF có Reset bất đồng bộ và D-FF có Reset đồng bộ.
   - Ưu và nhược điểm của từng phương pháp Reset trong thiết kế vi mạch ASIC và FPGA.
3. **Tính toán thông số chia tần số cho Tick Generator:**
   - Cho xung nhịp hệ thống của board DE25-Standard là $f_{\text{clk}} = 50\text{ MHz}$ (chu kỳ $T = 20\text{ ns}$).
   - Tính số chu kỳ xung nhịp $N_1$ cần đếm để tạo xung Enable tần số $1\text{ kHz}$ (chu kỳ $1\text{ ms}$).
   - Tính số chu kỳ xung nhịp $N_2$ cần đếm để tạo xung Enable tần số $1\text{ Hz}$ (chu kỳ $1\text{ s}$).
   - Cần tối thiểu bao nhiêu bit cho thanh ghi bộ đếm `r_cnt` trong từng trường hợp?
4. **Hiện tượng dội tiếp điểm cơ khí (Mechanical Contact Bouncing):**
   - Giải thích hiện tượng dội phím khi bấm nút nhấn cơ khí: Tại sao một lần nhấn phím thực tế của con người lại tạo ra hàng chục xung dao động điện áp trong khoảng thời gian từ $5\text{ ms}$ đến $20\text{ ms}$?
   - Nếu đưa trực tiếp tín hiệu nút bấm chưa lọc dội vào chân clock hoặc chân đếm của bộ đếm nhị phân, hiện tượng gì sẽ xảy ra?


### Kiến trúc Hệ thống: Sơ đồ Chân Top I/O, Datapath Tuần tự và Khối Điều phối Đồng bộ

> [!NOTE]
> **Phân loại Kiến trúc (Lab 3 — Nền tảng Tuần tự Đồng bộ):** Toàn hệ thống vận hành chung trên một miền xung nhịp duy nhất `CLOCK_50`. Khối điều phối xung nhịp (`tick_gen` + `btn_conditioner` + MUX chọn nguồn `i_en`) đóng vai trò tiền đề cho tầng Control Path, cấp xung kích hoạt nhịp đơn điều khiển Datapath (`counter_updn_mod_n`).

```mermaid
%%{init: {"flowchart": {"minNodeWidth": 230}} }%%
flowchart LR
    subgraph IN_DE25 ["Chân Ngõ vào Kit DE25-Standard"]
        P_CLK["CLOCK_50 - Xung nhịp hệ thống 50 MHz"]
        P_KEY["KEY[0]: Reset_N - KEY[1]: Manual Step (Active-Low)"]
        P_SW["SW[0]: Up/Down - SW[1]: Auto/Manual"]
    end

    subgraph TOP_L3 ["Module top_lab03 (Đồng bộ đơn miền xung nhịp)"]
        BIO["Tầng bọc board_io - Chuẩn hóa KEY, SW, LEDR"]
        subgraph CTRL_L3 ["Khối Điều phối Tín hiệu Kích hoạt"]
            TG["tick_gen - Tạo xung Clock Enable 1 Hz"]
            BC["btn_conditioner - Sync2 + Debounce + Edge"]
            ENMUX["MUX chọn nguồn i_en theo SW[1]"]
            TG --> ENMUX
            BC --> ENMUX
        end
        subgraph DP_L3 ["Datapath Tuần tự"]
            CNT["counter_updn_mod_n - Bộ đếm Modulo-10 4-bit"]
            HB["Flip-Flop Heartbeat 1 Hz"]
        end
        ENMUX -->|i_en rộng 1 chu kỳ| CNT
        TG -->|w_tick_1hz| HB
    end

    subgraph OUT_DE25 ["Chân Ngõ ra Kit DE25-Standard"]
        P_LED["LEDR[3:0]: Giá trị đếm - LEDR[4]: o_tick - LEDR[9]: Heartbeat"]
    end

    P_CLK --> TG
    P_CLK --> BC
    P_CLK --> CNT
    P_KEY --> BIO
    P_SW --> BIO
    BIO -->|w_key[1]| BC
    BIO -->|w_sw[1]| ENMUX
    BIO -->|w_sw[0] Up/Down| CNT
    CNT --> BIO
    HB --> BIO
    BIO --> P_LED
```
---

## III. Hướng dẫn Thực hành Chi tiết Từng Bài tập

```mermaid
%%{init: {"flowchart": {"minNodeWidth": 620}} }%%
flowchart TD
    subgraph Flow ["Tiến trình Thực hiện Lab 3"]
        E1["Ex1: dff_async_rst.v và dff_sync_rst.v - So sánh nhả Reset giữa chu kỳ xung"] --> E2["Ex2: register_8b.v - Thanh ghi 8-bit đa năng có nạp, giữ và xóa mức đồng bộ"]
        E2 --> E4["Ex4: tick_gen.v - Bộ tạo xung kích hoạt nhịp đơn Clock Enable 1 Hz / 100 Hz"]
        E4 --> E3["Ex3: counter_updn_mod_n.v và top_lab03.v - Bộ đếm Modulo-10 trên board DE25"]
        E3 --> E5["Ex5: btn_conditioner.v - Chuỗi đồng bộ 2-FF, lọc chống dội và bắt cạnh xung"]
    end
```

---

### Ex1. D Flip-Flop Reset Bất đồng bộ vs Reset Đồng bộ

Phân biệt cơ chế Reset là kỹ năng nền tảng trong thiết kế vi mạch RTL nhằm đảm bảo trạng thái khởi tạo tin cậy cho toàn bộ hệ thống số.

- **Đoạn mã mẫu cốt lõi và So sánh hai cơ chế Reset:**
  ```verilog
  // 1. D-FF với Reset bất đồng bộ tích cực mức thấp (Asynchronous Reset)
  always @(posedge i_clk or negedge i_rst_n) begin
      if (!i_rst_n) o_q <= 1'b0; // Tác động tức thời không chờ xung nhịp
      else          o_q <= i_d;
  end

  // 2. D-FF với Reset đồng bộ tích cực mức thấp (Synchronous Reset)
  always @(posedge i_clk) begin
      if (!i_rst_n) o_q <= 1'b0; // Chỉ tác động khi có cạnh lên xung nhịp
      else          o_q <= i_d;
  end
  ```

  > [!NOTE]
  > **Phân tích bản chất phần cứng**
  > - **Reset bất đồng bộ:** Ánh xạ trực tiếp vào chân xóa phần cứng chuyên dụng (*Direct Clear/Preset Pin*) của ô nhớ Flip-Flop trong tế bào ALM. Hệ thống lập tức trở về trạng thái an toàn ngay cả khi xung clock bị treo.
  > - **Reset đồng bộ:** Trình biên dịch tổng hợp chèn thêm cổng logic AND/MUX vào trước ngõ vào $D$ của Flip-Flop. Mạch có khả năng chống nhiễu xung nhọn tốt hơn nhưng bắt buộc xung clock phải đang dao động ổn định.

- **Nhiệm vụ của người học:**
  1. Hoàn thành 2 module D-FF và chạy mô phỏng trên ModelSim.
  2. Kích thích tín hiệu `i_rst_n` hạ xuống 0 tại thời điểm giữa hai sườn xung nhịp; quan sát ngõ ra `w_q_async` lập tức rơi về 0, trong khi `w_q_sync` phải chờ đến cạnh lên clock tiếp theo mới chuyển trạng thái.

*Mã nguồn tham chiếu hoàn chỉnh:* `src/lab03/dff_async_rst.v`

---

### Ex2. Thiết kế Thanh ghi 8-bit Đa chức năng

Thanh ghi (Register) là phần tử lưu trữ dữ liệu trung tâm trong kiến trúc Datapath, phối hợp giữa lưu giữ dữ liệu và nạp kết quả tính toán.

- **Đoạn mã mẫu cốt lõi và Cấu trúc Thứ tự Ưu tiên Điều khiển:**
  ```verilog
  always @(posedge i_clk or negedge i_rst_n) begin
      if (!i_rst_n) begin
          o_q <= 8'h00;  // 1. Ưu tiên cao nhất: Reset bất đồng bộ
      end else if (i_clr) begin
          o_q <= 8'h00;  // 2. Ưu tiên thứ hai: Xóa đồng bộ
      end else if (i_load) begin
          o_q <= i_data; // 3. Nạp dữ liệu mới khi có tín hiệu cho phép
      end else begin
          o_q <= o_q;    // 4. Giữ nguyên trạng thái cũ (Hold)
      end
  end
  ```

  > [!TIP]
  > **Bản chất của chân cho phép nạp (Clock Enable)**
  > Trong thiết kế vi mạch hiện đại, nhánh `else if (i_load)` sẽ được trình tổng hợp Quartus Prime ánh xạ trực tiếp vào chân **Clock Enable (ENA)** của Flip-Flop phần cứng trong ALM. Điều này giúp xung nhịp cấp vào thanh ghi vẫn liên tục và ổn định mà không cần ngắt xung nhịp clock (*không dùng Gated Clock*).

*Mã nguồn tham chiếu hoàn chỉnh:* `src/lab03/register_8b.v`

---

### Ex3 (Trọng tâm Bắt buộc). Bộ đếm Modulo-N Tham số hóa và Triển khai Phần cứng trên DE25-Standard

Thiết kế bộ đếm lên/xuống có chu kỳ đếm tham số hóa `MOD_N`, tích hợp xung nhịp Enable và triển khai lên kit DE25-Standard.

```mermaid
flowchart LR
    CLK["CLOCK_50 (50 MHz)"] --> TICK["Bộ tạo nhịp tick_gen - (Xung Enable 1 Hz)"]
    KEY1["Nút nhấn KEY[1]"] --> COND["Mạch điều hòa nút nhấn - (btn_conditioner)"]
    SW1["SW[1]: Chế độ Auto/Manual"] --> MUX_EN["Bộ chọn nguồn kích hoạt"]
    TICK --> MUX_EN
    COND --> MUX_EN
    MUX_EN -->|i_en| CNT["Bộ đếm lên/xuống Modulo-10 - (counter_updn_mod_n)"]
    SW0["SW[0]: Up/Down"] --> CNT
    CNT --> LED["Đèn LEDR[3:0] (Giá trị đếm)"]
    CNT --> TICK_LED["Đèn LEDR[4] (Cờ tràn chu kỳ)"]
    TICK --> HB["Đèn LEDR[9] (Heartbeat 1 Hz)"]
```

- **Đoạn mã mẫu cốt lõi của Bộ đếm Modulo-N:**
  ```verilog
  always @(posedge i_clk or negedge i_rst_n) begin
      if (!i_rst_n) begin
          o_count <= {WIDTH{1'b0}};
      end else if (i_en) begin
          if (i_up_down) begin
              // Đếm lên: Chạm ngưỡng (MOD_N - 1) thì quay vòng về 0
              o_count <= (o_count == MOD_N - 1) ? {WIDTH{1'b0}} : (o_count + 1'b1);
          end else begin
              // Đếm xuống: Chạm 0 thì quay vòng về (MOD_N - 1)
              o_count <= (o_count == {WIDTH{1'b0}}) ? (MOD_N - 1) : (o_count - 1'b1);
          end
      end
  end

  // Phát xung cờ nhớ o_tick rộng 1 chu kỳ clock khi chạm biên chu kỳ đếm
  assign o_tick = (i_en) && ((i_up_down && (o_count == MOD_N - 1)) ||
                             (!i_up_down && (o_count == {WIDTH{1'b0}})));
  ```

- **Nhiệm vụ của người học:**
  1. Hoàn thiện module `counter_updn_mod_n.v` với các tham số mặc định `WIDTH = 4`, `MOD_N = 10`.
  2. Tích hợp vào module tầng đỉnh `top_lab03.v`: Nút `KEY[1]` làm xung đếm thủ công (qua `btn_conditioner`), công tắc `SW[1]` chọn chế độ Tự động đếm 1 Hz / Thủ công, `SW[0]` chọn hướng đếm.
  3. Nạp lên kit DE25-Standard: Kiểm tra đèn `LEDR[9]` chớp nhịp 1 Hz (*Heartbeat*) và đèn `LEDR[3:0]` đếm tuần hoàn từ 0 đến 9.

*Mã nguồn tham chiếu hoàn chỉnh:* `src/lab03/counter_updn_mod_n.v` & `src/lab03/top_lab03.v`

---

### Ex4 (Tiêu chuẩn). Bộ tạo Xung nhịp Kích hoạt Clock Enable (Tick Generator)

> [!WARNING]
> **Nguyên tắc Thiết kế Bắt buộc về Quản lý Xung nhịp trong Vi mạch:**
> Tuyệt đối không tạo xung clock chậm bằng cách đưa trực tiếp ngõ ra bộ đếm vào chân clock của các Flip-Flop khác (`assign new_clk = cnt[N];`). Việc làm này tạo ra các miền xung nhịp phụ không đồng bộ (*Gated Clock / Ripple Clock*), gây méo dạng sóng trễ (*Clock Skew*), khó khăn cho công cụ phân tích định thời tĩnh STA và dẫn tới hoạt động sai sót ngẫu nhiên trên phần cứng thực tế.
> Toàn bộ hệ thống phải chạy chung trên một xung nhịp duy nhất `CLOCK_50`. Mọi thao tác chạy chậm đều được điều phối thông qua xung **Clock Enable** rộng đúng 1 chu kỳ clock gốc.

- **Đoạn mã mẫu cốt lõi tạo xung kích hoạt nhịp đơn (Tick Generator):**
  ```verilog
  localparam MAX_COUNT = (CLK_FREQ_HZ / TICK_FREQ_HZ);
  localparam CNT_W     = $clog2(MAX_COUNT);

  reg [CNT_W-1:0] r_cnt;

  always @(posedge i_clk or negedge i_rst_n) begin
      if (!i_rst_n) begin
          r_cnt  <= {CNT_W{1'b0}};
          o_tick <= 1'b0;
      end else begin
          if (r_cnt == MAX_COUNT - 1) begin
              r_cnt  <= {CNT_W{1'b0}};
              o_tick <= 1'b1; // Phát xung duy nhất rộng đúng 1 chu kỳ clock gốc
          end else begin
              r_cnt  <= r_cnt + 1'b1;
              o_tick <= 1'b0;
          end
      end
  end
  ```

*Mã nguồn tham chiếu hoàn chỉnh:* `src/lab03/tick_gen.v`

---

### Ex5 (Thử thách Nâng cao). Chuỗi Điều hòa Tín hiệu Nút nhấn Hoàn chỉnh (Input Conditioning)

Các nút nhấn cơ khí bên ngoài board mạch là nguồn tín hiệu hoàn toàn bất đồng bộ và bị dội nhiễu tiếp điểm tiếp xúc. Module `btn_conditioner` tích hợp trọn vẹn 3 tầng xử lý:

```mermaid
flowchart LR
    RAW["Nút nhấn bất đồng bộ - (i_btn_raw)"] --> S1["1. Mạch Đồng bộ 2-FF - (sync2_cdc.v) - Triệt tiêu bất ổn định"]
    S1 --> S2["2. Mạch Lọc chống dội - (debouncer.v) - Đếm ổn định 10 ms"]
    S2 --> S3["3. Mạch Phát hiện cạnh - (edge_detector_2ff.v) - Trích xuất cạnh lên"]
    S3 --> PULSE["Xung duy nhất 1 chu kỳ - (o_btn_pulse)"]
    S2 --> LEVEL["Mức logic sạch nhiễu - (o_btn_level)"]
```

1. **Mạch Đồng bộ 2-FF (`sync2_cdc.v`):** Ngăn ngừa hiện tượng vi phạm thời gian Setup/Hold khi tín hiệu nút nhấn đi vào miền xung nhịp 50 MHz.
2. **Mạch Lọc chống dội (`debouncer.v`):** Yêu cầu tín hiệu phải giữ nguyên mức logic liên tục trong 500.000 chu kỳ (tương đương 10 ms ở 50 MHz) mới chuyển mức ngõ ra, loại bỏ hoàn toàn các xung nhiễu quá độ.
3. **Mạch Phát hiện cạnh (`edge_detector_2ff.v`):** So sánh trạng thái hiện tại với trạng thái trễ 1 chu kỳ clock để xuất ra đúng 1 xung kích hoạt `o_posedge_tick` rộng 20 ns khi người dùng nhấn nút.
4. **Module Tích hợp (`btn_conditioner.v`):** Đóng gói thành IP chuẩn để tái sử dụng trong các bài Lab tiếp theo.
5. **Self-Checking Testbench (`tb_btn_conditioner_selfcheck.v`):**
   - Mô phỏng quá trình bấm phím thực tế: tạo các xung dội tiếp điểm dao động ngẫu nhiên 0 và 1 trước khi ổn định.
   - Kết quả kiểm chứng tự động xác nhận: Dù nút bấm dội hàng chục lần, mạch lọc chỉ xuất đúng duy nhất 1 xung kích hoạt `o_btn_pulse`, bộ đếm tăng chính xác từng bước và báo `ALL PASS`.

---

## IV. Báo cáo Thu hoạch & Đánh giá Nghiệm thu (Post-lab)

### 1. Phiếu Nghiệm thu Thực hành tại Bàn

| Tiêu chí Đánh giá | Yêu cầu Kỹ thuật Cụ thể | Trọng số | Đánh giá (Đạt / Chưa đạt) |
| :--- | :--- | :---: | :---: |
| **1. Chuẩn bị Pre-lab** | Hoàn thành phân tích Setup/Hold, Metastability và tính toán số chu kỳ Tick Generator vào vở chuẩn bị. | 20% | [ ] Đạt &nbsp;&nbsp; [ ] Chưa đạt |
| **2. Kỷ luật Quản lý Clock** | Tuân thủ tuyệt đối quy tắc Clock Enable; không tạo Gated Clock qua logic tổ hợp; biên dịch `0 Errors, 0 Warnings`. | 20% | [ ] Đạt &nbsp;&nbsp; [ ] Chưa đạt |
| **3. Mô phỏng & Verification** | Dạng sóng Ex1 phân biệt đúng Reset đồng bộ/bất đồng bộ; Testbench Ex5 lọc sạch nhiễu dội và đạt `ALL PASS`. | 25% | [ ] Đạt &nbsp;&nbsp; [ ] Chưa đạt |
| **4. Nghiệm thu Phần cứng** | Nạp board DE25-Standard; đèn Heartbeat chớp đều 1 Hz; chuyển đổi mượt mà giữa chế độ tự động và thủ công qua nút nhấn. | 25% | [ ] Đạt &nbsp;&nbsp; [ ] Chưa đạt |
| **5. Vấn đáp Kỹ thuật** | Giải thích cơ chế hoạt động của mạch đồng bộ 2-FF và nguyên lý lọc dội tiếp điểm bằng bộ đếm. | 10% | [ ] Đạt &nbsp;&nbsp; [ ] Chưa đạt |

### 2. Câu hỏi Thu hoạch Báo cáo
1. Tại sao việc sử dụng ngõ ra của một bộ đếm nhị phân làm xung clock cho các Flip-Flop khác (`always @(posedge counter[N])`) bị coi là lỗi thiết kế nghiêm trọng trong vi mạch số? Hãy phân tích nguy cơ trôi pha xung nhịp (*Clock Skew*) và ảnh hưởng tới công cụ phân tích định thời tĩnh STA.
2. Trình bày cơ chế hoạt động của mạch đồng bộ 2 tầng Flip-Flop (2-FF Synchronizer). Tại sao nó không thể triệt tiêu 100% hiện tượng bất ổn định nhưng lại làm giảm xác suất lỗi xuống mức cực kỳ nhỏ (MTBF hàng nghìn năm)?
3. Phân tích sự đánh đổi giữa thời gian lọc chống dội (*Debounce Time*) và độ trễ phản hồi của hệ thống đối với thao tác của con người. Nếu đặt thời gian lọc dội quá ngắn (ví dụ $10\ \mu\text{s}$) hoặc quá dài (ví dụ $1\text{ s}$) thì sẽ phát sinh vấn đề gì?

---

## V. Phụ lục: Khung Giao tiếp Module Khởi tạo (Starter Templates)

> [!NOTE]
> **Quy định Sử dụng Khung Giao tiếp (Starter Skeleton):**
> Phụ lục này chỉ cung cấp **khai báo tên module, tham số (`parameter`) và danh sách cổng giao tiếp (`input`/`output`)** nhằm giúp người học đồng bộ chuẩn tên tín hiệu với Dự án mẫu (*Golden Project Template*) trên kit DE25-Standard và kịch bản kiểm chứng của giảng viên.
> Người học tự xây dựng toàn bộ logic Datapath, Control Path (FSM) và Testbench dựa trên bản phân tích Pre-lab.

### 1. Khung Module `btn_conditioner` (`btn_conditioner.v`)

```verilog
`timescale 1ns/1ps
`default_nettype none

module btn_conditioner #(
    parameter DEBOUNCE_CYCLES = 500_000 // 10 ms voi clock 50 MHz
)(
    input  wire i_clk,
    input  wire i_rst_n,
    input  wire i_btn_raw,       // Nut nhan vat ly (da qua dao cuc tinh)
    output wire o_btn_level,     // Muc logic da loc sach nhieu tiep diem
    output wire o_btn_pulse      // Xung duy nhat rong 1 chu ky clock khi nhan nut
);

    // Người học hoàn thiện khối Datapath / Control Path tại đây

endmodule

`default_nettype wire
```

### 2. Khung Module `counter_updn_mod_n` (`counter_updn_mod_n.v`)

```verilog
`timescale 1ns/1ps
`default_nettype none

module counter_updn_mod_n #(
    parameter WIDTH = 4,   // Do rong bit cua bo dem
    parameter MOD_N = 10   // Chu ky dem Modulo-N (Gia tri tu 0 den MOD_N - 1)
)(
    input  wire             i_clk,
    input  wire             i_rst_n,
    input  wire             i_en,      // Tin hieu cho phep dem (Clock Enable)
    input  wire             i_up_down, // 1: Dem len, 0: Dem xuong
    output reg  [WIDTH-1:0] o_count,   // Gia tri bo dem ngõ ra
    output wire             o_tick     // Xung bao tran chu ky dem
);

    // Người học hoàn thiện khối Datapath / Control Path tại đây

endmodule

`default_nettype wire
```

### 3. Khung Module `debouncer` (`debouncer.v`)

```verilog
`timescale 1ns/1ps
`default_nettype none

module debouncer #(
    parameter DEBOUNCE_CYCLES = 500_000 // 10 ms voi clock 50 MHz (khi mo phong co the giam xuong)
)(
    input  wire i_clk,
    input  wire i_rst_n,
    input  wire i_btn,       // Tin hieu nut nhan da qua dong bo
    output reg  o_btn_clean  // Tin hieu sach nhieu tiep diem
);

    // Người học hoàn thiện khối Datapath / Control Path tại đây

endmodule

`default_nettype wire
```

### 4. Khung Module `dff_async_rst` (`dff_async_rst.v`)

```verilog
`timescale 1ns/1ps
`default_nettype none

module dff_async_rst (
    input  wire i_clk,
    input  wire i_rst_n, // Tich cuc muc thap (Active-Low)
    input  wire i_d,
    output reg  o_q
);

    // Người học hoàn thiện khối Datapath / Control Path tại đây

endmodule

module dff_sync_rst (
    input  wire i_clk,
    input  wire i_rst_n, // Reset chi co tac dung tai canh len xung nhịp
    input  wire i_d,
    output reg  o_q
);

    // Người học hoàn thiện khối Datapath / Control Path tại đây

endmodule

`default_nettype wire
```

### 5. Khung Module `edge_detector_2ff` (`edge_detector_2ff.v`)

```verilog
`timescale 1ns/1ps
`default_nettype none

module edge_detector_2ff (
    input  wire i_clk,
    input  wire i_rst_n,
    input  wire i_sig,
    output wire o_posedge_tick, // Xung rong 1 chu ky clock tai canh len
    output wire o_negedge_tick  // Xung rong 1 chu ky clock tai canh xuong
);

    // Người học hoàn thiện khối Datapath / Control Path tại đây

endmodule

`default_nettype wire
```

### 6. Khung Module `register_8b` (`register_8b.v`)

```verilog
`timescale 1ns/1ps
`default_nettype none

module register_8b (
    input  wire       i_clk,
    input  wire       i_rst_n, // Reset bat dong bo tich cuc muc thap
    input  wire       i_clr,   // Xoa dong bo tich cuc muc cao
    input  wire       i_load,  // Cho phep nap du lieu moi
    input  wire [7:0] i_data,  // Du lieu nap vao
    output reg  [7:0] o_q      // Du lieu luu tru ngõ ra
);

    // Người học hoàn thiện khối Datapath / Control Path tại đây

endmodule

`default_nettype wire
```

### 7. Khung Module `sync2_cdc` (`sync2_cdc.v`)

```verilog
`timescale 1ns/1ps
`default_nettype none

module sync2_cdc (
    input  wire i_clk,
    input  wire i_rst_n,
    input  wire i_async, // Tin hieu bat dong bo tu ngoai vi (nut nhan, cong tac)
    output wire o_sync   // Tin hieu da duoc dong bo voi mien clock i_clk
);

    // Người học hoàn thiện khối Datapath / Control Path tại đây

endmodule

`default_nettype wire
```

### 8. Khung Module `tick_gen` (`tick_gen.v`)

```verilog
`timescale 1ns/1ps
`default_nettype none

module tick_gen #(
    parameter CLK_FREQ_HZ  = 50_000_000, // Tan so clock he thong (50 MHz)
    parameter TICK_FREQ_HZ = 1           // Tan so xung Enable mong muon (1 Hz)
)(
    input  wire i_clk,
    input  wire i_rst_n,
    output reg  o_tick
);

    // Người học hoàn thiện khối Datapath / Control Path tại đây

endmodule

`default_nettype wire
```

### 9. Khung Module `top_lab03` (`top_lab03.v`)

```verilog
`timescale 1ns/1ps
`default_nettype none

module top_lab03 (
    input  wire       CLOCK_50,  // Xung nhip 50 MHz tren board DE25
    input  wire [3:0] KEY,       // 4 nut nhan vat ly (Active-Low)
    input  wire [9:0] SW,        // 10 cong tac gat
    output wire [9:0] LEDR       // 10 den LED do
);

    // Người học hoàn thiện khối Datapath / Control Path tại đây

endmodule

`default_nettype wire
```

### Danh mục Tệp Kiểm chứng Cần Hoàn thiện

| STT | Tệp Testbench | Yêu cầu Kiểm chứng Tối thiểu |
| :---: | :--- | :--- |
| 1 | `tb_btn_conditioner_selfcheck.v` | Biên dịch `vlog -vlog01compat -lint` đạt `0 Errors, 0 Warnings`; tự động kiểm tra các ca biên và báo `ALL PASS`. |
| 2 | `tb_sequential_blocks.v` | Biên dịch `vlog -vlog01compat -lint` đạt `0 Errors, 0 Warnings`; tự động kiểm tra các ca biên và báo `ALL PASS`. |
