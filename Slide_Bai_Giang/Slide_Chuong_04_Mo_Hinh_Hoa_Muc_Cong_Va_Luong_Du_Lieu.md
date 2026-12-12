---
marp: true
theme: default
paginate: true
size: 16:9
header: "Thiết kế Hệ thống Số & Vi mạch với Verilog HDL | Chương 4"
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
# CHƯƠNG 4
## MÔ HÌNH HÓA MỨC CỔNG (GATE-LEVEL) & LUỒNG DỮ LIỆU (DATAFLOW)

- **Giảng viên:** Phan Ngọc Kỳ
- **Học phần:** Thiết kế Hệ thống Số & Vi mạch với Verilog HDL
- **Chuẩn ngôn ngữ:** IEEE 1364-2001 / IEEE 1364-2005
- **Công cụ kiểm chứng & triển khai:** ModelSim 20.1, Intel Quartus Prime Pro, Kit DE25-Standard


---

## Chuẩn Đầu ra & Trọng tâm Chương 4

1. **Cổng Nguyên thủy & Trễ:** Sử dụng đúng cổng logic chuẩn (and, or, xor, buf, not), phân biệt mô hình độ trễ đối xứng / lên-xuống và giới hạn tổng hợp.
2. **Ba trạng thái & I/O Pad:** Nắm rõ 4 bộ đệm bufif/notif và quy tắc kiến trúc: dùng MUX trong lõi chip, chỉ đặt bufif tại biên I/O Pad.
3. **Dataflow & assign:** Thành thạo 3 quy tắc bất biến của phép gán liên tục assign và thiết kế MUX nhiều tầng bằng toán tử điều kiện ?:.
4. **Sinh phần cứng generate:** Làm chủ generate for, generate if, generate case kèm biến genvar và hàm $clog2 tạo thư viện IP tham số hóa.
5. **Mini-Project MCU ALU:** Thiết kế lõi MCU ALU 4-bit (8 phép toán) tích hợp giải mã LED 7 đoạn kép và kiểm chứng vét cạn 2048/2048 tổ hợp.

---

## Cổng Logic Nguyên thủy & Mô hình Độ trễ Trong Mô phỏng

### Cú pháp cổng nguyên thủy & 3 dạng độ trễ

- **Đa ngõ vào (1 ngõ ra, N ngõ vào):** and, nand, or, nor, xor, xnor — chân đầu tiên LUÔN là ngõ ra: and u1 (o_y, i_a, i_b, i_c);
- **Đệm / Đảo (N ngõ ra, 1 ngõ vào):** buf, not — chân cuối cùng là ngõ vào.
- **Trễ 1 tham số #(d):** Trễ đối xứng cho cả cạnh lên, cạnh xuống và tắt (chuyển sang Z).
- **Trễ 2–3 tham số #(tr, tf, tz):** Tách riêng trễ lên (rise), trễ xuống (fall) và trễ turn-off khi mô phỏng mạch chi tiết.
- **Giới hạn tổng hợp:** Mọi độ trễ #(...) đều bị công cụ tổng hợp bỏ qua; chỉ dùng mô phỏng kiểm chứng.

![w:640 center](../Ly_Thuyet/assets/ch04/fig04_04_delay_rise_fall.png)
*Hình 4.3: Dạng sóng mô phỏng cổng logic với độ trễ cạnh lên và cạnh xuống không đối xứng #(t_rise, t_fall).*

> **Cảnh báo trễ quán tính (Inertial Delay):** Xung nhiễu ngắn hơn thời gian trễ cổng bị triệt tiêu trong mô phỏng cổng nguyên thủy — cần chú ý khi khảo sát Glitch.

---

## Quy tắc Kiến trúc Vi mạch: MUX Trong Lõi vs bufif Tại Biên I/O Pad

![w:880 center](../Ly_Thuyet/assets/ch04/fig04_05_tristate_asic_vs_io.png)

*Hình 4.5: Nên tránh bus ba trạng thái bên trong chip (dễ xung đột X / công cụ FPGA chuyển sang MUX); ưu tiên dùng MUX nội bộ và chỉ đặt bufif1 ở biên I/O Pad.*


> **Bốn bộ đệm ba trạng thái:** bufif1 (mở khi en=1), bufif0 (mở khi en=0), notif1 và notif0 (đảo cực ngõ ra). Trong RTL hiện đại thường viết gọn tại biên I/O: assign io_dq = i_oe ? w_tx : 1'bz;

---

## Phép gán Liên tục assign & Toán tử Điều kiện (? :)

### Ba Quy tắc Bất biến của assign

- **1. Vế trái (LHS) bắt buộc là net (wire):** Cấm gán assign vào biến reg.
- **2. Thực thi song song liên tục:** Bất kỳ tín hiệu nào ở vế phải (RHS) đổi giá trị, vế trái lập tức được tính lại (không phụ thuộc thứ tự dòng lệnh).
- **3. Không tạo đa nguồn lái (Multi-driver):** Không gán hai câu assign độc lập vào cùng một đường dây wire (sẽ xung đột ra X khi trái mức).

### Toán tử Điều kiện (?:) & Suy diễn MUX

- **MUX 2:1 chuẩn:** assign o_y = i_sel ? i_d1 : i_d0;
- **MUX 4:1 lồng nhau:** assign o_y = i_sel[1] ? (i_sel[0] ? d3 : d2) : (i_sel[0] ? d1 : d0);
- **Tính tương quan phần cứng:** Toán tử ?: lồng theo điều kiện ưu tiên tạo chuỗi MUX 2:1 nối tiếp; rất gọn cho biểu thức tổ hợp 1–2 tầng.
- **Lưu ý X trong điều kiện:** Khi i_sel = 1'bx mà i_d1 == i_d0, kết quả vẫn giữ nguyên giá trị chung đó; nếu khác nhau mới ra X.

> **Phạm vi sử dụng Dataflow:** Dataflow lý tưởng cho mạch giải mã, bộ cộng/trừ, chuyển mã, so sánh, MUX và logic kết nối; khi mạch có nhiều nhánh phức tạp hoặc cần lưu trạng thái, chuyển sang Behavioral (Chương 5–6).

---

## Bộ Trừ Toàn phần, Giải mã 2:4, So sánh 4-bit & LED 7 đoạn

### ex02_comb_lib_dataflow.v — Các khối tổ hợp nền tảng

```verilog
// 1. Giai ma 2:4 co Enable (Dataflow 1 dong)
assign o_dec = i_en ? (4'b0001 << i_sel) : 4'b0000;

// 2. Bo tru toan phan 1-bit (Full Subtractor)
assign o_diff = i_a ^ i_b ^ i_bin;
assign o_bout = (~i_a & i_b) | (~(i_a ^ i_b) & i_bin);

// 3. Bo so sanh do lon 4-bit (Magnitude Comparator)
assign o_gt = (i_a >  i_b);
assign o_eq = (i_a == i_b);
assign o_lt = (i_a <  i_b);

// 4. Giai ma BCD sang LED 7 doan (Active-Low: 0 = sang)
assign o_seg = (i_bcd == 4'd0) ? 7'b100_0000 :
               (i_bcd == 4'd1) ? 7'b111_1001 :
               ... // 2..9
               7'b111_1111; // Tat neu ngoai 0..9
```

### Điểm mạnh của thư viện Dataflow chuẩn hóa

- **Demux 1:4 & Decoder 2:4:** Dùng phép dịch bit hằng 4'b0001 << i_sel cực kỳ súc tích và tổng hợp tối ưu thành bộ giải mã 4 nhánh.
- **Full Subtractor:** Biểu thức Boole tường minh cho hiệu o_diff và cờ mượn o_bout, dễ ghép nối tiếp thành bộ trừ N-bit.
- **Magnitude Comparator:** So sánh 4-bit bằng >, ==, < trực quan hơn hàng chục cổng rời mà công cụ tổng hợp tự tối ưu cây so sánh.
- **LED 7 đoạn Active-Low:** Đúng chuẩn phần cứng các bo mạch DE2 / DE25-Standard (mức 0 làm sáng đoạn LED).

> **Kế thừa trực tiếp:** Khối giải mã LED 7 đoạn ở đây sẽ dùng ngay cho Mini-Project MCU ALU 4-bit cuối Chương 4 và nâng cấp ở Chương 5–6.

---

## Khai triển Tĩnh Lúc Biên dịch: generate for, generate if & generate case

![w:880 center](../Ly_Thuyet/assets/ch04/fig04_11_generate_for_if_case.png)

*Hình 4.8: Ba dạng khối generate trong Verilog-2001 dùng biến genvar và parameter để nhân bản hoặc chọn lọc phần cứng.*


> **Kỷ luật bắt buộc khi dùng generate (Verilog-2001):** Biến lặp bắt buộc khai báo là genvar; mọi khối begin...end trong generate for PHẢI có nhãn đặt tên (begin : g_fa) để công cụ định danh cây phân cấp g_fa[0].u_fa.

---

## Chuỗi XOR Tuyến tính O(W) vs Cây XOR Cân bằng O(log2 W)

### parity_tree_8b.v — Cây XOR cân bằng 3 tầng (S = $clog2(8))

```verilog
// Chuoi noi tiep O(W): 7 tang cong noi tiep (tre dai!)
// Cay XOR can bang O(log2 W): 4 -> 2 -> 1 (chi 3 tang!)
wire [3:0] w_s1;
wire [1:0] w_s2;

genvar i;
generate
    for (i = 0; i < 4; i = i + 1) begin : g_lv1
        assign w_s1[i] = i_data[2*i] ^ i_data[2*i + 1];
    end
    for (i = 0; i < 2; i = i + 1) begin : g_lv2
        assign w_s2[i] = w_s1[2*i] ^ w_s1[2*i + 1];
    end
endgenerate
assign o_parity = w_s2[0] ^ w_s2[1];
```

### Đánh đổi Diện tích – Tốc độ (Area vs Delay)

- **Cùng diện tích phần cứng:** Cả chuỗi tuyến tính lẫn cây cân bằng 8-bit đều dùng đúng W - 1 = 7 cổng XOR 2 ngõ vào.
- **Rút ngắn mạnh đường tới hạn:** Độ sâu logic giảm từ 7 tầng xuống còn log2(8) = 3 tầng; với bus 64-bit, giảm từ 63 tầng xuống chỉ còn 6 tầng!
- **Tăng tần số hoạt động f_max:** Giảm trực tiếp T_comb trong bất đẳng thức Setup của phân tích STA.
- **Liên kết hàm $clog2:** Số tầng cây S = $clog2(W) tính tự động ngay lúc biên dịch.

> **Tư duy kiến trúc vi mạch:** Cùng số lượng cổng logic nhưng thay đổi cách kết nối (Topology) tạo ra khác biệt gấp nhiều lần về tốc độ xử lý.

---

## Kiến trúc Lõi MCU ALU 4-bit Tích hợp Hiển thị 2 LED 7 đoạn

![w:880 center](../Ly_Thuyet/assets/ch04/fig04_mcu_alu_dual7seg_arch.png)

*Hình 4.9: Sơ đồ tích hợp mcu_alu_display_top (Dataflow thuần túy): ALU 4-bit (8 phép toán) nối khối giải mã 2 chữ số HEX ra 2 LED 7 đoạn.*


> **8 phép toán của MCU ALU 4-bit (i_op[2:0]):** 000: A+B | 001: A-B | 010: A*B | 011: A&B | 100: A|B | 101: A^B | 110: A<<1 | 111: A>>1 — kiểm chứng vét cạn đủ 2048/2048 tổ hợp (8 × 16 × 16) PASS!

---

## Sáu Lỗi Kinh điển ở Mức cổng và Luồng Dữ liệu (Dataflow)

| # | Lỗi phổ biến | Nguyên nhân & Tác hại | Giải pháp chuẩn |
| :--- | :--- | :--- | :--- |
| 1 | Dùng bufif trong lõi chip | Gây xung đột X hoặc thả nổi Z; FPGA không có bufif nội bộ. | Dùng MUX (?:) trong lõi; chỉ đặt bufif ở biên I/O Pad. |
| 2 | Đặt #delay vào cổng/assign RTL | Công cụ tổng hợp bỏ qua #delay → sai lệch với mô phỏng. | Loại bỏ hoàn toàn #delay khỏi mã RTL thiết kế. |
| 3 | Gán assign vào biến reg | Lỗi cú pháp biên dịch Verilog. | Vế trái assign bắt buộc là wire; biến reg chỉ gán trong always. |
| 4 | Đa nguồn lái trên cùng wire | Hai lệnh assign cùng lái 1 wire gây giá trị X. | Gộp điều kiện bằng toán tử ?: hoặc dùng MUX chọn 1 nguồn duy nhất. |
| 5 | Quên nhãn begin : g_x trong generate | Lỗi chuẩn IEEE 1364-2001 khi biên dịch với -vlog01compat. | Luôn đặt tên khối begin : g_ten cho mọi khối generate for. |
| 6 | Tạo vòng lặp tổ hợp assign w = ~w | Tạo mạch dao động tự kích hỏng STA và treo ModelSim. | Mọi vòng hồi tiếp phải đi qua Flip-Flop ở Chương 6. |

> **Kiểm tra tự động:** Chạy vlog -vlog01compat -lint giúp phát hiện ngay các lỗi số 2, 3, 4, 5 trước cả khi bấm nút mô phỏng.

---

## Kịch bản Kiểm chứng Vét cạn Toàn bộ Ví dụ Chương 4

### src/ch04/run_all_ch04.do — Kiểm chứng 0 Errors, 0 Warnings

```tcl
if {[file exists work]} { vdel -lib work -all }
vlib work

vlog -vlog01compat -lint ex01_gates_and_tristate.v   tb_ex01_gates_and_tristate.v
vlog -vlog01compat -lint ex02_comb_lib_dataflow.v    tb_ex02_comb_lib_dataflow.v
vlog -vlog01compat -lint ex03_generate_parity_add.v  tb_ex03_generate_parity_add.v
vlog -vlog01compat -lint ex04_mcu_alu_dual7seg.v     tb_ex04_mcu_alu_dual7seg.v

vsim -c -do "onfinish stop; run -all; quit -f" work.tb_ex01_gates_and_tristate
vsim -c -do "onfinish stop; run -all; quit -f" work.tb_ex02_comb_lib_dataflow
vsim -c -do "onfinish stop; run -all; quit -f" work.tb_ex03_generate_parity_add
vsim -c -do "onfinish stop; run -all; quit -f" work.tb_ex04_mcu_alu_dual7seg
# PASS: mcu_alu_dual7seg verified 2048/2048 cases (0 Errors).
```

### Kết quả kiểm chứng 4 bộ ví dụ

- **ex01_gates_and_tristate:** Đối chiếu cổng nguyên thủy, độ trễ #(tr, tf) và giao tiếp biên I/O Pad.
- **ex02_comb_lib_dataflow:** Kiểm chứng đủ 5 khối: Demux 1:4, Decoder 2:4, Full Subtractor, BCD-7seg và Comparator 4-bit.
- **ex03_generate_parity_add:** Khối Ripple-Carry Adder N-bit, generate if/case và Cây XOR cân bằng O(log2 W).
- **ex04_mcu_alu_dual7seg:** Self-Checking Testbench quét đủ 2048/2048 tổ hợp phép toán + 2 LED 7 đoạn HEX.

> **Cột mốc dự án:** Từ Chương 4 trở đi, mọi Testbench đều là Self-Checking tự in số ca PASS/FAIL để kiểm soát chất lượng thiết kế.

---

## Sáu Nguyên tắc Cốt lõi Chương 4

1. **Gate-level & Trễ:** Cổng nguyên thủy dùng cho netlist/học thuật; mọi #delay chỉ có tác dụng mô phỏng, không tổng hợp.
2. **Cấm Z trong Lõi Chip:** Mạch nội bộ dùng 100% logic 0/1 và MUX; chỉ đặt bufif / inout ở đúng biên chân I/O Pad.
3. **3 Quy tắc assign:** LHS phải là wire, chạy song song liên tục và mỗi wire chỉ có một nguồn lái duy nhất.
4. **Tư duy Cây Cân bằng:** Sắp xếp cây cổng O(log2 W) rút ngắn mạnh đường tới hạn mà không tăng tổng số cổng logic.
5. **generate & genvar:** Dùng generate for/if/case kèm nhãn begin : g_* để tạo IP đa cấu hình ngay lúc biên dịch.
6. **Kiểm chứng Vét cạn:** Với mạch tổ hợp nhỏ (≤ 12 bit đầu vào), luôn viết Testbench quét 100% tổ hợp đầu vào.

---

## Thảo luận trên Lớp & Hệ thống Bài tập Chương 4

### Câu hỏi thảo luận nhanh tại lớp

- **Câu C4.1:** Vì sao kiến trúc vi mạch hiện đại cấm dùng bus ba trạng thái nội bộ dù sách giáo khoa cũ vẫn minh họa kết nối hai bộ đệm bufif vào chung một dây?
- **Câu C4.2:** Phân tích số lượng phần tử phần cứng và đường dẫn phân cấp được tạo ra khi khai triển khối generate for (i = 0; i < 8; i = i + 1) begin : g_bit ... end.
- **Thảo luận nhanh:** Trong Lõi MCU ALU 4-bit, phép nhân 4-bit × 4-bit cần kết quả tối đa mấy bit và hiển thị HEX trên 2 LED 7 đoạn có đủ không?

### Hệ thống Bài tập Về nhà

- **Tài liệu tách riêng:** Xem đầy đủ 12 bài tại Bai_Tap/Bai_Tap_Chuong_04.md.
- **Phần A — Cốt lõi (Bài 4.1 – 4.5):** Bắt lỗi Gate/Dataflow, Demux 1:8, Decoder 3:8, bộ cộng/trừ 4-bit và giải mã LED 7 đoạn cá nhân hóa.
- **Phần B — Nâng cao (Bài 4.6 – 4.10 & Câu C4.1–C4.2):** Bộ dịch xoay Barrel Shifter 8-bit, Cây XOR cân bằng O(log2 W) bằng generate for, mở rộng MCU ALU 4-bit + 2 LED 7 đoạn.

> **Yêu cầu nộp bài & kiểm chứng:** Biên dịch sạch vlog -vlog01compat -lint đạt 0 Errors, 0 Warnings; chạy tự động bằng kịch bản .do và đính kèm ảnh dạng sóng ModelSim.
