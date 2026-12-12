# Bài tập Chương 7. Máy trạng thái hữu hạn (FSM), bộ nhớ, FSMD và điều khiển đường ống

> **Tài liệu lý thuyết tương ứng:** [Chương 7 (`Ly_Thuyet/Chuong_07_May_Trang_Thai_Bo_Nho_Va_FSMD.md`)](../Ly_Thuyet/Chuong_07_May_Trang_Thai_Bo_Nho_Va_FSMD.md)  
> **Slide bài giảng:** [`Slide_Chuong_07_May_Trang_Thai_Bo_Nho_Va_FSMD.pptx`](../Slide_Bai_Giang/Slide_Chuong_07_May_Trang_Thai_Bo_Nho_Va_FSMD.pptx) · **Tra cứu nhanh:** [Phụ lục A](../Ly_Thuyet/Phu_Luc_A_Bang_Tra_Cuu_Nhanh_Verilog_2001.md) · [Phụ lục C (ModelSim)](../Ly_Thuyet/Phu_Luc_C_Huong_Dan_ModelSim_Va_Danh_Muc_Ma_Nguon.md)

---

## 7.11. Bài tập và Thực hành Kiểm chứng trên ModelSim

### Quy định chung
Mọi bài tập dưới đây tiếp tục **gắn tham số theo 3 chữ số cuối của Mã số cá nhân (MSSV)**:
- Gọi 3 chữ số cuối MSSV lần lượt là $D_2, D_1, D_0$ (ví dụ MSSV mẫu giả định `2000123` thì $D_2 = 1, D_1 = 2, D_0 = 3$).
- Chuỗi định danh bắt buộc in ngay đầu phiên mô phỏng trong mọi Testbench: `ID_TAG = "<MSSV>_<HoTenKhongDau>"`.
- Mọi tệp thiết kế RTL và Testbench **bắt buộc bọc bởi `` `default_nettype none `` ở đầu tệp và `` `default_nettype wire `` ở cuối tệp**, biên dịch bằng `vlog -vlog01compat -lint` đạt `Errors: 0, Warnings: 0`, Testbench chuẩn hóa dùng `$timeformat(-9, 0, " ns", 7);` theo quy ước tại **Phụ lục C** và tự kiểm tra bằng biến `err_cnt` với toán tử `!==`.

---

### Phần A: Bài tập Cốt lõi (Bắt buộc)

#### Bài 7.1: Hiệu đính FSM chuẩn 3-Always và Loại bỏ Latch *(Bắt buộc — 30 phút)*
Cho đoạn mã `bai7_1_bug.v` mô tả FSM phát hiện chuỗi bit `"101"` (cho phép gối đầu) có **5 lỗi tổng hợp và cú pháp** sau:
```verilog
module bai7_1_bug(input clk, I-rst_n, i_in, output reg out);
    parameter S0 = 2'b00, S1 = 2'b01, S2 = 2'b10;
    reg [1:0] state, next_state;
    always @(posedge clk or negedge rstn) begin
        if (!rstn) state = S0;
        else       state <= next_state;
    end
    always @(*) begin
        case (state)
            S0: if (i_in) next_state = S1;
            S1: next_state = (i_in) ? S1 : S2;
            S2: next_state = (i_in) ? S1 : S0;
        endcase
    end
    always @(*) begin
        if (state == S2 && in) out = 1'b1;
    end
endmodule
```
1. **Làm trên giấy A4:** Tìm, khoanh tròn và giải thích chính xác **5 lỗi** trong đoạn mã phát hiện chuỗi bit `"101"` trên (thuộc các nhóm: tên cổng & khai báo tín hiệu, phép gán trong khối tuần tự, nhánh thiếu sinh Latch cho `next_state`, thiếu `default:` trong `case`, và thiếu giá trị mặc định cho ngõ ra).
2. **Kiểm chứng ModelSim (`<MSSV>_bai7_1.v` + `<MSSV>_tb_bai7_1.v`):** Viết lại hoàn chỉnh bộ phát hiện chuỗi `"101"` (gối đầu) theo chuẩn `3-Always`, kiểm thử trên chuỗi 12-bit cá nhân `{D_2[3:0], D_1[3:0], D_0[3:0]}`, xác nhận `0 Errors, 0 Warnings`.

#### Bài 7.2: Thiết kế FSM Phát hiện Chuỗi bit theo Mô hình Mealy và Moore
Kế thừa `ex01_fsm_mealy_moore_101.v`:
1. **Làm trên giấy A4:** Vẽ đồ thị chuyển trạng thái và lập bảng chuyển trạng thái cho bộ phát hiện chuỗi 3-bit `"110"` (nếu $D_0$ chẵn) hoặc `"011"` (nếu $D_0$ lẻ) theo cả hai mô hình Mealy và Moore (quy tắc gối đầu nếu $D_1$ chẵn, không gối đầu nếu $D_1$ lẻ).
2. **Kiểm chứng ModelSim (`<MSSV>_bai7_2.v` + `<MSSV>_tb_bai7_2.v`):** Cài đặt cả hai phiên bản (và bản Registered Output), chạy trên chuỗi 16 bit kiểm thử có chèn xung nhiễu ngắn giữa chu kỳ trên `i_in`, chụp ảnh dạng sóng chứng minh ngõ ra Moore/Registered Output trễ hơn Mealy đúng 1 chu kỳ nhưng chặn được xung nhiễu ngõ vào giữa hai cạnh xung nhịp.

#### Bài 7.3: Thiết kế Safe FSM Mã hóa Gray Code 6 Trạng thái (Chu trình Khép kín Hamming-1)
*(Lưu ý toán học: chu trình Gray khép kín chỉ tồn tại cho số trạng thái chẵn, nên sử dụng 6 trạng thái để cả vòng lặp `S0 → S1 → S2 → S3 → S4 → S5 → S0` đều chỉ lật đúng 1 bit mỗi bước.)*
1. Thiết kế FSM **6 trạng thái** (`S0..S5`) mã hóa theo chuẩn **Gray Code 3-bit** (`000 → 001 → 011 → 010 → 110 → 100 → 000`) tuần tự lặp vòng, hoặc cắt ngang quay về `S0` khi `i_abort = 1` *(lưu ý riêng đường rẽ tắt `i_abort` có thể đổi nhiều hơn 1 bit)*.
2. Dùng kỹ thuật `force` / `release` trong Testbench ép thanh ghi trạng thái lần lượt vào tất cả **2 trạng thái thừa** (`111`, `101`), kiểm chứng nhánh `default:` đưa FSM trở về `S0` sau đúng 1 cạnh `posedge i_clk` (`PASS`), đồng thời ghi chú cần bật thuộc tính Safe FSM của công cụ tổng hợp (Mục 7.4) khi chạy lên FPGA thật.

#### Bài 7.4: Mô hình hóa ROM LUT, Simple Dual-Port RAM Đồng bộ & Căn Độ trễ 1 Chu kỳ
*(Bài mở đầu tự nhiên cho bài toán căn độ trễ — Latency Alignment — trong đường ống ở Mục 7.8.)*
1. Kế thừa `rom_sync_hex` và `sdpram_sync` trong `ex03_memory_rom_ram_fifo.v`, tạo tệp `<MSSV>_lut.hex` chứa 16 byte hằng số tính theo công thức: tại địa chỉ `addr` (`0..15`), lưu giá trị `(addr * (D_0 + 1) + D_1) & 8'hFF`.
2. Nạp ROM bằng `$readmemh`, thiết kế bộ chép tự động đọc toàn bộ 16 phần tử từ ROM sang `sdpram_sync` — chú ý **căn độ trễ 1 chu kỳ** giữa địa chỉ đọc ROM (`r_rom_addr`) và địa chỉ/cờ ghi RAM (`r_ram_waddr`, `r_ram_we`) do ROM đọc đồng bộ 1 nhịp — sau đó đọc kiểm chứng lại từ RAM (`0 Errors, 0 Warnings`).

#### Bài 7.5: Thiết kế và Kiểm chứng Bộ đệm FIFO Đồng bộ
Kế thừa `sync_fifo` trong `ex03_memory_rom_ram_fifo.v`:
1. **Làm trên giấy A4:** Chứng minh bằng toán học tại sao với con trỏ mở rộng $(W+1)$ bit cho FIFO sâu $2^W$, điều kiện `(wr_ptr[W] != rd_ptr[W]) && (wr_ptr[W-1:0] == rd_ptr[W-1:0])` chỉ xảy ra khi FIFO đầy hoàn toàn.
2. **Kiểm chứng ModelSim (`<MSSV>_bai7_5.v` + `<MSSV>_tb_bai7_5.v`):** Bổ sung thêm cờ `o_almost_full` và `o_almost_empty`, kiểm thử đủ 4 kịch bản: ghi đầy chặn tràn, đọc cạn chặn thiếu, đọc và ghi đồng thời, và quay vòng con trỏ qua 2 chu kỳ.

---

### Phần B: Bài tập Nâng cao (Khuyến khích)

#### Bài 7.6: So sánh Tài nguyên và Tốc độ One-Hot vs Binary
1. Viết bộ phát hiện chuỗi 5-bit `"10110"` (nếu $D_2$ chẵn) hoặc `"01101"` (nếu $D_2$ lẻ) với hai kiến trúc tách biệt: `fsm_bin_6st` (3-bit Binary) và `fsm_onehot_6st` (6-bit One-Hot), cùng có cờ `o_match` và bộ đếm `o_match_cnt[3:0]`.
2. Kiểm chứng cả hai module chạy song song trong cùng một Testbench trên 24 bit kiểm thử, đối chiếu từng nhịp bảo đảm hai ngõ ra khớp nhau 100%.
3. **Đánh giá tài nguyên và định thời:** Tổng hợp cả hai module trên công cụ FPGA (Quartus / Vivado, tắt chế độ auto-encoding hoặc giữ nguyên mã hóa người dùng) và lập bảng so sánh số Flip-Flop, số LUT và tần số $f_{\max}$ giữa `fsm_bin_6st` và `fsm_onehot_6st` *(có thể hoàn thiện số đo thực tế khi học STA ở Chương 9)*.

#### Bài 7.7: Bộ Điều khiển Đèn Giao thông 4 Pha Moore dùng Xung Nhịp Enable
Kế thừa `traffic_ctrl_moore` trong `ex02_state_encoding_and_traffic.v` và bộ đếm Modulo-N `counter_updn_mod_n` từ Chương 6:
1. **Làm trên giấy A4:** Vẽ sơ đồ trạng thái **Moore 4 pha** (`ST_NS_GREEN`, `ST_NS_YELLOW`, `ST_EW_GREEN`, `ST_EW_YELLOW` điều khiển đèn 3 màu Đỏ–Vàng–Xanh trên 2 trục giao lộ) với thời gian Đèn Xanh $= 5 + D_1$ tick, Đèn Vàng $= 2 + (D_0 \bmod 2)$ tick; giải thích cách nối xung `o_tick` từ bộ đếm Chương 6 vào chân `i_tick`.
2. **Kiểm chứng ModelSim (`<MSSV>_bai7_7.v` + `<MSSV>_tb_bai7_7.v`):** Tích hợp cả bộ đếm và FSM đèn giao thông mã hóa One-Hot, mô phỏng đủ 2 vòng đèn và 1 lần bấm nút ưu tiên khẩn cấp `i_emg_all_red`.

#### Bài 7.8: Bộ Mở khóa Két sắt Điện tử 4 Chữ số
1. Thiết kế FSM mở khóa két sắt nhận chuỗi mã PIN 4 chữ số Hex (chọn chính 4 bit thấp của $D_2, D_1, D_0, (D_2 \oplus D_0)$ theo thứ tự nhập từng nhịp khi `i_key_valid = 1`).
2. Nhập đúng 4 chữ số mở `o_unlock = 1`; nhập sai ở bất kỳ bước nào nhảy về trạng thái khóa `ST_LOCKED` và tăng bộ đếm `o_fail_cnt`. Kiểm chứng đầy đủ cả ca nhập đúng và ca nhập sai giữa chừng rồi nhập lại đúng.

#### Bài 7.9: Bộ phát UART TX 8N1 theo Kiến trúc FSMD (Kế thừa Bộ đếm Baud Chương 6)
1. **Làm trên giấy A4:** Vẽ sơ đồ phân tách Control Path (4 trạng thái: `ST_IDLE`, `ST_START`, `ST_DATA`, `ST_STOP`) và Datapath (thanh ghi dịch 8-bit PISO kế thừa từ `shift_reg_univ` + bộ chia baud kế thừa từ **`counter_updn_mod_n`** và bắt cạnh từ **`edge_detector_2ff`** Chương 6). Ghi rõ ý nghĩa từng tín hiệu `ctrl_*`, `sts_*` và giải thích mối quan hệ tương đương giữa **`o_tx_busy`** với **`~o_tx_ready`** trong giao thức `valid`/`ready` (giao dịch nạp byte mới diễn ra khi `i_tx_valid && !o_tx_busy`).
2. **Kiểm chứng ModelSim (`<MSSV>_bai7_9.v` + `<MSSV>_tb_bai7_9.v`):** Thực thi bộ phát UART TX truyền liên tiếp 2 byte dữ liệu cá nhân, dùng Testbench tự giải mã khung bit để đối chiếu khớp 100%.

#### Bài 7.10: Bộ Xử lý Lệnh Theo Lô FIFO + FSMD + MCU ALU Quét 3 LED 7 đoạn
Kế thừa trực tiếp `mcu_batch_fifo_fsmd_top` trong `ex04_fsmd_mul_and_mcu_batch.v`:
1. **Làm trên giấy A4:** Vẽ sơ đồ khối toàn hệ thống gồm `sync_fifo` (12-bit × 8 ngăn), Control Path FSMD, Datapath MCU ALU và bảng chuyển trạng thái khi thực thi gói lệnh cá nhân theo MSSV.
2. **Kiểm chứng ModelSim (`<MSSV>_bai7_10.v` + `<MSSV>_tb_bai7_10.v`):** Nạp hàng loạt 6 lệnh liên tiếp vào FIFO, kiểm tra hệ thống tự động rút và thực thi lần lượt từng lệnh, đối chiếu hiển thị LED 7 đoạn ở cả chế độ Hex và BCD (kể cả trường hợp chia cho 0 báo lỗi `"Err"`), đạt `0 Errors, 0 Warnings`.

---

### Chuỗi Bài tập Điều khiển Đường ống (Nối tiếp Chuỗi MCU ALU — Mục 7.8)

#### Bài 7.11 (P1 — Nâng cao / Tùy chọn · 60 phút): Đường ống MCU ALU + Cắt tầng Double Dabble (3–4 tầng) và Phân tích $f_{\max}$
*(Điều kiện tiên quyết: hoàn thành Mục 7.8; người học cần mã nền có thể dùng khung tham chiếu do giảng viên cung cấp cho chuỗi P1–P4).*
Kế thừa `mcu_alu_4b_beh` và `bin8_to_bcd_beh` (Double Dabble 8 vòng lặp ở Chương 5 — ví dụ lý tưởng để cắt đường tổ hợp dài thành đường ống):
1. **Làm trên giấy A4:** Cho độ trễ tổ hợp từng khối là $T_{\text{load}} = 2.0\text{ ns}$, $T_{\text{alu}} = (4.5 + 0.5 \cdot (D_0 \bmod 4))\text{ ns}$, toàn bộ 8 bước Double Dabble là $T_{\text{bcd,8}} = 6.4\text{ ns}$ (mỗi bước $0.8\text{ ns}$), và $T_{\text{cq}} + T_{\text{setup}} = 1.0\text{ ns}$. Tính tay $f_{\max}$ cho 3 cấu hình: (a) 1 tầng gộp thuần tổ hợp, (b) 3 tầng (*Nạp toán hạng → ALU → Double Dabble 8 bước*), và (c) 4 tầng (*Nạp → ALU → Double Dabble 4 bước đầu → Double Dabble 4 bước sau*), cùng tổng số chu kỳ xử lý lô $N = 20$ gói.
2. **Kiểm chứng ModelSim (`<MSSV>_bai7_11.v` + `<MSSV>_tb_bai7_11.v`):** Thiết kế đường ống 4 tầng (cắt 8 vòng lặp Double Dabble thành 2 tầng × 4 bước) chỉ Reset bit `valid` (không Reset thanh ghi dữ liệu), kèm tín hiệu sideband `i_bcd_mode` đi song song. Nạp 16 gói liên tiếp, đo độ trễ ($L = 4$ chu kỳ) và thông lượng trạng thái ổn định ($1$ gói/chu kỳ).

#### Bài 7.12 (P2 — Nâng cao / Tùy chọn · 60 phút): Nâng cấp Global Stall sang Bắt tay `valid`/`ready` nối Phía nhận Chậm `ST_HOLD`
1. Bổ sung trước tiên tín hiệu `i_global_en` (Global Stall) cho đường ống 3 tầng ở Bài 7.11, sau đó nâng cấp sang giao thức bắt tay `valid`/`ready` dùng module `pipe_stage` (Mục 7.8.3).
2. Ghép ngõ ra của đường ống vào khối phía nhận chậm mô phỏng trạng thái `ST_HOLD` (chỉ bật `i_ready = 1` mỗi $H = 2 + (D_1 \bmod 3)$ chu kỳ một lần).
3. Chứng minh trên dạng sóng ModelSim rằng phiên bản `valid`/`ready` tự động nén bỏ *Bubble* hiệu quả hơn Global Stall và giữ dữ liệu ngõ ra bất biến khi `o_valid == 1, i_ready == 0`.

#### Bài 7.13 (P3 — Nâng cao / Tùy chọn · 60 phút): Chèn `skid_buffer` và Kiểm chứng bằng Scoreboard với Back-Pressure Ngẫu nhiên
Kế thừa `ex05_pipeline_control.v`:
1. Thay tầng cuối của đường ống 3 tầng bằng `skid_buffer` (2 ô nhớ, `o_ready = ~r_skid_valid`) để ngắt hoàn toàn đường tổ hợp `ready`.
2. Xây dựng Testbench `<MSSV>_tb_bai7_13.v` chứa **Scoreboard hàng đợi FIFO** với seed cá nhân `32'h<MSSV>`, sinh ngẫu nhiên cả `i_valid` lẫn `i_ready` trong tối thiểu 200 chu kỳ (tối thiểu 80 giao dịch).
3. Kiểm chứng tự động 3 tiêu chí: (a) không mất gói (`tx == rx`), (b) không trùng gói và đúng thứ tự, (c) bất biến ổn định `o_valid`/`o_data` trong mọi chu kỳ bị nghẽn (`err_cnt == 0`).

#### Bài 7.14 (P4 — Nâng cao / Tùy chọn · 45 phút): Xóa Đường ống Có chọn lọc (*Flush*) tại Tầng Cá nhân hóa theo MSSV
1. Xác định vị trí tầng kích hoạt Flush cá nhân: $S_{\text{fl}} = 1 + (D_2 \bmod 3) \in \{1, 2, 3\}$ (khi `i_flush = 1`, chỉ xóa các tầng từ tầng $1$ đến tầng $S_{\text{fl}}$, giữ nguyên các gói đã đi qua tầng $S_{\text{fl}}$ để hoàn tất ra ngõ ra — mô phỏng cơ chế xóa lệnh rẽ nhánh sai của CPU mà không hủy lệnh cũ hơn).
2. Cài đặt và viết Testbench kiểm chứng ít nhất 3 đợt `i_flush` xảy ra khi đường ống đang đầy và khi đang bị nghẽn `i_ready = 0`, bảo đảm chỉ đúng các gói ở tầng $\le S_{\text{fl}}$ bị xóa sạch.

#### Bài 7.15 (P5 — Nâng cao): CPU 3 tầng có Xung đột RAW — So sánh Stall và Forwarding
1. Thiết kế lõi Datapath 3 tầng tối giản (`IF/ID` → `EX` ALU 4 lệnh `ADD/SUB/AND/XOR` → `WB` Register File 8 thanh ghi 8-bit, với `R0 = 0`).
2. Cài đặt hai phiên bản: (a) **Stall-only** (chèn 1 *Bubble* khi phát hiện `rs1 == ex_rd` hoặc `rs2 == ex_rd`), và (b) **Forwarding** (thêm MUX rẽ tắt từ ngõ ra `EX/WB` về đầu vào ALU).
3. Chạy cùng một chương trình kiểm thử 10 lệnh có ít nhất 4 phụ thuộc RAW (cá nhân hóa toán hạng khởi tạo theo $D_2, D_1, D_0$), đo và so sánh tổng số chu kỳ thực thi (CPI) giữa hai phiên bản.

---

### Phần C: Câu hỏi Phân tích mã nguồn và Suy luận Dạng sóng

#### Câu C7.1: Phân tích Kỹ thuật Registered Output và Cô lập Đường tới hạn *(Bắt buộc — 25 phút)*
Cho đoạn mã FSM sau:
```verilog
module fsm_timing_analysis (
    input  wire i_clk, i_rst_n, i_req,
    input  wire [7:0] i_data_a, i_data_b,
    output reg  [7:0] o_result
);
    localparam S_IDLE = 1'b0, S_BUSY = 1'b1;
    reg r_state, r_next_state;

    always @(posedge i_clk or negedge i_rst_n) begin
        if (!i_rst_n) r_state <= S_IDLE;
        else          r_state <= r_next_state;
    end

    always @(*) begin
        r_next_state = S_IDLE;
        case (r_state)
            S_IDLE: r_next_state = (i_req) ? S_BUSY : S_IDLE;
            S_BUSY: r_next_state = S_IDLE;
        endcase
    end

    // Ngõ ra kiểu Mealy thuần túy
    always @(*) begin
        if (r_state == S_BUSY && i_req)
            o_result = i_data_a * i_data_b; // Mạch nhân tổ hợp nằm trên đường ngõ ra
        else
            o_result = 8'h00;
    end
endmodule
```
1. Phân tích đường định thời tới hạn (Critical Path) của tín hiệu `o_result` khi ghép nối module trên với một khối xử lý tiếp theo.
2. Chỉ ra rủi ro về xung nhiễu (Glitch) và tần số hoạt động cực đại $F_{\max}$.
3. Viết lại khối logic ngõ ra theo kỹ thuật **Registered Output FSM** để tách đường định thời của khối phía sau khỏi bộ nhân; đồng thời giải thích vì sao Flip-Flop ngõ ra chỉ tách đường phía sau nó chứ **chưa làm giảm độ trễ nội bộ `i_data → bộ nhân → FF`**, và cần áp dụng kỹ thuật gì (liên hệ Mục 7.8) nếu muốn tăng $f_{\max}$ của chính bộ nhân này.

#### Câu C7.2: Suy luận Giản đồ thời gian Con trỏ FIFO khi Quay vòng *(Bắt buộc — 25 phút)*
Xét một bộ đệm Synchronous FIFO sâu 4 ngăn ($W = 2$, con trỏ 3 bit `[2:0]`). Ban đầu hệ thống vừa Reset, `r_wr_ptr = 3'b000`, `r_rd_ptr = 3'b000`.
1. Lập bảng theo dõi giá trị của `r_wr_ptr`, `r_rd_ptr`, `o_empty`, `o_full`, và `o_count` qua chuỗi 8 thao tác liên tiếp:
   - Thao tác 1–3: Ghi liên tiếp 3 phần tử `D0, D1, D2`.
   - Thao tác 4: Đọc 1 phần tử ra ngoài.
   - Thao tác 5–6: Ghi thêm 2 phần tử `D3, D4`.
   - Thao tác 7: Ghi cố gắng thêm 1 phần tử `D5` (khi FIFO đã đầy).
   - Thao tác 8: Đọc liên tiếp 4 phần tử cho đến khi rỗng.
2. Giải thích cơ chế phép trừ **số học không dấu modulo** $2^{W+1}$ (với $W = 2 \Rightarrow \bmod 8$) khi con trỏ ghi chuyển từ `3'b011` sang `3'b100` (vượt ngưỡng quay vòng) mà biểu thức `o_count = r_wr_ptr - r_rd_ptr` vẫn cho kết quả chính xác số phần tử trong hàng đợi.

#### Câu C7.3: Phân tích Giản đồ Bắt tay `valid`/`ready`, Phát hiện Vi phạm Giao thức và Tính Thông lượng *(Nâng cao — 30 phút)*
Xét chuỗi quan sát tại cạnh lên xung nhịp từ chu kỳ $C_1$ đến $C_8$ trên một giao diện `valid`/`ready` 8-bit:

| Chu kỳ | $C_1$ | $C_2$ | $C_3$ | $C_4$ | $C_5$ | $C_6$ | $C_7$ | $C_8$ |
| :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| `valid` | `1` | `1` | `1` | `1` | `0` | `1` | `1` | `1` |
| `ready` | `1` | `0` | `0` | `1` | `1` | `0` | `1` | `1` |
| `data`  | `0x10` | `0x20` | `0x25` | `0x25` | `0x00` | `0x30` | `0x30` | `0x40` |

1. Vẽ giản đồ thời gian của `clk`, `valid`, `ready`, `data` qua 8 chu kỳ trên và đánh dấu chính xác những chu kỳ nào xảy ra **giao dịch hợp lệ (*Transfer / Fire*)**.
2. Chỉ ra **vi phạm giao thức** xảy ra trong chuỗi trên (tại chu kỳ nào, vi phạm luật nào trong 3 luật `valid`/`ready`, và hậu quả là gói dữ liệu nào bị mất?).
3. Nếu sửa đúng vi phạm và nối đường ống 3 tầng hoạt động ở tần số $f_{\text{clk}} = 100\text{ MHz}$ với nguồn luôn có dữ liệu (`i_valid = 1`) nhưng phía nhận chỉ mở `i_ready = 1` theo chu kỳ làm việc **50% (*duty cycle 50%*, luân phiên 1 nhịp mở – 1 nhịp khóa)**, hãy tính **thông lượng thực tế** (đơn vị: triệu giao dịch/giây — MT/s) ở trạng thái ổn định.
