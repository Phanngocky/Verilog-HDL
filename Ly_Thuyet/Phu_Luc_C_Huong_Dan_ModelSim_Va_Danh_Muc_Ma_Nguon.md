# Phụ lục C. Hướng dẫn Thực hành Mô phỏng ModelSim & Danh mục Mã nguồn Giáo trình

> **Mục tiêu sử dụng:** Phụ lục C hướng dẫn quy trình chuẩn để biên dịch, kiểm tra tĩnh (`-lint`), chạy mô phỏng tự động qua tệp kịch bản `.do` và phân tích dạng sóng trên công cụ **ModelSim - Intel FPGA Starter Edition 20.1** (kèm tùy chọn mã nguồn mở **Icarus Verilog** và **GTKWave**), đồng thời cung cấp **Danh mục Mã nguồn Toàn bộ Giáo trình** gồm 10 thư mục mã nguồn từ Chương 1 đến Chương 9 và Phụ lục B.

---

## C.1. Quy trình Biên dịch & Mô phỏng Chuẩn trên ModelSim 20.1

Toàn bộ ví dụ trong giáo trình tuân thủ chuẩn **IEEE 1364-2001/2005** (*Verilog-2001/2005*, hỗ trợ hàm hệ thống `$clog2`) và được kiểm chứng nghiêm ngặt qua quy trình 4 bước từ cửa sổ dòng lệnh (*Command Line Interface* — **CLI**) hoặc khung lệnh **Transcript** của ModelSim:

1. **Khởi tạo thư viện làm việc (`vlib` & `vmap`):**
   ```tcl
   vlib work
   vmap work work
   ```
   Nếu cần làm sạch trạng thái cũ trước khi biên dịch lại toàn bộ một chương, ta xóa thư mục `work` hiện có bằng lệnh `vdel -lib work -all`.

2. **Biên dịch kiểm tra chuẩn Verilog-2001 và phân tích tĩnh (`vlog -vlog01compat -lint`):**
   ```tcl
   vlog -vlog01compat -lint ten_file_rtl.v
   vlog -vlog01compat -lint tb_ten_file.v
   ```
   - Cờ `-vlog01compat` ép trình biên dịch tuân thủ chặt chẽ chuẩn **Verilog-2001** (không dùng nhầm cú pháp mở rộng của SystemVerilog).
   - Cờ `-lint` bật trình kiểm tra tĩnh để phát hiện sớm lỗi nối sai độ rộng cổng, thiếu khai báo tín hiệu (kết hợp cùng `` `default_nettype none ``) hoặc biến chưa khởi tạo. Mọi tệp trong giáo trình phải đạt trạng thái **`Errors: 0, Warnings: 0`**.
   - **Thứ tự biên dịch:** Khi một thiết kế kế thừa module từ chương trước (ví dụ Chương 8 hoặc Chương 9 gọi lại bộ **ALU** — *Arithmetic Logic Unit* ở Chương 4/Chương 6), ta biên dịch tệp RTL cấp dưới trước rồi mới biên dịch tệp tầng trên và Testbench.

3. **Chạy mô phỏng dòng lệnh (`vsim -c`) hoặc giao diện sóng (`vsim` GUI):**
   - **Chế độ dòng lệnh tự động kiểm chứng (Batch Mode):**
     ```powershell
     vsim -c -do "do run_all_ch09.do; quit -f"
     ```
     Trong đó `run_all_chXX.do` là kịch bản **Tcl** (*Tool Command Language*) tự động biên dịch toàn bộ chương, nạp từng Testbench và in thông báo `PASS` / `FAIL`.
   - **Chế độ giao diện đồ họa để quan sát dạng sóng (*Waveform Debugging*):**
     ```tcl
     vsim -voptargs=+acc work.tb_ex01_rtl_opt_pipe_share
     add wave -position insertpoint sim:/tb_ex01_rtl_opt_pipe_share/*
     run -all
     ```
     *(Lưu ý cờ `-voptargs=+acc` ngăn ModelSim tối ưu hóa ẩn mất tín hiệu nội bộ để ta có thể kéo mọi dây dẫn và thanh ghi vào cửa sổ Wave).*
4. **Quy ước chuẩn hóa `$timeformat` trong toàn bộ Testbench:**
   - **Mặc định thống nhất toàn giáo trình (Chương 1–9):** `$timeformat(-9, 0, " ns", 7);` (đơn vị `ns`, làm tròn nguyên `ns`, độ rộng cột 7 ký tự).
   - **Ngoại lệ có chú thích (Chương 8 — khảo sát `$realtime`):** `$timeformat(-9, 2, " ns", 10);` chỉ dùng trong các bài tập minh họa độ chính xác phần thập phân của `$realtime` (như Ví dụ 8.2 và Bài 8.8b).

---

## C.2. Cấu trúc Chuẩn Kịch bản `.do` & Lưu ý Đa Testbench

Khi viết một tệp kịch bản `.do` chạy tuần tự nhiều Testbench trong cùng một phiên `vsim`, một lỗi phổ biến là lệnh `$finish` trong Testbench đầu tiên làm trình mô phỏng thoát hẳn, khiến các Testbench phía sau không chạy tiếp được. Cách khắc phục chuẩn đã áp dụng xuyên suốt trong bộ mã nguồn giáo trình là đặt lệnh **`onfinish stop`** bên trong tham số `-do` *sau khi* nạp thiết kế:

```tcl
# Mau chuan run_all.do trong giao trinh (ModelSim 20.1)
if {[file exists work]} {
    vdel -lib work -all
}
vlib work
vmap work work

vlog -vlog01compat -lint rtl_design.v
vlog -vlog01compat -lint tb_rtl_design.v

# Luu y: dat onfinish stop ben trong -do sau khi vsim nap mo phong
vsim -c work.tb_rtl_design -do "onfinish stop; run -all; quit -f"
```

---

## C.3. Bảng Tra cứu Lỗi Biên dịch & Mô phỏng Thường gặp trên ModelSim

<table align="center">
<thead>
<tr>
<th>Mã / Thông báo lỗi thường gặp</th>
<th>Nguyên nhân gốc</th>
<th>Cách xử lý chuẩn</th>
</tr>
</thead>
<tbody>
<tr>
<td><code>(vlog-2164) Variable '...' is implicitly declared</code> hoặc báo lỗi biến chưa khai báo dưới <code>`default_nettype none</code></td>
<td align="justify">Quên khai báo <code>wire</code> hoặc <code>reg</code> cho dây nối nội bộ, hoặc gõ sai chính tả tên tín hiệu.</td>
<td align="justify">Kiểm tra lại phần khai báo đầu module; luôn giữ <code>`default_nettype none</code> ở đầu tệp và <code>`default_nettype wire</code> ở cuối tệp.</td>
</tr>
<tr>
<td><code>(vsim-3015) Port size ... does not match connection size</code></td>
<td align="justify">Độ rộng bus nối vào cổng module con không khớp kích thước khai báo tại module con.</td>
<td align="justify">Cắt dải bit tường minh (ví dụ <code>sig[3:0]</code>) hoặc kiểm tra tham số <code>parameter</code> truyền qua <code>#(.WIDTH(...))</code>.</td>
</tr>
<tr>
<td><code>onfinish may only be used after elaboration to change the mode</code></td>
<td align="justify">Gọi lệnh <code>onfinish stop</code> ở ngoài trước lệnh <code>vsim</code> khi chưa có phiên mô phỏng nào được nạp.</td>
<td align="justify">Đưa <code>onfinish stop</code> vào bên trong chuỗi <code>-do "onfinish stop; run -all; quit -f"</code> của mỗi lệnh <code>vsim</code>.</td>
</tr>
<tr>
<td>Tín hiệu thanh ghi toàn bộ mang giá trị đỏ <code>X</code> từ đầu đến cuối Wave</td>
<td align="justify">Quên cấp xung Reset ban đầu trong Testbench, hoặc quên ghép xung nhịp <code>clk</code>, hoặc dùng phép gán <code>=</code> sai trong khối tuần tự gây xung đột.</td>
<td align="justify">Kiểm tra khối tạo xung <code>clk</code>, thứ tự giữ và nhả Reset khớp với độ phân cực (<code>rst_n</code> mức thấp hay <code>rst</code> mức cao).</td>
</tr>
<tr>
<td><code>Failed to open file ... for reading</code> ở Chương 7 / Chương 8</td>
<td align="justify">Chạy lệnh <code>vsim</code> từ thư mục gốc thay vì thư mục chứa tệp dữ liệu <code>.hex</code>, nên đường dẫn tương đối tới <code>rom_init_ch07.hex</code> hoặc <code>vectors_ch08.hex</code> bị lệch.</td>
<td align="justify">Chuyển thư mục làm việc hiện hành (<code>cd</code> hoặc <code>Push-Location</code>) vào đúng thư mục <code>src/ch07/</code> hoặc <code>src/ch08/</code> trước khi gọi <code>do run_all_chXX.do</code>.</td>
</tr>
<tr>
<td><code>** Warning: (vsim-3466) [DECAY]</code> ở Phụ lục B</td>
<td align="justify">Nút dây tích điện <code>trireg #(0,0,20)</code> đã hết thời gian lưu giữ điện tích sau khi transistor ngắt dẫn và suy giảm về <code>x</code>.</td>
<td align="justify">Đây là thông báo chẩn đoán hợp lệ xác nhận cơ chế suy giảm điện tích đang hoạt động đúng thiết kế mô phỏng ở Phụ lục B.</td>
</tr>
</tbody>
</table>

### Tùy chọn Bộ công cụ Mã nguồn mở Ngoại tuyến (*Icarus Verilog* & *GTKWave*)

Nếu không có sẵn máy trạm cài ModelSim 20.1, người học có thể biên dịch và quan sát dạng sóng hầu hết các bài tập **RTL** từ Chương 1 đến Chương 9 bằng bộ công cụ miễn phí **Icarus Verilog** (`iverilog` + `vvp`) kết hợp trình xem sóng **GTKWave**:

```bash
iverilog -g2001 -Wall -o sim_out.vvp ex01_rtl_opt_pipe_share.v tb_ex01_rtl_opt_pipe_share.v
vvp sim_out.vvp
gtkwave dump.vcd
```
*(Ghi chú: Để xuất tệp sóng `.vcd` cho GTKWave, ta thêm cặp lệnh hệ thống `$dumpfile("dump.vcd"); $dumpvars(0, ten_tb);` vào đầu khối `initial` trong Testbench).*

---

## C.4. Danh mục Mã nguồn Toàn bộ Giáo trình (Tham chiếu Giảng viên)

> [!IMPORTANT]
> **Chính sách Tách biệt Mã nguồn Hoàn thiện:** Toàn văn mã nguồn `.v`, Testbench và kịch bản `.do` liệt kê trong bảng dưới đây được lưu trữ riêng biệt trong gói học liệu dành cho giảng viên (`INSTRUCTOR_SOLUTIONS/`), không phân phát kèm bản tài liệu đọc của người học nhằm bảo đảm người học tự rèn luyện tư duy thiết kế RTL.

Toàn bộ mã nguồn chuẩn hóa **Verilog-2001** được tổ chức nhất quán thành **11 thư mục** (`lib`, `ch01`..`ch09` và `appB`) dưới thư mục `src/` (lưu trữ riêng trong gói học liệu Giảng viên), gồm **39 tệp thiết kế** (2 module thư viện tái sử dụng `src/lib/`, 35 tệp ví dụ RTL ở Chương 1–9 và 2 tệp Switch-Level/UDP ở Phụ lục B), **37 Testbench kiểm chứng**, **3 tệp vector bộ nhớ `.hex`**, **1 tệp `filelist.f`** và **10 kịch bản tự động `.do`**:

<table align="center">
<thead>
<tr>
<th>Chương / Phụ lục</th>
<th>Thư mục &amp; Kịch bản chạy</th>
<th>Tệp thiết kế (RTL / Switch / UDP)</th>
<th>Tệp Testbench &amp; Dữ liệu kiểm thử</th>
</tr>
</thead>
<tbody>
<tr>
<td><strong>Thư viện dùng chung</strong><br>Shared RTL Library</td>
<td align="justify"><code>src/lib/</code></td>
<td align="justify">
<code>half_adder.v</code><br>
<code>mux2.v</code>
</td>
<td align="justify">
<em>Được biên dịch tái sử dụng bởi Chương 2, Chương 3 và Chương 4</em>
</td>
</tr>
<tr>
<td><strong>Chương 1</strong><br>Tổng quan Vi mạch &amp; Verilog</td>
<td align="justify"><code>src/ch01/run_all_ch01.do</code></td>
<td align="justify">
<code>ex01_rtl_good.v</code><br>
<code>ex01_antipatterns.v</code> (phản mẫu)<br>
<code>ex02_half_adder_styles.v</code><br>
<code>ex03_half_adder_rtl_sync.v</code><br>
<code>ex04_mux2_styles_compare.v</code>
</td>
<td align="justify">
<code>tb_ex01_sim_vs_synth.v</code><br>
<code>tb_ex02_half_adder_compare.v</code><br>
<code>tb_ex03_half_adder_rtl_sync.v</code><br>
<code>tb_ex04_mux2_compare.v</code>
</td>
</tr>
<tr>
<td><strong>Chương 2</strong><br>Cấu trúc Module &amp; Phân cấp</td>
<td align="justify"><code>src/ch02/run_all_ch02.do</code><br><code>src/ch02/filelist.f</code></td>
<td align="justify">
<code>ex01_port_styles_and_rules.v</code><br>
<code>ex02_full_adder_hier.v</code><br>
<code>ex03_param_ao.v</code><br>
<code>ex04_hier_mux4_dec3to8.v</code>
</td>
<td align="justify">
<code>tb_ex01_port_styles.v</code><br>
<code>tb_ex02_full_adder_hier.v</code><br>
<code>tb_ex03_param_ao.v</code><br>
<code>tb_ex04_hier_mux_dec.v</code>
</td>
</tr>
<tr>
<td><strong>Chương 3</strong><br>Kiểu dữ liệu, Toán tử &amp; Event Queue</td>
<td align="justify"><code>src/ch03/run_all_ch03.do</code></td>
<td align="justify">
<code>ex01_datatypes_literals_arrays.v</code><br>
<code>ex02_operators_alu_traps.v</code><br>
<code>ex03_event_queue_demo.v</code><br>
<code>ex04_code_converters_ops.v</code>
</td>
<td align="justify">
<code>tb_ex01_datatypes.v</code><br>
<code>tb_ex02_operators.v</code><br>
<code>tb_ex03_event_queue.v</code><br>
<code>tb_ex04_code_converters.v</code>
</td>
</tr>
<tr>
<td><strong>Chương 4</strong><br>Mức Cổng &amp; Luồng Dữ liệu</td>
<td align="justify"><code>src/ch04/run_all_ch04.do</code></td>
<td align="justify">
<code>ex01_gate_primitives_tristate.v</code><br>
<code>ex02_dataflow_comb_library.v</code><br>
<code>ex03_param_generate_alu.v</code><br>
<code>ex04_style_compare_and_mcu_alu_7seg.v</code>
</td>
<td align="justify">
<code>tb_ex01_gate_primitives.v</code><br>
<code>tb_ex02_dataflow_comb.v</code><br>
<code>tb_ex03_param_gen_alu.v</code><br>
<code>tb_ex04_mcu_alu_7seg.v</code>
</td>
</tr>
<tr>
<td><strong>Chương 5</strong><br>Mô hình hóa Hành vi Cơ bản</td>
<td align="justify"><code>src/ch05/run_all_ch05.do</code></td>
<td align="justify">
<code>ex01_proc_blocks_and_fork.v</code><br>
<code>ex02_branching_if_casez.v</code><br>
<code>ex03_four_loops_and_bcd.v</code><br>
<code>ex04_behav_compare_and_mcu_alu_bcd.v</code>
</td>
<td align="justify">
<code>tb_ex01_proc_blocks_and_fork.v</code><br>
<code>tb_ex02_branching_if_casez.v</code><br>
<code>tb_ex03_four_loops_and_bcd.v</code><br>
<code>tb_ex04_mcu_alu_bcd.v</code>
</td>
</tr>
<tr>
<td><strong>Chương 6</strong><br>Phép gán Thủ tục &amp; Mạch Tuần tự</td>
<td align="justify"><code>src/ch06/run_all_ch06.do</code></td>
<td align="justify">
<code>ex01_blocking_nba_race.v</code><br>
<code>ex02_rtl_pitfalls_and_ff_lib.v</code><br>
<code>ex03_reset_shift_counter_edge.v</code><br>
<code>ex04_seq_mcu_alu_mux7seg.v</code>
</td>
<td align="justify">
<code>tb_ex01_blocking_nba_race.v</code><br>
<code>tb_ex02_rtl_pitfalls_and_ff_lib.v</code><br>
<code>tb_ex03_reset_shift_counter_edge.v</code><br>
<code>tb_ex04_seq_mcu_alu_mux7seg.v</code>
</td>
</tr>
<tr>
<td><strong>Chương 7</strong><br>Máy Trạng thái, Bộ nhớ, FSMD &amp; Đường ống</td>
<td align="justify"><code>src/ch07/run_all_ch07.do</code></td>
<td align="justify">
<code>ex01_fsm_mealy_moore_101.v</code><br>
<code>ex02_state_encoding_and_traffic.v</code><br>
<code>ex03_memory_rom_ram_fifo.v</code><br>
<code>ex04_fsmd_mul_and_mcu_batch.v</code><br>
<code>ex05_pipeline_control.v</code>
</td>
<td align="justify">
<code>tb_ex01_fsm_mealy_moore_101.v</code><br>
<code>tb_ex02_state_encoding_and_traffic.v</code><br>
<code>tb_ex03_memory_rom_ram_fifo.v</code><br>
<code>tb_ex04_fsmd_mul_and_mcu_batch.v</code><br>
<code>tb_ex05_pipeline_control.v</code><br>
<code>rom_init_ch07.hex</code>
</td>
</tr>
<tr>
<td><strong>Chương 8</strong><br>Hàm, Tác vụ, File I/O &amp; Testbench</td>
<td align="justify"><code>src/ch08/run_all_ch08.do</code></td>
<td align="justify">
<code>ex01_functions_and_tasks.v</code><br>
<code>ex02_display_strobe_random_time.v</code><br>
<code>ex03_file_io_and_readmem.v</code><br>
<em>(Ví dụ 4 kiểm chứng trực tiếp mô-đun ALU liên chương từ Chương 4)</em>
</td>
<td align="justify">
<code>tb_ex01_functions_and_tasks.v</code><br>
<code>tb_ex02_display_strobe_random_time.v</code><br>
<code>tb_ex03_file_io_and_readmem.v</code><br>
<code>tb_ex04_self_checking_mcu_alu.v</code><br>
<code>alu_corner_cases.hex</code>, <code>vectors_ch08.hex</code>
</td>
</tr>
<tr>
<td><strong>Chương 9</strong><br>Tổng hợp RTL, Định thời STA &amp; Cầu nối SystemVerilog</td>
<td align="justify"><code>src/ch09/run_all_ch09.do</code></td>
<td align="justify">
<code>ex01_rtl_opt_pipe_share.v</code><br>
<code>ex02_ic_guidelines_and_cdc.v</code><br>
<code>ex03_mcu_pipeline_and_cdc_top.v</code>
</td>
<td align="justify">
<code>tb_ex01_rtl_opt_pipe_share.v</code><br>
<code>tb_ex02_ic_guidelines_and_cdc.v</code><br>
<code>tb_ex03_mcu_pipeline_and_cdc_top.v</code>
</td>
</tr>
<tr>
<td><strong>Phụ lục B</strong><br>Switch-Level, Độ mạnh &amp; UDP</td>
<td align="justify"><code>src/appB/run_all_appB.do</code></td>
<td align="justify">
<code>ex01_switch_level_cmos.v</code><br>
<code>ex02_udp_comb_and_seq.v</code>
</td>
<td align="justify">
<code>tb_appB_switch_and_udp.v</code>
</td>
</tr>
</tbody>
</table>

---

## C.5. Mục lục Toàn bộ Giáo trình

- [Chương 1. Tổng quan về Thiết kế Vi mạch số & Ngôn ngữ Verilog HDL](Chuong_01_Tong_Quan_Vi_Mach_Va_Verilog.md)
- [Chương 2. Cấu trúc Module, Kết nối Phân cấp & Viết Testbench Đầu tiên](Chuong_02_Cau_Truc_Module_Phan_Cap_Va_Testbench.md)
- [Chương 3. Kiểu dữ liệu, Số học, Toán tử & Hàng đợi Sự kiện Mô phỏng](Chuong_03_Kieu_Du_Lieu_Toan_Tu_Va_Event_Queue.md)
- [Chương 4. Mô hình hóa Mức cổng (Gate-Level) & Luồng Dữ liệu (Dataflow)](Chuong_04_Mo_Hinh_Hoa_Muc_Cong_Va_Luong_Du_Lieu.md)
- [Chương 5. Mô hình hóa Hành vi Cơ bản — Khối Thủ tục, Rẽ nhánh & Vòng lặp](Chuong_05_Mo_Hinh_Hoa_Hanh_Vi_Co_Ban.md)
- [Chương 6. Phép gán Thủ tục & Thiết kế Mạch Tuần tự](Chuong_06_Phep_Gan_Thu_Tuc_Va_Mach_Tuan_Tu.md)
- [Chương 7. Máy Trạng thái Hữu hạn (FSM), Bộ nhớ & Kiến trúc Datapath–Controller](Chuong_07_May_Trang_Thai_Bo_Nho_Va_FSMD.md)
- [Chương 8. Hàm, Tác vụ, I/O & Kỹ thuật Viết Testbench Tự kiểm tra](Chuong_08_Ham_Tac_Vu_IO_Va_Testbench.md)
- [Chương 9. Nguyên tắc Tổng hợp RTL, Định thời Cơ bản (STA) & Cầu nối sang SystemVerilog](Chuong_09_Nguyen_Tac_Tong_Hop_RTL_Timing_Va_SV.md)
- [Phụ lục A. Bảng tra cứu Nhanh Verilog-2001/2005 (`IEEE 1364-2001/2005`)](Phu_Luc_A_Bang_Tra_Cuu_Nhanh_Verilog_2001.md)
- [Phụ lục B. Chủ đề Mở rộng: Switch-Level, Độ mạnh Tín hiệu & UDP (`IEEE 1364-2001`)](Phu_Luc_B_Switch_Level_UDP_Va_Strength.md)
- [Phụ lục C. Hướng dẫn Thực hành Mô phỏng ModelSim & Danh mục Mã nguồn Giáo trình](Phu_Luc_C_Huong_Dan_ModelSim_Va_Danh_Muc_Ma_Nguon.md)
