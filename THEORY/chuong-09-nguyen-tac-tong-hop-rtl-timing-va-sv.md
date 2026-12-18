# Chương 9. Nguyên tắc Tổng hợp RTL, Định thời Cơ bản (STA) và Cầu nối sang SystemVerilog

> **Mục tiêu Chương 9:** Sau khi hoàn thành chương này, người học có thể:
> 1. Giải thích cách công cụ tổng hợp (**Synthesis**) chuyển đổi mã **RTL** (*Register Transfer Level*) sang phần cứng thực tế (ASIC hoặc FPGA) và kiểm soát bộ ba **PPA** (*Power, Performance, Area*) thông qua kỷ luật độ rộng bit và phép toán lũy thừa $2^k$.
> 2. Phân tích nguyên lý **Định thời Tĩnh (STA — *Static Timing Analysis*)** trên đường dẫn *Register-to-Register*: hai điều kiện **Setup Time** (giới hạn tần số $f_{\max}$) và **Hold Time** (kiểm tra cùng cạnh xung nhịp).
> 3. Áp dụng hai kỹ thuật tối ưu **RTL** cốt lõi: **Pipelining** (*đường ống*) và **Resource Sharing** (*chia sẻ tài nguyên*), đồng thời phân biệt ý định RTL với kết quả báo cáo tổng hợp.
> 4. Tuân thủ bộ **Quy tắc Thiết kế Vi mạch (*IC Design Coding Guidelines*)**: tránh tự tạo **Gated Clock** bằng cổng logic rời, ưu tiên **Clock Enable** đồng bộ hoặc tế bào **ICG** (*Integrated Clock Gating*) được hỗ trợ, kiểm soát chặt phép toán có dấu `$signed`.
> 5. Hiểu nguyên lý **Đa miền Xung nhịp (CDC — *Clock Domain Crossing*)**: bản chất xác suất của **Siêu ổn định (*Metastability*)**, phạm vi áp dụng của **Bộ đồng bộ 2 Flip-Flop (`sync_2ff_cdc`)**, bắt tay **Toggle CDC Handshake** và hệ thống **MCU ALU Đa miền Xung nhịp** kế thừa từ Chương 5 và Chương 6.
> 6. Sử dụng bảng đối chiếu chuyển tiếp từ **Verilog-2001/2005 (IEEE 1364-2001/2005)** sang **SystemVerilog RTL (IEEE 1800)** làm hành trang cho các học phần thiết kế **SoC** và kiểm chứng **UVM**.


> **Thời lượng dự kiến:** **4 giờ lên lớp / 8 giờ tự học** *(trong khung 40 giờ lý thuyết toàn học phần; Mục 9.8 Asynchronous FIFO đọc thêm)*.
---

## 9.1. Ánh xạ Cấu trúc RTL sang Phần cứng và Tối ưu hóa PPA (Power, Performance, Area)

> **Mục tiêu:** Hiểu rõ cách công cụ tổng hợp biên dịch mã nguồn RTL thành lưới cổng logic Netlist và phương pháp tối ưu hóa bộ ba chỉ số PPA.

Khi nạp mã RTL vào công cụ tổng hợp (như *Design Compiler* cho **ASIC** hoặc *Vivado / Quartus* cho **FPGA**), trình tổng hợp không chạy tuần tự từng dòng như CPU mà chuyển đổi RTL thành biểu diễn phần cứng, tối ưu logic và ánh xạ (*technology mapping*) theo thư viện cell của **ASIC** (tạo *Gate-Level Netlist*) hoặc tài nguyên **LUT/FF/DSP/BRAM** của **FPGA**. Chất lượng của vi mạch sinh ra được đánh giá theo bộ ba **PPA**: **Power** (*Công suất*), **Performance** (*Hiệu năng / Tần số tối đa* $f_{\max}$) và **Area** (*Diện tích silicon hoặc tài nguyên FPGA*).

<p align="center"><img src="assets/ch09/fig09_01_rtl_to_hardware_ppa.png" alt="Ánh xạ cấu trúc RTL sang phần cứng và tác động đến PPA" width="780"/></p>
<p align="center"><em>Hình 9.1: Ánh xạ các phép toán RTL sang phần cứng sau tổng hợp và ảnh hưởng tới diện tích, tốc độ (PPA).</em></p>

Bốn nguyên tắc kiểm soát tài nguyên phần cứng ngay từ khi viết mã Verilog:
1. **Kiểm soát chặt độ rộng bit (tránh lạm dụng `integer` trong RTL tổng hợp):** Theo ngôn ngữ, `integer cnt;` có độ rộng mặc định **32 bit có dấu**; nếu toàn bộ độ rộng được sử dụng, tài nguyên thanh ghi sẽ tăng lên. Khi chỉ cần đếm từ `0` đến `9`, khai báo `reg [3:0] cnt;` thể hiện rõ ý định phần cứng (giảm từ 32 bit xuống 4 bit thanh ghi trước tối ưu — tương ứng mức giảm lý thuyết $87{,}5\%$, không phải cam kết PPA cuối cùng vì công cụ vẫn có thể tối ưu các bit thừa).
2. **Phép nhân/chia hằng số** $2^k$ **vs tổng quát:** Dịch trái/phải với số vị trí cố định (`a << 2`, `a >> 3`) thường được thực hiện bằng **nối lại dây dẫn và chọn bit**, không cần bộ dịch tổng quát (tuy nhiên độ rộng, dấu, cắt/mở rộng bit và đường định tuyến vẫn ảnh hưởng mạch thực; cần phân biệt dịch logic `>>` với dịch số học `>>>` trên toán hạng `signed`). Ngược lại, phép nhân hai biến (`a * b`) tạo ra mạng cộng từng phần (*Array Multiplier*) hoặc khối **DSP** (*Digital Signal Processing*); còn phép chia `/` hoặc chia dư `%` tổng quát có thể tốn tài nguyên và gây trễ lớn (với hằng số, công cụ có thể tối ưu thành mạng logic gọn hơn, hoặc thiết kế theo phép chia tuần tự nhiều chu kỳ).
3. **`if-else-if` vs `case`:** Chuỗi `if-else-if` mô tả **ưu tiên tuần tự** về mặt chức năng, còn `case` mô tả lựa chọn theo giá trị. Khi các nhánh loại trừ lẫn nhau, `case` thường thuận lợi cho cấu trúc chọn song song, nhưng cấu trúc phần cứng cụ thể sau tối ưu hóa luôn phụ thuộc vào điều kiện, độ rộng và công cụ tổng hợp.
4. **Hạn chế so sánh quá rộng không cần thiết:** Biểu thức `if (r_cnt >= 16'd1000)` cần bộ so sánh độ lớn 16 bit; đếm lùi về `0` (`r_cnt == 0`) là một lựa chọn có thể đơn giản hóa phép kiểm tra bằng cây logic hoặc LUT kiểm tra toàn bộ bit bằng 0 tùy độ rộng (lưu ý việc đổi sang đếm lùi cũng làm thay đổi chuỗi trạng thái của bộ đếm).

Ngoài diện tích và tốc độ, cần cân nhắc hai thành phần của **Công suất (*Power*)**:
- **Công suất động (*Dynamic Power*):** Phụ thuộc điện dung tải, tần số hoạt động, điện áp và tần suất chuyển mạch ($P_{\text{dyn}} \propto \alpha C V^2 f$).
- **Công suất rò (*Leakage Power*):** Phụ thuộc công nghệ bán dẫn, loại cell, trạng thái logic và nhiệt độ.
- Lưu ý rằng giảm số Flip-Flop hoặc số phép toán không tự động đồng nghĩa giảm công suất trong mọi trường hợp (ví dụ tăng tần số chuyển mạch hoặc tăng tải định tuyến có thể làm công suất động tăng lên).

| Cấu trúc Verilog RTL | Phần cứng suy diễn | Ảnh hưởng tới PPA |
| :--- | :--- | :--- |
| `a << k` hoặc `a >> k` ($k$ là hằng số) | Nối lại dây dẫn và chọn bit (*Hardwired*) | Thường không cần bộ dịch tổng quát; vẫn chịu ảnh hưởng độ rộng và đi dây |
| `a * b` (hai biến $W$-bit) | Mảng cộng Array Multiplier / Khối DSP | Tốn nhiều diện tích, đường trễ tổ hợp dài |
| `if - else if - else` | Ngữ nghĩa ưu tiên (thường thành chuỗi MUX) | Trễ tăng theo chiều dài chuỗi (tùy tối ưu công cụ) |
| `case` với các nhánh loại trừ | Thường thành cây MUX song song cân bằng | Trễ đồng đều hơn (kết quả cụ thể tùy công cụ) |

<p align="center"><em>Bảng 9.1: Ánh xạ một số cấu trúc Verilog RTL điển hình sang phần cứng và ảnh hưởng tới PPA.</em></p>

Trong thiết kế vi mạch chuyên nghiệp, diện tích silicon đồng nghĩa với giá thành sản xuất chip. Việc ép nhỏ độ rộng bus dữ liệu về đúng mức tối thiểu cần thiết là thói quen bắt buộc của kỹ sư thiết kế phần cứng ngay từ ngày đầu viết RTL.

> [!TIP]
> **Ô Tự Kiểm Tra 9.1:**
> 1. Tại sao phép nhân với hằng số $8$ (`a * 8` hoặc `a << 3`) lại không tiêu tốn cổng logic nào trên phần cứng silicon?
> 2. Sự khác biệt về cấu trúc phần cứng giữa chuỗi `if - else if` nhiều nhánh và câu lệnh `case` với các nhãn loại trừ nhau là gì?
>
> *Đáp án gợi ý:*
> 1. Vì nhân với $8 = 2^3$ trong hệ nhị phân chỉ là dịch vị trí dây sang trái 3 bit và nối 3 bit thấp xuống `0` (*bit-wiring*), không cần mạch cộng hay bộ nhân (chỉ chịu trễ đi dây vật lý rất nhỏ).
> 2. Chuỗi `if - else if` mang ngữ nghĩa **ưu tiên tuần tự** nên thường ánh xạ thành chuỗi MUX nối tiếp có trễ tăng theo số nhánh, còn `case` với các nhánh loại trừ nhau cho phép công cụ ánh xạ thành cây **MUX song song** cân bằng trễ tốt hơn (cấu trúc cụ thể sau tối ưu hóa tùy thuộc vào công cụ tổng hợp).

---

## 9.2. Nguyên lý Phân tích Định thời Tĩnh (STA Basics) trên Đường dẫn Register-to-Register

> **Mục tiêu:** Giải thích và vận dụng mô hình đường dẫn Register-to-Register, thiết lập và giải thích hai phương trình ràng buộc Setup Time và Hold Time.

Một hệ thống đồng bộ chạy đúng trên mô phỏng RTL (thường không mô hình hóa trễ cell và dây dẫn vật lý; để mô phỏng có trễ thực cần bước *gate-level simulation* kèm *delay annotation* từ tệp SDF) vẫn có thể hỏng hoàn toàn trên silicon nếu vi phạm **Định thời (*Timing*)** — mô phỏng chức năng không thay thế cho phân tích định thời tĩnh. Trong thiết kế vi mạch, công cụ **STA (*Static Timing Analysis*)** kiểm tra toàn bộ các đường truyền tín hiệu từ **Launch Flip-Flop (`FF1`)** đi qua đám mây tổ hợp đến **Capture Flip-Flop (`FF2`)**.

<p align="center"><img src="assets/ch09/fig09_02_sta_setup_hold_timing.png" alt="Sơ đồ đường dẫn Register-to-Register và hai điều kiện Setup Hold" width="780"/></p>
<p align="center"><em>Hình 9.2: Mô hình đường dẫn Register-to-Register và hai phương trình ràng buộc Setup / Hold quyết định tính đúng đắn vật lý của vi mạch.</em></p>

Gọi $T_{\text{clk}}$ là chu kỳ xung nhịp, $T_{cq}$ là trễ từ cạnh xung nhịp ra chân `Q` của `FF1`, $T_{\text{comb}}$ là trễ truyền qua mạch tổ hợp ở giữa, $T_{su}$ và $T_h$ lần lượt là **thời gian thiết lập (*Setup Time*)** và **thời gian giữ (*Hold Time*)** của `FF2`. **Quy ước dấu độ lệch xung nhịp (*Clock Skew*):**

$$
T_{\text{skew}} = t_{\text{clk}}(\text{FF2 thu}) - t_{\text{clk}}(\text{FF1 phát})
$$

Khi $T_{\text{skew}} > 0$ (xung nhịp đến `FF2` trễ hơn `FF1`), điều kiện **Setup** được nới lỏng (có lợi cho $f_{\max}$) nhưng điều kiện **Hold** bị siết chặt hơn (dễ vi phạm Hold). Các công thức dưới đây là **mô hình cơ bản *Register-to-Register*, cùng miền xung nhịp, một chu kỳ** — chưa phải toàn bộ STA công nghiệp (chưa xét *clock uncertainty*, *jitter*, *input delay*, *output delay*, *derating* hay *source/network latency*):

1. **Điều kiện Setup** (*Setup Constraint* — quyết định tốc độ tối đa $f_{\max}$): Dữ liệu mới phóng ra từ `FF1` phải tới ổn định tại chân `D` của `FF2` **trước** cạnh xung nhịp kế tiếp ít nhất một khoảng $T_{su}$:

$$
T_{\text{clk}} \ge T_{cq} + T_{\text{comb}} + T_{su} - T_{\text{skew}}
$$

   Đường dẫn có **Setup Slack nhỏ nhất** trong tập đường dẫn được kiểm tra gọi là **Đường tới hạn (*Critical Path*)** (trong mô hình cơ bản cùng clock ở trên được ước lượng qua tổng $T_{cq} + T_{\text{comb}} + T_{su} - T_{\text{skew}}$ lớn nhất), trực tiếp ấn định $f_{\max} = 1 / T_{\text{clk},\min}$.
2. **Điều kiện Hold** (*Hold Constraint* — kiểm tra cùng cạnh clock bằng giá trị *min-delay*): Dữ liệu cũ phải được giữ ổn định tại `FF2` đến hết $T_h$; dữ liệu mới từ `FF1` không được chạy quá nhanh làm ghi đè lên dữ liệu cũ tại **cùng một cạnh xung nhịp**:

$$
T_{cq,\min} + T_{\text{comb},\min} \ge T_h + T_{\text{skew}}
$$

| Đặc điểm | Setup Violation | Hold Violation |
| :--- | :--- | :--- |
| **Nguyên nhân cơ bản** | Đường dữ liệu quá chậm | Đường dữ liệu quá nhanh |
| **Giá trị delay sử dụng** | *Max delay* | *Min delay* |
| **Giải pháp thường gặp** | Giảm logic/tầng tới hạn, *pipelining*, tối ưu cell | Chèn *delay* trên *data path*, điều chỉnh *clock skew* / CTS |
| **Giảm tần số clock** | Có thể giúp khắc phục | Không trực tiếp khắc phục |

<p align="center"><em>Bảng 9.1b: Đối chiếu nguyên nhân và hướng xử lý Setup Violation với Hold Violation.</em></p>

### Ví dụ tính số STA — Tìm $f_{\max}$ và kiểm tra Hold

Xét một đường dẫn *Register-to-Register* với **bộ thông số giả định để luyện tập** theo đơn vị `ns`:

| Thông số định thời | Ký hiệu | Giá trị |
| :--- | :---: | :---: |
| Trễ clock-to-Q cực đại của `FF1` | $T_{cq}$ | $0{,}6\text{ ns}$ |
| Trễ clock-to-Q cực tiểu của `FF1` | $T_{cq,\min}$ | $0{,}4\text{ ns}$ |
| Tổng trễ tổ hợp cực đại (4 tầng cổng × $1{,}2\text{ ns}$) | $T_{\text{comb}}$ | $4{,}8\text{ ns}$ |
| Tổng trễ tổ hợp cực tiểu (4 tầng cổng × $0{,}2\text{ ns}$) | $T_{\text{comb},\min}$ | $0{,}8\text{ ns}$ |
| Setup Time của `FF2` | $T_{su}$ | $0{,}5\text{ ns}$ |
| Hold Time của `FF2` | $T_h$ | $0{,}3\text{ ns}$ |
| Độ lệch clock giữa `FF2` và `FF1` | $T_{\text{skew}}$ | $0{,}2\text{ ns}$ |

<p align="center"><em>Bảng 9.2: Bộ thông số định thời minh họa cho đường dẫn Register-to-Register trong Ví dụ STA.</em></p>

**Bước 1 — Tính chu kỳ tối thiểu và tần số cực đại** ($f_{\max}$):

$$
T_{\text{clk},\min} = T_{cq} + T_{\text{comb}} + T_{su} - T_{\text{skew}} = 0{,}6 + 4{,}8 + 0{,}5 - 0{,}2 = 5{,}7\text{ ns}
$$

$$
f_{\max} = \frac{1}{T_{\text{clk},\min}} = \frac{1}{5{,}7 \times 10^{-9}\text{ s}} \approx 175{,}4\text{ MHz}
$$

Nếu thiết kế yêu cầu chạy ở $200\text{ MHz}$ (chu kỳ $5\text{ ns}$), đường dẫn này bị **vi phạm Setup** (*Setup Slack* theo công thức rút gọn chưa xét *uncertainty* $= 5{,}0 - 5{,}7 = -0{,}7\text{ ns}$) — cần áp dụng kỹ thuật Pipelining hoặc tối ưu logic để rút ngắn đường tới hạn.

**Bước 2 — Kiểm tra điều kiện Hold:**

$$
T_{cq,\min} + T_{\text{comb},\min} \ge T_h + T_{\text{skew}}
$$

$$
0{,}4 + 0{,}8 = 1{,}2\text{ ns} \quad \ge \quad 0{,}3 + 0{,}2 = 0{,}5\text{ ns} \quad \text{(Thỏa mãn)}
$$

Hold Slack $= 1{,}2 - 0{,}5 = +0{,}7\text{ ns}$. Mạch không bị vi phạm Hold.

**Ví dụ minh họa ca vi phạm Hold (đường dẫn ngắn kết hợp Skew dương lớn):** Giả sử một đường dẫn gần như nối trực tiếp giữa hai thanh ghi có $T_{cq,\min} = 0{,}4\text{ ns}$, $T_{\text{comb},\min} = 0{,}2\text{ ns}$, $T_h = 0{,}3\text{ ns}$ và độ lệch cây xung nhịp lớn $T_{\text{skew}} = +0{,}8\text{ ns}$. Khi đó:

$$
T_{cq,\min} + T_{\text{comb},\min} = 0{,}6\text{ ns} \quad < \quad T_h + T_{\text{skew}} = 1{,}1\text{ ns} \implies \text{Hold Slack} = -0{,}5\text{ ns}\ \text{(Vi phạm!)}
$$

Khắc phục: chèn thêm tế bào đệm trễ (*Delay Buffer*) tối thiểu $0{,}5\text{ ns}$ trên đường dữ liệu hoặc để công cụ *Place & Route* tự động cân bằng lại cây xung nhịp.

Giảm tần số xung nhịp **không trực tiếp khắc phục vi phạm Hold cùng cạnh** trong mô hình này, vì chu kỳ $T_{\text{clk}}$ không xuất hiện trong bất đẳng thức Hold. Tùy vào báo cáo STA và công nghệ đích, lỗi Hold thường được xử lý bằng cách thêm độ trễ trên *data path* (chèn *delay buffer*), điều chỉnh *clock skew* / tái cân bằng cây xung nhịp (*CTS*), hoặc thay đổi cell và cấu trúc logic.

> [!TIP]
> **Ô Tự Kiểm Tra 9.2:**
> 1. Tại sao nói điều kiện Setup Time quyết định tần số xung nhịp tối đa $f_{\max}$ của chip, trong khi điều kiện Hold Time lại độc lập với tần số xung nhịp?
> 2. Nếu một đường dẫn Register-to-Register có $T_{cq,\min} + T_{\text{comb},\min} < T_h + T_{\text{skew}}$, mạch phần cứng sẽ gặp hiện tượng gì tại cạnh xung nhịp?
>
> *Đáp án gợi ý:*
> 1. Bất đẳng thức Setup ($T_{\text{clk}} \ge T_{cq} + T_{\text{comb}} + T_{su} - T_{\text{skew}}$) chứa trực tiếp chu kỳ $T_{\text{clk}}$, ấn định giới hạn $f_{\max} = 1 / T_{\text{clk},\min}$. Bất đẳng thức Hold kiểm tra ngay tại **cùng một cạnh xung nhịp** nên không chứa $T_{\text{clk}}$ và độc lập với tần số.
> 2. Mạch bị **vi phạm Hold (*Hold Violation*)**: dữ liệu mới từ `FF1` chạy quá nhanh đến đè mất dữ liệu cũ tại chân `D` của `FF2` trước khi `FF2` chốt xong, làm sai dữ liệu hoặc đẩy `FF2` vào trạng thái siêu ổn định ở mọi tần số clock.

---

## 9.3. Hai Kỹ thuật Tối ưu RTL Cốt lõi: Pipelining và Resource Sharing

> **Mục tiêu:** Áp dụng kỹ thuật Pipelining cắt đôi đường tới hạn để nâng cao tần số fmax và kỹ thuật Resource Sharing để tiết kiệm diện tích logic.

Khi báo cáo STA cho thấy vi mạch không đạt tần số mục tiêu (vi phạm Setup Slack) hoặc vượt quá ngân sách diện tích, áp dụng hai kỹ thuật tái cấu trúc RTL trong tệp `ex01_rtl_opt_pipe_share.v`:

#### Ví dụ 9.1: Thực nghiệm tối ưu RTL bằng kỹ thuật Pipelining cắt đôi đường tới hạn và Resource Sharing chia sẻ tài nguyên

<p align="center"><img src="assets/ch09/fig09_03_pipelining_and_sharing.png" alt="Minh họa kỹ thuật Pipelining cắt đôi Critical Path và Resource Sharing" width="780"/></p>
<p align="center"><em>Hình 9.3: Kỹ thuật Pipelining chèn thanh ghi cắt đôi Critical Path (trên, các thông số trễ và tần số là giả định minh họa chưa tính overhead của FF) và nguyên lý Resource Sharing thể hiện ý định chia sẻ một khối tính toán qua MUX (dưới — cần xác nhận qua báo cáo tổng hợp).</em></p>

| Kỹ thuật tối ưu | Lợi ích chính | Đánh đổi (Trade-off) |
| :--- | :--- | :--- |
| **Pipeline** | Giảm độ sâu logic mỗi tầng, có thể tăng $f_{\max}$ | Tăng số thanh ghi (diện tích) và tăng độ trễ (*latency*) |
| **Resource Sharing** | Giảm tài nguyên khối tính toán lớn (bộ nhân, bộ cộng) | Tăng MUX và logic điều khiển ở đầu vào |
| **Giảm bit-width** | Giảm diện tích logic và tiêu thụ năng lượng | Có thể mất độ chính xác hoặc tăng nguy cơ tràn số |
| **Shift thay phép nhân** | Rất hiệu quả khi nhân/chia với lũy thừa của 2 | Không thay thế được phép nhân tổng quát với biến tùy ý |

<p align="center"><em>Bảng 9.2b: Bảng đánh đổi PPA giữa các kỹ thuật tối ưu RTL (lưu ý: mã RTL ngắn hơn không luôn cho kết quả PPA tốt hơn).</em></p>

### 9.3.1. *Pipelining* (Đường ống hóa) — Chọn Vị trí Cắt Đường tới hạn để tăng $f_{\max}$
Ở Mục 7.8 (Chương 7), đã xây dựng bộ khung điều khiển đường ống (`pipe_stage`, `skid_buffer`, `i_flush`). Ở đây, tập trung vào bài toán phân tích định thời: **cắt đường tới hạn ở đâu** để đạt hiệu quả tăng $f_{\max}$ cao nhất.

Xét khối tính **tổng các tích** (*Sum-of-Products*, trong mã mẫu đặt tên là `mac_1stage` / `mac_2stage_pipe` nhưng về mặt kiến trúc đây là bộ tính tổng hai tích không có thanh ghi tích lũy; bộ **MAC** thực thụ có tích lũy bão hòa sẽ được thiết kế ở Bài 9.7) $P = (A \times B) + (C \times D)$:
- **Bản 1 tầng (`mac_1stage`):** Cả 2 phép nhân lẫn phép cộng (tổng độ rộng kết quả không dấu với tham số `W >= 1` là `2W + 1` bit) đều nằm nối tiếp trong cùng 1 chu kỳ (tính từ cạnh lấy mẫu đầu vào đến cạnh cập nhật đầu ra, bản 1 tầng cập nhật ngay sau cạnh $N$), khiến $T_{\text{comb}} = T_{\text{mul}} + T_{\text{add}}$ dài.
- **Bản 2 tầng Pipeline (`mac_2stage_pipe`):** Chèn một hàng thanh ghi trung gian (`r_mul1_s1`, `r_mul2_s1`) ngay sau hai phép nhân, đi kèm tín hiệu điều khiển `r_valid_s1` (khi `i_valid = 0`, các thanh ghi dữ liệu giữ giá trị cũ nhưng `r_valid_s1 = 0` báo dữ liệu đó không phải kết quả mới). Bản 2 tầng cập nhật kết quả sau cạnh $N+1$ (chậm hơn 1 chu kỳ so với bản 1 tầng), đổi lại **độ trễ tổ hợp lớn nhất trong một chu kỳ** giảm xuống $\max(T_{\text{mul}}, T_{\text{add}})$ và **Thông lượng (*Throughput*)** ổn định vẫn giữ nguyên **1 kết quả / chu kỳ**.
  - **Đánh giá chính xác mức tăng tần số cực đại** ($f_{\max}$): Hệ số tăng tốc lý tưởng là $\frac{T_{\text{mul}} + T_{\text{add}}}{\max(T_{\text{mul}}, T_{\text{add}})}$, tuy nhiên mỗi tầng đường ống đều cộng thêm chi phí cố định của thanh ghi ($T_{cq} + T_{su} - T_{\text{skew}}$) nên mức tăng $f_{\max}$ thực tế luôn nhỏ hơn hệ số lý tưởng. Tần số chỉ tiếp cận gấp đôi khi hai tầng cân bằng ($T_{\text{mul}} \approx T_{\text{add}}$); trong thực tế vi mạch, phép nhân rộng thường chậm hơn phép cộng đáng kể ($T_{\text{mul}} \gg T_{\text{add}}$), nên muốn tăng $f_{\max}$ cao hơn nữa kỹ sư phải cắt thêm tầng đường ống ngay bên trong bộ nhân (*pipelined multiplier*).

> [!NOTE]
> Đoạn mã `mac_2stage_pipe` dưới đây là mô hình chạy tự do (*free-running*, chỉ lan truyền bit `valid`) dùng để minh họa vị trí đặt thanh ghi cắt đường tới hạn. Khi đưa vào hệ thống thực có áp ngược phía nhận (*back-pressure*) hoặc cần hủy lệnh (*flush*), tái sử dụng trực tiếp hai khối **`pipe_stage`** và **`skid_buffer`** của **Mục 7.8** (đồng thời có thể bỏ Reset khỏi thanh ghi dữ liệu `r_mul1_s1`, `r_mul2_s1`, `o_acc`, chỉ Reset bit `valid` theo kỷ luật Mục 7.8.2):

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
assign o_sum = {1'b0, w_op1} + {1'b0, w_op2}; // The hien y dinh RTL chia se 1 bo cong
```

Cấu trúc trên thể hiện ý định RTL chia sẻ một bộ cộng; cần kiểm tra báo cáo tổng hợp (*synthesis/utilization report*) để xác nhận công cụ đã ánh xạ đúng theo ý định này (Testbench chỉ đối chiếu tương đương chức năng, không chứng minh số bộ cộng thực tế). Trong thực tế tổng hợp **FPGA**, khi chia sẻ bộ cộng độ rộng nhỏ, hai bộ MUX chọn toán hạng phía trước có thể tiêu tốn số LUT tương đương (hoặc nhiều hơn) hai bộ cộng rời và cộng thêm trễ MUX vào đường tới hạn. **Resource Sharing** phát huy hiệu quả rõ rệt nhất với các khối tốn kém như **Bộ nhân (`*`) / khối DSP**, bộ chia hoặc khối dấu phẩy động.

> [!TIP]
> **Ô Tự Kiểm Tra 9.3:**
> 1. Kỹ thuật Pipelining đánh đổi thông số gì (Latency hay Throughput) để đổi lấy việc nâng cao tần số $f_{\max}$?
> 2. Trong kỹ thuật Resource Sharing, bộ dồn kênh MUX được chuyển từ vị trí nào sang vị trí nào quanh khối tính toán số học?
>
> *Đáp án gợi ý:*
> 1. Đánh đổi **Độ trễ (*Latency*, tính bằng số chu kỳ)** tăng thêm và chi phí thanh ghi Flip-Flop, trong khi vẫn giữ nguyên **Thông lượng (*Throughput*)** ở mức 1 kết quả/chu kỳ sau khi nạp đầy đường ống.
> 2. Chuyển bộ dồn kênh **MUX từ phía sau** (chọn giữa nhiều kết quả tính song song) lên **phía trước** (chọn toán hạng đầu vào để dùng chung một khối tính toán duy nhất — hiệu quả rõ nhất cho bộ nhân / DSP).

---

## 9.4. Bộ Quy tắc Thiết kế Vi mạch Chuyên nghiệp (IC Design Coding Guidelines)

> **Mục tiêu:** Nhận diện và loại trừ các thực hành xấu gây hỏng mạch: Gated Clock thủ công, Clock logic từ mạch tổ hợp và lỗi ép kiểu có dấu không đồng nhất.

Để giảm các lỗi thiết kế phổ biến và hỗ trợ tốt quá trình tổng hợp cũng như kiểm tra định thời trên **ASIC/FPGA**, cần tuân thủ bốn quy tắc kỷ luật sau (tệp `ex02_ic_guidelines_and_cdc.v`):

#### Ví dụ 9.2: Áp dụng quy tắc thiết kế vi mạch, xử lý dữ liệu có dấu và bộ đồng bộ 2 Flip-Flop cho tín hiệu CDC

<p align="center"><img src="assets/ch09/fig09_04_gated_clock_vs_cdc_2ff.png" alt="So sánh Gated Clock bị cấm với Clock Enable và cấu trúc bộ đồng bộ 2-FF CDC" width="780"/></p>
<p align="center"><em>Hình 9.4: Nghiêm cấm tự cắt Gated Clock (trên) và nguyên lý Bộ đồng bộ 2 Flip-Flop (2-FF Synchronizer) cho tín hiệu điều khiển 1-bit đa miền xung nhịp (dưới).</em></p>

1. **Không nên tự tạo Gated Clock bằng cổng logic (`assign gclk = i_clk & i_en;`):** Nếu tín hiệu cho phép `i_en` thay đổi khi `i_clk = 1`, ngõ ra `gclk` có thể xuất hiện xung nhiễu hẹp (*Glitch*) kích lật nhầm Flip-Flop; đồng thời cổng `&` chèn thêm trễ lên đường xung nhịp gây lệch pha (*Clock Skew*). Giải pháp chuẩn là giữ sạch `posedge i_clk` và đưa điều kiện vào **Clock Enable** (`if (i_en) o_q <= i_d;`) — trong thiết kế **ASIC**, tùy thuộc vào công cụ, tùy chọn tổng hợp, thư viện cell và ràng buộc thiết kế, công cụ có thể chuyển sang tế bào **ICG (*Integrated Clock Gating*)** được thiết kế để tránh glitch khi *enable* thay đổi ngoài cửa sổ cho phép.
2. **Không dùng logic tổ hợp tùy tiện làm Clock hay chân Reset bất đồng bộ:** Mạch tổ hợp có thể phát sinh gai nhiễu thoáng qua (*Hazards*). Trong thiết kế đồng bộ cơ bản, nên ưu tiên dùng xung cho phép **`o_tick` 1 chu kỳ** theo xung nhịp gốc thay vì chia xung bằng logic tổ hợp (một clock chia tần chỉ nên dùng như *generated clock* khi được thiết kế, khai báo ràng buộc và phân tích STA đúng cách). Tương tự, Reset bất đồng bộ cần nguồn tín hiệu sạch (không đi qua logic tổ hợp gây glitch) và khi giải phóng Reset cần được đồng bộ hóa theo từng miền clock.
3. **Kiểm soát chặt kiểu có dấu (`signed`) và độ rộng trong Datapath:** Trong **Verilog-2001/2005**, tính chất có dấu và kích thước của biểu thức phụ thuộc vào toán tử, ngữ cảnh và độ rộng từng toán hạng; chẳng hạn khi trộn toán hạng không dấu vào phép nhân/cộng có dấu hoặc khi dùng phép ghép bit `{...}` (vốn luôn trả về kết quả `unsigned`), biểu thức có thể bị tính theo kiểu không dấu. Trong `signed_datapath_clean`, hai toán hạng `signed` 8-bit nhân nhau tạo tích `signed` 16-bit (`w_mult`), sau đó `i_c_unsigned` được ép sang `signed` 9-bit (`$signed({1'b0, i_c_unsigned})`) và cả hai được mở rộng dấu lên 17-bit bằng `$signed(...)` trước khi cộng.
4. **Nguyên tắc một nguồn điều khiển tuần tự cho mỗi thanh ghi:** Một thanh ghi chỉ nên được cập nhật bởi một khối `always` thuộc một miền clock duy nhất, đồng thời vẫn cần kiểm tra để không có `assign` liên tục hay khối thủ tục khác cùng lái vào tín hiệu đó.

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

Trong Verilog, quy tắc ép kiểu ngầm định của chuẩn IEEE 1364 quy định: nếu trong một biểu thức có cả toán hạng `signed` và `unsigned`, toán hạng `signed` sẽ bị tự động ép thành `unsigned`. Đây là một trong những nguyên nhân phổ biến nhất gây sai lệch kết quả trong các thuật toán xử lý tín hiệu số (DSP).

> [!TIP]
> **Ô Tự Kiểm Tra 9.4:**
> 1. Tại sao việc tự ý dùng cổng AND để ngắt xung nhịp (`assign gclk = clk & en;`) lại không được khuyến nghị trong thiết kế RTL chuẩn?
> 2. Điều gì xảy ra với dấu của biểu thức `a * b` nếu biến `a` là `signed` còn biến `b` là `unsigned`?
>
> *Đáp án gợi ý:*
> 1. Khi `en` chuyển trạng thái lúc `clk = 1`, ngõ ra `gclk` sinh ra xung nhiễu hẹp (*glitch*) kích lật nhầm Flip-Flop; đồng thời cổng AND thêm trễ cục bộ làm lệch pha (*Clock Skew*), dễ gây vi phạm Hold. Cần dùng Clock Enable đồng bộ (hoặc tế bào ICG chuyên dụng trên ASIC).
> 2. Theo quy tắc lan truyền dấu của IEEE 1364, chỉ cần một toán hạng là `unsigned` thì toàn bộ biểu thức `a * b` bị ép thành **không dấu (`unsigned`)**, làm hỏng kết quả khi `a` là số âm (phải ép tường minh `$signed({1'b0, b})`).

---

## 9.5. Nhập môn Đa miền Xung nhịp (Clock Domain Crossing — CDC) *(Nâng cao — Đọc thêm)*

> **Phân bổ thời lượng Chương 9 (4 giờ lên lớp):** Mục 9.1 (0,5h), 9.2 (1,0h), 9.3 (0,75h), 9.4 (0,75h), 9.6 (0,5h) là phần cốt lõi; các mục **9.5 (CDC)**, **9.7 (Capstone CDC)** và **9.8 (Async FIFO)** (0,5h tổng quan + tự học nâng cao) mang tính chuyên sâu mở rộng.

> **Mục tiêu:** Giải thích hiện tượng Metastability giữa hai miền clock bất đồng bộ, thiết kế mạch 2-FF Synchronizer và giao thức Toggle CDC Handshake.

Các hệ thống SoC thực tế thường vận hành đồng thời nhiều miền xung nhịp độc lập nhau — ví dụ miền giao tiếp ngoại vi chậm `i_clk_host` ($37\text{ MHz}$) và miền lõi tính toán nhanh `i_clk_sys` ($100\text{ MHz}$). Khi một tín hiệu được lấy mẫu bởi Flip-Flop thuộc miền clock khác (kể cả khi hai tần số có tỷ số nguyên nhưng quan hệ pha bất kỳ), cạnh thay đổi của tín hiệu có thể xuất hiện gần cạnh lấy mẫu và vi phạm cửa sổ Setup hoặc Hold. Khi đó, Flip-Flop có thể rơi vào trạng thái **Siêu ổn định (*Metastability*)**: ngõ ra chưa phân giải ngay về mức logic ổn định trong một khoảng thời gian. Vì thời gian phân giải mang tính xác suất, thiết kế CDC nhằm **giảm xác suất** trạng thái này lan tới các mạch phía sau thay vì giả định có thể loại bỏ hoàn toàn metastability.

### Giải pháp *2-FF CDC Synchronizer* & *Toggle Handshake*

1. **Với tín hiệu điều khiển đơn bit thay đổi chậm (`sync_2ff_cdc`):** Đưa tín hiệu qua nối tiếp **2 Flip-Flop** chạy bằng `i_clk_dst` (lưu ý: ngõ ra tầng thứ nhất `r_meta_q1` **không được nối tới logic chức năng khác**, chỉ tầng thứ hai `o_sync_sig` mới được dùng làm tín hiệu đã đồng bộ). Bộ đồng bộ 2-FF phù hợp với tín hiệu điều khiển đơn bit ổn định đủ lâu; không dùng trực tiếp cho xung hẹp, tín hiệu đổi trạng thái quá nhanh hoặc bus dữ liệu đa bit:
   - **Điều kiện độ rộng xung & Toggle CDC (`pulse_cdc_toggle`):** Đối với tín hiệu mức đi qua bộ đồng bộ 2 Flip-Flop, **độ rộng xung phải được xác định theo quan hệ giữa chu kỳ hai miền Clock và yêu cầu lấy mẫu** — không nên sử dụng một ngưỡng độ rộng cố định (như 1,5–2 chu kỳ) làm quy tắc bảo đảm trong mọi trường hợp. Với sự kiện ngắn, nên cân nhắc các cơ chế **Toggle Synchronizer** hoặc **Handshake**, với điều kiện **khoảng cách giữa hai xung nguồn liên tiếp phải đủ lớn** để miền đích kịp quan sát từng lần toggle và **Reset hai miền phải được phối hợp** để tránh sự kiện giả sau thoát Reset.
   - **Thuộc tính hướng dẫn công cụ trên FPGA (tách riêng theo vendor):** Cần tách riêng cú pháp cho từng công cụ (**Vivado** vs **Quartus**) thay vì gộp chung một đoạn mã, đồng thời **kiểm tra báo cáo CDC** để xác nhận công cụ nhận diện đúng cả 2 Flip-Flop (`r_meta_q1` và `o_sync_sig`):

```verilog
// --- Vi du 1: Danh cho AMD/Xilinx Vivado ---
module sync_2ff_vivado (
    input  wire i_clk_dst,
    input  wire i_rst_dst_n,
    input  wire i_async_sig,
    (* ASYNC_REG = "TRUE" *) output reg o_sync_sig
);
    (* ASYNC_REG = "TRUE" *) reg r_meta_q1;

    always @(posedge i_clk_dst or negedge i_rst_dst_n) begin
        if (!i_rst_dst_n) begin
            r_meta_q1  <= 1'b0;
            o_sync_sig <= 1'b0;
        end else begin
            r_meta_q1  <= i_async_sig;
            o_sync_sig <= r_meta_q1;
        end
    end
endmodule

// --- Vi du 2: Danh cho Intel/Altera Quartus ---
module sync_2ff_quartus (
    input  wire i_clk_dst,
    input  wire i_rst_dst_n,
    input  wire i_async_sig,
    (* altera_attribute = "-name SYNCHRONIZER_IDENTIFICATION FORCED_IF_ASYNCHRONOUS" *)
    output reg  o_sync_sig
);
    (* altera_attribute = "-name SYNCHRONIZER_IDENTIFICATION FORCED_IF_ASYNCHRONOUS" *)
    reg r_meta_q1;

    always @(posedge i_clk_dst or negedge i_rst_dst_n) begin
        if (!i_rst_dst_n) begin
            r_meta_q1  <= 1'b0;
            o_sync_sig <= 1'b0;
        end else begin
            r_meta_q1  <= i_async_sig;
            o_sync_sig <= r_meta_q1;
        end
    end
endmodule
```

2. **Với bus dữ liệu đa bit (`mcu_cdc_pipe_top`):**
   - **Cảnh báo quan trọng:** Không đặt `sync_2ff_cdc` song song lên từng bit của bus dữ liệu đa bit thông thường, vì sự lệch trễ vật lý giữa các đường dây (*Bit Skew*) có thể làm một số bit đến ở chu kỳ $N$ trong khi các bit còn lại nhảy sang chu kỳ $N+1$, tạo ra giá trị sai lệch *(ngoại lệ có kiểm soát: bus con trỏ mã hóa **Gray Code** chỉ thay đổi đúng 1 bit mỗi bước hoặc thanh ghi cấu hình gần tĩnh)*.
   - Để truyền gói dữ liệu đa bit giữa hai miền clock bất đồng bộ, sử dụng cơ chế **Bắt tay Đảo cờ (*Toggle CDC Handshake* / *Bundled-data Handshake*)**: miền phát giữ ổn định bus dữ liệu trong suốt giao dịch cho đến khi nhận lại tín hiệu xác nhận (*Acknowledge*) từ miền thu, còn các tín hiệu điều khiển `req`/`ack` đi qua bộ đồng bộ 2-FF để xác định thời điểm miền đích lấy mẫu. Cách làm này tránh đồng bộ độc lập từng bit, nhưng trong triển khai vật lý vẫn cần bảo đảm thời gian ổn định của bus trước khi lấy mẫu, ràng buộc *bus skew* phù hợp và phối hợp Reset cả hai miền. Về bản chất vật lý, metastability trên tín hiệu điều khiển không bị loại bỏ hoàn toàn mà được giảm xác suất lan truyền theo hàm mũ nhằm nâng cao **MTBF** (phụ thuộc tần số, tần suất chuyển trạng thái và công nghệ bán dẫn).

> [!TIP]
> **Ô Tự Kiểm Tra 9.5:**
> 1. Tại sao không nên đặt các mạch đồng bộ 2-FF song song trực tiếp lên từng bit của một bus dữ liệu đa bit?
> 2. Thuộc tính `(* ASYNC_REG = "TRUE" *)` (Vivado) hoặc `altera_attribute` (Quartus) trong FPGA có tác dụng gì đối với vị trí vật lý của hai Flip-Flop trong mạch đồng bộ?
>
> *Đáp án gợi ý:*
> 1. Do sai lệch trễ dây vật lý (*Bit Skew*) giữa các bit trên bus, tại cùng một cạnh clock đích một số bit có thể lấy mẫu giá trị mới trong khi các bit khác vẫn giữ giá trị cũ, tạo ra tổ hợp giá trị sai lệch (ngoại lệ có kiểm soát là bus mã hóa **Gray Code** chỉ đổi 1 bit mỗi lần chuyển).
> 2. Ngăn công cụ tổng hợp gộp hai Flip-Flop thành thanh ghi dịch LUT và yêu cầu bộ đặt tuyến (*Place & Route*) đặt hai Flip-Flop sát nhau nhất có thể để tối thiểu hóa trễ dây giữa chúng, tăng thời gian phân giải Metastability và nâng cao MTBF.

---

## 9.6. Cầu nối Chuyển tiếp từ Verilog-2001 sang SystemVerilog RTL (IEEE 1800)

> **Mục tiêu:** Giải thích và vận dụng bảng ánh xạ cú pháp từ Verilog-2001 sang SystemVerilog RTL, hiểu rõ vai trò của logic, always_comb, always_ff và enum.

Toàn bộ giáo trình tuân thủ chuẩn **Verilog-2001/2005 (IEEE 1364-2001/2005, có hỗ trợ hàm hệ thống `$clog2`)** để tương thích rộng rãi với các công cụ EDA. Khi chuyển sang học phần **Thiết kế Vi mạch SoC** và **Kiểm chứng Hiện đại (*SystemVerilog / UVM*)**, chuẩn **SystemVerilog (IEEE 1800)** kế thừa phần lớn cú pháp Verilog và bổ sung các cấu trúc mới (khả năng tương thích cụ thể cần xét theo chế độ biên dịch và công cụ):

<p align="center"><img src="assets/ch09/fig09_05_sv_bridge_and_mcu_capstone.png" alt="Bảng chuyển đổi từ Verilog-2001 sang SystemVerilog và kiến trúc Capstone mcu_cdc_pipe_top" width="780"/></p>
<p align="center"><em>Hình 9.5: Lộ trình nâng cấp cú pháp từ Verilog-2001 sang SystemVerilog (trái) và sơ đồ hệ thống Capstone đa miền xung nhịp (phải).</em></p>

| Hạng mục thiết kế | Chuẩn Verilog-2001 (Giáo trình này) | Chuẩn SystemVerilog (IEEE 1800) | Lợi ích kỹ thuật bổ sung |
| :--- | :--- | :--- | :--- |
| **Kiểu tín hiệu** | `wire` (nối dây) / `reg` (trong `always`) | `logic` (cho biến/tín hiệu đơn nguồn lái) | Hỗ trợ mô hình một nguồn điều khiển procedural (nhiều công cụ phát hiện xung đột driver, nhưng không bảo đảm mọi ngữ cảnh); vẫn dùng `wire`/net cho bus đa nguồn lái (`inout`) |
| **Khối mạch tổ hợp** | `always @(*)` | `always_comb` | Thể hiện ý định mạch tổ hợp và mở rộng độ nhạy qua hàm con; người viết vẫn phải gán đủ mọi nhánh để tránh Latch |
| **Khối mạch tuần tự** | `always @(posedge clk ...)` | `always_ff @(posedge clk ...)` | Thể hiện ý định mô tả mạch tuần tự và áp đặt ràng buộc nguồn điều khiển; kết quả tổng hợp vẫn phụ thuộc nội dung khối và công cụ |
| **Trạng thái FSM** | `localparam [1:0] S0 = 2'b00;` | `typedef enum logic [1:0] {S0, S1} state_t;` | Có thể hiển thị tên trạng thái trên Waveform (nếu simulator hỗ trợ) và kiểm tra kiểu chặt chẽ hơn |
| **Giao tiếp bus đa chân**| Khai báo rời từng dây cổng | `interface / modport` | Đóng gói tín hiệu và hướng truy cập; giao thức truyền, timing, handshake và kiểm chứng vẫn phải thiết kế riêng |

<p align="center"><em>Bảng 9.3: Bảng ánh xạ cú pháp chuyển tiếp từ Verilog-2001/2005 sang SystemVerilog RTL (IEEE 1800).</em></p>

Ví dụ đối chiếu một mô-đun FSM viết bằng cú pháp SystemVerilog (cần lưu thành tệp `.sv` riêng và bật cờ `-sv` khi biên dịch; lưu ý đoạn mã đã có nhánh `default` nên không minh họa cảnh báo thiếu nhánh của `unique case`, và `unique case` cũng không cam kết mạch luôn thành MUX song song tối ưu):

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

Từ khóa `always_comb` trong SystemVerilog vượt trội hơn `always @(*)` của Verilog-2001 ở hai điểm: (1) tự động kích hoạt một lần tại thời điểm $t = 0$ để khởi tạo biến tổ hợp; (2) tự động theo dõi danh sách độ nhạy xuyên qua cả các hàm con (`function`) được gọi bên trong khối.

> [!TIP]
> **Ô Tự Kiểm Tra 9.6:**
> 1. Từ khóa `logic` trong SystemVerilog thay thế cho hai từ khóa nào trong Verilog-2001/2005, và có ngoại lệ nào cần lưu ý?
> 2. Sự khác biệt giữa `always_comb` và `always @(*)` khi có chứa hàm con bên trong là gì?
>
> *Đáp án gợi ý:*
> 1. `logic` thay thế cho `reg` và cho `wire` có **một nguồn lái duy nhất** (nhờ đó bắt lỗi *Multi-driver* ngay lúc biên dịch); **ngoại lệ:** `logic` không thay thế `wire`/`tri` trên bus hai chiều đa nguồn lái (`inout`).
> 2. `always_comb` tự động mở rộng danh sách độ nhạy xuyên vào mọi tín hiệu được đọc bên trong hàm con (`function`) và tự kích hoạt một lần tại $t = 0$, trong khi `always @(*)` của Verilog-2001 bỏ sót tín hiệu chỉ được đọc gián tiếp bên trong `function`.

---

## 9.7. Ví dụ Thiết kế Tổng hợp: Hệ thống MCU Đa miền Xung nhịp CDC kết hợp Pipeline và Quét 3 LED 7 đoạn

> **Mục tiêu:** Tích hợp toàn diện hệ thống Capstone kết nối đa miền xung nhịp CDC (37 MHz và 100 MHz), tầng Pipeline và bộ quét hiển thị LED từ các chương trước.

Tệp `ex03_mcu_pipeline_and_cdc_top.v` hiện thực hóa kiến trúc Capstone đỉnh cao:

#### Ví dụ 9.3: Thiết kế hệ thống Capstone MCU ALU Đa miền Xung nhịp kết hợp Bắt tay Toggle CDC và Quét 3 LED 7 đoạn

1. **Miền giao tiếp Host chậm (`i_clk_host = 37 MHz`):** Tiếp nhận gói lệnh điều khiển 12-bit `{bcd_mode, op[2:0], a[3:0], b[3:0]}` và nút nhấn `i_host_btn`. Tín hiệu yêu cầu được chuyển đổi thành cờ đảo `r_req_toggle` và giữ cố định dữ liệu trên thanh ghi `r_host_cmd_hold`.
2. **Cơ chế Toggle CDC Handshake 2 chiều:**
   - Cờ `r_req_toggle` từ miền Host đi qua bộ đồng bộ `sync_2ff_cdc` sang miền hệ thống `i_clk_sys = 100 MHz`.
   - Miền hệ thống phát hiện cạnh chuyển mức, chốt bus 12-bit vào `r_sys_cmd` (trong điều kiện bus đã ổn định trước khi `req` đến miền đích và đáp ứng ràng buộc timing/reset hai miền), kích hoạt tính toán, đồng thời đảo `r_ack_toggle` ngay khi đã **nhận/lưu gói lệnh** (không có nghĩa là MCU ALU đã thực thi xong). Cờ `r_ack_toggle` đi qua `sync_2ff_cdc` quay về miền Host để hạ `o_host_busy = 0` (vì vậy `o_host_busy` phản ánh giao dịch CDC, không nhất thiết phản ánh toàn bộ thời gian xử lý của MCU).
3. **Miền lõi xử lý hệ thống nhanh (`i_clk_sys = 100 MHz`):** Tích hợp tầng thanh ghi ngõ ra đồng bộ ngăn biến động ALU truyền thẳng (kèm định hướng thay thế bằng đường ống 3 tầng `valid`/`ready` + `skid_buffer` ở Mục 7.8), lõi MCU ALU 8 phép toán và bộ quét 3 LED 7 đoạn (`o_seg_scan[6:0]`, `o_digit_sel[2:0]`) kế thừa từ Chương 5 và 6.

Trong Testbench `tb_ex03_mcu_pipeline_and_cdc_top.v`, hai xung nhịp có chu kỳ `27 ns` và `10 ns` chạy song song trên 4 lệnh minh họa (sau `ack`, Testbench chờ 3 chu kỳ `i_clk_sys` theo timing đặc thù của `mcu_alu_seq_scan_top` để đọc `o_res_reg` và `o_div_zero_reg`; các cờ khác và mã quét LED chưa được kiểm tra đầy đủ trong kịch bản cơ bản này).

#### Đánh giá Định lượng Thông lượng CDC và Hướng Mở rộng Pipeline (`pipe_stage`)
Khi lựa chọn cơ chế CDC cho hệ thống SoC, cần đối chiếu trực tiếp yêu cầu về thông lượng (*Throughput*) và băng thông lệnh:

| Tiêu chí so sánh | Toggle CDC Handshake (`ex03_mcu_pipeline_and_cdc_top.v`) | Asynchronous FIFO (Mục 9.8) |
| :--- | :--- | :--- |
| **Thông lượng tối đa** | $\approx 1$ gói lệnh sau mỗi $4\text{–}6$ chu kỳ clock chậm (chờ khép vòng `req → 2-FF → ack → 2-FF`) | Lên tới **1 từ dữ liệu / chu kỳ** (khi FIFO chưa đầy) |
| **Tài nguyên phần cứng** | Rất gọn (1 thanh ghi giữ lệnh + 2 bộ `sync_2ff_cdc`) | Lớn hơn (RAM 2 cổng + 2 bộ mã hóa Gray + 2 bộ `sync_2ff_cdc` nhiều bit) |
| **Phạm vi ứng dụng** | Lệnh cấu hình rời rạc, nút nhấn, thanh ghi điều khiển (CSR) | Luồng dữ liệu liên tục tốc độ cao (Video, UART/SPI burst, DMA) |

<p align="center"><em>Bảng 9.4: So sánh định lượng giữa Toggle CDC Handshake và Asynchronous FIFO theo thông lượng và tài nguyên.</em></p>

> **Gợi ý mở rộng kiến trúc (Kết nối Mục 7.8):** Bản `ex03_mcu_pipeline_and_cdc_top.v` giữ nguyên khối lõi đã kiểm chứng sạch trên ModelSim để tập trung vào biên giới CDC. Khi nâng cấp thành hệ thống xử lý luồng lệnh tốc độ cao, chỉ cần thay tầng thanh ghi ngõ ra đơn bằng chuỗi 3 khối **`pipe_stage`** (hoặc **`skid_buffer`** có bắt tay `valid`/`ready` ở **Mục 7.8**) chèn lần lượt giữa ba phân đoạn: **CDC Receiver → MCU ALU → Double Dabble BCD → Bộ quét LED 7 đoạn**.

Kiến trúc Capstone này phản ánh đúng cấu trúc thực tế của một chip vi điều khiển SoC hiện đại: khối CPU/ALU trung tâm chạy ở tần số cao hàng trăm MHz, trong khi khối giao tiếp ngoại vi (SPI, I2C, UART) chạy ở tần số thấp hàng chục MHz. Giao thức Toggle Handshake giúp hai miền clock độc lập trao đổi thông tin tin cậy mà không đòi hỏi cây clock toàn cục phải đồng pha.

> [!TIP]
> **Ô Tự Kiểm Tra 9.7:**
> 1. Trong hệ thống Capstone trên, dữ liệu bus 12-bit được bảo đảm an toàn như thế nào trong thời gian cờ `o_host_busy` đang bật mức 1?
> 2. Tần số của miền xung nhịp Host và miền xung nhịp Lõi hệ thống lần lượt là bao nhiêu MHz?
>
> *Đáp án gợi ý:*
> 1. Khi `o_host_busy = 1`, miền Host khóa cứng thanh ghi `r_host_cmd_hold[11:0]` không cho phép ghi đè lệnh mới cho đến khi nhận lại tín hiệu xác nhận `ack` qua `sync_2ff_cdc`, nên tại thời điểm miền Lõi lấy mẫu thì cả 12 bit đều đã ổn định tĩnh trên đường truyền.
> 2. Miền Host chạy ở khoảng $37\text{ MHz}$ (chu kỳ $27\text{ ns}$) và miền Lõi hệ thống chạy ở $100\text{ MHz}$ (chu kỳ $10\text{ ns}$).

---

## 9.8. Đọc Thêm: Bộ đệm FIFO Bất đồng bộ (Asynchronous FIFO) và Mã hóa Gray Code

> [!NOTE]
> Phần đọc thêm này dành cho người học muốn tìm hiểu hướng mở rộng tự nhiên từ **Synchronous FIFO (Chương 7)** và **Toggle CDC Handshake (Mục 9.5)** sang bài toán truyền luồng dữ liệu tốc độ cao qua hai miền xung nhịp bất đồng bộ trong thiết kế SoC thực tế.

Bộ đệm FIFO đồng bộ `sync_fifo` ở Chương 7 dùng 1 xung nhịp duy nhất cho cả cổng ghi lẫn cổng đọc. Khi hai khối chạy ở hai tần số khác nhau và dữ liệu truyền liên tục không thể dừng chờ bắt tay từng gói, cần đến **Asynchronous FIFO** (*FIFO Bất đồng bộ*):
- Cổng ghi chạy theo `i_clk_wr` riêng.
- Cổng đọc chạy theo `i_clk_rd` riêng.
- Hai con trỏ ghi `wr_ptr` và đọc `rd_ptr` được **mã hóa bằng Gray Code** trước khi truyền qua mạch đồng bộ `sync_2ff_cdc` sang miền xung nhịp đối diện.

Nhờ tính chất chỉ có đúng 1 bit thay đổi giữa hai giá trị kế tiếp của mã Gray (với điều kiện con trỏ chỉ tăng từng đơn vị một và mỗi bit Gray đi qua bộ đồng bộ 2-FF riêng), ngay cả khi gặp lệch pha trên đường truyền (*Bit Skew*), giá trị con trỏ giải mã ở miền nhận chỉ có thể là giá trị cũ hoặc giá trị mới kế tiếp; do đó cờ `o_full` / `o_empty` chỉ mang tính **bảo thủ** (có thể báo đầy/rỗng sớm hơn 1–2 chu kỳ) chứ không gây ghi tràn hay đọc thiếu dữ liệu *(tham khảo chi tiết kiến trúc tại C. E. Cummings, "Simulation and Synthesis Techniques for Asynchronous FIFO Design", SNUG 2002)*.

---

## 9.9. Kiểm chứng trọn bộ Chương 9 trên ModelSim

Mở **ModelSim** → `File → Change Directory` trỏ vào `01 - Projects/chinh-sua-giao-trinh-verilog/src/ch09` và chạy `run_all_ch09.do`:

```tcl
do run_all_ch09.do
```

Nhật ký kiểm chứng đi kèm gói tài liệu (chạy trên ModelSim Intel FPGA Edition 2020.1 với `vlog -vlog01compat -lint`) ghi nhận kết quả biên dịch và chạy 3 Testbench như sau *(lưu ý: `vlog -lint` chỉ kiểm tra cú pháp/cảnh báo cấu trúc, `PASS` mô phỏng xác nhận chức năng trên các vector đã thử — không thay thế báo cáo tổng hợp PPA/STA hay phân tích MTBF)*:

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


### Tóm tắt Chương 9 & Nguyên tắc Cốt lõi

- **Kiểm soát PPA từ RTL:** Khai báo đúng độ rộng bus cần dùng; phép dịch hằng số $2^k$ chỉ là nối lại dây dẫn (0 cổng logic), còn nhân/chia tổng quát tốn nhiều diện tích và đường trễ.
- **Định thời STA (Setup & Hold):** Setup giới hạn tần số cực đại $f_{\max}$ (có thể cải thiện bằng Pipelining); Hold độc lập hoàn toàn với chu kỳ $T_{\text{clk}}$ nên không sửa được bằng cách giảm tần số.
- **Pipelining & Resource Sharing:** Pipelining đổi Latency + FF để nâng $f_{\max}$ (cần tính cả chi phí $T_{cq} + T_{su}$ mỗi tầng); Resource Sharing hiệu quả nhất cho khối đắt tài nguyên như bộ nhân / DSP.
- **Kỷ luật Clock & Signed Datapath:** Không tạo Gated Clock bằng cổng logic rời hay xung nhịp từ mạch tổ hợp; luôn bọc `$signed(...)` khi mở rộng dấu qua phép ghép `{...}` hoặc trộn toán hạng `unsigned`.
- **An toàn Đa miền Xung nhịp (CDC):** Tín hiệu 1-bit biến đổi chậm đi qua bộ đồng bộ 2-FF (gắn thuộc tính bảo vệ trên cả 2 FF); bus đa bit dùng Toggle Handshake (lệnh rời rạc) hoặc Asynchronous FIFO mã Gray (luồng tốc độ cao).
- **Lộ trình sang SystemVerilog (IEEE 1800):** Chuyển tiếp tự nhiên sang `logic` (cho tín hiệu đơn nguồn lái), `always_comb`, `always_ff`, `typedef enum`, `unique case` và `interface`.

### Tổng hợp Kế thừa IP Chương 9 (Đích Capstone Toàn Giáo trình)

| Hạng mục | Tệp / Module cốt lõi | Vai trò trong chuỗi kế thừa toàn giáo trình |
| :--- | :--- | :--- |
| **Kế thừa từ chương trước** | `ex03_four_loops_and_bcd.v` & `ex04_behav_compare_and_mcu_alu_bcd.v` (Chương 5), `ex03_reset_shift_counter_edge.v` & `ex04_seq_mcu_alu_mux7seg.v` (Chương 6), `pipe_stage` (Chương 7), khung Testbench (Chương 8) | Hợp nhất toàn bộ chuỗi IP MCU ALU, Double Dabble BCD, bộ quét 3 LED 7 đoạn và khung kiểm chứng tự động vào miền lõi 100 MHz |
| **Xây dựng tại Chương 9** | `ex01_rtl_opt_pipe_share.v` (`mac_2stage_pipe`, `alu_shared_1add`), `ex02_ic_guidelines_and_cdc.v` (`signed_datapath_clean`, `sync_2ff_cdc`, `pulse_cdc_toggle`), `ex03_mcu_pipeline_and_cdc_top.v` | Hoàn thiện hệ thống **Capstone MCU Đa miền Xung nhịp (37 MHz ↔ 100 MHz)** an toàn CDC, tối ưu STA/PPA và cầu nối sang SystemVerilog RTL |
| **Tái sử dụng ở giai đoạn sau** | `sync_2ff_cdc`, `pulse_cdc_toggle`, `mcu_cdc_pipe_top`, `sv_bridge_demo` | Làm nền tảng triển khai thực tế trên bo mạch FPGA và các học phần **Thiết kế SoC / Kiểm chứng UVM** |

<p align="center"><em>Bảng 9.5: Bảng kế thừa IP Chương 9.</em></p>
---

## 9.10. Bài tập và Thực hành Kiểm chứng trên ModelSim

### Quy định chung
Mọi bài tập dưới đây tiếp tục **gắn tham số theo 3 chữ số cuối của Mã số cá nhân (MSSV)**:
- Gọi 3 chữ số cuối MSSV lần lượt là $D_2, D_1, D_0$ (ví dụ MSSV mẫu giả định `2000123` thì $D_2 = 1, D_1 = 2, D_0 = 3$).
- Chuỗi định danh bắt buộc in ngay đầu phiên mô phỏng trong mọi Testbench: `ID_TAG = "<MSSV>_<HoTenKhongDau>"`.
- Mọi tệp thiết kế Verilog-2001/2005 **bắt buộc bọc bởi `` `default_nettype none `` ở đầu tệp và `` `default_nettype wire `` ở cuối tệp**, biên dịch bằng `vlog -vlog01compat -lint` đạt `Errors: 0, Warnings: 0`, Testbench dùng `$timeformat(-9, 0, " ns", 7);` theo quy ước Phụ lục C và tự kiểm tra bằng `err_cnt` với toán tử `!==`.

---

### Phần A: Bài tập Cốt lõi (Bắt buộc)

#### Bài 9.1: Tính toán Setup/Hold STA và Tối ưu PPA Dịch bit *(Bắt buộc — 45 phút)*
1. **Làm trên giấy A4:** Một đường dẫn Register-to-Register có các thông số giả định minh họa: $T_{cq} = 0{,}6\text{ ns}$, $T_{cq,\min} = 0{,}4\text{ ns}$, $T_{su} = 0{,}5\text{ ns}$, $T_h = 0{,}3 + 0{,}1 \times (D_0 \bmod 3)\text{ ns}$, đường tổ hợp gồm $(4 + (D_1 \bmod 3))$ tầng cổng nối tiếp với trễ mỗi tầng là $1{,}2\text{ ns}$ (trễ tối thiểu mỗi tầng $0{,}2\text{ ns}$), độ lệch clock $T_{\text{skew}} = +0{,}2\text{ ns}$.
   - Tính chu kỳ tối thiểu $T_{\text{clk},\min}$ và tần số cực đại $f_{\max}$ ($\text{MHz}$).
   - Kiểm tra điều kiện Hold ở cấu hình trên; sau đó xét thêm **biến thể đường dẫn ngắn** ($T_{\text{comb},\min} = 0{,}2\text{ ns}$, $T_{\text{skew}} = +0{,}9\text{ ns}$): mạch có bị vi phạm Hold không? Tính Hold Slack và giải thích vì sao không thể sửa lỗi Hold bằng cách giảm tần số clock.
2. **Kiểm chứng ModelSim (`<MSSV>_bai9_1.v` + `<MSSV>_tb_bai9_1.v`):** Viết module tính ngõ ra **11-bit không dấu `o_y[10:0]`** (đủ chứa giá trị cực đại $255 \times 8 = 2040$, không tràn) với $y = x \times (4 + (D_0 \bmod 2) \times 4)$ hoàn toàn bằng **dịch bit thuần túy không dùng phép `*`** (`x` rộng 8-bit `0..255`), kiểm chứng trên toàn bộ 256 giá trị.

#### Bài 9.2: Phát hiện và Sửa 5 Lỗi IC Design Guidelines *(Bắt buộc — 40 phút)*
Cho đoạn mã `bai9_2_bug.v` chứa **5 vấn đề về quy chuẩn thiết kế vi mạch** sau:
```verilog
module bai9_2_bug(input i_clk, i_rst_n, i_en, input [7:0] i_a, input signed [7:0] i_b,
                  output reg [15:0] o_p, output reg [7:0] o_q);
    wire gclk = i_clk & i_en;
    integer idx;
    always @(posedge gclk or negedge i_rst_n) begin
        if (!i_rst_n) o_q <= 8'd0;
        else          o_q <= i_a;
    end
    always @(posedge i_clk) begin
        o_p <= i_a * i_b;
    end
    always @(*) begin
        idx = i_a + 1;
    end
endmodule
```
1. **Làm trên giấy A4:** Tìm, khoanh tròn và giải thích bản chất của **5 vấn đề** trong đoạn mã trên, phân biệt rõ: (a) thiếu chỉ thị phòng ngừa dây ngầm `` `default_nettype none ``, (b) lỗi thiết kế **Gated Clock**, (c) lỗi trộn kiểu `signed`/`unsigned` trong phép nhân, (d) biến `integer` 32-bit nội bộ không nối ra ngoài (vấn đề chất lượng mã/tài nguyên tiềm năng), và (e) thiếu Reset cho thanh ghi `o_p` (với giả định đặc tả yêu cầu mọi thanh ghi ngõ ra phải có Reset xác định).
2. **Kiểm chứng ModelSim (`<MSSV>_bai9_2.v` + `<MSSV>_tb_bai9_2.v`):** Viết lại hoàn chỉnh theo chuẩn IC Design (có kiểm chứng trường hợp `i_b < 0` để xác nhận đúng dấu âm), đạt `0 Errors, 0 Warnings`.

#### Bài 9.3: Chuyển đổi Phép nhân và Chia sang Dịch bit PPA *(Bắt buộc — 40 phút)*
1. Thiết kế bộ tính tỉ lệ ngõ ra **12-bit không dấu `o_y[11:0]`** với ngõ vào 8-bit không dấu `i_x[7:0]`: tính $Y = 5 \cdot X + \lfloor X / 4 \rfloor$ (nếu $D_0$ chẵn) hoặc $Y = 9 \cdot X - \lfloor X / 2 \rfloor$ (nếu $D_0$ lẻ) chỉ dùng dịch bit `<<`, `>>` (lưu ý `i_x >> 2` bỏ 2 bit thấp cho $\lfloor X/4 \rfloor$, `i_x >> 1` bỏ 1 bit thấp cho $\lfloor X/2 \rfloor$) và phép cộng/trừ, không dùng toán tử `*` và `/`.
2. Kiểm chứng tự động toàn bộ 256 giá trị `X = 0..255` đối chiếu với biểu thức tham chiếu trong Testbench (`PASS`).

#### Bài 9.4: Thiết kế Pipeline 3 tầng cho Biểu thức Số học *(Bắt buộc — 60 phút)*
1. Dựa trên kiến trúc `mac_2stage_pipe` trình bày ở **Mục 9.3.1**, thiết kế bộ tính $Y = w_0 x_0 + w_1 x_1 + w_2 x_2 + w_3 x_3$ (các hệ số $w_i$ và mẫu $x_i$ đều là **8-bit không dấu**, tích trung gian 16-bit, tổng tầng 2 rộng 17-bit, ngõ ra `o_y[17:0]`) thành kiến trúc 3 tầng Pipeline (`S1: nhân 4 cặp → S2: cộng 2 cặp → S3: cộng tổng cuối`) kèm tín hiệu `valid` qua từng tầng.
2. Chứng minh trên Testbench rằng độ trễ đúng 3 chu kỳ, thông lượng đạt 1 mẫu / chu kỳ khi nạp liên tục 16 vector, và kiểm tra thêm trường hợp ngắt quãng `i_valid = 0` (*bubble*) xen giữa chuỗi dữ liệu.

#### Bài 9.5: Kiểm chứng Mạch Đồng bộ CDC 2-FF & Quy tắc Độ rộng Xung
1. Kế thừa `sync_2ff_cdc` (đã gắn thuộc tính bảo vệ cho cả 2 FF) và `pulse_cdc_toggle` trong `ex02_ic_guidelines_and_cdc.v`, thiết kế testbench chạy hai cặp tần số bất đồng bộ: truyền từ miền chậm ($23 + D_0\text{ ns}$) sang miền nhanh ($10\text{ ns}$) và ngược lại.
2. Xác nhận đếm đủ `10/10` xung truyền qua biên giới clock an toàn (`PASS`), đồng thời giải thích vì sao xung đơn 1 chu kỳ ở miền nhanh (`10 ns`) không thể đưa trực tiếp vào `sync_2ff_cdc` sang miền chậm (vi phạm quy tắc độ rộng xung nguồn $\ge 1{,}5\text{–}2\,T_{\text{clk,dst}}$) mà phải đi qua `pulse_cdc_toggle`.

---

### Phần B: Bài tập Nâng cao (Khuyến khích)

#### Bài 9.6: Resource Sharing cho Cụm So sánh và Cộng/Trừ
1. Cho các toán hạng 8-bit không dấu `a, b, c, d` và ngõ ra mở rộng **9-bit `o_y[8:0]`** (trong đó bit `o_y[8]` là carry-out cho phép cộng hoặc bit mượn đảo theo bù 2 cho phép trừ): `if (i_mode == 2'b00) y = {1'b0, a} + {1'b0, b}; else if (i_mode == 2'b01) y = {1'b0, a} - {1'b0, b}; else if (i_mode == 2'b10) y = {1'b0, c} + {1'b0, d}; else y = {1'b0, c} - {1'b0, d};`. Viết lại dùng một bộ cộng/trừ bù 2 kết hợp MUX chọn trước toán hạng.
2. Kiểm chứng đối chiếu với bản viết 4 nhánh `if-else` trên các ca biên (`0`, `255`, có carry/borrow) cộng với $100 + D_0$ tổ hợp ngẫu nhiên (cắt có chủ đích `{$random(seed)}` về 8-bit), xác nhận khớp 100%.

#### Bài 9.7: Bộ Nhân-Cộng Có dấu Bão hòa (Signed Saturating MAC) *(Nâng cao — 50 phút)*
1. Thiết kế bộ nhân-cộng có dấu bão hòa 8-bit: tính $S = \text{clamp}_{[-128..+127]}\bigl(((A \times B) \ggg s) + C\bigr)$ với $s = 3 + (D_1 \bmod 3)$ và $A, B, C$ là 8-bit có dấu (tích $A \times B$ rộng 16-bit `signed`, biểu thức `((A * B) >>> s)` phải mang kiểu `signed` — lưu ý `>>>` làm tròn về $-\infty$ đối với số âm — và mở rộng dấu `C` lên 17-bit trước khi cộng rồi bão hòa về `[-128..+127]`; chú ý ngoặc tường minh vì `+` ưu tiên cao hơn `>>>`).
2. Kiểm chứng các trường hợp tràn dương (kẹp về `+127`), tràn âm (kẹp về `-128`), hai giá trị biên chính xác `-128`, `+127` và giữ nguyên dấu âm ở phép dịch số học `>>>`.

#### Bài 9.8: Tối ưu Vị trí Đặt Thanh ghi Pipeline trên Đường truyền Dài
1. **Làm trên giấy A4:** Cho mạch gồm 4 khối tổ hợp nối tiếp theo thứ tự: Khối 1 `(a * b)` có $T_1 = 4\text{ ns}$, Khối 2 `(+ c)` có $T_2 = (5 + D_0 \bmod 4)\text{ ns}$, Khối 3 `(^ mask)` có $T_3 = 3\text{ ns}$, Khối 4 `(+ d)` có $T_4 = 4\text{ ns}$ (giả định $T_{cq} = 0{,}5\text{ ns}$, $T_{su} = 0{,}5\text{ ns}$ cho mỗi tầng thanh ghi). Xác định vị trí tối ưu để chèn 1 tầng thanh ghi Pipeline sao cho $f_{\max}$ đạt cao nhất; tính % cải thiện $f_{\max}$.
2. **Kiểm chứng ModelSim (`<MSSV>_bai9_8.v` + `<MSSV>_tb_bai9_8.v`):** Cài đặt và đối chiếu kết quả (kèm tín hiệu `valid` đồng bộ) giữa mạch 1 tầng và mạch 2 tầng Pipeline tối ưu.

#### Bài 9.9: Chuyển đổi Thiết kế sang Chuẩn SystemVerilog RTL (IEEE 1800)
1. **Làm trên giấy A4:** Viết lại mô-đun `fsm_101_moore` (Chương 7, phát hiện chuỗi `101` có gối đầu) sang SystemVerilog sử dụng đủ các cấu trúc: `logic`, `typedef enum logic [1:0]`, `always_ff`, `always_comb` và `unique case`.
2. **Kiểm chứng ModelSim (`<MSSV>_bai9_9.sv` + `<MSSV>_tb_bai9_9.sv`):** Biên dịch với cờ `vlog -sv -lint` và kiểm chứng trạng thái Reset cùng chuỗi bit kiểm thử 16-bit tạo từ 3 vector 4-bit `{D_2[3:0], D_1[3:0], D_0[3:0]}` ghép thêm `4'b1010` (chứa các lần gối đầu `10101`).

#### Bài 9.10: Thiết kế Hệ thống Capstone MCU Đa miền Xung nhịp CDC *(Nâng cao)*
Kế thừa trực tiếp `mcu_cdc_pipe_top` trong `ex03_mcu_pipeline_and_cdc_top.v`:
1. **Làm trên giấy A4:** Vẽ và giải thích kiến trúc toàn hệ thống: Miền Host chậm (`i_clk_host`), khối giữ lệnh và Toggle CDC Handshake, miền xử lý nhanh (`i_clk_sys`), khối MCU ALU Tuần tự quét 3 LED 7 đoạn.
2. **Kiểm chứng ModelSim (`<MSSV>_bai9_10.v` + `<MSSV>_tb_bai9_10.v`):** Thiết lập hai xung nhịp lệch pha ($21 + 2 \times (D_0 \bmod 5)\text{ ns}$ và $10\text{ ns}$), gửi đủ 6 lệnh cá nhân hóa (gồm phép cộng, phép trừ `a < b`, phép nhân với `a = (D_2 + 5) & 4'hF`, `b = (D_1 + 1) & 4'hF` bảo đảm nằm trong miền 4-bit `0..15`, phép chia cho `0`, phép `XOR` và phép `XNOR`) qua biên giới CDC; kiểm tra cả `o_host_busy`, `o_res_reg`, 5 cờ trạng thái ALU, mã quét 3 LED 7 đoạn và thứ tự giao dịch.
3. **Tiêu chí đánh giá Capstone:** Đúng chức năng · Đúng kiến trúc · Đúng định thời · Tính đúng đắn CDC · Khả năng kiểm chứng · Giải thích được kết quả tổng hợp.

---

### Phần C: Câu hỏi Phân tích mã nguồn và Suy luận Dạng sóng

#### Câu C9.1: Phân tích Định thời Tĩnh STA khi có Lệch pha Xung nhịp (Clock Skew) *(Bắt buộc — 25 phút)*
Cho một đường dẫn Register-to-Register có thông số: $T_{cq} = 0{,}8\text{ ns}$, $T_{\text{comb}} = 3{,}2\text{ ns}$, $T_{su} = 0{,}4\text{ ns}$, $T_h = 0{,}3\text{ ns}$, $T_{cq,\min} = 0{,}5\text{ ns}$, $T_{\text{comb},\min} = 0{,}6\text{ ns}$.
1. Tính chu kỳ xung nhịp tối thiểu $T_{\text{clk},\min}$ và Hold Slack khi $T_{\text{skew}} = 0\text{ ns}$.
2. Giả sử do thiết kế cây xung nhịp không cân bằng, $T_{\text{skew}} = +0{,}5\text{ ns}$ (xung clock đến Flip-Flop đích trễ hơn Flip-Flop nguồn $0{,}5\text{ ns}$):
   - Tần số tối đa $f_{\max}$ tăng hay giảm? Tính giá trị mới của $f_{\max}$.
   - Đường dẫn có bị vi phạm Hold không? Tính Hold Slack mới và nêu kết luận.
3. Nếu độ lệch xung nhịp tăng lên $T_{\text{skew}} = +1{,}0\text{ ns}$, đường dẫn có bị vi phạm Hold không? Tính Hold Slack và nêu biện pháp khắc phục.

#### Câu C9.2: Suy luận Giản đồ thời gian Bắt tay Toggle CDC Handshake *(Nâng cao — Tùy chọn · 30 phút)*
Xét giao thức Toggle CDC Handshake giữa miền Host ($37\text{ MHz}$) và miền Lõi ($100\text{ MHz}$):
1. Vẽ giản đồ thời gian chi tiết thể hiện các tín hiệu: `i_clk_host`, `i_clk_sys`, `r_host_cmd_hold[11:0]`, `r_req_toggle`, `r_req_toggle_sync` (sau 2-FF), xung phát hiện cạnh `w_req_pulse`, `r_ack_toggle`, `r_ack_toggle_sync`, và cờ `o_host_busy`.
2. Phân tích cơ chế *bundled-data handshake* trên bus `r_host_cmd_hold`: chỉ rõ các điều kiện ổn định dữ liệu, ràng buộc *bus skew* và phối hợp Reset giúp miền Lõi hệ thống lấy mẫu bus đa bit đúng thứ tự, đồng thời giải thích bản chất xác suất của hiện tượng Metastability trên đường đồng bộ cờ điều khiển.
