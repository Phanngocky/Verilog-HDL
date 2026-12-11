# Bài tập Chương 6. Phép gán thủ tục và thiết kế mạch tuần tự chuẩn vi mạch

> **Tài liệu lý thuyết tương ứng:** [Chương 6 (`Ly_Thuyet/Chuong_06_Phep_Gan_Thu_Tuc_Va_Mach_Tuan_Tu.md`)](../Ly_Thuyet/Chuong_06_Phep_Gan_Thu_Tuc_Va_Mach_Tuan_Tu.md)  
> **Tra cứu nhanh:** [Phụ lục A — Cú pháp Verilog-2001/2005](../Ly_Thuyet/Phu_Luc_A_Bang_Tra_Cuu_Nhanh_Verilog_2001.md) · [Phụ lục C — Hướng dẫn ModelSim](../Ly_Thuyet/Phu_Luc_C_Huong_Dan_ModelSim_Va_Danh_Muc_Ma_Nguon.md)

---

## 6.10. Bài tập và Thực hành Kiểm chứng trên ModelSim

### Quy định chung
Mọi bài tập dưới đây tiếp tục **gắn tham số theo 3 chữ số cuối của Mã số cá nhân (MSSV)**:
- Gọi 3 chữ số cuối MSSV lần lượt là $D_2, D_1, D_0$ (ví dụ MSSV `2210437` thì $D_2 = 4, D_1 = 3, D_0 = 7$).
- Chuỗi định danh bắt buộc in ngay đầu phiên mô phỏng trong mọi Testbench: `ID_TAG = "<MSSV>_<HoTenKhongDau>"`.
- Mọi tệp thiết kế RTL **bắt buộc bọc bởi `` `default_nettype none `` ở đầu tệp và `` `default_nettype wire `` ở cuối tệp**, biên dịch bằng `vlog -vlog01compat -lint` đạt `Errors: 0, Warnings: 0`, Testbench dùng `$timeformat(-9, 0, " ns", 7);` và tự kiểm tra kết quả bằng biến `err_cnt` cùng toán tử `!==`.

---

### Phần A: Bài tập Cốt lõi (Bắt buộc)

#### Bài 6.1: Thực nghiệm đối chiếu phép gán Blocking và Non-blocking
1. **Làm trên giấy A4:** Vẽ bảng vết từng bước thực thi ở vùng `Active` và vùng `NBA Update` tại `posedge i_clk` cho đoạn mã gồm 3 thanh ghi ban đầu `r_a = D_2`, `r_b = D_1`, `r_c = D_0` (giá trị 4-bit) thực hiện đồng thời:
   ```verilog
   r_a <= r_b;
   r_b <= r_c;
   r_c <= r_a + r_b;
   ```
   Ghi rõ giá trị mới của `(r_a, r_b, r_c)` sau **2 chu kỳ** `posedge i_clk`. Tiếp đó, chỉ ra kết quả bị sai lệch ra sao nếu đổi toàn bộ ba dòng trên thành phép gán chặn `=`.
2. **Kiểm chứng ModelSim (`<MSSV>_bai6_1.v` + `<MSSV>_tb_bai6_1.v`):** Khởi tạo hai bản song song (một dùng `<=`, một dùng `=`), in kết quả mỗi chu kỳ bằng `$strobe` và `$display`, chụp ảnh Transcript chứng minh phép gán `=` làm mất dữ liệu gốc của `r_a` và `r_b`.

#### Bài 6.2: Sửa và Mở rộng Thư viện Phần tử nhớ T-FF và JK-FF
Kế thừa phong cách `ex02_rtl_pitfalls_and_ff_lib.v`:
1. Thiết kế module `<MSSV>_jk_t_select_ff` gồm 1 chân điều khiển `i_cfg`: khi `i_cfg == 0` phần tử hoạt động như **JK-FF** (`{i_j, i_k}`); khi `i_cfg == 1` phần tử hoạt động như **T-FF** (nối `i_j` làm chân `T`, bỏ qua `i_k`).
2. Viết Testbench `<MSSV>_tb_bai6_2.v` kiểm tra đủ cả Reset, Hold (`00`), Clear (`01`), Set (`10`), Toggle (`11`) ở `i_cfg = 0` và chế độ Toggle/Hold ở `i_cfg = 1`, xác nhận `PASS`.

#### Bài 6.3: So sánh đặc tính D-Latch và D-FF có Enable
1. Kế thừa đúng mẫu `d_latch` (dùng phép gán `<=` theo Nguyên tắc 2 của Cummings ở Mục 6.5.1) và `d_ff_en` trong `ex02_rtl_pitfalls_and_ff_lib.v`, thiết kế module `<MSSV>_latch_vs_dff` tích hợp cả một **D-Latch** (`o_q_latch`) và một **D-FF có Enable** (`o_q_ff`) dùng chung tín hiệu vào `i_d` và `i_en`.
2. Trong Testbench `<MSSV>_tb_bai6_3.v`, giữ `i_en = 1` ở nửa đầu chu kỳ `i_clk = 0` và tạo một xung nhiễu `i_d: 0 → 1 → 0` kéo dài `2 ns` *giữa hai cạnh lên của `i_clk`*. Xác minh trên Transcript rằng `o_q_latch` bị biến động theo xung nhiễu còn `o_q_ff` miễn nhiễm hoàn toàn.

#### Bài 6.4: Kiểm chứng Cầu đồng bộ Reset 2-FF (Reset Bridge)
1. Sử dụng lại cấu trúc `reset_sync_bridge` kèm một bộ đếm 4-bit phía sau dùng `o_sync_rst_n`.
2. Trong Testbench `<MSSV>_tb_bai6_4.v`, tạo xung nhịp chu kỳ $T = 10\text{ ns}$ khởi đầu `i_clk = 1'b0` tại $t = 0$ (cạnh lên rơi đúng tại các mốc **tuyệt đối** $5, 15, 25, 35, 45\text{ ns}\dots$). Kéo `i_async_rst_n` từ `1 → 0` tại thời điểm tuyệt đối $t = 13\text{ ns}$, sau đó nhả `i_async_rst_n` từ `0 → 1` tại thời điểm tuyệt đối $t = 27\text{ ns}$ (sau cạnh lên $25\text{ ns}$). Chứng minh trên Transcript rằng `o_sync_rst_n` xóa về `0` tức thì tại $t = 13\text{ ns}$, nhưng chỉ bật lại mức `1` đồng bộ sau đúng **2 cạnh lên `posedge i_clk`** kế tiếp (tại $t = 45\text{ ns}$).

#### Bài 6.5: Bộ đếm Modulo-N Up/Down với xung `o_tick`
1. Đặt $M = 6 + (D_1 \bmod 10)$ (nếu $D_1 = 3$ thì đếm Modulo-9, giá trị từ `0` đến `8`).
2. **Làm trên giấy A4:** Vẽ giản đồ thời gian bằng tay trong 12 chu kỳ xung nhịp đầu tiên cho `i_clk`, `i_rst_n`, `o_cnt[3:0]` và `o_tick` khi `i_up_dn = 1` (chú ý vẽ đúng cạnh chuyển và độ rộng 1 chu kỳ của `o_tick` ngay tại trạng thái `o_cnt == M - 1`).
3. **Kiểm chứng ModelSim (`<MSSV>_bai6_5.v` + `<MSSV>_tb_bai6_5.v`):** Viết bộ đếm `<MSSV>_mod_counter #(.MOD_N(M), .W(4))` hỗ trợ đổi chiều `i_up_dn` giữa chừng (nửa đầu đếm tăng 15 chu kỳ, nửa sau đếm giảm 15 chu kỳ), kiểm tra tự động mọi lần bật xung `o_tick` và chụp ảnh Wave xác nhận `o_tick` khớp với hình vẽ tay.

---

### Phần B: Bài tập Nâng cao (Khuyến khích)

#### Bài 6.6: Thanh ghi dịch SIPO và Mạch phát hiện mẫu bit nối tiếp
1. Khởi tạo module `shift_reg_univ #(.W(6))` (kế thừa từ Ví dụ 6.3) cấu hình chế độ dịch theo $D_1$ kết hợp mạch tổ hợp nhận diện mẫu 6-bit cố định `P_PAT = {D_2[1:0], D_1[3:0]}` trên bus `o_pout[5:0]` để xuất cờ `o_match = (o_pout == P_PAT)`:
   - Nếu $D_1$ chẵn: dịch phải (`i_mode = 2'b01`, nạp vào MSB `o_pout[5]`) → **quy ước truyền nối tiếp LSB đi trước** (`P_PAT[0]` gửi đầu tiên, `P_PAT[5]` gửi sau cùng).
   - Nếu $D_1$ lẻ: dịch trái (`i_mode = 2'b10`, nạp vào LSB `o_pout[0]`) → **quy ước truyền nối tiếp MSB đi trước** (`P_PAT[5]` gửi đầu tiên, `P_PAT[0]` gửi sau cùng).
2. Bơm nối tiếp một dãy 16 bit chứa ít nhất 2 lần mẫu `P_PAT` qua `i_ser_in` (tại `@(negedge i_clk)`), xác nhận `o_match` bật lên mức `1` đúng chu kỳ hoàn tất việc dịch đủ 6 bit của mẫu.

#### Bài 6.7: Bộ đếm Vòng (Ring), Johnson và Khắc phục Lỗi Khóa Trạng thái (Tiền đề Safe FSM)
1. Đặt độ rộng thanh ghi $W = 4 + (D_0 \bmod 3)$ bit ($W \in \{4, 5, 6\}$).
2. **Làm trên giấy A4:** Lập bảng trạng thái của **Ring Counter** ($W$ trạng thái one-hot) và **Johnson Counter** ($2W$ trạng thái). Phân tích điều gì xảy ra nếu nhiễu bức xạ (SEU) làm Ring Counter cơ bản (`o_ring <= {o_ring[W-2:0], o_ring[W-1]}`) rơi vào trạng thái bất hợp lệ `0000` hoặc `0101` (*lỗi khóa trạng thái — Lock-up State*).
3. **Kiểm chứng ModelSim (`<MSSV>_bai6_7.v` + `<MSSV>_tb_bai6_7.v`):**
   - Cài đặt cả `ring_basic`, `ring_self_correct` (nạp bit mới bằng `~(|o_ring[W-2:0])` để tự động phục hồi về chuỗi one-hot hợp lệ — tiền đề trực tiếp cho **Safe FSM ở Chương 7**), và `johnson_cnt`.
   - Dùng `force` / `release` trong Testbench ép cả hai bản Ring vào trạng thái `0000` và `0101`: chứng minh `ring_basic` bị kẹt vĩnh viễn còn `ring_self_correct` tự phục hồi về đúng 1 bit `1` sau tối đa $W$ chu kỳ.

#### Bài 6.8: Máy phát xung PWM tham số hóa theo MSSV (Căn độ trễ 1 chu kỳ)
1. Thiết kế bộ điều biến độ rộng xung **PWM** (*Pulse-Width Modulation*) 4-bit `<MSSV>_pwm_gen`: dùng một bộ đếm `counter_updn_mod_n #(.MOD_N(16), .W(4))` đếm tự do từ `0` đến `15`, so sánh với ngưỡng điều chế `i_duty[3:0]` để xuất ngõ ra đã đồng bộ qua một Flip-Flop `o_pwm`:
   - Khi `i_duty == 0`: `o_pwm` luôn bằng `0` (`0%`).
   - Khi `i_duty > 0`: `o_pwm <= (r_cnt < i_duty);`.
2. **Làm trên giấy A4:** Tính phần trăm chu kỳ nhiệm vụ (*Duty Cycle*) ứng với giá trị cá nhân `D_duty = (D_2 + D_1 + D_0) % 15 + 1` (trên thang `/16`), và vẽ dạng sóng 1 chu kỳ 16 nhịp của `r_cnt` và `o_pwm` (thể hiện rõ `o_pwm` **trễ đúng 1 chu kỳ** so với `r_cnt` do đi qua Flip-Flop).
3. **Kiểm chứng ModelSim (`<MSSV>_tb_bai6_8.v`):** Quét qua 4 mức `i_duty = 0, 1, D_duty, 15`; khi đổi `i_duty` (tại `@(negedge i_clk)` lúc `r_cnt == 0`), **chờ 1 chu kỳ căn trễ của Flip-Flop `o_pwm`** rồi đếm số chu kỳ `o_pwm == 1` trong đúng 1 khung 16 nhịp liên tiếp và xác nhận đúng bằng `i_duty`.

#### Bài 6.9: Bộ đồng bộ Đầu vào + Bộ lọc Chống dội Nút nhấn (Debouncer) + Phát hiện cạnh
Nút nhấn cơ khí thực tế vừa là tín hiệu bất đồng bộ với `i_clk`, vừa tạo chuỗi dao động dội `0-1-0-1` kéo dài nhiều chu kỳ trước khi ổn định.
1. Thiết kế mạch `<MSSV>_btn_debounce_edge #(parameter STABLE_CYCLES = 4)` gồm đủ 3 tầng nối tiếp:
   - **Tầng 1 (Đồng bộ 2-FF):** Đưa `i_btn_raw` qua hai Flip-Flop đồng bộ (`r_sync1 → r_sync2`) để giảm xác suất siêu ổn định trước khi vào mạch đếm.
   - **Tầng 2 (Chống dội):** Chỉ khi `r_sync2` giữ ổn định khác với `r_btn_clean` liên tiếp đủ `STABLE_CYCLES` chu kỳ `i_clk` mới cập nhật `r_btn_clean <= r_sync2` (nếu dao động lại giữa chừng thì xóa bộ đếm về `0`).
   - **Tầng 3 (Phát hiện cạnh):** Đưa `r_btn_clean` qua `edge_detector_2ff` (hoặc 1 FF trễ `r_btn_prev`) để xuất xung đơn chu kỳ `o_press_pulse`.
2. **Làm trên giấy A4:** Vẽ sơ đồ khối đủ 3 tầng trên và giải thích vì sao xung nhiễu ngắn hơn `STABLE_CYCLES` không làm lật `o_press_pulse`.
3. **Kiểm chứng ModelSim (`<MSSV>_bai6_9.v` + `<MSSV>_tb_bai6_9.v`):** Tạo kịch bản nút nhấn có dội 3 xung ngắn `1-2` chu kỳ rồi mới giữ mức `1` trong 8 chu kỳ; chụp ảnh Wave chứng minh `o_press_pulse` phát ra **duy nhất 1 xung** sau khi hết nhiễu dội.

#### Bài 6.10: Thiết kế hệ thống MCU ALU Tuần tự có Reset Bridge và Quét 3 LED 7 đoạn Đếm số Phép tính
Kế thừa trực tiếp kiến trúc **Ví dụ 6.4 (`mcu_alu_seq_scan_top`)**, **Ví dụ 6.3 (`reset_sync_bridge`)**, và **Ví dụ 5.4 (`mcu_alu_4b_beh`, `hex_to_7seg_beh`, `bin8_to_bcd_beh`)**:
1. Bọc toàn bộ thiết kế trong tầng Top mới `<MSSV>_mcu_alu_system_top` có các nâng cấp sau:
   - Đưa tín hiệu `i_async_rst_n` đi qua **`reset_sync_bridge`** để cấp nguồn Reset nhả đồng bộ `w_sync_rst_n` cho toàn hệ thống.
   - Bổ sung một bộ đếm 4-bit **đếm số lần kích hoạt phép tính** `o_calc_cnt[3:0]` (chỉ tăng lên 1 đơn vị mỗi khi có cạnh lên hợp lệ từ nút `i_exec_btn` thông qua `edge_detector_2ff`; khi đếm đến `15` thì quay vòng về `0` hoặc bão hòa tùy theo $D_0$: $D_0$ chẵn quay vòng, $D_0$ lẻ bão hòa tại `15`).
   - Cấu hình cực tính bus quét 7 đoạn `o_seg_scan[6:0]` và `o_digit_sel[2:0]` theo $D_2$: nếu $D_2$ **chẵn** dùng **Common Cathode** (`o_digit_sel` tích cực mức cao `3'b001 / 010 / 100`); nếu $D_2$ **lẻ** dùng **Common Anode** (đảo toàn bộ 7 bit `o_seg_scan` và 3 bit `o_digit_sel` tích cực mức thấp `3'b110 / 101 / 011`).
2. **Làm trên giấy A4:** Vẽ sơ đồ khối kiến trúc toàn hệ thống thể hiện đầy đủ đường đi từ `i_async_rst_n` → `reset_sync_bridge` → tầng `Pipeline` → `Double Dabble` → bộ quét `o_seg_scan`/`o_digit_sel` → `o_calc_cnt`, và lập bảng giải thích vì sao thiết kế mới giảm được từ 21 chân LED xuống còn 10 chân I/O mà không làm mất thông tin hiển thị.
3. **Kiểm chứng trên ModelSim (`<MSSV>_tb_bai6_10.v`):**
   - Kiểm tra nhả `i_async_rst_n` ở thời điểm bất kỳ (chứng minh `w_sync_rst_n` nhả đồng bộ sau 2 cạnh `i_clk`).
   - Kích hoạt ít nhất **18 lần** `i_exec_btn` để kiểm tra chính xác hành vi quay vòng/bão hòa của `o_calc_cnt`, đồng thời quét cả 8 phép toán ALU ở cả hai chế độ Hex (`i_bcd_mode = 0`) và Decimal (`i_bcd_mode = 1`, gồm phép nhân `15 × 15 = 225` và chia `9 / 0` → `"Err"`), đối chiếu bit-for-bit với `mcu_alu_display_3digit_top` (Chương 5), đạt `0 Errors, 0 Warnings`.

---

### Phần C: Câu hỏi Phân tích mã nguồn và Suy luận Dạng sóng

#### Bài 6.11: Phân tích 5 lỗi tổng hợp trong mã RTL
Cho đoạn mã chứa đúng **5 lỗi tổng hợp RTL** sau:
```verilog
module bai6_11_bad (
    input  i_clk, i_rst_n, i_en, i_a, i_b,
    output reg o_y,
    output reg o_q,
    output reg o_flag
);
    always @(i_en or i_a) begin
        if (i_en) o_y = i_a & i_b;
    end
    always @(posedge i_clk or negedge i_rst_n) begin
        if (!i_rst_n) o_q = 1'b0;
        else          o_q <= o_y;
    end
    always @(posedge i_clk) begin
        if (i_en) begin
            o_q    <= 1'b1;
            o_flag <= o_y;
        end
    end
endmodule
```
1. Chỉ ra và giải thích chi tiết cơ chế gây lỗi của từng điểm trong **5 lỗi tổng hợp RTL**:
   - Lỗi 1: Khối tổ hợp đầu tiên liệt kê thiếu tín hiệu `i_b` trong danh sách độ nhạy (phải dùng `always @(*)`).
   - Lỗi 2: Nhánh `if (i_en)` trong khối tổ hợp thiếu `else` (và không gán mặc định) dẫn đến suy diễn D-Latch ngoài ý muốn trên `o_y`.
   - Lỗi 3: Khối tuần tự thứ nhất trộn lẫn phép gán `=` ở nhánh Reset và `<=` ở nhánh dữ liệu.
   - Lỗi 4: Vi phạm đa nguồn lái (*Multi-driver Contention*) do cả hai khối `always` tuần tự cùng lái biến `o_q`.
   - Lỗi 5: Khối tuần tự thứ hai không có nhánh Reset đồng bộ hoặc bất đồng bộ cho thanh ghi `o_flag`.
2. Viết lại đoạn mã trên thành một module hoàn chỉnh duy nhất bọc bởi `` `timescale 1ns/1ps `` và `` `default_nettype none `` (lưu ý: khi bật `` `default_nettype none ``, bắt buộc bổ sung từ khóa `wire` cho mọi cổng vào thành `input wire i_clk, ...` để trình biên dịch không báo lỗi `(vlog-2892)`), tuân thủ nghiêm ngặt 5 Nguyên tắc thiết kế RTL và đạt `0 Errors, 0 Warnings` trên ModelSim.

#### Bài 6.12: Suy luận Dạng sóng và Vấn đề Định thời Khôi phục Reset (Recovery / Removal)
Xét mạch đồng bộ gồm một Flip-Flop D có Reset bất đồng bộ tích cực mức thấp `i_rst_n` và tín hiệu xung nhịp hệ thống `i_clk` chu kỳ $T = 10\text{ ns}$ (cạnh lên tại các mốc $10\text{ ns}, 20\text{ ns}, 30\text{ ns}, \dots$):
1. Giả sử thời gian yêu cầu khôi phục $T_{\text{recovery}} = 2\text{ ns}$ và thời gian giữ xóa $T_{\text{removal}} = 1\text{ ns}$. Hãy xác định "vùng nguy hiểm" (Hazard Window) quanh cạnh lên $20\text{ ns}$ của `i_clk` mà nếu tín hiệu `i_rst_n` chuyển trạng thái từ `0 → 1` trong khoảng đó thì Flip-Flop có nguy cơ rơi vào trạng thái siêu ổn định (Metastability).
2. Vẽ giản đồ thời gian minh họa hai trường hợp:
   - Trường hợp A: `i_rst_n` chuyển lên `1` tại $t = 15\text{ ns}$ (hợp lệ, an toàn).
   - Trường hợp B: `i_rst_n` chuyển lên `1` tại $t = 19.5\text{ ns}$ (vi phạm định thời, ngõ ra `Q` dao động bất định trước khi ổn định).
3. Trình bày cách mạch Cầu đồng bộ Reset 2-FF (`reset_sync_bridge`) **giảm xác suất** rủi ro vi phạm định thời / siêu ổn định xuống mức cực nhỏ (tăng mạnh MTBF) trong hệ thống SoC, và giải thích vì sao về mặt vật lý bán dẫn không thể tuyên bố triệt tiêu 100% tuyệt đối.
