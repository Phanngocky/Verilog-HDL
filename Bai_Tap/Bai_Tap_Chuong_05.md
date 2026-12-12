# Bài tập Chương 5. Mô hình hóa hành vi cơ bản — Khối thủ tục, rẽ nhánh và vòng lặp

> **Tài liệu lý thuyết tương ứng:** [Chương 5 (`Ly_Thuyet/Chuong_05_Mo_Hinh_Hoa_Hanh_Vi_Co_Ban.md`)](../Ly_Thuyet/Chuong_05_Mo_Hinh_Hoa_Hanh_Vi_Co_Ban.md)  
> **Slide bài giảng:** [`Slide_Chuong_05_Mo_Hinh_Hoa_Hanh_Vi_Co_Ban.pptx`](../Slide_Bai_Giang/Slide_Chuong_05_Mo_Hinh_Hoa_Hanh_Vi_Co_Ban.pptx) · **Tra cứu nhanh:** [Phụ lục A](../Ly_Thuyet/Phu_Luc_A_Bang_Tra_Cuu_Nhanh_Verilog_2001.md) · [Phụ lục C (ModelSim)](../Ly_Thuyet/Phu_Luc_C_Huong_Dan_ModelSim_Va_Danh_Muc_Ma_Nguon.md)

---

## 5.11. Câu hỏi ôn tập và Bài tập thực hành

> Các bài tập dưới đây áp dụng cơ chế tham số hóa cá nhân theo 3 chữ số cuối của Mã số cá nhân (MSSV, ký hiệu $D_2, D_1, D_0$) và chuỗi nhận diện `ID_TAG` theo đúng quy định tại **Phụ lục C**. Hãy đối chiếu giá trị cá nhân trước khi thực hiện.

### Phần A: Bài tập Cốt lõi (Bắt buộc)

#### Bài 5.1: Bắt lỗi cú pháp Mô hình Hành vi Cơ bản
Cho đoạn mã sau chứa cố ý **7 lỗi kỹ thuật điển hình**:

```verilog
module bai5_1_bug (
    input  wire [3:0] i_a, i_b,
    input  wire [1:0] i_sel,
    input  wire       i_clk,
    output reg  [3:0] o_y
);
    bit [3:0] r_tmp;

    always @(i_a or i_sel) begin
        if (i_sel == 2'b00)
            o_y <= i_a & i_b;
        else if (i_sel == 2'b01)
            o_y = i_a | i_b;
    end

    always begin
        r_tmp = i_a ^ i_b;
    end

    always @(*) begin
        while (i_a > 4'd0)
            r_tmp = r_tmp + 4'd1;
    end
endmodule
```

1. Tìm, khoanh tròn và phân tích cơ chế gây sai của đúng **7 lỗi kỹ thuật** trong đoạn mã `bai5_1_bug` trên (thuộc các nhóm: từ khóa chuẩn Verilog-2001/2005, danh sách độ nhạy, trộn toán tử gán, suy diễn Latch, vòng lặp vô tận không có độ nhạy, vòng lặp không tổng hợp được, và đa nguồn lái).
2. Viết lại thành module sạch `<MSSV>_bai5_1_clean` trong tệp `<MSSV>_bai5_1.v` sử dụng `always @(*)` kết hợp `case (i_sel)` thực hiện đủ 4 phép toán tổ hợp theo $D_0$:
   - Nếu $D_0$ chẵn: `AND`, `OR`, `XOR`, `NOT A`.
   - Nếu $D_0$ lẻ: `NAND`, `NOR`, `XNOR`, `NOT B`.
3. Viết Testbench kiểm chứng trên ModelSim bằng **bộ mẫu định hướng gồm 16 ca biên + 64 vector ngẫu nhiên** (hoặc quét vét cạn toàn bộ không gian ngõ vào $2^{10} = 1024$ tổ hợp của `{i_sel, i_a, i_b}`), đạt `Errors: 0, Warnings: 0`.

#### Bài 5.2: Đối chiếu bộ dồn kênh `MUX 4:1` bằng `if-else-if` vs `case`
1. Độ rộng bus cá nhân: $W = 4 + (D_1 \bmod 5)$.
2. Trong tệp `<MSSV>_bai5_2.v`, thiết kế hai module song song chọn 1 trong 4 bus $W$-bit:
   - `<MSSV>_mux4_if #(parameter WIDTH = 4)`: viết bằng `always @(*)` và `if - else if - else`.
   - `<MSSV>_mux4_case #(parameter WIDTH = 4)`: viết bằng `always @(*)` và `case` có `default`.
3. Viết Testbench dùng **bộ mẫu có định hướng gồm 64 vector** (bao phủ đủ 4 giá trị `i_sel` cùng các giá trị biên `0`, `all-1`, xen kẽ `A/5` và ngẫu nhiên — không phải quét vét cạn vì không gian ngõ vào là $2^{4W+2}$), đối chiếu hai ngõ ra bằng toán tử `!==` (`err_cnt == 0`).

#### Bài 5.3: Thiết kế Bộ giải mã `Decoder 3:8` theo phong cách Behavioral
1. Trong `<MSSV>_bai5_3.v`, viết module `<MSSV>_dec3to8_beh` nhận `i_en`, `i_addr[2:0]`, xuất `o_y[7:0]` sử dụng `always @(*)` kết hợp `case`:
   - Nếu $D_2$ chẵn: Ngõ ra **tích cực mức cao** (`o_y = 8'b0000_0001` khi giải mã 0), tắt về `8'h00` khi `i_en = 0`.
   - Nếu $D_2$ lẻ: Ngõ ra **tích cực mức thấp** (`o_y = 8'b1111_1110` khi giải mã 0), tắt về `8'hFF` khi `i_en = 0`.
2. Viết Testbench kiểm chứng toàn bộ 16 tổ hợp `(i_en, i_addr)` trên ModelSim (`16/16 PASS`).

#### Bài 5.4: Thiết kế Bộ mã hóa ưu tiên `Priority Encoder 8→3` an toàn với `casez`
1. Thiết kế module `<MSSV>_penc8to3_beh` nhận ngõ vào 8-bit `i_req[7:0]`, xuất mã 3-bit `o_code[2:0]` và cờ hợp lệ `o_valid`:
   - Nếu $D_0$ chẵn: **bit 7 ưu tiên cao nhất**, giảm dần về **bit 0 ưu tiên thấp nhất** (`i_req[7]` → `i_req[6]` → … → `i_req[0]`).
   - Nếu $D_0$ lẻ: **bit 0 ưu tiên cao nhất**, giảm dần về **bit 7 ưu tiên thấp nhất** (`i_req[0]` → `i_req[1]` → … → `i_req[7]`).
2. Hiện thực bằng `always @(*)` kết hợp cấu trúc **`casez`** với ký tự đại diện `?` và nhánh `default` an toàn.
3. Viết Testbench quét vét cạn 256 tổ hợp ngõ vào và kiểm chứng tường minh 2 ca đặc biệt chứa bit `x`:
   - Đặt `x` ở vị trí bit so sánh cứng cao nhất (`8'bx000_0000` nếu $D_0$ chẵn; `8'b0000_000x` nếu $D_0$ lẻ) → xác nhận rơi vào `default` (`o_valid = 0, o_code = 0`).
   - Đặt `x` ở vị trí dấu `?` (`8'b1xxx_xxxx` nếu $D_0$ chẵn; `8'bxxxx_xxx1` nếu $D_0$ lẻ) → xác nhận vẫn khớp nhánh ưu tiên cao nhất (`o_valid = 1`).

#### Bài 5.5: Thiết kế Bộ đếm số bit 1 (`Popcount`) tham số hóa bằng vòng lặp `for`
1. Độ rộng bus dữ liệu cá nhân: $W = 6 + (D_0 \bmod 3)$ (từ 6 đến 8 bit).
2. Trong `<MSSV>_bai5_5.v`, thiết kế `<MSSV>_popcount #(parameter WIDTH = 8)` nhận `i_data[WIDTH-1:0]`:
   - Sử dụng vòng lặp `for (k = 0; k < WIDTH; k = k + 1)` trong khối `always @(*)` để đếm tổng số bit `1` xuất ra `o_cnt[3:0]`.
   - Xuất thêm cờ `o_flag`: báo hiệu số lượng bit 1 vượt quá một nửa độ rộng bus (`o_cnt > WIDTH/2`) nếu $D_1$ chẵn, hoặc báo cờ Parity chẵn nếu $D_1$ lẻ.
3. Viết Testbench quét hết $2^W$ tổ hợp ngõ vào (`err_cnt == 0`).

---

### Phần B: Bài tập Nâng cao (Khuyến khích)

#### Bài 5.6: Bộ tìm vị trí bit 1 đầu tiên (`Find First Set`) bằng `for` và cờ nhớ
1. Thiết kế module `<MSSV>_ffs8` nhận `i_vec[7:0]`, xuất chỉ số vị trí `o_idx[2:0]` và cờ `o_found`:
   - Sử dụng vòng lặp `for` và biến cờ nhớ cục bộ `v_hit` (không nên dùng lệnh `break` của C).
   - Nếu $D_2$ chẵn: Quét tìm từ LSB lên MSB.
   - Nếu $D_2$ lẻ: Quét tìm từ MSB xuống LSB.
2. Viết Testbench quét vét cạn toàn bộ 256 trường hợp trên ModelSim.

#### Bài 5.7: So sánh Cấu trúc & Tài nguyên Bộ giải mã 7 đoạn Dataflow (`assign`) vs Behavioral (`case`)
Thay vì viết lặp lại Bài 4.6, kế thừa trực tiếp hai biến thể `hex_to_7seg_cc` (Dataflow `?:`, Chương 4) và `hex_to_7seg_beh` (Behavioral `case`, Chương 5):
1. Bổ sung cho cả hai phiên bản ngõ vào chọn cực tính `i_active_low` (`0`: Common Cathode, `1`: Common Anode) và kiểm chứng tương đương tuyệt đối 32/32 tổ hợp `(i_active_low, i_hex)` trên cùng một Testbench (`!==`, `err_cnt == 0`).
2. Phân tích trên giấy (và đối chiếu lại bằng báo cáo tổng hợp LUT/độ trễ khi học Chương 9): so sánh sự khác biệt về độ sâu chuỗi điều kiện (chuỗi `?:` nối tầng so với bảng tra `case` song song), khả năng tối ưu của công cụ tổng hợp FPGA (LUT 4-ngõ vào), và tính dễ bảo trì của mã nguồn.

#### Bài 5.8: Bộ chuyển đổi `Binary sang BCD` tham số hóa bằng Double Dabble
1. Thiết kế module `<MSSV>_bin2bcd #(parameter BIN_W = 8, parameter DIGITS = 3)` nhận `input wire [BIN_W-1:0] i_bin` và xuất bus BCD đóng gói `output reg [4*DIGITS-1:0] o_bcd` (mỗi nhóm 4-bit ứng với một chữ số thập phân) bằng thuật toán Double Dabble có hai vòng lặp `for` lồng nhau với cận tĩnh (`BIN_W` bước dịch, `DIGITS` nhóm 4-bit dùng cắt bit `+: 4`).
2. Chọn cấu hình cá nhân: `(BIN_W=8, DIGITS=3)` nếu $D_0$ chẵn, hoặc `(BIN_W=10, DIGITS=4)` nếu $D_0$ lẻ. Viết Testbench quét vét cạn toàn bộ $2^W$ giá trị (với `W = BIN_W`, tức 256 hoặc 1024 giá trị), tự đối chiếu từng chữ số thập phân (`err_cnt == 0`).

#### Bài 5.9: Thực nghiệm Testbench 4 Vòng lặp + Mô hình Phản hồi `req`/`ack` & Watchdog `disable` *(Nâng cao — Tùy chọn · 60 phút)*
*(Lưu ý: nội dung giao thức bắt tay và Testbench nâng cao được trình bày đầy đủ ở **Chương 7 và Chương 8**; khuyến nghị thực hiện sau khi giải thích và vận dụng phần tự học Mục 5.3).*
1. Trong `<MSSV>_bai5_9.v`, viết trước một module đáp ứng đơn giản `<MSSV>_req_ack_slave` (dùng 1 bộ đếm chu kỳ): khi nhận `i_req = 1` và `i_resp_en = 1`, sau đúng $L = 2 + (D_1 \bmod 4)$ chu kỳ sẽ dựng `o_ack = 1` trong 1 chu kỳ; khi `i_resp_en = 0`, giữ `o_ack = 0` để giả lập thiết bị treo.
2. Trong `<MSSV>_tb_bai5_9.v`, vận hành đủ cả 4 cấu trúc vòng lặp kiểm chứng module trên:
   - `forever`: Sinh xung clock chu kỳ $T = 10 + 2 \cdot (D_0 \bmod 4)$ ns.
   - `repeat`: Giữ Reset qua 3 chu kỳ và nhả tại cạnh xuống `repeat (3) @(negedge clk); rst_n = 1'b1;` (tránh race).
   - `for`: Bơm tuần tự 8 giao dịch khi `i_resp_en = 1` và 1 giao dịch khi `i_resp_en = 0`.
   - `while` kết hợp `fork : wait_guard ... join` và `disable`: Chờ `o_ack`, xác nhận 8 giao dịch đầu hoàn tất đúng độ trễ $L$ và giao dịch thứ 9 được Watchdog ngắt an toàn sau 50 chu kỳ.

#### Bài 5.10: Hiển thị 3 LED 7 đoạn có tính năng xóa số 0 vô nghĩa (Leading-Zero Blanking) *(Nâng cao — 45 phút)*
1. Kế thừa khối `bin8_to_bcd_beh` (Double Dabble — Ví dụ 5.3) và `hex_to_7seg_beh` (Ví dụ 5.4 trong giáo trình); biên dịch tệp các mô-đun con trước khi biên dịch tệp tầng trên và Testbench.
2. Thiết kế module `<MSSV>_bcd_3seg_blank` nhận `i_bin[7:0]` và chân điều khiển `i_blank_en`:
   - Khi `i_blank_en = 1`: Tự động tắt LED hàng trăm nếu bằng 0; tắt cả LED hàng chục nếu cả trăm và chục đều bằng 0 (chữ số hàng đơn vị luôn sáng).
   - Khi `i_blank_en = 0`: Hiển thị đầy đủ 3 chữ số (ví dụ `007`).
3. Viết Testbench kiểm chứng các giá trị biên: 0, 7, 10, 99, 100, 255.

---

### Phần C: Câu hỏi Phân tích mã nguồn và Suy luận Dạng sóng

#### Câu C5.1: Phân tích Sự cố Sinh Latch Ngoài ý muốn
Xét đoạn mã Verilog mô tả bộ giải mã chức năng sau:

```verilog
module alu_decoder_bug (
    input  wire [1:0] op,
    input  wire       en,
    output reg        alu_add,
    output reg        alu_sub
);
    always @(*) begin
        if (en) begin
            if (op == 2'b00)
                alu_add = 1'b1;
            else if (op == 2'b01)
                alu_sub = 1'b1;
        end
    end
endmodule
```

**Yêu cầu:**
1. Khi đoạn mã trên được đưa vào công cụ tổng hợp logic (Quartus hoặc Vivado), công cụ sẽ sinh ra những phần tử nhớ nào ở ngõ ra `alu_add` và `alu_sub`? Tại sao?
2. Giả sử ban đầu cả hai ngõ ra chưa được khởi tạo. Tại $t = 10\text{ ns}$, cấp `en = 1, op = 2'b00` (làm `alu_add = 1`): hỏi lúc này `alu_sub` mang giá trị nào? Đến $t = 20\text{ ns}$, `op` chuyển sang `2'b01` trong khi `en` vẫn bằng `1`: giá trị của `alu_add` và `alu_sub` tại $t = 20\text{ ns}$ sẽ bằng bao nhiêu? Hiện tượng này gây ra hậu quả gì cho khối ALU?
3. Hãy viết lại khối `always @(*)` trên để loại bỏ các phần tử nhớ ngoài ý muốn và đảm bảo mạch hoạt động đúng logic tổ hợp thuần túy.

#### Câu C5.2: Phân tích Bản chất Phần cứng của Vòng lặp `for`
Cho đoạn mã Verilog mô tả mạch tổ hợp sau:

```verilog
module parity_tree_demo (
    input  wire [3:0] in_bus,
    output reg        out_parity
);
    integer i;
    always @(*) begin
        out_parity = 1'b0;
        for (i = 0; i < 4; i = i + 1) begin
            out_parity = out_parity ^ in_bus[i];
        end
    end
endmodule
```

**Yêu cầu:**
1. Hãy vẽ sơ đồ mạch logic phần cứng tương ứng sau khi thực hiện cơ chế Loop Unrolling và tối ưu hóa hằng số (`1'b0 ^ in_bus[0] = in_bus[0]`). Mạch rút gọn cuối cùng gồm chính xác bao nhiêu cổng XOR (3 cổng hay 4 cổng)?
2. Mạch phần cứng trên có chứa bộ đếm xung nhịp hay thanh ghi nào để lưu giá trị của biến `i` không? Biến `i` biến mất ở giai đoạn nào trong luồng thiết kế EDA?
3. Nếu mở rộng lên 64 bit (`WIDTH = 64`), nếu công cụ tổng hợp giữ nguyên cấu trúc nối tiếp tuyến tính không tái cấu trúc, mạch sẽ có độ sâu cổng $O(W)$ gây bất lợi gì về định thời (*Timing*)? Giải thích cách viết tường minh kiến trúc **Cây XOR cân bằng** (*Balanced Tree*, độ sâu $O(\log_2 W)$ — đã học ở Chương 4) và lưu ý rằng các công cụ tổng hợp hiện đại thường có thể tự cân bằng lại phép XOR kết hợp nếu không bị ràng buộc cấu trúc.
