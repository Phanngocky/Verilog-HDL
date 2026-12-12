# Lab 0: Tổng quan Kit FPGA DE25-Standard và Quy trình Thực hành Thiết kế Vi mạch Từ Mã nguồn RTL Đến Nạp Board Thực tế

> **Mục tiêu học tập:**
> 1. Nắm vững kiến trúc phần cứng tổng thể của kit phát triển **DE25-Standard** trang bị vi mạch **Intel Agilex 5 SoC FPGA E-Series**.
> 2. Hiểu rõ sơ đồ bố trí, đặc tính điện áp và chuẩn phân cực vật lý của các ngoại vi cơ bản trên board: 4 nút nhấn `KEY[3:0]`, 10 công tắc gạt `SW[9:0]`, 10 đèn LED đỏ `LEDR[9:0]`, 4 bộ LED 7 đoạn `HEX[3:0]` và đầu cắm mở rộng 40-pin GPIO.
> 3. Làm chủ quy trình thực hành chuẩn hóa 8 bước của một kỹ sư thiết kế số: từ thiết kế kiến trúc, soạn thảo mã nguồn Verilog RTL, mô phỏng tự kiểm tra (Self-Checking Testbench) trên ModelSim/Questa, gán chân I/O và ràng buộc định thời SDC, biên dịch tổng hợp trên Intel Quartus Prime Pro Edition, đến nạp file cấu hình `.sof` và nghiệm thu trên phần cứng thực tế.
> 4. Hiểu rõ vai trò của tầng đệm bọc phần cứng `board_io.v` trong việc phân tách logic thuật toán bên trong khỏi các ràng buộc vật lý tích cực mức thấp (Active-Low) của kit.

---

## I. Giới thiệu Tổng quan Phần cứng Kit FPGA DE25-Standard

Kit phát triển **DE25-Standard** do hãng Terasic sản xuất là nền tảng phần cứng cao cấp phục vụ đào tạo và nghiên cứu thiết kế vi mạch số, được xây dựng xoay quanh vi mạch SoC FPGA thế hệ mới **Intel Agilex 5 E-Series**.

```mermaid
flowchart TD
    subgraph DE25_BOARD ["KIT PHÁT TRIỂN TERASIC DE25-STANDARD"]
        subgraph FPGA_CHIP ["Chip Intel Agilex 5 SoC FPGA E-Series"]
            CORE_LOGIC["Tài nguyên Logic Khả trình - (ALMs, Registers, Adders)"]
            M20K_MEM["Khối Nhớ Nhúng Chuyên dụng - (M20K Block RAM và MLAB)"]
            DSP_BLOCKS["Khối Nhân và Xử lý Số học DSP"]
            HPS_ARM["Phân hệ Cứng Vi xử lý - (Hard Processor System - ARM Cortex)"]
        end

        subgraph ONBOARD_IO ["Ngoại vi Tương tác Người dùng (I/O Standard: 1.2V)"]
            KEYS["4 Nút nhấn KEY[3:0] - (Active-Low, Schmitt-Trigger)"]
            SWS["10 Công tắc gạt SW[9:0] - (Active-High: Gạt lên = 1)"]
            LEDRS["10 Đèn LED đỏ LEDR[9:0] - (Active-Low: Mức 0 sáng LED)"]
            HEXS["4 Bộ LED 7 đoạn HEX[3:0] - (Active-Low: Mức 0 sáng đoạn)"]
        end

        subgraph SYSTEM_INTERFACES ["Giao tiếp và Nguồn"]
            CLOCK_GEN["Nguồn Xung nhịp Hệ thống - CLOCK_50: 50 MHz (PIN_AJ10)"]
            JTAG_CABLE["Cổng USB Type-C tích hợp - Intel FPGA Download Cable II"]
            ADC_CHIP["Chip ADC SPI 8 kênh 12-bit - TI TLA2518 (Điện áp vào 0 - 3.3V)"]
            GPIO_40PIN["Đầu cắm 40-pin GPIO Header - (Mức logic 3.3V LVTTL)"]
        end

        %% Kết nối
        KEYS --> CORE_LOGIC
        SWS --> CORE_LOGIC
        CORE_LOGIC --> LEDRS
        CORE_LOGIC --> HEXS
        CLOCK_GEN --> CORE_LOGIC
        JTAG_CABLE --- CORE_LOGIC
        ADC_CHIP --- CORE_LOGIC
        CORE_LOGIC --- GPIO_40PIN
    end
```

### 1. Vi mạch Intel Agilex 5 SoC FPGA E-Series
- **Cấu trúc logic:** Dựa trên kiến trúc khối mảng logic (ALM - Adaptive Logic Module) tiên tiến, mỗi ALM bao gồm các bảng tra cứu Look-Up Table (LUT) 8 ngõ vào phân chia được, 4 thanh ghi Flip-Flop chuyên dụng và mạch cộng tăng tốc (Carry Chain).
- **Khối nhớ nhúng:** Sử dụng bộ nhớ **M20K Block RAM** (mỗi khối lưu trữ 20,480 bit) hỗ trợ chế độ RAM 1 cổng, RAM 2 cổng và ROM đồng bộ đạt tần số hoạt động hàng trăm megahertz, đi kèm bộ nhớ phân tán **MLAB** (Memory Logic Array Block) phù hợp cho các hàng đợi FIFO dung lượng nhỏ.
- **Phân hệ HPS (Hard Processor System):** Tích hợp bộ xử lý đa nhân ARM Cortex, kết nối với cổng USB-to-UART Type-C onboard. Logic fabric của FPGA kết nối với HPS thông qua các cầu nối AXI tốc độ cao.

### 2. Ngoại vi Tương tác và Chuẩn Phân cực Vật lý
Trên board DE25-Standard, ngoại vi có các quy chuẩn phân cực phần cứng rất đặc thù mà người học cần lưu ý:
1. **Nút nhấn `KEY[3:0]` (Active-Low):**
   - Mạch phần cứng có điện trở kéo lên nguồn ($V_{\text{CCIO}} = 1.2\text{V}$) kết hợp cổng đệm Schmitt-Trigger lọc nhiễu dội cơ bản.
   - Khi ở trạng thái nghỉ (thả tay): Chân FPGA nhận mức logic `1`.
   - Khi nhấn nút: Tiếp điểm nối xuống mass, chân FPGA nhận mức logic `0`.
2. **Công tắc gạt `SW[9:0]` (Active-High):**
   - Khi gạt công tắc xuống phía cạnh dưới board: Mức logic `0`.
   - Khi gạt công tắc lên phía trên: Mức logic `1`.
3. **Dàn đèn LED đỏ `LEDR[9:0]` (Active-Low):**
   - Đèn LED đỏ được cấp nguồn dương ở cực Anode, chân cực Cathode nối vào chân I/O của chip FPGA qua điện trở hạn dòng.
   - Để bật sáng LED: Chân FPGA phải xuất mức logic `0` (kéo dòng xuống đất).
   - Để tắt LED: Chân FPGA phải xuất mức logic `1`.
4. **Màn hình hiển thị 4 LED 7 đoạn `HEX[3:0]` (Active-Low):**
   - Cấu hình Anode chung (Common Anode): Mỗi chữ số gồm 7 đoạn từ `a` đến `g`.
   - Xuất mức logic `0` làm sáng đoạn LED tương ứng, xuất mức logic `1` làm tắt đoạn LED.
5. **Đầu cắm mở rộng 40-pin GPIO Header:**
   - Hoạt động ở mức điện áp **3.3-V LVTTL**.
   - Do cổng USB-UART Type-C onboard kết nối vào chip ARM HPS, khi thực hiện giao tiếp UART giữa logic fabric FPGA và máy tính PC (trong Lab 7 và Lab 10), bài thực hành sử dụng chân `GPIO[0]` làm đường phát `TX`, chân `GPIO[1]` làm đường thu `RX`, và chân `GND` của Header làm mass tham chiếu chung nối sang module chuyển đổi USB-TTL 3.3V ngoài.

---

## II. Bảng Tra cứu Ánh xạ Chân Ngoại vi (Pin Assignment Reference)

Bảng tra cứu chân vật lý và chuẩn điện áp I/O Standard trên kit DE25-Standard được cấu hình thống nhất trong tệp mẫu `src/lab00/de25_pins.qsf`:

| Nhóm Ngoại vi | Tên Cổng trong RTL | Vị trí Chân Vật lý (Pin Location) | Chuẩn Điện áp (I/O Standard) | Đặc tính Kỹ thuật |
| :--- | :--- | :--- | :---: | :--- |
| **Xung nhịp** | `CLOCK_50` | `PIN_AJ10` | 1.2V | Tần số 50.000 MHz (Chu kỳ 20.000 ns) |
| **Nút nhấn** | `KEY[0]` | `PIN_AH10` | 1.2V | Active-Low (1: Thả, 0: Nhấn) |
| | `KEY[1]` | `PIN_AH11` | 1.2V | Active-Low |
| | `KEY[2]` | `PIN_AG11` | 1.2V | Active-Low |
| | `KEY[3]` | `PIN_AF11` | 1.2V | Active-Low |
| **Công tắc** | `SW[0]` | `PIN_AC12` | 1.2V | Active-High (0: Gạt xuống, 1: Gạt lên) |
| | `SW[1]` | `PIN_AB12` | 1.2V | Active-High |
| | `SW[2]` | `PIN_AA12` | 1.2V | Active-High |
| | `SW[3]` | `PIN_Y12`  | 1.2V | Active-High |
| | `SW[4]` | `PIN_W12`  | 1.2V | Active-High |
| | `SW[5]` | `PIN_V12`  | 1.2V | Active-High |
| | `SW[6]` | `PIN_U12`  | 1.2V | Active-High |
| | `SW[7]` | `PIN_T12`  | 1.2V | Active-High |
| | `SW[8]` | `PIN_R12`  | 1.2V | Active-High |
| | `SW[9]` | `PIN_P12`  | 1.2V | Active-High |
| **LED Đỏ** | `LEDR[0]` | `PIN_B13` | 1.2V | Active-Low (0: Sáng, 1: Tắt) |
| | `LEDR[1]` | `PIN_C13` | 1.2V | Active-Low |
| | `LEDR[2]` | `PIN_D13` | 1.2V | Active-Low |
| | `LEDR[3]` | `PIN_E13` | 1.2V | Active-Low |
| | `LEDR[4]` | `PIN_F13` | 1.2V | Active-Low |
| | `LEDR[5]` | `PIN_G13` | 1.2V | Active-Low |
| | `LEDR[6]` | `PIN_H13` | 1.2V | Active-Low |
| | `LEDR[7]` | `PIN_J13` | 1.2V | Active-Low |
| | `LEDR[8]` | `PIN_K13` | 1.2V | Active-Low |
| | `LEDR[9]` | `PIN_L13` | 1.2V | Active-Low |
| **LED 7 đoạn** | `HEX0[0]` (đoạn a) | `PIN_M12` | 1.2V | Active-Low (0: Sáng đoạn a) |
| | `HEX0[1]` (đoạn b) | `PIN_N12` | 1.2V | Active-Low |
| | `HEX0[2]` (đoạn c) | `PIN_P11` | 1.2V | Active-Low |
| | `HEX0[3]` (đoạn d) | `PIN_R11` | 1.2V | Active-Low |
| | `HEX0[4]` (đoạn e) | `PIN_T11` | 1.2V | Active-Low |
| | `HEX0[5]` (đoạn f) | `PIN_U11` | 1.2V | Active-Low |
| | `HEX0[6]` (đoạn g) | `PIN_V11` | 1.2V | Active-Low |
| **Giao tiếp GPIO** | `GPIO[0]` (UART TX)| `PIN_A4` | 3.3-V LVTTL | Nối tới chân RX của module USB-TTL 3.3V |
| | `GPIO[1]` (UART RX)| `PIN_B4` | 3.3-V LVTTL | Nối tới chân TX của module USB-TTL 3.3V |

---

## III. Quy trình Thực hành Chuẩn hóa 8 Bước Từ Mã nguồn Đến Nạp Board

Dưới đây là 8 bước thao tác chuẩn mực của một kỹ sư thiết kế phần cứng FPGA:

```mermaid
%%{init: {"flowchart": {"minNodeWidth": 680}} }%%
flowchart TD
    S1["1. Chuẩn bị Dự án mẫu (Golden Project Template) - Đã gán chân và I/O Standard sẵn"] --> S2["2. Soạn thảo Mã nguồn Verilog RTL - Thiết kế tách bạch Datapath và Control Path"]
    S2 --> S3["3. Kiểm thử Mô phỏng trên ModelSim/Questa - Chạy Self-Checking Testbench bắt 100% lỗi logic"]
    S3 --> S4["4. Cấu hình Ràng buộc Định thời SDC - Xác lập tần số xung nhịp 50 MHz (20 ns)"]
    S4 --> S5["5. Biên dịch Toàn diện trên Quartus Prime Pro - Synthesis -> Fitter (Place và Route) -> Assembler"]
    S5 --> S6["6. Phân tích Báo cáo PPA và Định thời STA - Kiểm tra ALMs, M20K Block RAM và Slack >= 0"]
    S6 --> S7["7. Nạp File Cấu hình .sof qua Cáp Type-C - Quartus Programmer -> Intel FPGA Download Cable II"]
    S7 --> S8["8. Nghiệm thu Phần cứng Thực tế trên Board - Kiểm tra tương tác SW, KEY, LEDR, HEX"]
```

### Bước 1: Khởi động Dự án trên Intel Quartus Prime Pro Edition
1. Khởi động phần mềm **Intel Quartus Prime Pro Edition**.
2. Mở dự án mẫu có sẵn chân kết nối hoặc chọn `File -> New Project Wizard`:
   - Đặt tên dự án và thư mục làm việc (tránh đặt đường dẫn có dấu tiếng Việt hoặc khoảng trắng).
   - Chọn dòng chip FPGA: **Intel Agilex 5**, họ thiết bị E-Series, chọn mã chip tương ứng trên kit DE25-Standard (ví dụ: `A5ED065BB32AE6SR0`).
3. Khai báo tệp tầng đỉnh (Top-Level Entity).

### Bước 2: Soạn thảo Mã nguồn RTL và Tách lớp Ngoại vi `board_io`
- Áp dụng nguyên tắc tách lớp: Toàn bộ các đặc thù vật lý Active-Low được đưa vào module `board_io.v`:
  ```verilog
  assign o_key      = ~i_key_raw;   // 1 là nhấn phím, 0 là nhả phím
  assign o_sw       = i_sw_raw;     // 1 là gạt lên, 0 là gạt xuống
  assign o_ledr_raw = ~i_ledr_core; // Đảo mức 1 trong core thành mức 0 vật lý để sáng đèn
  ```
- Logic bên trong tầng đỉnh chỉ cần tư duy theo chuẩn quy ước **Active-High** trực quan (1 là bật/sáng, 0 là tắt).

### Bước 3: Mô phỏng Chức năng trên ModelSim / QuestaSim
Trước khi tổng hợp phần cứng, người học bắt buộc phải chạy mô phỏng tự kiểm tra:
1. Mở cửa sổ dòng lệnh tại thư mục chứa mã nguồn:
   ```powershell
   cd "PRACTICE/src/lab00"
   vsim -c -do "do run_lab00.do; quit -f"
   ```
2. Trình biên dịch kiểm tra cú pháp nghiêm ngặt (`-vlog01compat -lint`). Toàn bộ các cảnh báo lệch bit phải được sửa sạch trước khi chạy.
3. Kịch bản testbench tự động so sánh ngõ ra với giá trị mẫu dự kiến. Nếu có bất kỳ sai khác nào, lệnh `$fatal(1, ...)` sẽ ngắt mô phỏng và chỉ rõ dòng mã bị lỗi.

### Bước 4: Khóa Ràng buộc Định thời SDC (`timing_constraints.sdc`)
Tạo tệp ràng buộc định thời `timing_constraints.sdc` với nội dung:
```tcl
create_clock -name CLOCK_50 -period 20.000 [get_ports {CLOCK_50}]
derive_clock_uncertainty
set_false_path -from [get_ports {KEY[*]}]
set_false_path -from [get_ports {SW[*]}]
set_false_path -to   [get_ports {LEDR[*]}]
set_false_path -to   [get_ports {HEX*[*]}]
```
Thêm tệp này vào mục **Timing Constraints** của Quartus để bộ phân tích **Timing Analyzer** kiểm tra tính hợp lệ của đường truyền dữ liệu đồng bộ.

### Bước 5: Biên dịch Toàn diện (Full Compilation)
1. Nhấp đúp vào nút **Compile Design** trên thanh điều khiển của Quartus Prime Pro.
2. Quá trình biên dịch tuần tự thực hiện qua các giai đoạn:
   - **Analysis & Synthesis:** Chuyển đổi mã Verilog RTL thành sơ đồ các cổng logic và thanh ghi.
   - **Fitter (Place & Route):** Định vị các khối logic vào các khối ALM thực tế trên chip và định tuyến các đường dây liên kết kim loại.
   - **Timing Analyzer:** Phân tích định thời tĩnh STA, tính toán tần số cực đại $f_{\max}$ và giá trị độ dôi thời gian thiết lập (Setup Slack) và thời gian duy trì (Hold Slack).
   - **Assembler:** Đóng gói sơ đồ định tuyến thành tệp bitstream `.sof` (SRAM Object File) sẵn sàng nạp xuống chip.

### Bước 6: Phân tích Báo cáo Tài nguyên (PPA Report)
Mở cửa sổ **Compilation Report** và kiểm tra các thông số cốt lõi:
- **Logic Utilization (ALMs):** Tỷ lệ phần trăm ALM đã sử dụng.
- **Dedicated Logic Registers:** Tổng số Flip-Flop được dùng làm phần tử nhớ tuần tự.
- **Total Block Memory Bits:** Dung lượng bộ nhớ M20K Block RAM tiêu hao.
- **Worst-Case Slack:** Đảm bảo `Setup Slack >= 0 ns` và `Hold Slack >= 0 ns` ở mọi góc đo nhiệt độ (Slow/Fast Corner).

### Bước 7: Kết nối Phần cứng và Nạp Bitstream qua Quartus Programmer
1. Kết nối cáp USB Type-C từ cổng `USB-1` (tích hợp mạch nạp Intel FPGA Download Cable II) của board DE25-Standard vào cổng USB 3.0 của máy tính.
2. Cắm nguồn 12V DC và bật công tắc nguồn `POWER` trên board (đèn LED nguồn màu xanh lá cây sáng rõ).
3. Mở công cụ **Programmer** trên Quartus Prime:
   - Nhấp vào nút `Hardware Setup...`, chọn thiết bị nạp là **DE25-Standard [USB-1]** (hoặc **Intel FPGA Download Cable II**).
   - Nếu danh sách chưa có tệp nạp, nhấp `Add File...`, trỏ tới thư mục `output_files/` và chọn tệp `top_demo_de25.sof`.
   - Tích chọn ô kiểm `Program/Configure`.
   - Nhấp nút `Start`. Thanh tiến trình hiển thị `100% (Successful)` báo hiệu chip FPGA đã được cấu hình thành công.

### Bước 8: Nghiệm thu và Kiểm tra Chức năng Thực tế trên Board
- **Kiểm tra công tắc cho phép `SW[9]`:**
  - Khi `SW[9] = 0`: Màn hình `HEX0` tắt hoàn toàn, đèn `LEDR[9]` tắt.
  - Khi `SW[9] = 1`: Đèn `LEDR[9]` sáng báo hiệu hệ thống đã được cấp phép (Enable).
- **Kiểm tra dữ liệu số 4-bit `SW[3:0]`:**
  - Gạt lần lượt các giá trị từ `4'b0000` (0) đến `4'b1111` (15).
  - Quan sát đèn `LEDR[3:0]` sáng/tắt tương ứng với các bit dữ liệu.
  - Màn hình LED 7 đoạn `HEX0` hiển thị chính xác các ký tự số học hexa từ `0` đến `F` (`0, 1, 2, ..., 9, A, b, C, d, E, F`).
- **Kiểm tra nút nhấn `KEY[3:0]`:**
  - Nhấn giữ phím `KEY[0]`: Đèn `LEDR[4]` sáng lên ngay lập tức; thả phím ra: đèn tắt.
  - Nhấn giữ phím `KEY[1]`: Đèn `LEDR[5]` sáng; thả phím: đèn tắt.

---

## IV. Bài Thực hành Mẫu Khởi động (Walkthrough Hands-on Lab)

Dưới đây là mã nguồn phân cấp của bài thực hành mẫu khởi động (được đóng gói sẵn tại thư mục `PRACTICE/src/lab00/`).

### 1. Module Giải mã LED 7 đoạn (`hex_decoder.v`)
Module tổ hợp chuyển đổi mã nhị phân 4-bit sang mã 7 đoạn Active-Low với chân kích hoạt cho phép `i_enable`:

```verilog
always @(*) begin
    if (!i_enable) begin
        o_seg = 7'b111_1111; // Tat tat ca cac doan LED
    end else begin
        case (i_hex)
            4'h0:    o_seg = 7'b100_0000; // So 0
            4'h1:    o_seg = 7'b111_1001; // So 1
            4'h2:    o_seg = 7'b010_0100; // So 2
            4'h3:    o_seg = 7'b011_0000; // So 3
            4'h4:    o_seg = 7'b001_1001; // So 4
            4'h5:    o_seg = 7'b001_0010; // So 5
            4'h6:    o_seg = 7'b000_0010; // So 6
            4'h7:    o_seg = 7'b111_1000; // So 7
            4'h8:    o_seg = 7'b000_0000; // So 8
            4'h9:    o_seg = 7'b001_0000; // So 9
            4'hA:    o_seg = 7'b000_1000; // Chu A
            4'hB:    o_seg = 7'b000_0011; // Chu b
            4'hC:    o_seg = 7'b100_0110; // Chu C
            4'hD:    o_seg = 7'b010_0001; // Chu d
            4'hE:    o_seg = 7'b000_0110; // Chu E
            4'hF:    o_seg = 7'b000_1110; // Chu F
            default: o_seg = 7'b111_1111;
        endcase
    end
end
```

*Mã nguồn tham chiếu hoàn chỉnh:* `src/lab00/hex_decoder.v`

---

### 2. Module Tầng đệm Chuẩn hóa Ngoại vi (`board_io.v`)
Module đóng vai trò cầu nối thích ứng giữa mạch điện vật lý của board DE25-Standard và lõi logic RTL bên trong:

```verilog
// Xu ly dao cuc tinh cho nut nhan: khi bam nut (vat ly muc 0) -> logic noi bo la 1
assign o_key = ~i_key_raw;

// Cong tac gat tren DE25 gat len la 1, gat xuong la 0 (Active-High san)
assign o_sw  = i_sw_raw;

// Den LED tren DE25 sang khi chan FPGA xuat muc thap (Active-Low).
// Dao cuc tin hieu de loi he thong chi can xuat 1 la den sang.
assign o_ledr_raw = ~i_ledr_core;
```

*Mã nguồn tham chiếu hoàn chỉnh:* `src/lab00/board_io.v`

---

### 3. Module Tầng đỉnh Demo (`top_demo_de25.v`)
Tầng đỉnh kết nối các khối chức năng và ánh xạ trực tiếp ra các chân vật lý của kit:

```verilog
// 1. Khoi tao tang giao tiep phan cung (Xu ly chuan hoa cuc tinh Active-Low)
board_io u_board_io (
    .i_key_raw   (KEY),
    .i_sw_raw    (SW),
    .i_ledr_core (w_core_ledr),
    .o_key       (w_key),
    .o_sw        (w_sw),
    .o_ledr_raw  (LEDR)
);

// 2. Logic dieu khien loi he thong (Chuan Active-High: 1 = Sang, 0 = Tat)
assign w_core_ledr[3:0] = (w_sw[9]) ? w_sw[3:0] : 4'b0000;
assign w_core_ledr[7:4] = w_key;
assign w_core_ledr[8]   = 1'b0;
assign w_core_ledr[9]   = w_sw[9];

// 3. Bo giai ma LED 7 doan cho HEX0
hex_decoder u_hex0 (
    .i_enable (w_sw[9]),
    .i_hex    (w_sw[3:0]),
    .o_seg    (HEX0)
);

assign HEX1 = 7'b111_1111; // Tat cac LED 7 doan con lai
assign HEX2 = 7'b111_1111;
assign HEX3 = 7'b111_1111;
```

*Mã nguồn tham chiếu hoàn chỉnh:* `src/lab00/top_demo_de25.v`

---

### 4. Testbench Tự kiểm tra Tự động (`tb_top_demo_de25.v`)
Testbench quét tự động toàn bộ 16 giá trị đầu vào và kiểm tra cờ lỗi:

```powershell
# Chay mo phong kiem thu tu dong tren ModelSim:
cd "PRACTICE/src/lab00"
vsim -c -do "do run_lab00.do; quit -f"
```

Kết quả mô phỏng ghi nhận trên màn hình:
```text
# ================================================================
#   BAT DAU KIEM THU TU DONG (SELF-CHECKING) LAB 0: DEMO DE25
# ================================================================
# [CA 1] Kiem tra he thong khi SW[9]=0 (Disable)...
# [CA 2] Kiem tra giai ma 16 gia tri Hex khi SW[9]=1 (Enable)...
# [CA 3] Kiem tra phan hoi 4 nut nhan KEY[3:0]...
# ----------------------------------------------------------------
# >>> KET QUA: TAT CA CAC CA KIEM THU LAB 0 DEU DAT [ALL PASS]! <<<
# ================================================================
```

*Mã nguồn tham chiếu hoàn chỉnh:* `src/lab00/tb_top_demo_de25.v`, `src/lab00/run_lab00.do`

---

## V. Cẩm nang Xử lý Sự cố Thực tế Thường gặp (Troubleshooting Guide)

Trong quá trình thực hành, người học thường gặp một số trục trặc kỹ thuật cơ bản. Dưới đây là phương pháp chẩn đoán và khắc phục:

| Hiện tượng Sự cố | Nguyên nhân Gốc rễ | Giải pháp Khắc phục |
| :--- | :--- | :--- |
| **Quartus Programmer báo `No Hardware`** | Máy tính chưa nhận diện cáp nạp Intel FPGA Download Cable II do thiếu driver hoặc chưa cắm nguồn board. | 1. Kiểm tra công tắc nguồn `POWER` trên board đã bật (LED xanh sáng).<br/>2. Cắm lại cáp USB Type-C vào cổng USB 3.0 trực tiếp của PC.<br/>3. Mở Windows Device Manager kiểm tra mục `JTAG cables`. Nếu có dấu chấm than vàng, chọn `Update Driver` và trỏ tới thư mục `C:\intelFPGA_pro\<version>\quartus\drivers`. |
| **Đèn LEDR luôn sáng rực khi gán bằng 0** | Người học chưa sử dụng tầng đệm `board_io.v` hoặc chưa đảo bit cho cực tính Active-Low của DE25-Standard. | Trên board DE25-Standard, LEDR nối theo kiểu kéo xuống (Sink Current), mức `0` làm sáng LED. Cần đảo tín hiệu qua `assign o_ledr_raw = ~i_ledr_core;` trước khi xuất ra chân vật lý. |
| **Quartus báo lỗi `Critical Warning: Timing requirements not met`** | Mạch logic tổ hợp quá sâu hoặc chưa khai báo tệp ràng buộc xung nhịp SDC. | 1. Thêm tệp `timing_constraints.sdc` vào project.<br/>2. Mở **Timing Analyzer**, kiểm tra báo cáo **Setup Paths** để xác định đường truyền dài nhất và chèn thêm tầng thanh ghi chốt (Pipelining). |
| **LED 7 đoạn hiển thị sai nét hoặc mờ chập chờn** | Chuẩn phân cực của LED 7 đoạn là Anode chung (Active-Low), hoặc thiếu nhánh `default` trong khối `case` gây ra latch ngầm. | Kiểm tra bảng mã 7 đoạn trong `hex_decoder.v`. Đảm bảo các đoạn cần sáng mang mức `0` và có nhánh `default: o_seg = 7'b111_1111;` ở cuối. |

---

## VI. Phụ lục: Khung Giao tiếp Module Khởi tạo (Starter Templates)

> [!NOTE]
> **Quy định Sử dụng Khung Giao tiếp (Starter Skeleton):**
> Phụ lục này chỉ cung cấp **khai báo tên module, tham số (`parameter`) và danh sách cổng giao tiếp (`input`/`output`)** nhằm giúp người học đồng bộ chuẩn tên tín hiệu với Dự án mẫu (*Golden Project Template*) trên kit DE25-Standard và kịch bản kiểm chứng của giảng viên.
> Người học tự xây dựng toàn bộ logic Datapath, Control Path (FSM) và Testbench dựa trên bản phân tích Pre-lab.

### 1. Khung Module `board_io` (`board_io.v`)

```verilog
`timescale 1ns/1ps
`default_nettype none

module board_io (
    // Cac chan vat ly ket noi truc tiep toi ngoai vi tren board DE25
    input  wire [3:0] i_key_raw,   // 4 nut nhan vat ly KEY[3:0] (Active-Low tren board DE25)
    input  wire [9:0] i_sw_raw,    // 10 cong tac gat SW[9:0] (Active-High tren board DE25)
    input  wire [9:0] i_ledr_core, // 10 tin hieu dieu khien tu loi logic (1: Sang, 0: Tat)
    
    // Cac tin hieu logic chuan hoa dua vao / lay ra tu loi he thong RTL ben trong
    output wire [3:0] o_key,       // 4 nut nhan da dao cuc tinh (1: Dang nhan)
    output wire [9:0] o_sw,        // 10 cong tac gat giu nguyen (1: Gat len)
    output wire [9:0] o_ledr_raw   // 10 chan vat ly dieu khien LEDR (Active-Low: 0 lam sang den)
);

    // Người học hoàn thiện khối Datapath / Control Path tại đây

endmodule

`default_nettype wire
```

### 2. Khung Module `hex_decoder` (`hex_decoder.v`)

```verilog
`timescale 1ns/1ps
`default_nettype none

module hex_decoder (
    input  wire       i_enable, // 1: Cho phep hien thi, 0: Tat toan bo man hinh
    input  wire [3:0] i_hex,    // Gia tri 4-bit dau vao (0x0 .. 0xF)
    output reg  [6:0] o_seg     // 7 doan LED ngoc ra {g, f, e, d, c, b, a} (Active-Low)
);

    // Người học hoàn thiện khối Datapath / Control Path tại đây

endmodule

`default_nettype wire
```

### 3. Khung Module `top_demo_de25` (`top_demo_de25.v`)

```verilog
`timescale 1ns/1ps
`default_nettype none

module top_demo_de25 (
    input  wire        CLOCK_50,
    input  wire [3:0]  KEY,
    input  wire [9:0]  SW,
    output wire [9:0]  LEDR,
    output wire [6:0]  HEX0,
    output wire [6:0]  HEX1,
    output wire [6:0]  HEX2,
    output wire [6:0]  HEX3
);

    // Người học hoàn thiện khối Datapath / Control Path tại đây

endmodule

`default_nettype wire
```

### Tệp Ràng buộc Chân và Định thời Chuẩn hóa (Golden Project Template)

Các tệp ràng buộc phần cứng dưới đây được cấp sẵn cho người học ngay từ đầu khóa để gán chân kit DE25-Standard chính xác:

#### Tệp `de25_pins.qsf`

```tcl
# ============================================================================
# Bang gan chan Pin Assignment va I/O Standard cho Kit DE25-Standard
# Thiet bi: Intel Agilex 5 SoC FPGA E-Series
# Co the sao chep vao tap tin <project_name>.qsf cua Intel Quartus Prime Pro
# ============================================================================

# 1. Xung nhip he thong 50 MHz
set_location_assignment PIN_AJ10 -to CLOCK_50
set_instance_assignment -name IO_STANDARD "1.2V" -to CLOCK_50

# 2. 4 nut nhan KEY[3:0] (Active-Low)
set_location_assignment PIN_AH10 -to KEY[0]
set_location_assignment PIN_AH11 -to KEY[1]
set_location_assignment PIN_AG11 -to KEY[2]
set_location_assignment PIN_AF11 -to KEY[3]
set_instance_assignment -name IO_STANDARD "1.2V" -to KEY[*]

# 3. 10 cong tac gat SW[9:0] (Active-High)
set_location_assignment PIN_AC12 -to SW[0]
set_location_assignment PIN_AB12 -to SW[1]
set_location_assignment PIN_AA12 -to SW[2]
set_location_assignment PIN_Y12  -to SW[3]
set_location_assignment PIN_W12  -to SW[4]
set_location_assignment PIN_V12  -to SW[5]
set_location_assignment PIN_U12  -to SW[6]
set_location_assignment PIN_T12  -to SW[7]
set_location_assignment PIN_R12  -to SW[8]
set_location_assignment PIN_P12  -to SW[9]
set_instance_assignment -name IO_STANDARD "1.2V" -to SW[*]

# 4. 10 den LED do LEDR[9:0] (Active-Low: muc 0 sang den)
set_location_assignment PIN_B13  -to LEDR[0]
set_location_assignment PIN_C13  -to LEDR[1]
set_location_assignment PIN_D13  -to LEDR[2]
set_location_assignment PIN_E13  -to LEDR[3]
set_location_assignment PIN_F13  -to LEDR[4]
set_location_assignment PIN_G13  -to LEDR[5]
set_location_assignment PIN_H13  -to LEDR[6]
set_location_assignment PIN_J13  -to LEDR[7]
set_location_assignment PIN_K13  -to LEDR[8]
set_location_assignment PIN_L13  -to LEDR[9]
set_instance_assignment -name IO_STANDARD "1.2V" -to LEDR[*]

# 5. LED 7 doan HEX0 (Active-Low)
set_location_assignment PIN_M12  -to HEX0[0]
set_location_assignment PIN_N12  -to HEX0[1]
set_location_assignment PIN_P11  -to HEX0[2]
set_location_assignment PIN_R11  -to HEX0[3]
set_location_assignment PIN_T11  -to HEX0[4]
set_location_assignment PIN_U11  -to HEX0[5]
set_location_assignment PIN_V11  -to HEX0[6]
set_instance_assignment -name IO_STANDARD "1.2V" -to HEX0[*]

# 6. LED 7 doan HEX1..HEX3 (Active-Low)
set_location_assignment PIN_W11  -to HEX1[0]
set_location_assignment PIN_Y11  -to HEX1[1]
set_location_assignment PIN_AA11 -to HEX1[2]
set_location_assignment PIN_AB11 -to HEX1[3]
set_location_assignment PIN_AC11 -to HEX1[4]
set_location_assignment PIN_AD11 -to HEX1[5]
set_location_assignment PIN_AE11 -to HEX1[6]
set_instance_assignment -name IO_STANDARD "1.2V" -to HEX1[*]

# 7. Dau noi 40-pin GPIO Header (3.3-V LVTTL cho UART hoac ngoai vi ngoai)
set_location_assignment PIN_A4   -to GPIO[0]
set_location_assignment PIN_B4   -to GPIO[1]
set_instance_assignment -name IO_STANDARD "3.3-V LVTTL" -to GPIO[*]
```

#### Tệp `timing_constraints.sdc`

```tcl
# ============================================================================
# SDC Timing Constraints cho Kit DE25-Standard
# Xung nhip he thong CLOCK_50 dat 50 MHz (Chu ky 20.000 ns)
# ============================================================================

create_clock -name CLOCK_50 -period 20.000 [get_ports {CLOCK_50}]
derive_clock_uncertainty

# Khai bao cac duong I/O khong dong bo (Asynchronous I/O) voi clock
set_false_path -from [get_ports {KEY[*]}]
set_false_path -from [get_ports {SW[*]}]
set_false_path -to   [get_ports {LEDR[*]}]
set_false_path -to   [get_ports {HEX*[*]}]
```

### Danh mục Tệp Kiểm chứng Cần Hoàn thiện

| STT | Tệp Testbench | Yêu cầu Kiểm chứng Tối thiểu |
| :---: | :--- | :--- |
| 1 | `tb_top_demo_de25.v` | Biên dịch `vlog -vlog01compat -lint` đạt `0 Errors, 0 Warnings`; tự động kiểm tra các ca biên và báo `ALL PASS`. |
