# Lab 9: Khối Bộ nhớ và Hàng đợi FIFO Đồng bộ (Memory Blocks & Synchronous FIFO)

> **Mục tiêu học tập:**
> 1. Phân biệt rõ ràng cấu trúc và đặc tính định thời giữa các khối bộ nhớ số: ROM đồng bộ, RAM đơn cổng (Single-Port RAM) và RAM hai cổng đơn giản (Simple Dual-Port RAM).
> 2. Nắm vững cơ chế đọc trước khi ghi (Read-Before-Write) và ghi trước khi đọc (Write-Before-Read) trên các khối phần cứng Block RAM (M20K) của vi mạch FPGA Intel Intel Agilex 5 SoC FPGA E-Series (DE25-Standard).
> 3. Thiết kế hàng đợi đồng bộ (Synchronous FIFO) tham số hóa độ rộng và độ sâu dữ liệu, áp dụng kỹ thuật con trỏ mở rộng thêm 1 bit MSB để phân biệt chính xác trạng thái Rỗng (Empty) và Đầy (Full) mà không cần bộ đếm dung lượng phụ trợ.
> 4. Hiểu bản chất cơ chế đệm dữ liệu (Buffering) nhằm giải quyết bài toán chênh lệch tốc độ xử lý giữa miền tính toán song song tốc độ cao (50 MHz) và kênh truyền thông nối tiếp tốc độ chậm (UART TX).
> 5. Tích hợp bộ đệm FIFO với bộ phát UART từ Lab 7 tạo thành module phát truyền thông tin cậy, nạp kiểm chứng thực tế trên kit FPGA DE25-Standard.

---

## I. Ma trận IP kế thừa và phát triển

| Tên IP Core | Xuất xứ / Tệp nguồn | Chức năng trong Lab 9 | Tái sử dụng ở các Lab sau |
| :--- | :--- | :--- | :--- |
| `board_io` | Kế thừa từ Lab 1 (`src/lab01/board_io.v`) | Chuẩn hóa cực tính phím bấm `KEY` và công tắc gạt `SW` | Mọi bài Lab trên FPGA |
| `btn_conditioner` | Kế thừa từ Lab 3 (`src/lab03/btn_conditioner.v`) | Khử dội và tạo xung đơn nhịp kích hoạt nạp byte/ROM vào FIFO | Hệ thống điều khiển |
| `uart_tx` | Kế thừa từ Lab 7 (`src/lab07/uart_tx.v`) | Mạch phát nối tiếp UART 8N1 truyền dữ liệu ra cổng PC | Giao diện xuất dữ liệu |
| `sync_rom_16x8` | Mới — Ex1 (`src/lab09/sync_rom_16x8.v`) | Bộ nhớ ROM đồng bộ 16 từ $\times$ 8-bit khởi tạo chuỗi mẫu | Bảng tra cứu sóng, vi mã |
| `single_port_ram_16x8`| Mới — Ex2 (`src/lab09/single_port_ram_16x8.v`)| Bộ nhớ RAM đơn cổng 16 từ $\times$ 8-bit chung bus địa chỉ | Bộ nhớ dữ liệu vi xử lý |
| `dual_port_ram_16x8` | Mới — Ex3 (`src/lab09/dual_port_ram_16x8.v`)| RAM hai cổng độc lập: 1 cổng ghi, 1 cổng đọc đồng thời | Lõi lưu trữ hàng đợi FIFO |
| `sync_fifo` | Mới — Ex4 (`src/lab09/sync_fifo.v`) | Hàng đợi FIFO đồng bộ con trỏ mở rộng MSB chuẩn xác | Bộ đệm ghép nối Capstone |
| `uart_tx_fifo` | Mới — Ex5 (`src/lab09/uart_tx_fifo.v`) | Bộ truyền UART tích hợp bộ đệm hàng đợi FIFO tốc độ cao | Khối truyền thông Capstone |
| `top_lab09` | Tầng đỉnh (`src/lab09/top_lab09.v`) | Nạp kit DE25: đẩy dữ liệu ROM sang FIFO và xuất ra máy tính | Thực nghiệm kit phần cứng |

---

## II. Chuẩn bị trước giờ thực hành (Pre-Lab)

Trước khi vào phòng thí nghiệm, người học cần hoàn thiện các nội dung phân tích kiến trúc sau vào sổ tay:

### 1. Phân biệt các kiến trúc bộ nhớ trong FPGA
- **ROM đồng bộ (Synchronous ROM):** Chỉ hỗ trợ đọc dữ liệu. Dữ liệu ngõ ra xuất hiện tại cạnh lên của xung nhịp đồng bộ sau khi địa chỉ ngõ vào được thiết lập. Thường dùng lưu trữ hằng số, bảng mã ASCII hoặc bảng sin.
- **Single-Port RAM:** Chỉ có một bus địa chỉ dùng chung cho cả thao tác đọc và ghi. Tại một thời điểm, chỉ có thể thực hiện ghi hoặc đọc; nếu thực hiện đồng thời, kiến trúc Read-Before-Write sẽ xuất dữ liệu cũ của ô nhớ ra ngoài trước khi ghi đè giá trị mới vào ô nhớ đó.
- **Simple Dual-Port RAM:** Có hai cổng địa chỉ và hai bus dữ liệu hoàn toàn độc lập: một cổng chuyên trách việc ghi dữ liệu (`wr_addr`, `wr_data`, `we`) và một cổng chuyên trách việc đọc dữ liệu (`rd_addr`, `rd_data`). Điều này cho phép một khối phần cứng khác vừa ghi dữ liệu vào một địa chỉ trong khi khối thứ hai đọc dữ liệu từ một địa chỉ khác trong cùng một chu kỳ xung nhịp. Đây chính là phần tử nhớ nền tảng cấu thành hàng đợi FIFO.

### 2. Kỹ thuật con trỏ mở rộng MSB phân biệt trạng thái Full và Empty của FIFO
Một hàng đợi FIFO có độ sâu $N = 2^k$ từ (với $k$ là độ rộng bus địa chỉ, ví dụ $k = 4 \rightarrow N = 16$).
Nếu con trỏ ghi `wr_ptr` và con trỏ đọc `rd_ptr` chỉ có $k$ bit ($0$ đến $N-1$):
- Khi FIFO rỗng: `wr_ptr == rd_ptr`.
- Khi FIFO đầy (đã ghi đủ $N$ từ mà chưa đọc từ nào): `wr_ptr` quay vòng trở về vị trí ban đầu → `wr_ptr == rd_ptr`.
Hai trạng thái đối lập hoàn toàn nhưng lại có biểu thức so sánh giống hệt nhau!

Để giải quyết triệt để mà không cần dùng một bộ đếm dung lượng phức tạp làm giảm tần số hoạt động cực đại $f_{\max}$, thiết kế mở rộng độ rộng của cả hai con trỏ thêm **1 bit MSB** (thành $k+1$ bit, ví dụ 5 bit cho độ sâu 16):
- $k$ bit thấp (`wr_ptr[k-1:0]` và `rd_ptr[k-1:0]`): Dùng làm địa chỉ thực tế truy xuất vào bộ nhớ RAM.
- Bit cao nhất (`wr_ptr[k]` và `rd_ptr[k]`): Biểu thị số vòng quay quanh không gian nhớ.

Quy tắc xác định trạng thái chuẩn xác tuyệt đối:
1. **Điều kiện Rỗng (Empty):** Con trỏ ghi và con trỏ đọc bằng nhau ở tất cả các bit (kể cả bit MSB):

$$
\text{Empty} = (P_{\text{wr}} == P_{\text{rd}})
$$

2. **Điều kiện Đầy (Full):** Con trỏ ghi và con trỏ đọc có cùng các bit địa chỉ thấp, nhưng **khác nhau ở bit MSB** (chứng tỏ con trỏ ghi đã đi trước con trỏ đọc đúng một vòng trọn vẹn):

$$
\text{Full} = (P_{\text{wr}}[k] \neq P_{\text{rd}}[k]) \land (P_{\text{wr}}[k-1:0] == P_{\text{rd}}[k-1:0])
$$

3. **Số phần tử thực tế hiện có trong FIFO:**

$$
\text{Count} = P_{\text{wr}} - P_{\text{rd}}
$$


### Kiến trúc Hệ thống: Sơ đồ Chân Top I/O, Datapath Bộ nhớ FIFO và FSM Điều phối Phát UART

#### 1. Sơ đồ Khối Chân Top I/O và Phân tách Datapath – Control Path (`top_lab09` / `uart_tx_fifo`)

```mermaid
%%{init: {"flowchart": {"minNodeWidth": 240}} }%%
flowchart LR
    subgraph IN_DE25 ["Chân Ngõ vào Kit DE25-Standard"]
        P_CLK["CLOCK_50 - Xung nhịp 50 MHz"]
        P_KEY["KEY[0]: Reset_N - KEY[1]: Nạp ROM - KEY[2]: Ghi 1 byte SW"]
        P_SW["SW[7:0] - Byte dữ liệu ghi thủ công vào FIFO"]
    end

    subgraph TOP_L9 ["Module top_lab09 (Bộ đệm Hàng đợi FIFO + UART TX)"]
        BIO["Tầng bọc board_io và 2 khối btn_conditioner"]
        subgraph CP_L9 ["Control Path (FSM Nạp ROM và FSM Rút FIFO)"]
            FSM_ROM["FSM top_lab09 - Đọc tuần tự 16 byte ROM (S_IDLE, S_READ, S_PUSH)"]
            FSM_UTX["FSM uart_tx_fifo - 4 trạng thái rút đệm đẩy sang UART TX"]
        end
        subgraph DP_L9 ["Datapath Bộ nhớ (ROM, Dual-Port RAM và FIFO)"]
            ROM["sync_rom_16x8 - Bảng chuỗi ký tự ASCII khởi tạo sẵn"]
            FIFO["sync_fifo - Mảng RAM 16x8 và con trỏ mở rộng MSB"]
            UTX["uart_tx - Bộ truyền nối tiếp 115200 bps"]
            ROM -->|w_rom_data| FIFO
            FIFO -->|w_fifo_rdata| UTX
        end
        FSM_ROM -->|Địa chỉ đọc và i_wr_en| ROM
        FSM_ROM -->|i_wr_en| FIFO
        FSM_UTX -->|i_rd_en| FIFO
        FSM_UTX -->|i_tx_start| UTX
        FIFO -->|Cờ o_empty, o_full| FSM_UTX
        UTX -->|Cờ o_tx_busy| FSM_UTX
    end

    subgraph OUT_DE25 ["Chân Ngõ ra Kit DE25-Standard và PC Terminal"]
        P_LED["LEDR[4:0]: Số byte trong FIFO - LEDR[7]: Full - LEDR[8]: TX Busy"]
        P_GPIO["GPIO[0] - Đường truyền UART TX sang PC Terminal"]
    end

    P_CLK --> TOP_L9
    P_KEY --> BIO
    P_SW --> BIO
    BIO -->|w_btn1_pulse| FSM_ROM
    BIO -->|w_btn2_pulse, w_sw[7:0]| FIFO
    FIFO -->|o_count, o_full| BIO
    UTX -->|o_tx_busy| BIO
    UTX -->|o_tx| P_GPIO
    BIO --> P_LED
```

#### 2. Giản đồ Trạng thái FSM Rút Đệm Phát Tự động (`uart_tx_fifo`)

```mermaid
stateDiagram-v2
    [*] --> FSM_IDLE
    FSM_IDLE --> FSM_READ : FIFO không rỗng (!w_fifo_empty) và !o_tx_busy
    FSM_READ --> FSM_SEND : Bật i_rd_en đọc đồng bộ (trễ 1 chu kỳ RAM)
    FSM_SEND --> FSM_WAIT : Kích hoạt i_tx_start nạp dữ liệu vào uart_tx
    FSM_WAIT --> FSM_IDLE : uart_tx báo hoàn tất (w_tx_done == 1)
```

| Cờ trạng thái & Tín hiệu bắt tay | Chiều truyền | Vai trò bảo vệ toàn vẹn dữ liệu |
| :--- | :---: | :--- |
| `o_full`, `o_empty`, `o_count[4:0]` | `sync_fifo` → Control Path | Ngăn ghi đè khi đầy (*Overflow*) và ngăn đọc rỗng (*Underflow*) bằng con trỏ mở rộng bit MSB |
| `i_rd_en` (1 chu kỳ ở `FSM_READ`) | `uart_tx_fifo` → `sync_fifo` | Khớp đúng độ trễ đọc đồng bộ 1 chu kỳ của mảng nhớ Block RAM M20K trước khi chốt sang `uart_tx` |
| `i_tx_start`, `o_tx_busy`, `w_tx_done` | `uart_tx_fifo` ↔ `uart_tx` | Tách biệt hoàn toàn tốc độ ghi CPU/ROM (50 MHz) với tốc độ phát nối tiếp UART (115200 bps) |
---

## III. Hướng dẫn Thực hành Chi tiết Từng Bài tập

```mermaid
%%{init: {"flowchart": {"minNodeWidth": 620} } }%%
flowchart TD
    subgraph Flow ["Tiến trình Thực hiện Lab 9"]
        E1["Ex1: sync_rom_16x8.v - Thiết kế bộ nhớ ROM đồng bộ 16x8 khởi tạo hằng số bảng"] --> E2["Ex2: single_port_ram_16x8.v và dual_port_ram - Khảo sát bộ nhớ RAM một và hai"]
        E2 --> E3["Ex3: sync_fifo.v và top_lab09.v - Bộ đệm hàng đợi FIFO đồng bộ trên board DE25"]
        E3 --> E4["Ex4: uart_tx_fifo.v - Tích hợp bộ đệm FIFO giải tỏa nghẽn kênh truyền UART TX"]
        E4 --> E5["Ex5: tb_sync_fifo_uart_selfcheck.v - Kiểm chứng tự động dồn tải dữ liệu FIFO"]
    end
```

---
### Bài 9.1. Thiết kế Bộ nhớ ROM đồng bộ 16x8 bit (Ex1)

#### 1. Yêu cầu thiết kế
Thiết kế module `sync_rom_16x8` chứa 16 từ $\times$ 8-bit, lưu trữ chuỗi ký tự mẫu `"FPGA_VERILOG_26!"`:
- Ngõ vào địa chỉ `i_addr [3:0]` và chân cho phép đọc `i_en`.
- Dữ liệu ngõ ra `o_data [7:0]` được chốt đồng bộ qua Flip-Flop theo cạnh lên của xung nhịp hệ thống `i_clk`.

#### 2. Đoạn mã mẫu cốt lõi và Khởi tạo mảng nhớ tĩnh
```verilog
reg [7:0] r_rom [0:15];

// 1. Khởi tạo dữ liệu mẫu chuỗi ASCII "FPGA_VERILOG_26!"
initial begin
    r_rom[0]  = 8'h46; // 'F'
    r_rom[1]  = 8'h50; // 'P'
    r_rom[2]  = 8'h47; // 'G'
    r_rom[3]  = 8'h41; // 'A'
    // ... các ký tự tiếp theo trong chuỗi mẫu
    r_rom[15] = 8'h21; // '!'
end

// 2. Đọc đồng bộ theo cạnh lên xung nhịp khi i_en = 1
always @(posedge i_clk) begin
    if (i_en) begin
        o_data <= r_rom[i_addr];
    end
end
```

> [!NOTE]
> **Cơ chế phần cứng tổng hợp**
> Nhờ có thanh ghi chốt ngõ ra theo cạnh xung nhịp `always @(posedge i_clk)`, phần mềm Quartus Prime sẽ nhận diện mảng `r_rom` là một cấu trúc ROM đồng bộ và ưu tiên ánh xạ vào khối **Block RAM M20K** chuyên dụng của chip Intel Agilex 5 thay vì tiêu hao các ô nhớ logic rời rạc (ALM).

*Mã nguồn tham chiếu hoàn chỉnh:* `src/lab09/sync_rom_16x8.v`

**Nhiệm vụ của người học:**
1. Hãy tìm hiểu và viết cú pháp nạp dữ liệu ROM từ tệp text bên ngoài bằng hàm hệ thống `$readmemh("rom_data.hex", r_rom);`.
2. Phân tích sự khác biệt về tài nguyên khi thiết kế ROM tổ hợp không đồng bộ (`always @(*)`) so với ROM đồng bộ.

---

### Bài 9.2. Thiết kế Bộ nhớ Single-Port RAM (Ex2)

#### 1. Yêu cầu thiết kế
Thiết kế module `single_port_ram_16x8` có dung lượng 16 từ $\times$ 8-bit:
- Dùng chung 1 bus địa chỉ `i_addr [3:0]` cho cả hai thao tác đọc và ghi.
- Chân điều khiển `i_we` (Write Enable): Khi `i_we = 1`, dữ liệu `i_din` được ghi vào ô nhớ.
- Hoạt động theo chế độ chuẩn công nghiệp Read-Before-Write (Old Data Read).

#### 2. Đoạn mã mẫu cốt lõi và Cơ chế Read-Before-Write
```verilog
reg [7:0] r_ram [0:15];

always @(posedge i_clk) begin
    if (i_we) begin
        r_ram[i_addr] <= i_din; // Ghi dữ liệu mới vào ô nhớ
    end
    o_dout <= r_ram[i_addr];    // Đọc dữ liệu ra thanh ghi chốt
end
```

> [!NOTE]
> **Cơ chế phần cứng tổng hợp**
> - **Read-Before-Write Mode:** Nhờ cơ chế gán non-blocking `<=`, tại chu kỳ xung nhịp có `i_we = 1`, giá trị xuất ra `o_dout` chính là dữ liệu cũ đang lưu trong ô nhớ trước thời điểm ghi. Giá trị mới `i_din` chỉ xuất hiện trên `o_dout` ở chu kỳ xung nhịp kế tiếp.
> - Đây là hành vi phần cứng nguyên bản (native behavior) của các khối Block RAM M20K, giúp mạch đạt tần số hoạt động cực đại cao nhất.

*Mã nguồn tham chiếu hoàn chỉnh:* `src/lab09/single_port_ram_16x8.v`

**Nhiệm vụ của người học:**
1. Phân tích cách sửa đổi mã nguồn nếu muốn tạo chế độ Write-First (xuất ngay dữ liệu mới `i_din` ra `o_dout` trong cùng chu kỳ ghi) và chỉ rõ mạch MUX phụ trợ mà Quartus phải chèn thêm vào.

---

### Bài 9.3. Thiết kế Simple Dual-Port RAM hai cổng độc lập (Ex3)

#### 1. Yêu cầu thiết kế
Thiết kế module `dual_port_ram_16x8` có 2 cổng truy xuất hoàn toàn độc lập:
- Cổng ghi (Write Port): Nhận `i_wr_addr [3:0]`, `i_wr_data [7:0]`, ghi khi `i_we = 1`.
- Cổng đọc (Read Port): Nhận `i_rd_addr [3:0]`, xuất kết quả ra `o_rd_data [7:0]`.
- Cả hai thao tác đọc và ghi diễn ra đồng thời tại cùng một chu kỳ xung nhịp mà không gây xung đột bus.

#### 2. Đoạn mã mẫu cốt lõi với Hai tiến trình đọc/ghi độc lập
```verilog
reg [7:0] r_ram [0:15];

// 1. Cổng ghi đồng bộ (Write Port)
always @(posedge i_clk) begin
    if (i_we) begin
        r_ram[i_wr_addr] <= i_wr_data;
    end
end

// 2. Cổng đọc đồng bộ (Read Port)
always @(posedge i_clk) begin
    o_rd_data <= r_ram[i_rd_addr];
end
```

> [!NOTE]
> **Cơ chế phần cứng tổng hợp**
> Việc tách bạch thành 2 khối `always` độc lập cho cổng ghi và cổng đọc cho phép bộ tổng hợp tận dụng cấu trúc phần cứng Dual-Port của khối Block RAM M20K. Mảng nhớ này là nền tảng cốt lõi để xây dựng các hàng đợi dữ liệu FIFO tốc độ cao.

*Mã nguồn tham chiếu hoàn chỉnh:* `src/lab09/dual_port_ram_16x8.v`

**Nhiệm vụ của người học:**
1. Phân tích hiện tượng đọc dữ liệu khi xảy ra xung đột địa chỉ (`i_wr_addr == i_rd_addr`) tại chu kỳ có `i_we = 1` trên phần cứng Dual-Port RAM.

---

### Bài 9.4. Thiết kế Hàng đợi FIFO đồng bộ với Con trỏ mở rộng MSB (Ex4 — Trọng tâm)

#### 1. Yêu cầu thiết kế
Thiết kế module `sync_fifo` tham số hóa `DATA_WIDTH` (8-bit) và `ADDR_WIDTH` (4-bit, độ sâu 16 từ):
- Sử dụng con trỏ ghi `r_wr_ptr` và con trỏ đọc `r_rd_ptr` có độ rộng 5-bit (`ADDR_WIDTH + 1`).
- Bật cờ `o_empty = 1` khi hai con trỏ bằng nhau hoàn toàn.
- Bật cờ `o_full = 1` khi hai con trỏ khác nhau ở bit MSB nhưng giống hệt nhau ở các bit địa chỉ còn lại.
- Tích hợp cơ chế bảo vệ: Không cho phép ghi khi hàng đợi đầy (`!o_full`), không cho phép đọc khi hàng đợi rỗng (`!o_empty`).

#### 2. Đoạn mã mẫu cốt lõi và Kỹ thuật con trỏ mở rộng MSB
```verilog
// 1. Nhận diện trạng thái Rỗng và Đầy bằng bit MSB mở rộng
assign o_empty = (r_wr_ptr == r_rd_ptr);
assign o_full  = (r_wr_ptr[ADDR_WIDTH] != r_rd_ptr[ADDR_WIDTH]) &&
                 (r_wr_ptr[ADDR_WIDTH-1:0] == r_rd_ptr[ADDR_WIDTH-1:0]);

// 2. Số phần tử hiện hữu trong FIFO tính bằng hiệu số hai con trỏ
assign o_count = r_wr_ptr - r_rd_ptr;

// 3. Thao tác ghi có bảo vệ chống tràn
always @(posedge i_clk or negedge i_rst_n) begin
    if (!i_rst_n) begin
        r_wr_ptr <= {(ADDR_WIDTH+1){1'b0}};
    end else if (i_wr_en && !o_full) begin
        r_ram[r_wr_ptr[ADDR_WIDTH-1:0]] <= i_wr_data;
        r_wr_ptr <= r_wr_ptr + 1'b1;
    end
end
```

> [!NOTE]
> **Bản chất toán học của Con trỏ mở rộng MSB**
> - **Khi FIFO rỗng:** Hai con trỏ trùng khít nhau ở mọi bit (`r_wr_ptr == r_rd_ptr`).
> - **Khi FIFO đầy:** Con trỏ ghi đã đi trước con trỏ đọc đúng $2^k = 2^4 = 16$ vị trí (với `ADDR_WIDTH = 4`), khiến bit MSB của `r_wr_ptr` bị đảo trạng thái so với `r_rd_ptr`, trong khi các bit địa chỉ thấp lại bằng nhau.
> - Kỹ thuật này bỏ được bộ đếm số lượng riêng biệt để tạo cờ Full/Empty, giúp giảm thời gian lan truyền (Propagation Delay) và cải thiện tần số $f_{\max}$.

*Mã nguồn tham chiếu hoàn chỉnh:* `src/lab09/sync_fifo.v`

**Nhiệm vụ của người học:**
1. Chứng minh biểu thức `o_count = r_wr_ptr - r_rd_ptr` vẫn cho ra kết quả đúng khi con trỏ ghi quay vòng về `0` trong khi con trỏ đọc đang ở giá trị lớn.

---

### Bài 9.5. Ghép nối Hàng đợi FIFO với Bộ phát UART trên kit DE25 (Ex5)

#### 1. Yêu cầu thiết kế
Thiết kế module `uart_tx_fifo` kết hợp `sync_fifo` và `uart_tx` từ Lab 7:
- Cho phép hệ thống nạp cả gói dữ liệu vào FIFO ở xung nhịp 50 MHz mà không phải chờ đường truyền nối tiếp UART rảnh rỗi.
- FSM nội bộ tự động giám sát: Khi có dữ liệu trong FIFO (`!w_fifo_empty`) và UART rảnh (`!w_tx_busy`), FSM tự động đọc từng byte từ FIFO và nạp sang UART TX để phát ra cổng máy tính.
- Tầng đỉnh `top_lab09`: Khi người học bấm nút `KEY[1]`, FSM tự động quét đọc toàn bộ 16 byte từ `sync_rom_16x8` nạp liên tục vào FIFO trong 16 chu kỳ xung nhịp. Dàn `LEDR[4:0]` hiển thị số lượng byte trong FIFO giảm dần khi từng ký tự được phát đi.

#### 2. Đoạn mã mẫu cốt lõi FSM rút dữ liệu từ FIFO sang UART TX
```verilog
case (r_fsm_state)
    FSM_IDLE: begin
        // Khi FIFO có dữ liệu và UART sẵn sàng tiếp nhận -> Kích hoạt đọc byte
        if (!w_fifo_empty && !w_tx_busy) begin
            r_fifo_rd_en <= 1'b1;
            r_fsm_state  <= FSM_READ;
        end
    end
    FSM_READ: begin
        // Chu kỳ chờ RAM xuất dữ liệu hợp lệ ra bus đọc
        r_fsm_state <= FSM_SEND;
    end
    FSM_SEND: begin
        // Chốt dữ liệu đọc được vào thanh ghi và phát lệnh truyền UART
        r_tx_data_reg <= w_fifo_rd_data;
        r_tx_start    <= 1'b1;
        r_fsm_state   <= FSM_WAIT;
    end
    FSM_WAIT: begin
        // Chờ UART phát xong 1 byte (nhận xung w_tx_done)
        if (w_tx_done) r_fsm_state <= FSM_IDLE;
    end
endcase
```

> [!NOTE]
> **Phối hợp nhịp đồng bộ trong hệ thống**
> Trạng thái đệm `FSM_READ` là bắt buộc vì Block RAM có tính chất đọc đồng bộ: dữ liệu chỉ xuất hiện tại ngõ ra `w_fifo_rd_data` sau đúng 1 chu kỳ xung nhịp kể từ khi kích hoạt chân `r_fifo_rd_en`. Việc thiết kế FSM có trạng thái chờ này ngăn chặn hoàn toàn lỗi đọc dữ liệu rác (Stale Data).

*Mã nguồn tham chiếu hoàn chỉnh:* `src/lab09/uart_tx_fifo.v`

**Nhiệm vụ của người học:**
1. Mở phần mềm Serial Terminal trên máy tính, bấm nút `KEY[1]` và quan sát chuỗi ký tự `"FPGA_VERILOG_26!"` xuất hiện trên màn hình.
2. Theo dõi dàn `LEDR[4:0]` hiển thị dung lượng FIFO từ 16 giảm dần về 0.

---

## IV. Tự động hóa kiểm chứng bằng ModelSim (Verification)

Mã nguồn kiểm thử tự động Self-Checking được đóng gói tại `PRACTICE/src/lab09/`. Người học thực hiện biên dịch nghiêm ngặt và kiểm thử bằng tập lệnh:

```powershell
cd "01 - Projects\chinh-sua-giao-trinh-verilog\PRACTICE\src\lab09"
vsim -c -do run_lab09.do
```

### Kết quả kiểm thử tự động ghi nhận
1. **Kiểm tra cú pháp linting (`-vlog01compat -lint`):** Đạt chuẩn `Errors: 0, Warnings: 0` trên toàn bộ 8 tệp RTL và Testbench.
2. **Kiểm thử Các khối bộ nhớ ROM & RAM (`tb_memory_blocks_selfcheck`):**
   - Đọc chính xác các địa chỉ ROM mẫu `0x46` ('F') và `0x41` ('A').
   - Ghi và đọc lại toàn bộ 16 ô nhớ của Single-Port RAM: Khớp 100%.
   - Đọc và ghi đồng thời tại các địa chỉ khác nhau của Dual-Port RAM: `ALL PASS`.
3. **Kiểm thử Synchronous FIFO & UART TX Buffer (`tb_sync_fifo_uart_selfcheck`):**
   - Kiểm tra trạng thái rỗng ban đầu: `Empty = 1, Full = 0, Count = 0`.
   - Ghi 16 phần tử liên tiếp: Báo `Full = 1, Empty = 0, Count = 16`.
   - Thử nghiệm ghi khi đầy: FIFO chặn ghi thành công, dữ liệu không bị ghi đè.
   - Đọc lần lượt 16 phần tử ra: Dữ liệu ra đúng thứ tự từ 1 đến 16, cờ `Empty` bật lên chuẩn xác.
   - Kiểm thử UART TX Buffer: Tiếp nhận 3 byte tức thời từ FIFO và truyền phát trơn tru: `ALL PASS`.

---

## V. Báo cáo sau giờ thực hành (Post-Lab)

Người học hoàn thiện báo cáo phân tích theo các đề mục bắt buộc:
1. **Phân tích tài nguyên phần cứng Block RAM trên Quartus Prime Pro:**
   - Xem báo cáo tổng hợp Compilation Report: Xác định xem các mảng nhớ `r_ram` trong `single_port_ram` và `sync_fifo` được tổng hợp thành các phần tử logic ALM hay được ánh xạ vào các khối nhớ cứng chuyên dụng **M20K Embedded Memory Blocks**.
   - Nêu điều kiện để Quartus tự động nhận diện (infer) một mảng Verilog thành Block RAM phần cứng.
2. **Phân tích dạng sóng thời gian của FIFO trên ModelSim:**
   - Chụp dạng sóng mô phỏng tại thời điểm FIFO chuyển từ 15 phần tử lên 16 phần tử (cờ `o_full` bật lên).
   - Chứng minh giá trị của con trỏ ghi `r_wr_ptr` và con trỏ đọc `r_rd_ptr` khớp hoàn toàn với lý thuyết phân biệt Full/Empty bằng bit MSB.
3. **Thực nghiệm kết nối máy tính trên kit DE25-Standard:**
   - Mở Tera Term hoặc PuTTY ở tốc độ 115200 bps.
   - Bấm nút `KEY[1]`: Quan sát chuỗi ký tự `"FPGA_VERILOG_26!"` xuất hiện trên màn hình máy tính.
   - Quan sát dàn LEDR[4:0] hiển thị dung lượng FIFO từ 16 giảm dần về 0 khi các ký tự được phát đi.

---

## VI. Tiêu chí đánh giá kết quả (Rubric 5 mức)

| Tiêu chí | Trọng số | Mức Đạt (100%) | Mức Khá (80%) | Cần cải thiện (<60%) |
| :--- | :---: | :--- | :--- | :--- |
| **1. Chuẩn bị Pre-Lab** | 20% | Phân tích rõ ràng cơ chế con trỏ mở rộng MSB phân biệt Full/Empty; hiểu rõ đặc tính đọc/ghi của Single-Port và Dual-Port RAM. | Hiểu nguyên lý FIFO nhưng chưa giải thích được điều kiện Full qua bit MSB. | Không chuẩn bị trước sơ đồ hoặc không phân biệt được ROM và RAM. |
| **2. Cấu trúc mã nguồn RTL** | 25% | Thiết kế chuẩn Verilog-2001, con trỏ FIFO mở rộng MSB chuẩn xác, không tạo Latch ngoài ý muốn, linting 0 cảnh báo. | FIFO hoạt động đúng nhưng dùng bộ đếm phụ trợ thay vì con trỏ mở rộng. | Thiết kế tạo Latch hoặc điều kiện Full/Empty bị nhầm lẫn. |
| **3. Mô phỏng Self-Checking** | 25% | Testbench bao quát toàn bộ ca kiểm thử ghi đầy, đọc cạn, chặn ghi khi Full và kiểm tra thứ tự dữ liệu, đạt ALL PASS. | Mô phỏng đúng nhưng kiểm tra dữ liệu bằng mắt, chưa có task đối chiếu tự động. | Mô phỏng phát hiện dữ liệu ra sai thứ tự hoặc cờ Full/Empty không kích hoạt. |
| **4. Triển khai FPGA DE25** | 15% | Nạp kit DE25 thành công; bấm nút nạp chuỗi từ ROM sang FIFO và truyền mượt mà sang terminal máy tính; LEDR hiển thị dung lượng đúng. | Mạch hoạt động nhưng đôi lúc bị mất ký tự do FSM đọc FIFO chưa đồng bộ nhịp với UART. | Không truyền nhận được dữ liệu hoặc gán sai chân phần cứng. |
| **5. Báo cáo & Phân tích chuyên sâu** | 15% | Báo cáo phân tích sâu sắc tài nguyên Block RAM M20K, kèm ảnh chụp dạng sóng và ảnh chụp màn hình Terminal. | Báo cáo đầy đủ nhưng phần phân tích cơ chế ánh xạ Block RAM còn sơ sài. | Báo cáo thiếu ảnh dạng sóng mô phỏng hoặc số liệu thực nghiệm. |

---

## VII. Phụ lục: Khung Giao tiếp Module Khởi tạo (Starter Templates)

> [!NOTE]
> **Quy định Sử dụng Khung Giao tiếp (Starter Skeleton):**
> Phụ lục này chỉ cung cấp **khai báo tên module, tham số (`parameter`) và danh sách cổng giao tiếp (`input`/`output`)** nhằm giúp người học đồng bộ chuẩn tên tín hiệu với Dự án mẫu (*Golden Project Template*) trên kit DE25-Standard và kịch bản kiểm chứng của giảng viên.
> Người học tự xây dựng toàn bộ logic Datapath, Control Path (FSM) và Testbench dựa trên bản phân tích Pre-lab.

### 1. Khung Module `dual_port_ram_16x8` (`dual_port_ram_16x8.v`)

```verilog
`timescale 1ns/1ps
`default_nettype none

module dual_port_ram_16x8 (
    input  wire       i_clk,
    // Cong ghi (Write Port)
    input  wire       i_we,
    input  wire [3:0] i_wr_addr,
    input  wire [7:0] i_wr_data,
    // Cong doc (Read Port)
    input  wire [3:0] i_rd_addr,
    output reg  [7:0] o_rd_data
);

    // Người học hoàn thiện khối Datapath / Control Path tại đây

endmodule

`default_nettype wire
```

### 2. Khung Module `single_port_ram_16x8` (`single_port_ram_16x8.v`)

```verilog
`timescale 1ns/1ps
`default_nettype none

module single_port_ram_16x8 (
    input  wire       i_clk,
    input  wire       i_we,        // Cho phep ghi (Write Enable)
    input  wire [3:0] i_addr,      // Dia chi 4-bit dung chung
    input  wire [7:0] i_din,       // Du lieu ghi vao
    output reg  [7:0] o_dout       // Du lieu doc ra dong bo
);

    // Người học hoàn thiện khối Datapath / Control Path tại đây

endmodule

`default_nettype wire
```

### 3. Khung Module `sync_fifo` (`sync_fifo.v`)

```verilog
`timescale 1ns/1ps
`default_nettype none

module sync_fifo #(
    parameter integer DATA_WIDTH = 8,
    parameter integer ADDR_WIDTH = 4   // Do sau FIFO = 2^ADDR_WIDTH = 16 tu
)(
    input  wire                  i_clk,
    input  wire                  i_rst_n,
    // Cong ghi
    input  wire                  i_wr_en,
    input  wire [DATA_WIDTH-1:0] i_wr_data,
    output wire                  o_full,
    // Cong doc
    input  wire                  i_rd_en,
    output reg  [DATA_WIDTH-1:0] o_rd_data,
    output wire                  o_empty,
    // Giam sat dung luong
    output wire [ADDR_WIDTH:0]   o_count
);

    // Người học hoàn thiện khối Datapath / Control Path tại đây

endmodule

`default_nettype wire
```

### 4. Khung Module `sync_rom_16x8` (`sync_rom_16x8.v`)

```verilog
`timescale 1ns/1ps
`default_nettype none

module sync_rom_16x8 (
    input  wire       i_clk,
    input  wire       i_en,        // Cho phep doc ROM
    input  wire [3:0] i_addr,      // Dia chi 4-bit (16 tu)
    output reg  [7:0] o_data       // Du lieu doc ra chot qua Flip-Flop
);

    // Người học hoàn thiện khối Datapath / Control Path tại đây

endmodule

`default_nettype wire
```

### 5. Khung Module `top_lab09` (`top_lab09.v`)

```verilog
`timescale 1ns/1ps
`default_nettype none

module top_lab09 (
    input  wire        CLOCK_50,
    input  wire [3:0]  KEY,
    input  wire [9:0]  SW,
    output wire [9:0]  LEDR,
    output wire [35:0] GPIO
);

    // Người học hoàn thiện khối Datapath / Control Path tại đây

endmodule

`default_nettype wire
```

### 6. Khung Module `uart_tx_fifo` (`uart_tx_fifo.v`)

```verilog
`timescale 1ns/1ps
`default_nettype none

module uart_tx_fifo #(
    parameter integer FIFO_DEPTH_WIDTH = 4, // Do sau 16 tu
    parameter integer DIV_115200       = 27
)(
    input  wire       i_clk,
    input  wire       i_rst_n,
    // Giao dien nap du lieu vao FIFO tu he thong
    input  wire       i_wr_en,
    input  wire [7:0] i_wr_data,
    output wire       o_fifo_full,
    output wire [4:0] o_fifo_count,
    // Duong truyen UART vat ly ngo ra
    output wire       o_tx,
    output wire       o_tx_busy
);

    // Người học hoàn thiện khối Datapath / Control Path tại đây

endmodule

`default_nettype wire
```

### Danh mục Tệp Kiểm chứng Cần Hoàn thiện

| STT | Tệp Testbench | Yêu cầu Kiểm chứng Tối thiểu |
| :---: | :--- | :--- |
| 1 | `tb_memory_blocks_selfcheck.v` | Biên dịch `vlog -vlog01compat -lint` đạt `0 Errors, 0 Warnings`; tự động kiểm tra các ca biên và báo `ALL PASS`. |
| 2 | `tb_sync_fifo_uart_selfcheck.v` | Biên dịch `vlog -vlog01compat -lint` đạt `0 Errors, 0 Warnings`; tự động kiểm tra các ca biên và báo `ALL PASS`. |
