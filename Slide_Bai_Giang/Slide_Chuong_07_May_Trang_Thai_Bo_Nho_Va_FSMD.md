---
marp: true
theme: default
paginate: true
size: 16:9
header: "Thiết kế Hệ thống Số & Vi mạch với Verilog HDL | Chương 7"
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
# CHƯƠNG 7
## MÁY TRẠNG THÁI HỮU HẠN (FSM), BỘ NHỚ, FSMD & ĐIỀU KHIỂN ĐƯỜNG ỐNG

- **Giảng viên:** Phan Ngọc Kỳ
- **Học phần:** Thiết kế Hệ thống Số & Vi mạch với Verilog HDL
- **Chuẩn ngôn ngữ:** IEEE 1364-2001 / IEEE 1364-2005
- **Công cụ kiểm chứng & triển khai:** ModelSim 20.1, Intel Quartus Prime Pro, Kit DE25-Standard


---

## Chuẩn Đầu ra & Trọng tâm Chương 7

1. **Kiến trúc FSM Chuẩn:** Thành thạo phong cách 3-Always, đối chiếu Mealy vs Moore trên chuỗi '101' gối đầu và kỹ thuật Registered Output FSM.
2. **Mã hóa & Safe FSM:** Chọn mã hóa Binary, Gray hoặc One-Hot theo mục tiêu ASIC/FPGA; luôn cài nhánh default chống treo trạng thái thừa.
3. **Bộ nhớ & Sync FIFO:** Phân biệt LUT RAM (đọc bất đồng bộ) với Block RAM (đọc đồng bộ); thiết kế Synchronous FIFO bằng con trỏ (W+1) bit MSB.
4. **Hệ thống FSMD:** Phân tách rạch ròi Control Path (FSM) và Datapath qua tín hiệu điều khiển / cờ trạng thái (bộ nhân Shift-and-Add & MCU Batch).
5. **Pipeline & Skid Buffer:** Làm chủ giao thức bắt tay valid/ready, xử lý áp ngược (back-pressure), xóa đường ống (flush) và bộ đệm trượt Skid Buffer.

---

## Ba Khối Chức năng FSM & Đối chiếu Phong cách 2-Always vs 3-Always

![w:880 center](../Ly_Thuyet/assets/ch07/fig07_01_fsm_2always_3always_arch.png)

*Hình 7.1: Kiến trúc FSM tách 3 khối (Next-State Logic, State Register, Output Logic) và ưu thế bảo trì của phong cách 3-Always.*


> **Tại sao khuyên dùng 3-Always Style:** Tách hoàn toàn mạch tổ hợp chuyển trạng thái (always @(*), dùng =) khỏi thanh ghi trạng thái (posedge i_clk, dùng <=) và dễ chuyển khối Output sang Registered Output để cắt Critical Path.

---

## Bộ Phát hiện Chuỗi "101" Gối đầu: Mealy, Moore & Registered Output

![w:880 center](../Ly_Thuyet/assets/ch07/fig07_02_mealy_vs_moore_101_wave.png)

*Hình 7.2: Mealy dùng 3 trạng thái phát hiện sớm 1 nhịp; Moore dùng 4 trạng thái sạch Glitch; Registered Mealy đạt cùng độ sạch đồng bộ.*


> **Kỹ thuật Registered Output FSM trong SoC (Mục 7.3):** Chốt ngõ ra FSM qua tầng Flip-Flop dựa trên r_next_state (look-ahead output) để vừa giữ độ trễ tối ưu, vừa sạch 100% Glitch và cô lập định thời giữa các khối IP.

---

## So sánh Binary, Gray Code, One-Hot và Thiết kế Safe FSM

![w:880 center](../Ly_Thuyet/assets/ch07/fig07_03_state_encoding_and_safe_fsm.png)

*Hình 7.3: Lựa chọn mã hóa theo tài nguyên ASIC/FPGA và vai trò bắt buộc của nhánh default: r_next_state = S_IDLE chống treo Deadlock.*


> **Lưu ý định nghĩa trạng thái trong Verilog-2001:** Dùng localparam (KHÔNG dùng parameter hay `define) để tránh mã trạng thái bị ghi đè ngoài ý muốn từ bên ngoài; khai báo đủ default ở cả Next-State và Output.

---

## LUT RAM vs Block RAM (BRAM) và Bộ đệm FIFO Đồng bộ (Con trỏ W+1 bit)

![w:880 center](../Ly_Thuyet/assets/ch07/fig07_04_memory_bram_and_sync_fifo.png)

*Hình 7.4: Phân biệt đọc bất đồng bộ (LUT RAM) vs đọc đồng bộ (BRAM) và kiến trúc mảng nhớ vòng FIFO dùng con trỏ mở rộng 1 bit MSB.*


> **Vì sao đọc BRAM phải đồng bộ theo posedge i_clk?** Các khối Block RAM vật lý trên FPGA (như M20K của Intel Agilex 5) có thanh ghi địa chỉ/dữ liệu đồng bộ tích hợp sẵn — nếu viết đọc bất đồng bộ, công cụ buộc phải tốn hàng nghìn LUT để mô phỏng!

---

## Chứng minh Cơ chế Phân biệt Rỗng / Đầy của Con trỏ (W+1) bit

![w:880 center](../Ly_Thuyet/assets/ch07/fig07_fifo_ptr_msb_logic.png)

*Hình 7.5: Tách bit địa chỉ [W-1:0] và bit vòng quay MSB [W] giúp tận dụng trọn vẹn 100% dung lượng 2^W ô nhớ mà không bỏ trống 1 ô.*


> **Ứng dụng ROM ($readmemh):** Tương tự RAM, bộ nhớ chỉ đọc ROM dùng khối initial $readmemh("rom_init.hex", r_rom); — một ngoại lệ thực tế được công cụ tổng hợp FPGA hỗ trợ để nạp sẵn dữ liệu khởi tạo.

---

## Phân tách Control Path (FSM) và Datapath trong Hệ thống Số

![w:880 center](../Ly_Thuyet/assets/ch07/fig07_fsmd_cp_dp_model.png)

*Hình 7.6: Control Path phát lệnh điều khiển xuống Datapath và đọc cờ trạng thái (status flags) phản hồi ngược lại để quyết định chuyển trạng thái.*


> **Ví dụ kinh điển: Bộ nhân tuần tự Shift-and-Add (seq_mul_fsmd):** Thay bộ nhân mảng tốn diện tích bằng 1 bộ cộng + thanh ghi dịch chạy lặp W chu kỳ dưới sự điều phối của FSM (ST_IDLE → ST_CALC → ST_DONE) với giao thức valid/ready.

---

## Bắt tay valid / ready, Áp ngược (Back-Pressure) & Skid Buffer

![w:880 center](../Ly_Thuyet/assets/ch07/fig07_pipeline_3stage_skid.png)

*Hình 7.7: Đường ống 3 tầng chuẩn giao thức valid/ready — chèn Skid Buffer để cắt đường tổ hợp o_ready và bảo toàn thông lượng 100%.*


> **Kỷ luật Pipeline Control (Mục 7.8.1 – 7.8.5):** Truyền dữ liệu chỉ xảy ra khi (valid && ready); chỉ Reset bit valid (không Reset bus dữ liệu rộng); Flush xóa sạch các bit valid; Sideband (tag/ID) phải đi qua đúng số tầng trễ đồng bộ với dữ liệu.

---

## Cắt Đường Tổ hợp Áp ngược (Back-Pressure) bằng Skid Buffer

### skid_buffer.v — Không suy giảm thông lượng, cắt đường ready

```verilog
// o_in_ready chi phu thuoc thanh ghi r_skid_valid (0 to hop tu i_out_ready!)
assign o_in_ready  = ~r_skid_valid;
assign o_out_valid =  r_skid_valid ? 1'b1 : r_main_valid;
assign o_out_data  =  r_skid_valid ? r_skid_data : r_main_data;

always @(posedge i_clk or negedge i_rst_n) begin
    if (!i_rst_n) begin
        r_main_valid <= 1'b0;
        r_skid_valid <= 1'b0;
    end else if (i_flush) begin
        r_main_valid <= 1'b0;
        r_skid_valid <= 1'b0;
    end else begin
        // Khi phia sau bi nghen (!i_out_ready), cat goi moi vao r_skid_data
        // Khi phia sau san sang (i_out_ready), xa skid truoc roi nap tiep
    end
end
```

### 4 đặc tính đắt giá của Skid Buffer

- **Cắt đứt Critical Path trên đường ready:** o_in_ready xuất thẳng từ Flip-Flop ~r_skid_valid, không phụ thuộc tổ hợp vào i_out_ready phía hạ lưu.
- **Thông lượng đạt 100% (1 gói / chu kỳ):** Không bị mất nửa băng thông như cách chèn thanh ghi đơn giản.
- **Chỉ Reset 2 bit valid:** r_main_data và r_skid_data không cần Reset, giảm tải diện tích cho bus dữ liệu rộng.
- **Hỗ trợ Flush tức thời:** Xóa sạch cả 2 tầng khi có tín hiệu hủy lệnh hoặc rẽ nhánh sai (branch mispredict).

> **Kiểm chứng trên ModelSim (ex05_pipeline_control):** Kiểm thử 79 gói phát ngẫu nhiên kèm áp ngược back-pressure và 2 lần Flush cho đúng 77 gói nhận chính xác 100%, 0 Errors.

---

## Hệ thống Xử lý Lệnh Theo Lô: FIFO 8 Ngăn + FSMD + MCU ALU

![w:880 center](../Ly_Thuyet/assets/ch07/fig07_05_fsmd_control_datapath_mcu.png)

*Hình 7.8: Tích hợp hoàn chỉnh sync_fifo (12-bit), FSM 4 trạng thái (ST_IDLE→ST_POP→ST_EXEC→ST_HOLD) và lõi MCU ALU quét LED Chương 6.*


> **Chuỗi kế thừa xuyên suốt:** Người dùng đẩy liên tiếp tối đa 8 gói lệnh {op, a, b} vào FIFO; FSM tự động rút từng lệnh, chốt vào MCU ALU Chương 6 và giữ hiển thị đủ HOLD_CYCLES rồi báo o_cmd_done!

---

## Kiểm chứng Trọn bộ 5 Hệ thống Chương 7 (run_all_ch07.do)

### src/ch07/run_all_ch07.do — 5 bộ kiểm chứng 0 Errors, 0 Warnings

```tcl
vlog -vlog01compat -lint ex01_fsm_mealy_moore_101.v     tb_ex01_fsm_mealy_moore_101.v
vlog -vlog01compat -lint ex02_state_encoding_and_traffic.v tb_ex02_state_encoding_and_traffic.v
vlog -vlog01compat -lint ex03_memory_rom_ram_fifo.v     tb_ex03_memory_rom_ram_fifo.v
vlog -vlog01compat -lint ../ch05/ex03_four_loops_and_bcd.v \
     ../ch05/ex04_behav_compare_and_mcu_alu_bcd.v ../ch06/ex03_reset_shift_counter_edge.v \
     ../ch06/ex04_seq_mcu_alu_mux7seg.v ex03_memory_rom_ram_fifo.v \
     ex04_fsmd_mul_and_mcu_batch.v tb_ex04_fsmd_mul_and_mcu_batch.v
vlog -vlog01compat -lint ex05_pipeline_control.v        tb_ex05_pipeline_control.v
# PASS: ex01 .. ex04 (0 Errors) | ex05: tx=79, rx=77, 0 Errors.
```

### 5 cột mốc kỹ thuật được kiểm chứng sạch

- **ex01_fsm_mealy_moore_101:** Đối chiếu 3 biến thể Mealy, Moore và Registered Output trên chuỗi '101' gối đầu.
- **ex02_state_encoding_and_traffic:** Đèn giao thông 3 pha dùng xung o_tick + Safe FSM chống trạng thái thừa.
- **ex03_memory_rom_ram_fifo:** ROM $readmemh, Simple Dual-Port RAM đồng bộ và Synchronous FIFO con trỏ MSB.
- **ex04_fsmd_mul_and_mcu_batch:** Bộ nhân Shift-and-Add valid/ready & Hệ thống FIFO + FSMD + MCU ALU.
- **ex05_pipeline_control:** Đường ống 3 tầng valid/ready + Skid Buffer + Flush + Sideband Alignment.

> **Chất lượng xác minh:** 100% thiết kế và Testbench vượt qua kiểm tra -vlog01compat -lint với 0 Errors, 0 Warnings.

---

## Sáu Nguyên tắc Cốt lõi Chương 7

1. **FSM 3-Always Chuẩn:** Tách State Reg (<=), Next-State (@*, =) và Output; luôn có default: r_next_state = S_IDLE.
2. **Registered Output FSM:** Chốt ngõ ra FSM qua thanh ghi để xóa sạch Glitch và cô lập đường tới hạn giữa các khối IP.
3. **Đọc Đồng bộ cho BRAM:** Đọc bộ nhớ lớn trong always @(posedge i_clk) để công cụ tổng hợp ánh xạ chuẩn vào khối Block RAM.
4. **Con trỏ FIFO (W+1) bit:** Mở rộng thêm 1 bit MSB phân biệt rỗng/đầy gọn nhẹ, dùng trọn 2^W ô nhớ.
5. **Phân tách FSMD:** Tách mạch điều khiển (Control Path) khỏi đường dữ liệu (Datapath) giúp thiết kế dễ mở rộng và kiểm chứng.
6. **Valid/Ready + Skid:** Truyền gói chỉ khi valid && ready; dùng Skid Buffer cắt đường tổ hợp ready và chỉ Reset bit valid.

---

## Thảo luận trên Lớp & Hệ thống Bài tập Chương 7

### Câu hỏi thảo luận nhanh tại lớp

- **Thảo luận 1:** Nếu một FSM có 5 trạng thái mã hóa Binary (3 bit), 3 mã thừa (3'b101..3'b111) gây nguy hiểm gì nếu thiếu nhánh default?
- **Thảo luận 2:** Tại sao giao thức valid/ready quy định bên phát KHÔNG được thay đổi data hoặc hạ valid khi đã kéo valid=1 nhưng ready=0?
- **Thảo luận 3:** Trong Synchronous FIFO sâu 8 ô (W = 3), khi r_wr_ptr = 4'b1010 và r_rd_ptr = 4'b0010, FIFO đang ở trạng thái nào và chứa bao nhiêu phần tử?

### Hệ thống Bài tập Về nhà

- **Tài liệu tách riêng:** Xem đầy đủ 18 bài tại Bai_Tap/Bai_Tap_Chuong_07.md.
- **Phần A — Cốt lõi (Bài 7.1 – 7.6):** Hiệu đính FSM 3-Always, phát hiện chuỗi cá nhân hóa Mealy/Moore, đèn giao thông Safe FSM, ROM/RAM đồng bộ và Synchronous FIFO.
- **Phần B — Nâng cao & Chuỗi Pipeline (Bài 7.7 – 7.18):** FSMD bộ chia/nhân tuần tự, nâng cấp FIFO+FSMD+MCU, và chuỗi 6 bài thiết kế Đường ống valid/ready, Skid Buffer, Flush & phân tích thông lượng.

> **Yêu cầu nộp bài & kiểm chứng:** Biên dịch sạch vlog -vlog01compat -lint đạt 0 Errors, 0 Warnings; chạy tự động bằng kịch bản .do và đính kèm ảnh dạng sóng ModelSim.
