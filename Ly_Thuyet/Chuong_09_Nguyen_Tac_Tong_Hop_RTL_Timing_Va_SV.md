# Chương 9. Nguyên tắc Tổng hợp RTL, Định thời Cơ bản (STA) và Cầu nối sang SystemVerilog

> **Mục tiêu Chương 9:** Sau khi hoàn thành chương này, người học nắm vững:
> 1. Cách công cụ tổng hợp (**Synthesis**) ánh xạ từng cấu trúc **RTL** (*Register Transfer Level*) sang phần cứng thực tế và kiểm soát tối ưu bộ ba **PPA** (*Power, Performance, Area*) thông qua kỷ luật độ rộng bit và phép toán lũy thừa $2^k$.
> 2. Nguyên lý **Phân tích Định thời Tĩnh (STA — *Static Timing Analysis*)** trên đường dẫn *Register-to-Register*: hai phương trình điều kiện **Setup Time** (quyết định tần số tối đa $f_{\max}$) và **Hold Time** (độc lập với tần số clock).
> 3. Hai kỹ thuật tối ưu **RTL** cốt lõi trong công nghiệp: **Pipelining** (*kỹ thuật đường ống*) và **Resource Sharing** (*chia sẻ tài nguyên phần cứng*).
> 4. Bộ **Quy tắc Thiết kế Vi mạch (*IC Design Coding Guidelines*)**: nghiêm cấm **Gated Clock** thủ công bằng cổng logic, thay bằng **Clock Enable** đồng bộ hoặc tế bào **ICG** (*Integrated Clock Gating*), kiểm soát chặt phép toán có dấu `$signed`.
> 5. Nhập môn **Đa miền Xung nhịp (CDC — *Clock Domain Crossing*)**: hiện tượng **Siêu ổn định (*Metastability*)**, thiết kế **Bộ đồng bộ 2 Flip-Flop (`sync_2ff_cdc`)**, bắt tay **Toggle CDC Handshake** và tích hợp nâng cấp **Hệ thống MCU ALU Đa miền Xung nhịp** kế thừa từ Chương 5 và Chương 6.
> 6. Bảng đối chiếu chuyển tiếp trực tiếp từ **Verilog-2001/2005 (IEEE 1364-2001/2005)** sang **SystemVerilog RTL (IEEE 1800)** làm hành trang cho các môn thiết kế **SoC** và kiểm chứng **UVM**.


> **Thời lượng dự kiến:** **4 giờ lên lớp / 8 giờ tự học** *(trong khung 40 giờ lý thuyết toàn học phần; Mục 9.8 Asynchronous FIFO đọc thêm)*.
---

## 9.1. Ánh xạ Cấu trúc RTL sang Phần cứng và Tối ưu hóa PPA (Power, Performance, Area)

> **Mục tiêu:** Hiểu rõ cách công cụ tổng hợp biên dịch mã nguồn RTL thành lưới cổng logic Netlist và phương pháp tối ưu hóa bộ ba chỉ số PPA.

Khi nạp mã RTL vào công cụ tổng hợp (như *Design Compiler* cho **ASIC** hoặc *Vivado / Quartus* cho **FPGA**), trình tổng hợp không chạy tuần tự từng dòng như CPU mà dịch từng biểu thức thành **lưới cổng logic tiêu chuẩn (*Gate-Level Netlist*)**. Chất lượng của vi mạch sinh ra được đo bằng bộ ba **PPA**: **Power** (*Công suất*), **Performance** (*Hiệu năng / Tần số tối đa* $f_{\max}$) và **Area** (*Diện tích silicon hoặc số lượng LUT/Flip-Flop*).

<p align="center"><img src="assets/ch09/fig09_01_rtl_to_hardware_ppa.png" alt="Ánh xạ cấu trúc RTL sang phần cứng và tác động đến PPA" width="780"/></p>
<p align="center"><em>Hình 9.1: Ánh xạ các phép toán RTL sang phần cứng sau tổng hợp và ảnh hưởng tới diện tích, tốc độ (PPA).</em></p>

Bốn nguyên tắc kiểm soát tài nguyên phần cứng ngay từ khi viết mã Verilog:
1. **Kiểm soát chặt độ rộng bit (tránh lạm dụng `integer` trong RTL tổng hợp):** Khai báo `integer cnt;` tạo thanh ghi mặc định **32 bit có dấu**. Nếu chỉ cần đếm từ `0` đến `9`, khai báo đúng `reg [3:0] cnt;` tiết kiệm tới **87,5% số Flip-Flop** và giảm tải bộ cộng so sánh.
2. **Phép nhân/chia hằng số** $2^k$ **vs tổng quát:** Nhân hoặc chia cho lũy thừa $2^k$ (như `a << 2`, `a >> 3`) chỉ là **nối lại dây dẫn (*bit-wiring*)** — tốn **0 cổng logic** và **0 ns trễ**. Ngược lại, phép nhân hai biến (`a * b`) tạo ra mạng cộng từng phần (*Array Multiplier*) hoặc khối **DSP** (*Digital Signal Processing*) chuyên dụng; còn phép chia `/` hoặc chia dư `%` với số chia không phải $2^k$ sẽ sinh khối mạch tổ hợp khổng lồ (hoặc báo lỗi tổng hợp nếu rộng bit lớn).
3. **`if-else-if` vs `case`:** Như đã chứng minh ở Chương 5, chuỗi `if-else-if` dài ánh xạ thành chuỗi **MUX ưu tiên (*Priority MUX*)** làm trễ tăng tuyến tính theo số nhánh; ngược lại, `case` với các hằng số loại trừ lẫn nhau tạo **MUX song song (*Parallel MUX*)** cân bằng trễ tốt hơn.
4. **Hạn chế so sánh quá rộng không cần thiết:** Biểu thức `if (r_cnt >= 16'd1000)` kéo theo mạch so sánh độ lớn 16 bit; nếu chọn ngưỡng đếm là $2^k$ hoặc đếm lùi về `0` (`r_cnt == 0`), mạch chỉ cần một cổng **NOR** kiểm tra bit `0` cực nhanh.

| Cấu trúc Verilog RTL | Phần cứng suy diễn | Ảnh hưởng tới PPA |
| :--- | :--- | :--- |
| `a << k` hoặc `a >> k` ($k$ là hằng số) | Đổi vị trí nối dây dẫn (*Hardwired*) | 0 cổng logic, 0 trễ, tiêu thụ 0 công suất |
| `a * b` (hai biến $W$-bit) | Mảng cộng Array Multiplier / Khối DSP | Tốn nhiều diện tích, đường trễ tổ hợp dài |
| `if - else if - else` | Chuỗi MUX ưu tiên nối tiếp | Trễ tăng theo chiều dài chuỗi điều kiện |
| `case` với các nhánh loại trừ | Cây MUX song song cân bằng | Trễ đồng đều, tốc độ cao hơn chuỗi MUX ưu tiên |

> [!NOTE]
> **Góc Vi Mạch:**
> Trong thiết kế vi mạch chuyên nghiệp, diện tích silicon đồng nghĩa với giá thành sản xuất chip. Việc ép nhỏ độ rộng bus dữ liệu về đúng mức tối thiểu cần thiết là thói quen bắt buộc của kỹ sư thiết kế phần cứng ngay từ ngày đầu viết RTL.

> [!TIP]
> **Ô Tự Kiểm Tra 9.1:**
> 1. Tại sao phép nhân với hằng số $8$ (`a * 8` hoặc `a << 3`) lại không tiêu tốn cổng logic nào trên phần cứng silicon?
> 2. Sự khác biệt về cấu trúc phần cứng giữa chuỗi `if - else if` nhiều nhánh và câu lệnh `case` song song là gì?

---

## 9.2. Nguyên lý Phân tích Định thời Tĩnh (STA Basics) trên Đường dẫn Register-to-Register

> **Mục tiêu:** Nắm vững mô hình đường dẫn Register-to-Register, thiết lập và giải thích hai phương trình ràng buộc Setup Time và Hold Time.

Một hệ thống đồng bộ chạy đúng trên mô phỏng **ModelSim** (nơi các cổng tổ hợp có trễ bằng `0 ns` trừ khi chèn `#delay`) vẫn có thể hỏng hoàn toàn khi chạy thực tế trên silicon nếu vi phạm **Định thời (*Timing*)**. Trong thiết kế vi mạch, công cụ **STA (*Static Timing Analysis*)** kiểm tra toàn bộ các đường truyền tín hiệu từ **Launch Flip-Flop (`FF1`)** đi qua đám mây tổ hợp đến **Capture Flip-Flop (`FF2`)**.

<p align="center"><img src="assets/ch09/fig09_02_sta_setup_hold_timing.png" alt="Sơ đồ đường dẫn Register-to-Register và hai điều kiện Setup Hold" width="780"/></p>
<p align="center"><em>Hình 9.2: Mô hình đường dẫn Register-to-Register và hai phương trình ràng buộc Setup / Hold quyết định tính đúng đắn vật lý của vi mạch.</em></p>

Gọi $T_{\text{clk}}$ là chu kỳ xung nhịp, $T_{cq}$ là trễ từ cạnh xung nhịp ra chân `Q` của `FF1`, $T_{\text{comb}}$ là trễ truyền qua mạch tổ hợp ở giữa, $T_{su}$ và $T_h$ lần lượt là **thời gian thiết lập (*Setup Time*)** và **thời gian giữ (*Hold Time*)** của `FF2`, còn $T_{\text{skew}}$ là độ lệch pha xung nhịp giữa `FF2` và `FF1`:

1. **Điều kiện Setup** (*Setup Constraint* — quyết định tốc độ tối đa $f_{\max}$): Dữ liệu mới phóng ra từ `FF1` ở $t = 0$ phải tới ổn định tại chân `D` của `FF2` **trước** cạnh xung nhịp kế tiếp ít nhất một khoảng $T_{su}$:

$$
T_{\text{clk}} \ge T_{cq} + T_{\text{comb}} + T_{su} - T_{\text{skew}}
$$

   Đường dẫn tổ hợp có tổng $(T_{cq} + T_{\text{comb}} + T_{su})$ lớn nhất toàn chip gọi là **Đường tới hạn (*Critical Path*)**, trực tiếp ấn định tần số hoạt động cực đại $f_{\max} = 1 / T_{\text{clk},\min}$.
2. **Điều kiện Hold** (*Hold Constraint* — độc lập hoàn toàn với $T_{\text{clk}}$): Dữ liệu mới từ `FF1` không được chạy quá nhanh làm ghi đè lên dữ liệu cũ mà `FF2` đang lấy mẫu tại **cùng một cạnh xung nhịp**:

$$
T_{cq,\min} + T_{\text{comb},\min} \ge T_h + T_{\text{skew}}
$$

### Ví dụ tính số STA — Tìm $f_{\max}$ và kiểm tra Hold

Xét một đường dẫn *Register-to-Register* theo mô hình minh họa quy đổi theo đơn vị `ns` (tương đương mức trễ của FPGA tầm trung) với các thông số:

| Thông số định thời | Ký hiệu | Giá trị |
| :--- | :---: | :---: |
| Trễ clock-to-Q cực đại của `FF1` | $T_{cq}$ | $0{,}6\text{ ns}$ |
| Trễ clock-to-Q cực tiểu của `FF1` | $T_{cq,\min}$ | $0{,}4\text{ ns}$ |
| Tổng trễ tổ hợp cực đại (4 tầng cổng × $1{,}2\text{ ns}$) | $T_{\text{comb}}$ | $4{,}8\text{ ns}$ |
| Tổng trễ tổ hợp cực tiểu (4 tầng cổng × $0{,}2\text{ ns}$) | $T_{\text{comb},\min}$ | $0{,}8\text{ ns}$ |
| Setup Time của `FF2` | $T_{su}$ | $0{,}5\text{ ns}$ |
| Hold Time của `FF2` | $T_h$ | $0{,}3\text{ ns}$ |
| Độ lệch clock giữa `FF2` và `FF1` | $T_{\text{skew}}$ | $0{,}2\text{ ns}$ |

**Bước 1 — Tính chu kỳ tối thiểu và tần số cực đại** ($f_{\max}$):

$$
T_{\text{clk},\min} = T_{cq} + T_{\text{comb}} + T_{su} - T_{\text{skew}} = 0{,}6 + 4{,}8 + 0{,}5 - 0{,}2 = 5{,}7\text{ ns}
$$

$$
f_{\max} = \frac{1}{T_{\text{clk},\min}} = \frac{1}{5{,}7 \times 10^{-9}\text{ s}} \approx 175{,}4\text{ MHz}
$$

Nếu thiết kế yêu cầu chạy ở $200\text{ MHz}$ (chu kỳ $5\text{ ns}$), đường dẫn này bị **vi phạm Setup** (*Negative Slack* $= 5{,}0 - 5{,}7 = -0{,}7\text{ ns}$) — cần áp dụng kỹ thuật Pipelining để cắt đôi đường tới hạn.

**Bước 2 — Kiểm tra điều kiện Hold:**

$$
T_{cq,\min} + T_{\text{comb},\min} \ge T_h + T_{\text{skew}}
$$

$$
0{,}4 + 0{,}8 = 1{,}2\text{ ns} \quad \ge \quad 0{,}3 + 0{,}2 = 0{,}5\text{ ns} \quad \text{(Thỏa mãn)}
$$

Hold Slack $= 1{,}2 - 0{,}5 = +0{,}7\text{ ns}$. Mạch không bị vi phạm Hold.

> [!WARNING]
> **Góc Vi Mạch:**
> **Lỗi Hold không thể khắc phục bằng cách giảm tần số clock!** Vì chu kỳ xung nhịp $T_{\text{clk}}$ không hề xuất hiện trong bất đẳng thức Hold, nên nếu mạch bị vi phạm Hold, việc giảm tần số xung nhịp xuống $1\text{ Hz}$ hay $1\text{ kHz}$ cũng hoàn toàn vô nghĩa. Lỗi Hold bắt buộc phải sửa bằng cách chèn thêm các tế bào đệm trễ (Delay Buffers) trên đường dữ liệu hoặc tái cân bằng cây xung nhịp (Clock Tree Balancing).

> [!TIP]
> **Ô Tự Kiểm Tra 9.2:**
> 1. Tại sao nói điều kiện Setup Time quyết định tần số xung nhịp tối đa $f_{\max}$ của chip, trong khi điều kiện Hold Time lại độc lập với tần số xung nhịp?
> 2. Nếu một đường dẫn Register-to-Register có $T_{cq,\min} + T_{\text{comb},\min} < T_h + T_{\text{skew}}$, mạch phần cứng sẽ gặp hiện tượng gì tại cạnh xung nhịp?

---

## 9.3. Hai Kỹ thuật Tối ưu RTL Cốt lõi: Pipelining và Resource Sharing

> **Mục tiêu:** Áp dụng kỹ thuật Pipelining cắt đôi đường tới hạn để nâng cao tần số fmax và kỹ thuật Resource Sharing để tiết kiệm diện tích logic.

Khi báo cáo STA cho thấy vi mạch không đạt tần số mục tiêu (vi phạm Setup Slack) hoặc vượt quá ngân sách diện tích, ta áp dụng hai kỹ thuật tái cấu trúc RTL trong tệp `ex01_rtl_opt_pipe_share.v`:

#### Ví dụ 9.1: Thực nghiệm tối ưu RTL bằng kỹ thuật Pipelining cắt đôi đường tới hạn và Resource Sharing chia sẻ tài nguyên

<p align="center"><img src="assets/ch09/fig09_03_pipelining_and_sharing.png" alt="Minh họa kỹ thuật Pipelining cắt đôi Critical Path và Resource Sharing" width="780"/></p>
<p align="center"><em>Hình 9.3: Kỹ thuật Pipelining chèn thanh ghi cắt đôi Critical Path để tăng fmax (trên) và nguyên lý Resource Sharing gộp khối tính toán qua MUX (dưới — hiệu quả diện tích rõ nhất khi chia sẻ Bộ nhân / DSP).</em></p>

### 9.3.1. *Pipelining* (Đường ống hóa) — Chọn Vị trí Cắt Đường tới hạn để tăng $f_{\max}$
Ở Mục 7.8 (Chương 7), ta đã xây dựng bộ khung điều khiển đường ống (`pipe_stage`, `skid_buffer`, `i_flush`). Ở đây, ta tập trung vào bài toán phân tích định thời: **cắt đường tới hạn ở đâu** để đạt hiệu quả tăng $f_{\max}$ cao nhất.

Xét khối tính tích tổng **MAC** (*Multiply-Accumulate*) $P = (A \times B) + (C \times D)$:
- **Bản 1 tầng (`mac_1stage`):** Cả 2 phép nhân lẫn phép cộng 16 bit đều nằm nối tiếp trong cùng 1 chu kỳ (`Latency = 1`), khiến $T_{\text{comb}} = T_{\text{mul}} + T_{\text{add}}$ rất dài.
- **Bản 2 tầng Pipeline (`mac_2stage_pipe`):** Chèn một hàng thanh ghi trung gian (`r_mul1_s1`, `r_mul2_s1`) ngay sau hai phép nhân. Lúc này độ trễ mỗi chu kỳ giảm xuống $\max(T_{\text{mul}}, T_{\text{add}})$ và **Thông lượng (*Throughput*)** ở trạng thái ổn định vẫn giữ nguyên **1 kết quả / chu kỳ** (đánh đổi **Độ trễ (*Latency*)** tăng từ 1 lên 2 nhịp).
  - **Đánh giá chính xác mức tăng tần số cực đại** ($f_{\max}$): Hệ số tăng tốc lý tưởng là $\frac{T_{\text{mul}} + T_{\text{add}}}{\max(T_{\text{mul}}, T_{\text{add}})}$. Tần số chỉ tăng gần gấp đôi ($2\times$) khi hai tầng cân bằng ($T_{\text{mul}} \approx T_{\text{add}}$). Trong thực tế vi mạch, phép nhân rộng thường chậm hơn phép cộng đáng kể ($T_{\text{mul}} \gg T_{\text{add}}$), nên mức tăng $f_{\max}$ thực tế chỉ đạt khoảng $\frac{T_{\text{mul}} + T_{\text{add}}}{T_{\text{mul}}}$; muốn tăng $f_{\max}$ cao hơn nữa, kỹ sư phải cắt thêm tầng đường ống ngay bên trong bộ nhân (*pipelined multiplier*).

> [!NOTE]
> Đoạn mã `mac_2stage_pipe` dưới đây là mô hình chạy tự do (*free-running*, chỉ lan truyền bit `valid`) dùng để minh họa vị trí đặt thanh ghi cắt đường tới hạn. Khi đưa vào hệ thống thực có áp ngược phía nhận (*back-pressure*) hoặc cần hủy lệnh (*flush*), ta tái sử dụng trực tiếp hai khối **`pipe_stage`** và **`skid_buffer`** của **Mục 7.8** (đồng thời có thể bỏ Reset khỏi thanh ghi dữ liệu `r_mul1_s1`, `r_mul2_s1`, `o_acc`, chỉ Reset bit `valid` theo kỷ luật Mục 7.8.2):

```verilog
// Tầng 1 Pipeline: Nhân song song và chốt kết quả tạm
always @(posedge i_clk or negedge i_rst_n) begin
    if (!i_rst_n) begin
        r_valid_s1 <= 1'b0;
        r_mul1_s1  <= {(2*W){1'b0}};
        r_mul2_s1  <= {(2*W){1'b0}};
    end else begin
        r_valid_s1 <= i_valid;
        if (i_valid) begin
            r_mul1_s1 <= i_a * i_b;
            r_mul2_s1 <= i_c * i_d;
        end
    end
end

// Tầng 2 Pipeline: Thực hiện phép cộng tích lũy
always @(posedge i_clk or negedge i_rst_n) begin
    if (!i_rst_n) begin
        o_valid <= 1'b0;
        o_acc   <= {(2*W+1){1'b0}};
    end else begin
        o_valid <= r_valid_s1;
        if (r_valid_s1)
            o_acc <= {1'b0, r_mul1_s1} + {1'b0, r_mul2_s1};
    end
end
```

### 9.3.2. *Resource Sharing* (Chia sẻ tài nguyên phần cứng)
Nếu viết `if (i_sel) o_sum = i_a + i_b; else o_sum = i_c + i_d;`, công cụ tổng hợp có thể tạo ra **2 bộ cộng song song** rồi dùng MUX chọn ngõ ra (`alu_unshared_2add`). Khi viết lại theo mẫu **Resource Sharing** (`alu_shared_1add`) bằng cách đặt MUX chọn toán hạng trước bộ cộng:

```verilog
wire [W-1:0] w_op1 = (i_sel) ? i_a : i_c;
wire [W-1:0] w_op2 = (i_sel) ? i_b : i_d;
assign o_sum = {1'b0, w_op1} + {1'b0, w_op2}; // Chỉ tốn duy nhất 1 bộ cộng!
```

> [!NOTE]
> **Góc Vi Mạch (Đánh đổi thực tế trên FPGA vs ASIC):**
> Đoạn mã bộ cộng trên minh họa nguyên lý đảo vị trí MUX trước khối số học. Trong thực tế tổng hợp **FPGA**, khi chia sẻ một bộ cộng độ rộng nhỏ, hai bộ MUX chọn toán hạng phía trước có thể tiêu tốn số LUT tương đương (thậm chí nhiều hơn) hai bộ cộng rời, đồng thời cộng thêm độ trễ MUX vào đường tới hạn. Kỹ thuật **Resource Sharing** mang lại hiệu quả tiết kiệm tài nguyên rõ rệt nhất khi áp dụng cho các khối phần cứng tốn kém như **Bộ nhân (`*`) / khối DSP**, bộ chia hoặc khối tính toán dấu phẩy động. Các trình tổng hợp hiện đại có thể tự chia sẻ ở mức độ nhất định, nhưng thiết kế RTL tường minh giúp kỹ sư kiểm soát chính xác diện tích và định thời.

> [!TIP]
> **Ô Tự Kiểm Tra 9.3:**
> 1. Kỹ thuật Pipelining đánh đổi thông số gì (Latency hay Throughput) để đổi lấy việc nâng cao tần số $f_{\max}$?
> 2. Trong kỹ thuật Resource Sharing, bộ dồn kênh MUX được chuyển từ vị trí nào sang vị trí nào quanh khối tính toán số học?

---

## 9.4. Bộ Quy tắc Thiết kế Vi mạch Chuyên nghiệp (IC Design Coding Guidelines)

> **Mục tiêu:** Nhận diện và loại trừ các thực hành xấu gây hỏng mạch: Gated Clock thủ công, Clock logic từ mạch tổ hợp và lỗi ép kiểu có dấu không đồng nhất.

Để mã nguồn RTL an toàn khi đưa xuống quy trình tổng hợp vật lý **ASIC/FPGA**, ta tuân thủ bốn quy tắc kỷ luật cao (tệp `ex02_ic_guidelines_and_cdc.v`):

#### Ví dụ 9.2: Áp dụng quy tắc thiết kế vi mạch, xử lý dữ liệu có dấu và bộ đồng bộ 2 Flip-Flop cho tín hiệu CDC

<p align="center"><img src="assets/ch09/fig09_04_gated_clock_vs_cdc_2ff.png" alt="So sánh Gated Clock bị cấm với Clock Enable và cấu trúc bộ đồng bộ 2-FF CDC" width="780"/></p>
<p align="center"><em>Hình 9.4: Nghiêm cấm tự cắt Gated Clock (trên) và nguyên lý Bộ đồng bộ 2 Flip-Flop (2-FF Synchronizer) cho tín hiệu điều khiển 1-bit đa miền xung nhịp (dưới).</em></p>

1. **Tuyệt đối không tự tạo Gated Clock bằng cổng logic (`assign gclk = i_clk & i_en;`):** Nếu tín hiệu cho phép `i_en` thay đổi khi `i_clk = 1`, ngõ ra `gclk` xuất hiện xung nhiễu hẹp (*Glitch*) kích lật nhầm Flip-Flop; đồng thời cổng `&` chèn thêm trễ lên cây xung nhịp làm lệch pha (*Clock Skew*) gây lỗi Hold dây chuyền. Giải pháp chuẩn là giữ sạch `posedge i_clk` và đưa điều kiện kích hoạt vào nhánh **Clock Enable** (`if (i_en) o_q <= i_d;`) — khi cần giảm công suất động trên **ASIC**, công cụ tự thay thế bằng tế bào chuẩn **ICG (*Integrated Clock Gating*)** đã hiệu chỉnh không Glitch.
2. **Không dùng ngõ ra mạch tổ hợp làm xung Clock hoặc chân Reset bất đồng bộ:** Mạch tổ hợp luôn có hiện tượng lệch trễ dẫn tới các gai nhiễu thoáng qua (*Hazards*). Mọi xung nhịp chia tần trong logic phải chuyển thành xung cho phép **`o_tick` 1 chu kỳ** đồng bộ theo xung nhịp gốc (như `counter_updn_mod_n` ở Chương 6).
3. **Đồng nhất kiểu có dấu (`signed`) trong tính toán Datapath:** Trong **Verilog-2001/2005**, nếu chỉ cần **1 toán hạng không dấu** xuất hiện trong biểu thức cộng/nhân có chứa toán hạng có dấu, toàn bộ biểu thức bị ép ngầm định thành phép toán **không dấu (*unsigned*)** dẫn đến hỏng dấu âm! Đặc biệt lưu ý rằng **phép ghép bit `{...}` trong Verilog luôn trả về kết quả kiểu không dấu (`unsigned`)** kể cả khi các thành phần bên trong là `signed`; do đó sau khi mở rộng bit dấu (`{w_mult[2*W-1], w_mult}`), ta bắt buộc phải bọc tường minh trong `$signed(...)` như module `signed_datapath_clean`.
4. **Một thanh ghi chỉ có một miền Clock và một khối `always` điều khiển:** Tránh phát sinh *Multi-driver* và tránh trộn lẫn đồng bộ/bất đồng bộ trên cùng tín hiệu.

```verilog
// Chuẩn vi mạch xử lý dữ liệu có dấu:
module signed_datapath_clean #(parameter W = 8)(
    input  wire signed [W-1:0]   i_a_signed,
    input  wire signed [W-1:0]   i_b_signed,
    input  wire [W-1:0]          i_c_unsigned, // Cần ép kiểu tường minh!
    output wire signed [2*W:0]   o_res_signed
);
    wire signed [2*W-1:0] w_mult = i_a_signed * i_b_signed;
    // Ép kiểu có dấu cho toán hạng không dấu trước khi cộng:
    wire signed [W:0]     w_c_ext = $signed({1'b0, i_c_unsigned});
    assign o_res_signed = $signed({w_mult[2*W-1], w_mult}) + $signed({{W{w_c_ext[W]}}, w_c_ext});
endmodule
```

> [!NOTE]
> **Góc Vi Mạch:**
> Trong Verilog, quy tắc ép kiểu ngầm định của chuẩn IEEE 1364 quy định: nếu trong một biểu thức có cả toán hạng `signed` và `unsigned`, toán hạng `signed` sẽ bị tự động ép thành `unsigned`. Đây là một trong những nguyên nhân phổ biến nhất gây sai lệch kết quả trong các thuật toán xử lý tín hiệu số (DSP).

> [!TIP]
> **Ô Tự Kiểm Tra 9.4:**
> 1. Tại sao việc tự ý dùng cổng AND để ngắt xung nhịp (`assign gclk = clk & en;`) lại bị nghiêm cấm trong thiết kế RTL chuẩn?
> 2. Điều gì xảy ra với dấu của biểu thức `a * b` nếu biến `a` là `signed` còn biến `b` là `unsigned`?

---

## 9.5. Nhập môn Đa miền Xung nhịp (Clock Domain Crossing — CDC)

> **Mục tiêu:** Giải thích hiện tượng Metastability giữa hai miền clock bất đồng bộ, thiết kế mạch 2-FF Synchronizer và giao thức Toggle CDC Handshake.

Các hệ thống SoC thực tế thường vận hành đồng thời nhiều tần số xung nhịp độc lập nhau — ví dụ miền giao tiếp ngoại vi chậm `i_clk_host` ($37\text{ MHz}$) và miền lõi tính toán nhanh `i_clk_sys` ($100\text{ MHz}$). Tỷ số tần số không nguyên khiến hai cạnh xung nhịp sớm muộn sẽ trượt sát vào nhau và vi phạm cửa sổ Setup/Hold, đẩy Flip-Flop nhận rơi vào trạng thái **Siêu ổn định (*Metastability*)** — ngõ ra lơ lửng không xác định mức logic `0` hay `1` trong một khoảng thời gian.

### Giải pháp *2-FF CDC Synchronizer* & *Toggle Handshake*

1. **Với tín hiệu điều khiển đơn bit thay đổi chậm (`sync_2ff_cdc`):** Đưa tín hiệu qua nối tiếp **2 Flip-Flop** chạy bằng `i_clk_dst`. Tầng thứ nhất (`r_meta_q1`) chấp nhận có thể dính Metastability và có trọn 1 chu kỳ `i_clk_dst` để tự phân giải về mức `0` hoặc `1` ổn định trước khi tầng thứ hai (`o_sync_sig`) lấy mẫu.
   - **Quy tắc độ rộng xung nguồn tối thiểu:** Để mạch 2-FF đơn thuần chắc chắn bắt được xung điều khiển ở miền đích mà không bị bỏ sót giữa hai cạnh `i_clk_dst`, độ rộng xung ở miền nguồn phải tối thiểu bằng $1{,}5\text{–}2$ chu kỳ xung nhịp đích ($T_{\text{clk,dst}}$). Khi truyền xung ngắn 1 chu kỳ từ miền nhanh sang miền chậm, bắt buộc phải đổi xung thành tín hiệu đảo mức (**Toggle CDC** như `pulse_cdc_toggle`).
   - **Thuộc tính bảo vệ trên FPGA (Xilinx & Intel Quartus):** Gắn thuộc tính đồng bộ lên **cả 2 Flip-Flop** (`r_meta_q1` và `o_sync_sig`) để công cụ xếp chúng sát nhau về mặt vật lý (giảm trễ định tuyến, tăng tối đa thời gian phân giải) và ngăn tối ưu hóa gộp thành thanh ghi dịch LUT: dùng `(* ASYNC_REG = "TRUE" *)` cho **Xilinx Vivado** và `(* altera_attribute = "-name SYNCHRONIZER_IDENTIFICATION FORCED_IF_ASYNCHRONOUS" *)` (kết hợp `(* preserve *)`) cho **Intel Quartus** (như bo mạch **DE25-Standard Intel Agilex 5**):

```verilog
module sync_2ff_cdc (
    input  wire i_clk_dst,
    input  wire i_rst_dst_n,
    input  wire i_async_sig,
    (* ASYNC_REG = "TRUE" *)
    (* altera_attribute = "-name SYNCHRONIZER_IDENTIFICATION FORCED_IF_ASYNCHRONOUS" *)
    output reg  o_sync_sig
);
    // Gan thuoc tinh bao ve len CA 2 FF (tuong thich Xilinx Vivado & Intel Quartus)
    (* ASYNC_REG = "TRUE" *)
    (* altera_attribute = "-name SYNCHRONIZER_IDENTIFICATION FORCED_IF_ASYNCHRONOUS" *)
    reg r_meta_q1;

    always @(posedge i_clk_dst or negedge i_rst_dst_n) begin
        if (!i_rst_dst_n) begin
            r_meta_q1  <= 1'b0;
            o_sync_sig <= 1'b0;
        end else begin
            r_meta_q1  <= i_async_sig;  // Tang 1: phan giai Metastability trong 1 nhip
            o_sync_sig <= r_meta_q1;    // Tang 2: cung cap tin hieu da on dinh
        end
    end
endmodule
```

2. **Với bus dữ liệu đa bit (`mcu_cdc_pipe_top`):**
   - **Cảnh báo sống còn:** Tuyệt đối **không đặt `sync_2ff_cdc` song song lên từng bit của bus đa bit**, vì sự lệch trễ vật lý giữa các đường dây (*Bit Skew*) có thể làm một số bit đến ở chu kỳ $N$ trong khi các bit còn lại nhảy sang chu kỳ $N+1$, tạo ra giá trị sai lệch hoàn toàn.
   - Để truyền gói dữ liệu đa bit an toàn giữa hai miền clock bất đồng bộ, ta sử dụng cơ chế **Bắt tay Đảo cờ (*Toggle CDC Handshake*)**: miền phát giữ cố định bus dữ liệu cho đến khi nhận lại tín hiệu xác nhận (*Acknowledge*) từ miền thu; nhờ vậy tại thời điểm miền thu chốt dữ liệu, toàn bộ các bit đã tĩnh tuyệt đối trên đường truyền.

> [!WARNING]
> **Góc Vi Mạch:**
> Mạch đồng bộ 2-FF không thể loại bỏ 100% hiện tượng Metastability về mặt vật lý lý thuyết. Nó có nhiệm vụ kéo dài thời gian phân giải (*Resolution Time*) để **giảm xác suất lỗi theo hàm mũ**, nâng mạnh thời gian trung bình giữa các lỗi (**MTBF** — phụ thuộc vào tần số xung nhịp, tần suất chuyển trạng thái ngõ vào và công nghệ bán dẫn), đáp ứng yêu cầu độ tin cậy thực tế cho thiết bị thương mại.

> [!TIP]
> **Ô Tự Kiểm Tra 9.5:**
> 1. Tại sao không được đặt các mạch đồng bộ 2-FF song song trực tiếp lên từng bit của một bus dữ liệu đa bit?
> 2. Thuộc tính `(* ASYNC_REG = "TRUE" *)` trong FPGA có tác dụng gì đối với vị trí vật lý của hai Flip-Flop trong mạch đồng bộ?

---

## 9.6. Cầu nối Chuyển tiếp từ Verilog-2001 sang SystemVerilog RTL (IEEE 1800)

> **Mục tiêu:** Nắm vững bảng ánh xạ cú pháp từ Verilog-2001 sang SystemVerilog RTL, hiểu rõ vai trò của logic, always_comb, always_ff và enum.

Toàn bộ giáo trình tuân thủ chuẩn **Verilog-2001/2005 (IEEE 1364-2001/2005, có hỗ trợ hàm hệ thống `$clog2`)** để tương thích rộng rãi với các công cụ EDA. Khi bước sang học phần **Thiết kế Vi mạch SoC** và **Kiểm chứng Hiện đại (*SystemVerilog / UVM*)**, chuẩn **SystemVerilog (IEEE 1800)** bổ sung các từ khóa mới giúp công cụ kiểm tra ý định thiết kế và bắt lỗi ngay ở bước biên dịch:

<p align="center"><img src="assets/ch09/fig09_05_sv_bridge_and_mcu_capstone.png" alt="Bảng chuyển đổi từ Verilog-2001 sang SystemVerilog và kiến trúc Capstone mcu_cdc_pipe_top" width="780"/></p>
<p align="center"><em>Hình 9.5: Lộ trình nâng cấp cú pháp từ Verilog-2001 sang SystemVerilog (trái) và sơ đồ hệ thống Capstone đa miền xung nhịp (phải).</em></p>

| Hạng mục thiết kế | Chuẩn Verilog-2001 (Giáo trình này) | Chuẩn SystemVerilog (IEEE 1800) | Lợi ích kỹ thuật bổ sung |
| :--- | :--- | :--- | :--- |
| **Kiểu tín hiệu** | `wire` (nối dây) / `reg` (trong `always`) | Thống nhất `logic` (cho tín hiệu đơn nguồn lái) | Phát hiện lỗi Multi-driver ngay khi biên dịch; **lưu ý:** `logic` *không thay thế* `wire`/`tri` trên bus hai chiều đa nguồn lái (`inout`) |
| **Khối mạch tổ hợp** | `always @(*)` | `always_comb` | Cảnh báo tự động nếu thiếu nhánh sinh Latch |
| **Khối mạch tuần tự** | `always @(posedge clk ...)` | `always_ff @(posedge clk ...)` | Kiểm tra khối chỉ sinh ra Flip-Flop thực sự |
| **Trạng thái FSM** | `localparam [1:0] S0 = 2'b00;` | `typedef enum logic [1:0] {S0, S1} state_t;` | Waveform hiển thị tên chữ, kiểm tra kiểu chặt chẽ |
| **Giao tiếp bus đa chân**| Khai báo rời từng dây cổng | `interface / modport` | Gom hàng chục dây bus SoC thành một cổng duy nhất |

Ví dụ đối chiếu một mô-đun FSM viết bằng cú pháp SystemVerilog (yêu cầu bật cờ `-sv` khi biên dịch):

```systemverilog
// [SystemVerilog IEEE 1800 - Tham khảo chuyển tiếp]
typedef enum logic [1:0] { ST_IDLE, ST_RUN, ST_DONE } fsm_state_e;

module sv_bridge_demo (
    input  logic i_clk, i_rst_n, i_go,
    output logic o_busy
);
    fsm_state_e r_state, r_next;

    always_ff @(posedge i_clk or negedge i_rst_n) begin
        if (!i_rst_n) r_state <= ST_IDLE;
        else          r_state <= r_next;
    end

    always_comb begin
        r_next = ST_IDLE;
        o_busy = 1'b0;
        unique case (r_state)
            ST_IDLE: r_next = (i_go) ? ST_RUN : ST_IDLE;
            ST_RUN:  begin o_busy = 1'b1; r_next = ST_DONE; end
            ST_DONE: r_next = ST_IDLE;
            default: r_next = ST_IDLE;
        endcase
    end
endmodule
```

> [!NOTE]
> **Góc Vi Mạch:**
> Từ khóa `always_comb` trong SystemVerilog vượt trội hơn `always @(*)` của Verilog-2001 ở hai điểm: (1) tự động kích hoạt một lần tại thời điểm $t = 0$ để khởi tạo biến tổ hợp; (2) tự động theo dõi danh sách độ nhạy xuyên qua cả các hàm con (`function`) được gọi bên trong khối.

> [!TIP]
> **Ô Tự Kiểm Tra 9.6:**
> 1. Từ khóa `logic` trong SystemVerilog thay thế cho hai từ khóa nào trong Verilog-2001?
> 2. Sự khác biệt giữa `always_comb` và `always @(*)` khi có chứa hàm con bên trong là gì?

---

## 9.7. Ví dụ Thiết kế Tổng hợp: Hệ thống MCU Đa miền Xung nhịp CDC kết hợp Pipeline và Quét 3 LED 7 đoạn

> **Mục tiêu:** Tích hợp toàn diện hệ thống Capstone kết nối đa miền xung nhịp CDC (37 MHz và 100 MHz), tầng Pipeline và bộ quét hiển thị LED từ các chương trước.

Tệp `ex03_mcu_pipeline_and_cdc_top.v` hiện thực hóa kiến trúc Capstone đỉnh cao:

#### Ví dụ 9.3: Thiết kế hệ thống Capstone MCU ALU Đa miền Xung nhịp kết hợp Bắt tay Toggle CDC và Quét 3 LED 7 đoạn

1. **Miền giao tiếp Host chậm (`i_clk_host = 37 MHz`):** Tiếp nhận gói lệnh điều khiển 12-bit `{bcd_mode, op[2:0], a[3:0], b[3:0]}` và nút nhấn `i_host_btn`. Tín hiệu yêu cầu được chuyển đổi thành cờ đảo `r_req_toggle` và giữ cố định dữ liệu trên thanh ghi `r_host_cmd_hold`.
2. **Cơ chế Toggle CDC Handshake 2 chiều:**
   - Cờ `r_req_toggle` từ miền Host đi qua bộ đồng bộ `sync_2ff_cdc` sang miền hệ thống `i_clk_sys = 100 MHz`.
   - Miền hệ thống phát hiện cạnh chuyển mức, chốt an toàn bus 12-bit tĩnh, kích hoạt tính toán, đồng thời gửi cờ đảo `r_ack_toggle` quay ngược lại qua `sync_2ff_cdc` về miền Host để nhả cờ `o_host_busy = 0`.
3. **Miền lõi xử lý hệ thống nhanh (`i_clk_sys = 100 MHz`):** Tích hợp tầng thanh ghi ngõ ra đồng bộ chặn lan truyền glitch (kèm định hướng thay thế trực tiếp bằng đường ống 3 tầng có điều khiển `valid`/`ready` + `skid_buffer` từ Mục 7.8 khi nâng cấp lên luồng lệnh tốc độ cao), lõi MCU ALU tính toán đầy đủ 8 phép toán số học/logic, và bộ giải mã quét ghép kênh 3 LED 7 đoạn (`o_seg_scan[6:0]`, `o_digit_sel[2:0]`) kế thừa trọn vẹn từ Chương 5 và 6.

Trong Testbench `tb_ex03_mcu_pipeline_and_cdc_top.v`, hai xung nhịp lệch pha có chu kỳ không nguyên (`27 ns` và `10 ns`) chạy song song, chứng minh quá trình truyền lệnh qua biên giới CDC hoàn toàn không có lỗi dữ liệu và hiển thị kết quả chuẩn xác.

#### Đánh giá Định lượng Thông lượng CDC và Hướng Mở rộng Pipeline (`pipe_stage`)
Khi lựa chọn cơ chế CDC cho hệ thống SoC, cần đối chiếu trực tiếp yêu cầu về thông lượng (*Throughput*) và băng thông lệnh:

| Tiêu chí so sánh | Toggle CDC Handshake (`ex03_mcu_pipeline_and_cdc_top.v`) | Asynchronous FIFO (Mục 9.8) |
| :--- | :--- | :--- |
| **Thông lượng tối đa** | $\approx 1$ gói lệnh sau mỗi $4\text{–}6$ chu kỳ clock chậm (chờ khép vòng `req → 2-FF → ack → 2-FF`) | Lên tới **1 từ dữ liệu / chu kỳ** (khi FIFO chưa đầy) |
| **Tài nguyên phần cứng** | Rất gọn (1 thanh ghi giữ lệnh + 2 bộ `sync_2ff_cdc`) | Lớn hơn (RAM 2 cổng + 2 bộ mã hóa Gray + 2 bộ `sync_2ff_cdc` nhiều bit) |
| **Phạm vi ứng dụng** | Lệnh cấu hình rời rạc, nút nhấn, thanh ghi điều khiển (CSR) | Luồng dữ liệu liên tục tốc độ cao (Video, UART/SPI burst, DMA) |

> **Gợi ý mở rộng kiến trúc (Kết nối Mục 7.8):** Bản `ex03_mcu_pipeline_and_cdc_top.v` giữ nguyên khối lõi đã kiểm chứng sạch trên ModelSim để tập trung vào biên giới CDC. Khi nâng cấp thành hệ thống xử lý luồng lệnh tốc độ cao, ta chỉ cần thay tầng thanh ghi ngõ ra đơn bằng chuỗi 3 khối **`pipe_stage`** (hoặc **`skid_buffer`** có bắt tay `valid`/`ready` ở **Mục 7.8**) chèn lần lượt giữa ba phân đoạn: **CDC Receiver → MCU ALU → Double Dabble BCD → Bộ quét LED 7 đoạn**.

> [!NOTE]
> **Góc Vi Mạch:**
> Kiến trúc Capstone này phản ánh đúng cấu trúc thực tế của một chip vi điều khiển SoC hiện đại: khối CPU/ALU trung tâm chạy ở tần số cao hàng trăm MHz, trong khi khối giao tiếp ngoại vi (SPI, I2C, UART) chạy ở tần số thấp hàng chục MHz. Giao thức Toggle Handshake giúp hai miền clock độc lập trao đổi thông tin tin cậy mà không đòi hỏi cây clock toàn cục phải đồng pha.

> [!TIP]
> **Ô Tự Kiểm Tra 9.7:**
> 1. Trong hệ thống Capstone trên, dữ liệu bus 12-bit được bảo đảm an toàn như thế nào trong thời gian cờ `o_host_busy` đang bật mức 1?
> 2. Tần số của miền xung nhịp Host và miền xung nhịp Lõi hệ thống lần lượt là bao nhiêu MHz?

---

## 9.8. Đọc Thêm: Bộ đệm FIFO Bất đồng bộ (Asynchronous FIFO) và Mã hóa Gray Code

> [!NOTE]
> Phần đọc thêm này dành cho người học muốn tìm hiểu hướng mở rộng tự nhiên từ **Synchronous FIFO (Chương 7)** và **Toggle CDC Handshake (Mục 9.5)** sang bài toán truyền luồng dữ liệu tốc độ cao qua hai miền xung nhịp bất đồng bộ trong thiết kế SoC thực tế.

Bộ đệm FIFO đồng bộ `sync_fifo` ở Chương 7 dùng 1 xung nhịp duy nhất cho cả cổng ghi lẫn cổng đọc. Khi hai khối chạy ở hai tần số khác nhau và dữ liệu truyền liên tục không thể dừng chờ bắt tay từng gói, ta cần đến **Asynchronous FIFO** (*FIFO Bất đồng bộ*):
- Cổng ghi chạy theo `i_clk_wr` riêng.
- Cổng đọc chạy theo `i_clk_rd` riêng.
- Hai con trỏ ghi `wr_ptr` và đọc `rd_ptr` được **mã hóa bằng Gray Code** trước khi truyền qua mạch đồng bộ `sync_2ff_cdc` sang miền xung nhịp đối diện.

Nhờ tính chất chỉ có đúng 1 bit thay đổi giữa hai giá trị kế tiếp của mã Gray, ngay cả khi các bit gặp hiện tượng lệch pha trên đường truyền (*Bit Skew*), giá trị giải mã ở miền nhận chỉ có thể chênh lệch tối đa 1 đơn vị, hoàn toàn không bao giờ sinh ra giá trị ma hay gây tràn/thiếu hàng đợi.

---

## 9.9. Kiểm chứng trọn bộ Chương 9 trên ModelSim

Mở **ModelSim** → `File → Change Directory` trỏ vào `01 - Projects/chinh-sua-giao-trinh-verilog/src/ch09` và chạy `run_all_ch09.do`:

```tcl
do run_all_ch09.do
```

Kết quả biên dịch nghiêm ngặt `vlog -vlog01compat -lint` và thực thi lần lượt 3 Testbench:

```text
# vlog -vlog01compat -lint ex01_rtl_opt_pipe_share.v tb_ex01_rtl_opt_pipe_share.v
# Errors: 0, Warnings: 0
# vlog -vlog01compat -lint ex02_ic_guidelines_and_cdc.v tb_ex02_ic_guidelines_and_cdc.v
# Errors: 0, Warnings: 0
# vlog -vlog01compat -lint ../ch05/ex03_four_loops_and_bcd.v ../ch05/ex04_behav_compare_and_mcu_alu_bcd.v ../ch06/ex03_reset_shift_counter_edge.v ../ch06/ex04_seq_mcu_alu_mux7seg.v ex02_ic_guidelines_and_cdc.v ex03_mcu_pipeline_and_cdc_top.v tb_ex03_mcu_pipeline_and_cdc_top.v
# Errors: 0, Warnings: 0
# PASS: ex01_rtl_opt_pipe_share verified cleanly (0 Errors).
# PASS: ex02_ic_guidelines_and_cdc verified cleanly (0 Errors, 5/5 CDC pulses).
# PASS: ex03_mcu_pipeline_and_cdc_top verified cleanly (0 Errors).
```


### Bảng Kế thừa IP Chương 9 (Đích Capstone Toàn Giáo trình)

| Hạng mục | Tệp / Module cốt lõi | Vai trò trong chuỗi kế thừa toàn giáo trình |
| :--- | :--- | :--- |
| **Kế thừa từ chương trước** | `ex03_four_loops_and_bcd.v` & `ex04_behav_compare_and_mcu_alu_bcd.v` (Chương 5), `ex03_reset_shift_counter_edge.v` & `ex04_seq_mcu_alu_mux7seg.v` (Chương 6), `pipe_stage` (Chương 7), khung Testbench (Chương 8) | Hợp nhất toàn bộ chuỗi IP MCU ALU, Double Dabble BCD, bộ quét 3 LED 7 đoạn và khung kiểm chứng tự động vào miền lõi 100 MHz |
| **Xây dựng tại Chương 9** | `ex01_rtl_opt_pipe_share.v` (`mac_2stage_pipe`, `alu_shared_1add`), `ex02_ic_guidelines_and_cdc.v` (`signed_datapath_clean`, `sync_2ff_cdc`, `pulse_cdc_toggle`), `ex03_mcu_pipeline_and_cdc_top.v` | Hoàn thiện hệ thống **Capstone MCU Đa miền Xung nhịp (37 MHz ↔ 100 MHz)** an toàn CDC, tối ưu STA/PPA và cầu nối sang SystemVerilog RTL |
| **Tái sử dụng ở giai đoạn sau** | `sync_2ff_cdc`, `pulse_cdc_toggle`, `mcu_cdc_pipe_top`, `sv_bridge_demo` | Làm nền tảng triển khai thực tế trên bo mạch **DE25-Standard (Intel Agilex 5)** ở **Phụ lục D** và các học phần **Thiết kế SoC / Kiểm chứng UVM** |

---

> **Hệ thống Bài tập Chương 9:** Xem đầy đủ phần bài tập cốt lõi, bài tập nâng cao và câu hỏi phân tích tại [`Bai_Tap/Bai_Tap_Chuong_09.md`](../Bai_Tap/Bai_Tap_Chuong_09.md).
