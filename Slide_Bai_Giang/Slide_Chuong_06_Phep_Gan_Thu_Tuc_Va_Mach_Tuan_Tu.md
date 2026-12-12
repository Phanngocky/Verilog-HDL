---
marp: true
theme: default
paginate: true
size: 16:9
header: "Thiết kế Hệ thống Số & Vi mạch với Verilog HDL | Chương 6"
footer: "GV: Phan Ngọc Kỳ — Chuẩn IEEE 1364-2001/2005 — Kit FPGA DE25-Standard (Intel Agilex 5)"
style: |
  section {
    font-family: 'Segoe UI', 'Calibri', sans-serif;
    background-color: #F8FAFC;
    color: #0F172A;
    font-size: 21px;
  }
  h1, h2, h3 {
    color: #0F2B46;
  }
  code {
    background-color: #E2E8F0;
    color: #0F172A;
    padding: 2px 5px;
    border-radius: 4px;
  }
  pre {
    background-color: #0F172A;
    color: #E2E8F0;
    border-radius: 8px;
    font-size: 15px;
  }
  table {
    font-size: 16px;
    width: 100%;
  }
  th {
    background-color: #0F2B46;
    color: #FFFFFF;
  }
---

<!-- _class: lead -->
# CHƯƠNG 6
## PHÉP GÁN THỦ TỤC (= VS <=) & THIẾT KẾ MẠCH TUẦN TỰ CHUẨN VI MẠCH

- **Giảng viên:** Phan Ngọc Kỳ
- **Học phần:** Thiết kế Hệ thống Số & Vi mạch với Verilog HDL
- **Chuẩn ngôn ngữ:** IEEE 1364-2001 / IEEE 1364-2005
- **Công cụ kiểm chứng & triển khai:** ModelSim 20.1, Intel Quartus Prime Pro, Kit DE25-Standard


---

## Chuẩn Đầu ra & Trọng tâm Chương 6

1. **Blocking vs Non-blocking:** Giải thích chính xác cơ chế thực thi của = và <= giữa vùng Active và NBA Update; thuộc 5 Nguyên tắc RTL chuẩn Cummings.
2. **Triệt tiêu 4 Lỗi RTL:** Nhận diện và loại bỏ Unintentional Latch, Combinational Loop, Multi-driver và rủi ro từ pragma full_case / parallel_case.
3. **Thư viện Phần tử Nhớ:** Viết chuẩn D-Latch, D-FF, D-FF có Enable (thay Gated Clock), T-FF và JK-FF chuẩn tổng hợp Verilog-2001.
4. **Chiến lược Reset 2-FF:** So sánh Sync Reset, Async Reset và thiết kế Cầu đồng bộ Reset 2-FF (Async-Assert, Sync-Release) chống Metastability.
5. **Khối Tuần tự & MCU ALU:** Xây dựng Shift Register đa năng, bộ đếm Modulo-N xuất o_tick, Edge Detector 2-FF và MCU ALU tuần tự quét 3 LED 7 đoạn.

---

## Luồng Thực thi Phép gán Chặn (=) và Không Chặn (<=)

![w:880 center](../Ly_Thuyet/assets/ch06/fig06_blocking_vs_nba_queue.png)

*Hình 6.0: Blocking cập nhật ngay trong vùng Active; Non-blocking tách pha đọc RHS (Active) và ghi đồng loạt LHS (NBA Update).*


> **Cơ chế phản hồi cùng mốc t:** Sau khi vùng NBA Update cập nhật đồng loạt biến LHS, mọi mạch tổ hợp (assign / always @(*)) nhạy với biến đó được kích hoạt quay lại một vòng Active mới tại cùng mốc t.

---

## Bốn Vùng Sự kiện & Hiện tượng Race Condition khi Dùng (=) sai chỗ

![w:880 center](../Ly_Thuyet/assets/ch06/fig06_01_event_queue_blocking_vs_nba.png)

*Hình 6.1: Hai khối always @(posedge i_clk) dùng Blocking (=) gây Race Condition; chuyển sang Non-blocking (<=) đảm bảo đúng thanh ghi dịch 2 tầng.*


> **Bản chất của Race Condition:** Chuẩn IEEE 1364 KHÔNG quy định khối always nào chạy trước trong cùng vùng Active — dùng (=) giữa hai khối đồng bộ làm kết quả phụ thuộc ngẫu nhiên vào trình mô phỏng!

---

## Đối chiếu Phần cứng Tổng hợp: Blocking (=) vs Non-blocking (<=)

### Kết quả tổng hợp 2 tầng thanh ghi dịch

- **Mã Blocking sai chuẩn:** o_q1 = i_d; o_q2 = o_q1; → Công cụ tổng hợp nối cả 2 chân D của FF1 và FF2 chung vào i_d, o_q2 mất độ trễ 1 chu kỳ.
- **Mã Non-blocking chuẩn:** o_q1 <= i_d; o_q2 <= o_q1; → Ngõ ra o_q1 nối đúng vào chân D của FF2, tạo chuẩn thanh ghi dịch 2 tầng.
- **Chú ý quan trọng:** Loại phần cứng (tổ hợp hay Flip-Flop) do danh sách độ nhạy quyết định; dấu = / <= quyết định thứ tự kết nối và sự tương khớp mô phỏng – phần cứng.

![w:640 center](../Ly_Thuyet/assets/ch06/fig06_03_nonblocking_rtl_schematic.png)
*Hình 6.3: Lược đồ tổng hợp chuẩn khi dùng Non-blocking (<=) — o_Q1 nối đúng vào chân D của tầng o_Q2.*

> **Phép hoán đổi thanh ghi (Swap):** Với Non-blocking, a <= b; b <= a; trong always @(posedge i_clk) hoán đổi sạch 2 thanh ghi mà không cần biến tạm!

---

## Năm Nguyên tắc Thiết kế RTL (Cummings, SNUG 2000)

| Nguyên tắc | Quy chuẩn Bắt buộc | Lý do Kỹ thuật |
| :--- | :--- | :--- |
| 1. Mạch tuần tự đồng bộ | Dùng phép gán Non-blocking (<=) trong always @(posedge i_clk). | Đảm bảo hành vi hai pha đọc–ghi đồng loạt, triệt tiêu Race Condition. |
| 2. Mạch chốt (D-Latch cố ý) | Dùng phép gán Non-blocking (<=) trong always @(i_en or i_d). | Giữ nhất quán hành vi ghi cập nhật ở pha NBA với các phần tử nhớ khác. |
| 3. Mạch tổ hợp | Dùng phép gán Blocking (=) trong always @(*). | Phản ánh lan truyền tức thời từ trên xuống cho biến trung gian tổ hợp. |
| 4. Không trộn = và <= | KHÔNG gán cùng loại hoặc trộn lẫn = và <= cho logic lẫn nhau trong một khối always. | Tránh rối loạn thứ tự đánh giá giữa pha Active và pha NBA. |
| 5. Một nguồn lái duy nhất | KHÔNG gán cùng một biến reg từ hai khối always độc lập. | Tránh lỗi đa nguồn lái (Multi-driver Contention) ra giá trị X và lỗi tổng hợp. |

> **Ghi nhớ thực hành:** Mạch tuần tự (posedge clk) → luôn <= ; Mạch tổ hợp (@(*)) → luôn = ; Một biến reg → chỉ 1 khối always duy nhất được phép gán!

---

## Phân biệt Mạch Tổ hợp Chuẩn, D-Latch Ngoài Ý muốn & D-FF có Enable

![w:880 center](../Ly_Thuyet/assets/ch06/fig06_06_unintentional_latch_vs_ff.png)

*Hình 6.6: Đối chiếu mã RTL và phần cứng suy diễn giữa mạch tổ hợp đủ nhánh, D-Latch ngoài ý muốn khi thiếu nhánh và D-FF có Enable chuẩn vi mạch.*


> **Ba lỗi kinh điển còn lại trong mục 6.4:** (1) Combinational Loop (w_osc = ~w_osc → lỗi vsim-3601); (2) Multi-driver (2 khối always lái cùng reg); (3) Pragma ẩn // synopsys full_case parallel_case gây lệch mô phỏng – tổng hợp (cấm dùng!).

---

## Chuẩn hóa D-FF có Enable, T-FF, JK-FF & Tiền đề Điều khiển valid

### ex02_rtl_pitfalls_and_ff_lib.v — Phần tử nhớ chuẩn tổng hợp

```verilog
// 1. D-FF co Enable chuan IC (FPGA map vao chan CE)
always @(posedge i_clk or negedge i_rst_n) begin
    if (!i_rst_n)      o_q <= 1'b0;
    else if (i_en)     o_q <= i_d;
end

// 2. T-FF dong bo (dao trang thai khi i_t == 1)
always @(posedge i_clk or negedge i_rst_n) begin
    if (!i_rst_n)      o_q <= 1'b0;
    else if (i_t)      o_q <= ~o_q;
end

// 3. JK-FF dong bo (00: giu, 01: reset, 10: set, 11: dao)
always @(posedge i_clk or negedge i_rst_n) begin
    if (!i_rst_n)      o_q <= 1'b0;
    else case ({i_j, i_k})
        2'b01: o_q <= 1'b0;
        2'b10: o_q <= 1'b1;
        2'b11: o_q <= ~o_q;
        default: o_q <= o_q;
    endcase
end
```

### Kỷ luật thiết kế thanh ghi đường ống (Mục 6.5.4)

- **Tách thanh ghi điều khiển và dữ liệu:** Trong đường ống tốc độ cao, bắt buộc Reset tín hiệu điều khiển (o_valid <= 1'b0;), KHÔNG nhất thiết Reset các bus dữ liệu rộng 32/64-bit.
- **Tiết kiệm diện tích & cây Reset:** Giảm tải fanout cho mạng phân phối Reset toàn chip và tối ưu tài nguyên LUT/FF trên FPGA.
- **Dùng Enable thay Gated Clock:** Trên FPGA ánh xạ trực tiếp vào chân Clock Enable (CE); trên ASIC bộ tổng hợp tự chèn ô ICG chuẩn bán dẫn.

> **Kết nối trực tiếp sang Chương 7:** Nguyên tắc 'chỉ Reset valid, không Reset data' là nền tảng cho bộ đệm đường ống (pipe_stage & skid_buffer) ở Mục 7.8.

---

## Ba Chiến lược Reset & Cầu Đồng bộ Reset 2-FF (Reset Bridge)

![w:880 center](../Ly_Thuyet/assets/ch06/fig06_07_reset_strategies_sync_async_bridge.png)

*Hình 6.7: So sánh Synchronous Reset, Asynchronous Reset và cấu trúc phần cứng Cầu đồng bộ Reset 2-FF (Async-Assert, Sync-Release).*


> **Lưu ý vật lý bán dẫn về Metastability:** Mạch 2-FF không thể loại bỏ hoàn toàn hiện tượng siêu ổn định về mặt lý thuyết mà tăng thời gian phân giải, giảm xác suất lỗi theo hàm mũ và cải thiện đáng kể MTBF (phụ thuộc tần số và công nghệ).

---

## Thanh ghi Dịch 4-bit, Bộ đếm Modulo-N Xuất o_tick & Phát hiện Cạnh 2-FF

![w:880 center](../Ly_Thuyet/assets/ch06/fig06_08_shift_reg_counter_edge_detect.png)

*Hình 6.8: Ba khối tuần tự nền tảng — Thanh ghi dịch SISO/SIPO, Bộ đếm Modulo-N tạo xung Enable 1 chu kỳ và Mạch phát hiện cạnh 2-FF.*


> **Nguyên tắc tạo nhịp chậm (Clock Enable Tick):** Không lấy ngõ ra bộ đếm làm xung Clock cho tầng sau! Dùng chung 1 xung nhịp hệ thống i_clk và nối xung o_tick (rộng 1 T_clk) vào chân Enable.

---

## MCU ALU Tuần tự có Thanh ghi Ngõ ra & Quét 3 LED 7 đoạn

### ex04_seq_mcu_alu_mux7seg.v — Kiến trúc tích hợp Chương 6

```verilog
// 1. Phat hien canh len nut thuc thi (1 chu ky T_clk)
edge_detector_2ff u_edge (
    .i_clk(i_clk), .i_rst_n(i_rst_n),
    .i_sig(i_exec_btn), .o_rise(w_exec_pulse), .o_fall()
);
// 2. Loi MCU ALU Behavioral (ke thua Chuong 5) + Chot Output Register
mcu_alu_4b_beh u_alu (.i_a(i_a), .i_b(i_b), .i_op(i_op), .o_res(w_alu_res), .o_err(w_alu_err));
always @(posedge i_clk or negedge i_rst_n) begin
    if (!i_rst_n) begin r_res <= 8'd0; r_err <= 1'b0; end
    else if (w_exec_pulse) begin r_res <= w_alu_res; r_err <= w_alu_err; end
end
// 3. Chia nhip bang xung o_tick quet luan phien 3 LED 7 doan
counter_updn_mod_n #(.MOD_N(SCAN_DIV)) u_scan_div (..., .o_tick(w_scan_tick));
// 4. Double Dabble (Ch.5) -> MUX 3:1 chon tram / chuc / don vi -> 1 bo giai ma 7 doan
```

### Bước nhảy vọt kiến trúc so với Chương 5

- **Chống lan truyền Glitch:** Thanh ghi r_res chỉ chốt kết quả ALU sạch khi nhấn nút i_exec_btn.
- **Tiết kiệm 3× chân I/O (Time-Division Multiplexing):** Chỉ cần 1 bộ giải mã 7 đoạn + 3 chân chọn chữ số o_digit_sel[2:0] thay vì 21 chân rời.
- **Một miền xung nhịp duy nhất:** Bộ đếm quét dùng o_tick vào Enable, không tạo xung nhịp chia logic.
- **Kế thừa trực tiếp sang Chương 7, 8, 9:** Lõi mcu_alu_seq_scan_top này sẽ gắn FIFO + FSMD (Ch.7), Self-Checking TB (Ch.8) và CDC đa clock (Ch.9).

> **Kiểm chứng ModelSim:** Chạy do run_all_ch06.do — toàn bộ 4 bộ ví dụ biên dịch 0 Errors, 0 Warnings và vượt qua 100% kiểm thử tự động.

---

## Sáu Nguyên tắc Cốt lõi Chương 6

1. **Tuần tự <=, Tổ hợp =:** Quy ước chuẩn: Non-blocking (<=) cho always @(posedge i_clk), Blocking (=) cho always @(*).
2. **Một nguồn lái duy nhất:** Mỗi biến reg chỉ được gán trong một khối always duy nhất để loại bỏ Multi-driver.
3. **Loại bỏ Latch & Pragma:** Viết đủ nhánh / gán mặc định đầu khối @(*); tránh dùng pragma full_case / parallel_case (dùng unique/priority case ở SV).
4. **Reset Bridge 2-FF:** Kích Reset bất đồng bộ tức thì, nhả Reset đồng bộ qua 2 tầng FF để tăng mạnh độ tin cậy MTBF.
5. **Enable thay Gated Clock:** Dùng chung 1 cây clock i_clk toàn cục và điều khiển nhịp chậm bằng xung o_tick nối chân Enable.
6. **Tư duy Thanh ghi hóa:** Chốt kết quả khối tổ hợp qua Output Register để cắt đường tới hạn và chống lan truyền Glitch.

---

## Thảo luận trên Lớp & Hệ thống Bài tập Chương 6

### Câu hỏi thảo luận nhanh tại lớp

- **Thảo luận 1:** So sánh hai khối always @(posedge i_clk) dùng `=` với hai khối dùng `<=` khi nối tầng `o_q2` nhận từ `o_q1`. Vì sao lỗi Race Condition rất nguy hiểm?
- **Thảo luận 2:** Tại sao trên FPGA không được dùng bit MSB của bộ đếm làm chân Clock cho khối quét LED mà phải xuất xung `o_tick` rộng 1 chu kỳ vào chân Enable?
- **Thảo luận 3:** Trong Reset Bridge 2-FF, chuyện gì xảy ra nếu chân D của FF1 nối 1'b0 thay vì 1'b1?

### Hệ thống Bài tập Về nhà

- **Tài liệu tách riêng:** Xem đầy đủ 12 bài tại Bai_Tap/Bai_Tap_Chuong_06.md.
- **Phần A — Cốt lõi (Bài 6.1 – 6.6):** Thực nghiệm Blocking vs Non-blocking, sửa 4 lỗi RTL kinh điển, thư viện D-FF/T-FF/JK-FF, Cầu Reset Bridge 2-FF, Thanh ghi dịch đa năng & Bộ đếm Modulo-N.
- **Phần B — Nâng cao (Bài 6.7 – 6.12):** Mạch phát hiện cạnh 3-FF cho nút nhấn bất đồng bộ, mạch tạo xung PWM số, đồng hồ bấm giờ dùng tick, và phân tích định thời Recovery/Removal khi nhả Reset.

> **Yêu cầu nộp bài & kiểm chứng:** Biên dịch sạch vlog -vlog01compat -lint đạt 0 Errors, 0 Warnings; chạy tự động bằng kịch bản .do và đính kèm ảnh dạng sóng ModelSim.
