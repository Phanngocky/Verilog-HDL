# Bài tập Chương 9. Nguyên tắc Tổng hợp RTL, Định thời Cơ bản (STA) & Cầu nối SystemVerilog

> **Nguồn trích xuất:** Phần Bài tập từ [Chương 9 (`THEORY/chuong-09-nguyen-tac-tong-hop-rtl-timing-va-sv.md`)](../THEORY/chuong-09-nguyen-tac-tong-hop-rtl-timing-va-sv.md)  
> **Mã nguồn mẫu & kịch bản mô phỏng:** [`src/ch09/`](../src/ch09/) · **Tra cứu nhanh:** [Phụ lục A](../THEORY/phu-luc-a-bang-tra-cuu-nhanh-verilog-2001.md) · [Phụ lục C (ModelSim)](../THEORY/phu-luc-c-huong-dan-modelsim-va-danh-muc-ma-nguon.md)

---

## 9.10. Bài tập và Thực hành Kiểm chứng trên ModelSim

### Quy định chung
Mọi bài tập dưới đây tiếp tục **gắn tham số theo 3 chữ số cuối của Mã số cá nhân (MSSV)**:
- Gọi 3 chữ số cuối MSSV lần lượt là $D_2, D_1, D_0$ (ví dụ MSSV mẫu giả định `2000123` thì $D_2 = 1, D_1 = 2, D_0 = 3$).
- Chuỗi định danh bắt buộc in ngay đầu phiên mô phỏng trong mọi Testbench: `ID_TAG = "<MSSV>_<HoTenKhongDau>"`.
- Mọi tệp thiết kế Verilog-2001/2005 **bắt buộc bọc bởi `` `default_nettype none `` ở đầu tệp và `` `default_nettype wire `` ở cuối tệp**, biên dịch bằng `vlog -vlog01compat -lint` đạt `Errors: 0, Warnings: 0`, Testbench dùng `$timeformat(-9, 0, " ns", 7);` theo quy ước Phụ lục C và tự kiểm tra bằng `err_cnt` với toán tử `!==`.

---

### Phần A: Bài tập Cốt lõi (Bắt buộc)

#### Bài 9.1: Tính toán Setup/Hold STA và Tối ưu PPA Dịch bit *(Bắt buộc — 45 phút)*
1. **Làm trên giấy A4:** Một đường dẫn Register-to-Register có các thông số giả định minh họa: $T_{cq} = 0{,}6\text{ ns}$, $T_{cq,\min} = 0{,}4\text{ ns}$, $T_{su} = 0{,}5\text{ ns}$, $T_h = 0{,}3 + 0{,}1 \times (D_0 \bmod 3)\text{ ns}$, đường tổ hợp gồm $(4 + (D_1 \bmod 3))$ tầng cổng nối tiếp với trễ mỗi tầng là $1{,}2\text{ ns}$ (trễ tối thiểu mỗi tầng $0{,}2\text{ ns}$), độ lệch clock $T_{\text{skew}} = +0{,}2\text{ ns}$.
   - Tính chu kỳ tối thiểu $T_{\text{clk},\min}$ và tần số cực đại $f_{\max}$ ($\text{MHz}$).
   - Kiểm tra điều kiện Hold ở cấu hình trên; sau đó xét thêm **biến thể đường dẫn ngắn** ($T_{\text{comb},\min} = 0{,}2\text{ ns}$, $T_{\text{skew}} = +0{,}9\text{ ns}$): mạch có bị vi phạm Hold không? Tính Hold Slack và giải thích vì sao không thể sửa lỗi Hold bằng cách giảm tần số clock.
2. **Kiểm chứng ModelSim (`<MSSV>_bai9_1.v` + `<MSSV>_tb_bai9_1.v`):** Viết module tính ngõ ra **11-bit không dấu `o_y[10:0]`** với $y = x \times (4 + (D_0 \bmod 2) \times 4)$ hoàn toàn bằng **dịch bit thuần túy không dùng phép `*`** (`x` rộng 8-bit `0..255`), kiểm chứng trên toàn bộ 256 giá trị (`0 Errors, 0 Warnings`).

#### Bài 9.2: Phát hiện và Sửa 5 Lỗi IC Design Guidelines *(Bắt buộc — 40 phút)*
Cho đoạn mã `bai9_2_bug.v` chứa **5 lỗi quy chuẩn thiết kế vi mạch** sau:
```verilog
module bai9_2_bug(input i_clk, i_rst_n, i_en, input [7:0] i_a, input signed [7:0] i_b,
                  output reg [15:0] o_p, output reg [7:0] o_q);
    wire gclk = i_clk & i_en;
    integer idx;
    always @(posedge gclk or negedge i_rst_n) begin
        if (!i_rst_n) o_q <= 8'd0;
        else          o_q <= i_a;
    end
    always @(posedge i_clk) begin
        o_p <= i_a * i_b;
    end
    always @(*) begin
        idx = i_a + 1;
    end
endmodule
```
1. **Làm trên giấy A4:** Tìm, khoanh tròn và giải thích cơ chế của đủ **5 lỗi** trong đoạn mã trên (thuộc các nhóm: chỉ thị bảo vệ dây, điều khiển xung nhịp, trộn toán hạng có dấu/không dấu, biến 32-bit thừa, và khởi tạo Reset cho thanh ghi).
2. **Kiểm chứng ModelSim (`<MSSV>_bai9_2.v` + `<MSSV>_tb_bai9_2.v`):** Viết lại hoàn chỉnh theo chuẩn IC Design (có kiểm chứng trường hợp `i_b < 0` để xác nhận đúng dấu âm), đạt `0 Errors, 0 Warnings`.

#### Bài 9.3: Chuyển đổi Phép nhân và Chia sang Dịch bit PPA *(Bắt buộc — 40 phút)*
1. Thiết kế bộ tính tỉ lệ ngõ ra **12-bit không dấu `o_y[11:0]`** với ngõ vào 8-bit không dấu `i_x[7:0]`: tính $Y = 5 \cdot X + \lfloor X / 4 \rfloor$ (nếu $D_0$ chẵn) hoặc $Y = 9 \cdot X - \lfloor X / 2 \rfloor$ (nếu $D_0$ lẻ) chỉ dùng dịch bit `<<`, `>>` (lưu ý `i_x >> 2` bỏ 2 bit thấp cho $\lfloor X/4 \rfloor$, `i_x >> 1` bỏ 1 bit thấp cho $\lfloor X/2 \rfloor$) và phép cộng/trừ, không dùng toán tử `*` và `/`.
2. Kiểm chứng tự động toàn bộ 256 giá trị `X = 0..255` đối chiếu với biểu thức tham chiếu trong Testbench (`PASS`).

#### Bài 9.4: Thiết kế Pipeline 3 tầng cho Biểu thức Số học *(Bắt buộc — 60 phút)*
1. Dựa trên kiến trúc `mac_2stage_pipe` trình bày ở **Mục 9.3.1**, thiết kế bộ tính $Y = w_0 x_0 + w_1 x_1 + w_2 x_2 + w_3 x_3$ (toán hạng 8-bit không dấu, ngõ ra `o_y[17:0]`) thành kiến trúc 3 tầng Pipeline (`S1: nhân 4 cặp → S2: cộng 2 cặp → S3: cộng tổng cuối`).
2. Chứng minh trên Testbench rằng độ trễ đúng 3 chu kỳ và thông lượng đạt 1 mẫu / chu kỳ khi nạp liên tục 16 vector.

#### Bài 9.5: Kiểm chứng Mạch Đồng bộ CDC 2-FF & Quy tắc Độ rộng Xung
1. Kế thừa `sync_2ff_cdc` (đã gắn thuộc tính bảo vệ cho cả 2 FF) và `pulse_cdc_toggle` trong `ex02_ic_guidelines_and_cdc.v`, thiết kế testbench chạy hai cặp tần số bất đồng bộ: truyền từ miền chậm ($23 + D_0\text{ ns}$) sang miền nhanh ($10\text{ ns}$) và ngược lại.
2. Xác nhận đếm đủ `10/10` xung truyền qua biên giới clock an toàn (`PASS`), đồng thời giải thích vì sao xung đơn 1 chu kỳ ở miền nhanh (`10 ns`) không thể đưa trực tiếp vào `sync_2ff_cdc` sang miền chậm (vi phạm quy tắc độ rộng xung nguồn $\ge 1{,}5\text{–}2\,T_{\text{clk,dst}}$) mà phải đi qua `pulse_cdc_toggle`.

---

### Phần B: Bài tập Nâng cao (Khuyến khích)

#### Bài 9.6: Resource Sharing cho Cụm So sánh và Cộng/Trừ
1. Cho yêu cầu `if (i_mode == 2'b00) y = a + b; else if (i_mode == 2'b01) y = a - b; else if (i_mode == 2'b10) y = c + d; else y = c - d;`. Viết lại dùng duy nhất một bộ cộng/trừ bù 2 kết hợp MUX chọn trước toán hạng.
2. Kiểm chứng đối chiếu với bản viết 4 nhánh `if-else` trên $100 + D_0$ tổ hợp ngẫu nhiên, xác nhận khớp 100%.

#### Bài 9.7: Bộ Nhân-Cộng Có dấu Bão hòa (Signed Saturating MAC) *(Nâng cao — 50 phút)*
1. Thiết kế bộ nhân-cộng có dấu bão hòa 8-bit: tính $S = \text{clamp}_{[-128..+127]}\bigl(((A \times B) \ggg s) + C\bigr)$ với $s = 3 + (D_1 \bmod 3)$ và $A, B, C$ là 8-bit có dấu *(chú ý ngoặc tường minh `((A * B) >>> s) + C` vì trong Verilog phép `+` có độ ưu tiên cao hơn phép dịch `>>>`!)*.
2. Kiểm chứng các trường hợp tràn dương (kẹp về `+127`), tràn âm (kẹp về `-128`) và giữ nguyên dấu âm ở phép dịch số học `>>>`.

#### Bài 9.8: Tối ưu Vị trí Đặt Thanh ghi Pipeline trên Đường truyền Dài
1. **Làm trên giấy A4:** Cho mạch có 4 khối tổ hợp nối tiếp có trễ: $T_1 = 4\text{ ns}$, $T_2 = (5 + D_0 \bmod 4)\text{ ns}$, $T_3 = 3\text{ ns}$, $T_4 = 4\text{ ns}$ ($T_{cq} = 0{,}5\text{ ns}$, $T_{su} = 0{,}5\text{ ns}$). Xác định vị trí tối ưu để chèn 1 tầng thanh ghi Pipeline sao cho $f_{\max}$ đạt cao nhất; tính % cải thiện $f_{\max}$.
2. **Kiểm chứng ModelSim (`<MSSV>_bai9_8.v` + `<MSSV>_tb_bai9_8.v`):** Cài đặt và đối chiếu kết quả giữa mạch 1 tầng và mạch 2 tầng Pipeline tối ưu.

#### Bài 9.9: Chuyển đổi Thiết kế sang Chuẩn SystemVerilog RTL (IEEE 1800)
1. **Làm trên giấy A4:** Viết lại mô-đun `fsm_101_moore` (Chương 7) sang SystemVerilog sử dụng đủ các cấu trúc: `logic`, `typedef enum logic [1:0]`, `always_ff`, `always_comb` và `unique case`.
2. **Kiểm chứng ModelSim (`<MSSV>_bai9_9.sv` + `<MSSV>_tb_bai9_9.sv`):** Biên dịch với cờ `vlog -sv -lint` (`0 Errors, 0 Warnings`) và kiểm chứng khớp kết quả trên chuỗi bit cá nhân.

#### Bài 9.10: Thiết kế Hệ thống Capstone MCU Đa miền Xung nhịp CDC *(Nâng cao)*
Kế thừa trực tiếp `mcu_cdc_pipe_top` trong `ex03_mcu_pipeline_and_cdc_top.v`:
1. **Làm trên giấy A4:** Vẽ và giải thích kiến trúc toàn hệ thống: Miền Host chậm (`i_clk_host`), khối giữ lệnh và Toggle CDC Handshake, miền xử lý nhanh (`i_clk_sys`), khối MCU ALU Tuần tự quét 3 LED 7 đoạn.
2. **Kiểm chứng ModelSim (`<MSSV>_bai9_10.v` + `<MSSV>_tb_bai9_10.v`):** Thiết lập hai xung nhịp lệch pha có chu kỳ không nguyên ($21 + 2 \times (D_0 \bmod 5)\text{ ns}$ và $10\text{ ns}$), gửi 6 lệnh cá nhân hóa qua biên giới CDC, đạt `0 Errors, 0 Warnings`.
3. **Tiêu chí đánh giá Capstone:** Đúng chức năng · Đúng kiến trúc · Đúng định thời · Tính đúng đắn CDC · Khả năng kiểm chứng · Giải thích được kết quả tổng hợp.

---

### Phần C: Câu hỏi Phân tích mã nguồn và Suy luận Dạng sóng

#### Câu C9.1: Phân tích Định thời Tĩnh STA khi có Lệch pha Xung nhịp (Clock Skew) *(Bắt buộc — 25 phút)*
Cho một đường dẫn Register-to-Register có thông số: $T_{cq} = 0{,}8\text{ ns}$, $T_{\text{comb}} = 3{,}2\text{ ns}$, $T_{su} = 0{,}4\text{ ns}$, $T_h = 0{,}3\text{ ns}$, $T_{cq,\min} = 0{,}5\text{ ns}$, $T_{\text{comb},\min} = 0{,}6\text{ ns}$.
1. Tính chu kỳ xung nhịp tối thiểu $T_{\text{clk},\min}$ và Hold Slack khi $T_{\text{skew}} = 0\text{ ns}$.
2. Giả sử do thiết kế cây xung nhịp không cân bằng, $T_{\text{skew}} = +0{,}5\text{ ns}$ (xung clock đến Flip-Flop đích trễ hơn Flip-Flop nguồn $0{,}5\text{ ns}$):
   - Tần số tối đa $f_{\max}$ tăng hay giảm? Tính giá trị mới của $f_{\max}$.
   - Đường dẫn có bị vi phạm Hold không? Tính Hold Slack mới và nêu kết luận.
3. Nếu độ lệch xung nhịp tăng lên $T_{\text{skew}} = +1{,}0\text{ ns}$, đường dẫn có bị vi phạm Hold không? Tính Hold Slack và nêu biện pháp khắc phục.

#### Câu C9.2: Suy luận Giản đồ thời gian Bắt tay Toggle CDC Handshake *(Nâng cao — Tùy chọn · 30 phút)*
Xét giao thức Toggle CDC Handshake giữa miền Host ($37\text{ MHz}$) và miền Lõi ($100\text{ MHz}$):
1. Vẽ giản đồ thời gian chi tiết thể hiện các tín hiệu: `i_clk_host`, `i_clk_sys`, `r_host_cmd_hold[11:0]`, `r_req_toggle`, `r_req_toggle_sync` (sau 2-FF), xung phát hiện cạnh `w_req_pulse`, `r_ack_toggle`, `r_ack_toggle_sync`, và cờ `o_host_busy`.
2. Phân tích vùng an toàn dữ liệu trên bus `r_host_cmd_hold`: chỉ rõ **ba điều kiện đồng thời** giúp miền Lõi hệ thống đọc được bus đa bit an toàn không gặp lỗi Bit Skew, đồng thời giải thích bản chất xác suất của hiện tượng Metastability trên đường đồng bộ cờ điều khiển.
