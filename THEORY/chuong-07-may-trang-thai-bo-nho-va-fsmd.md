# Chương 7. Máy Trạng thái Hữu hạn (FSM), Mô hình hóa Bộ nhớ và Kiến trúc FSMD

> **Mục tiêu Chương 7:** Sau khi hoàn thành chương này, người học có thể:
> 1. Cấu trúc chuẩn tổng hợp của **Máy trạng thái hữu hạn (FSM — *Finite State Machine*)** theo phong cách **2-Always** và **3-Always** trong **Verilog-2001/2005**; tách bạch ba khối (*Thanh ghi trạng thái*, *Logic trạng thái kế tiếp*, *Logic ngõ ra*) và loại bỏ **Latch ngoài ý muốn**.
> 2. Sự khác biệt về bản chất phần cứng và giản đồ thời gian giữa **Mealy FSM** và **Moore FSM**; kỹ thuật **Chốt ngõ ra qua thanh ghi (*Registered Output FSM*)** để chặn xung nhiễu (*Glitch*) giữa các cạnh clock và tách đường tới hạn ra khỏi khối phía sau.
> 3. Ba phương án mã hóa trạng thái (**Binary**, **Gray Code**, **One-Hot**) cùng quy tắc thiết kế **Safe FSM** để tự động khôi phục khi rơi vào trạng thái không sử dụng (*Unreachable States*).
> 4. Kỹ thuật mô hình hóa **Bộ nhớ (*Memory Modeling*)** chuẩn tổng hợp (**ROM**, **Simple Dual-Port RAM** phân biệt *Distributed LUT RAM* với *Block RAM*) và **Bộ đệm FIFO Đồng bộ (*Synchronous FIFO*)** sử dụng con trỏ mở rộng 1 bit **MSB**.
> 5. Kiến trúc hệ thống **FSMD (*Finite State Machine with Datapath*)**: tách bạch **Control Path** và **Datapath**, cài đặt bộ nhân tuần tự `valid`–`ready` và nâng cấp **Hệ thống Xử lý Lệnh Theo Lô MCU ALU + FIFO 8 ngăn + Quét 3 LED 7 đoạn**.
> 6. Thiết kế và kiểm chứng **Điều khiển Đường ống (*Pipeline Control*)**: phân biệt độ trễ (*Latency*) và thông lượng (*Throughput*), kỷ luật chỉ Reset bit `valid`, giao thức bắt tay `valid`/`ready`, giải pháp **Skid Buffer** cắt đường tổ hợp áp ngược (*back-pressure*), cơ chế **Flush/Bubble**, căn thời gian tín hiệu đi kèm (*Sideband Alignment*) và kiểm chứng bằng Scoreboard tự động đạt `0 Errors, 0 Warnings` trên **ModelSim**.


> **Thời lượng dự kiến:** **7 giờ lên lớp / 14 giờ tự học** *(trong khung 40 giờ lý thuyết toàn học phần — phân bổ: FSM 2 giờ, Memory/FIFO 2 giờ, FSMD 2 giờ, Pipeline cơ bản 1 giờ giới thiệu; Pipeline nâng cao Mục 7.8.4–7.8.6 tự học / đọc thêm)*.
---

## 7.1. Kiến trúc FSM chuẩn Tổng hợp: Phân tích Ba khối Chức năng và Phong cách 2-Always vs 3-Always

> **Mục tiêu:** Hiểu rõ cấu trúc 3 khối chức năng phần cứng của FSM, thiết kế FSM theo quy trình 8 bước từ đặc tả đến RTL và vận dụng phong cách viết 2-Always và 3-Always chống sinh Latch ngoài ý muốn.

**Quy trình 8 bước thiết kế FSM trước khi viết mã RTL:** (1) Đọc đặc tả → (2) Xác định các trạng thái → (3) Xác định điều kiện chuyển trạng thái → (4) Xác định tín hiệu đầu ra → (5) Vẽ sơ đồ trạng thái → (6) Lập bảng chuyển trạng thái → (7) Viết mã RTL → (8) Kiểm chứng mô phỏng. *(Lưu ý: Khi phân biệt **Mealy** và **Moore** ở Mục 7.2, điểm khác nhau bản chất là **nguồn phụ thuộc của đầu ra** — Moore chỉ phụ thuộc trạng thái hiện tại, Mealy phụ thuộc cả trạng thái hiện tại lẫn ngõ vào — chứ không chỉ khác nhau ở số lượng trạng thái hay độ trễ.)*

Ở Chương 6, đã làm quen với Flip-Flop, thanh ghi dịch và bộ đếm. Tuy nhiên, khi một hệ thống số phải thực hiện chuỗi bước điều khiển phức tạp (như giải mã giao thức truyền tin, điều phối đọc/ghi bộ nhớ hoặc phân chia thời gian chạy nhiều khối tính toán), cần đến **Máy trạng thái hữu hạn (FSM — *Finite State Machine*)**.

Trong thiết kế RTL, một hệ thống FSM đồng bộ thường được phân tích thành **ba chức năng chính** (đây là cách phân chia về mặt chức năng giúp tổ chức mã nguồn rõ ràng, không bắt buộc mỗi chức năng phải tương ứng với một khối `always` riêng biệt hay cấu trúc phần cứng tách rời sau tổng hợp):
1. **Khối Logic trạng thái kế tiếp (*Next-State Logic*):** Mạch tổ hợp (`always @(*)`, dùng phép gán `=`) căn cứ vào trạng thái hiện tại `r_state` và các tín hiệu đầu vào để tính trạng thái tiếp theo `r_next_state`.
2. **Khối Thanh ghi trạng thái (*State Register*):** Hàng Flip-Flop đồng bộ (`always @(posedge i_clk ...)`, dùng phép gán `<=`) lưu giữ `r_state` và đưa về trạng thái khởi đầu khi có tín hiệu Reset.
3. **Khối Logic ngõ ra (*Output Logic*):** Mạch tổ hợp (`always @(*)`) hoặc mạch tuần tự có thanh ghi (*Registered Output*) tạo ra các tín hiệu điều khiển gửi ra ngoại vi hoặc gửi tới Datapath.

<p align="center"><img src="../assets/ch07/fig07_fsm_3block_arch.png" alt="Kiến trúc phần cứng 3 khối của Máy trạng thái hữu hạn (FSM)" width="780"/></p>
<p align="center"><em>Sơ đồ cấu trúc phần cứng 3 khối của FSM đồng bộ chuẩn tổng hợp (phân biệt rõ nhánh ngõ ra Moore và đường tổ hợp trực tiếp của nhánh Mealy).</em></p>

<p align="center"><img src="../assets/ch07/fig07_01_fsm_2always_3always_arch.png" alt="Kiến trúc phần cứng 3 khối của FSM và so sánh phong cách 2-Always với 3-Always" width="780"/></p>
<p align="center"><em>Hình 7.1: Mô hình ba chức năng của FSM đồng bộ và đối chiếu phong cách tổ chức mã RTL <code>2-Always</code> với <code>3-Always</code> (cả hai đều mô tả cùng một bản chất FSM, chỉ khác cách nhóm các khối <code>always</code>).</em></p>

Trong thiết kế vi mạch, tồn tại hai phong cách viết mã chuẩn:
- **Phong cách `3-Always Style` (Khuyên dùng cho thiết kế phức tạp):** Tách rời ba khối `always` riêng biệt đúng theo sơ đồ phần cứng (*Thanh ghi trạng thái*, *Logic trạng thái kế tiếp*, *Logic ngõ ra*). Khi cần nâng cấp ngõ ra lên dạng có Flip-Flop chốt đồng bộ (*Registered Output*), chuyển khối thứ 3 từ `always @(*)` sang `always @(posedge i_clk)` mà không đụng chạm tới logic chuyển trạng thái. *(Lưu ý thời điểm: nếu khối thứ 3 dùng `r_state` và chỉ đổi sang `posedge i_clk`, ngõ ra sẽ **trễ thêm 1 chu kỳ**; để giữ nguyên thời điểm xuất ngõ ra của Moore, khối thứ 3 phải giải mã trước từ **`r_next_state`** — kỹ thuật look-ahead registered output).*
- **Phong cách `2-Always Style`:** Giữ nguyên khối `always @(posedge i_clk ...)` cho thanh ghi trạng thái, đồng thời gộp *Next-State Logic* và *Output Logic* vào chung một khối `always @(*)`, hoặc dùng lệnh gán liên tục `assign` gọn nhẹ khi ngõ ra kiểu Moore chỉ kiểm tra một vài trạng thái đơn giản.

| Tiêu chí so sánh | Phong cách `3-Always Style` | Phong cách `2-Always Style` |
| :--- | :--- | :--- |
| **Cấu trúc mã nguồn** | 3 khối riêng biệt: State Reg, Next-State, Output | 2 khối: State Reg và Next-State + Output |
| **Độ rõ ràng phần cứng** | Ánh xạ trực tiếp với 3 khối phần cứng | Ngắn gọn hơn với các FSM đơn giản |
| **Chuyển đổi Registered Output** | Dễ tách sang `posedge` (dùng `r_next_state` nếu cần giữ nguyên thời điểm Moore) | Phức tạp hơn khi phải tách lại các tín hiệu |
| **Nguy cơ nhầm lẫn toán tử** | Thấp vì tách bạch rạch ròi tuần tự và tổ hợp | Dễ nhầm lẫn gán khi gộp chung nhiều logic |

<p align="center"><em>Bảng 7.1: So sánh hai phong cách tổ chức mã RTL cho FSM (<code>3-Always</code> và <code>2-Always</code> — khác nhau về cách viết, không phải hai loại phần cứng khác bản chất).</em></p>

**Quy ước chống Latch trong FSM:** Trong mỗi khối `always @(*)`, cần gán giá trị mặc định cho tất cả các biến được điều khiển bởi khối đó (`r_next_state` và mọi tín hiệu ngõ ra tổ hợp, ví dụ `r_next_state = S0_IDLE; o_det = 1'b0;`) trước khi thực hiện các câu lệnh `if` hoặc `case`, kết hợp nhánh `default:` ở cuối `case`. Sau đó, các nhánh điều kiện có thể ghi đè giá trị mặc định. Cách viết này bảo đảm mỗi biến đều được gán trên mọi đường thực thi và giúp tránh suy diễn Latch ngoài ý muốn.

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

Toàn bộ mã nguồn kiểm chứng nằm trong tệp `ex01_fsm_mealy_moore_101.v` (lưu ý: `fsm_101_mealy` và `fsm_101_moore` tổ chức theo `3-Always`, riêng `fsm_101_mealy_reg_out` gồm 4 khối `always`: State Register, Next-State Logic, logic tổ hợp tạo `r_det_comb` và thanh ghi chốt ngõ ra). Đồng thời, các ví dụ trong mục này giả định tín hiệu vào `i_in` đã được đồng bộ với `i_clk`; nếu `i_in` đến từ nút nhấn, cảm biến hoặc một miền xung nhịp khác, bắt buộc phải đưa qua bộ đồng bộ 2-FF trước khi vào FSM.

<p align="center"><img src="../assets/ch07/fig07_02_mealy_vs_moore_101_wave.png" alt="Đối chiếu Mealy FSM với Moore FSM và Registered Output trên bộ phát hiện chuỗi 101" width="780"/></p>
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

Với cùng bài toán phát hiện chuỗi `"101"`, ngõ ra Mealy phụ thuộc vào cả trạng thái hiện tại và `i_in` nên có thể bật lên `1` ngay trong chu kỳ xử lý bit `'1'` thứ ba. Ngược lại, ngõ ra Moore chỉ phụ thuộc trạng thái hiện tại nên thường được xác lập sau cạnh `i_clk` làm FSM chuyển sang `S3_GOT101` (độ trễ cụ thể phụ thuộc vào cách lấy mẫu và thời điểm quan sát ngõ ra). Trong Mealy FSM, nếu `i_in` có xung nhiễu quá độ (*glitch*) giữa chu kỳ, nhiễu này sẽ truyền thẳng ra `o_det`; trong Moore FSM, ngõ ra không nối trực tiếp từ `i_in` nên chặn được nhiễu ngõ vào giữa hai cạnh clock, tuy nhiên logic tổ hợp giải mã từ nhiều bit `r_state` vẫn có thể tạo ra glitch nhỏ khi trạng thái chuyển nhiều bit đồng thời.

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

Ngõ ra Mealy có thể thay đổi ngay trong chu kỳ xử lý bit cuối nhưng nối thẳng ngõ vào `i_in` qua cổng logic ra `o_det` (đường nét đứt màu đỏ ở Hình 7.1). Nếu `i_in` có xung nhiễu tổ hợp giữa chu kỳ, nhiễu sẽ lọt thẳng ra ngoài và cộng dồn trễ vào đường tới hạn của khối kế tiếp. Ngược lại, Moore tuy không nối thẳng từ `i_in` nhưng vẫn còn logic tổ hợp giải mã từ `r_state` nên vẫn có thể phát sinh glitch giải mã và tốn nhiều trạng thái phụ khi số tổ hợp ngõ ra lớn.

Giải pháp cân bằng chuẩn công nghiệp (**`fsm_101_mealy_reg_out`**) là giữ mô hình chuyển trạng thái gọn nhẹ của Mealy, đồng thời **đưa ngõ ra đi qua một tầng Flip-Flop chốt đồng bộ** theo `posedge i_clk`:
- **Ngăn biến động tổ hợp giữa hai cạnh xung nhịp:** Mọi xung nhiễu tổ hợp xuất hiện giữa hai cạnh `i_clk` không xuất hiện trực tiếp tại ngõ ra sau thanh ghi; tuy nhiên tín hiệu được chốt vẫn phải đáp ứng yêu cầu *Setup/Hold* và điều kiện đồng bộ (nếu nhiễu rơi đúng vào cửa sổ *Setup/Hold* hoặc tín hiệu bất đồng bộ sát cạnh clock, Flip-Flop vẫn có nguy cơ chốt sai hoặc rơi vào trạng thái siêu ổn định *metastability*).
- **Tạo điểm phân chia đường định thời:** Khối tiếp theo nhận trực tiếp tín hiệu từ chân `Q` của Flip-Flop thay vì nhận sau tầng giải mã tổ hợp, giúp phân tách đường định thời giữa khối phát và khối nhận *(tuy nhiên thanh ghi ngõ ra không tự động rút ngắn toàn bộ đường tới hạn nội bộ phía trước nó — đường tổ hợp trước chân `D` vẫn phải thỏa mãn $T_{\text{setup}}$)*.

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

Trong thiết kế vi mạch tích hợp cỡ lớn (SoC), quy chuẩn kiểm tra giao tiếp giữa các khối IP (*Inter-module Interface Rule*) thường khuyến nghị các tín hiệu ngõ ra liên khối nên được lái trực tiếp từ chân `Q` của Flip-Flop (*Registered Output*). Cách tổ chức này giúp thuận lợi hơn cho quá trình đóng gói định thời (*Timing Closure*) vì tránh được trễ tổ hợp cộng dồn xuyên qua nhiều khối module.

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

Mã nguồn chi tiết nằm trong tệp `ex02_state_encoding_and_traffic.v` gồm hai module:
- `fsm_gray_safe`: FSM 3 trạng thái (`S_IDLE = 2'b00`, `S_RUN = 2'b01`, `S_DONE = 2'b11`) minh họa cơ chế khôi phục trạng thái thừa `2'b10` ở mức RTL *(lưu ý kỹ thuật: dãy này chỉ đạt khoảng cách Hamming bằng 1 ở hai chuyển tiếp `IDLE → RUN` và `RUN → DONE`; chuyển tiếp quay vòng `DONE → IDLE` (`11 → 00`) thay đổi 2 bit nên đây không phải một chu trình Gray hoàn chỉnh)*.
- `traffic_ctrl_moore`: Bộ điều khiển đèn giao thông **4 pha** (4 trạng thái điều khiển đèn 2 trục giao lộ, không phải 3 pha), kế thừa xung `i_tick` từ bộ đếm Modulo-N Chương 6. *(Lưu ý tham số và cực tính: `r_tick_cnt` rộng 4 bit nên `GREEN_TICKS` và `YELLOW_TICKS` phải nằm trong miền `1..15`; ngoài ra `i_emg_all_red` tác động trực tiếp lên logic ngõ ra tổ hợp nên cần đồng bộ trước hoặc coi là đường điều khiển khẩn cấp ngoại lệ ngoài mô hình Moore thuần túy.)*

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

<p align="center"><img src="../assets/ch07/fig07_03_state_encoding_and_safe_fsm.png" alt="So sánh 3 phương pháp mã hóa trạng thái Binary, Gray, One-Hot và cơ chế Safe FSM" width="780"/></p>
<p align="center"><em>Hình 7.3: Ba phương án mã hóa trạng thái phổ biến (Binary, Gray, One-Hot) và cơ chế khôi phục trạng thái lỗi trong Safe FSM.</em></p>

1. **Mã hóa Nhị phân (*Binary Encoding*):** Gán tuần tự $0, 1, 2, \dots, N-1$. Dùng ít Flip-Flop nhất ($\lceil \log_2 N \rceil$), nhưng khi chuyển giữa hai trạng thái liên tiếp có thể nhiều bit lật cùng lúc (ví dụ từ `2'b01` sang `2'b10` đổi đồng thời 2 bit), gây xung nhiễu chuyển tiếp nếu mạch phía sau giải mã tổ hợp.
2. **Mã hóa Gray (*Gray Code Encoding*):** Sắp xếp sao cho các bước chuyển tiếp được thiết kế liền kề chỉ khác nhau đúng **1 bit** (**Khoảng cách Hamming** $= 1$, ví dụ `2'b00 → 2'b01 → 2'b11 → 2'b10`). Điều này giúp giảm nguy cơ sai lệch do nhiều bit trạng thái đổi không đồng thời và giảm công suất chuyển mạch động — tuy nhiên **không tự động loại bỏ mọi glitch** ở logic giải mã phía sau (tín hiệu vào, cấu trúc giải mã và đường truyền vẫn có thể tạo biến động). *(Lưu ý toán học: đồ thị mã Gray có khoảng cách Hamming bằng 1 là đồ thị hai phía nên chỉ tồn tại chu trình khép kín cho số trạng thái **chẵn** như 4, 6, 8 trạng thái.)*
3. **Mã hóa Một-Nóng (*One-Hot Encoding*):** Mỗi trạng thái sử dụng một bit riêng duy nhất bằng `1` (ví dụ 4 trạng thái dùng 4 bit: `4'b0001`, `4'b0010`, `4'b0100`, `4'b1000`). Khi giả thiết trạng thái luôn hợp lệ theo mã One-Hot, logic giải mã chỉ cần xét **1 bit duy nhất** (`state[2]`) nên thường đơn giản hơn (nhưng khi rơi vào trạng thái bất hợp lệ nhiều bit `1`, chỉ xét 1 bit không đủ chứng minh toàn bộ mã hợp lệ). Dù tốn $N$ Flip-Flop hơn, kiến trúc FPGA vốn nhiều Flip-Flop nên One-Hot thường thuận lợi về logic giải mã; tuy nhiên việc đạt tần số $F_{\max}$ cao hơn hay không vẫn phụ thuộc vào công cụ tổng hợp, kiến trúc FPGA và ràng buộc timing cụ thể.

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

**Giới hạn của nhánh `default:` khi Tổng hợp Safe FSM:**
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

<p align="center"><img src="../assets/ch07/fig07_04_memory_bram_and_sync_fifo.png" alt="So sánh đọc bất đồng bộ LUT RAM với đọc đồng bộ BRAM và cấu trúc Synchronous FIFO" width="780"/></p>
<p align="center"><em>Hình 7.4: Quy chuẩn suy diễn phần cứng <code>LUT RAM</code> vs <code>BRAM</code> và cơ chế dùng bit mở rộng MSB phân biệt Rỗng/Đầy trong <code>Synchronous FIFO</code>.</em></p>

| Tiêu chí | ROM | RAM (Simple Dual-Port / Single-Port) |
| :--- | :--- | :--- |
| **Chức năng** | Lưu dữ liệu cố định (chỉ đọc) | Đọc và ghi dữ liệu động |
| **Nguồn dữ liệu** | Tệp khởi tạo (`$readmemh`) hoặc bảng hằng | Ghi qua ngõ vào `i_wdata` khi `i_we = 1` |
| **Tín hiệu điều khiển** | `i_en`, `i_addr` | `i_we`, `i_waddr`, `i_re`, `i_raddr` |
| **Ứng dụng điển hình** | Bảng tra (LUT), bảng mã, firmware | Register File, bộ đệm gói tin, FIFO |
| **Phần cứng FPGA** | LUT hoặc BRAM (tùy cấu hình & kích thước) | Distributed LUT RAM (MLAB) hoặc BRAM (M20K) |

<p align="center"><em>Bảng 7.5b: So sánh kiến trúc và ứng dụng giữa ROM và RAM.</em></p>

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
        $readmemh(INIT_FILE, r_rom); // Nap mo phong; mot so cong cu FPGA ho tro khoi tao ROM/RAM (ASIC khong tong hop)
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

**Lưu ý thiết kế Bộ nhớ (ROM / RAM):**
1. **Khởi tạo `$readmemh` trên FPGA vs ASIC:** Trong mô phỏng, `$readmemh` nạp dữ liệu từ tệp văn bản hệ cơ số 16 vào mảng nhớ (lưu ý nếu tệp có ít phần tử hơn `DEPTH`, các ô chưa khởi tạo sẽ mang giá trị bất định `x`). Một số công cụ tổng hợp **FPGA** cũng hỗ trợ cấu trúc `initial $readmemh(...)` để khởi tạo nội dung ROM hoặc RAM vào Bitstream (mức hỗ trợ và định dạng đường dẫn cần kiểm tra theo công cụ/phiên bản cụ thể). Không nên xem việc mô phỏng thành công là bằng chứng chắc chắn bộ nhớ đã được ánh xạ thành BRAM. Trên **ASIC**, `initial` / `$readmemh` không tổng hợp được; ROM trên ASIC phải tạo bằng *Memory Compiler* hoặc bảng tra `case`.
2. **Điều kiện suy diễn BRAM:** Không phải cứ viết `always @(posedge i_clk)` là công cụ tổng hợp chắc chắn ánh xạ thành BRAM — kết quả còn phụ thuộc dung lượng, độ rộng, cấu trúc đọc đồng bộ/bất đồng bộ, số cổng đọc/ghi, cách dùng reset/enable và kiến trúc thiết bị (mảng nhỏ có thể được ánh xạ thành LUT hoặc Flip-Flop tùy công cụ).
3. **Xung đột Đọc–Ghi đồng thời cùng địa chỉ (*Read-During-Write*):** Trong mô phỏng Verilog ở trên (dùng `<=`), nếu ghi và đọc cùng địa chỉ ở cùng cạnh clock (`i_waddr == i_raddr`, `i_we = i_re = 1`), `o_rdata` trả về **giá trị CŨ** (*Read-Before-Write*). Trên phần cứng Block RAM thật, hành vi phụ thuộc chế độ cấu hình của khối nhớ và tài liệu từng dòng FPGA (*Read-First*, *Write-First*, hoặc *No-Change*). Nếu hệ thống bắt buộc đọc–ghi trùng địa chỉ với kết quả xác định, kỹ sư nên **viết thêm mạch rẽ tắt tường minh (*bypass / forwarding MUX*)** bên ngoài RAM.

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

<p align="center"><img src="../assets/ch07/fig07_fifo_ptr_msb_logic.png" alt="Kỹ thuật con trỏ mở rộng (W+1) bit trong Synchronous FIFO" width="780"/></p>
<p align="center"><em>Cấu trúc thanh ghi con trỏ mở rộng <code>(W+1)</code> bit tách bit MSB đếm vòng quay khỏi địa chỉ RAM thực để xác định chính xác cờ <code>o_empty</code>, <code>o_full</code> và <code>o_count</code>.</em></p>

**Phân tích kiến trúc Synchronous FIFO (4 bước):**
1. **Các khối chức năng:** Mảng nhớ (`Memory Array` $2^W$ ngăn), Con trỏ ghi (`Write Pointer` $W+1$ bit), Con trỏ đọc (`Read Pointer` $W+1$ bit) và Logic tạo cờ `Full`/`Empty`.
2. **Nhiệm vụ từng khối:** Mảng nhớ lưu dữ liệu; hai con trỏ dùng $W$ bit thấp làm địa chỉ RAM và bit MSB làm bit đếm vòng quay (*wrap bit*).
3. **Luồng tín hiệu:** Khi `i_wr_en && !o_full`, dữ liệu ghi vào mảng tại `wr_addr` và `r_wr_ptr` tăng `1`; khi `i_rd_en && !o_empty`, dữ liệu đọc từ `rd_addr` và `r_rd_ptr` tăng `1`.
4. **Vì sao cùng địa chỉ vật lý nhưng khác bit vòng quay lại là Đầy:** Khi hai con trỏ xuất phát cùng ở `0`, cả hai cùng ở vòng quay `0`. Nếu `r_wr_ptr` ghi đầy $2^W$ phần tử rồi quay về `wr_addr == rd_addr`, bit MSB của nó đã lật sang `1` (chạy trước `r_rd_ptr` đúng 1 vòng). Do đó `wr_addr == rd_addr` kèm `wr_wrap != rd_wrap` khẳng định hàng đợi đang **Đầy** (`o_full`), còn `wr_wrap == rd_wrap` là **Rỗng** (`o_empty`).

Nhờ phép trừ **số học không dấu modulo** $2^{W+1}$ (hai con trỏ là số nhị phân không dấu $(W+1)$ bit), biểu thức `r_wr_ptr - r_rd_ptr` luôn cho kết quả chính xác số phần tử đang nằm trong hàng đợi từ $0$ đến $2^W$ ngay cả khi con trỏ ghi vừa quay vòng vượt qua giá trị cực đại.

*Lưu ý về độ trễ đọc và giao diện `valid`/`ready`:* Trong `sync_fifo` (`ex03_memory_rom_ram_fifo.v`), `o_rdata` là ngõ ra **đọc đồng bộ có độ trễ đúng 1 chu kỳ** sau xung `i_rd_en` — vì vậy tín hiệu `o_rvalid` (chốt từ `w_rd_accept`) bật lên ở đúng chu kỳ `o_rdata` hợp lệ (và đó cũng là lý do FSM ở Mục 7.9 phải đi qua 2 nhịp `ST_POP → ST_LATCH`). Ở phía ghi, `o_wr_ready = ~o_full` báo ngược cho phía phát biết FIFO có nhận dữ liệu hay không để tránh bị nuốt mất gói tin khi đầy. *(Trong các hệ thống streaming hiệu năng cao, kỹ sư còn dùng chế độ **FWFT — First-Word Fall-Through**, trong đó phần tử đầu hàng đợi luôn hiện sẵn trên `o_rdata` với `o_valid = ~o_empty` để khớp 1-1 với giao thức `valid`/`ready` ở Mục 7.8.)*

**Quy tắc Đọc/Ghi đồng thời & Khả năng suy diễn BRAM của `sync_fifo`:**
- Theo biểu thức `w_wr_accept = i_wr_en && !o_full` và `w_rd_accept = i_rd_en && !o_empty`: khi FIFO **đầy**, lệnh ghi bị từ chối ngay cả khi có lệnh đọc đồng thời ở cùng chu kỳ; khi FIFO **rỗng**, lệnh đọc bị từ chối ngay cả khi có lệnh ghi đồng thời; chỉ khi FIFO có dữ liệu và chưa đầy thì đọc/ghi đồng thời mới cùng được chấp nhận. Đây là quy ước bảo vệ tràn/thiếu của thiết kế hiện tại.
- *Lưu ý tổng hợp BRAM:* Nếu đặt thao tác ghi mảng `r_mem` bên trong khối `always @(posedge i_clk or negedge i_rst_n)` (dù không reset mảng nhớ), một số công cụ tổng hợp có thể không nhận dạng mẫu này thành BRAM; khi cần ánh xạ BRAM, nên tách thao tác ghi mảng `r_mem` sang một khối `always @(posedge i_clk)` đồng bộ thuần túy không kèm reset bất đồng bộ.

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

<p align="center"><img src="../assets/ch07/fig07_fsmd_cp_dp_model.png" alt="Kiến trúc FSMD phân tách Control Path (FSM) và Datapath" width="780"/></p>
<p align="center"><em>Mô hình phân tách Control Path (FSM phát lệnh điều khiển <code>ctrl_*</code>) và Datapath (thực thi phép toán và phản hồi cờ trạng thái <code>sts_*</code>) trong kiến trúc FSMD.</em></p>

<p align="center"><img src="../assets/ch07/fig07_05_fsmd_control_datapath_mcu.png" alt="Kiến trúc FSMD tách Control Path và Datapath cho hệ thống FIFO và MCU ALU Chương 7" width="780"/></p>
<p align="center"><em>Hình 7.5: Kiến trúc FSMD (Control Path + Datapath) tích hợp FIFO lệnh 8 ngăn và lõi MCU ALU Tuần tự quét 3 LED 7 đoạn từ Chương 6.</em></p>

**Phân tích kiến trúc FSMD (4 bước):**
1. **Các khối chức năng:** Khối điều khiển trung tâm **Control Path (FSM)** và khối xử lý số liệu **Datapath** (Thanh ghi, ALU, MUX, Bộ đếm, FIFO).
2. **Nhiệm vụ từng khối:** FSM quản lý trình tự trạng thái; Datapath thực hiện các phép toán số học/logic và lưu trữ dữ liệu trung gian.
3. **Luồng điều khiển và phản hồi:** FSM xuất các tín hiệu điều khiển (`ctrl_*`) xuống Datapath để mở MUX, nạp thanh ghi hoặc đọc FIFO; ngược lại, Datapath gửi các cờ trạng thái (`sts_*`, `o_empty`) phản hồi lên FSM để quyết định chuyển trạng thái.
4. **Nguyên lý vận hành:** Hai khối phối hợp khép kín theo từng chu kỳ xung nhịp, tách bạch rõ phần ra quyết định và phần tính toán.

Bảng dưới đây tóm tắt nhóm tín hiệu giao tiếp giữa Control Path và Datapath trong mô hình FSMD:

| Nhóm tín hiệu | Hướng truyền | Ý nghĩa chức năng |
| :--- | :--- | :--- |
| `ctrl_load` | Control → Datapath | Nạp toán hạng đầu vào vào thanh ghi Datapath |
| `ctrl_step` | Control → Datapath | Thực hiện một bước dịch/cộng hoặc chuyển tầng xử lý |
| `ctrl_fifo_rd` | Control → FIFO | Cho phép rút một phần tử lệnh từ hàng đợi |
| `ctrl_alu_valid` | Control → Datapath | Kích hoạt chốt kết quả ALU sang tầng hiển thị |
| `sts_last_bit` | Datapath → Control | Báo bộ đếm bước đã hoàn tất vòng lặp cuối |
| `sts_hold_done` | Datapath → Control | Báo đã đủ thời gian giữ kết quả hiển thị |
| `ctrl_cmd_done` | Control → Hệ thống | Xung báo đã hoàn tất thực thi một lệnh |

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

- Thay vì tốn hàng trăm cổng logic cho bộ nhân tổ hợp lớn, mạch dùng bộ cộng nhỏ và dịch bit tuần hoàn qua đúng `WIDTH` chu kỳ (mỗi bước kiểm tra bit LSB của số nhân, cộng số bị nhân vào tích lũy nếu bit đó bằng `1`, rồi dịch số bị nhân sang trái và số nhân sang phải).
- Sử dụng giao thức bắt tay `i_valid && o_ready` ở đầu vào (chi tiết 3 luật giao thức xem ngay Mục 7.8), thực thi trong `ST_CALC` với tín hiệu điều khiển `ctrl_step`, và báo hoàn tất qua xung `o_done` đúng 1 chu kỳ.
- *Giới hạn tham số:* Trong `ex04_fsmd_mul_and_mcu_batch.v`, thanh ghi đếm `r_bit_cnt` có độ rộng cố định 5 bit, do đó cần giữ tham số `WIDTH` trong miền hợp lệ từ `1` đến `31` (hoặc tự động tính độ rộng bộ đếm bằng `$clog2(WIDTH + 1)` nếu cần mở rộng lớn hơn).

Việc phân tách rõ ràng giữa Control Path và Datapath giúp quy trình kiểm thử (*Verification*) và sửa lỗi trở nên thuận lợi hơn: kỹ sư có thể kiểm chứng riêng không gian trạng thái của FSM điều khiển trước khi ghép với toàn bộ độ rộng bus dữ liệu của Datapath.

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

<p align="center"><img src="../assets/ch07/fig07_pipeline_3stage_skid.png" alt="Kiến trúc đường ống 3 tầng mcu_alu_pipe3_ctrl có điều khiển Valid/Ready, Skid Buffer và Flush" width="780"/></p>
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

Khi nối các tầng đường ống dài trong SoC, kỹ sư cần chạy phân tích định thời tĩnh (STA) cho cả đường đi xuôi (`data`/`valid`) lẫn đường đi ngược (`ready`). Ví dụ minh họa: chèn 1 tầng `skid_buffer` sau mỗi 2–4 tầng `pipe_stage` (số tầng cụ thể giữa hai `skid_buffer` phụ thuộc tần số mục tiêu và kết quả STA) giúp vừa cắt đường tổ hợp `ready`, vừa tránh tốn gấp đôi thanh ghi ở mọi tầng.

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
   - Tự động thăm dò trạng thái hàng đợi: khi `!o_fifo_empty`, FSM chuyển sang `ST_POP` phát xung `ctrl_fifo_rd` để rút 1 lệnh ra. Vì `sync_fifo` đọc đồng bộ có độ trễ 1 chu kỳ, dữ liệu lệnh chỉ được cập nhật ra `o_rdata` tại cạnh clock kết thúc `ST_POP`; sang chu kỳ `ST_LATCH`, Datapath mới sử dụng dữ liệu vừa đọc và nhận xung `ctrl_alu_valid` để chốt kết quả tính toán.
   - *Lưu ý tín hiệu `o_busy`:* Trong `mcu_batch_fifo_fsmd_top`, `o_busy` hiện phản ánh trạng thái đang xử lý của FSM (`r_state != ST_IDLE`). Nếu muốn `o_busy` báo hiệu toàn hệ thống còn việc chưa xong (kể cả khi FIFO vẫn còn lệnh chờ `!o_fifo_empty`), cần viết `(r_state != ST_IDLE) || !o_fifo_empty` và ghi rõ quy ước này trong đặc tả giao tiếp.
   - Tại `ST_HOLD`, hệ thống duy trì kết quả trên màn hình LED 7 đoạn trong đúng `HOLD_CYCLES` chu kỳ trước khi rút lệnh kế tiếp. Về bản chất điều khiển lưu lượng (Mục 7.8), `ST_HOLD` chính là mô hình **áp ngược / nghẽn phía nhận (*downstream back-pressure / stall*)**: khối hiển thị chậm giữ chặt phía sau khiến FIFO phải lưu đệm các gói lệnh đến nhanh ở phía trước.
3. **Datapath kế thừa từ Chương 5 và Chương 6:** Sử dụng lại toàn bộ module `mcu_alu_seq_scan_top` điều khiển bus quét 3 LED 7 đoạn (`o_seg_scan[6:0]`, `o_digit_sel[2:0]`), hỗ trợ đầy đủ chế độ Hex và BCD thập phân (gồm thông báo lỗi `"Err"` khi chia cho 0).

Trong Testbench `tb_ex04_fsmd_mul_and_mcu_batch.v`, Testbench nạp liên tiếp 4 gói lệnh cơ sở vào FIFO, kích hoạt máy FSMD tự động xử lý và quan sát số đếm `o_fifo_count` rút dần từ 4 về 0, kiểm tra kết quả ALU, cờ chia cho 0 và tín hiệu chọn LED *(lưu ý: đây là Testbench cơ sở cho Ví dụ 7.4; ở Bài tập 7.10 sẽ mở rộng lên 6 lệnh và kiểm tra đầy đủ từng mã đoạn LED 7 đoạn cùng các cờ trạng thái)*.

Kiến trúc này mô phỏng sát thực tế cơ chế làm việc của hàng đợi lệnh (*Instruction Queue*) và bộ giải mã trong các lõi xử lý RISC: phần mềm có thể ghi nhanh các lệnh vào bộ đệm, sau đó phần cứng tự động rút từng lệnh ra thực thi tuần tự mà không làm nghẽn kênh truyền dữ liệu chính.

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

Kịch bản `run_all_ch07.do` tự động biên dịch nghiêm ngặt `vlog -vlog01compat -lint` (bao gồm liên kết mã nguồn liên chương từ `../ch05/` và `../ch06/`) và chạy lần lượt 5 Testbench `tb_ex01`–`tb_ex05` *(nhật ký kiểm chứng trong thư mục dự án ghi nhận chạy sạch `Errors: 0, Warnings: 0` trên ModelSim Intel FPGA Edition 2020.1; khi tùy biến chạy lại, nên bổ sung cơ chế dừng script khi có lỗi biên dịch hoặc mô phỏng)*:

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
- **Mealy vs Moore & Registered Output:** Mealy tạo ngõ ra ngay trong chu kỳ nhận bit cuối nhưng phụ thuộc trực tiếp vào ngõ vào; chốt ngõ ra qua Flip-Flop (*Registered Output*) ngăn biến động tổ hợp xuất hiện trực tiếp giữa hai cạnh clock và tách đường định thời sang khối sau (với điều kiện tín hiệu vào thỏa mãn *Setup/Hold*).
- **Chọn mã hóa trạng thái theo đích phần cứng:** Binary tiết kiệm Flip-Flop, One-Hot thường đạt $f_{\max}$ tốt trên FPGA, Gray Code đổi đúng 1 bit giữa hai trạng thái kề nhau.
- **Bộ nhớ chuẩn tổng hợp:** Khối nhớ lớn nên dùng đọc đồng bộ để suy diễn Block RAM (BRAM); hành vi đọc-khi-ghi phụ thuộc thiết bị nên cần logic bypass tường minh khi có yêu cầu chặt chẽ.
- **FIFO đồng bộ con trỏ** $(W+1)$ **bit:** Mở rộng 1 bit MSB giúp phân biệt rỗng/đầy gọn nhẹ và tận dụng trọn vẹn $2^W$ ô nhớ; bổ sung giao diện `o_ready`/`o_rvalid` để ghép nối chuẩn với đường ống.
- **Tách FSMD và Điều khiển đường ống:** FSMD phân tách *Control Path* và *Datapath*; đường ống tuân thủ ba luật bắt tay `valid`/`ready`, chỉ Reset bit `valid`, dùng `skid_buffer` để cắt đường tổ hợp áp ngược và dùng `i_flush` để hủy gói khi cần.

### Hướng dẫn lựa chọn Kiến trúc nhanh
- **Khi nào dùng FSM:** Khi mạch cần tuần tự hóa các trạng thái điều khiển, giải mã giao thức hoặc phân chia bước thực thi theo thời gian.
- **Khi nào dùng ROM, RAM hoặc FIFO:** Dùng ROM cho bảng tra hằng số lớn; dùng RAM khi cần đọc/ghi mảng dữ liệu lớn (lưu ý đọc đồng bộ để suy diễn BRAM); dùng FIFO khi cần đệm dữ liệu giữ thứ tự giữa hai khối có tốc độ xử lý khác nhau.
- **Khi nào dùng FSMD:** Khi bài toán kết hợp luồng điều khiển tuần tự nhiều bước (Control Path) với các phép tính/thanh ghi dữ liệu (Datapath).
- **Nguyên tắc kiểm chứng:** PASS trong mô phỏng RTL chỉ xác nhận đúng chức năng trên tập vector kiểm thử; với Safe FSM, BRAM và đường định thời đường ống, cần kiểm tra thêm trên báo cáo tổng hợp và netlist.

### Bảng Kế thừa IP Chương 7

| Hạng mục | Tệp / Module cốt lõi | Vai trò trong chuỗi kế thừa toàn giáo trình |
| :--- | :--- | :--- |
| **Kế thừa từ chương trước** | `ex03_four_loops_and_bcd.v` (Chương 5), `ex03_reset_shift_counter_edge.v` & `ex04_seq_mcu_alu_mux7seg.v` (Chương 6) | Kết nối bộ đếm `tick` và lõi MCU ALU quét LED vào kiến trúc xử lý lệnh theo lô có bộ đệm FIFO |
| **Xây dựng tại Chương 7** | `ex01_fsm_mealy_moore_101.v`, `ex02_state_encoding_and_traffic.v`, `ex03_memory_rom_ram_fifo.v` (`sync_fifo`), `ex04_fsmd_mul_and_mcu_batch.v`, `ex05_pipeline_control.v` (`pipe_stage`, `skid_buffer`, `sideband_delay`) | Xây dựng hoàn chỉnh thư viện FSM, RAM/ROM/FIFO đồng bộ, FSMD xử lý theo lô và bộ khung điều khiển đường ống `valid`/`ready` + `flush` |
| **Tái sử dụng ở chương sau** | `sync_fifo`, `pipe_stage`, `skid_buffer`, `fsm_101_moore` | Kiểm chứng tự động bằng Scoreboard độ trễ / BFM ở **Chương 8**; mở rộng sang Pipelining STA, Async FIFO và chuyển đổi SystemVerilog ở **Chương 9** |
---

## 7.11. Bài tập và Thực hành Kiểm chứng trên ModelSim

### Quy định chung
Mọi bài tập dưới đây tiếp tục **gắn tham số theo 3 chữ số cuối của Mã số cá nhân (MSSV)**:
- Gọi 3 chữ số cuối MSSV lần lượt là $D_2, D_1, D_0$ (ví dụ MSSV mẫu giả định `2000123` thì $D_2 = 1, D_1 = 2, D_0 = 3$).
- Chuỗi định danh bắt buộc in ngay đầu phiên mô phỏng trong mọi Testbench: `ID_TAG = "<MSSV>_<HoTenKhongDau>"`.
- Mọi tệp thiết kế RTL và Testbench **bắt buộc bọc bởi `` `default_nettype none `` ở đầu tệp và `` `default_nettype wire `` ở cuối tệp**, biên dịch bằng `vlog -vlog01compat -lint` đạt `Errors: 0, Warnings: 0`, Testbench chuẩn hóa dùng `$timeformat(-9, 0, " ns", 7);` theo quy ước tại **Phụ lục C** và tự kiểm tra bằng biến `err_cnt` với toán tử `!==`.

---

### Phần A: Bài tập Cốt lõi (Bắt buộc)

#### Bài 7.1: Hiệu đính FSM chuẩn 3-Always và Loại bỏ Latch *(Bắt buộc — 30 phút)*
Cho đoạn mã `bai7_1_bug.v` mô tả FSM phát hiện chuỗi bit `"101"` (cho phép gối đầu) có **5 nhóm vấn đề kỹ thuật cần phát hiện và hiệu đính** (lưu ý: gán `=` trong khối tuần tự là vi phạm quy tắc thiết kế/race chứ không phải lỗi cú pháp):
```verilog
module bai7_1_bug(input clk, I-rst_n, i_in, output reg out);
    parameter S0 = 2'b00, S1 = 2'b01, S2 = 2'b10;
    reg [1:0] state, next_state;
    always @(posedge clk or negedge rstn) begin
        if (!rstn) state = S0;
        else       state <= next_state;
    end
    always @(*) begin
        case (state)
            S0: if (i_in) next_state = S1;
            S1: next_state = (i_in) ? S1 : S2;
            S2: next_state = (i_in) ? S1 : S0;
        endcase
    end
    always @(*) begin
        if (state == S2 && in) out = 1'b1;
    end
endmodule
```
1. **Làm trên giấy A4:** Tìm, khoanh tròn và giải thích chính xác **5 nhóm vấn đề** trong đoạn mã phát hiện chuỗi bit `"101"` trên (thuộc các nhóm: tên cổng & khai báo tín hiệu, phép gán Blocking trong khối tuần tự, nhánh thiếu sinh Latch cho `next_state`, thiếu `default:` trong `case`, và thiếu giá trị mặc định cho ngõ ra).
2. **Kiểm chứng ModelSim (`<MSSV>_bai7_1.v` + `<MSSV>_tb_bai7_1.v`):** Viết lại hoàn chỉnh bộ phát hiện chuỗi `"101"` (gối đầu) theo chuẩn `3-Always`, kiểm thử trên chuỗi 12-bit cá nhân `{D_2[3:0], D_1[3:0], D_0[3:0]}`, xác nhận `0 Errors, 0 Warnings`.

#### Bài 7.2: Thiết kế FSM Phát hiện Chuỗi bit theo Mô hình Mealy và Moore
Kế thừa `ex01_fsm_mealy_moore_101.v`:
1. **Làm trên giấy A4:** Vẽ đồ thị chuyển trạng thái và lập bảng chuyển trạng thái cho bộ phát hiện chuỗi 3-bit `"110"` (nếu $D_0$ chẵn) hoặc `"011"` (nếu $D_0$ lẻ) theo cả hai mô hình Mealy và Moore (quy tắc gối đầu nếu $D_1$ chẵn, không gối đầu nếu $D_1$ lẻ).
2. **Kiểm chứng ModelSim (`<MSSV>_bai7_2.v` + `<MSSV>_tb_bai7_2.v`):** Cài đặt cả hai phiên bản (và bản Registered Output), chạy trên chuỗi 16 bit kiểm thử có chèn xung nhiễu ngắn giữa chu kỳ trên `i_in` (nằm ngoài cửa sổ *Setup/Hold*), chụp ảnh dạng sóng chứng minh Moore/Registered Output chuyển mức sau cạnh clock kế tiếp (trễ hơn 1 chu kỳ so với đáp ứng tức thời của Mealy ở chu kỳ bit cuối) và không bị lật theo xung nhiễu giữa hai cạnh clock.

#### Bài 7.3: Thiết kế Safe FSM Mã hóa Gray Code 6 Trạng thái (Chu trình Khép kín Hamming-1)
*(Lưu ý toán học: chu trình Gray khép kín chỉ tồn tại cho số trạng thái chẵn, nên sử dụng 6 trạng thái để cả vòng lặp `S0 → S1 → S2 → S3 → S4 → S5 → S0` đều chỉ lật đúng 1 bit mỗi bước.)*
1. Thiết kế FSM **6 trạng thái** (`S0..S5`) mã hóa theo chuẩn **Gray Code 3-bit** (`000 → 001 → 011 → 010 → 110 → 100 → 000`) tuần tự lặp vòng, hoặc cắt ngang quay về `S0` khi `i_abort = 1` *(lưu ý riêng đường rẽ tắt `i_abort` có thể đổi nhiều hơn 1 bit)*.
2. Dùng kỹ thuật `force` / `release` trong Testbench ép thanh ghi trạng thái lần lượt vào tất cả **2 trạng thái thừa** (`111`, `101`), kiểm chứng nhánh `default:` đưa FSM trở về `S0` sau đúng 1 cạnh `posedge i_clk` (`PASS`), đồng thời ghi chú cần bật thuộc tính Safe FSM của công cụ tổng hợp (Mục 7.4) khi chạy lên FPGA thật.

#### Bài 7.4: Mô hình hóa ROM LUT, Simple Dual-Port RAM Đồng bộ & Căn Độ trễ 1 Chu kỳ
*(Bài mở đầu tự nhiên cho bài toán căn độ trễ — Latency Alignment — trong đường ống ở Mục 7.8.)*
1. Kế thừa `rom_sync_hex` và `sdpram_sync` trong `ex03_memory_rom_ram_fifo.v`, tạo tệp `<MSSV>_lut.hex` chứa 16 byte hằng số tính theo công thức: tại địa chỉ `addr` (`0..15`), lưu giá trị `(addr * (D_0 + 1) + D_1) & 8'hFF`.
2. Nạp ROM bằng `$readmemh`, thiết kế bộ chép tự động đọc toàn bộ 16 phần tử từ ROM sang `sdpram_sync` — chú ý **căn độ trễ 1 chu kỳ** giữa địa chỉ đọc ROM (`r_rom_addr`) và địa chỉ/cờ ghi RAM (`r_ram_waddr`, `r_ram_we`) do ROM đọc đồng bộ 1 nhịp — sau đó đọc kiểm chứng lại từ RAM (`0 Errors, 0 Warnings`).

#### Bài 7.5: Thiết kế và Kiểm chứng Bộ đệm FIFO Đồng bộ
Kế thừa `sync_fifo` trong `ex03_memory_rom_ram_fifo.v`:
1. **Làm trên giấy A4:** Chứng minh bằng toán học tại sao với con trỏ mở rộng $(W+1)$ bit cho FIFO sâu $2^W$, điều kiện `(wr_ptr[W] != rd_ptr[W]) && (wr_ptr[W-1:0] == rd_ptr[W-1:0])` chỉ xảy ra khi FIFO đầy hoàn toàn.
2. **Kiểm chứng ModelSim (`<MSSV>_bai7_5.v` + `<MSSV>_tb_bai7_5.v`):** Bổ sung thêm cờ `o_almost_full` và `o_almost_empty`, kiểm thử đủ các kịch bản: ghi đầy chặn tràn, đọc cạn chặn thiếu, đọc và ghi đồng thời (nêu rõ quy ước theo RTL kế thừa: khi đầy chỉ chấp nhận đọc, khi rỗng chỉ chấp nhận ghi, khi ở giữa chấp nhận cả hai), và quay vòng con trỏ qua 2 chu kỳ.

---

### Phần B: Bài tập Nâng cao (Khuyến khích)

#### Bài 7.6: So sánh Tài nguyên và Tốc độ One-Hot vs Binary
1. Viết bộ phát hiện chuỗi 5-bit `"10110"` (nếu $D_2$ chẵn) hoặc `"01101"` (nếu $D_2$ lẻ) với hai kiến trúc tách biệt: `fsm_bin_6st` (3-bit Binary) và `fsm_onehot_6st` (6-bit One-Hot), cùng có cờ `o_match` và bộ đếm `o_match_cnt[3:0]`.
2. Kiểm chứng cả hai module chạy song song trong cùng một Testbench trên 24 bit kiểm thử, đối chiếu từng nhịp bảo đảm hai ngõ ra khớp nhau 100%.
3. **Đánh giá tài nguyên và định thời:** Tổng hợp cả hai module trên công cụ FPGA (Quartus / Vivado, tắt chế độ auto-encoding hoặc giữ nguyên mã hóa người dùng) và lập bảng so sánh số Flip-Flop, số LUT và tần số $f_{\max}$ giữa `fsm_bin_6st` và `fsm_onehot_6st` *(có thể hoàn thiện số đo thực tế khi học STA ở Chương 9)*.

#### Bài 7.7: Bộ Điều khiển Đèn Giao thông 4 Pha Moore dùng Xung Nhịp Enable
Kế thừa `traffic_ctrl_moore` trong `ex02_state_encoding_and_traffic.v` và bộ đếm Modulo-N `counter_updn_mod_n` từ Chương 6:
1. **Làm trên giấy A4:** Vẽ sơ đồ trạng thái **Moore 4 pha** (`ST_NS_GREEN`, `ST_NS_YELLOW`, `ST_EW_GREEN`, `ST_EW_YELLOW` điều khiển đèn 3 màu Đỏ–Vàng–Xanh trên 2 trục giao lộ) với thời gian Đèn Xanh $= 5 + D_1$ tick, Đèn Vàng $= 2 + (D_0 \bmod 2)$ tick; giải thích cách nối xung `o_tick` từ bộ đếm Chương 6 vào chân `i_tick`.
2. **Kiểm chứng ModelSim (`<MSSV>_bai7_7.v` + `<MSSV>_tb_bai7_7.v`):** Tích hợp cả bộ đếm và FSM đèn giao thông **4 pha** mã hóa One-Hot (bảo đảm `GREEN_TICKS`, `YELLOW_TICKS` nằm trong miền `1..15` của bộ đếm 4-bit), mô phỏng đủ 2 vòng đèn, 1 lần kích hoạt `i_emg_all_red` và xác nhận phục hồi đúng pha sau khi nhả tín hiệu khẩn cấp.

#### Bài 7.8: Bộ Mở khóa Két sắt Điện tử 4 Chữ số
1. Thiết kế FSM mở khóa két sắt nhận chuỗi mã PIN 4 chữ số Hex (chọn chính 4 bit thấp của $D_2, D_1, D_0, (D_2 \oplus D_0)$ theo thứ tự nhập từng nhịp khi `i_key_valid = 1`).
2. Quy ước rõ: khi nhập đúng 4 chữ số, `o_unlock` giữ mức `1` cho đến khi có tín hiệu khóa lại hoặc Reset; khi nhập sai ở bất kỳ bước nào, quay về `ST_LOCKED` (cho phép nhập lại từ chữ số đầu tiên) và tăng `o_fail_cnt` (giữ bão hòa ở mức tối đa nếu đạt giới hạn). Kiểm chứng đầy đủ ca nhập đúng và ca nhập sai giữa chừng rồi nhập lại đúng.

#### Bài 7.9: Bộ phát UART TX 8N1 theo Kiến trúc FSMD (Kế thừa Bộ đếm Baud Chương 6)
1. **Làm trên giấy A4:** Vẽ sơ đồ phân tách Control Path (4 trạng thái: `ST_IDLE`, `ST_START`, `ST_DATA`, `ST_STOP`) và Datapath (thanh ghi dịch 8-bit PISO kế thừa từ `shift_reg_univ` + bộ chia baud kế thừa từ **`counter_updn_mod_n`** và bắt cạnh từ **`edge_detector_2ff`** Chương 6). Ghi rõ ý nghĩa từng tín hiệu `ctrl_*`, `sts_*` và giải thích mối quan hệ tương đương giữa **`o_tx_busy`** với **`~o_tx_ready`** trong giao thức `valid`/`ready` (giao dịch nạp byte mới diễn ra khi `i_tx_valid && !o_tx_busy`).
2. **Kiểm chứng ModelSim (`<MSSV>_bai7_9.v` + `<MSSV>_tb_bai7_9.v`):** Thực thi bộ phát UART TX truyền liên tiếp 2 byte dữ liệu cá nhân, dùng Testbench tự giải mã khung bit để đối chiếu khớp 100%.

#### Bài 7.10: Bộ Xử lý Lệnh Theo Lô FIFO + FSMD + MCU ALU Quét 3 LED 7 đoạn
Kế thừa trực tiếp `mcu_batch_fifo_fsmd_top` trong `ex04_fsmd_mul_and_mcu_batch.v`:
1. **Làm trên giấy A4:** Vẽ sơ đồ khối toàn hệ thống gồm `sync_fifo` (12-bit × 8 ngăn), Control Path FSMD, Datapath MCU ALU và bảng chuyển trạng thái khi thực thi gói lệnh cá nhân theo MSSV.
2. **Kiểm chứng ModelSim (`<MSSV>_bai7_10.v` + `<MSSV>_tb_bai7_10.v`):** Đặc tả đầy đủ bảng 6 lệnh liên tiếp (gồm 4 lệnh cá nhân hóa theo MSSV + 2 lệnh số học/logic cơ bản, kèm opcode, chế độ hiển thị, kết quả và cờ kỳ vọng), nạp vào FIFO, kiểm tra hệ thống tự động rút thực thi và đối chiếu trực tiếp mã đoạn LED 7 đoạn ở cả chế độ Hex và BCD (gồm cả chia cho 0 báo lỗi `"Err"`), đạt `0 Errors, 0 Warnings`.

---

### Chuỗi Bài tập Điều khiển Đường ống (Nối tiếp Chuỗi MCU ALU — Mục 7.8)

#### Bài 7.11 (P1 — Nâng cao / Tùy chọn · 60 phút): Đường ống MCU ALU + Cắt tầng Double Dabble (3–4 tầng) và Phân tích $f_{\max}$
*(Điều kiện tiên quyết: hoàn thành Mục 7.8; người học cần mã nền có thể dùng khung tham chiếu do giảng viên cung cấp cho chuỗi P1–P4).*
Kế thừa `mcu_alu_4b_beh` và `bin8_to_bcd_beh` (Double Dabble 8 vòng lặp ở Chương 5 — ví dụ lý tưởng để cắt đường tổ hợp dài thành đường ống):
1. **Làm trên giấy A4:** Cho độ trễ tổ hợp từng khối là $T_{\text{load}} = 2.0\text{ ns}$, $T_{\text{alu}} = (4.5 + 0.5 \cdot (D_0 \bmod 4))\text{ ns}$, toàn bộ 8 bước Double Dabble là $T_{\text{bcd,8}} = 6.4\text{ ns}$ (mỗi bước $0.8\text{ ns}$), và $T_{\text{cq}} + T_{\text{setup}} = 1.0\text{ ns}$. Tính tay $f_{\max}$ cho 3 cấu hình: (a) 1 tầng gộp thuần tổ hợp, (b) 3 tầng (*Nạp toán hạng → ALU → Double Dabble 8 bước*), và (c) 4 tầng (*Nạp → ALU → Double Dabble 4 bước đầu → Double Dabble 4 bước sau*), cùng tổng số chu kỳ xử lý lô $N = 20$ gói.
2. **Kiểm chứng ModelSim (`<MSSV>_bai7_11.v` + `<MSSV>_tb_bai7_11.v`):** Thiết kế đường ống 4 tầng (cắt 8 vòng lặp Double Dabble thành 2 tầng × 4 bước) chỉ Reset bit `valid` (không Reset thanh ghi dữ liệu), kèm tín hiệu sideband `i_bcd_mode` đi song song. Nạp 16 gói liên tiếp, đo độ trễ ($L = 4$ chu kỳ) và thông lượng trạng thái ổn định ($1$ gói/chu kỳ).

#### Bài 7.12 (P2 — Nâng cao / Tùy chọn · 60 phút): Nâng cấp Global Stall sang Bắt tay `valid`/`ready` nối Phía nhận Chậm `ST_HOLD`
1. Bổ sung trước tiên tín hiệu `i_global_en` (Global Stall) cho đường ống 3 tầng ở Bài 7.11, sau đó nâng cấp sang giao thức bắt tay `valid`/`ready` dùng module `pipe_stage` (Mục 7.8.3).
2. Ghép ngõ ra của đường ống vào khối phía nhận chậm mô phỏng trạng thái `ST_HOLD` (chỉ bật `i_ready = 1` mỗi $H = 2 + (D_1 \bmod 3)$ chu kỳ một lần).
3. Chứng minh trên dạng sóng ModelSim rằng phiên bản `valid`/`ready` tự động nén bỏ *Bubble* hiệu quả hơn Global Stall và giữ dữ liệu ngõ ra bất biến khi `o_valid == 1, i_ready == 0`.

#### Bài 7.13 (P3 — Nâng cao / Tùy chọn · 60 phút): Chèn `skid_buffer` và Kiểm chứng bằng Scoreboard với Back-Pressure Ngẫu nhiên
Kế thừa `ex05_pipeline_control.v`:
1. Thay tầng cuối của đường ống 3 tầng bằng `skid_buffer` (2 ô nhớ, `o_ready = ~r_skid_valid`) để ngắt hoàn toàn đường tổ hợp `ready`.
2. Xây dựng Testbench `<MSSV>_tb_bai7_13.v` chứa **Scoreboard hàng đợi FIFO** với seed cá nhân `32'h<MSSV>`, sinh ngẫu nhiên cả `i_valid` lẫn `i_ready` trong tối thiểu 200 chu kỳ (tối thiểu 80 giao dịch).
3. Kiểm chứng tự động 3 tiêu chí: (a) không mất gói (`tx == rx`), (b) không trùng gói và đúng thứ tự, (c) bất biến ổn định `o_valid`/`o_data` trong mọi chu kỳ bị nghẽn (`err_cnt == 0`).

#### Bài 7.14 (P4 — Nâng cao / Tùy chọn · 45 phút): Xóa Đường ống Có chọn lọc (*Flush*) tại Tầng Cá nhân hóa theo MSSV
1. Xác định vị trí tầng kích hoạt Flush cá nhân: $S_{\text{fl}} = 1 + (D_2 \bmod 3) \in \{1, 2, 3\}$ (khi `i_flush = 1`, chỉ xóa các tầng từ tầng $1$ đến tầng $S_{\text{fl}}$, giữ nguyên các gói đã đi qua tầng $S_{\text{fl}}$ để hoàn tất ra ngõ ra — mô phỏng cơ chế xóa lệnh rẽ nhánh sai của CPU mà không hủy lệnh cũ hơn).
2. Cài đặt và viết Testbench kiểm chứng ít nhất 3 đợt `i_flush` xảy ra khi đường ống đang đầy và khi đang bị nghẽn `i_ready = 0`, bảo đảm chỉ đúng các gói ở tầng $\le S_{\text{fl}}$ bị xóa sạch.

#### Bài 7.15 (P5 — Đọc thêm / Tùy chọn): CPU 3 tầng có Xung đột RAW — So sánh Stall và Forwarding
1. Thiết kế lõi Datapath 3 tầng tối giản (`IF/ID` → `EX` ALU 4 lệnh `ADD/SUB/AND/XOR` → `WB` Register File 8 thanh ghi 8-bit, với `R0 = 0`).
2. Cài đặt hai phiên bản: (a) **Stall-only** (chèn 1 *Bubble* khi phát hiện `rs1 == ex_rd` hoặc `rs2 == ex_rd`), và (b) **Forwarding** (thêm MUX rẽ tắt từ ngõ ra `EX/WB` về đầu vào ALU).
3. Chạy cùng một chương trình kiểm thử 10 lệnh có ít nhất 4 phụ thuộc RAW (cá nhân hóa toán hạng khởi tạo theo $D_2, D_1, D_0$), đo và so sánh tổng số chu kỳ thực thi (CPI) giữa hai phiên bản.

---

### Phần C: Câu hỏi Phân tích mã nguồn và Suy luận Dạng sóng

#### Câu C7.1: Phân tích Kỹ thuật Registered Output và Cô lập Đường tới hạn *(Bắt buộc — 25 phút)*
Cho đoạn mã FSM sau:
```verilog
module fsm_timing_analysis (
    input  wire i_clk, i_rst_n, i_req,
    input  wire [7:0] i_data_a, i_data_b,
    output reg  [7:0] o_result
);
    localparam S_IDLE = 1'b0, S_BUSY = 1'b1;
    reg r_state, r_next_state;

    always @(posedge i_clk or negedge i_rst_n) begin
        if (!i_rst_n) r_state <= S_IDLE;
        else          r_state <= r_next_state;
    end

    always @(*) begin
        r_next_state = S_IDLE;
        case (r_state)
            S_IDLE: r_next_state = (i_req) ? S_BUSY : S_IDLE;
            S_BUSY: r_next_state = S_IDLE;
        endcase
    end

    // Ngõ ra kiểu Mealy thuần túy
    always @(*) begin
        if (r_state == S_BUSY && i_req)
            o_result = i_data_a * i_data_b; // Mạch nhân tổ hợp nằm trên đường ngõ ra
        else
            o_result = 8'h00;
    end
endmodule
```
1. Phân tích đường định thời tới hạn (Critical Path) của tín hiệu `o_result` khi ghép nối module trên với một khối xử lý tiếp theo.
2. Chỉ ra rủi ro về xung nhiễu (Glitch) và tần số hoạt động cực đại $F_{\max}$.
3. Viết lại khối logic ngõ ra theo kỹ thuật **Registered Output FSM** để tách đường định thời của khối phía sau khỏi bộ nhân; đồng thời giải thích vì sao Flip-Flop ngõ ra chỉ tách đường phía sau nó chứ **chưa làm giảm độ trễ nội bộ `i_data → bộ nhân → FF`**, và cần áp dụng kỹ thuật gì (liên hệ Mục 7.8) nếu muốn tăng $f_{\max}$ của chính bộ nhân này.

#### Câu C7.2: Suy luận Giản đồ thời gian Con trỏ FIFO khi Quay vòng *(Bắt buộc — 25 phút)*
Xét một bộ đệm Synchronous FIFO sâu 4 ngăn ($W = 2$, con trỏ 3 bit `[2:0]`). Ban đầu hệ thống vừa Reset, `r_wr_ptr = 3'b000`, `r_rd_ptr = 3'b000`.
1. Lập bảng theo dõi giá trị của `r_wr_ptr`, `r_rd_ptr`, `o_empty`, `o_full`, và `o_count` qua chuỗi 8 thao tác liên tiếp:
   - Thao tác 1–3: Ghi liên tiếp 3 phần tử `D0, D1, D2`.
   - Thao tác 4: Đọc 1 phần tử ra ngoài.
   - Thao tác 5–6: Ghi thêm 2 phần tử `D3, D4`.
   - Thao tác 7: Ghi cố gắng thêm 1 phần tử `D5` (khi FIFO đã đầy).
   - Thao tác 8: Đọc liên tiếp 4 phần tử cho đến khi rỗng.
2. Giải thích cơ chế phép trừ **số học không dấu modulo** $2^{W+1}$ (với $W = 2 \Rightarrow \bmod 8$) khi con trỏ ghi chuyển từ `3'b011` sang `3'b100` (vượt ngưỡng quay vòng) mà biểu thức `o_count = r_wr_ptr - r_rd_ptr` vẫn cho kết quả chính xác số phần tử trong hàng đợi.

#### Câu C7.3: Phân tích Giản đồ Bắt tay `valid`/`ready`, Phát hiện Vi phạm Giao thức và Tính Thông lượng *(Nâng cao — 30 phút)*
Xét chuỗi quan sát tại cạnh lên xung nhịp từ chu kỳ $C_1$ đến $C_8$ trên một giao diện `valid`/`ready` 8-bit:

| Chu kỳ | $C_1$ | $C_2$ | $C_3$ | $C_4$ | $C_5$ | $C_6$ | $C_7$ | $C_8$ |
| :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| `valid` | `1` | `1` | `1` | `1` | `0` | `1` | `1` | `1` |
| `ready` | `1` | `0` | `0` | `1` | `1` | `0` | `1` | `1` |
| `data`  | `0x10` | `0x20` | `0x25` | `0x25` | `0x00` | `0x30` | `0x30` | `0x40` |

1. Vẽ giản đồ thời gian của `clk`, `valid`, `ready`, `data` qua 8 chu kỳ trên và đánh dấu chính xác những chu kỳ nào xảy ra **giao dịch hợp lệ (*Transfer / Fire*)**.
2. Chỉ ra **vi phạm giao thức** xảy ra trong chuỗi trên (tại chu kỳ nào, vi phạm luật nào trong 3 luật `valid`/`ready`, và hậu quả là gói dữ liệu nào bị mất?).
3. Nếu sửa đúng vi phạm và nối đường ống 3 tầng hoạt động ở tần số $f_{\text{clk}} = 100\text{ MHz}$ với nguồn luôn có dữ liệu (`i_valid = 1`) nhưng phía nhận chỉ mở `i_ready = 1` theo chu kỳ làm việc **50% (*duty cycle 50%*, luân phiên 1 nhịp mở – 1 nhịp khóa)**, hãy tính **thông lượng thực tế** (đơn vị: triệu giao dịch/giây — MT/s) ở trạng thái ổn định.
