---
marp: true
theme: default
paginate: true
size: 16:9
header: "Thiết kế Hệ thống Số & Vi mạch với Verilog HDL | Chương 9"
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
# CHƯƠNG 9
## NGUYÊN TẮC TỔNG HỢP RTL, ĐỊNH THỜI CƠ BẢN (STA) & CẦU NỐI SYSTEMVERILOG

- **Giảng viên:** Phan Ngọc Kỳ
- **Học phần:** Thiết kế Hệ thống Số & Vi mạch với Verilog HDL
- **Chuẩn ngôn ngữ:** IEEE 1364-2001 / IEEE 1364-2005
- **Công cụ kiểm chứng & triển khai:** ModelSim 20.1, Intel Quartus Prime Pro, Kit DE25-Standard


---

## Chuẩn Đầu ra & Trọng tâm Chương 9

1. **Tư duy PPA:** Đánh giá chi phí Diện tích (Area), Hiệu năng (Performance) và Công suất (Power) của từng phép toán RTL khi tổng hợp.
2. **Định thời STA Basics:** Vận dụng hai bất đẳng thức Setup và Hold để tính tần số cực đại f_max và chọn đúng biện pháp khắc phục từng loại vi phạm.
3. **Pipelining & Sharing:** Chèn thanh ghi đường ống cắt đường tới hạn để tăng f_max, và chia sẻ phần tử tính toán qua MUX để giảm diện tích chip.
4. **Xung nhịp & CDC 2-FF:** Tuân thủ kỷ luật cấm Gated Clock thủ công; thiết kế bộ đồng bộ 2-FF CDC và Toggle Handshake an toàn giữa hai miền xung nhịp.
5. **Cầu nối SystemVerilog:** Nắm lộ trình chuyển tiếp từ Verilog-2001 sang IEEE 1800 (logic, always_comb, always_ff, enum, interface) và dự án MCU CDC Capstone.

---

## Chi phí Phần cứng của Các Phép toán & Kỷ luật Độ rộng Bus

![w:880 center](../Ly_Thuyet/assets/ch09/fig09_01_rtl_to_hardware_ppa.png)

*Hình 9.1: So sánh chi phí tổng hợp của dịch bit hằng, nhân biến, chia hằng bất kỳ và khai báo biến đếm integer 32-bit.*


> **Lưu ý sắc thái tối ưu hóa hiện đại:** Dịch bit hằng 2^k tốn 0 cổng logic nhưng trên silicon thực vẫn có trễ đi dây (interconnect delay); bộ tổng hợp có thể tỉa bit thừa (bit pruning), song khai báo đúng độ rộng reg [3:0] vẫn là kỷ luật bắt buộc.

---

## Đường dẫn Register-to-Register & Bất đẳng thức Setup / Hold

![w:880 center](../Ly_Thuyet/assets/ch09/fig09_02_sta_setup_hold_timing.png)

*Hình 9.2: Hai ràng buộc định thời cơ bản giữa Launch FF và Capture FF — Setup giới hạn f_max, còn Hold độc lập hoàn toàn với chu kỳ T_clk.*


> **Sự khác biệt sống còn giữa Setup và Hold:** Vi phạm Setup có thể tạm chạy bằng cách hạ tần số xung nhịp; vi phạm Hold KHÔNG THỂ SỬA bằng cách giảm tần số — chip ASIC bị lỗi Hold sẽ hỏng vĩnh viễn ở mọi tần số!

---

## Thực hành Tính Tần số Cực đại f_max và Kiểm tra Biên độ Hold

### Thông số Đường dẫn & Kiểm tra SETUP

- **Thông số (mô hình ns):** T_cq = 0.6 ns (min 0.4 ns), T_comb = 4.8 ns (min 0.8 ns), T_su = 0.5 ns, T_h = 0.3 ns, T_skew = +0.2 ns.
- **Chu kỳ tối thiểu:** T_clk,min = 0.6 + 4.8 + 0.5 − 0.2 = 5.7 ns.
- **Tần số tối đa:** f_max = 1 / 5.7 ns ≈ 175.4 MHz.
- **Setup Slack ở 100 MHz (T = 10 ns):** Slack = 10 − 5.7 = +4.3 ns (ĐẠT rộng rãi).

### Kiểm tra HOLD & Độ nhạy Clock Skew

- **Đường ngắn nhất:** T_arrival,min = T_cq,min + T_comb,min = 0.4 + 0.8 = 1.2 ns.
- **Yêu cầu Hold:** T_required = T_h + T_skew = 0.3 + 0.2 = 0.5 ns.
- **Hold Slack:** 1.2 − 0.5 = +0.7 ns ≥ 0 (ĐẠT an toàn).
- **Tác động của T_skew dương:** Có lợi cho Setup (tăng f_max), nhưng bất lợi cho Hold (thu hẹp biên độ giữ)!

> **Cân bằng kỹ thuật:** Với T_skew = t_clk(FF2) − t_clk(FF1): muốn tăng f_max vượt 250 MHz cần cắt đôi T_comb bằng Pipelining; nếu T_skew = +1.0 ns trên đường ngắn 0.4 ns thì Hold Slack = −0.5 ns (vi phạm!).

---

## Pipelining (Cắt Đường tới hạn tăng f_max) & Resource Sharing

![w:880 center](../Ly_Thuyet/assets/ch09/fig09_03_pipelining_and_sharing.png)

*Hình 9.3: Chèn thanh ghi FF Pipe nâng f_max từ ~100 MHz lên ~166 MHz (đổi 1 chu kỳ Latency); đặt MUX trước khối tính toán (hiệu quả diện tích rõ nhất cho Bộ nhân / DSP).*


> **Lưu ý đánh đổi PPA thực tế trên FPGA:** Pipelining tăng f_max nhưng tăng Latency & FF; Resource Sharing một bộ cộng nhỏ trên FPGA ít tiết kiệm LUT (tốn thêm 2 MUX), chỉ thật sự hiệu quả khi chia sẻ Bộ nhân (*) / khối DSP.

---

## Cấm Gated Clock Thủ công & Bộ Đồng bộ 2-FF CDC (1-bit)

![w:880 center](../Ly_Thuyet/assets/ch09/fig09_04_gated_clock_vs_cdc_2ff.png)

*Hình 9.4: Dùng Clock Enable đồng bộ thay cho cổng AND cắt clock rời; đồng bộ tín hiệu điều khiển 1-bit giữa hai miền xung nhịp bằng 2-FF CDC.*


> **Bốn quy tắc sống còn về CDC:** (1) 2-FF CDC cho tín hiệu 1-bit có độ rộng xung >= 1.5–2 T_clk_dst; (2) Gắn ASYNC_REG (Vivado) & altera_attribute (Quartus) lên CẢ 2 FF; (3) KHÔNG dùng 2-FF rời cho bus đa bit (dùng Toggle hoặc Async FIFO); (4) Luôn đặt ràng buộc STA CDC.

---

## Truyền Bus Dữ liệu Đa bit An toàn Giữa Hai Miền Xung nhịp

### 1. Toggle CDC Handshake (Tần suất vừa)

- **Bước 1 (Miền phát clk_a):** Chốt ổn định cả bus dữ liệu i_host_cmd[11:0] vào thanh ghi rồi đảo mức cờ 1-bit r_req_toggle <= ~r_req_toggle.
- **Bước 2 (Miền nhận clk_b):** Đưa duy nhất cờ 1-bit r_req_toggle qua bộ đồng bộ 2-FF + phát hiện cạnh XOR → tạo xung w_sys_valid sạch 1 chu kỳ.
- **Bước 3 (Đánh đổi thông lượng):** Bus giữ tĩnh tới khi có ack nên tránh Bit Skew; thông lượng ~1 lệnh / 4–6 chu kỳ chậm (so với Async FIFO đạt 1 từ / chu kỳ).

### 2. Asynchronous FIFO + Mã Gray (Tốc độ cao)

- **Vấn đề bus nhị phân:** Khi con trỏ nhị phân nhảy 0111 → 1000, 4 bit đổi cùng lúc nên 2-FF rời có thể chốt ra mã trung gian sai hoàn toàn!
- **Giải pháp Mã Gray:** Hai giá trị kế tiếp chỉ lệch đúng 1 bit (G = B ^ (B >> 1)) → dù bị trễ 1 nhịp, kết quả chốt chỉ là giá trị cũ hoặc giá trị mới, KHÔNG bao giờ ra địa chỉ rác.
- **Kiến trúc chuẩn:** Truyền con trỏ Gray qua 2-FF sang miền đối diện để tính o_full (miền ghi) và o_empty (miền đọc).

> **Chuẩn công nghiệp SoC:** Mọi giao tiếp giữa miền CPU, miền DMA, miền ngoại vi UART/SPI/Ethernet tốc độ khác nhau đều dựa trên hai cơ chế Toggle Handshake và Async FIFO Gray này.

---

## Chuyển tiếp Verilog-2001/2005 → SystemVerilog & MCU CDC

![w:880 center](../Ly_Thuyet/assets/ch09/fig09_05_sv_bridge_and_mcu_capstone.png)

*Hình 9.5: Năm nâng cấp trọng tâm của IEEE 1800 SystemVerilog RTL (logic giữ wire/tri cho inout) và kiến trúc mcu_cdc_pipe_top (37 MHz → 100 MHz).*


> **Ý nghĩa tổng kết toàn giáo trình:** Hệ thống mcu_cdc_pipe_top hội tụ trọn vẹn kiến thức Chương 1–9: phân cấp Structural, ALU Behavioral + Double Dabble (Ch.5), Edge/Scan LED (Ch.6), Toggle CDC 2-FF (Ch.9) — mở rộng trực tiếp bằng pipe_stage (Mục 7.8)!

---

## Kiểm chứng Trọn bộ 3 Hệ thống Chương 9 (run_all_ch09.do)

### src/ch09/run_all_ch09.do — 0 Errors, 0 Warnings

```tcl
vlog -vlog01compat -lint ex01_rtl_opt_pipe_share.v  tb_ex01_rtl_opt_pipe_share.v
vlog -vlog01compat -lint ex02_ic_guidelines_and_cdc.v tb_ex02_ic_guidelines_and_cdc.v
vlog -vlog01compat -lint ../ch05/ex03_four_loops_and_bcd.v \
     ../ch05/ex04_behav_compare_and_mcu_alu_bcd.v ../ch06/ex03_reset_shift_counter_edge.v \
     ../ch06/ex04_seq_mcu_alu_mux7seg.v ex02_ic_guidelines_and_cdc.v \
     ex03_mcu_pipeline_and_cdc_top.v tb_ex03_mcu_pipeline_and_cdc_top.v

# PASS: ex01_rtl_opt_pipe_share verified cleanly (0 Errors).
# PASS: ex02_ic_guidelines_and_cdc verified cleanly (0 Errors, 5/5 CDC pulses).
# PASS: ex03_mcu_pipeline_and_cdc_top verified cleanly (0 Errors).
```

### Kết quả kiểm chứng Capstone

- **ex01_rtl_opt_pipe_share:** Đối chiếu 1-1 kết quả mac_1stage vs mac_2stage_pipe (chênh đúng 1 chu kỳ Latency) và alu_shared_1add.
- **ex02_ic_guidelines_and_cdc:** Kiểm chứng Clock Enable chuẩn và bộ đồng bộ 2-FF + Toggle CDC truyền sạch 5/5 xung qua 2 miền xung nhịp lệch pha.
- **ex03_mcu_pipeline_and_cdc_top:** Hệ thống MCU ALU đa miền xung nhịp 37 MHz → 100 MHz hoạt động chính xác 100% không mất gói lệnh.

> **Sẵn sàng cho Thực hành FPGA (PRACTICE/):** Sau Chương 9, người học đã đủ toàn bộ nền tảng lý thuyết để triển khai trọn vẹn 10 bài Lab thực hành trên kit Intel DE25-Standard.

---

## Sáu Nguyên tắc Cốt lõi Chương 9

1. **Kỷ luật PPA & Bit-Width:** Khai báo chính xác độ rộng bus, ưu tiên dịch bit 2^k và tránh phép chia tổ hợp bất kỳ.
2. **Nắm chắc Setup & Hold:** Setup ấn định f_max (sửa bằng Pipelining); Hold độc lập với T_clk (không thể sửa bằng giảm tần số).
3. **Tối ưu Đúng Mục tiêu:** Dùng Pipelining khi thiếu tốc độ (f_max) và Resource Sharing khi cần tiết kiệm diện tích chip.
4. **Một Cây Clock Sạch:** Tránh tự cắt Gated Clock bằng cổng logic rời; dùng chân Clock Enable đồng bộ.
5. **An toàn Đa miền CDC:** 2-FF cho 1-bit chậm; Toggle Handshake hoặc Async FIFO mã Gray cho bus dữ liệu đa bit.
6. **Lộ trình SystemVerilog:** Nắm vững Verilog-2001/2005 làm nền để tiến lên logic (giữ wire/tri cho inout), always_comb, always_ff, enum và UVM.

---

## Thảo luận trên Lớp & Hệ thống Bài tập Chương 9

### Câu hỏi thảo luận nhanh tại lớp

- **Thảo luận 1:** Một mạch bị vi phạm Hold Slack = -0.15 ns ở 100 MHz. Nếu hạ xung nhịp xuống 10 MHz thì mạch có chạy đúng được không? Vì sao?
- **Thảo luận 2:** Khi truyền một bus địa chỉ 8-bit từ miền 50 MHz sang 125 MHz, giải thích cụ thể kịch bản làm hỏng dữ liệu nếu chỉ đặt 8 bộ 2-FF song song.
- **Thảo luận 3:** Trong SystemVerilog (IEEE 1800), từ khóa always_comb và always_ff giúp ngăn chặn những lỗi kinh điển nào của Verilog-2001?

### Hệ thống Bài tập Về nhà

- **Tài liệu tách riêng:** Xem đầy đủ 12 bài tại Bai_Tap/Bai_Tap_Chuong_09.md.
- **Phần A — Cốt lõi (Bài 9.1 – 9.6):** Tối ưu nhân dịch bit PPA, tính toán STA Setup/Hold & Slack, cắt Pipelining 2–3 tầng, Resource Sharing 1 bộ cộng/nhân, thay Gated Clock bằng Enable và 2-FF CDC.
- **Phần B — Nâng cao (Bài 9.7 – 9.12):** Toggle CDC Handshake đa bit, mở rộng MCU CDC Capstone, chuyển đổi module sang SystemVerilog RTL và suy luận giản đồ thời gian Toggle CDC.

> **Yêu cầu nộp bài & kiểm chứng:** Biên dịch sạch vlog -vlog01compat -lint đạt 0 Errors, 0 Warnings; chạy tự động bằng kịch bản .do và đính kèm ảnh dạng sóng ModelSim.
