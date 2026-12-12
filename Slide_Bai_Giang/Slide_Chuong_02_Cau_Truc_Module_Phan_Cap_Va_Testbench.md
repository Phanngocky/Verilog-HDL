---
marp: true
theme: default
paginate: true
size: 16:9
header: "Thiết kế Hệ thống Số & Vi mạch với Verilog HDL | Chương 2"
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
# CHƯƠNG 2
## CẤU TRÚC MODULE, PHÂN CẤP THIẾT KẾ & NHẬP MÔN TESTBENCH

- **Giảng viên:** Phan Ngọc Kỳ
- **Học phần:** Thiết kế Hệ thống Số & Vi mạch với Verilog HDL
- **Chuẩn ngôn ngữ:** IEEE 1364-2001 / IEEE 1364-2005
- **Công cụ kiểm chứng & triển khai:** ModelSim 20.1, Intel Quartus Prime Pro, Kit DE25-Standard


---

## Chuẩn Đầu ra & Trọng tâm Chương 2

1. **Tư duy Hộp đen:** Phân biệt mạch tổ hợp với mạch tuần tự; thiết kế giao diện Interface tách biệt khỏi phần thực thi bên trong.
2. **Cổng & Quy tắc wire/reg:** Khai báo cổng chuẩn ANSI-C (Verilog-2001) và nắm chắc quy tắc bắt buộc về wire/reg ở trong và ngoài module.
3. **Kết nối Phân cấp:** Khởi tạo module con bằng Named Mapping, quản lý cây phân cấp từ half_adder → full_adder → adder_4bit.
4. **Tham số hóa IP:** Sử dụng parameter, localparam và ghi đè tham số theo tên #(.WIDTH(...)) để tạo khối phần cứng tái sử dụng.
5. **Testbench Cơ sở:** Viết Testbench 4 phần hoàn chỉnh cho mạch tổ hợp và mạch tuần tự có sinh Clock, Reset an toàn trên ModelSim.

---

## Mô hình Hộp đen (Black-box) và Giao diện Cổng (Interface)

![w:880 center](../Ly_Thuyet/assets/ch02/fig02_blackbox_interface.png)

*Hình 2.1: Mô hình Hộp đen — giao tiếp bên ngoài chỉ nhìn thấy chân cổng vào/ra, cô lập hoàn toàn cấu trúc bên trong.*


> **Phân biệt hai họ mạch số:** Mạch tổ hợp có ngõ ra chỉ phụ thuộc ngõ vào hiện tại (không có phần tử nhớ); mạch tuần tự có ngõ ra phụ thuộc cả ngõ vào hiện tại lẫn trạng thái lưu trong Flip-Flop theo xung clock.

---

## Giải phẫu Khối module trong Verilog-2001

### 5 thành phần cơ bản trong một tệp RTL chuẩn

- **Chỉ thị đầu tệp:** `timescale 1ns/1ps và `default_nettype none chặn lỗi sinh dây ngầm 1-bit.
- **Tiêu đề module:** Từ khóa module <tên_module> #(tham số) (danh sách cổng);
- **Khai báo nội bộ:** Đường dây nối wire w_*, thanh ghi reg r_* và hằng cục bộ localparam.
- **Thân thiết kế:** Kết hợp assign (Dataflow), khối always (Behavioral) và khởi tạo module con (Structural).
- **Kết thúc:** Từ khóa endmodule (không có dấu chấm phẩy phía sau).

![w:640 center](../Ly_Thuyet/assets/ch02/fig02_04_module_and_gate_structure.png)
*Hình 2.2: Ánh xạ trực tiếp giữa sơ đồ khối cổng logic và cấu trúc module trong Verilog.*

> **Quy ước đặt tên chuẩn toàn giáo trình:** i_* (ngõ vào), o_* (ngõ ra), io_* (hai chiều), w_* (dây nội bộ), r_* (biến reg), u_* (tên thực thể module con).

---

## Quy tắc Bắt buộc về wire và reg ở Hai Phía Cổng Giao tiếp

![w:880 center](../Ly_Thuyet/assets/ch02/fig02_port_wire_reg_rules.png)

*Hình 2.3: Ma trận quy tắc chọn kiểu wire / reg bên trong module và bên ngoài khi kết nối cổng.*


> **Tóm tắt nhanh tránh lỗi biên dịch:** Cổng input bên trong LUÔN là wire; cổng output nối ra ngoài LUÔN nối vào wire (không nối vào reg); cổng inout hai chiều BẮT BUỘC là wire ở cả hai phía.

---

## Đối chiếu Non-ANSI (Verilog-95) vs ANSI-C (Verilog-2001)

### Verilog-1995 (Non-ANSI — Dài dòng, dễ sót)
```verilog
module mux2_v95 (o_y, i_a, i_b, i_sel);
    output o_y;
    input  i_a, i_b, i_sel;
    wire   o_y;
    wire   i_a, i_b, i_sel;

    assign o_y = i_sel ? i_b : i_a;
endmodule
```

### Verilog-2001 (ANSI-C — Chuẩn công nghiệp)
```verilog
`timescale 1ns/1ps
`default_nettype none

module mux2_v2001 (
    input  wire i_a,
    input  wire i_b,
    input  wire i_sel,
    output wire o_y
);
    assign o_y = i_sel ? i_b : i_a;
endmodule
```

> **Kỷ luật chuẩn Verilog-2001:** Luôn khai báo hướng (input/output/inout), kiểu (wire/reg) và độ rộng bit ngay trong ngoặc tròn tiêu đề module; mỗi cổng trên một dòng để dễ đọc và soát lỗi.

---

## Kết nối theo Vị trí vs Kết nối theo Tên & Xử lý Cổng Hở

### Positional vs Named Port Mapping

- **Theo vị trí (Positional):** and2 u1 (w1, i_a, i_b); — ngắn gọn nhưng cực kỳ dễ nối nhầm khi module có nhiều cổng hoặc thay đổi thứ tự chân.
- **Theo tên (Named — Bắt buộc):** and2 u1 (.i_a(i_a), .i_b(i_b), .o_y(w1)); — rõ ràng, bất biến với thứ tự khai báo cổng.
- **Tên thực thể (Instance Name):** Bắt buộc duy nhất trong cùng cấp module (ví dụ u_and0, u_and1, u_or0).

### Quy tắc Cổng Hở (Unconnected Ports)

- **Cổng output không dùng:** Có thể bỏ trống tường minh .o_cout() hoặc nối vào dây dummy — trình tổng hợp sẽ tự cắt bỏ logic thừa.
- **Cổng input thả nổi (CẤM):** Để hở cổng input làm chân nhận giá trị Z (High-Z) trong mô phỏng và gây nhiễu điện áp trên chip thật!
- **Giải pháp chuẩn cho input:** Luôn kéo cố định về mức hằng tường minh, ví dụ .i_cin(1'b0) hoặc .i_en(1'b1).

> **Kinh nghiệm kiểm tra tĩnh (-lint):** Cờ vlog -vlog01compat -lint của ModelSim lập tức cảnh báo mọi cổng bị bỏ sót hoặc chênh lệch độ rộng bit khi kết nối theo tên.

---

## Ánh xạ 1-1 giữa Sơ đồ Khối Phân cấp và Mã Kết nối Verilog

![w:880 center](../Ly_Thuyet/assets/ch02/fig02_06_hier_code_mapping.png)

*Hình 2.5: Ánh xạ trực tiếp từng khối thực thể u_and0, u_and1, u_or0 và dây nội bộ w_ab, w_cd giữa sơ đồ mạch và mã Verilog.*


> **Tính nhất quán đặt tên:** Đặt tên thống nhất i_*, o_*, w_*, u_* giúp kỹ sư tra cứu tức thì hướng tín hiệu và vị trí vật lý của mọi nút mạng trong toàn hệ thống.

---

## Cây Phân cấp half_adder → full_adder → adder_4bit

### Tổ chức dự án đa tệp chuẩn công nghiệp

- **Kế thừa từ Chương 1:** Tái sử dụng half_adder_dataflow làm 2 tầng ghép thành full_adder_1bit, rồi ghép nối tiếp 4 tầng thành adder_4bit.
- **Đường dẫn phân cấp:** Truy cập tín hiệu sâu trong Testbench bằng dấu chấm, ví dụ tb_adder_4bit.u_dut.u_fa0.w_sum1 (chỉ dùng trong TB, cấm trong RTL).
- **Thư viện dùng chung src/lib/:** Chứa các khối tái sử dụng nhiều chương (half_adder, mux2) để tránh sao chép mã trùng lặp.
- **Quản lý filelist.f:** Liệt kê toàn bộ tệp nguồn theo đúng thứ tự phụ thuộc và biên dịch gọn bằng lệnh vlog -f filelist.f.

![w:640 center](../Ly_Thuyet/assets/ch02/fig02_adder4_hierarchy_tree.png)
*Hình 2.6: Cây phân cấp 3 tầng của bộ cộng gợn sóng 4-bit (adder_4bit).*

> **Cảnh báo biên dịch:** Đường dẫn phân cấp (Hierarchical Name) phá vỡ tính đóng gói hộp đen nên KHÔNG tổng hợp được trong mã thiết kế RTL.

---

## Thiết kế Linh hoạt với parameter, localparam & Ghi đè #(...)

### mux2_param.v — Module tham số hóa & ghi đè theo tên

```verilog
module mux2_param #(
    parameter WIDTH = 4
)(
    input  wire [WIDTH-1:0] i_d0,
    input  wire [WIDTH-1:0] i_d1,
    input  wire             i_sel,
    output wire [WIDTH-1:0] o_y
);
    localparam MAX_IDX = WIDTH - 1;
    assign o_y = i_sel ? i_d1 : i_d0;
endmodule

// Khoi tao 2 thuc the voi do rong khac nhau:
mux2_param #(.WIDTH(8))  u_mux8  (
    .i_d0(w_a8),  .i_d1(w_b8),  .i_sel(i_s), .o_y(o_y8)
);
mux2_param #(.WIDTH(16)) u_mux16 (
    .i_d0(w_a16), .i_d1(w_b16), .i_sel(i_s), .o_y(o_y16)
);
```

### Phân biệt parameter, localparam và defparam

- **parameter:** Hằng số công khai đặt trong #(...) cho phép module cấp trên ghi đè khi khởi tạo thực thể.
- **localparam:** Hằng số nội bộ (VD: chiều rộng địa chỉ tính từ parameter) — KHÔNG thể bị ghi đè từ bên ngoài.
- **Ghi đè theo tên #(.WIDTH(8)):** Chuẩn Verilog-2001 an toàn, rõ ràng khi module có nhiều tham số.
- **Tránh dùng defparam:** Cú pháp cũ Verilog-95 gây khó kiểm soát thứ tự khai triển và đã bị đánh dấu lỗi thời (deprecated) trong SystemVerilog.

> **Giá trị tái sử dụng IP:** Chỉ viết và kiểm chứng một lần duy nhất, sau đó tái sử dụng cùng module cho bus 4-bit, 8-bit, 16-bit hay 32-bit mà không sao chép mã.

---

## Cấu trúc 4 Phần của Testbench & Quan hệ TB – DUT

![w:880 center](../Ly_Thuyet/assets/ch02/fig02_08_tb_dut_and_gate.png)

*Hình 2.7: Kiến trúc Testbench (tb_and_or_top) đóng gói và kích thích DUT (and_or_top) với quy ước r_* lái input, w_* nhận output.*


> **4 thành phần chuẩn của mọi Testbench:** (1) Khai báo module rỗng không cổng; (2) Khai báo reg r_* lái input & wire w_* đọc output; (3) Khởi tạo DUT nối cổng theo tên; (4) Khối initial sinh kích thích, tự kiểm tra (Self-Checking) và gọi $finish.

---

## Mẫu Sinh Xung nhịp và Nhả Reset An toàn trong Testbench

### tb_sync_template.v — Quy chuẩn sinh Clock & Reset

```verilog
`timescale 1ns/1ps
`default_nettype none
module tb_sync_template;
    reg  r_clk, r_rst_n, r_d;
    wire w_q;

    // 1. Sinh xung nhip 100 MHz (chu ky T = 10 ns)
    initial r_clk = 1'b0;
    always #5 r_clk = ~r_clk;

    // 2. Khoi dong va nha Reset an toan tai negedge clk
    initial begin
        r_rst_n = 1'b0; r_d = 1'b0;
        repeat (3) @(negedge r_clk);
        r_rst_n = 1'b1;            // Nha Reset lech canh len!

        @(negedge r_clk) r_d = 1'b1; // Cap du lieu o negedge
        @(posedge r_clk); #1;        // Lay mau sau posedge 1ns
        if (w_q !== 1'b1) $display("FAIL!");
        $finish;
    end
endmodule
```

### 3 kỷ luật quan trọng tránh Race Condition trong TB

- **Khởi tạo r_clk = 1'b0 trước always #5:** Nếu không khởi tạo, ~x vẫn là x mãi mãi — mạch không có xung nhịp!
- **Nhả Reset & lái dữ liệu tại @(negedge r_clk):** Cách xa cạnh lấy mẫu posedge nửa chu kỳ (5 ns), tránh tranh chấp thời gian với DUT.
- **Kiểm tra bằng toán tử !== (4 giá trị):** Phát hiện chính xác cả giá trị X và Z, khác với != có thể bỏ qua X.
- **Chờ #1 sau @(posedge r_clk):** Đợi vùng NBA Update hoàn tất trước khi đọc ngõ ra w_q của Flip-Flop.

> **Thói quen dùng suốt học phần:** Mẫu sinh Clock 100 MHz và lái kích thích tại negedge này sẽ tái sử dụng chuẩn mực ở Chương 6, 7, 8, 9 và toàn bộ 10 bài Lab thực hành.

---

## Các Sai sót Kết nối Phổ biến ở Chương 2 và Cách Phòng tránh

| Lỗi thường gặp | Biểu hiện / Hậu quả | Cách khắc phục chuẩn |
| :--- | :--- | :--- |
| Nối output DUT vào reg trong TB | Lỗi biên dịch: cổng output không thể lái trực tiếp biến reg. | Luôn khai báo wire w_* cho mọi tín hiệu nối tới cổng output của DUT. |
| Kết nối theo vị trí (Positional) | Tráo nhầm chân i_sel với i_d0 hoặc i_clk với i_rst_n khó phát hiện. | Bắt buộc kết nối theo tên .port(signal) cho mọi module con. |
| Lệch độ rộng bit cổng nối | Âm thầm cắt bớt bit cao hoặc điền 0; sinh sai số logic ngầm. | Khai báo khớp độ rộng vector và kiểm tra bằng cờ -lint. |
| Bỏ trống cổng input khi khởi tạo | Ngõ vào bị thả nổi giá trị Z, lan truyền X khắp mạch tổ hợp. | Gán mức hằng tường minh như .i_cin(1'b0) hoặc .i_en(1'b1). |
| Quên khởi tạo r_clk trong TB | Biến r_clk giữ mãi giá trị X vì ~1'bx = 1'bx. | Luôn viết initial r_clk = 1'b0; trước always #5 r_clk = ~r_clk;. |

> **Tiêu chuẩn nghiệm thu mã nguồn:** Mọi bài thiết kế và Testbench nộp bài phải vượt qua vlog -vlog01compat -lint với đúng 0 Errors và 0 Warnings.

---

## Biên dịch Đa tệp bằng filelist.f và Kịch bản run_all_ch02.do

### src/ch02/run_all_ch02.do — Tự động hóa kiểm chứng Chương 2

```tcl
# Khoi tao thu vien work
if {[file exists work]} { vdel -lib work -all }
vlib work

# Bien dich da tep dung chung tu src/lib/ va src/ch02/
vlog -vlog01compat -lint -f filelist.f

# Chay lan luot 4 bo Testbench kiem chung
vsim -c -do "onfinish stop; run -all; quit -f" work.tb_ex01_and_or_hier
vsim -c -do "onfinish stop; run -all; quit -f" work.tb_ex02_adder_4bit
vsim -c -do "onfinish stop; run -all; quit -f" work.tb_ex03_param_mux_dec
vsim -c -do "onfinish stop; run -all; quit -f" work.tb_ex04_sync_tb_demo
```

### 4 bộ ví dụ đã kiểm chứng 0 Errors, 0 Warnings

- **ex01_and_or_hier:** Ghép phân cấp 2 cổng AND + 1 cổng OR minh họa ánh xạ sơ đồ – mã.
- **ex02_adder_4bit:** Kế thừa half_adder (src/lib/) → full_adder_1bit → adder_4bit (quét đủ 512 tổ hợp PASS).
- **ex03_param_mux_dec:** Kế thừa MUX 2:1 tạo MUX 4:1 tham số hóa và Decoder 3:8 phân cấp.
- **ex04_sync_tb_demo:** Mẫu Testbench mạch tuần tự có xung nhịp 100 MHz, nhả Reset ở negedge.

> **Mở dạng sóng kiểm tra trực quan:** Khi chạy giao diện GUI ModelSim, bỏ cờ -c và dùng add wave -r /*; run -all; wave zoom full để quan sát từng mức tín hiệu nội bộ.

---

## Sáu Nguyên tắc Cốt lõi Chương 2

1. **Thiết kế Hộp đen:** Tách rạch ròi giao diện cổng vào/ra khỏi cách cài đặt bên trong để dễ thay thế và bảo trì.
2. **Khai báo ANSI-C:** Dùng chuẩn Verilog-2001 kèm `default_nettype none; ghi rõ hướng, kiểu wire/reg và độ rộng bit.
3. **Quy tắc wire / reg:** Bên trong input luôn là wire; bên ngoài output luôn nối vào wire; inout là wire ở cả hai phía.
4. **Named Port Mapping:** Luôn kết nối cổng theo tên .port(sig), không để hở chân input và giữ đúng độ rộng bus.
5. **Tham số hóa bằng #():** Dùng parameter cho cấu hình ngoài, localparam cho hằng nội bộ; không nên dùng defparam.
6. **Testbench 4 phần sạch:** Sinh Clock từ giá trị khởi tạo 0, lái kích thích & nhả Reset ở negedge, tự kiểm tra bằng !==.

---

## Thảo luận trên Lớp & Hệ thống Bài tập Chương 2

### Câu hỏi thảo luận nhanh tại lớp

- **Câu C2.1:** Tại sao cổng input của một module luôn phải có kiểu wire bên trong, trong khi tín hiệu cấp cho nó từ Testbench thường khai báo là reg?
- **Câu C2.2:** Vì sao tên đường dẫn phân cấp (u_dut.u_fa0.w_s) hoạt động tốt trong Testbench nhưng không được phép viết bên trong mã RTL cần tổng hợp?
- **Câu hỏi mở:** Điều gì xảy ra nếu trong Testbench bỏ quên dòng initial r_clk = 1'b0; mà chỉ viết always #5 r_clk = ~r_clk;?

### Hệ thống Bài tập Về nhà

- **Tài liệu tách riêng:** Xem đầy đủ 12 bài tại Bai_Tap/Bai_Tap_Chuong_02.md (cá nhân hóa theo D2, D1, D0).
- **Phần A — Cốt lõi (Bài 2.1 – 2.5):** Bắt lỗi wire/reg, chuyển Non-ANSI → ANSI-C, phân cấp MUX 4:1, Decoder 3:8 và Full Adder 1-bit.
- **Phần B — Nâng cao (Bài 2.6 – 2.10):** Bộ cộng/trừ bù 2 có cờ tràn, tham số hóa module độ rộng W = 5 + (D0 mod 4) kèm kiểm thử ngẫu nhiên $random, và phân tích câu hỏi C2.1–C2.2.

> **Yêu cầu nộp bài & kiểm chứng:** Biên dịch sạch vlog -vlog01compat -lint đạt 0 Errors, 0 Warnings; chạy tự động bằng kịch bản .do và đính kèm ảnh dạng sóng ModelSim.
