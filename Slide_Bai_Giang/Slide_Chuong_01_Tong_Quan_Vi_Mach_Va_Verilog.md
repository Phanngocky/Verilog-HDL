---
marp: true
theme: default
paginate: true
size: 16:9
header: "Thiết kế Hệ thống Số & Vi mạch với Verilog HDL | Chương 1"
footer: "GV: Phan Ngọc Kỳ — Chuẩn IEEE 1364-2001/2005 — Kit FPGA DE25-Standard (Intel Agilex 5)"
style: |
  section {
    font-family: 'Segoe UI', 'Calibri', sans-serif;
    background-color: #F8FAFC;
    color: #0F172A;
    font-size: 22px;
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
    font-size: 17px;
    width: 100%;
  }
  th {
    background-color: #0F2B46;
    color: #FFFFFF;
  }
---

<!-- _class: lead -->
# CHƯƠNG 1
## TỔNG QUAN VỀ QUY TRÌNH THIẾT KẾ VI MẠCH & NGÔN NGỮ VERILOG

- **Giảng viên:** Phan Ngọc Kỳ
- **Học phần:** Thiết kế Hệ thống Số & Vi mạch với Verilog HDL
- **Chuẩn ngôn ngữ:** IEEE 1364-2001 / IEEE 1364-2005
- **Công cụ kiểm chứng & triển khai:** ModelSim 20.1, Intel Quartus Prime Pro, Kit DE25-Standard

---

## Mục tiêu & Chuẩn đầu ra Chương 1

Sau khi hoàn thành chương này, người học đạt được 5 chuẩn đầu ra cốt lõi:

1. **Phân biệt ASIC và FPGA:** Nắm vững luồng thiết kế từ bản đặc tả đến phần cứng vật lý.
2. **Phân định Mô phỏng (Simulation) và Tổng hợp (Synthesis):** Nhận thức ranh giới giữa sự kiện phần mềm ảo và mạch phần cứng thật.
3. **Chuyển đổi Tư duy Thiết kế:** Từ lập trình tuần tự (C/Python) sang **tư duy phần cứng song song**.
4. **Làm chủ 5 Phong cách Mô hình hóa Verilog:** *Behavioral, Dataflow, Gate-level, Structural, Switch-level* trên cùng mạch mẫu kế thừa.
5. **Quy trình Kiểm chứng ModelSim:** Biên dịch `-vlog01compat -lint` (0 Errors, 0 Warnings) và tự động hóa bằng kịch bản `.do`.

---

## 1.1. Luồng Thiết kế Vi mạch số (Digital Design Flow)

- **Thách thức phần cứng:** Đúc chip ASIC (*tape-out*) tốn hàng triệu USD và nhiều tháng chế tạo — không thể vá lỗi sau khi sản xuất.
- **Công cụ EDA:** Kiểm chứng chặt chẽ nhiều chặng trên máy tính trước khi hiện thực vật lý.
- **6 chặng cốt lõi:**
  1. Đặc tả kỹ thuật (*Specification*)
  2. Nhập thiết kế RTL (*Design Entry*)
  3. Testbench & Mô phỏng chức năng (*Pre-synthesis Sim*)
  4. Tổng hợp logic (*Logic Synthesis*) & Pre-layout STA sơ bộ
  5. **Place & Route (Bố trí & Đi dây vật lý)**
  6. **Sign-off STA & Mô phỏng hậu định tuyến (Netlist + SDF)** → **FPGA (Bitstream)** hoặc **ASIC (DRC/LVS + GDSII)**

![width:480px](../Ly_Thuyet/assets/ch01/fig01_01_digital_design_flow.png)

---

## 1.1.2 – 1.1.3. Mạch mẫu `half_adder` & Vai trò Testbench

- **Mạch tham chiếu kế thừa:** Bộ cộng bán phần 1-bit `half_adder` (`o_sum = i_a ^ i_b`, `o_carry = i_a & i_b`).

| `i_a` | `i_b` | `o_sum` | `o_carry` |
| :---: | :---: | :---: | :---: |
| 0 | 0 | 0 | 0 |
| 0 | 1 | 1 | 0 |
| 1 | 0 | 1 | 0 |
| 1 | 1 | 0 | 1 |

- **Testbench không phải phần cứng và không tổng hợp được.** Nhiệm vụ:
  1. Nối dây vào thiết kế cần kiểm tra (**DUT**).
  2. Tạo xung nhịp, Reset và cấp tổ hợp kích thích (*Stimuli*).
  3. Đọc ngõ ra và so sánh tự động với kỳ vọng (*Self-Checking*).

![width:400px](../Ly_Thuyet/assets/ch01/fig01_02_testbench_flow.png)

---

## 1.1.3. Kiểm chứng Hiện đại trong Công nghiệp Vi mạch

- Trong dự án vi mạch thương mại, khâu **Kiểm chứng (*Verification*)** thường chiếm **60% – 70%** tổng nguồn lực và thời gian.
- Hai kỹ thuật bổ trợ cho quy mô SoC lớn:
  - **Assertion Verification:** Nhúng phát biểu kiểm tra tính chất logic trực tiếp vào RTL; lập tức dừng và báo vị trí vi phạm khi xảy ra bất thường giao thức.
  - **Formal Verification:** Dùng công cụ toán học chứng minh thiết kế thỏa mãn đặc tả với **mọi tổ hợp ngõ vào** mà không cần quét từng vector.

![width:420px](../Ly_Thuyet/assets/ch01/fig01_04_assertion_verification.png)

---

## 1.1.4. So sánh Toàn diện: FPGA vs ASIC

| Tiêu chí so sánh | Hướng thiết kế FPGA | Hướng thiết kế ASIC |
| :--- | :--- | :--- |
| **Linh kiện đích** | LUT, Flip-Flop, BRAM, DSP có sẵn trên chip mảng khả trình. | Thư viện ô chuẩn (*Standard Cell*) và đi dây kim loại trên silicon. |
| **Chi phí khởi đầu (NRE)** | Rất thấp; bo mạch thí nghiệm tái sử dụng cho nhiều dự án. | Rất cao (hàng triệu USD bản quyền EDA và mặt nạ quang học). |
| **Sửa lỗi sau chế tạo** | Nạp lại tệp **Bitstream** (`.sof`/`.bit`) trong vài giây. | Không thể sửa phần cứng đã đúc; lỗi nặng phải đúc lại đợt mới. |
| **Hiệu năng & Công suất** | Trung bình; chịu tải ký sinh mạng chuyển mạch lập trình. | Tối ưu cao nhất về tần số, diện tích và năng lượng tiêu thụ. |
| **Thời gian ra thị trường** | Ngắn (tuần/tháng), phù hợp tạo mẫu hoặc sản lượng vừa. | Dài (12 – 24 tháng), hiệu quả kinh tế khi sản xuất hàng triệu chip. |

---

## 1.2. Ranh giới Cốt lõi: Mô phỏng vs Tổng hợp

> **Nguyên lý nền tảng:** Mã chạy đúng trên phần mềm mô phỏng **KHÔNG đồng nghĩa** với việc tổng hợp được thành phần cứng hoạt động đúng.

| Đặc tính | Trình mô phỏng (*Simulator — ModelSim*) | Công cụ tổng hợp (*Synthesizer — Quartus/DC*) |
| :--- | :--- | :--- |
| **Cơ chế** | Diễn giải theo **Hàng đợi Sự kiện** trên trục thời gian ảo. | Suy diễn và ánh xạ sang **phần cứng vật lý** (Cổng, MUX, FF). |
| **Chỉ thị `#delay`, `initial`, `$display`** | Thực thi bình thường trong mô phỏng. | Bỏ qua hoặc báo lỗi (không tồn tại linh kiện tương ứng). |

### Ba tình huống khi biên dịch mã Verilog
1. **Synthesizable RTL:** Mô phỏng đúng và phần cứng hoạt động khớp 100%.
2. **Simulation-Only Constructs:** Dùng `#delay`, `initial`, `$display` — công cụ tổng hợp **bỏ qua trễ `#5` kèm cảnh báo** (phần cứng thật không có trễ ảo) hoặc báo lỗi với cấu trúc không tổng hợp được.
3. **Simulation-Synthesis Mismatch (Nguy hiểm nhất):** Tổng hợp được nhưng mô phỏng chạy lệch với mạch thật (thường do thiếu tín hiệu trong danh sách độ nhạy).

---

## 1.2.2. Ví dụ 1.1: Tách Mã sạch & Phản mẫu (`ex01_rtl_good.v` / `ex01_antipatterns.v`)

```verilog
// Tep sach ex01_rtl_good.v (0 Errors, 0 Warnings):
`timescale 1ns/1ps
`default_nettype none
assign o_y = i_a & i_b;

// Tep PHAN MAU ex01_antipatterns.v (co y minh hoa, co canh bao du kien):
assign #5 o_y = i_a & i_b;             // #5 bi bo qua khi tong hop!
always @(i_a) o_sum = i_a ^ i_b;       // Thieu i_b trong do nhay -> Mismatch!
```

- **Tại 20 ns & 40 ns:** Chỉ `i_b` đổi, `i_a` giữ nguyên → ModelSim **không kích hoạt** `always @(i_a)` nên giữ `o_sum = 0`, nhưng phần cứng thật vẫn là cổng `XOR` ra `1`!
- **Lưu ý `#5`:** `assign #5` là trễ quán tính; nếu đặt `#5` trong `always` thì chặn cả tiến trình $5\text{ ns}$ (bỏ qua sự kiện đổi trong cửa sổ $5\text{ ns}$ và lấy mẫu ở cuối cửa sổ).
- **Nguyên tắc thiết kế bắt buộc:** Luôn dùng **`always @(*)`** cho mọi khối tổ hợp.

---

## 1.2.3 – 1.2.4. Tổng hợp Logic & Phân tích Định thời Tĩnh (STA)

- **4 chặng bên trong Bộ Tổng hợp Logic:**
  1. *Analysis & Elaboration* (Phân tích cú pháp & khai triển phân cấp)
  2. *Generic Technology-Independent Synthesis* (Lưới cổng Boole & FF tổng quát)
  3. *Logic Optimization* (Tối giản diện tích và số tầng logic)
  4. *Technology Mapping* (Ánh xạ sang LUT FPGA hoặc Standard Cell ASIC)
- **Phân tích Định thời Tĩnh (STA):**
  - Xác định **đường găng (*Critical Path*)** → quyết định chu kỳ tối thiểu $T_{\min}$ và tần số tối đa $f_{\max} = 1/T_{\min}$.
  - Kiểm tra ràng buộc **Setup Time** ($T_{su}$) và **Hold Time** ($T_h$).
- **Post-synthesis Simulation (Netlist + SDF):** Phát hiện xung nhọn tạm thời (*Glitch/Hazard*).

![width:450px](../Ly_Thuyet/assets/ch01/fig01_05_synthesis_stages.png)

---

## 1.3. Tư duy Phần cứng Song song vs Lập trình Tuần tự

| Khía cạnh | Phần mềm Tuần tự (C / Python) | Phần cứng Song song (Verilog HDL) |
| :--- | :--- | :--- |
| **Kiến trúc thực thi** | CPU Von Neumann: nạp và chạy từng lệnh nối tiếp. | Tập hợp các khối mạch vật lý chạy **đồng thời liên tục**. |
| **Ví dụ phép tính** | `y = a + b; z = y * c;` chạy qua ALU theo chu kỳ máy. | `assign y = a + b; assign z = y * c;` hàn cố định bộ cộng nối bộ nhân. |
| **Thứ tự dòng lệnh** | Thay đổi thứ tự dòng làm sai kết quả thuật toán. | Thứ tự các câu `assign` hoặc khối `always` độc lập **không đổi mạch**. |

- **Hệ sinh thái HDL công nghiệp:**
  - **Verilog HDL (IEEE 1364):** Cú pháp súc tích, phổ biến trong thiết kế RTL thương mại.
  - **VHDL (IEEE 1076):** Kiểu dữ liệu chặt chẽ, phổ biến ở châu Âu & hàng không vũ trụ.
  - **SystemVerilog (IEEE 1800):** Mở rộng RTL an toàn + kiểm chứng hướng đối tượng UVM.
  - **SystemC / Chisel:** Mô hình hóa kiến trúc hệ thống bậc cao & bộ xử lý RISC-V.

---

## 1.4. Các Chuẩn IEEE Verilog & Phòng tránh Lỗi Ngầm định

### Lịch sử Chuẩn hóa IEEE
1. **IEEE 1364-1995 (Verilog-95):** Khai báo cổng rời rạc, chưa có mảng đa chiều.
2. **IEEE 1364-2001 (Verilog-2001 — Chuẩn chính của giáo trình):** Khai báo cổng ANSI-C, `always @(*)`, `localparam`, `generate`, toán học `signed`, mảng 2 chiều.
3. **IEEE 1364-2005 (Verilog-2005):** Bổ sung hàm `$clog2` tính độ rộng bus tham số hóa.
4. **IEEE 1800 (SystemVerilog):** Chuẩn hợp nhất thiết kế & kiểm chứng hiện đại.

### Hai lỗi ngầm định nguy hiểm & Kỷ luật bắt buộc
- **`implicit wire` 1-bit:** Gõ nhầm tên bus 8-bit bị tự động tạo dây 1-bit, âm thầm cắt mất 7 bit cao!
- **Ép kiểu độ rộng bit âm thầm:** Cắt bit cao nếu đích hẹp hơn; thường bù `0` với số không dấu (`unsigned`) hoặc mở rộng dấu với `signed` (chi tiết ngữ cảnh biểu thức ở Chương 3).
- **Kỷ luật bắt buộc:** Đặt `` `default_nettype none `` ở đầu tệp và biên dịch với `-lint` đạt **0 Errors, 0 Warnings**.

---

## 1.5.1. Tháp 6 Cấp độ Trừu tượng Phần cứng

![w:860 center](../Ly_Thuyet/assets/ch01/fig01_abstraction_levels_pyramid.png)

- **Tầng RTL** mô tả hệ thống bằng **Thanh ghi lưu trạng thái** + **Logic tổ hợp biến đổi dữ liệu** giữa các nhịp xung đồng hồ.

---

## 1.5.2. Năm Phong cách Mô hình hóa Verilog (`half_adder` — Phần 1)

### 1. Gate-level (Mức cổng)
```verilog
module half_adder_gate (input wire i_a, i_b, output wire o_sum, o_carry);
    xor u_xor (o_sum,   i_a, i_b);
    and u_and (o_carry, i_a, i_b);
endmodule
```

### 2. Dataflow (Luồng dữ liệu)
```verilog
module half_adder_dataflow (input wire i_a, i_b, output wire o_sum, o_carry);
    assign o_sum   = i_a ^ i_b;
    assign o_carry = i_a & i_b;
endmodule
```

### 3. Behavioral (Hành vi)
```verilog
module half_adder_behav (input wire i_a, i_b, output reg o_sum, o_carry);
    always @(*) begin
        o_sum = i_a ^ i_b; o_carry = i_a & i_b;
    end
endmodule
```
*(Ghi chú: Từ khóa `reg` trong `always @(*)` chỉ là quy ước cú pháp, không sinh Flip-Flop).*

---

## 1.5.2. Năm Phong cách Mô hình hóa (Phần 2: Structural & Switch-level)

- **4. Structural:** Khởi tạo module con và nối dây phân cấp tầng đỉnh (`cell_xor2 u_sum (.i_x(i_a), .i_y(i_b), .o_z(o_sum));`).
- **5. Switch-level:** Mô tả transistor CMOS (`pmos`, `nmos`, `supply1`, `supply0`) — dùng cho thư viện ô chuẩn, **không dùng tổng hợp RTL**.

| Phong cách | Từ khóa đặc trưng | Tổng hợp RTL | Ứng dụng điển hình |
| :--- | :--- | :---: | :--- |
| **Behavioral** | `always`, `if-else`, `case` | Rất tốt | Mạch tuần tự, FSM, logic rẽ nhánh phức tạp |
| **Dataflow** | `assign`, `^ & \| ?:` | Tốt (không `#delay`, tránh `/`, `%`, `**` biến) | Biểu thức Boole, MUX, phép toán bus tổ hợp |
| **Gate-level** | `and`, `or`, `xor`, `not` | Netlist | Đầu ra sau tổng hợp hoặc chèn cell chuyên biệt |
| **Structural** | Khởi tạo `u_name (...)` | Rất tốt | Tích hợp hệ thống phân cấp tầng trên cùng |
| **Switch-level** | `pmos`, `nmos`, `cmos` | Không | Thiết kế thư viện ô chuẩn bán dẫn tùy biến |

> **Thực tế công nghiệp:** Hơn 90% mã RTL là sự phối hợp giữa **Dataflow** + **Behavioral** (lõi) và **Structural** (tích hợp tầng đỉnh).

---

## 1.5.3 – 1.5.4. Kế thừa sang RTL Đồng bộ & Ôn tập MUX 2:1

### Kế thừa `half_adder_dataflow` thành `half_adder_rtl_sync`
```verilog
half_adder_dataflow u_comb (
    .i_a(i_a), .i_b(i_b), .o_sum(w_sum_comb), .o_carry(w_carry_comb)
);
always @(posedge i_clk or negedge i_rst_n) begin
    if (!i_rst_n) begin o_sum <= 1'b0; o_carry <= 1'b0; end
    else          begin o_sum <= w_sum_comb; o_carry <= w_carry_comb; end
end
```

- **Mô hình RTL chuẩn mực:** **Logic tổ hợp** + **Flip-Flop chốt đồng bộ** (xóa Reset bất đồng bộ tức thời tại `59 ns` giữa chu kỳ clock `55–65 ns`, đồng thời chống lan truyền Glitch sang tầng sau).
- **Kế thừa MUX 2:1 sang Chương 2:**
  - `assign o_y = i_sel ? i_d1 : i_d0;` (kiểm chứng đối chiếu 4 phong cách đạt `PASS 8/8 tổ hợp`).

---

## 1.6. Quy trình Biên dịch & Kiểm chứng trên ModelSim

### 4 bước chuẩn hóa kiểm chứng và quan sát dạng sóng
```tcl
# Bước 1: Khởi tạo thư viện làm việc chuẩn
vlib work
vmap work work

# Bước 2: Biên dịch tệp sạch (0 Errors, 0 Warnings) và tệp phản mẫu (cảnh báo dự kiến)
vlog -vlog01compat -lint ex01_rtl_good.v ex01_antipatterns.v tb_ex01_sim_vs_synth.v

# Bước 3: Nạp mô phỏng, giữ đầy đủ khả năng truy cập tín hiệu nội bộ
vsim -voptargs=+acc work.tb_ex01_sim_vs_synth

# Bước 4: Hiển thị dạng sóng toàn bộ hệ thống và chạy mô phỏng
add wave -r /*
run -all
wave zoom full
```

- **Tự động hóa bằng kịch bản Tcl:** Gõ `do run_all_ch01.do` trên cửa sổ Transcript.
- **Tăng tốc gỡ lỗi:** Sau khi sửa mã và `vlog` lại, chỉ cần gõ `restart -f; run -all`.

---

## 1.7. Sáu Nguyên tắc Cốt lõi Chương 1

1. **Toàn vẹn quy trình thiết kế:** Đặc tả → RTL → Mô phỏng → Tổng hợp & Pre-STA → Place & Route → Sign-off STA / SDF → Bitstream / GDSII.
2. **Ranh giới Simulation vs Synthesis:** Không đưa `#delay`, `initial`, `$display` vào mã thiết kế RTL tổng hợp.
3. **Danh sách độ nhạy đầy đủ:** Dùng `always @(*)` cho mọi khối tổ hợp để triệt tiêu sai lệch mô phỏng – tổng hợp.
4. **Tư duy phần cứng song song:** Mọi khối mạch và dây dẫn hoạt động đồng thời; thứ tự dòng lệnh `assign` không đổi phần cứng.
5. **Bộ ba phong cách chủ lực:** **Dataflow** + **Behavioral** cho lõi chức năng, **Structural** cho ghép nối phân cấp tầng đỉnh.
6. **Kỷ luật mã sạch:** Luôn khai báo `` `default_nettype none ``, dùng `-lint` và đạt **0 Errors, 0 Warnings**.

---

## 1.8. Thảo luận trên Lớp & Bài tập Về nhà

### Câu hỏi thảo luận nhanh tại lớp
1. **Câu C1.1:** Khối `always @(in_a) out_y = in_a & in_b;` cho giá trị `x` nếu chưa kích hoạt lần đầu, ngẫu nhiên trùng khớp ở $10\text{–}20\text{ ns}$ và **chỉ lệch thật ở** $30\text{–}40\text{ ns}$ — giải thích vì sao?
2. **Câu C1.2:** So sánh khả năng chống lan truyền **Glitch** giữa `assign out_s = in_a + in_b;` và `always @(posedge clk) out_s <= in_a + in_b;`.

### Hệ thống Bài tập Về nhà (Cá nhân hóa 4–10 biến thể theo $M = (D_1 + D_0) \bmod 4$ và $D_2$)
- **Phần A — Cốt lõi (Bắt buộc):**
  - Bài 1.1: Luồng thiết kế (STA sau P&R) & so sánh C vs Verilog.
  - Bài 1.2 – 1.4: Cổng phổ quát NAND2/NOR2 (8 biến thể), hàm 2 biến có Enable (8 biến thể), MUX 2:1 đa bit & Decoder (8 biến thể).
  - Bài 1.5: Rút gọn Karnaugh với tập **10 giá trị không suy biến** $\mathcal{S} = \{1,2,4,6,7,8,9,11,13,14\}$.
- **Phần B — Nâng cao:** Bài 1.6 (4 biến thể Mismatch chắc chắn lệch), Bài 1.7–1.9 (4 biến thể mỗi bài), Bài 1.10 (8 biến thể Reset & cạnh clock).
