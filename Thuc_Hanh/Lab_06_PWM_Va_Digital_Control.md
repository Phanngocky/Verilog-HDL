# Lab 6: PWM và Digital Control (Điều chế độ rộng xung và Điều khiển số)

> **Mục tiêu học tập:**
> 1. Vận dụng linh hoạt các khối tuần tự cơ bản (Counter, Comparator, Register và FSM) để tạo các tín hiệu điều khiển có chu kỳ xung nhịp và độ rộng xung thay đổi chính xác.
> 2. Nắm vững mối quan hệ toán học giữa tần số xung nhịp hệ thống, tần số sóng mang PWM, độ phân giải nhị phân (Resolution) và chu kỳ tích cực (Duty Cycle).
> 3. Thiết kế bộ tạo hiệu ứng thở LED (Breathing LED) tự động điều biến độ rộng xung mềm mại không gây giật cục.
> 4. Làm chủ kỹ thuật ghép kênh phân chia thời gian (Time Division Multiplexing — TDM) để quét hiển thị đa kênh trên dàn LED 7 đoạn với tần số quét chống rung mắt.
> 5. Thiết kế module điều khiển góc quay động cơ RC Servo công nghiệp SG90 với chu kỳ chuẩn 20 ms (50 Hz), áp dụng kỹ thuật thanh ghi bóng (Shadow Register / Double-Buffering) để triệt tiêu biến dạng xung khi thay đổi góc quay đột ngột.

---

## I. Ma trận IP kế thừa và phát triển

| Tên IP Core | Xuất xứ / Tệp nguồn | Chức năng trong Lab 6 | Tái sử dụng ở các Lab sau |
| :--- | :--- | :--- | :--- |
| `board_io` | Kế thừa từ Lab 1 (`src/lab01/board_io.v`) | Chuẩn hóa cực tính phím bấm `KEY` và công tắc gạt `SW` | Mọi bài Lab trên FPGA |
| `pwm_gen` | Mới — Ex1 & Ex2 (`src/lab06/pwm_gen.v`) | Bộ tạo xung PWM tham số hóa độ phân giải, ngõ ra chốt Flip-Flop | Điều khiển công suất / DAC |
| `breathing_led` | Mới — Ex3 (`src/lab06/breathing_led.v`) | Hiệu ứng thở LED tự động quét chu kỳ tăng/giảm Duty Cycle | Đèn báo trạng thái hệ thống |
| `seg7_decoder` | Mới — Ex4 (`src/lab06/seg7_decoder.v`) | Bộ giải mã số Hex 4-bit sang mã 7 đoạn Active-Low cho DE25 | Giao diện hiển thị người dùng |
| `seg7_scan_controller` | Mới — Ex4 (`src/lab06/seg7_scan_controller.v`) | Bộ điều khiển quét TDM 4 LED 7 đoạn tần số 1 kHz | Giao diện hiển thị đa kênh |
| `servo_controller` | Mới — Ex5 (`src/lab06/servo_controller.v`) | Điều khiển góc quay RC Servo chuẩn 20 ms có Shadow Register | Cơ cấu chấp hành Capstone |
| `top_lab06` | Tầng đỉnh (`src/lab06/top_lab06.v`) | Tích hợp điều khiển PWM bằng SW, Breathing LED, quét HEX và Servo | Thực nghiệm kit DE25-Standard |

---

## II. Chuẩn bị trước giờ thực hành (Pre-Lab)

Trước khi vào phòng thực hành, người học cần thực hiện các tính toán và phân tích kỹ thuật sau:

### 1. Cơ sở toán học của kỹ thuật điều chế độ rộng xung (PWM)
Điều chế độ rộng xung (Pulse Width Modulation — PWM) là phương pháp tạo điện áp tương đương trung bình từ một tín hiệu số 2 mức (0 và 1) bằng cách biến đổi tỷ lệ thời gian mức cao $T_{\text{on}}$ trên tổng chu kỳ $T$:

$$
\text{Duty Cycle (\%)} = \frac{T_{\text{on}}}{T} \times 100\%
$$

Điện áp trung bình ngõ ra:

$$
V_{\text{avg}} = V_{\text{DD}} \times \frac{T_{\text{on}}}{T}
$$

Nếu bộ đếm PWM có độ phân giải $N$ bit (đếm từ $0$ đến $2^N - 1$), với tần số xung nhịp cấp $f_{\text{clk}}$ (ở board DE25 là 50 MHz):
- Tần số sóng mang PWM ngõ ra:

$$
f_{\text{PWM}} = \frac{f_{\text{clk}}}{2^N}
$$

  Với $N = 8$ bit ($2^8 = 256$ mức):

$$
f_{\text{PWM}} = \frac{50\text{ MHz}}{256} \approx 195.3125\text{ kHz}
$$

- Tần số này cao vượt xa ngưỡng cảm nhận của mắt người (~60 Hz), giúp điều khiển độ sáng của LED hoặc tốc độ động cơ DC chuyển động êm ái mà không bị nhấp nháy.

### 2. Nguyên lý quét LED 7 đoạn bằng ghép kênh phân chia thời gian (TDM)
Trên các hệ thống nhúng lớn, việc nối mỗi thanh LED 7 đoạn với 7 chân I/O riêng biệt sẽ làm tiêu tốn rất nhiều chân FPGA hoặc vi điều khiển. Phương pháp ghép kênh phân chia thời gian (**Time Division Multiplexing — TDM**) sử dụng chung một bus dữ liệu 7 đoạn `o_seg[6:0]` cho tất cả các đèn, kết hợp với các chân chọn vị trí đèn `o_digit_sel[3:0]`.
- Tại mỗi thời điểm, chỉ duy nhất 1 đèn LED được cấp nguồn và nhận dữ liệu hiển thị tương ứng.
- Bộ điều khiển chuyển đổi tuần tự giữa các đèn với tần số quét đủ lớn (thường từ 200 Hz đến 1 kHz, tương ứng mỗi vị trí đèn sáng trong 1 ms đến 5 ms).
- Nhờ hiện tượng lưu ảnh trên võng mạc mắt người (Persistence of Vision), mắt người sẽ nhìn thấy tất cả các đèn đều sáng đồng thời và liên tục mà không hề nhận ra sự nhấp nháy luân phiên.

### 3. Đặc tả tín hiệu điều khiển RC Servo công nghiệp
Động cơ servo RC (ví dụ SG90, MG996R) yêu cầu tín hiệu điều khiển dạng xung có các thông số nghiêm ngặt:
- Chu kỳ lặp lại toàn phần: $T_{\text{period}} = 20\text{ ms}$ (tần số $f = 50\text{ Hz}$).
- Thời gian mức cao $T_{\text{high}}$ quyết định vị trí góc của trục quay:
  - $T_{\text{high}} = 1.0\text{ ms}$: Góc $0^\circ$.
  - $T_{\text{high}} = 1.5\text{ ms}$: Góc $90^\circ$ (Vị trí trung tâm).
  - $T_{\text{high}} = 2.0\text{ ms}$: Góc $180^\circ$.
- Tính toán số chu kỳ xung nhịp 50 MHz (chu kỳ $\tau = 20\text{ ns}$):
  - Chu kỳ toàn phần 20 ms: $20\text{ ms} / 20\text{ ns} = 1,000,000$ chu kỳ clock.
  - Xung cực tiểu 1.0 ms: $1\text{ ms} / 20\text{ ns} = 50,000$ chu kỳ clock.
  - Xung cực đại 2.0 ms: $2\text{ ms} / 20\text{ ns} = 100,000$ chu kỳ clock.
  - Bước chia độ phân giải góc: $\Delta = (100,000 - 50,000) / 180 \approx 277.77$ chu kỳ clock trên mỗi độ.


### Kiến trúc Hệ thống: Sơ đồ Chân Top I/O, Datapath PWM và Khối Điều khiển Thời gian thực

#### 1. Sơ đồ Khối Chân Top I/O và Phân tách Datapath – Control Path (`top_lab06`)

```mermaid
%%{init: {"flowchart": {"minNodeWidth": 240}} }%%
flowchart LR
    subgraph IN_DE25 ["Chân Ngõ vào Kit DE25-Standard"]
        P_CLK["CLOCK_50 - Xung nhịp 50 MHz"]
        P_KEY["KEY[0] - Reset hệ thống (Active-Low)"]
        P_SW["SW[7:0]: Duty/Góc Servo - SW[9]: Chọn chế độ LEDR[0]"]
    end

    subgraph TOP_L6 ["Module top_lab06 (Điều khiển PWM, TDM 7-Seg và Servo)"]
        BIO["Tầng bọc board_io - Chuẩn hóa cực tính"]
        subgraph CP_L6 ["Control Path (Điều phối Nhịp và Chu kỳ)"]
            TICK["tick_gen - Nhịp chuẩn cho PWM và quét 1 kHz"]
            BR["breathing_led - Bộ đếm tăng/giảm Duty tự động"]
            SCAN["seg7_scan_controller - Bộ định thời quét TDM 4 chữ số"]
        end
        subgraph DP_L6 ["Datapath (So sánh Xung và Giải mã Hiển thị)"]
            PWM["pwm_gen - Counter + Comparator + D-FF chống nhiễu"]
            SRV["servo_controller - Chu kỳ 20 ms và Shadow Register"]
            DEC["seg7_decoder - Giải mã HEX sang 7 đoạn Active-Low"]
        end
        TICK -->|i_tick| PWM
        BR -->|o_current_duty| PWM
        SCAN -->|Mã chữ số TDM| DEC
    end

    subgraph OUT_DE25 ["Chân Ngõ ra Kit DE25-Standard"]
        P_LED["LEDR[0]: PWM LED - LEDR[9]: Breathing LED"]
        P_HEX["HEX[3:0] - Hiển thị giá trị Duty Cycle"]
        P_GPIO["GPIO[0] - Xung PWM 50 Hz điều khiển RC Servo"]
    end

    P_CLK --> TOP_L6
    P_KEY --> BIO
    P_SW --> BIO
    BIO -->|w_sw[7:0]| PWM
    BIO -->|w_sw[7:0]| SRV
    BIO -->|w_sw[7:0]| SCAN
    PWM --> BIO
    BR --> BIO
    BIO --> P_LED
    DEC --> P_HEX
    SRV --> P_GPIO
```

| Khối chức năng | Thành phần Control Path | Thành phần Datapath | Tham số định thời cốt lõi |
| :--- | :--- | :--- | :--- |
| **PWM LED (`pwm_gen`)** | Bộ đếm chu kỳ tự do `r_cnt[7:0]` và `tick_gen` | Bộ so sánh `r_cnt < r_duty_shadow` + D-FF chốt ngõ ra | Tần số PWM $\ge 1\text{ kHz}$ tránh hiện tượng nhấp nháy mắt |
| **Breathing LED (`breathing_led`)** | Cờ hướng `r_dir` (tăng/giảm) đổi trạng thái tại biên `0` và `255` | Thanh ghi `r_duty[7:0]` cấp vào lõi `pwm_gen` | Chu kỳ thở mượt ~2 giây |
| **Quét 4 LED (`seg7_scan_controller`)** | Bộ đếm vòng chọn vị trí `0..3` ở tần số `1 kHz` | MUX chọn nibble `4-bit` + `seg7_decoder` | Tần số làm tươi toàn khung $\ge 250\text{ Hz}$ |
| **RC Servo (`servo_controller`)** | Bộ đếm khung cố định `20 ms` (1.000.000 chu kỳ @ 50 MHz) | Thanh ghi bóng (*Shadow Register*) chốt độ rộng xung `1–2 ms` | Tần số khung chuẩn `50 Hz` |
---

## III. Hướng dẫn Thực hành Chi tiết Từng Bài tập

```mermaid
%%{init: {"flowchart": {"minNodeWidth": 620} } }%%
flowchart TD
    subgraph Flow ["Tiến trình Thực hiện Lab 6"]
        E1["Ex1: pwm_gen.v - Thiết kế bộ điều chế độ rộng xung PWM tham số hóa chu kỳ đếm"] --> E2["Ex2: breathing_led.v - Mạch điều khiển LED thở mềm mại bằng xung nhịp PWM số"]
        E2 --> E3["Ex3: seg7_scan_controller.v và top_lab06.v - Quét 4 LED 7 đoạn nạp board DE25"]
        E3 --> E4["Ex4: servo_controller.v - Mạch điều khiển góc quay động cơ RC Servo tần số 50Hz"]
        E4 --> E5["Ex5: tb_pwm_breathing_selfcheck.v - Kiểm chứng tự động dạng sóng PWM ngõ ra"]
    end
```

---
### Bài 6.1 & 6.2. Thiết kế Bộ tạo xung PWM tham số hóa và Điều chỉnh động (Ex1 & Ex2)

#### 1. Yêu cầu thiết kế
Thiết kế module `pwm_gen` tham số hóa độ rộng bit `WIDTH` (mặc định 8-bit). Module nhận giá trị `i_duty`, so sánh với bộ đếm tuần hoàn và chốt ngõ ra qua Flip-Flop:
- Khi `i_duty = 0`: Ngõ ra giữ cố định mức 0 (Duty 0% tuyệt đối).
- Khi `i_duty = 255`: Ngõ ra giữ cố định mức 1 (Duty 100% tuyệt đối).
- Ở các giá trị trung gian: `o_pwm = 1` khi giá trị đếm nhỏ hơn `i_duty`.

#### 2. Đoạn mã mẫu cốt lõi và Kỹ thuật chốt Flip-Flop chống Glitch
```verilog
// 1. Bộ đếm tự do tuần hoàn Modulo-(2^WIDTH)
always @(posedge i_clk or negedge i_rst_n) begin
    if (!i_rst_n)     r_cnt <= {WIDTH{1'b0}};
    else if (i_tick)  r_cnt <= r_cnt + 1'b1;
end

// 2. So sánh và chốt qua Flip-Flop (xử lý chính xác 0% và 100% Duty)
always @(posedge i_clk or negedge i_rst_n) begin
    if (!i_rst_n)                     o_pwm <= 1'b0;
    else if (i_duty == {WIDTH{1'b0}}) o_pwm <= 1'b0; // 0% Duty tuyệt đối
    else if (i_duty == {WIDTH{1'b1}}) o_pwm <= 1'b1; // 100% Duty tuyệt đối
    else if (i_tick)                  o_pwm <= (r_cnt < i_duty);
end
```

> [!NOTE]
> **Tại sao cần chốt qua Flip-Flop thay vì gán trực tiếp bằng `assign`?**
> Nếu dùng phép gán tổ hợp `assign o_pwm = (r_cnt < i_duty);`, khi các bit của bộ đếm `r_cnt` chuyển mạch không đồng thời, các xung nhiễu quá độ cực ngắn (**Glitches**) sẽ xuất hiện trên ngõ ra. Việc chốt kết quả so sánh qua Flip-Flop đồng bộ triệt tiêu 100% xung nhiễu này, bảo vệ an toàn cho cơ cấu công suất (MOSFET / H-Bridge).

*Mã nguồn tham chiếu hoàn chỉnh:* `src/lab06/pwm_gen.v`

---

### Bài 6.3. Bộ tạo hiệu ứng thở LED (Breathing LED) tự động (Ex3)

#### 1. Yêu cầu thiết kế
Thiết kế module `breathing_led` tạo hiệu ứng độ sáng LED tăng dần từ 0% lên 100%, sau đó giảm dần từ 100% về 0% rồi lặp lại chu kỳ nhờ điều chỉnh động giá trị `r_duty`.

#### 2. Đoạn mã mẫu cốt lõi tự động đảo chiều Duty Cycle
```verilog
always @(posedge i_clk or negedge i_rst_n) begin
    if (!i_rst_n) begin
        r_step_cnt <= 32'd0; r_duty <= 8'd0; r_dir <= 1'b0;
    end else if (r_step_cnt >= STEP_CYCLES - 1) begin
        r_step_cnt <= 32'd0;
        if (!r_dir) begin
            // Tăng độ sáng: Chạm 255 thì đổi chiều giảm
            if (r_duty == 8'd255) begin r_dir <= 1'b1; r_duty <= 8'd254; end
            else                  r_duty <= r_duty + 1'b1;
        end else begin
            // Giảm độ sáng: Chạm 0 thì đổi chiều tăng
            if (r_duty == 8'd0)   begin r_dir <= 1'b0; r_duty <= 8'd1; end
            else                  r_duty <= r_duty - 1'b1;
        end
    end else begin
        r_step_cnt <= r_step_cnt + 1'b1;
    end
end
```

*Mã nguồn tham chiếu hoàn chỉnh:* `src/lab06/breathing_led.v`

---

### Bài 6.4. Quét LED 7 đoạn đa kênh bằng ghép kênh phân chia thời gian TDM (Ex4)

#### 1. Yêu cầu thiết kế
Thiết kế bộ điều khiển hiển thị `seg7_scan_controller` nhận 4 giá trị Hex 4-bit (`i_hex0`..`i_hex3`), sử dụng kỹ thuật quét thời gian TDM ở tần số ~1 kHz để hiển thị đồng thời trên 4 LED 7 đoạn mà chỉ cần 1 bus 7 đoạn chung.

#### 2. Đoạn mã mẫu cốt lõi chuyển kênh quét thời gian TDM
```verilog
// 1. Bộ định thời chuyển kênh 1 ms (1 kHz)
always @(posedge i_clk or negedge i_rst_n) begin
    if (!i_rst_n) begin
        r_clk_cnt <= 32'd0; r_scan_idx <= 2'b00;
    end else if (r_clk_cnt >= SCAN_CYCLES - 1) begin
        r_clk_cnt  <= 32'd0;
        r_scan_idx <= r_scan_idx + 1'b1; // Chuyển sang đèn tiếp theo
    end else begin
        r_clk_cnt  <= r_clk_cnt + 1'b1;
    end
end

// 2. Ghép kênh chọn dữ liệu và vị trí bật đèn (Active-Low)
always @(*) begin
    case (r_scan_idx)
        2'b00: begin w_current_hex = i_hex0; o_digit_sel = 4'b1110; end // Bật HEX0
        2'b01: begin w_current_hex = i_hex1; o_digit_sel = 4'b1101; end // Bật HEX1
        2'b10: begin w_current_hex = i_hex2; o_digit_sel = 4'b1011; end // Bật HEX2
        2'b11: begin w_current_hex = i_hex3; o_digit_sel = 4'b0111; end // Bật HEX3
        default: begin w_current_hex = 4'h0; o_digit_sel = 4'b1111; end
    endcase
end
```

*Mã nguồn tham chiếu hoàn chỉnh:* `src/lab06/seg7_decoder.v` & `src/lab06/seg7_scan_controller.v`

---

### Bài 6.5. Điều khiển động cơ RC Servo và Kỹ thuật Shadow Register (Ex5 — Trọng tâm)

#### 1. Yêu cầu thiết kế và Kỹ thuật Shadow Register
Khi điều khiển động cơ servo với chu kỳ 20 ms, nếu thay đổi góc quay ở giữa chu kỳ thì việc so sánh trực tiếp sẽ sinh ra xung méo hoặc xung kép, làm rung giật bánh răng cơ khí.
Kỹ thuật **Thanh ghi bóng (Shadow Register)** giải quyết triệt để vấn đề này:
- Giá trị độ rộng xung `w_high_cycles` chỉ được nạp vào thanh ghi bóng `r_high_shadow` ở đúng **thời điểm bắt đầu chu kỳ mới** (`r_period_cnt == 0`).
- Suốt chu kỳ đang chạy, mạch chỉ so sánh với giá trị trong `r_high_shadow`.

#### 2. Đoạn mã mẫu cốt lõi của Bộ điều khiển Servo
```verilog
assign w_high_cycles = MIN_PULSE + (w_safe_angle * SCALE_FACTOR);

always @(posedge i_clk or negedge i_rst_n) begin
    if (!i_rst_n) begin
        r_period_cnt  <= 32'd0;
        r_high_shadow <= MIN_PULSE;
        o_servo_pwm   <= 1'b0;
    end else begin
        if (r_period_cnt >= PERIOD_CYCLES - 1) begin
            r_period_cnt  <= 32'd0;
            r_high_shadow <= w_high_cycles; // Chốt góc quay an toàn ở đầu chu kỳ mới
        end else begin
            r_period_cnt  <= r_period_cnt + 1'b1;
        end

        // So sánh với thanh ghi bóng để tạo xung điều khiển
        o_servo_pwm <= (r_period_cnt < r_high_shadow);
    end
end
```

*Mã nguồn tham chiếu hoàn chỉnh:* `src/lab06/servo_controller.v` & `src/lab06/top_lab06.v`

---

## IV. Tự động hóa kiểm chứng bằng ModelSim (Verification)

Bộ testbench kiểm thử tự động Self-Checking được tổ chức tại thư mục `PRACTICE/src/lab06/`. Người học thực hiện biên dịch nghiêm ngặt và kiểm thử bằng tập lệnh:

```powershell
cd "01 - Projects\chinh-sua-giao-trinh-verilog\PRACTICE\src\lab06"
vsim -c -do run_lab06.do
```

### Kết quả kiểm thử ghi nhận
1. **Kiểm tra cú pháp linting (`-vlog01compat -lint`):** Đạt chuẩn `Errors: 0, Warnings: 0` trên toàn bộ 8 tệp RTL và Testbench.
2. **Kiểm thử PWM Generator & Breathing LED (`tb_pwm_breathing_selfcheck`):**
   - Đo đạc chính xác số chu kỳ mức cao trong 256 clock:
     - Duty 0%: Đúng 0 chu kỳ.
     - Duty 25%: Đúng 64 chu kỳ.
     - Duty 50%: Đúng 128 chu kỳ.
     - Duty 75%: Đúng 192 chu kỳ.
     - Duty 100%: Đúng 256 chu kỳ.
   - Xác nhận chu trình tự động điều biến độ sáng của Breathing LED: `ALL PASS`.
3. **Kiểm thử Quét 7 đoạn & RC Servo (`tb_seg7_servo_selfcheck`):**
   - Kiểm tra bảng mã giải mã 16 ký tự Hex: Chuẩn 100%.
   - Xác nhận hoạt động chuyển đổi TDM qua 4 vị trí đèn.
   - Đo đạc độ rộng xung điều khiển Servo: Góc $0^\circ$ (100 chu kỳ), $90^\circ$ (280 chu kỳ), $180^\circ$ (460 chu kỳ) hoàn toàn khớp với mô hình tham chiếu lý thuyết nhờ kỹ thuật Shadow Register: `ALL PASS`.

---

## V. Báo cáo sau giờ thực hành (Post-Lab)

Người học hoàn thiện báo cáo thực hành theo các nội dung sau:
1. **Phân tích dạng sóng PWM và Servo trên ModelSim:**
   - Chụp dạng sóng mô phỏng của tín hiệu `o_servo_pwm` khi góc quay thay đổi đột ngột từ $0^\circ$ sang $90^\circ$ ở giữa chu kỳ.
   - Phân tích vai trò của `r_high_shadow` trong việc giữ xung đang phát không bị cắt ngắn hoặc méo dạng.
2. **Thực nghiệm trên phần cứng DE25-Standard:**
   - Quan sát độ sáng LEDR[0] khi gạt thay đổi `SW[7:0]` từ `00000000` đến `11111111`.
   - Quan sát LEDR[9] với hiệu ứng thở tự động và đối chiếu với giá trị duty cycle hiển thị trên HEX3–HEX2.
   - Kết nối chân `GPIO[0]` với que đo của dao động ký (Oscilloscope) hoặc động cơ Servo SG90 để kiểm tra chuyển động quay thực tế.

---

## VI. Tiêu chí đánh giá kết quả (Rubric 5 mức)

| Tiêu chí | Trọng số | Mức Đạt (100%) | Mức Khá (80%) | Cần cải thiện (<60%) |
| :--- | :---: | :--- | :--- | :--- |
| **1. Chuẩn bị Pre-Lab** | 20% | Tính đúng tần số sóng mang PWM, chu kỳ quét TDM và độ rộng xung Servo cho 50 MHz; hiểu rõ bảng mã 7 đoạn. | Tính toán đúng nhưng chưa phân tích được hiện tượng méo xung khi đổi Duty giữa chu kỳ. | Thiếu các bước tính toán chu kỳ và tần số. |
| **2. Cấu trúc mã nguồn RTL** | 25% | Module tham số hóa chuẩn xác, ngõ ra chốt qua Flip-Flop, áp dụng Shadow Register, linting 0 cảnh báo. | Mạch chạy đúng nhưng chưa có thanh ghi bóng hoặc còn cảnh báo linting. | Tạo Latch ngoài ý muốn hoặc mã nguồn không tham số hóa. |
| **3. Mô phỏng Self-Checking** | 25% | Testbench đo đạc tự động số chu kỳ mức cao của PWM và độ rộng xung Servo, đạt ALL PASS 100%. | Mô phỏng đúng nhưng kiểm tra dạng sóng thủ công, chưa có task đo tự động. | Mô phỏng phát hiện sai lệch độ rộng xung hoặc chưa test đủ các mức Duty. |
| **4. Triển khai FPGA DE25** | 15% | Nạp kit DE25 chạy mượt mà: LED đổi độ sáng mượt, hiệu ứng thở êm dịu, đèn 7 đoạn quét rõ nét không bóng ma. | Nạp kit hoạt động nhưng đèn 7 đoạn còn hơi nhấp nháy do tần số quét chưa tối ưu. | Không nạp được lên kit hoặc gán sai chân I/O. |
| **5. Báo cáo & Phân tích chuyên sâu** | 15% | Báo cáo phân tích sâu sắc kỹ thuật Shadow Register, đính kèm ảnh dạng sóng chi tiết và dữ liệu đo thực nghiệm. | Báo cáo đầy đủ nhưng phần giải thích cơ chế Shadow Register còn sơ lược. | Báo cáo thiếu ảnh dạng sóng mô phỏng hoặc số liệu đo đạc. |

---

## VII. Phụ lục: Khung Giao tiếp Module Khởi tạo (Starter Templates)

> [!NOTE]
> **Quy định Sử dụng Khung Giao tiếp (Starter Skeleton):**
> Phụ lục này chỉ cung cấp **khai báo tên module, tham số (`parameter`) và danh sách cổng giao tiếp (`input`/`output`)** nhằm giúp người học đồng bộ chuẩn tên tín hiệu với Dự án mẫu (*Golden Project Template*) trên kit DE25-Standard và kịch bản kiểm chứng của giảng viên.
> Người học tự xây dựng toàn bộ logic Datapath, Control Path (FSM) và Testbench dựa trên bản phân tích Pre-lab.

### 1. Khung Module `breathing_led` (`breathing_led.v`)

```verilog
`timescale 1ns/1ps
`default_nettype none

module breathing_led #(
    parameter integer STEP_CYCLES = 100_000 // So chu ky giua 2 buoc tang/giam duty
)(
    input  wire       i_clk,
    input  wire       i_rst_n,
    output wire       o_led_pwm,
    output wire [7:0] o_current_duty
);

    // Người học hoàn thiện khối Datapath / Control Path tại đây

endmodule

`default_nettype wire
```

### 2. Khung Module `pwm_gen` (`pwm_gen.v`)

```verilog
`timescale 1ns/1ps
`default_nettype none

module pwm_gen #(
    parameter integer WIDTH = 8
)(
    input  wire             i_clk,
    input  wire             i_rst_n,
    input  wire             i_tick,     // Xung cho phep dem (Clock Enable)
    input  wire [WIDTH-1:0] i_duty,     // Gia tri do rong xung mong muon
    output reg              o_pwm       // Tin hieu PWM ngo ra
);

    // Người học hoàn thiện khối Datapath / Control Path tại đây

endmodule

`default_nettype wire
```

### 3. Khung Module `seg7_decoder` (`seg7_decoder.v`)

```verilog
`timescale 1ns/1ps
`default_nettype none

module seg7_decoder (
    input  wire [3:0] i_hex,
    output reg  [6:0] o_seg
);

    // Người học hoàn thiện khối Datapath / Control Path tại đây

endmodule

`default_nettype wire
```

### 4. Khung Module `seg7_scan_controller` (`seg7_scan_controller.v`)

```verilog
`timescale 1ns/1ps
`default_nettype none

module seg7_scan_controller #(
    parameter integer SCAN_CYCLES = 50_000 // 50_000 chu ky o 50 MHz = 1 ms (1 kHz)
)(
    input  wire       i_clk,
    input  wire       i_rst_n,
    input  wire [3:0] i_hex0,
    input  wire [3:0] i_hex1,
    input  wire [3:0] i_hex2,
    input  wire [3:0] i_hex3,
    // Bus quet TDM cong nghiep (Anode chung & Cathode quet)
    output reg  [3:0] o_digit_sel,   // Chon vi tri den (Active-Low: 0 la bat den do)
    output wire [6:0] o_seg_tdm,     // Bus 7 doan chung cho den duoc chon
    // 4 cong lai truc tiep cho kit DE25-Standard
    output wire [6:0] o_hex0,
    output wire [6:0] o_hex1,
    output wire [6:0] o_hex2,
    output wire [6:0] o_hex3
);

    // Người học hoàn thiện khối Datapath / Control Path tại đây

endmodule

`default_nettype wire
```

### 5. Khung Module `servo_controller` (`servo_controller.v`)

```verilog
`timescale 1ns/1ps
`default_nettype none

module servo_controller #(
    parameter integer PERIOD_CYCLES = 1_000_000, // 20 ms o 50 MHz
    parameter integer MIN_PULSE     = 50_000,    // 1.0 ms o 50 MHz (0 do)
    parameter integer SCALE_FACTOR  = 277        // (100_000 - 50_000) / 180
)(
    input  wire       i_clk,
    input  wire       i_rst_n,
    input  wire [7:0] i_angle,      // Goc mong muon: 0 den 180 do
    output reg        o_servo_pwm   // Xung dieu khien Servo
);

    // Người học hoàn thiện khối Datapath / Control Path tại đây

endmodule

`default_nettype wire
```

### 6. Khung Module `top_lab06` (`top_lab06.v`)

```verilog
`timescale 1ns/1ps
`default_nettype none

module top_lab06 (
    input  wire        CLOCK_50,
    input  wire [3:0]  KEY,
    input  wire [9:0]  SW,
    output wire [9:0]  LEDR,
    output wire [6:0]  HEX0,
    output wire [6:0]  HEX1,
    output wire [6:0]  HEX2,
    output wire [6:0]  HEX3,
    output wire [35:0] GPIO
);

    // Người học hoàn thiện khối Datapath / Control Path tại đây

endmodule

`default_nettype wire
```

### Danh mục Tệp Kiểm chứng Cần Hoàn thiện

| STT | Tệp Testbench | Yêu cầu Kiểm chứng Tối thiểu |
| :---: | :--- | :--- |
| 1 | `tb_pwm_breathing_selfcheck.v` | Biên dịch `vlog -vlog01compat -lint` đạt `0 Errors, 0 Warnings`; tự động kiểm tra các ca biên và báo `ALL PASS`. |
| 2 | `tb_seg7_servo_selfcheck.v` | Biên dịch `vlog -vlog01compat -lint` đạt `0 Errors, 0 Warnings`; tự động kiểm tra các ca biên và báo `ALL PASS`. |
