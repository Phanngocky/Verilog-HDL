# Lab 5: Datapath và Control Path – FSMD (Đường dữ liệu và Khối điều khiển)

> **Mục tiêu học tập:**
> 1. Chuyển dịch tư duy từ thiết kế các module rời rạc sang tư duy kiến trúc hệ thống số hoàn chỉnh kết hợp giữa đường dữ liệu (Datapath) và đường điều khiển (Control Path / FSMD).
> 2. Thiết kế khối số học và logic (ALU) 8-bit đa chức năng, tính toán chính xác 4 cờ trạng thái nhị phân: Zero (Z), Carry (C), Negative (N) và Overflow (V) cho số nguyên bù 2.
> 3. Xây dựng tập thanh ghi (Register File) 4 thanh ghi 8-bit với cơ chế ghi đồng bộ và 2 cổng đọc bất đồng bộ song song.
> 4. Thiết kế bộ tích lũy (Accumulator) 8-bit hỗ trợ các chức năng Clear, Load, Enable Add/Sub theo thứ tự ưu tiên điều khiển chuẩn xác.
> 5. Hiện thực máy trạng thái FSMD điều phối chuỗi tính toán tự động qua giao thức bắt tay `i_start` / `o_busy` / `o_done`, nạp kiểm chứng thực tế trên kit FPGA DE25-Standard.

---

## I. Ma trận IP kế thừa và phát triển

| Tên IP Core | Xuất xứ / Tệp nguồn | Chức năng trong Lab 5 | Tái sử dụng ở các Lab sau |
| :--- | :--- | :--- | :--- |
| `board_io` | Kế thừa từ Lab 1 (`src/lab01/board_io.v`) | Chuẩn hóa cực tính phím bấm `KEY` và công tắc gạt `SW` | Mọi bài Lab trên FPGA |
| `btn_conditioner` | Kế thừa từ Lab 3 (`src/lab03/btn_conditioner.v`) | Khử dội phím và phát xung kích hoạt đơn chu kỳ cho `i_start` | Bộ điều khiển giao tiếp |
| `alu_8b` | Mới — Ex1 & Ex2 (`src/lab05/alu_8b.v`) | Khối số học & logic 8-bit tính toán kết quả và 4 cờ {Z, C, N, V} | Bộ xử lý trung tâm CPU mini |
| `register_file_4x8`| Mới — Ex3 (`src/lab05/register_file_4x8.v`)| Tập thanh ghi 4 thanh ghi 8-bit (R0–R3), 2 cổng đọc song song | Datapath các bộ vi xử lý |
| `accumulator_8b` | Mới — Ex4 (`src/lab05/accumulator_8b.v`)| Bộ tích lũy dữ liệu 8-bit đa chức năng Clear, Load, Add, Sub | Bộ đếm tích lũy đo lường |
| `datapath_fsmd` | Mới — Ex3 (`src/lab05/datapath_fsmd.v`) | Đường dữ liệu tích hợp tập thanh ghi, MUX lựa chọn và ALU | Trung tâm xử lý dữ liệu |
| `controller_fsmd`| Mới — Ex5 (`src/lab05/controller_fsmd.v`)| FSM 3-Always điều phối chuỗi nạp toán hạng và phép toán | Khối giải mã tập lệnh |
| `fsmd_top` | Tích hợp (`src/lab05/fsmd_top.v`) | Hệ thống FSMD hoàn chỉnh tính biểu thức $R = (A \times 2) + B - C$ | Module tính toán chuyên dụng |
| `top_lab05` | Tầng đỉnh (`src/lab05/top_lab05.v`) | Kết nối FSMD với `SW[7:0]`, `KEY[1]`, LED báo trạng thái và cờ | Thực nghiệm kit DE25-Standard |

---

## II. Chuẩn bị trước giờ thực hành (Pre-Lab)

Trước khi tiến hành thực hành, người học cần hoàn thiện các nội dung phân tích kiến trúc sau vào sổ tay:

### 1. Phân tích phân rã hệ thống FSMD
Một hệ thống số xử lý dữ liệu phức tạp luôn được chia thành hai phân vùng rõ rệt:
- **Đường dữ liệu (Datapath):** Bao gồm các phần tử phần cứng lưu trữ và biến đổi thông tin (thanh ghi, tập thanh ghi, bộ ghép kênh MUX, bộ cộng/trừ, ALU). Datapath nhận tín hiệu điều khiển từ Controller và phản hồi các cờ trạng thái (Status Flags) về Controller.
- **Đường điều khiển (Control Path / FSM):** Nhận tín hiệu điều khiển từ bên ngoài (như `i_start`, `i_rst_n`) và các cờ trạng thái từ Datapath để điều khiển chuỗi hoạt động của Datapath thông qua các tín hiệu cho phép ghi thanh ghi, địa chỉ đọc/ghi, mã lệnh ALU.

```
       +-----------------------------------------------------------+
       |                        HỆ THỐNG FSMD                      |
       |                                                           |
       |  Tín hiệu ngoài (i_start)             Tín hiệu trạng thái  |
       |       |                                    (o_done, o_busy)|
       |       v                                           ^       |
       |  +--------------------+                   +-------|----+  |
       |  |                    | Tín hiệu đ.khiển  |            |  |
       |  |  Controller (FSM)  |------------------>|  Datapath  |  |
       |  |                    |<------------------|            |  |
       |  +--------------------+     Cờ trạng thái +------------+  |
       |                               (Zero, Ovf)    ^       |    |
       +----------------------------------------------|-------|----+
                                                      |       v
                                                   Toán hạng  Kết quả
```

### 2. Định nghĩa bản chất toán học của 4 cờ ALU
Với hai toán hạng 8-bit $A$ và $B$ biểu diễn dưới dạng số bù 2 (dải giá trị $[-128, +127]$) hoặc số không dấu ($[0, 255]$):
- **Cờ Zero (Z):** Bật lên 1 khi tất cả các bit của kết quả đều bằng 0 ($R = 0$). Thường dùng để kiểm tra điều kiện bằng nhau trong các lệnh so sánh.
- **Cờ Carry (C):** Bật lên 1 khi phép cộng số không dấu bị tràn khỏi phạm vi 8-bit (xuất hiện bit nhớ thứ 9), hoặc phép trừ có hiện tượng mượn bit.
- **Cờ Negative (N):** Phản ánh trực tiếp bit dấu cao nhất (MSB) của kết quả ($N = R[7]$). Nếu $N = 1$, kết quả là số âm trong hệ bù 2.
- **Cờ Overflow (V):** Báo hiện tượng tràn số có dấu bù 2:
  - Phép cộng hai số cùng dấu cho ra kết quả khác dấu:

$$
V_{\text{ADD}} = (A[7] == B[7]) \land (R[7] \neq A[7])
$$

  - Phép trừ hai số khác dấu cho ra kết quả khác dấu của số bị trừ:

$$
V_{\text{SUB}} = (A[7] \neq B[7]) \land (R[7] \neq A[7])
$$

### 3. Lập bảng tín hiệu điều khiển của bài toán $R = (A \times 2) + B - C$
Hệ thống sử dụng tập thanh ghi 4 phần tử ($R_0, R_1, R_2, R_3$):
- $R_0$: Chứa toán hạng $A$.
- $R_1$: Chứa toán hạng $B$.
- $R_2$: Chứa toán hạng $C$.
- $R_3$: Thanh ghi lưu trữ tạm các kết quả trung gian $T_1, T_2$.

| Bước / Trạng thái | Thao tác ngữ nghĩa RTL | Địa chỉ đọc A / B | Mã lệnh ALU | Nguồn ghi RF (`wr_sel`) | Địa chỉ ghi RF | Ghi kết quả (`res_en`) |
| :---: | :--- | :---: | :---: | :---: | :---: | :---: |
| `S_IDLE` | Chờ xung kích hoạt `i_start` | — | — | — | — | 0 |
| `S_LOAD_A` | $R_0 \leftarrow A$ | — | — | 0 (Dữ liệu ngoài) | $R_0$ (`2'b00`) | 0 |
| `S_LOAD_B` | $R_1 \leftarrow B$ | — | — | 0 (Dữ liệu ngoài) | $R_1$ (`2'b01`) | 0 |
| `S_LOAD_C` | $R_2 \leftarrow C$ | — | — | 0 (Dữ liệu ngoài) | $R_2$ (`2'b10`) | 0 |
| `S_CALC_MUL` | $R_3 \leftarrow R_0 \ll 1$ ($A \times 2$) | $R_0$ / — | `OP_SHL` | 1 (Ngõ ra ALU) | $R_3$ (`2'b11`) | 0 |
| `S_CALC_ADD` | $R_3 \leftarrow R_3 + R_1$ ($T_1 + B$) | $R_3$ / $R_1$ | `OP_ADD` | 1 (Ngõ ra ALU) | $R_3$ (`2'b11`) | 0 |
| `S_CALC_SUB` | $R_{\text{out}} \leftarrow R_3 - R_2$ ($T_2 - C$) | $R_3$ / $R_2$ | `OP_SUB` | — | — | 1 (Chốt ngõ ra) |
| `S_DONE` | Bật cờ `o_done = 1`, giữ kết quả | — | — | — | — | 0 |


### Kiến trúc Hệ thống: Sơ đồ Chân Top I/O, Phân tách FSMD và Giản đồ Trạng thái

#### 1. Sơ đồ Khối Chân Top I/O và Phân tách Datapath – Control Path (`top_lab05` / `fsmd_top`)

```mermaid
%%{init: {"flowchart": {"minNodeWidth": 240}} }%%
flowchart LR
    subgraph IN_DE25 ["Chân Ngõ vào Kit DE25-Standard"]
        P_CLK["CLOCK_50 - Xung nhịp 50 MHz"]
        P_KEY["KEY[0]: Reset_N - KEY[1]: Start FSMD (Active-Low)"]
        P_SW["SW[7:0]: Toán hạng A - SW[9:8]: Chọn hiển thị LEDR"]
    end

    subgraph TOP_L5 ["Module top_lab05 (Kiến trúc FSMD Chuẩn mực)"]
        BIO["Tầng bọc board_io và btn_conditioner"]
        subgraph CP_L5 ["Control Path (controller_fsmd)"]
            FSM["FSM 8 trạng thái - Điều phối nạp và tính toán"]
        end
        subgraph DP_L5 ["Datapath (datapath_fsmd)"]
            RF["register_file_4x8 - Lưu A, B, C, biến tạm"]
            ALU["alu_8b - Tính SHL, ADD, SUB và 4 cờ ZCNV"]
            RES["Thanh ghi Kết quả o_res và o_flags"]
            RF --> ALU
            ALU --> RES
        end
        FSM -->|o_rf_wr_en, o_rf_addr, o_alu_op, o_res_en, o_in_sel| DP_L5
        ALU -->|Cờ phản hồi o_alu_zero| FSM
    end

    subgraph OUT_DE25 ["Chân Ngõ ra Kit DE25-Standard"]
        P_LED["LEDR[7:0]: Kết quả/Cờ/Trạng thái - LEDR[8]: Busy - LEDR[9]: Done"]
    end

    P_CLK --> TOP_L5
    P_KEY --> BIO
    P_SW --> BIO
    BIO -->|w_start_pulse| FSM
    BIO -->|Toán hạng A, B, C| DP_L5
    FSM -->|o_busy, o_done, o_state| BIO
    RES -->|o_res, o_flags| BIO
    BIO --> P_LED
```

#### 2. Giản đồ Trạng thái FSM (`controller_fsmd`) và Tín hiệu Bắt tay

```mermaid
stateDiagram-v2
    [*] --> S_IDLE
    S_IDLE --> S_LOAD_A : i_start == 1
    S_LOAD_A --> S_LOAD_B : Ghi R0 = A
    S_LOAD_B --> S_LOAD_C : Ghi R1 = B
    S_LOAD_C --> S_CALC_MUL : Ghi R2 = C
    S_CALC_MUL --> S_CALC_ADD : R3 = R0 dịch trái 1 (A*2)
    S_CALC_ADD --> S_CALC_SUB : R3 = R3 + R1
    S_CALC_SUB --> S_DONE : o_res = R3 - R2
    S_DONE --> S_IDLE : Hoàn tất (o_done = 1)
```

| Nhóm tín hiệu | Tên tín hiệu | Chiều truyền | Vai trò trong kiến trúc FSMD |
| :--- | :--- | :---: | :--- |
| **Điều khiển nạp** | `o_in_sel[1:0]`, `o_rf_wr_en`, `o_rf_wr_addr[1:0]`, `o_rf_wr_sel` | Control → Datapath | Chọn nguồn dữ liệu ngoài (`A/B/C`) hoặc kết quả ALU ghi vào tập thanh ghi `4x8` |
| **Điều khiển ALU** | `o_rf_rd_addr_a[1:0]`, `o_rf_rd_addr_b[1:0]`, `o_alu_op[2:0]`, `o_res_en` | Control → Datapath | Chọn 2 toán hạng đọc từ Register File, chọn phép toán ALU và chốt kết quả cuối |
| **Phản hồi trạng thái** | `o_alu_zero` (`i_alu_zero`), `o_flags[3:0]` | Datapath → Control | Phản hồi trạng thái phép tính (`Zero`, `Carry`, `Negative`, `Overflow`) về bộ điều khiển |
---

## III. Hướng dẫn Thực hành Chi tiết Từng Bài tập

```mermaid
%%{init: {"flowchart": {"minNodeWidth": 620} } }%%
flowchart TD
    subgraph Flow ["Tiến trình Thực hiện Lab 5"]
        E1["Ex1: alu_8b.v - Thiết kế khối số học logic 8-bit kèm bốn cờ trạng thái chuẩn"] --> E2["Ex2: register_file_4x8.v và accumulator_8b.v - Tập thanh ghi và khối tích lũy"]
        E2 --> E3["Ex3: datapath_fsmd.v và controller_fsmd.v - Phân tách lối dữ liệu và bộ FSM"]
        E3 --> E4["Ex4: fsmd_top.v và top_lab05.v - Tích hợp nhân dồn tích MAC nạp board DE25"]
        E4 --> E5["Ex5: tb_fsmd_selfcheck.v - Kiểm chứng tự động kịch bản tính toán khối FSMD"]
    end
```

---
### Bài 5.1 & 5.2. Thiết kế ALU 8-bit tích hợp 4 cờ trạng thái (Ex1 & Ex2)

#### 1. Yêu cầu thiết kế
Thiết kế module tổ hợp `alu_8b` nhận hai ngõ vào 8-bit `i_a`, `i_b` và mã thao tác 3-bit `i_op`. Module tính toán ngõ ra 8-bit `o_res` cùng 4 cờ đơn bit: `o_zero` (Z), `o_carry` (C), `o_negative` (N), `o_overflow` (V).

#### 2. Đoạn mã mẫu cốt lõi và Cơ chế tính Cờ trạng thái
```verilog
// Mở rộng phép cộng/trừ 9-bit để bắt chính xác cờ Carry/Borrow
wire [8:0] w_add_ext = {1'b0, i_a} + {1'b0, i_b};
wire [8:0] w_sub_ext = {1'b0, i_a} - {1'b0, i_b};

always @(*) begin
    case (i_op)
        OP_ADD: begin
            o_res      = w_add_ext[7:0];
            o_carry    = w_add_ext[8];
            // Tràn số có dấu bù 2: Cùng dấu ngõ vào nhưng ngược dấu ngõ ra
            o_overflow = (i_a[7] == i_b[7]) && (o_res[7] != i_a[7]);
        end
        OP_SUB: begin
            o_res      = w_sub_ext[7:0];
            o_carry    = w_sub_ext[8]; // Mượn bit
            o_overflow = (i_a[7] != i_b[7]) && (o_res[7] != i_a[7]);
        end
        OP_AND:  begin o_res = i_a & i_b; o_carry = 1'b0; o_overflow = 1'b0; end
        OP_OR:   begin o_res = i_a | i_b; o_carry = 1'b0; o_overflow = 1'b0; end
        OP_XOR:  begin o_res = i_a ^ i_b; o_carry = 1'b0; o_overflow = 1'b0; end
        OP_SHL:  begin o_res = {i_a[6:0], 1'b0}; o_carry = i_a[7]; o_overflow = (i_a[7] != i_a[6]); end
        OP_NOT:  begin o_res = ~i_a;      o_carry = 1'b0; o_overflow = 1'b0; end
        OP_PASS: begin o_res = i_b;       o_carry = 1'b0; o_overflow = 1'b0; end
        default: begin o_res = 8'h00;     o_carry = 1'b0; o_overflow = 1'b0; end
    endcase
end

// Các cờ trạng thái toàn cục
assign o_zero     = (o_res == 8'h00); // Bật khi kết quả bằng 0
assign o_negative = o_res[7];         // Bit dấu MSB
```

*Mã nguồn tham chiếu hoàn chỉnh:* `src/lab05/alu_8b.v`

---

### Bài 5.3. Thiết kế Tập thanh ghi và Đường dữ liệu Datapath (Ex3)

#### 1. Yêu cầu thiết kế
Xây dựng tập thanh ghi `register_file_4x8` chứa 4 thanh ghi 8-bit ($R_0, R_1, R_2, R_3$).
- Cổng ghi: Đồng bộ theo cạnh lên xung nhịp khi `i_wr_en = 1`.
- Hai cổng đọc: Bất đồng bộ, xuất dữ liệu ngay lập tức trên `o_rd_data_a` và `o_rd_data_b` khi địa chỉ thay đổi, giúp ALU có thể tính toán trong cùng một chu kỳ xung nhịp.

#### 2. Đoạn mã mẫu cốt lõi của Tập thanh ghi 2 cổng đọc song song
```verilog
reg [7:0] r_regs [0:3]; // 4 thanh ghi 8-bit

// 1. Cổng ghi đồng bộ theo cạnh xung nhịp
always @(posedge i_clk or negedge i_rst_n) begin
    if (!i_rst_n) begin
        r_regs[0] <= 8'h00; r_regs[1] <= 8'h00;
        r_regs[2] <= 8'h00; r_regs[3] <= 8'h00;
    end else if (i_wr_en) begin
        r_regs[i_wr_addr] <= i_wr_data;
    end
end

// 2. Hai cổng đọc bất đồng bộ độc lập (đọc song song 2 toán hạng cho ALU)
assign o_rd_data_a = r_regs[i_rd_addr_a];
assign o_rd_data_b = r_regs[i_rd_addr_b];
```

*Mã nguồn tham chiếu hoàn chỉnh:* `src/lab05/register_file_4x8.v` & `src/lab05/datapath_fsmd.v`

---

### Bài 5.4. Thiết kế Bộ tích lũy Accumulator 8-bit (Ex4)

#### 1. Yêu cầu thiết kế
Thiết kế module `accumulator_8b` phục vụ các thuật toán tính tổng dồn hoặc xử lý tín hiệu tuần tự. Module hỗ trợ 4 chế độ với độ ưu tiên điều khiển:
1. `i_clr = 1`: Xóa thanh ghi tích lũy về `8'h00` (Ưu tiên cao nhất).
2. `i_load = 1`: Nạp trực tiếp dữ liệu `i_data` vào thanh ghi tích lũy.
3. `i_en = 1`: Cho phép cộng dồn (`i_sub = 0`) hoặc trừ dồn (`i_sub = 1`) giá trị `i_data`.
4. Không tích cực tín hiệu nào: Giữ nguyên giá trị tích lũy.

#### 2. Đoạn mã mẫu cốt lõi của Bộ tích lũy
```verilog
always @(posedge i_clk or negedge i_rst_n) begin
    if (!i_rst_n) begin
        o_acc <= 8'h00; o_overflow <= 1'b0;
    end else if (i_clr) begin
        o_acc <= 8'h00; o_overflow <= 1'b0; // Ưu tiên 1: Xóa về 0
    end else if (i_load) begin
        o_acc <= i_data; o_overflow <= 1'b0; // Ưu tiên 2: Nạp trực tiếp
    end else if (i_en) begin
        // Ưu tiên 3: Cộng dồn hoặc trừ dồn
        if (!i_sub) begin
            o_acc      <= w_sum_ext[7:0];
            o_overflow <= (o_acc[7] == i_data[7]) && (w_sum_ext[7] != o_acc[7]);
        end else begin
            o_acc      <= w_diff_ext[7:0];
            o_overflow <= (o_acc[7] != i_data[7]) && (w_diff_ext[7] != o_acc[7]);
        end
    end
end
```

*Mã nguồn tham chiếu hoàn chỉnh:* `src/lab05/accumulator_8b.v`

---

### Bài 5.5. Xây dựng FSMD hoàn chỉnh và Triển khai trên kit FPGA DE25 (Ex5 — Trọng tâm)

#### 1. Yêu cầu thiết kế
Tích hợp `controller_fsmd` và `datapath_fsmd` thành hệ thống hoàn chỉnh `fsmd_top` giải quyết bài toán:

$$
R = (A \times 2) + B - C
$$

Hệ thống tuân thủ giao thức bắt tay chuẩn công nghiệp:
- Khi ở trạng thái nghỉ `S_IDLE`, tín hiệu `o_busy = 0`, `o_done = 0`.
- Khi nhận được xung `i_start`, FSMD kéo `o_busy = 1` và tự động thực hiện chuỗi 6 bước tính toán qua các trạng thái.
- Khi hoàn tất phép trừ cuối cùng, kết quả được chốt vào thanh ghi ngõ ra, cờ `o_done = 1` được phát lên báo cho hệ thống bên ngoài.

#### 2. Mã nguồn Tầng đỉnh Phần cứng (`top_lab05.v`)
Module này kết nối hoàn chỉnh với phần cứng của kit DE25-Standard:
- `CLOCK_50`: Xung nhịp hệ thống 50 MHz.
- `KEY[0]`: Reset hệ thống (Active-Low).
- `KEY[1]`: Nút bấm phát xung bắt đầu `i_start` (qua module `btn_conditioner` của Lab 3).
- `SW[7:0]`: Nhập giá trị toán hạng $A$. Các toán hạng $B$ và $C$ được gán mặc định trong ví dụ: $B = 25, C = 10 \rightarrow R = 2 \times A + 15$.
- `SW[9:8]`: Chọn nội dung quan sát trên dàn đèn LED đỏ `LEDR[7:0]`:
  - `2'b00`: Giá trị kết quả tính $R$.
  - `2'b01`: Bộ 4 cờ {Zero, Carry, Negative, Overflow}.
  - `2'b10`: Giá trị toán hạng $A$ đang nhập từ switch.
  - `2'b11`: Mã trạng thái FSM hiện tại.
- `LEDR[8]`: Đèn báo trạng thái bận `o_busy`.
- `LEDR[9]`: Đèn báo hoàn thành tính toán `o_done`.

---

## IV. Tự động hóa kiểm chứng bằng ModelSim (Verification)

Mã nguồn kiểm thử tự động Self-Checking được đóng gói tại `PRACTICE/src/lab05/`. Người học thực hiện biên dịch và mô phỏng tự động bằng tập lệnh:

```powershell
cd "01 - Projects\chinh-sua-giao-trinh-verilog\PRACTICE\src\lab05"
vsim -c -do run_lab05.do
```

### Kết quả kiểm thử tự động ghi nhận
1. **Kiểm tra cú pháp linting (`-vlog01compat -lint`):** Đạt chuẩn `Errors: 0, Warnings: 0` trên toàn bộ 9 tệp RTL và Testbench.
2. **Kiểm thử ALU & Cờ trạng thái (`tb_alu_flags_selfcheck`):**
   - Đạt độ chính xác 100% trên các phép toán số học và logic.
   - Bắt chính xác hiện tượng tràn số có dấu $120 + 20 = 140$ ($V=1, N=1$), cờ nhớ không dấu $200 + 100 = 300$ ($C=1$), cờ Zero $45 - 45 = 0$ ($Z=1$).
   - Kết luận: `ALL PASS`.
3. **Kiểm thử Hệ thống FSMD & Bộ tích lũy (`tb_fsmd_selfcheck`):**
   - Kiểm thử chuỗi tính toán FSMD:
     - Ca 1: $A=15, B=20, C=10 \rightarrow R = (15 \times 2) + 20 - 10 = 40$ (Đạt).
     - Ca 2: $A=50, B=30, C=25 \rightarrow R = (50 \times 2) + 30 - 25 = 105$ (Đạt).
     - Ca 3: $A=10, B=5, C=25 \rightarrow R = (10 \times 2) + 5 - 25 = 0 \rightarrow Z = 1$ (Đạt).
     - Ca 4: $A=2, B=8, C=5 \rightarrow R = (2 \times 2) + 8 - 5 = 7$ (Đạt).
   - Kiểm thử bộ tích lũy Accumulator: Chuỗi Clear → Load $50 \rightarrow$ Add $25 (=75) \rightarrow$ Sub $35 (=40)$ hoàn toàn chính xác.
   - Kết luận: `ALL PASS`.

---

## V. Báo cáo sau giờ thực hành (Post-Lab)

Người học hoàn thiện báo cáo phân tích theo các đề mục bắt buộc:
1. **Phân tích tài nguyên Datapath và Controller:**
   - Thống kê chi tiết tài nguyên ALM, Registers sử dụng riêng biệt cho Datapath so với Controller trên Quartus Prime Pro.
   - Giải thích lý do tại sao kiến trúc FSMD giúp tiết kiệm tài nguyên logic vượt trội so với việc tính toán thuần túy bằng một khối tổ hợp khổng lồ.
2. **Phân tích định thời và chu kỳ xung nhịp (Clock Cycles Analysis):**
   - Lập bảng tính toán chi tiết: Mất bao nhiêu chu kỳ xung nhịp từ khi `i_start = 1` đến khi `o_done = 1`?
   - Tính toán thông lượng (Throughput) tối đa của hệ thống khi chạy ở tần số xung nhịp 50 MHz.
3. **Quan sát dạng sóng thực nghiệm:**
   - Chụp dạng sóng mô phỏng của các thanh ghi $R_0, R_1, R_2, R_3$ qua từng chu kỳ trạng thái từ `S_LOAD_A` đến `S_DONE`.
   - Chứng minh sự phối hợp nhịp nhàng giữa tín hiệu điều khiển và sự biến đổi dữ liệu trên bus nội bộ.

---

## VI. Tiêu chí đánh giá kết quả (Rubric 5 mức)

| Tiêu chí | Trọng số | Mức Đạt (100%) | Mức Khá (80%) | Cần cải thiện (<60%) |
| :--- | :---: | :--- | :--- | :--- |
| **1. Chuẩn bị Pre-Lab** | 20% | Phân tích rõ ràng sơ đồ Datapath, lập bảng tín hiệu điều khiển và vẽ đồ thị chuyển trạng thái FSM đầy đủ. | Lập bảng điều khiển đúng nhưng thiếu phân tích các cờ trạng thái. | Không chuẩn bị trước bảng tín hiệu điều khiển. |
| **2. Thiết kế RTL ALU & Datapath** | 25% | Mã nguồn ALU tính đúng 4 cờ Z, C, N, V; tập thanh ghi 2 cổng đọc chuẩn xác; không phát sinh Latch; linting 0 cảnh báo. | ALU đúng nhưng cờ Overflow tính chưa chuẩn cho số bù 2. | Thiết kế tạo Latch ngoài ý muốn hoặc cờ trạng thái sai. |
| **3. Thiết kế FSMD Controller** | 20% | Controller tuân thủ chuẩn 3-Always, quản lý mượt mà giao thức bắt tay Start/Done, điều phối chính xác chuỗi tính. | Chuỗi tính đúng nhưng tín hiệu `o_done` chưa được đồng bộ sạch sẽ. | FSM bị kẹt trạng thái hoặc tín hiệu điều khiển bị trôi pha. |
| **4. Mô phỏng Self-Checking** | 20% | Bộ testbench tự động bao quát đủ các ca kiểm thử thường, tràn số và cờ Zero; mô phỏng báo ALL PASS tự động. | Mô phỏng đúng nhưng kiểm tra kết quả bằng mắt, chưa tự động bắt lỗi. | Mô phỏng xuất hiện lỗi không mong muốn hoặc chưa test đủ các cờ. |
| **5. Triển khai FPGA & Báo cáo** | 15% | Nạp kit DE25-Standard thành công; LEDR hiển thị linh hoạt kết quả, cờ và trạng thái; báo cáo phân tích chu kỳ sâu sắc. | Nạp kit chạy đúng nhưng báo cáo phân tích tài nguyên còn sơ sài. | Không nạp được lên kit hoặc báo cáo sao chép lý thuyết. |

---

## VII. Phụ lục: Khung Giao tiếp Module Khởi tạo (Starter Templates)

> [!NOTE]
> **Quy định Sử dụng Khung Giao tiếp (Starter Skeleton):**
> Phụ lục này chỉ cung cấp **khai báo tên module, tham số (`parameter`) và danh sách cổng giao tiếp (`input`/`output`)** nhằm giúp người học đồng bộ chuẩn tên tín hiệu với Dự án mẫu (*Golden Project Template*) trên kit DE25-Standard và kịch bản kiểm chứng của giảng viên.
> Người học tự xây dựng toàn bộ logic Datapath, Control Path (FSM) và Testbench dựa trên bản phân tích Pre-lab.

### 1. Khung Module `accumulator_8b` (`accumulator_8b.v`)

```verilog
`timescale 1ns/1ps
`default_nettype none

module accumulator_8b (
    input  wire       i_clk,
    input  wire       i_rst_n,
    input  wire       i_clr,       // Xoa tich luy ve 0
    input  wire       i_load,      // Nap gia tri truc tiep tu i_data
    input  wire       i_en,        // Cho phep tich luy (Cong/Tru)
    input  wire       i_sub,       // 0: Cong them i_data, 1: Tru bot i_data
    input  wire [7:0] i_data,      // Du lieu toan hang
    output reg  [7:0] o_acc,       // Gia tri thanh ghi tich luy
    output wire       o_zero,      // Co bao gia tri tich luy bang 0
    output reg        o_overflow   // Co bao tran so co dau bu 2
);

    // Người học hoàn thiện khối Datapath / Control Path tại đây

endmodule

`default_nettype wire
```

### 2. Khung Module `alu_8b` (`alu_8b.v`)

```verilog
`timescale 1ns/1ps
`default_nettype none

module alu_8b (
    input  wire [7:0] i_a,
    input  wire [7:0] i_b,
    input  wire [2:0] i_op,
    output reg  [7:0] o_res,
    output wire       o_zero,
    output reg        o_carry,
    output wire       o_negative,
    output reg        o_overflow
);

    // Người học hoàn thiện khối Datapath / Control Path tại đây

endmodule

`default_nettype wire
```

### 3. Khung Module `controller_fsmd` (`controller_fsmd.v`)

```verilog
`timescale 1ns/1ps
`default_nettype none

module controller_fsmd (
    input  wire       i_clk,
    input  wire       i_rst_n,
    input  wire       i_start,
    input  wire       i_alu_zero,
    // Tin hieu dieu khien phat sang Datapath
    output reg        o_rf_wr_en,
    output reg  [1:0] o_rf_wr_addr,
    output reg        o_rf_wr_sel,
    output reg  [1:0] o_rf_rd_addr_a,
    output reg  [1:0] o_rf_rd_addr_b,
    output reg  [2:0] o_alu_op,
    output reg        o_res_en,
    output reg  [1:0] o_in_sel,        // 0: chon A, 1: chon B, 2: chon C
    // Tin hieu trang thai he thong
    output reg        o_busy,
    output reg        o_done,
    output wire [2:0] o_state
);

    // Người học hoàn thiện khối Datapath / Control Path tại đây

endmodule

`default_nettype wire
```

### 4. Khung Module `datapath_fsmd` (`datapath_fsmd.v`)

```verilog
`timescale 1ns/1ps
`default_nettype none

module datapath_fsmd (
    input  wire       i_clk,
    input  wire       i_rst_n,
    // Tin hieu dieu khien tu Controller
    input  wire       i_rf_wr_en,
    input  wire [1:0] i_rf_wr_addr,
    input  wire       i_rf_wr_sel,     // 0: tu i_in_data, 1: tu ALU
    input  wire [1:0] i_rf_rd_addr_a,
    input  wire [1:0] i_rf_rd_addr_b,
    input  wire [2:0] i_alu_op,
    input  wire       i_res_en,        // Cho phep chot ket qua cuoi cung
    // Du lieu ngo vao va ngo ra
    input  wire [7:0] i_in_data,
    output reg  [7:0] o_res,
    output reg  [3:0] o_flags,         // {Zero, Carry, Negative, Overflow}
    output wire       o_alu_zero       // Phan hoi co Zero to hop ve Controller
);

    // Người học hoàn thiện khối Datapath / Control Path tại đây

endmodule

`default_nettype wire
```

### 5. Khung Module `fsmd_top` (`fsmd_top.v`)

```verilog
`timescale 1ns/1ps
`default_nettype none

module fsmd_top (
    input  wire       i_clk,
    input  wire       i_rst_n,
    input  wire       i_start,
    input  wire [7:0] i_a,
    input  wire [7:0] i_b,
    input  wire [7:0] i_c,
    output wire [7:0] o_res,
    output wire [3:0] o_flags,     // {Zero, Carry, Negative, Overflow}
    output wire       o_busy,
    output wire       o_done,
    output wire [2:0] o_state
);

    // Người học hoàn thiện khối Datapath / Control Path tại đây

endmodule

`default_nettype wire
```

### 6. Khung Module `register_file_4x8` (`register_file_4x8.v`)

```verilog
`timescale 1ns/1ps
`default_nettype none

module register_file_4x8 (
    input  wire       i_clk,
    input  wire       i_rst_n,
    input  wire       i_wr_en,
    input  wire [1:0] i_wr_addr,
    input  wire [7:0] i_wr_data,
    input  wire [1:0] i_rd_addr_a,
    output wire [7:0] o_rd_data_a,
    input  wire [1:0] i_rd_addr_b,
    output wire [7:0] o_rd_data_b
);

    // Người học hoàn thiện khối Datapath / Control Path tại đây

endmodule

`default_nettype wire
```

### 7. Khung Module `top_lab05` (`top_lab05.v`)

```verilog
`timescale 1ns/1ps
`default_nettype none

module top_lab05 (
    input  wire       CLOCK_50,
    input  wire [3:0] KEY,
    input  wire [9:0] SW,
    output wire [9:0] LEDR
);

    // Người học hoàn thiện khối Datapath / Control Path tại đây

endmodule

`default_nettype wire
```

### Danh mục Tệp Kiểm chứng Cần Hoàn thiện

| STT | Tệp Testbench | Yêu cầu Kiểm chứng Tối thiểu |
| :---: | :--- | :--- |
| 1 | `tb_alu_flags_selfcheck.v` | Biên dịch `vlog -vlog01compat -lint` đạt `0 Errors, 0 Warnings`; tự động kiểm tra các ca biên và báo `ALL PASS`. |
| 2 | `tb_fsmd_selfcheck.v` | Biên dịch `vlog -vlog01compat -lint` đạt `0 Errors, 0 Warnings`; tự động kiểm tra các ca biên và báo `ALL PASS`. |
