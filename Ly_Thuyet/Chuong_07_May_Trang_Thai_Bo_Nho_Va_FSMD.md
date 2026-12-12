# Chương 7. Máy Trạng thái Hữu hạn (FSM), Mô hình hóa Bộ nhớ và Kiến trúc FSMD

> **Mục tiêu Chương 7:** Sau khi hoàn thành chương này, người học có thể:
> 1. Cấu trúc chuẩn tổng hợp của **Máy trạng thái hữu hạn (FSM — *Finite State Machine*)** theo phong cách **2-Always** và **3-Always** trong **Verilog-2001/2005**; tách bạch ba khối (*Thanh ghi trạng thái*, *Logic trạng thái kế tiếp*, *Logic ngõ ra*) và loại bỏ **Latch ngoài ý muốn**.
> 2. Sự khác biệt về bản chất phần cứng và giản đồ thời gian giữa **Mealy FSM** và **Moore FSM**; kỹ thuật **Chốt ngõ ra qua thanh ghi (*Registered Output FSM*)** để chặn xung nhiễu (*Glitch*) giữa các cạnh clock và tách đường tới hạn ra khỏi khối phía sau.
> 3. Ba phương án mã hóa trạng thái (**Binary**, **Gray Code**, **One-Hot**) cùng quy tắc thiết kế **Safe FSM** để tự động khôi phục khi rơi vào trạng thái không sử dụng (*Unreachable States*).
> 4. Kỹ thuật mô hình hóa **Bộ nhớ (*Memory Modeling*)** chuẩn tổng hợp (**ROM**, **Simple Dual-Port RAM** phân biệt *Distributed LUT RAM* với *Block RAM*) và **Bộ đệm FIFO Đồng bộ (*Synchronous FIFO*)** sử dụng con trỏ mở rộng 1 bit **MSB**.
> 5. Kiến trúc hệ thống **FSMD (*Finite State Machine with Datapath*)**: tách bạch **Control Path** và **Datapath**, cài đặt bộ nhân tuần tự `valid`–`ready` và nâng cấp **Hệ thống Xử lý Lệnh Theo Lô MCU ALU + FIFO 8 ngăn + Quét 3 LED 7 đoạn**.
> 6. Thiết kế và kiểm chứng **Điều khiển Đường ống (*Pipeline Control*)**: phân biệt độ trễ (*Latency*) và thông lượng (*Throughput*), kỷ luật chỉ Reset bit `valid`, giao thức bắt tay `valid`/`ready`, giải pháp **Skid Buffer** cắt đường tổ hợp áp ngược (*back-pressure*), cơ chế **Flush/Bubble**, căn thời gian tín hiệu đi kèm (*Sideband Alignment*) và kiểm chứng bằng Scoreboard tự động đạt `0 Errors, 0 Warnings` trên **ModelSim**.


> **Thời lượng dự kiến:** **7 giờ lên lớp / 14 giờ tự học** *(trong khung 40 giờ lý thuyết toàn học phần — chương chuyên sâu về FSM, Bộ nhớ/FIFO, FSMD và Mục 7.8 Điều khiển Đường ống)*.
---

## 7.1. Kiến trúc FSM chuẩn Tổng hợp: Phân tích Ba khối Chức năng và Phong cách 2-Always vs 3-Always

> **Mục tiêu:** Hiểu rõ cấu trúc 3 khối chức năng phần cứng của FSM và áp dụng vận dụng phong cách viết 2-Always và 3-Always chống sinh Latch ngoài ý muốn.

Ở Chương 6, đã làm quen với Flip-Flop, thanh ghi dịch và bộ đếm. Tuy nhiên, khi một hệ thống số phải thực hiện chuỗi bước điều khiển phức tạp (như giải mã giao thức truyền tin, điều phối đọc/ghi bộ nhớ hoặc phân chia thời gian chạy nhiều khối tính toán), cần đến **Máy trạng thái hữu hạn (FSM — *Finite State Machine*)**.

Một hệ thống FSM đồng bộ chuẩn tổng hợp gồm đúng **3 thành phần phần cứng**:
1. **Khối Logic trạng thái kế tiếp (*Next-State Logic*):** Mạch tổ hợp (`always @(*)`, dùng phép gán `=`) căn cứ vào trạng thái hiện tại `r_state` và các tín hiệu đầu vào để tính trạng thái tiếp theo `r_next_state`.
2. **Khối Thanh ghi trạng thái (*State Register*):** Hàng Flip-Flop đồng bộ (`always @(posedge i_clk ...)`, dùng phép gán `<=`) lưu giữ `r_state` và đưa về trạng thái khởi đầu khi có tín hiệu Reset.
3. **Khối Logic ngõ ra (*Output Logic*):** Mạch tổ hợp (`always @(*)`) hoặc mạch tuần tự có thanh ghi (*Registered Output*) tạo ra các tín hiệu điều khiển gửi ra ngoại vi hoặc gửi tới Datapath.

<p align="center"><img src="assets/ch07/fig07_fsm_3block_arch.png" alt="Kiến trúc phần cứng 3 khối của Máy trạng thái hữu hạn (FSM)" width="780"/></p>
<p align="center"><em>Sơ đồ cấu trúc phần cứng 3 khối của FSM đồng bộ chuẩn tổng hợp (phân biệt rõ nhánh ngõ ra Moore và đường tổ hợp trực tiếp của nhánh Mealy).</em></p>

<p align="center"><img src="assets/ch07/fig07_01_fsm_2always_3always_arch.png" alt="Kiến trúc phần cứng 3 khối của FSM và so sánh phong cách 2-Always với 3-Always" width="780"/></p>
<p align="center"><em>Hình 7.1: Kiến trúc phần cứng 3 khối của FSM chuẩn tổng hợp và đối chiếu phong cách viết mã <code>2-Always</code> với <code>3-Always</code>.</em></p>

Trong thiết kế vi mạch, tồn tại hai phong cách viết mã chuẩn:
- **Phong cách `3-Always Style` (Khuyên dùng cho thiết kế phức tạp):** Tách rời ba khối `always` riêng biệt đúng theo sơ đồ phần cứng (*Thanh ghi trạng thái*, *Logic trạng thái kế tiếp*, *Logic ngõ ra*). Khi cần nâng cấp ngõ ra lên dạng có Flip-Flop chốt đồng bộ (*Registered Output*), chuyển khối thứ 3 từ `always @(*)` sang `always @(posedge i_clk)` mà không đụng chạm tới logic chuyển trạng thái. *(Lưu ý thời điểm: nếu khối thứ 3 dùng `r_state` và chỉ đổi sang `posedge i_clk`, ngõ ra sẽ **trễ thêm 1 chu kỳ**; để giữ nguyên thời điểm xuất ngõ ra của Moore, khối thứ 3 phải giải mã trước từ **`r_next_state`** — kỹ thuật look-ahead registered output).*
- **Phong cách `2-Always Style`:** Giữ nguyên khối `always @(posedge i_clk ...)` cho thanh ghi trạng thái, đồng thời gộp *Next-State Logic* và *Output Logic* vào chung một khối `always @(*)`, hoặc dùng lệnh gán liên tục `assign` gọn nhẹ khi ngõ ra kiểu Moore chỉ kiểm tra một vài trạng thái đơn giản.

| Tiêu chí so sánh | Phong cách `3-Always Style` | Phong cách `2-Always Style` |
| :--- | :--- | :--- |
| **Cấu trúc mã nguồn** | 3 khối riêng biệt: State Reg, Next-State, Output | 2 khối: State Reg và Next-State + Output |
| **Độ rõ ràng phần cứng** | Ánh xạ trực tiếp với 3 khối phần cứng | Ngắn gọn hơn với các FSM đơn giản |
| **Chuyển đổi Registered Output** | Dễ tách sang `posedge` (dùng `r_next_state` nếu cần giữ nguyên thời điểm Moore) | Phức tạp hơn khi phải tách lại các tín hiệu |
| **Nguy cơ nhầm lẫn toán tử** | Thấp vì tách bạch rạch ròi tuần tự và tổ hợp | Dễ nhầm lẫn gán khi gộp chung nhiều logic |

<p align="center"><em>Bảng 7.1: So sánh hai phong cách viết mã FSM tổng hợp (<code>3-Always</code> và <code>2-Always</code>).</em></p>

> [!NOTE]
> **Góc Vi Mạch:**
> **Quy ước chống Latch trong FSM:** Trước câu lệnh `case (r_state)` bên trong khối tổ hợp `always @(*)`, **luôn gán giá trị mặc định cho toàn bộ `r_next_state` và mọi tín hiệu ngõ ra tổ hợp** (ví dụ `r_next_state = S0_IDLE; o_det = 1'b0;`), kết hợp nhánh `default:` ở cuối `case`. Nhờ vậy, ngay cả khi một nhánh `if` không có `else`, công cụ tổng hợp không bao giờ suy diễn ra chốt mức Latch ngoài ý muốn.

> [!TIP]
> **Ô Tự Kiểm Tra 7.1:**
> 1. Ba khối chức năng phần cứng cơ bản tạo nên một FSM đồng bộ là gì?
> 2. Việc gán giá trị mặc định cho `r_next_state` ngay đầu khối `always @(*)` mang lại lợi ích gì trong quá trình tổng hợp mạch?
>
> *Đáp án gợi ý:*
> 1. Ba khối gồm: **Thanh ghi trạng thái (*State Register*)**, **Logic trạng thái kế tiếp (*Next-State Logic*)** và **Logic ngõ ra (*Output Logic*)**.
> 2. Đảm bảo `r_next_state` luôn nhận một giá trị xác định trên mọi nhánh điều khiển kể cả khi nhánh `if` thiếu `else`, từ đó ngăn công cụ tổng hợp suy diễn chốt mức **Latch ngoài ý muốn**.

---

## 7.2. Đối chiếu Mealy FSM và Moore FSM: Cơ chế Phần cứng và Bài toán Nhận dạng Chuỗi

> **Mục tiêu:** Phân biệt rạch ròi sự khác nhau về đường đi tín hiệu, độ trễ phản hồi và số lượng trạng thái giữa hai mô hình FSM kinh điển qua bài toán phát hiện chuỗi bit.

Xét bài toán kinh điển: thiết kế mạch phát hiện chuỗi bit `"101"` xuất hiện trên ngõ vào nối tiếp `i_in` **cho phép gối đầu** (*Overlapping Sequence Detector* — ví dụ chuỗi `1-0-1-0-1` chứa 2 lần mẫu `"101"`, vì bit `'1'` ở giữa vừa kết thúc mẫu thứ nhất vừa khởi đầu mẫu thứ hai).

#### Ví dụ 7.1: Thiết kế và đối chiếu bộ phát hiện chuỗi bit 101 theo mô hình Mealy, Moore và Registered Output

Toàn bộ mã nguồn kiểm chứng nằm trong tệp `ex01_fsm_mealy_moore_101.v`.

<p align="center"><img src="assets/ch07/fig07_02_mealy_vs_moore_101_wave.png" alt="Đối chiếu Mealy FSM với Moore FSM và Registered Output trên bộ phát hiện chuỗi 101" width="780"/></p>
<p align="center"><em>Hình 7.2: Giản đồ trạng thái và dạng sóng đáp ứng của <code>fsm_101_mealy</code> (3 trạng thái), <code>fsm_101_moore</code> (4 trạng thái) và <code>fsm_101_mealy_reg_out</code>.</em></p>

### Bảng chuyển trạng thái của Mealy và Moore FSM

**Mealy FSM — 3 trạng thái, ngõ ra phụ thuộc `r_state` và `i_in`:**

| Trạng thái hiện tại `r_state` | Ngõ vào `i_in` | Trạng thái kế tiếp `r_next_state` | Ngõ ra `o_det` |
| :---: | :---: | :---: | :---: |
| `S0_IDLE` (chưa nhận bit nào khớp) | `0` | `S0_IDLE` | `0` |
| `S0_IDLE` | `1` | `S1_GOT1` | `0` |
| `S1_GOT1` (đã có `1`) | `0` | `S2_GOT10` | `0` |
| `S1_GOT1` | `1` | `S1_GOT1` | `0` |
| `S2_GOT10` (đã có `10`) | `0` | `S0_IDLE` | `0` |
| `S2_GOT10` | `1` | `S1_GOT1` *(gối đầu)* | **`1`** |

<p align="center"><em>Bảng 7.2: Bảng chuyển trạng thái Mealy FSM (3 trạng thái) phát hiện chuỗi "101" gối đầu.</em></p>

**Moore FSM — 4 trạng thái, ngõ ra chỉ phụ thuộc `r_state`:**

| Trạng thái hiện tại `r_state` | Ngõ vào `i_in` | Trạng thái kế tiếp `r_next_state` | Ngõ ra `o_det` |
| :---: | :---: | :---: | :---: |
| `S0_IDLE` | `0` | `S0_IDLE` | `0` |
| `S0_IDLE` | `1` | `S1_GOT1` | `0` |
| `S1_GOT1` | `0` | `S2_GOT10` | `0` |
| `S1_GOT1` | `1` | `S1_GOT1` | `0` |
| `S2_GOT10` | `0` | `S0_IDLE` | `0` |
| `S2_GOT10` | `1` | `S3_GOT101` | `0` |
| `S3_GOT101` *(trạng thái ngõ ra)* | `0` | `S2_GOT10` *(gối đầu)* | **`1`** |
| `S3_GOT101` | `1` | `S1_GOT1` | **`1`** |

<p align="center"><em>Bảng 7.3: Bảng chuyển trạng thái Moore FSM 4 trạng thái phát hiện chuỗi bit <code>101</code> có gối đầu.</em></p>

```verilog
// (a) Mealy FSM 3 trạng thái: Ngõ ra phụ thuộc r_state VÀ i_in
module fsm_101_mealy (
    input  wire i_clk, i_rst_n, i_in,
    output reg  o_det
);
    localparam [1:0] S0_IDLE = 2'b00, S1_GOT1 = 2'b01, S2_GOT10 = 2'b10;
    reg [1:0] r_state, r_next_state;

    always @(posedge i_clk or negedge i_rst_n) begin
        if (!i_rst_n) r_state <= S0_IDLE;
        else          r_state <= r_next_state;
    end

    always @(*) begin
        r_next_state = S0_IDLE;
        case (r_state)
            S0_IDLE:  r_next_state = (i_in) ? S1_GOT1  : S0_IDLE;
            S1_GOT1:  r_next_state = (i_in) ? S1_GOT1  : S2_GOT10;
            S2_GOT10: r_next_state = (i_in) ? S1_GOT1  : S0_IDLE;
            default:  r_next_state = S0_IDLE;
        endcase
    end

    always @(*) begin
        o_det = 1'b0;
        if ((r_state == S2_GOT10) && (i_in == 1'b1))
            o_det = 1'b1; // Phát hiện ngay trong chu kỳ nhận bit '1' thứ 3
    end
endmodule
```

> [!NOTE]
> **Góc Vi Mạch:**
> Trong Mealy FSM, ngõ ra `o_det` bật lên `1` ngay lập tức khi bit `1` thứ ba xuất hiện trên `i_in` mà không cần đợi cạnh xung nhịp tiếp theo. Tuy nhiên, nếu tín hiệu `i_in` có xung nhiễu quá độ (*glitch*), xung nhiễu này sẽ truyền thẳng ra `o_det`. Trong Moore FSM, ngõ ra không nối trực tiếp từ `i_in` nên chặn được nhiễu trên ngõ vào giữa hai cạnh clock, tuy nhiên bản thân logic tổ hợp giải mã từ nhiều bit `r_state` vẫn có thể tạo ra glitch nhỏ khi trạng thái chuyển nhiều bit đồng thời.

> [!TIP]
> **Ô Tự Kiểm Tra 7.2:**
> 1. Tại sao để nhận dạng cùng một chuỗi bit, máy trạng thái Mealy thường cần ít trạng thái hơn máy trạng thái Moore?
> 2. Khi ngõ vào `i_in` có xung nhiễu tổ hợp xảy ra giữa chu kỳ xung nhịp, ngõ ra của mô hình FSM nào sẽ bị ảnh hưởng trực tiếp?
>
> *Đáp án gợi ý:*
> 1. Vì ngõ ra của **Mealy** phụ thuộc đồng thời vào trạng thái hiện tại và ngõ vào tức thời `i_in`, nên có thể phát hiện bit cuối ngay trong cùng chu kỳ mà không cần thêm trạng thái kết thúc riêng như Moore.
> 2. Mô hình **Mealy** (bản tổ hợp), vì tồn tại đường truyền tổ hợp trực tiếp từ `i_in` sang ngõ ra nên nhiễu trên `i_in` giữa chu kỳ có thể xuyên thẳng ra ngoài thành glitch.

---

## 7.3. Kỹ thuật Chốt ngõ ra qua Thanh ghi (Registered Output FSM) trong Thiết kế SoC

> **Mục tiêu:** Áp dụng kỹ thuật chốt ngõ ra qua Flip-Flop để chặn xung nhiễu tổ hợp giữa các cạnh clock và tách đường định thời của khối sau khỏi logic giải mã ngõ ra.

Ngõ ra Mealy phản ứng nhanh hơn Moore 1 chu kỳ xung nhịp nhưng nối thẳng ngõ vào `i_in` qua cổng logic ra `o_det` (đường nét đứt màu đỏ ở Hình 7.1). Nếu `i_in` có xung nhiễu tổ hợp giữa chu kỳ, nhiễu sẽ lọt thẳng ra ngoài và cộng dồn trễ vào đường tới hạn của khối kế tiếp. Ngược lại, Moore tuy không nối thẳng từ `i_in` nhưng vẫn còn logic tổ hợp giải mã từ `r_state` nên vẫn có thể phát sinh glitch giải mã và tốn nhiều trạng thái phụ khi số tổ hợp ngõ ra lớn.

Giải pháp cân bằng chuẩn công nghiệp (**`fsm_101_mealy_reg_out`**) là giữ mô hình chuyển trạng thái gọn nhẹ của Mealy, đồng thời **đưa ngõ ra đi qua một tầng Flip-Flop chốt đồng bộ** theo `posedge i_clk`:
- **Chặn xung nhiễu giữa hai cạnh xung nhịp:** Mọi xung nhiễu tổ hợp xuất hiện giữa hai cạnh `i_clk` (ngoài cửa sổ *Setup/Hold*) đều bị chặn đứng trước chân `D`; tuy nhiên cần lưu ý nếu xung nhiễu rơi đúng vào cửa sổ *Setup/Hold* thì Flip-Flop vẫn có thể chốt sai.
- **Tách đường định thời sang khối phía sau:** Khối tiếp theo nhận trực tiếp tín hiệu từ chân `Q` của Flip-Flop thay vì nhận sau tầng giải mã tổ hợp, giúp đóng gói định thời liên khối thuận lợi hơn *(lưu ý: đường tổ hợp nằm phía trước Flip-Flop trong chính module vẫn phải thỏa mãn $T_{\text{setup}}$ của chính nó)*.

```verilog
// Khối thứ 3 nâng cấp thành Registered Output (always @(posedge i_clk))
always @(posedge i_clk or negedge i_rst_n) begin
    if (!i_rst_n) begin
        o_det <= 1'b0;
    end else begin
        // Tính toán trước giá trị ngõ ra của chu kỳ kế tiếp
        o_det <= (r_state == S2_GOT10) && (i_in == 1'b1);
    end
end
```

| Tiêu chí so sánh | Mealy FSM | Moore FSM | Registered Output FSM |
| :--- | :--- | :--- | :--- |
| **Phụ thuộc ngõ ra** | Trạng thái hiện tại và ngõ vào hiện tại | Chỉ phụ thuộc trạng thái hiện tại | Ngõ ra chốt qua Flip-Flop đồng bộ |
| **Số trạng thái yêu cầu** | Ít hơn (3 trạng thái cho mẫu `"101"`) | Nhiều hơn (4 trạng thái cho mẫu `"101"`) | Tối ưu như Mealy |
| **Độ trễ phản hồi** | Ngay trong chu kỳ hiện tại | Sau cạnh lên `i_clk` tiếp theo | Đồng bộ cạnh lên `i_clk` tiếp theo |
| **Độ sạch xung và Timing** | Dễ dính Glitch, kéo dài đường tới hạn | Sạch nhiễu ngõ vào, còn trễ giải mã ngõ ra | **Tối ưu cho SoC**: ngõ ra từ chân `Q`, sạch Glitch |

<p align="center"><em>Bảng 7.4: So sánh kiến trúc Mealy FSM, Moore FSM và Registered Output FSM.</em></p>

> [!NOTE]
> **Góc Vi Mạch:**
> Trong thiết kế vi mạch tích hợp cỡ lớn (SoC), quy chuẩn kiểm tra giao tiếp giữa các khối IP (Inter-module Interface Rule) luôn khuyến nghị mọi tín hiệu ngõ ra của một khối phải được lái trực tiếp từ chân `Q` của Flip-Flop (*Registered Output*). Điều này giúp các kỹ sư thiết kế vật lý dễ dàng đóng gói định thời (Timing Closure) mà không sợ trễ tổ hợp cộng dồn xuyên qua nhiều khối module.

> [!TIP]
> **Ô Tự Kiểm Tra 7.3:**
> 1. Tại sao kỹ thuật Registered Output FSM lại giúp công cụ tổng hợp đạt được tần số hoạt động cực đại $F_{\max}$ cao hơn?
> 2. Sự khác biệt về thời điểm xuất hiện xung `o_det` giữa Mealy thông thường và Mealy có Registered Output là bao nhiêu chu kỳ xung nhịp?
>
> *Đáp án gợi ý:*
> 1. Vì hàng Flip-Flop ở ngõ ra FSM **cô lập đường tổ hợp giải mã ngõ ra** khỏi mạch tổ hợp của khối phía sau, chia đường truyền dài thành hai đoạn Register-to-Register ngắn hơn.
> 2. Bản **Mealy Registered Output** xuất xung `o_det` **trễ hơn 1 chu kỳ xung nhịp** so với Mealy tổ hợp (đổi lại ngõ ra sạch glitch giữa hai cạnh clock).

---

## 7.4. Các Phương pháp Mã hóa Trạng thái: Binary, Gray Code, One-Hot và Thiết kế Safe FSM

> **Mục tiêu:** Giải thích và vận dụng ưu nhược điểm của 3 phương pháp mã hóa trạng thái và áp dụng quy tắc Safe FSM chống treo hệ thống do hiện tượng lật bit ngẫu nhiên.

Khi FSM chuyển từ trạng thái này sang trạng thái khác, việc gán giá trị nhị phân cho từng trạng thái (`localparam`) ảnh hưởng trực tiếp đến số lượng Flip-Flop, tài nguyên bảng tra cứu (LUT), công suất tiêu thụ động và tần số cực đại $F_{\max}$.

#### Ví dụ 7.2: Thiết kế máy trạng thái an toàn mã hóa Gray và hệ thống điều khiển đèn giao thông 4 pha Moore mã hóa One-Hot

Mã nguồn chi tiết nằm trong tệp `ex02_state_encoding_and_traffic.v`. Giao diện cổng chính của bộ điều khiển đèn giao thông 4 pha Moore `traffic_ctrl_moore` (kế thừa xung `i_tick` từ bộ đếm Modulo-N Chương 6 và được tái sử dụng trực tiếp trong Bài 7.7):

```verilog
module traffic_ctrl_moore #(
    parameter integer GREEN_TICKS  = 4,
    parameter integer YELLOW_TICKS = 2
)(
    input  wire       i_clk,
    input  wire       i_rst_n,
    input  wire       i_tick,        // Xung cho phep tu counter_updn_mod_n (Chuong 6)
    input  wire       i_emg_all_red, // Uu tien khan cap tat ca ve DO
    output reg  [2:0] o_ns_light,    // {Red, Yellow, Green} truc Bac-Nam
    output reg  [2:0] o_ew_light     // {Red, Yellow, Green} truc Dong-Tay
);
    // Ma hoa One-Hot 4 trang thai: ST_NS_GREEN=4'b0001, ST_NS_YELLOW=4'b0010,
    //                              ST_EW_GREEN=4'b0100, ST_EW_YELLOW=4'b1000
    ...
endmodule
```

<p align="center"><img src="assets/ch07/fig07_03_state_encoding_and_safe_fsm.png" alt="So sánh 3 phương pháp mã hóa trạng thái Binary, Gray, One-Hot và cơ chế Safe FSM" width="780"/></p>
<p align="center"><em>Hình 7.3: Ba phương án mã hóa trạng thái phổ biến (Binary, Gray, One-Hot) và cơ chế khôi phục trạng thái lỗi trong Safe FSM.</em></p>

1. **Mã hóa Nhị phân (*Binary Encoding*):** Gán tuần tự $0, 1, 2, \dots, N-1$. Dùng ít Flip-Flop nhất ($\lceil \log_2 N \rceil$), nhưng khi chuyển giữa hai trạng thái liên tiếp có thể nhiều bit lật cùng lúc (ví dụ từ `2'b01` sang `2'b10` đổi đồng thời 2 bit), gây xung nhiễu chuyển tiếp nếu mạch phía sau giải mã tổ hợp.
2. **Mã hóa Gray (*Gray Code Encoding*):** Sắp xếp sao cho hai trạng thái chuyển tiếp liền kề chỉ khác nhau đúng **1 bit** (**Khoảng cách Hamming** $= 1$, ví dụ `2'b00 → 2'b01 → 2'b11 → 2'b10`). Nhờ chỉ có 1 bit lật tại mỗi cạnh xung nhịp, mạch giảm thiểu nguy cơ nhiễu chuyển tiếp khi giải mã và giảm công suất chuyển mạch động. *(Lưu ý toán học: đồ thị mã Gray có khoảng cách Hamming bằng 1 là đồ thị hai phía nên chỉ tồn tại chu trình khép kín cho số trạng thái **chẵn** như 4, 6, 8 trạng thái.)*
3. **Mã hóa Một-Nóng (*One-Hot Encoding*):** Mỗi trạng thái sử dụng một bit riêng duy nhất bằng `1` (ví dụ 4 trạng thái dùng 4 bit: `4'b0001`, `4'b0010`, `4'b0100`, `4'b1000`). Dù tốn $N$ Flip-Flop cho $N$ trạng thái, kiến trúc **FPGA** vốn dư dả Flip-Flop trong mỗi ô logic (CLB), và logic kiểm tra trạng thái chỉ cần xét **1 bit duy nhất** (`state[2]`), giúp rút ngắn đường tổ hợp và đạt xung nhịp $F_{\max}$ cao.

| Phương pháp mã hóa | Số Flip-Flop cho $N$ trạng thái | Ưu điểm phần cứng | Nhược điểm phần cứng | Ứng dụng tiêu biểu |
| :--- | :---: | :--- | :--- | :--- |
| **Binary** | $\lceil \log_2 N \rceil$ | Tốn ít Flip-Flop nhất | Logic giải mã phức tạp, nhiều bit lật cùng lúc | Mạch ASIC nhỏ, tiết kiệm diện tích silicon |
| **Gray Code** | $\lceil \log_2 N \rceil$ | Chỉ 1 bit lật mỗi lần, giảm công suất | Khó áp dụng nếu rẽ nhánh nhiều hoặc chu trình độ dài lẻ | Bộ đếm con trỏ FIFO bất đồng bộ (CDC) |
| **One-Hot** | $N$ | Logic giải mã nhanh, $F_{\max}$ thường cao (đặc biệt trên FPGA) | Tốn nhiều Flip-Flop nhất | FSM tốc độ cao trên FPGA |

<p align="center"><em>Bảng 7.5: Đối chiếu ba phương án mã hóa trạng thái FSM phổ biến (Binary, Gray Code và One-Hot).</em></p>

### Thiết kế *Safe FSM* chống treo khi có Trạng thái không dùng (*Unreachable States*)

Nếu FSM có 3 trạng thái dùng mã hóa 2 bit (`2'b00`, `2'b01`, `2'b11`), tổ hợp `2'b10` là **trạng thái thừa** *(lưu ý: bộ 3 mã `00/01/11` này chỉ nhằm minh họa khái niệm trạng thái thừa, không phải mã Gray vì chuyển vòng `11 → 00` đổi 2 bit)*. Với mã hóa One-Hot 4 bit, trong $2^4 = 16$ giá trị có thể có, tới **12 tổ hợp không hợp lệ** (gồm mã toàn `0` và các mã có từ 2 bit `1` trở lên). Trong thực tế vận hành ngoài môi trường (nhiễu nguồn, bức xạ hạt gây hiện tượng *Single-Event Upset* — SEU), một Flip-Flop trạng thái có thể bị lật bất thường đưa FSM lọt vào trạng thái thừa.

```verilog
// Mẫu viết nhánh default trong RTL cho Safe FSM:
always @(*) begin
    r_next_state = S_IDLE; // Giá trị an toàn mặc định
    case (r_state)
        S_IDLE: if (i_start) r_next_state = S_RUN;
        S_RUN:  if (i_done)  r_next_state = S_DONE;
        S_DONE:              r_next_state = S_IDLE;
        default:             r_next_state = S_IDLE; // Khôi phục ở mức RTL
    endcase
end
```

> [!WARNING]
> **Góc Vi Mạch (Giới hạn của nhánh `default:` khi Tổng hợp Safe FSM):**
> 1. **Trình tổng hợp có thể tối ưu xóa mất nhánh `default:`:** Khi bật chế độ tự mã hóa lại FSM (*FSM Auto Encoding*), công cụ tổng hợp (Quartus / Vivado) phân tích thấy các trạng thái thừa không thể đi tới được từ trạng thái Reset (*unreachable*) nên **tự động loại bỏ mạch khôi phục ở nhánh `default:`** để tiết kiệm diện tích. Với mã hóa One-Hot, nếu công cụ rút gọn giải mã chỉ xét từng bit đơn lẻ (`state[k]`), nhánh `default:` cũng không bắt được các mã nhiều bit bằng `1` trừ khi giữ nguyên cấu trúc so sánh đầy đủ.
> 2. **Cách hiện thực Safe FSM thật sự trên phần cứng:** Ngoài việc viết nhánh `default:` rõ ràng trong RTL, nên bật tùy chọn/thuộc tính *Safe State Machine* của từng công cụ tổng hợp (ví dụ thuộc tính `(* syn_encoding = "safe" *)` trong Intel Quartus Prime hoặc `(* fsm_safe_state = "reset_state" *)` trong AMD/Xilinx Vivado — tên và cú pháp chính xác kiểm tra theo tài liệu phiên bản công cụ đang dùng), đồng thời kiểm tra lại trên **báo cáo tổng hợp / Gate-level Netlist** vì **mô phỏng RTL không chứng minh được mạch khôi phục còn tồn tại sau tổng hợp**.
> 3. Ngoài ra, khi không chỉ định mã hóa cụ thể, công cụ tổng hợp FPGA có thể tự chọn One-Hot hoặc phương án tối ưu khác tùy số trạng thái, cấu trúc LUT và mục tiêu định thời.

> [!TIP]
> **Ô Tự Kiểm Tra 7.4:**
> 1. Khoảng cách Hamming giữa hai từ mã trạng thái kế tiếp trong mã hóa Gray Code bằng bao nhiêu?
> 2. Mục đích chính của việc thiết kế Safe FSM là gì khi vận hành trong môi trường công nghiệp có nhiễu điện từ?
>
> *Đáp án gợi ý:*
> 1. Bằng đúng **1 bit** (chỉ một Flip-Flop đổi trạng thái tại mỗi bước chuyển liền kề).
> 2. Đảm bảo nếu nhiễu hoặc tia bức xạ làm lật bit đẩy FSM vào trạng thái thừa (*unreachable state*), mạch sẽ tự động phục hồi về trạng thái khởi đầu an toàn (ví dụ `S_IDLE`) thay vì bị treo vĩnh viễn.

---

## 7.5. Mô hình hóa Bộ nhớ Bán dẫn trong Verilog: ROM và Simple Dual-Port RAM

> **Mục tiêu:** Mô hình hóa bộ nhớ chỉ đọc ROM nạp từ tệp hex và bộ nhớ RAM hai cổng đơn giản (Simple Dual-Port RAM) chuẩn tổng hợp Block RAM.

Khi thiết kế vi xử lý, bộ đệm truyền thông hoặc bộ lọc số, mảng thanh ghi rời rạc dùng Flip-Flop sẽ chiếm quá nhiều tài nguyên khi kích thước vượt vài trăm bit. Trên **FPGA**, công cụ tổng hợp cung cấp hai tài nguyên nhớ chính:
- **Distributed LUT RAM:** Suy diễn từ các bảng tra cứu **LUT**, hỗ trợ **đọc bất đồng bộ (*Asynchronous Read*)** ngay trong chu kỳ hiện tại (`assign o_rdata = r_mem[i_raddr];`), phù hợp với các mảng nhỏ (khoảng vài trăm bit đến dưới $1\text{ Kbit}$, tùy dòng thiết bị).
- **Block RAM (`BRAM`):** Khối bộ nhớ SRAM cứng tích hợp sẵn trên chip **FPGA**, dung lượng mỗi khối tùy theo hãng sản xuất (ví dụ **AMD/Xilinx** dùng khối $18\text{ Kbit}$ – $36\text{ Kbit}$ `RAMB18/RAMB36`, còn **Intel/Altera** dùng khối **M20K** dung lượng $20\text{ Kbit}$), tiết kiệm phần lớn Flip-Flop và LUT nhưng **cần đọc đồng bộ (*Synchronous Read*)** theo cạnh xung nhịp `posedge i_clk` (ngõ ra trễ đúng 1 chu kỳ clock).

<p align="center"><img src="assets/ch07/fig07_04_memory_bram_and_sync_fifo.png" alt="So sánh đọc bất đồng bộ LUT RAM với đọc đồng bộ BRAM và cấu trúc Synchronous FIFO" width="780"/></p>
<p align="center"><em>Hình 7.4: Quy chuẩn suy diễn phần cứng <code>LUT RAM</code> vs <code>BRAM</code> và cơ chế dùng bit mở rộng MSB phân biệt Rỗng/Đầy trong <code>Synchronous FIFO</code>.</em></p>

#### Ví dụ 7.3: Mô hình hóa bộ nhớ ROM khởi tạo tệp hex, RAM hai cổng đồng bộ và bộ đệm FIFO con trỏ mở rộng MSB

Mã nguồn trong tệp `ex03_memory_rom_ram_fifo.v`.

### 7.5.1. Bộ nhớ chỉ đọc ROM nạp tệp Hex (`rom_sync_hex`)

Bộ nhớ ROM chuẩn tổng hợp đồng bộ 1 chu kỳ, nạp dữ liệu từ tệp `rom_init_ch07.hex`:

```verilog
module rom_sync_hex #(
    parameter integer DATA_W    = 8,
    parameter integer ADDR_W    = 3,
    parameter         INIT_FILE = "rom_init_ch07.hex"
)(
    input  wire              i_clk,
    input  wire              i_en,
    input  wire [ADDR_W-1:0] i_addr,
    output reg  [DATA_W-1:0] o_data
);
    localparam integer DEPTH = (1 << ADDR_W);
    reg [DATA_W-1:0] r_rom [0:DEPTH-1];

    initial begin
        $readmemh(INIT_FILE, r_rom); // Nap mo phong va khoi tao Bitstream tren FPGA (ASIC khong tong hop initial)
    end

    always @(posedge i_clk) begin
        if (i_en)
            o_data <= r_rom[i_addr]; // Đọc đồng bộ 1 nhịp -> suy diễn chuẩn Block RAM
    end
endmodule
```

### 7.5.2. Bộ nhớ RAM hai cổng đơn giản (`sdpram_sync`)

Module Simple Dual-Port RAM hỗ trợ ghi dữ liệu ở cổng A và đọc độc lập ở cổng B trong cùng một chu kỳ xung nhịp:

```verilog
module sdpram_sync #(
    parameter integer DATA_W = 8,
    parameter integer ADDR_W = 3
)(
    input  wire              i_clk,
    input  wire              i_we,
    input  wire [ADDR_W-1:0] i_waddr,
    input  wire [DATA_W-1:0] i_wdata,
    input  wire              i_re,
    input  wire [ADDR_W-1:0] i_raddr,
    output reg  [DATA_W-1:0] o_rdata
);
    localparam integer DEPTH = (1 << ADDR_W);
    reg [DATA_W-1:0] r_mem [0:DEPTH-1];

    always @(posedge i_clk) begin
        if (i_we) r_mem[i_waddr] <= i_wdata;
        if (i_re) o_rdata <= r_mem[i_raddr]; // Đọc đồng bộ: o_rdata trễ 1 nhịp sau i_re
    end
endmodule
```

> [!NOTE]
> **Góc Vi Mạch:**
> 1. **Khởi tạo `$readmemh` trên FPGA vs ASIC:** Tương tự Mục 5.1.2, khối `initial` chứa `$readmemh` chỉ được công cụ tổng hợp **FPGA** đọc để đóng gói dữ liệu khởi tạo bộ nhớ vào tệp Bitstream (và tệp `.hex` phải nằm trong đường dẫn dự án tổng hợp). Trên **ASIC**, `initial` / `$readmemh` **không tổng hợp được**; ROM trên ASIC phải được tạo bằng bộ sinh bộ nhớ (*Memory Compiler*) hoặc bảng tra tổ hợp `case`.
> 2. **Xung đột Đọc–Ghi đồng thời cùng địa chỉ (*Read-During-Write*):** Trong mô hình mô phỏng Verilog ở trên (dùng `<=`), nếu ghi và đọc cùng một địa chỉ ở cùng cạnh clock (`i_waddr == i_raddr` và `i_we = i_re = 1`), `o_rdata` trả về **giá trị CŨ** (*Read-Before-Write*). Tuy nhiên trên phần cứng Block RAM thật, kết quả này **phụ thuộc vào dòng chip và chế độ cấu hình** (có thể là *Old Data*, *New Data / Write-First*, hoặc *Don't-Care / bất định*). Do đó, nếu hệ thống bắt buộc cho phép đọc–ghi trùng địa chỉ, kỹ sư nên **viết thêm mạch rẽ tắt tường minh (*bypass / forwarding MUX*)** bên ngoài RAM thay vì dựa ngầm vào hành vi phần cứng của BRAM.

> [!TIP]
> **Ô Tự Kiểm Tra 7.5:**
> 1. Điểm khác biệt mấu chốt về thời gian đọc dữ liệu giữa Distributed LUT RAM và Block RAM (BRAM) là gì?
> 2. Lệnh `$readmemh` trong khối `initial` khác nhau thế nào giữa luồng tổng hợp FPGA và luồng thiết kế ASIC?
>
> *Đáp án gợi ý:*
> 1. **Distributed LUT RAM** hỗ trợ đọc bất đồng bộ (dữ liệu xuất ngay trong cùng chu kỳ theo địa chỉ), còn **Block RAM (BRAM)** yêu cầu đọc đồng bộ theo cạnh xung nhịp (`posedge i_clk`, độ trễ 1 chu kỳ).
> 2. Trên **FPGA**, công cụ tổng hợp hỗ trợ nạp dữ liệu từ `$readmemh` vào tệp bitstream để khởi tạo sẵn ROM/BRAM; trên **ASIC**, khối `initial` và `$readmemh` không tổng hợp được nên cần dùng Mask ROM cứng hoặc nạp qua bus cấu hình sau khi cấp nguồn.

---

## 7.6. Thiết kế Bộ đệm FIFO Đồng bộ (Synchronous FIFO) với Kỹ thuật Con trỏ Mở rộng MSB

> **Mục tiêu:** Cài đặt bộ đệm hàng đợi FIFO đồng bộ và áp dụng kỹ thuật mở rộng con trỏ thêm 1 bit MSB để phân biệt rạch ròi trạng thái Rỗng và Đầy.

Bộ đệm **FIFO (*First-In, First-Out*)** là thành phần không thể thiếu để phối ghép tốc độ giữa các khối xử lý không đồng tốc. Trong FIFO đồng bộ sâu $2^W$ ngăn (với `W = ADDR_W`), hai con trỏ ghi `r_wr_ptr` và đọc `r_rd_ptr` quay vòng liên tục từ $0$ đến $2^W - 1$.

Vấn đề nan giải xuất hiện: Khi `r_wr_ptr == r_rd_ptr`, làm sao phân biệt được bộ đệm đang **RỖNG** (chưa ghi gì hoặc đã đọc hết) hay đang **ĐẦY** (đã ghi tràn một vòng)?

### Kỹ thuật Con trỏ mở rộng $(W+1)$ bit

Để giải quyết bài toán này, **mở rộng mỗi con trỏ thêm 1 bit MSB** thành độ rộng $(W+1)$ bit (`[ADDR_W:0]`):
- Các bit thấp `[ADDR_W-1:0]` dùng làm địa chỉ truy xuất ô nhớ thực tế trong mảng RAM.
- Bit cao nhất `MSB` (`[ADDR_W]`) đóng vai trò đếm số vòng quay (*Wrap-around bit*).

```verilog
wire w_wr_accept = i_wr_en && !o_full;  // Chặn ghi khi FIFO đã đầy
wire w_rd_accept = i_rd_en && !o_empty; // Chặn đọc khi FIFO đang rỗng

// 1. Trạng thái RỖNG: Cả con trỏ ghi và đọc trùng nhau 100% (cùng chỉ số và cùng vòng quay)
assign o_empty    = (r_wr_ptr == r_rd_ptr);

// 2. Trạng thái ĐẦY: Cùng chỉ số địa chỉ nhưng bit MSB ngược nhau (con trỏ ghi đi trước 1 vòng)
assign o_full     = (r_wr_ptr[ADDR_W] != r_rd_ptr[ADDR_W]) &&
                    (r_wr_ptr[ADDR_W-1:0] == r_rd_ptr[ADDR_W-1:0]);

// 3. Giao diện báo ngược & xác nhận đọc (nối trực tiếp sang Valid/Ready ở Mục 7.8):
assign o_wr_ready = ~o_full;            // Phía phát chỉ gửi mới khi o_wr_ready == 1
// Trong always @(posedge i_clk): o_rvalid <= w_rd_accept; (khớp độ trễ đọc đồng bộ 1 chu kỳ của o_rdata)

// 4. Số phần tử hiện có trong FIFO (phép trừ số học không dấu modulo 2^(ADDR_W+1)):
assign o_count    = r_wr_ptr - r_rd_ptr;
```

<p align="center"><img src="assets/ch07/fig07_fifo_ptr_msb_logic.png" alt="Kỹ thuật con trỏ mở rộng (W+1) bit trong Synchronous FIFO" width="780"/></p>
<p align="center"><em>Cấu trúc thanh ghi con trỏ mở rộng <code>(W+1)</code> bit tách bit MSB đếm vòng quay khỏi địa chỉ RAM thực để xác định chính xác cờ <code>o_empty</code>, <code>o_full</code> và <code>o_count</code>.</em></p>

Nhờ phép trừ **số học không dấu modulo** $2^{W+1}$ (hai con trỏ là số nhị phân không dấu $(W+1)$ bit), biểu thức `r_wr_ptr - r_rd_ptr` luôn cho kết quả chính xác số phần tử đang nằm trong hàng đợi từ $0$ đến $2^W$ ngay cả khi con trỏ ghi vừa quay vòng vượt qua giá trị cực đại.

*Lưu ý về độ trễ đọc và giao diện `valid`/`ready`:* Trong `sync_fifo` (`ex03_memory_rom_ram_fifo.v`), `o_rdata` là ngõ ra **đọc đồng bộ có độ trễ đúng 1 chu kỳ** sau xung `i_rd_en` — vì vậy tín hiệu `o_rvalid` (chốt từ `w_rd_accept`) bật lên ở đúng chu kỳ `o_rdata` hợp lệ (và đó cũng là lý do FSM ở Mục 7.9 phải đi qua 2 nhịp `ST_POP → ST_LATCH`). Ở phía ghi, `o_wr_ready = ~o_full` báo ngược cho phía phát biết FIFO có nhận dữ liệu hay không để tránh bị nuốt mất gói tin khi đầy. *(Trong các hệ thống streaming hiệu năng cao, kỹ sư còn dùng chế độ **FWFT — First-Word Fall-Through**, trong đó phần tử đầu hàng đợi luôn hiện sẵn trên `o_rdata` với `o_valid = ~o_empty` để khớp 1-1 với giao thức `valid`/`ready` ở Mục 7.8.)*

> [!NOTE]
> **Góc Vi Mạch:**
> Trong thiết kế hàng đợi công nghiệp, nên bảo vệ an toàn (*Safe Guarding*) bằng hai tín hiệu nội bộ `w_wr_accept` và `w_rd_accept`. Điều này bảo đảm nếu phía phát kích hoạt `i_wr_en` khi FIFO đang đầy, dữ liệu cũ trong bộ đệm vẫn được bảo toàn nguyên vẹn và con trỏ không bị sai lệch.

> [!TIP]
> **Ô Tự Kiểm Tra 7.6:**
> 1. Tại sao con trỏ ghi và đọc trong Synchronous FIFO lại cần mở rộng thêm 1 bit có trọng số cao nhất (MSB)?
> 2. Khi con trỏ ghi là `4'b1010` và con trỏ đọc là `4'b0010` (với FIFO sâu 8 ngăn, $W = 3$), FIFO đang ở trạng thái nào và chứa bao nhiêu phần tử?
>
> *Đáp án gợi ý:*
> 1. Vì khi chỉ dùng $W$ bit địa chỉ, trạng thái **rỗng** và **đầy** đều có `wr_addr == rd_addr`; thêm 1 bit MSB (bit đếm vòng quay) giúp phân biệt rạch ròi: cùng MSB là **rỗng**, khác MSB là **đầy**, tận dụng đủ cả $2^W$ ô nhớ.
> 2. Hai con trỏ có 3 bit địa chỉ thấp giống nhau (`3'b010`) nhưng khác bit MSB (`1 != 0`) nên FIFO đang **ĐẦY (`o_full = 1`)** và chứa $4'\text{b}1010 - 4'\text{b}0010 = 8$ phần tử.

---

## 7.7. Kiến trúc Hệ thống FSMD: Phân tách Control Path và Datapath

> **Mục tiêu:** Giải thích và vận dụng mô hình kiến trúc chuẩn FSMD và nguyên tắc thiết kế phân tách giữa đường điều khiển (Control Path) và đường dữ liệu (Datapath).

Trong thiết kế hệ thống số thực thụ, ít khi chỉ có FSM thuần túy hoặc mạch tính toán thuần túy. Mô hình kinh điển cho nhiều bộ điều khiển ngoại vi và bộ tính toán tuần tự nhiều chu kỳ là **FSMD (*Finite State Machine with Datapath*)** *(trong khi các kiến trúc đường ống thông lượng cao — như trình bày ngay ở Mục 7.8 — sử dụng điều khiển phân tán theo từng tầng bằng giao thức `valid`/`ready`/`stall` thay vì một FSM tập trung duy nhất)*:
- **Control Path (*Đường điều khiển*):** Là một FSM tiếp nhận yêu cầu từ bên ngoài và đọc các **cờ trạng thái (`sts_*`)** từ Datapath, sau đó phát ra tập **tín hiệu điều khiển (`ctrl_*`)** (nạp thanh ghi, chọn MUX, cho phép đếm, kích hoạt tính toán).
- **Datapath (*Đường dữ liệu*):** Chứa toàn bộ phần tử xử lý dữ liệu (thanh ghi dữ liệu, ALU, bộ dịch, bộ đếm vòng lặp, mảng nhớ). Datapath **chỉ thực thi theo lệnh `ctrl_*`** mà không tự quyết định luồng điều khiển.

<p align="center"><img src="assets/ch07/fig07_fsmd_cp_dp_model.png" alt="Kiến trúc FSMD phân tách Control Path (FSM) và Datapath" width="780"/></p>
<p align="center"><em>Mô hình phân tách Control Path (FSM phát lệnh điều khiển <code>ctrl_*</code>) và Datapath (thực thi phép toán và phản hồi cờ trạng thái <code>sts_*</code>) trong kiến trúc FSMD.</em></p>

<p align="center"><img src="assets/ch07/fig07_05_fsmd_control_datapath_mcu.png" alt="Kiến trúc FSMD tách Control Path và Datapath cho hệ thống FIFO và MCU ALU Chương 7" width="780"/></p>
<p align="center"><em>Hình 7.5: Kiến trúc FSMD (Control Path + Datapath) tích hợp FIFO lệnh 8 ngăn và lõi MCU ALU Tuần tự quét 3 LED 7 đoạn từ Chương 6.</em></p>

### Bộ nhân tuần tự Shift-and-Add (`seq_mul_fsmd`)

Tệp `ex04_fsmd_mul_and_mcu_batch.v` minh họa bộ nhân tuần tự *Shift-and-Add* có giao diện cổng chính:

```verilog
module seq_mul_fsmd #(
    parameter integer WIDTH = 8
)(
    input  wire               i_clk, i_rst_n,
    input  wire               i_valid,    // Phia phat bao co toan hang hop le
    input  wire [WIDTH-1:0]   i_a, i_b,
    output reg                o_ready,    // =1 khi o ST_IDLE (san sang nhan cap moi)
    output reg                o_done,     // Xung 1 chu ky bao ket qua o_product san sang
    output reg  [2*WIDTH-1:0] o_product
);
```

- Thay vì tốn hàng trăm cổng logic cho bộ nhân tổ hợp lớn, mạch dùng bộ cộng nhỏ và dịch bit tuần hoàn qua `WIDTH` chu kỳ.
- Sử dụng giao thức bắt tay `i_valid && o_ready` ở đầu vào (chi tiết 3 luật giao thức xem ngay Mục 7.8), thực thi trong `ST_CALC` với tín hiệu điều khiển `ctrl_step`, và báo hoàn tất qua xung `o_done` đúng 1 chu kỳ.

> [!NOTE]
> **Góc Vi Mạch:**
> Việc phân tách rõ ràng giữa Control Path và Datapath giúp quy trình kiểm thử (Verification) và sửa lỗi trở nên dễ dàng hơn nhiều: các kỹ sư có thể mô phỏng và kiểm tra toàn bộ không gian trạng thái của FSM điều khiển mà không cần quan tâm đến độ rộng bus dữ liệu phức tạp của Datapath.

> [!TIP]
> **Ô Tự Kiểm Tra 7.7:**
> 1. Trong kiến trúc FSMD, tín hiệu nào đi từ Datapath sang Control Path và tín hiệu nào đi theo chiều ngược lại?
> 2. Bộ nhân tuần tự Shift-and-Add đánh đổi thông số gì (diện tích vs thời gian) so với bộ nhân tổ hợp thuần túy?
>
> *Đáp án gợi ý:*
> 1. Từ **Datapath → Control Path** là các **cờ trạng thái** (*Status Signals*, ví dụ `cnt == 0`, `bit_lsb`, `zero`); từ **Control Path → Datapath** là các **tín hiệu điều khiển** (*Control Signals*, ví dụ `load`, `shift_en`, `add_en`).
> 2. Bộ nhân tuần tự tiết kiệm mạnh **diện tích silicon** (chỉ dùng 1 bộ cộng + thanh ghi dịch) để đánh đổi lấy **thời gian thực thi dài hơn** (cần $W$ chu kỳ xung nhịp thay vì 1 chu kỳ).

---

## 7.8. Điều khiển Đường ống (Pipeline Control: Valid/Ready, Stall, Skid Buffer và Flush)

> **Mục tiêu:** Thiết kế được tầng đường ống có điều khiển lưu lượng chuẩn công nghiệp (`pipe_stage`, `skid_buffer`, `sideband_delay`); áp dụng giao thức bắt tay `valid`/`ready`, cơ chế xử lý áp ngược (*back-pressure*), xóa đường ống (*flush*) và hiểu cơ sở xung đột dữ liệu RAW.

Khi đã có nền tảng FSM, bộ đệm FIFO và FSMD ở các mục trước, phần này trình bày kỹ thuật cốt lõi giúp tăng tốc độ xử lý của vi mạch số hiện đại: **Đường ống (*Pipelining*) có cơ chế điều khiển lưu lượng**. Chèn thanh ghi giữa các khối tổ hợp chỉ mới là phần khung dữ liệu; để hệ thống hoạt động đúng khi phía phát ngừng gửi hoặc phía nhận bị nghẽn, cần phải xây dựng lớp **Điều khiển Đường ống (*Pipeline Control*)**.

### 7.8.1. Thông số Cơ bản: Độ trễ (*Latency*), Thông lượng (*Throughput*) và Chênh lệch Tầng
Xét một khối tính toán tổ hợp có tổng độ trễ $T_{\text{comb}}$ được chia thành $K$ tầng nối tiếp ngăn cách bởi thanh ghi đường ống, với độ trễ từng tầng là $T_1, T_2, \dots, T_K$:
- **Tần số hoạt động cực đại** ($f_{\max}$): Bị giới hạn bởi **tầng chậm nhất** trong đường ống:

$$
T_{\text{clk,min}} = \max_{1 \le i \le K}(T_i) + T_{\text{cq}} + T_{\text{setup}}, \qquad f_{\max} = \frac{1}{T_{\text{clk,min}}}
$$

  Do đó, nếu các tầng mất cân bằng (chẳng hạn $T_1 = 8\text{ ns}, T_2 = 2\text{ ns}$), tần số chỉ tăng theo tầng chậm nhất chứ không tăng gấp đôi.
- **Độ trễ (*Latency*):** Số chu kỳ xung nhịp kể từ lúc một gói dữ liệu đi vào tầng đầu tiên cho tới khi kết quả của chính gói đó xuất hiện ở ngõ ra cuối cùng ($L = K$ chu kỳ khi không bị nghẽn).
- **Thông lượng (*Throughput*):** Số gói dữ liệu hoàn thành trên mỗi chu kỳ xung nhịp ở trạng thái ổn định (*Steady State*). Đường ống không nghẽn đạt thông lượng lý tưởng **1 gói/chu kỳ** (gấp $K$ lần xử lý không đường ống nếu các tầng cân bằng).
- **Thời gian nạp (*Fill Time*) và xả (*Drain Time*):** Để xử lý một lô $N$ gói dữ liệu liên tiếp qua đường ống $K$ tầng, tổng số chu kỳ cần thiết là $N + K - 1$ (tốn $K - 1$ chu kỳ nạp đầy đường ống trước khi gói đầu tiên ra ngoài).

### 7.8.2. Kỷ luật Reset trong Đường ống: Chỉ Reset bit `valid`, không Reset Dữ liệu
Một quy tắc chuẩn trong thiết kế ASIC và FPGA cho đường ống rộng (32, 64, 512 bit):
- **Chỉ nối tín hiệu Reset vào bit điều khiển `o_valid` (đưa về `1'b0`)**, **không nối Reset vào thanh ghi dữ liệu `o_data`**.
- **Lý do vật lý:** Khi `o_valid == 0`, nội dung đang nằm trong `o_data` hoàn toàn vô nghĩa và không được tầng kế tiếp sử dụng. Bỏ Reset khỏi hàng trăm Flip-Flop dữ liệu giúp giảm đáng kể diện tích cell, giảm tải quạt ra (*fan-out*) của mạng Reset và tiết kiệm công suất động.
- **Kỷ luật Testbench:** Trong mô phỏng, `o_data` có thể mang giá trị `x` trước khi gói đầu tiên đi tới tầng đó; vì vậy Testbench **chỉ được phép so sánh `o_data` khi `o_valid === 1'b1`**.

### 7.8.3. Từ Stall bằng Enable chung đến Bắt tay `valid`/`ready`
Cách điều khiển đơn giản nhất là kéo chung một tín hiệu **Global Stall / Enable** (`i_en`) đến tất cả các tầng thanh ghi: khi phía nhận bận, toàn bộ đường ống đồng loạt dừng lại. Nhược điểm là khi đường ống có các **bong bóng rỗng (*Bubble*, tầng có `valid = 0`)**, Global Stall vẫn đóng băng cả những tầng phía trước dù chúng hoàn toàn có thể dịch tiếp để lấp đầy chỗ trống.

Để khắc phục, chuẩn công nghiệp (AXI-Stream, Avalon-ST) sử dụng **Giao thức Bắt tay `valid`/`ready` (*Valid/Ready Handshake*)** giữa hai tầng liền kề với **3 luật bất biến**:
1. **Điều kiện chuyển giao (*Transfer / Fire*):** Một gói dữ liệu chỉ thực sự được chuyển từ tầng phát sang tầng nhận tại cạnh lên `posedge i_clk` khi và chỉ khi **`valid == 1` và `ready == 1`**.
2. **Bất biến ổn định khi bị nghẽn (*Stability under Stall*):** Một khi phía phát đã dựng `valid == 1` nhưng phía nhận đang báo bận (`ready == 0`), phía phát **bắt buộc phải giữ nguyên `valid == 1` và giữ nguyên giá trị `data` không đổi** cho đến khi quan sát thấy `ready == 1` tại cạnh lên xung nhịp.
3. **Cấm phụ thuộc tổ hợp từ `ready` lên `valid`:** Tín hiệu `valid` của tầng phát **không được phụ thuộc tổ hợp vào `ready`** từ phía nhận (nếu cả hai cùng đợi nhau theo mạch tổ hợp sẽ sinh **vòng lặp tổ hợp** hoặc **bế tắc — *Deadlock***).

Dưới đây là mã mẫu chuẩn tổng hợp cho một tầng đường ống `pipe_stage` tuân thủ nghiêm ngặt cả 3 luật (nằm trong `src/ch07/ex05_pipeline_control.v`):

```verilog
`timescale 1ns/1ps
`default_nettype none

module pipe_stage #(
    parameter integer W = 8
) (
    input  wire         i_clk,
    input  wire         i_rst_n,
    input  wire         i_flush,
    input  wire         i_valid,
    output wire         o_ready,
    input  wire [W-1:0] i_data,
    output reg          o_valid,
    input  wire         i_ready,
    output reg  [W-1:0] o_data
);
    // Nhan du lieu moi khi tang dang trong (~o_valid) hoac tang sau dang rut (i_ready)
    assign o_ready = (~o_valid) | i_ready;

    always @(posedge i_clk or negedge i_rst_n) begin
        if (!i_rst_n)     o_valid <= 1'b0;   // Chi reset bit valid
        else if (i_flush) o_valid <= 1'b0;   // Xoa goi dang bay khi flush
        else if (o_ready) o_valid <= i_valid;
    end

    always @(posedge i_clk) begin
        if (o_ready && i_valid)
            o_data <= i_data;                // Thanh ghi du lieu khong can reset
    end
endmodule

`default_nettype wire
```

Lưu ý biểu thức `assign o_ready = (~o_valid) | i_ready;`: nếu tầng hiện tại đang trống (`o_valid == 0`, tức đang chứa *Bubble*), nó vẫn mở `o_ready = 1` để nhận gói mới ngay cả khi phía sau đang nghẽn (`i_ready == 0`), giúp tự động nén bỏ các khoảng trống trong đường ống.

### 7.8.4. Lan truyền Áp ngược (*Back-Pressure*) và Giải pháp Bộ đệm Trượt (*Skid Buffer*) *(Nâng cao — Đọc thêm)*
Khi ghép nối tiếp $K$ tầng `pipe_stage`, đường dữ liệu và đường `valid` đã được cắt bởi Flip-Flop ở mỗi tầng, nhưng hãy nhìn đường phản hồi áp ngược (`ready`):

$$
\mathrm{ready}_1 = \overline{\mathrm{valid}_1} \lor \bigl(\overline{\mathrm{valid}_2} \lor (\dots \lor \mathrm{ready}_{\text{in}})\bigr)
$$

Tín hiệu `ready` đi **xuyên tổ hợp ngược qua toàn bộ** $K$ **tầng** trong cùng một chu kỳ! Khi $K$ lớn, chính chuỗi cổng OR của đường `ready` trở thành đường tới hạn mới bóp nghẹt $f_{\max}$.

Giải pháp chuẩn công nghiệp là chèn một tầng **Bộ đệm Trượt (*Skid Buffer* — bộ đệm 2 ô nhớ)** tại các điểm cần cắt đường tổ hợp `ready`:
- Gồm hai ô thanh ghi: **ô chính (`r_main_valid`, `r_main_data`)** nối thẳng ra `o_valid`/`o_data`, và **ô phụ trượt (`r_skid_valid`, `r_skid_data`)** làm vùng đệm dự phòng.
- Ngõ ra `o_ready` được nối trực tiếp từ thanh ghi: **`assign o_ready = ~r_skid_valid;`** — hoàn toàn không có đường tổ hợp nào nối từ `i_ready` sang `o_ready`.
- Khi phía sau đột ngột kéo `i_ready = 0` trong lúc `o_ready` vẫn đang bằng `1` (do đã chốt từ chu kỳ trước), gói dữ liệu đang trượt vào ở chu kỳ đó sẽ được hứng an toàn vào ô `r_skid`, đồng thời chu kỳ kế tiếp `o_ready` hạ xuống `0` để báo phía trước dừng lại. Khi phía sau mở `i_ready = 1` trở lại, ô `r_skid` được đẩy lên ô `r_main` đúng thứ tự mà không mất gói, không trùng gói và vẫn duy trì thông lượng 1 gói/chu kỳ.

<p align="center"><img src="assets/ch07/fig07_pipeline_3stage_skid.png" alt="Kiến trúc đường ống 3 tầng mcu_alu_pipe3_ctrl có điều khiển Valid/Ready, Skid Buffer và Flush" width="780"/></p>
<p align="center"><em>Kiến trúc đường ống 3 tầng <code>mcu_alu_pipe3_ctrl</code> (Ví dụ 7.5): đường dữ liệu xuôi qua 2 tầng <code>pipe_stage</code> + 1 tầng <code>skid_buffer</code> cắt đứt đường tổ hợp áp ngược <code>ready</code>, cùng đường điều khiển xóa đồng bộ <code>i_flush</code>.</em></p>

### 7.8.5. Xóa Đường ống (*Flush*), Bong bóng (*Bubble*) và Căn thời gian Tín hiệu đi kèm (*Sideband Alignment*) *(Nâng cao — Đọc thêm)*
- **Flush (*Xóa đường ống*):** Khi hệ thống cần hủy bỏ các phép tính đang bay trong đường ống (ví dụ CPU dự đoán sai nhánh rẽ hoặc có lệnh ngắt khẩn cấp), tín hiệu `i_flush = 1` lập tức xóa đồng bộ toàn bộ các bit `o_valid` (và `r_main_valid`/`r_skid_valid` trong `skid_buffer`) về `0` tại cạnh lên xung nhịp kế tiếp. Dữ liệu cũ tự động trở thành vô hiệu mà không cần xóa thanh ghi dữ liệu.
- **Bubble (*Bong bóng*):** Là một tầng trống (`o_valid = 0`) xuất hiện tự nhiên khi nguồn phát tạm ngưng gửi dữ liệu (`i_valid = 0`) hoặc do chèn một nhịp nghỉ để giải quyết phụ thuộc dữ liệu.
- **Căn thời gian Tín hiệu đi kèm (*Sideband Timing Alignment*):** Các tín hiệu phụ trợ không đi qua khối tính toán (như mã nhận diện gói `tag`, cờ chế độ `bcd_mode`, địa chỉ thanh ghi đích) phải được đưa qua đúng số tầng thanh ghi song song với Datapath (hoặc đóng gói chung vào bus `i_data` của `pipe_stage`, hoặc đi qua module `sideband_delay #(W, DEPTH)` dùng chung tín hiệu Enable/Stall) để tới ngõ ra khớp chính xác cùng một chu kỳ với kết quả tính toán.

### 7.8.6. Đọc thêm (Tùy chọn): Xung đột Dữ liệu RAW, Stall và Forwarding trong CPU 3 tầng
Trong một bộ xử lý 3 tầng cơ bản (**Tầng 1: Lấy & Giải mã lệnh `IF/ID`** → **Tầng 2: Thực thi `EX`** → **Tầng 3: Ghi thanh ghi `WB`**), xét hai lệnh kế tiếp nhau:
1. Lệnh 1: `ADD R1, R2, R3` (ghi kết quả vào `R1` ở cuối tầng `WB`).
2. Lệnh 2: `SUB R4, R1, R5` (cần đọc giá trị mới của `R1` ngay ở tầng `EX`).

Do lệnh 2 đọc `R1` trước khi lệnh 1 kịp ghi xong vào Register File, hiện tượng này gọi là **Xung đột Dữ liệu RAW (*Read-After-Write Hazard*)**. Có hai kỹ thuật phần cứng kinh điển để giải quyết:
- **Chèn nhịp dừng (*Stall / Bubble Insertion*):** Khối phát hiện xung đột so sánh địa chỉ đích `rd` của lệnh trước với địa chỉ nguồn `rs1/rs2` của lệnh sau; nếu trùng, giữ nguyên PC và tầng `IF/ID` trong 1 chu kỳ đồng thời bơm một *Bubble* (`valid = 0`) vào tầng `EX`. Đơn giản về phần cứng nhưng làm giảm thông lượng (mất 1 chu kỳ).
- **Chuyển tiếp dữ liệu (*Forwarding / Bypassing*):** Nối thẳng một đường dây tắt từ ngõ ra thanh ghi `EX/WB` quay ngược về bộ MUX chọn toán hạng ở đầu vào ALU của tầng `EX`. Lệnh 2 nhận ngay giá trị `R1` mới nhất mà không cần dừng đường ống, giữ nguyên thông lượng 1 lệnh/chu kỳ.

#### Ví dụ 7.5: Kiểm chứng Đường ống 3 tầng MCU ALU có Valid/Ready, Skid Buffer và Flush bằng Scoreboard

> **Kiến thức cần có trước:** Mô hình kiểm chứng **Scoreboard theo độ trễ** và **BFM Back-Pressure** trong Ví dụ 7.5 được trình bày chi tiết tại **Chương 8, Mục 8.6.1** (người học có thể đọc lướt ý tưởng tại đây và quay lại sau khi học Chương 8).

Tệp `src/ch07/ex05_pipeline_control.v` cài đặt đầy đủ 4 khối `pipe_stage`, `skid_buffer`, `sideband_delay` và đường ống 3 tầng `mcu_alu_pipe3_ctrl`. Testbench `tb_ex05_pipeline_control.v` tích hợp **Scoreboard dạng hàng đợi FIFO tham chiếu**, phát ngẫu nhiên đồng thời cả `i_valid` lẫn áp ngược `i_ready` (~50% chu kỳ làm việc), tự động kiểm tra:
- Bất biến ổn định khi bị nghẽn (`o_valid && !i_ready` thì chu kỳ sau `o_valid`, `o_tag`, `o_res` giữ nguyên không đổi).
- Không mất gói, không trùng gói, đúng thứ tự qua 80 giao dịch ngẫu nhiên.
- Cơ chế `i_flush` xóa sạch 2 gói đang nghẽn trong đường ống và phục hồi truyền nhận bình thường sau đó.

Kết quả thực thi trên ModelSim (`Errors: 0, Warnings: 0`):
```text
# PASS: ex05_pipeline_control verified cleanly (tx=79, rx=77, 0 Errors).
```
*(Trong đó 73 gói ở Pha 1 đi ra đủ 73 gói, 2 gói đang bay bị `i_flush` xóa sạch ở Pha 2 và 4 gói hậu-Flush đi ra đủ 4 gói: $73 + 4 = 77$.)*

> [!NOTE]
> **Góc Vi Mạch:**
> Khi nối các tầng đường ống dài trong SoC, kỹ sư cần chạy phân tích định thời tĩnh (STA) cho cả đường đi xuôi (`data`/`valid`) lẫn đường đi ngược (`ready`). Ví dụ minh họa: chèn 1 tầng `skid_buffer` sau mỗi 2–4 tầng `pipe_stage` (số tầng cụ thể giữa hai `skid_buffer` phụ thuộc tần số mục tiêu và kết quả STA) giúp vừa cắt đường tổ hợp `ready`, vừa tránh tốn gấp đôi thanh ghi ở mọi tầng.

> [!TIP]
> **Ô Tự Kiểm Tra 7.8:**
> 1. Tại sao trong `pipe_stage`, nhánh `if (!i_rst_n)` chỉ đưa `o_valid <= 1'b0` mà không đặt `o_data <= 0`?
> 2. Điểm khác biệt cốt lõi về đường định thời giữa `pipe_stage` và `skid_buffer` đối với tín hiệu `o_ready` là gì?
>
> *Đáp án gợi ý:*
> 1. Vì khi `o_valid = 0`, tầng hạ lưu và Testbench đều bỏ qua `o_data`; không kéo mạng Reset tới toàn bộ hàng trăm Flip-Flop dữ liệu giúp giảm diện tích, giảm tải fan-out cây Reset và thuận lợi cho định thời.
> 2. Ở `pipe_stage`, `o_ready = ~o_valid | i_ready` tạo **đường tổ hợp xuyên ngược** qua nhiều tầng (làm giảm $f_{\max}$ khi đường ống dài); còn `skid_buffer` xuất `o_in_ready` trực tiếp từ Flip-Flop (`~r_skid_valid`), cắt đứt đường tổ hợp áp ngược mà vẫn giữ thông lượng 1 gói/chu kỳ.

---

## 7.9. Ví dụ Thiết kế Tổng hợp: Hệ thống Xử lý Lệnh Theo Lô FIFO + FSMD + MCU ALU Quét 3 LED 7 đoạn

> **Mục tiêu:** Tích hợp toàn diện các khối từ Chương 5, 6 và 7 thành một hệ thống xử lý lệnh theo lô hoàn chỉnh gồm FIFO hàng đợi, FSMD điều khiển và bộ hiển thị LED quét.

Để hoàn thiện kiến trúc vi mạch đồng bộ, tệp `ex04_fsmd_mul_and_mcu_batch.v` nâng cấp toàn diện hệ thống:

#### Ví dụ 7.4: Thiết kế hệ thống FSMD gồm bộ nhân tuần tự shift-and-add và hệ thống xử lý lệnh theo lô MCU ALU kèm bộ đệm FIFO

1. **Bộ đệm hàng đợi `sync_fifo` (12-bit, sâu 8 ngăn):** Tiếp nhận hàng loạt gói lệnh `{i_bcd_mode, i_op[2:0], i_a[3:0], i_b[3:0]}` từ môi trường ngoài bất cứ khi nào bộ đệm chưa đầy (`!o_fifo_full`).
2. **Khối Control Path FSMD 4 trạng thái (`ST_IDLE → ST_POP → ST_LATCH → ST_HOLD`):**
   - Tự động thăm dò trạng thái hàng đợi: khi `!o_fifo_empty`, FSM chuyển sang `ST_POP` phát xung `ctrl_fifo_rd` để rút 1 lệnh ra.
   - Tại `ST_LATCH`, phát xung `ctrl_alu_valid` kích hoạt chốt kết quả tính toán vào tầng thanh ghi ngõ ra của khối MCU ALU.
   - Tại `ST_HOLD`, hệ thống duy trì kết quả trên màn hình LED 7 đoạn trong đúng `HOLD_CYCLES` chu kỳ trước khi rút lệnh kế tiếp. Về bản chất điều khiển lưu lượng (Mục 7.8), `ST_HOLD` chính là mô hình **áp ngược / nghẽn phía nhận (*downstream back-pressure / stall*)**: khối hiển thị chậm giữ chặt phía sau khiến FIFO phải lưu đệm các gói lệnh đến nhanh ở phía trước.
3. **Datapath kế thừa từ Chương 5 và Chương 6:** Sử dụng lại toàn bộ module `mcu_alu_seq_scan_top` điều khiển bus quét 3 LED 7 đoạn (`o_seg_scan[6:0]`, `o_digit_sel[2:0]`), hỗ trợ đầy đủ chế độ Hex và BCD thập phân (gồm thông báo lỗi `"Err"` khi chia cho 0).

Trong Testbench `tb_ex04_fsmd_mul_and_mcu_batch.v`, Testbench nạp liên tiếp 4 gói lệnh vào FIFO, kích hoạt máy FSMD tự động xử lý và quan sát số đếm `o_fifo_count` rút dần từ 4 về 0, đối chiếu kết quả từng nhịp hiển thị với độ chính xác.

> [!NOTE]
> **Góc Vi Mạch:**
> Kiến trúc này mô phỏng sát thực tế cơ chế làm việc của hàng đợi lệnh (Instruction Queue) và bộ giải mã trong các lõi xử lý RISC: phần mềm có thể ghi nhanh các lệnh vào bộ đệm, sau đó phần cứng tự động rút từng lệnh ra thực thi tuần tự mà không làm nghẽn kênh truyền dữ liệu chính.

> [!TIP]
> **Ô Tự Kiểm Tra 7.9:**
> 1. Trạng thái `ST_HOLD` trong Control Path của hệ thống xử lý lệnh theo lô đóng vai trò gì về cả mặt hiển thị lẫn mặt điều khiển lưu lượng (*back-pressure*)?
> 2. Khi FIFO đang rỗng (`o_fifo_empty = 1`), FSM Control Path sẽ dừng ở trạng thái nào?
>
> *Đáp án gợi ý:*
> 1. Về hiển thị, `ST_HOLD` giữ ổn định kết quả ALU trên 3 LED 7 đoạn đủ `HOLD_CYCLES` để mắt người quan sát; về điều khiển lưu lượng, `ST_HOLD` đóng vai trò **phía nhận bị nghẽn (*back-pressure*)** tạm dừng rút lệnh mới khỏi FIFO cho đến khi hiển thị xong.
> 2. Khi `o_fifo_empty = 1`, FSM chờ ở trạng thái khởi đầu **`ST_IDLE`** cho đến khi có gói lệnh mới được ghi vào FIFO.

---

## 7.10. Kiểm chứng trọn bộ Chương 7 trên ModelSim

Mở **ModelSim** → `File → Change Directory` trỏ vào thư mục `01 - Projects/chinh-sua-giao-trinh-verilog/src/ch07` và thực thi:

```tcl
do run_all_ch07.do
```

Kịch bản `run_all_ch07.do` tự động biên dịch nghiêm ngặt `vlog -vlog01compat -lint` (bao gồm liên kết mã nguồn liên chương từ `../ch05/` và `../ch06/`) và chạy lần lượt 5 Testbench `tb_ex01`–`tb_ex05`:

```text
# vlog -vlog01compat -lint ex01_fsm_mealy_moore_101.v tb_ex01_fsm_mealy_moore_101.v
# Errors: 0, Warnings: 0
# vlog -vlog01compat -lint ex02_state_encoding_and_traffic.v tb_ex02_state_encoding_and_traffic.v
# Errors: 0, Warnings: 0
# vlog -vlog01compat -lint ex03_memory_rom_ram_fifo.v tb_ex03_memory_rom_ram_fifo.v
# Errors: 0, Warnings: 0
# vlog -vlog01compat -lint ../ch05/ex03_four_loops_and_bcd.v ../ch05/ex04_behav_compare_and_mcu_alu_bcd.v ../ch06/ex03_reset_shift_counter_edge.v ../ch06/ex04_seq_mcu_alu_mux7seg.v ex03_memory_rom_ram_fifo.v ex04_fsmd_mul_and_mcu_batch.v tb_ex04_fsmd_mul_and_mcu_batch.v
# Errors: 0, Warnings: 0
# vlog -vlog01compat -lint ex05_pipeline_control.v tb_ex05_pipeline_control.v
# Errors: 0, Warnings: 0
# PASS: ex01_fsm_mealy_moore_101 verified cleanly (0 Errors).
# PASS: ex02_state_encoding_and_traffic verified cleanly (0 Errors).
# PASS: ex03_memory_rom_ram_fifo verified cleanly (0 Errors).
# PASS: ex04_fsmd_mul_and_mcu_batch verified cleanly (0 Errors).
# PASS: ex05_pipeline_control verified cleanly (tx=79, rx=77, 0 Errors).
```


### Tóm tắt Chương 7 & Nguyên tắc Cốt lõi

- **Kiến trúc FSM chuẩn tổng hợp:** Tách bạch ba khối (*Thanh ghi trạng thái*, *Logic trạng thái kế tiếp*, *Logic ngõ ra*) theo phong cách 2-Always hoặc 3-Always; luôn gán mặc định đầu khối tổ hợp và có nhánh `default` để tránh Latch và hỗ trợ Safe FSM.
- **Mealy vs Moore & Registered Output:** Mealy phản ứng nhanh hơn 1 chu kỳ nhưng dễ lọt nhiễu từ ngõ vào; chốt ngõ ra qua Flip-Flop (*Registered Output*) chặn glitch giữa chu kỳ và tách đường tới hạn sang khối sau.
- **Chọn mã hóa trạng thái theo đích phần cứng:** Binary tiết kiệm Flip-Flop, One-Hot thường đạt $f_{\max}$ tốt trên FPGA, Gray Code đổi đúng 1 bit giữa hai trạng thái kề nhau.
- **Bộ nhớ chuẩn tổng hợp:** Khối nhớ lớn nên dùng đọc đồng bộ để suy diễn Block RAM (BRAM); hành vi đọc-khi-ghi phụ thuộc thiết bị nên cần logic bypass tường minh khi có yêu cầu chặt chẽ.
- **FIFO đồng bộ con trỏ** $(W+1)$ **bit:** Mở rộng 1 bit MSB giúp phân biệt rỗng/đầy gọn nhẹ và tận dụng trọn vẹn $2^W$ ô nhớ; bổ sung giao diện `o_ready`/`o_rvalid` để ghép nối chuẩn với đường ống.
- **Tách FSMD và Điều khiển đường ống:** FSMD phân tách *Control Path* và *Datapath*; đường ống tuân thủ ba luật bắt tay `valid`/`ready`, chỉ Reset bit `valid`, dùng `skid_buffer` để cắt đường tổ hợp áp ngược và dùng `i_flush` để hủy gói khi cần.

### Bảng Kế thừa IP Chương 7

| Hạng mục | Tệp / Module cốt lõi | Vai trò trong chuỗi kế thừa toàn giáo trình |
| :--- | :--- | :--- |
| **Kế thừa từ chương trước** | `ex03_four_loops_and_bcd.v` (Chương 5), `ex03_reset_shift_counter_edge.v` & `ex04_seq_mcu_alu_mux7seg.v` (Chương 6) | Kết nối bộ đếm `tick` và lõi MCU ALU quét LED vào kiến trúc xử lý lệnh theo lô có bộ đệm FIFO |
| **Xây dựng tại Chương 7** | `ex01_fsm_mealy_moore_101.v`, `ex02_state_encoding_and_traffic.v`, `ex03_memory_rom_ram_fifo.v` (`sync_fifo`), `ex04_fsmd_mul_and_mcu_batch.v`, `ex05_pipeline_control.v` (`pipe_stage`, `skid_buffer`, `sideband_delay`) | Xây dựng hoàn chỉnh thư viện FSM, RAM/ROM/FIFO đồng bộ, FSMD xử lý theo lô và bộ khung điều khiển đường ống `valid`/`ready` + `flush` |
| **Tái sử dụng ở chương sau** | `sync_fifo`, `pipe_stage`, `skid_buffer`, `fsm_101_moore` | Kiểm chứng tự động bằng Scoreboard độ trễ / BFM ở **Chương 8**; mở rộng sang Pipelining STA, Async FIFO và chuyển đổi SystemVerilog ở **Chương 9** |

---

> **Học liệu đi kèm Chương 7:**  
> - **Bài tập chương:** [`Bai_Tap/Bai_Tap_Chuong_07.md`](../Bai_Tap/Bai_Tap_Chuong_07.md)  
> - **Slide bài giảng:** [`Slide_Chuong_07_May_Trang_Thai_Bo_Nho_Va_FSMD.pptx`](../Slide_Bai_Giang/Slide_Chuong_07_May_Trang_Thai_Bo_Nho_Va_FSMD.pptx) · [Bản Markdown](../Slide_Bai_Giang/Slide_Chuong_07_May_Trang_Thai_Bo_Nho_Va_FSMD.md)
