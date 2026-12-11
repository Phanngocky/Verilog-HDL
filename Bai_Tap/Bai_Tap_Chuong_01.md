# Bài tập Chương 1. Làm quen Thiết kế Mạch số, Proteus và Mô phỏng ModelSim

> **Tài liệu lý thuyết tương ứng:** [Chương 1 (`Ly_Thuyet/Chuong_01_Tong_Quan_Vi_Mach_Va_Verilog.md`)](../Ly_Thuyet/Chuong_01_Tong_Quan_Vi_Mach_Va_Verilog.md)  
> **Tra cứu nhanh:** [Phụ lục A — Cú pháp Verilog-2001/2005](../Ly_Thuyet/Phu_Luc_A_Bang_Tra_Cuu_Nhanh_Verilog_2001.md) · [Phụ lục C — Hướng dẫn ModelSim](../Ly_Thuyet/Phu_Luc_C_Huong_Dan_ModelSim_Va_Danh_Muc_Ma_Nguon.md)

---

> **Định hướng Chương 1:** Ở tuần học đầu tiên, sinh viên chưa học sâu cú pháp lập trình Verilog nên trọng tâm bài tập là **tư duy thiết kế sơ đồ khối**, **lắp mạch IC số trên Proteus**, **rút gọn logic bằng bìa Karnaugh (Các-nô)** và **chạy thử một số bài ví dụ đơn giản có sẵn trên ModelSim** để làm quen quy trình mô phỏng.

---

### PHẦN A: THIẾT KẾ SƠ ĐỒ KHỐI, MẠCH IC SỐ (PROTEUS) VÀ BÌA KARNAUGH

#### Bài 1.1: Luồng thiết kế vi mạch số & So sánh bản chất C vs Verilog
1. Vẽ lại sơ đồ luồng thiết kế số tổng quát từ Đặc tả kỹ thuật đến Chip vật lý (theo Hình 1.1 & 1.2 của Chương 1), phân biệt rõ các bước mô phỏng kiểm chứng chức năng trước tổng hợp và sau đặt dây.
2. Quan sát hai đoạn mã minh họa:
   - Trong ngôn ngữ C: `y = a + b; z = y * c;`
   - Trong Verilog: `assign y = a + b; assign z = y * c;`
   
   Trình bày ngắn gọn sự khác nhau về bản chất thực thi: vi điều khiển/CPU chạy tuần tự từng lệnh như thế nào, còn mạch phần cứng từ Verilog lan truyền tín hiệu song song qua dây dẫn và cổng logic ra sao?

---

#### Bài 1.2: Thiết kế Sơ đồ khối Bộ đếm lên từ 00 đến 99
Thiết kế sơ đồ khối tổng quát cho hệ thống **Bộ đếm thập phân 2 chữ số (đếm lên `00 → 01 → ... → 99 → 00`)** hiển thị trên 2 LED 7 thanh:
1. **Phân rã hệ thống thành các khối chức năng rõ ràng:**
   - **Khối tạo xung nhịp (`Clock Generator`):** Tạo xung vuông tần số $1\,\text{Hz}$ (chu kỳ $1\,\text{s}$).
   - **Khối đếm BCD hàng đơn vị (`BCD Counter 0–9`):** Đếm từ `0` đến `9` theo xung nhịp; khi tràn từ `9` về `0` thì phát tín hiệu nhớ (`Carry / RCO`) sang tầng kế tiếp.
   - **Khối đếm BCD hàng chục (`BCD Counter 0–9`):** Nhận xung nhớ từ hàng đơn vị để tăng từ `0` đến `9`.
   - **Hai khối giải mã BCD sang LED 7 thanh (`BCD-to-7Seg Decoder`):** Chuyển mã nhị phân 4-bit ($D, C, B, A$) thành 7 tín hiệu điều khiển các thanh $a, b, c, d, e, f, g$.
   - **Khối hiển thị:** 2 LED 7 thanh (hàng chục và hàng đơn vị).
2. **Yêu cầu vẽ và chú thích:**
   - Vẽ sơ đồ khối hoàn chỉnh, ghi rõ tên các tín hiệu và độ rộng bit giữa các khối (`CLK`, `RST`, `BCD_U[3:0]`, `BCD_T[3:0]`, `Carry`, `SEG_U[6:0]`, `SEG_T[6:0]`).
   - Giải thích nguyên lý tại sao mạch đếm được đúng từ `00` đến `99` rồi tự động quay lại `00` mà không đếm lên `A–F`.

---

#### Bài 1.3: Lắp ráp và Chạy mô phỏng Bộ đếm 00 → 99 bằng IC số trên Proteus
Từ sơ đồ khối đã phân tích ở **Bài 1.2**, sinh viên thiết kế sơ đồ nguyên lý chi tiết và chạy mô phỏng trên phần mềm **Proteus**:

1. **Gợi ý lựa chọn IC số họ 74xx thông dụng:**
   - **Tạo xung nhịp (`CLK`):**
     - *Chế độ tự động:* Dùng nguồn xung `DCLOCK` (`1 Hz` để quan sát mắt thường hoặc `1 kHz` khi đo trên Logic Analyzer) hoặc mạch dao động `NE555`.
     - *Chế độ bấm tay (bắt buộc thử nghiệm):* **Thay nguồn xung `1 Hz / 1 kHz` bằng nút nhấn `BUTTON`** kết hợp điện trở kéo (`10 kΩ`) để cấp từng xung `CLK` thủ công, kết hợp công tắc/nút nhấn cho chân **`EN`** (cho phép đếm, dùng chân `ENT/ENP` của `74LS160` hoặc qua cổng `AND` với `CLK`) và nút nhấn **`RST`** (xóa về `00`).
   - **IC đếm BCD (`0–9`):**
     - *Gợi ý 1:* **`74LS90`** (IC đếm thập phân bất đồng bộ, cấu hình chia 10 bằng cách nối `QA` vào `CLKB`, dùng cặp chân `R0(1), R0(2)` để Reset về `0`; nối ngõ ra `QD` của hàng đơn vị sang `CLKA` của hàng chục).
     - *Gợi ý 2:* **`74LS192`** hoặc **`74LS160`** (IC đếm BCD đồng bộ; nối chân `TCU` / `RCO` của hàng đơn vị sang xung đếm lên `CPU` / `CLK` của hàng chục).
   - **IC giải mã BCD sang LED 7 thanh:**
     - Nếu dùng **LED 7 thanh Anode chung (`7SEG-COM-ANODE`)**: chọn IC **`74LS47`** (ngõ ra tích cực mức thấp, nối chân chung LED lên `VCC +5V`).
     - Nếu dùng **LED 7 thanh Cathode chung (`7SEG-COM-CATHODE`)**: chọn IC **`74LS48`** (ngõ ra tích cực mức cao, nối chân chung LED xuống `GND`).
   - **Linh kiện phụ trợ:** Điện trở hạn dòng $220\,\Omega\text{–}330\,\Omega$ (hoặc thanh điện trở `RESPACK-7`), nút nhấn `BUTTON` + điện trở kéo để tạo `CLK`, `EN`, `RST`, và cổng logic (`74LS08` AND2 / `74LS00` NAND2 + `74LS32` OR2) cho mạch tự động xóa.
   - **Tự động Reset về `00` khi đếm đến `81` (bộ đếm Mod-81: `00 → 80 → 00`):**
     - Phân tích mã BCD của số `81`: hàng chục là `8` (`1000`, có `QD_T = 1`) và hàng đơn vị là `1` (`0001`, có `QA_U = 1`).
     - Vì `81` là trạng thái đầu tiên xuất hiện đồng thời `QD_T = 1` và `QA_U = 1`, sinh viên dùng cổng **`AND2` (`74LS08`)** nối `QD_T` với `QA_U` (hoặc **`NAND2` `74LS00`** nếu IC đếm xóa tích cực mức thấp như `74LS160`), rồi kết hợp với nút nhấn `RST` đưa vào chân xóa của cả 2 IC đếm để ngay khi vừa nhảy tới `81` mạch lập tức xóa về `00`.
2. **Yêu cầu kiểm chứng và vẽ lại dạng sóng trên Proteus:**
   - Chụp ảnh sơ đồ mạch hoàn chỉnh trên Proteus (cả chế độ xung tự động và chế độ thay xung bằng nút nhấn).
   - Chạy mô phỏng ở chế độ tự động và chế độ bấm nút từng xung `CLK`; xác nhận mạch đếm `00 → 01 → ... → 80` rồi tự động xóa về `00` ngay tại trạng thái `81`; kiểm tra khi `EN = 0` mạch dừng đếm và khi nhấn `RST` cả 2 LED lập tức về `00`.
   - Dùng **Logic Analyzer / Oscilloscope** trong Proteus để quan sát và **vẽ lại giản đồ dạng sóng** của các chân: **`CLK`**, **`EN`**, **`RST`**, ngõ ra BCD hàng đơn vị (**`BCD_U` / `QA..QD`**), xung nhớ **`Carry / RCO`**, ngõ ra BCD hàng chục (**`BCD_T`**) và tín hiệu tự động xóa tại `81`, đặc biệt tại các mốc chuyển `09 → 10` và `80 → (81) → 00`.

---

#### Bài 1.4: Thiết kế Bộ giải mã BCD sang LED 7 thanh bằng Bìa Karnaugh (Các-nô)
Thay vì dùng IC `74LS47/48` có sẵn, hãy tự thiết kế mạch logic cổng cơ bản cho khối **Giải mã BCD sang LED 7 thanh** (loại **Cathode chung**, thanh LED sáng khi ngõ ra bằng `1`):

1. **Phân tích logic & Lập bảng chân trị:**
   - Ngõ vào là mã BCD 4 bit $D, C, B, A$ (trong đó $D$ là MSB, $A$ là LSB), biểu diễn các số thập phân từ `0` (`0000`) đến `9` (`1001`).
   - Các tổ hợp từ `10` (`1010`) đến `15` (`1111`) không xuất hiện trong mã BCD hợp lệ nên được xem là **trạng thái không quan tâm (Don't-care, ký hiệu `X`)**.
   - Lập bảng chân trị đầy đủ cho 7 ngõ ra tương ứng 7 thanh $a, b, c, d, e, f, g$ (lưu ý quy ước vị trí thanh $a$ ở trên cùng, đi theo chiều kim đồng hồ đến $f$, và thanh $g$ ở giữa).
2. **Rút gọn bằng Bìa Karnaugh 4 biến:**
   - Lập bìa Karnaugh 4 biến ($D, C, B, A$) cho từng đoạn $a, b, c, d, e, f, g$.
   - Khoanh nhóm tối đa ($8, 4, 2$ ô) có tận dụng các ô Don't-care `X` để rút ra **biểu thức SOP (Sum of Products) tối thiểu** cho cả 7 đoạn.
3. **Vẽ mạch logic & Kiểm chứng:**
   - Từ các biểu thức rút gọn, vẽ sơ đồ mạch bằng cổng logic cơ bản (`AND`, `OR`, `NOT`) cho ít nhất **2 đoạn** (ví dụ đoạn `a` và đoạn `g`) — khuyến khích vẽ đủ 7 đoạn trên Proteus và gắn `LOGICSTATE` (4 bit `D, C, B, A`) + `7SEG-COM-CATHODE` để kiểm tra hiển thị đúng đủ 10 số `0–9`.

---

### PHẦN B: LÀM QUEN MÔ PHỎNG TRÊN MODELSIM (CHẠY VÍ DỤ ĐƠN GIẢN)

> Ở phần này, sinh viên **chưa phải tự viết các thiết kế phức tạp**, mà thực hành biên dịch và chạy mô phỏng lại các ví dụ đơn giản có sẵn theo đúng quy trình tại **Phụ lục C** (`vlib work` → `vlog` → `vsim` → `add wave -r /*` → `run -all`).

#### Bài 1.5: Chạy mô phỏng các mạch tổ hợp đơn giản trên ModelSim
Thực hành biên dịch và quan sát dạng sóng trên ModelSim cho 2 mạch ví dụ cơ bản:
1. **Ví dụ mạch cổng cơ bản (`half_adder` và `mux2_gate`):**
   - Lấy mã nguồn Ví dụ 1.2 (`half_adder`) và Ví dụ 1.4 (`mux2_gate`) trong Chương 1.
   - Chạy mô phỏng trên ModelSim, mở cửa sổ **Wave** (`add wave -r /*`), kiểm tra tất cả tổ hợp ngõ vào và đối chiếu với bảng chân trị.
2. **Mô phỏng Bộ giải mã BCD sang LED 7 thanh đơn giản trên ModelSim:**
   - Gõ hoặc mở tệp mẫu `bcd_to_7seg_demo.v` và Testbench `tb_bcd_to_7seg_demo.v` dưới đây:

```verilog
`timescale 1ns/1ps
`default_nettype none

// Module mau: Giai ma BCD (4-bit) sang LED 7 thanh Cathode chung {a,b,c,d,e,f,g}
module bcd_to_7seg_demo (
    input  wire [3:0] i_bcd,
    output reg  [6:0] o_seg
);
    always @(*) begin
        case (i_bcd)
            4'd0: o_seg = 7'b1111110; // So 0
            4'd1: o_seg = 7'b0110000; // So 1
            4'd2: o_seg = 7'b1101101; // So 2
            4'd3: o_seg = 7'b1111001; // So 3
            4'd4: o_seg = 7'b0110011; // So 4
            4'd5: o_seg = 7'b1011011; // So 5
            4'd6: o_seg = 7'b1011111; // So 6
            4'd7: o_seg = 7'b1110000; // So 7
            4'd8: o_seg = 7'b1111111; // So 8
            4'd9: o_seg = 7'b1111011; // So 9
            default: o_seg = 7'b0000000; // Tat LED neu ngoai 0..9
        endcase
    end
endmodule

module tb_bcd_to_7seg_demo;
    reg  [3:0] r_bcd;
    wire [6:0] w_seg;
    integer    i;

    bcd_to_7seg_demo u_dut (.i_bcd(r_bcd), .o_seg(w_seg));

    initial begin
        r_bcd = 4'd0;
        for (i = 0; i < 12; i = i + 1) begin
            r_bcd = i[3:0];
            #10;
            $display("t=%0t ns | BCD=%2d (%4b) -> SEG(abcdefg)=%7b", $time, r_bcd, r_bcd, w_seg);
        end
        $finish;
    end
endmodule

`default_nettype wire
```

   - **Yêu cầu:**
     1. Biên dịch bằng lệnh `vlog -vlog01compat -lint bcd_to_7seg_demo.v` đảm bảo `0 Errors, 0 Warnings`.
     2. Chạy mô phỏng `vsim -voptargs=+acc work.tb_bcd_to_7seg_demo`, chụp ảnh cửa sổ **Transcript** và **Wave** hiển thị `r_bcd` (chọn Radix `Unsigned`) và `w_seg` (chọn Radix `Binary`).
     3. Đối chiếu giá trị từng bit `a, b, c, d, e, f, g` trên sóng ModelSim với bảng chân trị bạn đã lập ở **Bài 1.4**.
     4. *(Mở rộng nhỏ):* Thử sửa dòng `o_seg` cho các chữ số khi đổi sang LED **Anode chung** (đảo bit `0 ↔ 1`) và chạy lại mô phỏng để kiểm chứng.

---

#### Bài 1.6: Câu hỏi đọc hiểu & Dự đoán dạng sóng (Khởi đầu với Verilog)
Quan sát đoạn mã đơn giản sau:

```verilog
module and_demo (
    input  wire i_a,
    input  wire i_b,
    output wire o_y
);
    assign o_y = i_a & i_b;
endmodule
```

1. Nếu cấp `i_a = 1'b0, i_b = 1'b1` từ $t = 0$ đến $10\,\text{ns}$, sau đó nâng `i_a = 1'b1` tại $t = 10\,\text{ns}$ và hạ `i_b = 1'b0` tại $t = 20\,\text{ns}$, hãy vẽ phác thảo dạng sóng của `o_y` từ $0$ đến $30\,\text{ns}$.
2. Trong bảng chân trị, nếu thay phép `&` bằng `|` hoặc `^`, mạch phần cứng tương ứng là cổng gì? Viết lại đúng 1 dòng `assign` cho cổng đó.
