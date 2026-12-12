# Lab 4: Finite State Machine – FSM (Máy trạng thái hữu hạn)

> **Mục tiêu học tập:**
> 1. Phân tích bài toán điều khiển logic từ đặc tả chức năng thành sơ đồ trạng thái (State Diagram) và bảng chuyển trạng thái (State Transition Table).
> 2. Thành thạo phong cách mô tả phần cứng chuẩn công nghiệp 3 khối `always` (3-Always Style) cho cả hai mô hình FSM Moore và FSM Mealy.
> 3. Hiểu rõ sự khác biệt về định thời (Timing) và rủi ro xung nhiễu tổ hợp (Glitch) giữa Moore và Mealy; áp dụng kỹ thuật ngõ ra có thanh ghi chốt (Registered Output).
> 4. Thiết kế bộ phát hiện chuỗi bit nhị phân `1011` cho phép gối đầu (Overlapping Sequence Detector), tích hợp lớp giao tiếp chống dội phím từ Lab 3 để nạp kiểm chứng trực tiếp trên kit FPGA DE25-Standard.
> 5. So sánh các kỹ thuật mã hóa trạng thái (Binary vs One-Hot) và hiện thực cơ chế tự phục hồi an toàn (Safe State Recovery) khi hệ thống gặp lỗi nhảy bit bất thường.

---

## I. Ma trận IP kế thừa và phát triển

| Tên IP Core | Xuất xứ / Tệp nguồn | Chức năng trong Lab 4 | Tái sử dụng ở các Lab sau |
| :--- | :--- | :--- | :--- |
| `board_io` | Kế thừa từ Lab 1 (`src/lab01/board_io.v`) | Xử lý cực tính nút nhấn `KEY` (Active-Low → Active-High) | Mọi bài Lab trên FPGA |
| `btn_conditioner` | Kế thừa từ Lab 3 (`src/lab03/btn_conditioner.v`) | Đồng bộ 2-FF, khử dội và tạo xung đơn 1 chu kỳ clock từ `KEY[1]` | Điều khiển nhịp FSM thủ công |
| `fsm_moore_3st` | Mới — Ex1 (`src/lab04/fsm_moore_3st.v`) | FSM Moore 3 trạng thái chuẩn 3-Always với Registered Output | Nền tảng điều khiển logic |
| `fsm_mealy_3st` | Mới — Ex2 (`src/lab04/fsm_mealy_3st.v`) | FSM Mealy 3 trạng thái phản ứng trực tiếp ngõ vào | So sánh đặc tính động |
| `seq_detector_1011` | Mới — Ex3 (`src/lab04/seq_detector_1011.v`) | Bộ phát hiện chuỗi `1011` hỗ trợ gối đầu (Overlapping) | Nhận dạng gói tin nối tiếp |
| `traffic_light_controller` | Mới — Ex4 (`src/lab04/traffic_light_controller.v`) | Máy trạng thái điều khiển đèn ngã tư tích hợp bộ đếm định thời | FSM kết hợp Datapath Timer |
| `safe_fsm_onehot` | Mới — Ex5 (`src/lab04/safe_fsm_onehot.v`) | FSM mã hóa One-Hot tích hợp nhánh khôi phục trạng thái lạ | FSM an toàn độ tin cậy cao |
| `top_lab04` | Tầng đỉnh (`src/lab04/top_lab04.v`) | Kết nối bộ phát hiện chuỗi với phím bấm, thanh ghi dịch và LEDR | Thực nghiệm kiểm chứng FPGA |

---

## II. Chuẩn bị trước giờ thực hành (Pre-Lab)

Trước khi vào phòng thí nghiệm, người học cần hoàn thành các nội dung chuẩn bị lý thuyết sau vào sổ tay thực hành:

### 1. Phân biệt mô hình FSM Moore và FSM Mealy
- **FSM Moore:** Ngõ ra chỉ phụ thuộc duy nhất vào trạng thái hiện tại của hệ thống.

$$
\text{Output}(t) = \lambda(\text{State}(t))
$$

  - *Ưu điểm:* Ổn định, không truyền lan trực tiếp xung nhiễu tổ hợp (Glitch) từ ngõ vào sang ngõ ra. Tần số hoạt động cực đại $f_{\max}$ cao hơn khi ngõ ra được chốt qua thanh ghi (Registered Output).
  - *Nhược điểm:* Phản ứng chậm hơn 1 chu kỳ xung nhịp so với sự biến đổi của tín hiệu vào.
- **FSM Mealy:** Ngõ ra phụ thuộc đồng thời vào trạng thái hiện tại và tín hiệu ngõ vào tức thời.

$$
\text{Output}(t) = \lambda(\text{State}(t), \text{Input}(t))
$$

  - *Ưu điểm:* Phản ứng ngay lập tức trong cùng chu kỳ xung nhịp khi ngõ vào thay đổi; thường tiết kiệm trạng thái hơn Moore trong một số bài toán cụ thể.
  - *Nhược điểm:* Đường truyền tổ hợp từ ngõ vào có thể truyền thẳng xung nhiễu (Glitch) sang ngõ ra, làm giảm biên độ thời gian an toàn của các mạch nối sau.

### 2. Chuẩn mực phong cách 3 khối `always` (3-Always Style)
Trong thiết kế RTL chuyên nghiệp, việc gộp chung logic tính trạng thái tiếp theo và thanh ghi trạng thái vào một khối `always` đơn lẻ rất dễ gây nhầm lẫn và khó tối ưu thời gian. Cấu trúc 3 khối tách bạch rõ ràng chức năng:
1. **Khối 1 (State Register - Tuần tự):** Dùng `always @(posedge i_clk or negedge i_rst_n)` và phép gán non-blocking (`<=`) để cập nhật trạng thái kế tiếp `w_state_next` vào thanh ghi trạng thái `r_state_curr`.
2. **Khối 2 (Next State Logic - Tổ hợp):** Dùng `always @(*)` và phép gán blocking (`=`) kèm lệnh `case (r_state_curr)` để tính toán `w_state_next` từ `r_state_curr` và các tín hiệu vào. Luôn có giá trị mặc định ở đầu khối để triệt tiêu chốt ngoài ý muốn (Latch).
3. **Khối 3 (Output Logic - Registered):** Dùng tính toán ngõ ra ứng với trạng thái tiếp theo và chốt vào Flip-Flop tại cạnh xung nhịp, loại bỏ hoàn toàn các xung đột tổ hợp trên đường ra.

### 3. Sơ đồ trạng thái bộ phát hiện chuỗi `1011` (Overlapping)
Khái niệm **gối đầu (Overlapping)** có nghĩa là khi chuỗi `1011` xuất hiện, bit `1` cuối cùng của chuỗi thứ nhất có thể được tái sử dụng làm bit `1` đầu tiên của chuỗi tiếp theo. 
Ví dụ với dòng bit: `1 -> 0 -> 1 -> 1 -> 0 -> 1 -> 1`, hệ thống sẽ kích hoạt cờ phát hiện 2 lần:
- Lần 1: Sau khi nhận đủ 4 bit đầu tiên `1011`.
- Lần 2: Sau khi nhận thêm 3 bit `011` tiếp theo.

Bảng mã hóa trạng thái khuyến nghị cho FSM Moore 5 trạng thái:
- `S_IDLE` (`3'b000`): Chưa có bit nào khớp hoặc vừa reset.
- `S_1` (`3'b001`): Đã nhận được bit `1`.
- `S_10` (`3'b010`): Đã nhận được chuỗi `10`.
- `S_101` (`3'b011`): Đã nhận được chuỗi `101`.
- `S_MATCH` (`3'b100`): Đã nhận đủ `1011`. Ngõ ra `o_match = 1`. Từ đây nếu gặp bit `0`, FSM quay về `S_10` (vì 2 bit cuối vừa là `10`); nếu gặp bit `1`, FSM quay về `S_1`.


### Kiến trúc Hệ thống: Sơ đồ Chân Top I/O, Datapath – Control Path và Giản đồ FSM

#### 1. Sơ đồ Khối Chân Top I/O và Phân rã Datapath – Control Path (`top_lab04`)

```mermaid
%%{init: {"flowchart": {"minNodeWidth": 230}} }%%
flowchart LR
    subgraph IN_DE25 ["Chân Ngõ vào Kit DE25-Standard"]
        P_CLK["CLOCK_50 - Xung nhịp 50 MHz"]
        P_KEY["KEY[0]: Reset_N - KEY[1]: Nhập 1 bit (Active-Low)"]
        P_SW["SW[0] - Giá trị bit nối tiếp i_bit (0 hoặc 1)"]
    end

    subgraph TOP_L4 ["Module top_lab04 (Bộ phát hiện chuỗi 1011)"]
        BIO["Tầng bọc board_io - Chuẩn hóa cực tính"]
        COND["btn_conditioner - Xung bước i_en 1 chu kỳ"]
        subgraph CP_L4 ["Control Path (FSM 3 khối always)"]
            FSM["seq_detector_1011 - 5 trạng thái gối đầu"]
        end
        subgraph DP_L4 ["Datapath Phụ trợ Hiển thị"]
            SREG["Thanh ghi dịch lịch sử 4-bit r_history"]
        end
        COND -->|w_step_pulse| FSM
        COND -->|w_step_pulse| SREG
    end

    subgraph OUT_DE25 ["Chân Ngõ ra Kit DE25-Standard"]
        P_LED1["LEDR[2:0]: Mã trạng thái - LEDR[3]: Bit SW[0]"]
        P_LED2["LEDR[7:4]: 4 bit gần nhất - LEDR[9]: Cờ khớp o_match"]
    end

    P_CLK --> COND
    P_CLK --> FSM
    P_KEY --> BIO
    P_SW --> BIO
    BIO -->|w_key[1]| COND
    BIO -->|w_sw[0]| FSM
    BIO -->|w_sw[0]| SREG
    FSM -->|o_state, o_match| BIO
    SREG -->|r_history[3:0]| BIO
    BIO --> P_LED1
    BIO --> P_LED2
```

#### 2. Phân tích Giản đồ Trạng thái FSM (`seq_detector_1011` — Overlapping)

```mermaid
stateDiagram-v2
    [*] --> S_IDLE
    S_IDLE --> S_1 : i_en và i_bit == 1
    S_IDLE --> S_IDLE : i_en và i_bit == 0
    S_1 --> S_10 : i_en và i_bit == 0
    S_1 --> S_1 : i_en và i_bit == 1
    S_10 --> S_101 : i_en và i_bit == 1
    S_10 --> S_IDLE : i_en và i_bit == 0
    S_101 --> S_MATCH : i_en và i_bit == 1
    S_101 --> S_10 : i_en và i_bit == 0
    S_MATCH --> S_1 : i_en và i_bit == 1 (Gối đầu)
    S_MATCH --> S_10 : i_en và i_bit == 0 (Gối đầu)
```

| Trạng thái FSM | Mã hóa (`o_state`) | Ngõ ra `o_match` | Ý nghĩa chuỗi hậu tố đã khớp |
| :--- | :---: | :---: | :--- |
| `S_IDLE` | `3'd0` | `0` | Chưa có bit khớp hoặc vừa gặp chuỗi `00` |
| `S_1` | `3'd1` | `0` | Đã khớp tiền tố `"1"` |
| `S_10` | `3'd2` | `0` | Đã khớp tiền tố `"10"` |
| `S_101` | `3'd3` | `0` | Đã khớp tiền tố `"101"` |
| `S_MATCH` | `3'd4` | `1` | Đã phát hiện trọn chuỗi `"1011"` (hỗ trợ gối đầu) |
---

## III. Hướng dẫn Thực hành Chi tiết Từng Bài tập

```mermaid
%%{init: {"flowchart": {"minNodeWidth": 620} } }%%
flowchart TD
    subgraph Flow ["Tiến trình Thực hiện Lab 4"]
        E1["Ex1: fsm_moore_3st.v - Thiết kế máy trạng thái Moore bằng ba khối always số"] --> E2["Ex2: fsm_mealy_3st.v - Máy trạng thái Mealy và khảo sát hiện tượng xung nhọn"]
        E2 --> E3["Ex3: seq_detector_1011.v và top_lab04.v - Nhận diện chuỗi 1011 trên board DE25"]
        E3 --> E4["Ex4: traffic_light_controller.v - Bộ điều khiển đèn giao thông ngã tư 4 pha"]
        E4 --> E5["Ex5: safe_fsm_onehot.v - Thiết kế FSM an toàn mã hóa One-Hot tự phục hồi lại"]
    end
```

---
### Bài 4.1. Thiết kế FSM Moore 3 trạng thái với Registered Output (Ex1)

#### 1. Yêu cầu thiết kế
Thiết kế module `fsm_moore_3st` điều khiển độ sáng của dàn đèn báo qua 3 trạng thái quay vòng tuần hoàn mỗi khi nhận được tín hiệu kích hoạt `i_step`:
- `S_OFF` (`2'b00`): Tắt hết (`o_led = 3'b000`).
- `S_DIM` (`2'b01`): Bật 1 đèn (`o_led = 3'b001`).
- `S_BRIGHT` (`2'b10`): Bật cả 3 đèn (`o_led = 3'b111`).
Áp dụng phong cách 3 khối `always` chuẩn công nghiệp và kỹ thuật chốt ngõ ra qua Flip-Flop (Registered Output).

#### 2. Đoạn mã mẫu cốt lõi và Phân tích cơ chế 3-Always
```verilog
// Khối 1: Thanh ghi trạng thái tuần tự đồng bộ (State Register)
always @(posedge i_clk or negedge i_rst_n) begin
    if (!i_rst_n) r_state_curr <= S_OFF;
    else          r_state_curr <= w_state_next;
end

// Khối 2: Logic chuyển trạng thái tổ hợp (Next State Logic)
always @(*) begin
    w_state_next = r_state_curr; // Mặc định giữ nguyên trạng thái
    case (r_state_curr)
        S_OFF:    if (i_step) w_state_next = S_DIM;
        S_DIM:    if (i_step) w_state_next = S_BRIGHT;
        S_BRIGHT: if (i_step) w_state_next = S_OFF;
        default:  w_state_next = S_OFF;
    endcase
end

// Khối 3: Logic ngõ ra đăng ký qua Flip-Flop (Registered Output)
always @(*) begin
    case (w_state_next)
        S_OFF:    w_led_next = 3'b000;
        S_DIM:    w_led_next = 3'b001;
        S_BRIGHT: w_led_next = 3'b111;
        default:  w_led_next = 3'b000;
    endcase
end

always @(posedge i_clk or negedge i_rst_n) begin
    if (!i_rst_n) o_led <= 3'b000;
    else          o_led <= w_led_next; // Chốt qua FF để triệt tiêu hoàn toàn xung nhiễu Glitch
end
```

> [!NOTE]
> **Tại sao cần Registered Output trong thiết kế FSM?**
> Trong mạch Moore thông thường, ngõ ra phụ thuộc vào trạng thái hiện tại thông qua một khối logic tổ hợp giải mã. Khi các Flip-Flop trạng thái chuyển mạch với trễ lan truyền hơi khác nhau, ngõ ra giải mã có thể xuất hiện các xung nhọn quá độ cực ngắn (**Glitches**). Việc chốt ngõ ra qua một tầng Flip-Flop đồng bộ (Registered Output) bằng cách giải mã từ `w_state_next` giúp triệt tiêu 100% hiện tượng này, đảm bảo tín hiệu sạch tuyệt đối khi lái tải ngoại vi.

*Mã nguồn tham chiếu hoàn chỉnh:* `src/lab04/fsm_moore_3st.v`

---

### Bài 4.2. Thiết kế FSM Mealy tương đương và đối chiếu thời gian (Ex2)

#### 1. Yêu cầu thiết kế
Thiết kế module `fsm_mealy_3st` có chức năng điều khiển tương tự, nhưng ngõ ra `o_led` được tính trực tiếp từ sự kết hợp của trạng thái hiện tại và tín hiệu vào `i_step`. Lập testbench đối chiếu sự lệch pha định thời giữa hai mô hình khi `i_step` được kích hoạt ở giữa chu kỳ xung nhịp.

#### 2. Đoạn mã mẫu cốt lõi của Ngõ ra Mealy
```verilog
// Logic ngõ ra Mealy: Tổ hợp trực tiếp từ trạng thái hiện tại VÀ ngõ vào i_step
always @(*) begin
    case (r_state_curr)
        S_OFF:    o_led = (i_step) ? 3'b001 : 3'b000;
        S_DIM:    o_led = (i_step) ? 3'b111 : 3'b001;
        S_BRIGHT: o_led = (i_step) ? 3'b000 : 3'b111;
        default:  o_led = 3'b000;
    endcase
end
```

#### 3. Kết quả đối chiếu mô phỏng (`tb_fsm_moore_mealy.v`)
Khi tín hiệu `i_step` được đưa lên mức 1 tại thời điểm giữa chu kỳ xung nhịp:
- Ngõ ra `o_led` của Mealy lập tức chuyển từ `000` sang `001` ngay trước cạnh xung clock kế tiếp (phản ứng tức thời).
- Ngõ ra `o_led` của Moore vẫn giữ nguyên mức `000` cho đến đúng cạnh dương xung clock tiếp theo mới cập nhật sang `001`.
- **Kết luận:** Mealy phản ứng sớm hơn 1 chu kỳ, nhưng bất kỳ nhiễu nào trên dây `i_step` đều làm nhấp nháy đèn ngõ ra (Glitch). Mạch Moore với ngõ ra có thanh ghi đảm bảo tín hiệu sạch hoàn hảo.

*Mã nguồn tham chiếu hoàn chỉnh:* `src/lab04/fsm_mealy_3st.v` & `src/lab04/tb_fsm_moore_mealy.v`

---

### Bài 4.3. Bộ phát hiện chuỗi nhị phân 1011 có gối đầu và nạp kit DE25 (Ex3 — Trọng tâm)

#### 1. Yêu cầu thiết kế
Xây dựng module `seq_detector_1011` kiểm tra dòng dữ liệu nhị phân nối tiếp `i_bit` được xác thực bởi xung `i_valid`. Khi 4 bit liên tiếp gần nhất khớp chính xác chuỗi `1011`, phát tín hiệu `o_match = 1` trong đúng 1 chu kỳ. Cho phép gối đầu chuỗi (Overlapping, ví dụ chuỗi `1011011` phải phát hiện 2 lần).

Tích hợp vào module tầng đỉnh `top_lab04` trên kit DE25-Standard:
- `KEY[0]`: Reset hệ thống (Active-Low).
- `KEY[1]`: Nút bấm nạp từng bit dữ liệu (được lọc qua `btn_conditioner` của Lab 3).
- `SW[0]`: Giá trị bit cần nạp (0 hoặc 1).
- `LEDR[2:0]`: Mã trạng thái hiện tại của FSM.
- `LEDR[7:4]`: Thanh ghi dịch 4 bit hiển thị trực quan 4 bit gần nhất đã nạp.
- `LEDR[9]`: Đèn báo khớp chuỗi (`o_match`).

#### 2. Đoạn mã mẫu cốt lõi và Cơ chế Gối đầu (Overlapping)
```verilog
// Bảng chuyển trạng thái với tính chất gối đầu tại S_MATCH
always @(*) begin
    w_state_next = r_state_curr;
    if (i_valid) begin
        case (r_state_curr)
            S_IDLE:  w_state_next = (i_bit) ? S_1   : S_IDLE;
            S_1:     w_state_next = (i_bit) ? S_1   : S_10;
            S_10:    w_state_next = (i_bit) ? S_101 : S_IDLE;
            S_101:   w_state_next = (i_bit) ? S_MATCH : S_10;
            S_MATCH: begin
                // TÍNH CHẤT GỐI ĐẦU: Chuỗi vừa nhận là ...1011
                // Nếu bit kế tiếp là 1 -> kết thúc bằng ...11 -> chỉ giữ lại tiền tố '1' -> về S_1
                // Nếu bit kế tiếp là 0 -> kết thúc bằng ...10 -> giữ lại tiền tố '10' -> về S_10
                w_state_next = (i_bit) ? S_1 : S_10;
            end
            default: w_state_next = S_IDLE;
        endcase
    end
end
```

*Mã nguồn tham chiếu hoàn chỉnh:* `src/lab04/seq_detector_1011.v` & `src/lab04/top_lab04.v`

---

### Bài 4.4. Bộ điều khiển đèn giao thông tích hợp bộ đếm định thời (Ex4)

#### 1. Yêu cầu thiết kế
Thiết kế module `traffic_light_controller` điều khiển giao thông ngã tư giữa đường chính (Main Street - M) và đường phụ (Side Street - S). Mỗi hướng gồm 3 đèn: Đỏ (Red - R), Vàng (Yellow - Y), Xanh (Green - G).
FSM phối hợp với một bộ đếm định thời nội bộ để duy trì các khoảng thời gian tiêu chuẩn:
- Pha 1 (`S_M_GREEN`): Đường chính Xanh, đường phụ Đỏ (kéo dài 30 giây).
- Pha 2 (`S_M_YELLOW`): Đường chính Vàng, đường phụ Đỏ (kéo dài 5 giây).
- Pha 3 (`S_S_GREEN`): Đường chính Đỏ, đường phụ Xanh (kéo dài 20 giây).
- Pha 4 (`S_S_YELLOW`): Đường chính Đỏ, đường phụ Vàng (kéo dài 5 giây).

#### 2. Cấu trúc phối hợp FSM và Datapath Timer
FSM điều khiển bộ đếm qua tín hiệu xóa nhịp `w_timer_rst` và theo dõi tín hiệu cờ `w_timer_done` từ bộ đếm để quyết định chuyển pha:
```verilog
case (r_state_curr)
    S_M_GREEN: begin
        o_lights_main = 3'b001; // Xanh
        o_lights_side = 3'b100; // Đỏ
        if (w_timer_done) begin
            w_state_next = S_M_YELLOW;
            w_timer_rst  = 1'b1; // Reset bộ đếm để bắt đầu đếm pha mới
        end
    end
    // Các pha tiếp theo tương tự...
```

*Mã nguồn tham chiếu hoàn chỉnh:* `src/lab04/traffic_light_controller.v`

---

### Bài 4.5. So sánh mã hóa trạng thái và FSM tự phục hồi an toàn (Ex5)

#### 1. Mã hóa Binary vs One-Hot
- **Mã hóa Binary (Nhị phân):**
  - Số Flip-Flop cần dùng: $N_{FF} = \lceil \log_2(K) \rceil$ (với $K$ là số trạng thái).
  - Ưu điểm: Tiết kiệm tối đa số lượng thanh ghi.
  - Nhược điểm: Logic giải mã trạng thái tiếp theo phức tạp hơn, độ trễ tổ hợp tăng khi số trạng thái lớn.
- **Mã hóa One-Hot (Một bit tích cực):**
  - Số Flip-Flop cần dùng: $N_{FF} = K$. Mỗi trạng thái được gán cho duy nhất 1 bit `1` (ví dụ: `4'b0001`, `4'b0010`, `4'b0100`, `4'b1000`).
  - Ưu điểm: Kiến trúc FPGA (với vô số phần tử logic LE/ALM chứa sẵn Flip-Flop) rất tối ưu cho One-Hot; việc giải mã trạng thái chỉ đơn giản là kiểm tra 1 bit duy nhất, giúp mạch đạt tần số xung nhịp cực cao.
  - Nhược điểm: Xuất hiện $2^K - K$ trạng thái không hợp lệ (Invalid States), tức các tổ hợp chứa nhiều hơn 1 bit `1` hoặc không có bit `1` nào (do tác động của bức xạ hạt hoặc sụt áp đột ngột).

#### 2. Kỹ thuật FSM tự phục hồi an toàn (`safe_fsm_onehot.v`)
Để ngăn chặn hệ thống bị treo vĩnh viễn ở trạng thái bất hợp lệ, module FSM One-Hot cần bổ sung nhánh kiểm tra `default` chủ động:
```verilog
case (r_state_curr)
    S_IDLE:   if (i_event) w_state_next = S_STAGE1;
    S_STAGE1: if (i_event) w_state_next = S_STAGE2;
    S_STAGE2: if (i_event) w_state_next = S_DONE;
    S_DONE:   if (i_event) w_state_next = S_IDLE;
    default: begin
        // BẮT BUỘC: Khi trạng thái rơi vào các tổ hợp lỗi (ví dụ: 4'b0011, 4'b0000)
        // Lập tức đưa hệ thống về trạng thái khởi thủy an toàn và bật cờ báo lỗi
        w_state_next = S_IDLE;
        w_err_next   = 1'b1;
    end
endcase
```

*Mã nguồn tham chiếu hoàn chỉnh:* `src/lab04/safe_fsm_onehot.v` & `src/lab04/tb_seq_detector_1011_selfcheck.v`

---

## IV. Tự động hóa kiểm chứng bằng ModelSim (Verification)

Mã nguồn kiểm chứng tự động Self-Checking được tổ chức tại thư mục `PRACTICE/src/lab04/`. Người học thực hiện chạy toàn bộ quy trình biên dịch nghiêm ngặt và kiểm thử bằng tập lệnh:

```powershell
cd "01 - Projects\chinh-sua-giao-trinh-verilog\PRACTICE\src\lab04"
vsim -c -do run_lab04.do
```

### Kết quả ghi nhận kiểm thử tự động
1. **Kiểm tra cú pháp và quy chuẩn Verilog-2001 (`-vlog01compat -lint`):** Đạt chuẩn `Errors: 0, Warnings: 0` trên toàn bộ 8 module nguồn và testbench.
2. **Kiểm thử đối chiếu Moore vs Mealy (`tb_fsm_moore_mealy`):** Xác nhận chính xác độ lệch pha 1 chu kỳ và phản ứng tức thời không có thanh ghi chốt của mô hình Mealy.
3. **Kiểm thử chuỗi gối đầu và ngẫu nhiên (`tb_seq_detector_1011_selfcheck`):**
   - Bắt chính xác chuỗi đơn `1011`.
   - Bắt chính xác chuỗi gối đầu `1011011` (kích hoạt cờ 2 lần liên tiếp).
   - Kiểm thử 60 bit ngẫu nhiên đối chiếu tự động với mô hình tham chiếu thanh ghi dịch 4 bit: `ALL PASS`, 0 lỗi phát hiện.

---

## V. Báo cáo sau giờ thực hành (Post-Lab)

Người học hoàn thiện báo cáo thực hành cá nhân theo cấu trúc sau:
1. **Bảng phân tích tài nguyên (Synthesis Resource Utilization):**
   - Thống kê số lượng ALM/LUT và Flip-Flop của bộ phát hiện chuỗi khi chọn mã hóa Binary so với One-Hot trong Quartus Prime Pro.
   - Nhận xét về tần số hoạt động cực đại $f_{\max}$ giữa hai phương án.
2. **Ảnh chụp dạng sóng mô phỏng (Waveform Analysis):**
   - Chụp dạng sóng mô phỏng của `seq_detector_1011` tại thời điểm xảy ra hiện tượng gối đầu `1011011`. Đánh dấu vị trí thay đổi trạng thái và xung `o_match`.
   - Chụp dạng sóng của `safe_fsm_onehot` khi bị ép trạng thái bất hợp lệ để chứng minh FSM tự phục hồi về `S_IDLE`.
3. **Thực nghiệm phần cứng trên kit DE25-Standard:**
   - Trình bày chuỗi thao tác bấm `KEY[1]` và gạt `SW[0]` trên kit thực tế.
   - Ghi lại trạng thái hiển thị của LEDR khi chuỗi `1011` được nạp thành công.

---

## VI. Tiêu chí đánh giá kết quả (Rubric 5 mức)

| Tiêu chí | Trọng số | Mức Đạt (100%) | Mức Khá (80%) | Cần cải thiện (<60%) |
| :--- | :---: | :--- | :--- | :--- |
| **1. Chuẩn bị Pre-Lab** | 20% | Vẽ đầy đủ sơ đồ trạng thái, lập bảng chuyển dịch cho cả Moore, Mealy và bộ phát hiện chuỗi `1011`. | Thiếu bảng chuyển dịch hoặc chưa chỉ rõ điều kiện gối đầu. | Không chuẩn bị trước sơ đồ trạng thái. |
| **2. Cấu trúc mã nguồn RTL** | 25% | Áp dụng đúng chuẩn 3-Always, sử dụng Registered Output, không tạo Latch ngoài ý muốn, linting 0 cảnh báo. | Viết đúng nhưng dùng 2 khối always hoặc còn cảnh báo linting. | Gộp chung tuần tự và tổ hợp làm xuất hiện Latch. |
| **3. Mô phỏng Self-Checking** | 25% | Testbench tự kiểm tra so sánh với mô hình tham chiếu, bao quát ca kiểm thử gối đầu và dữ liệu ngẫu nhiên, đạt ALL PASS. | Mô phỏng đúng chuỗi đơn nhưng chưa kiểm tra được tính chất gối đầu. | Chỉ quan sát dạng sóng bằng mắt, không có cờ báo lỗi tự động. |
| **4. Thực nghiệm kit FPGA DE25** | 15% | Tích hợp thành công `board_io` và `btn_conditioner`, các LED hiển thị mượt mà, đúng trạng thái và lịch sử nạp. | Mạch hoạt động nhưng đôi lúc nhảy cóc trạng thái do chưa khử dội phím đúng cách. | Không gán đúng chân hoặc mạch không phản ứng với nút bấm. |
| **5. Báo cáo & Phân tích chuyên sâu** | 15% | Phân tích sâu sắc sự khác biệt định thời Moore/Mealy, so sánh định lượng Binary vs One-Hot và cơ chế tự phục hồi. | Trả lời được câu hỏi nhưng số liệu so sánh tài nguyên chưa đầy đủ. | Báo cáo sơ sài, thiếu ảnh dạng sóng mô phỏng. |

---

## VII. Phụ lục: Khung Giao tiếp Module Khởi tạo (Starter Templates)

> [!NOTE]
> **Quy định Sử dụng Khung Giao tiếp (Starter Skeleton):**
> Phụ lục này chỉ cung cấp **khai báo tên module, tham số (`parameter`) và danh sách cổng giao tiếp (`input`/`output`)** nhằm giúp người học đồng bộ chuẩn tên tín hiệu với Dự án mẫu (*Golden Project Template*) trên kit DE25-Standard và kịch bản kiểm chứng của giảng viên.
> Người học tự xây dựng toàn bộ logic Datapath, Control Path (FSM) và Testbench dựa trên bản phân tích Pre-lab.

### 1. Khung Module `fsm_mealy_3st` (`fsm_mealy_3st.v`)

```verilog
`timescale 1ns/1ps
`default_nettype none

module fsm_mealy_3st (
    input  wire       i_clk,
    input  wire       i_rst_n,
    input  wire       i_step,      // Tin hieu kich hoat ngo vao
    output reg  [2:0] o_led,       // Ngo ra Mealy to hop
    output wire [1:0] o_state      // Quan sat ma trang thai
);

    // Người học hoàn thiện khối Datapath / Control Path tại đây

endmodule

`default_nettype wire
```

### 2. Khung Module `fsm_moore_3st` (`fsm_moore_3st.v`)

```verilog
`timescale 1ns/1ps
`default_nettype none

module fsm_moore_3st (
    input  wire       i_clk,
    input  wire       i_rst_n,
    input  wire       i_step,      // Tin hieu kich hoat chuyen trang thai
    output reg  [2:0] o_led,       // 3 den LED tuong ung voi do sang
    output wire [1:0] o_state      // Quan sat ma trang thai
);

    // Người học hoàn thiện khối Datapath / Control Path tại đây

endmodule

`default_nettype wire
```

### 3. Khung Module `safe_fsm_onehot` (`safe_fsm_onehot.v`)

```verilog
`timescale 1ns/1ps
`default_nettype none

module safe_fsm_onehot (
    input  wire       i_clk,
    input  wire       i_rst_n,
    input  wire       i_go,
    output reg  [3:0] o_out,
    output wire [3:0] o_state
);

    // Người học hoàn thiện khối Datapath / Control Path tại đây

endmodule

`default_nettype wire
```

### 4. Khung Module `seq_detector_1011` (`seq_detector_1011.v`)

```verilog
`timescale 1ns/1ps
`default_nettype none

module seq_detector_1011 (
    input  wire       i_clk,
    input  wire       i_rst_n,
    input  wire       i_valid, // Tin hieu nhip kich hoat nap bit moi
    input  wire       i_bit,   // Bit du lieu noi tiep ngo vao
    output reg        o_match, // Bat 1 khi phat hien dung chuoi "1011"
    output wire [2:0] o_state  // Trang thai hien tai
);

    // Người học hoàn thiện khối Datapath / Control Path tại đây

endmodule

`default_nettype wire
```

### 5. Khung Module `top_lab04` (`top_lab04.v`)

```verilog
`timescale 1ns/1ps
`default_nettype none

module top_lab04 (
    input  wire       CLOCK_50,
    input  wire [3:0] KEY,
    input  wire [9:0] SW,
    output wire [9:0] LEDR
);

    // Người học hoàn thiện khối Datapath / Control Path tại đây

endmodule

`default_nettype wire
```

### 6. Khung Module `traffic_light_controller` (`traffic_light_controller.v`)

```verilog
`timescale 1ns/1ps
`default_nettype none

module traffic_light_controller #(
    parameter T_MAIN_GREEN  = 6, // 6 giay (khi mo phong)
    parameter T_MAIN_YELLOW = 2, // 2 giay
    parameter T_SIDE_GREEN  = 4, // 4 giay
    parameter T_SIDE_YELLOW = 2  // 2 giay
)(
    input  wire       i_clk,
    input  wire       i_rst_n,
    input  wire       i_tick_1hz,       // Nhip dem 1 giay tu tick_gen
    input  wire       i_ped_btn,        // Nut bam xin qua duong cua nguoi di bo
    output reg  [2:0] o_lights_main,    // {Do, Vang, Xanh} duong chinh
    output reg  [2:0] o_lights_side,    // {Do, Vang, Xanh} duong phu
    output wire [5:0] o_timer,          // Dem nguoc giay
    output wire [1:0] o_state
);

    // Người học hoàn thiện khối Datapath / Control Path tại đây

endmodule

`default_nettype wire
```

### Danh mục Tệp Kiểm chứng Cần Hoàn thiện

| STT | Tệp Testbench | Yêu cầu Kiểm chứng Tối thiểu |
| :---: | :--- | :--- |
| 1 | `tb_fsm_moore_mealy.v` | Biên dịch `vlog -vlog01compat -lint` đạt `0 Errors, 0 Warnings`; tự động kiểm tra các ca biên và báo `ALL PASS`. |
| 2 | `tb_seq_detector_1011_selfcheck.v` | Biên dịch `vlog -vlog01compat -lint` đạt `0 Errors, 0 Warnings`; tự động kiểm tra các ca biên và báo `ALL PASS`. |
