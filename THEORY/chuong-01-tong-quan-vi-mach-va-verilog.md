---
title: "Chương 1. Tổng quan về Quy trình Thiết kế Vi mạch & Ngôn ngữ Verilog"
chapter: 1
status: verified-pedagogy-v2
created: 2026-11-12
updated: 2026-11-14
standard: "IEEE 1364-2001 / 1364-2005"
examples_dir: "src/ch01/"
tags:
  - verilog
  - chuong-1
  - ic-design-flow
  - simulation-vs-synthesis
  - abstraction-levels
---

# CHƯƠNG 1. TỔNG QUAN VỀ QUY TRÌNH THIẾT KẾ VI MẠCH & NGÔN NGỮ VERILOG

## Mục tiêu chương
Sau khi hoàn thành chương này, người học có thể đạt được các chuẩn đầu ra:
- Phân biệt hai con đường hiện thực phần cứng số: vi mạch chuyên dụng (**ASIC** — *Application-Specific Integrated Circuit*) và mạch mảng phần tử logic khả trình (**FPGA** — *Field-Programmable Gate Array*), nhận biết các bước chính từ đặc tả đến phần cứng.
- Phân biệt ranh giới giữa **Biên dịch (Compilation)**, **Mô phỏng (Simulation)** và **Tổng hợp (Synthesis)**; giải thích được vì sao mã chạy đúng trên trình mô phỏng chưa chắc tổng hợp đúng thành phần cứng.
- Chuyển đổi tư duy lập trình tuần tự (như C/Python) sang **tư duy phần cứng song song** dựa trên các khối mạch vật lý và đường truyền tín hiệu đồng thời.
- Nhận biết các mức trừu tượng trong thiết kế vi mạch (từ mức hệ thống, thuật toán, RTL, mức cổng, mức transistor đến thiết kế vật lý) và sử dụng bốn phong cách mô tả chính trong Verilog (*Behavioral*, *Dataflow*, *Gate-level*, *Structural*) qua mạch mẫu kế thừa.
- Thực hiện quy trình biên dịch, mô phỏng và phân tích dạng sóng cơ bản trên công cụ **ModelSim** bằng tệp kịch bản tự động hóa.


> **Thời lượng dự kiến:** **3 giờ lên lớp / 6 giờ tự học** *(trong khung 40 giờ lý thuyết toàn học phần; Mục 1.2.3–1.2.4 đọc thêm, Switch-level tham khảo chi tiết tại Phụ lục B)*.
---

## 1.1. Luồng thiết kế Vi mạch số (ASIC & FPGA Flow)

> **Mục tiêu mục 1.1:** Phân biệt các bước chính từ bản đặc tả kỹ thuật đến hiện thực phần cứng trên FPGA và ASIC, nhận biết vai trò của RTL, mô phỏng và tổng hợp trong luồng thiết kế.

### 1.1.1. Khái quát và Thách thức trong Thiết kế Phần cứng
Trong công nghệ phần mềm, khi phát hiện lỗi cú pháp hoặc logic, người lập trình có thể chỉnh sửa mã nguồn và biên dịch lại chỉ trong vài giây. Ngược lại, trong kỹ thuật thiết kế vi mạch, quy trình chế tạo phần cứng đòi hỏi tính chính xác ngay từ đầu. 

Một con chip ASIC khi hoàn tất bản vẽ và gửi đến xưởng đúc (*tape-out*) sẽ tiêu tốn hàng triệu đô-la cho bộ mặt nạ quang học cùng chu kỳ chế tạo kéo dài nhiều tháng. Chỉ cần một sai sót nhỏ làm ngắn mạch hoặc sai lệch logic bên trong, toàn bộ lô chip sản xuất có thể trở thành phế phẩm mà không có cách nào nạp vá lỗi như phần mềm. Đối với công nghệ FPGA — cho phép nạp lại cấu hình linh hoạt — nếu thiết kế không tuân thủ nghiêm ngặt quy trình kiểm chứng chuẩn mực, việc dò tìm và khoanh vùng lỗi trong một hệ thống hàng trăm nghìn phần tử logic cũng tiêu tốn rất nhiều thời gian.

Vì vậy, ngành công nghiệp bán dẫn xây dựng quy trình thiết kế dựa trên các công cụ tự động hóa thiết kế điện tử (**EDA** — *Electronic Design Automation*). Luồng thiết kế số đi qua nhiều chặng kiểm tra chặt chẽ trên máy tính trước khi chuyển sang phần cứng vật lý. ASIC và FPGA cùng đi qua các bước chung ở phần đầu (đặc tả, thiết kế RTL, mô phỏng chức năng và tổng hợp logic kèm kiểm chứng tương đương), nhưng quy trình triển khai phía sau rẽ thành hai nhánh khác biệt đáng kể.

```mermaid
flowchart TD
    SPEC["Đặc tả kỹ thuật (Specification)"] --> RTL["Thiết kế RTL bằng Verilog"]
    RTL --> SIM["Functional Simulation & Verification"]
    SIM --> SYN["RTL Synthesis + Equivalence Check"]
    SYN --> FPGA_MAP["Nhánh FPGA: Technology Mapping"]
    SYN --> ASIC_FP["Nhánh ASIC: Floorplan"]
    FPGA_MAP --> FPGA_PR["Place & Route"]
    FPGA_PR --> FPGA_STA["Timing Analysis"]
    FPGA_STA --> FPGA_BIT["Bitstream"]
    FPGA_BIT --> FPGA_BOARD["Nạp và kiểm tra trên FPGA"]
    ASIC_FP --> ASIC_PL["Placement & CTS"]
    ASIC_PL --> ASIC_RT["Routing"]
    ASIC_RT --> ASIC_SIGN["STA, DRC, LVS"]
    ASIC_SIGN --> ASIC_GDS["GDSII & Tape-out"]
```

<p align="center"><em>Hình 1.1: Sơ đồ định hướng quy trình thiết kế vi mạch số (tách riêng nhánh triển khai FPGA và ASIC sau bước tổng hợp; không bao gồm toàn bộ chi tiết sign-off công nghiệp).</em></p>

**Phân tích luồng thiết kế (4 bước):**
1. **Các khối chức năng chính:** Khối thiết kế đầu (Đặc tả, RTL, Mô phỏng, Tổng hợp) và hai nhánh triển khai vật lý (FPGA và ASIC).
2. **Nhiệm vụ từng khối:** Khối đầu chuyển yêu cầu thành mô tả RTL và kiểm chứng tương đương; nhánh FPGA ánh xạ vào tài nguyên khả trình sẵn có; nhánh ASIC thiết kế bố trí vật lý để đúc chip.
3. **Luồng dữ liệu và kiểm chứng:** Từ đặc tả xuống RTL, qua mô phỏng/tổng hợp (có thể quay lại chỉnh sửa RTL nếu phát hiện lỗi chức năng hoặc không đạt mục tiêu định thời), rồi mới rẽ nhánh xuống phần cứng đích.
4. **Nguyên lý vận hành:** Bảo đảm tính đúng đắn về logic trước khi cam kết sang công đoạn vật lý tốn kém.

### 1.1.2. Bản đặc tả và Khâu nhập thiết kế RTL
Mọi dự án phần cứng đều bắt đầu từ **Bản đặc tả kỹ thuật (Specification)**. Tài liệu này xác định rõ các nhóm yêu cầu chính:
- Chức năng cần thực hiện và giao thức truyền thông.
- Danh sách tín hiệu đầu vào và đầu ra.
- Yêu cầu về xung nhịp (**Clock**) và khởi tạo (**Reset**) đối với mạch tuần tự.
- Yêu cầu về thời gian, tần số hoạt động và độ trễ.
- Các ràng buộc về diện tích, công suất và công nghệ triển khai.

*(Lưu ý: số chân nguồn, bố trí chân vật lý và các yêu cầu điện thường thuộc đặc tả giao tiếp hoặc thiết kế vật lý, không mô tả trực tiếp bên trong mã nguồn RTL.)*

Từ bản đặc tả, kỹ sư bước vào khâu **Nhập thiết kế (Design Entry)** bằng cách sử dụng ngôn ngữ Verilog để diễn đạt các khối chức năng ở mức chuyển thanh ghi (**RTL** — *Register Transfer Level*). Về bản chất, **RTL** mô tả mạch số thông qua các thanh ghi lưu trữ trạng thái và các khối logic tổ hợp biến đổi dữ liệu giữa các thanh ghi theo từng nhịp xung đồng hồ (hoặc trực tiếp từ ngõ vào đến ngõ ra đối với mạch tổ hợp). Trong phương pháp luận thiết kế phân cấp (*Top-down Design*), một hệ thống phức tạp luôn được phân rã thành các module con có giao tiếp rõ ràng.

Để làm trục tham chiếu kế thừa xuyên suốt tài liệu, chọn mạch **bộ cộng bán phần 1-bit (`half_adder`)**:
- Ngõ vào: hai bit `i_a`, `i_b`.
- Ngõ ra: bit tổng `o_sum = i_a ^ i_b` và bit nhớ `o_carry = i_a & i_b`.

<div align="center">

| `i_a` | `i_b` | `o_sum` | `o_carry` |
| :---: | :---: | :---: | :---: |
| 0 | 0 | 0 | 0 |
| 0 | 1 | 1 | 0 |
| 1 | 0 | 1 | 0 |
| 1 | 1 | 0 | 1 |

<p align="center"><em>Bảng 1.1: Bảng chân trị của mạch mẫu <code>half_adder</code>.</em></p>

</div>

### 1.1.3. Khâu kiểm chứng Testbench và Xác minh chức năng (Functional Verification)
Sau khi hoàn thành module RTL, cần xây dựng một module độc lập gọi là **Testbench** để kiểm chứng chức năng. Testbench **không phải là phần cứng và không dùng để tổng hợp**, mà là môi trường mô phỏng ảo trên máy tính:
1. Kết nối các đường tín hiệu vào thiết kế cần kiểm tra (**DUT** — *Device Under Test*); Testbench không nhất thiết chỉ có một DUT mà có thể kết nối nhiều module hoặc các mô hình tham chiếu để đối chiếu.
2. Tạo các tín hiệu kích thích (*Stimuli*) phù hợp với loại thiết kế cần kiểm tra: đối với mạch tổ hợp (như `half_adder`), Testbench thay đổi các đầu vào và quan sát đầu ra tương ứng; đối với mạch tuần tự, Testbench thường cần tạo thêm tín hiệu xung nhịp (Clock), tín hiệu khởi tạo (Reset) và các chuỗi kích thích theo thời gian.
3. Đọc dữ liệu phản hồi ở ngõ ra của DUT và đối chiếu với giá trị kỳ vọng (qua bộ kiểm tra Checker hoặc cửa sổ Waveform) để phát hiện lỗi logic.

```mermaid
flowchart LR
    TB["Testbench"] --> STIM["Stimulus"]
    STIM --> DUT["DUT (Thiết kế cần kiểm tra)"]
    DUT --> RESP["Response"]
    RESP --> CHK["Checker / Waveform"]
```

<p align="center"><img src="../assets/ch01/fig01_02_testbench_flow.png" alt="Vai trò của Testbench và tập kích thích trong trình mô phỏng" width="440"/></p>
<p align="center"><em>Hình 1.2: Cấu trúc môi trường kiểm chứng Testbench → Stimulus → DUT → Response → Checker/Waveform trong trình mô phỏng.</em></p>

Quá trình này gọi là **Xác minh chức năng (Functional Verification)** thông qua **mô phỏng chức năng trước tổng hợp (*Pre-synthesis Functional Simulation*)**. Cần phân biệt rõ hai thuật ngữ: **Verification** là kiểm tra thiết kế có đáp ứng đúng bản đặc tả hay không, còn **Validation** là xác nhận sản phẩm/thiết kế có đáp ứng nhu cầu sử dụng thực tế hay không. Trong mô phỏng RTL chức năng thông thường, thiết kế thường được mô phỏng không có độ trễ lan truyền vật lý của các cổng và dây nối; trình mô phỏng vẫn xét các sự kiện và quy tắc thời gian của ngôn ngữ Verilog.

Trong các thiết kế quy mô lớn (SoC), ở mức giới thiệu còn có hai kỹ thuật kiểm chứng mở rộng *(đọc thêm)*:
- **Assertion Verification:** Nhúng các phát biểu kiểm tra tính chất logic trực tiếp vào mã nguồn để phát hiện sớm điều kiện bất thường khi mô phỏng.
- **Formal Verification (Kiểm chứng hình thức):** Kiểm tra các tính chất được mô tả bằng phương pháp toán học, dựa trên mô hình thiết kế và các giả thiết/ràng buộc của môi trường. Nếu tính chất không đúng, công cụ có thể đưa ra một trường hợp phản ví dụ.

### 1.1.4. Các công đoạn vật lý và Hiện thực phần cứng đích *(Giới thiệu)*
Khi mô phỏng chức năng đã đạt chuẩn, thiết kế được đưa qua công cụ tổng hợp (kèm kiểm chứng tương đương *Equivalence Check*) và rẽ nhánh theo đích phần cứng:
- **Hướng FPGA:** Công cụ thực hiện ánh xạ công nghệ vào các khối logic khả trình (**LUT** — *Look-Up Table*), thanh ghi Flip-Flop và khối nhớ nhúng (**BRAM**). Sau đó, bước **Place & Route** xếp đặt các khối vào vị trí vật lý trên chip và nối dây, chạy phân tích định thời và xuất ra tệp cấu hình nhị phân (**Bitstream**, ví dụ `.sof`, `.bit`) để nạp vào chip FPGA.
- **Hướng ASIC:** Thiết kế đi qua bước lập mặt bằng (**Floorplan**), sắp xếp các ô chuẩn (**Standard Cells**) và tổng hợp cây xung nhịp (**CTS** — *Clock Tree Synthesis*), đi dây kim loại (**Routing**), rồi thực hiện kiểm tra định thời (**STA**), quy tắc hình học (**DRC**) và tương đương sơ đồ (**LVS**) trước khi xuất tệp **GDSII** cho xưởng đúc (*chi tiết các bước sign-off vật lý thuộc nội dung đọc thêm*).

<table align="center">
  <thead>
    <tr>
      <th align="center">Tiêu chí so sánh</th>
      <th align="center">Hướng thiết kế FPGA</th>
      <th align="center">Hướng thiết kế ASIC</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td align="left"><strong>Linh kiện đích</strong></td>
      <td align="justify">Bảng tra LUT, Flip-Flop, BRAM và DSP có sẵn trên chip mảng khả trình.</td>
      <td align="justify">Thư viện ô chuẩn (Standard Cell) và đi dây kim loại trực tiếp trên tấm bán dẫn silicon.</td>
    </tr>
    <tr>
      <td align="left"><strong>Chi phí khởi đầu (NRE)</strong></td>
      <td align="justify">Rất thấp; chỉ cần trang bị bo mạch thí nghiệm dùng lại được cho nhiều dự án.</td>
      <td align="justify">Rất cao; chi phí bản quyền công cụ EDA và bộ mặt nạ quang học lên tới hàng triệu USD.</td>
    </tr>
    <tr>
      <td align="left"><strong>Khả năng sửa lỗi sau chế tạo</strong></td>
      <td align="justify">Rất linh hoạt; chỉ cần sửa mã nguồn Verilog và nạp lại tệp Bitstream mới trong vài giây.</td>
      <td align="justify">Thường rất tốn kém và không thể nạp lại trực tiếp như FPGA; mức độ xử lý (như sửa lớp kim loại hay phải làm lại mặt nạ) phụ thuộc vào loại lỗi và khả năng sửa đổi.</td>
    </tr>
    <tr>
      <td align="left"><strong>Hiệu năng &amp; Công suất tiêu thụ</strong></td>
      <td align="justify">Tần số hoạt động thường bị giới hạn hơn do tải ký sinh của mạng chuyển mạch lập trình, nhưng vẫn đáp ứng tốt nhiều ứng dụng.</td>
      <td align="justify">Với cùng chức năng và trong điều kiện thiết kế phù hợp, ASIC thường có khả năng tối ưu tốt hơn về diện tích, công suất và hiệu năng; kết quả thực tế phụ thuộc công nghệ chế tạo, kiến trúc và thư viện cell.</td>
    </tr>
    <tr>
      <td align="left"><strong>Chu kỳ đưa sản phẩm ra thị trường</strong></td>
      <td align="justify">Rất ngắn (tính bằng tuần hoặc tháng), phù hợp làm sản phẩm mẫu (prototyping) hoặc sản xuất số lượng vừa.</td>
      <td align="justify">Dài (từ 12 đến 24 tháng), chỉ mang lại hiệu quả kinh tế cao khi sản xuất với số lượng hàng triệu chip.</td>
    </tr>
  </tbody>
</table>

<p align="center"><em>Bảng 1.2: So sánh toàn diện giữa hai định hướng hiện thực FPGA và ASIC.</em></p>

> [!WARNING]
> **Góc Vi Mạch:**
> Mọi sai sót thiết kế trên chip ASIC sau khi *tape-out* đều dẫn đến tổn thất tài chính rất lớn và làm chậm tiến độ dự án nhiều tháng. Theo các khảo sát phổ biến trong ngành công nghiệp vi mạch (như Wilson Research Group Functional Verification Study), thời gian và nhân lực dành cho khâu kiểm chứng thiết kế (*Verification*) thường chiếm khoảng 60% – 70% tổng nguồn lực của dự án.

> [!NOTE]
> **Ô Tự Kiểm Tra 1.1:**
> 1. Mã nguồn module Testbench có được chuyển đổi thành mạch phần cứng vật lý trong chip ASIC hoặc FPGA không? Tại sao?
> 2. Sự khác biệt lớn nhất giữa tệp cấu hình Bitstream của FPGA và tệp bản vẽ GDSII của ASIC là gì?
> 3. Trong trường hợp nào một dự án nên chọn đích triển khai là FPGA thay vì ASIC?
> 
> *Đáp án gợi ý:*
> 1. Không. Testbench chỉ chạy trên phần mềm mô phỏng để tạo kích thích và đo tín hiệu; công cụ tổng hợp sẽ bỏ qua hoặc báo lỗi nếu nếu cố tổng hợp Testbench.
> 2. Bitstream là chuỗi bit nhị phân nạp cấu hình nối dây và bảng LUT trên chip có sẵn; GDSII là dữ liệu hình học phân lớp chứa bản vẽ các lớp bán dẫn để sản xuất mặt nạ đúc chip.
> 3. Khi cần thử nghiệm nhanh, sản xuất số lượng ít, kinh phí đầu tư ban đầu thấp, hoặc hệ thống cần nâng cấp thuật toán định kỳ sau khi triển khai.

---

## 1.2. Sự khác biệt cốt lõi giữa Mô phỏng (Simulation) và Tổng hợp (Synthesis)

> **Mục tiêu mục 1.2:** Hiểu rõ ranh giới giữa mô hình tính toán sự kiện phần mềm và mạch phần cứng vật lý; nhận diện 3 tình huống quan hệ giữa mô phỏng và tổng hợp.

### 1.2.1. Bản chất sự kiện ảo so với Phần cứng vật lý
Khái niệm quan trọng nhất cần ghi nhớ khi bắt đầu học Verilog là: **Mô phỏng chạy ra kết quả đúng KHÔNG đồng nghĩa với việc đoạn mã đó có thể tổng hợp thành phần cứng hoạt động được.**

- **Trình mô phỏng (Simulator, ví dụ: ModelSim):** Là một phần mềm máy tính diễn giải mã Verilog theo mô hình **hàng đợi sự kiện (Event Queue)** trải dài trên trục thời gian ảo. Các chỉ thị như khai báo trễ `#10`, khối `initial`, hay hàm in ký tự `$display` đều được phần mềm thực thi bình thường theo thời gian mô phỏng.
- **Phân biệt Biên dịch, Khai triển, Mô phỏng và Tổng hợp:** Việc chạy lệnh biên dịch trên ModelSim (`vlog`) thành công **không đồng nghĩa** thiết kế đã được tổng hợp thành phần cứng:
  - **Compilation (Biên dịch):** Kiểm tra cú pháp, phân tích và biên dịch mã để trình mô phỏng có thể thực thi.
  - **Elaboration (Khai triển):** Xác định cấu trúc thiết kế, kết nối module và giải quyết tham số.
  - **Simulation (Mô phỏng):** Thực thi mô hình theo các sự kiện và quy tắc thời gian.
  - **Synthesis (Tổng hợp):** Chuyển mô tả phần cứng có thể tổng hợp thành cấu trúc logic phần cứng (cổng logic, MUX, Flip-Flop, Latch).
- **Về khối `initial`:** `initial` thường được sử dụng trong Testbench và mô phỏng. Một số công cụ FPGA có thể hỗ trợ một số hình thức khởi tạo ban đầu cho thanh ghi hoặc bộ nhớ, tùy thuộc vào công cụ và thiết bị đích. Trong quy trình ASIC RTL thông thường, không nên dùng `initial` để mô tả phần tử nhớ tổng hợp. Trong giáo trình này, sinh viên sử dụng `initial` chủ yếu trong môi trường kiểm chứng, trừ khi nội dung bài học quy định rõ trường hợp khởi tạo được hỗ trợ.

| Tiêu chí | Mô phỏng (Simulation) | Tổng hợp (Synthesis) |
| :--- | :--- | :--- |
| **Mục đích** | Kiểm tra hành vi theo sự kiện và thời gian ảo | Tạo cấu trúc phần cứng (cổng logic, thanh ghi) |
| **Đầu vào** | Mã RTL và Testbench | Mã RTL và ràng buộc / cấu hình đích |
| **Kết quả** | Transcript, dạng sóng (Waveform) | Netlist, báo cáo tài nguyên / tổng hợp |
| **`#delay`** | Có ý nghĩa trong mô phỏng | Bị bỏ qua, không tạo phần cứng trễ tương ứng |
| **`$display`** | Dùng được để in thông tin kiểm chứng | Bị bỏ qua, không tạo phần cứng tương ứng |
| **Testbench** | Môi trường kiểm thử | Không phải thiết kế phần cứng cần tổng hợp |

<p align="center"><em>Bảng 1.2b: Bảng đối chiếu trực tiếp giữa Mô phỏng (Simulation) và Tổng hợp (Synthesis).</em></p>

### 1.2.2. Ba tình huống giữa Mô phỏng và Tổng hợp
Một đoạn mã Verilog khi đối diện với hai công cụ này thường rơi vào một trong 3 tình huống điển hình:
1. **Mô phỏng đúng và tổng hợp được (Synthesizable RTL):** Đoạn mã tuân thủ đúng quy tắc mô hình hóa phần cứng; mô phỏng ra đúng dạng sóng và có thể tổng hợp thành phần cứng tương ứng. Tuy nhiên, **mô phỏng RTL đúng và tổng hợp thành công chưa bảo đảm thiết kế sẽ chạy đúng trong phần cứng vật lý** — vẫn phải xét đến định thời (timing), truyền tín hiệu qua miền xung nhịp (CDC), Reset, các ràng buộc vật lý và kết quả triển khai.
2. **Cấu trúc hướng mô phỏng (Simulation-Only / Non-Synthesizable Constructs):** Đoạn mã dùng các chỉ thị thời gian ảo (`#delay`), vòng lặp không xác định biên, hoặc các câu lệnh chỉ phục vụ mô phỏng (`$display`, khối `initial` trong luồng ASIC thông thường). Với các chỉ thị trễ như `#5`, công cụ tổng hợp sẽ **bỏ qua trễ kèm cảnh báo** (nên phần cứng thật không hề có độ trễ 5 ns như khi mô phỏng).
3. **Tổng hợp được nhưng kết quả mô phỏng sai lệch với phần cứng thật (Simulation-Synthesis Mismatch):** Đây là tình huống rất nguy hiểm trong thiết kế số. Với ví dụ thiếu tín hiệu trong danh sách độ nhạy (`always @(i_a) o_sum = i_a ^ i_b;`), trình mô phỏng **chỉ kích hoạt khối `always` khi `i_a` thay đổi** (khi `i_b` đổi mà `i_a` không đổi, mô phỏng không tính lại `o_sum`); ngược lại, công cụ tổng hợp thường suy luận logic tổ hợp từ biểu thức vế phải nên tạo ra cổng XOR phụ thuộc cả hai đầu vào. Trong Verilog-2001, cần dùng `always @(*)` để tránh lỗi bỏ sót tín hiệu.

> [!IMPORTANT]
> **Ghi nhớ:** Không được xem việc mã Verilog biên dịch và mô phỏng thành công là bằng chứng thiết kế đã tổng hợp đúng. Mã thiết kế cần được kiểm tra cả về hành vi mô phỏng, khả năng tổng hợp và các ràng buộc định thời.

#### Ví dụ 1.1: Phân tích sự khác biệt giữa mô phỏng và tổng hợp logic qua 3 tình huống RTL điển hình
Để bảo đảm kỷ luật **0 Errors, 0 Warnings** trên mã thiết kế sạch, tách riêng mã chuẩn thành tệp `ex01_rtl_good.v` và gom hai tình huống cố ý sai thành tệp phản mẫu (*anti-patterns*) `ex01_antipatterns.v` (lưu ý trước khi biên dịch/tổng hợp rằng công cụ tổng hợp và bộ kiểm tra lint chuyên sâu sẽ phát cảnh báo dự kiến đối với chỉ thị `#5` và danh sách độ nhạy thiếu tín hiệu ở tệp phản mẫu này):

```verilog
// --- Tep A: ex01_rtl_good.v (Ma sach chuan RTL: 0 Errors, 0 Warnings) ---
`timescale 1ns/1ps
`default_nettype none

module ex01_rtl_good (
    input  wire i_a,
    input  wire i_b,
    output wire o_y
);
    assign o_y = i_a & i_b;
endmodule

`default_nettype wire
```

```verilog
// --- Tep B: ex01_antipatterns.v (Tep PHAN MAU - co y chua loi minh hoa) ---
`timescale 1ns/1ps
`default_nettype none

// Tinh huong 2: Dung tre thoi gian ao #5 (assign #5 - inertial delay).
// Simulator giu tre 5 ns, nhung cong cu tong hop se BO QUA #5 (kem canh bao).
module ex01_sim_only (
    input  wire i_a,
    input  wire i_b,
    output wire o_y
);
    assign #5 o_y = i_a & i_b;
endmodule

// Tinh huong 3: Tong hop duoc, NHUNG mo phong lech voi mach that (Mismatch).
// Ly do: thieu i_b trong danh sach do nhay @(i_a).
// Cong cu tong hop van tao cong XOR (i_a ^ i_b), con mo phong bo qua luc i_b doi.
module ex01_mismatch (
    input  wire i_a,
    input  wire i_b,
    output reg  o_sum
);
    always @(i_a) begin
        o_sum = i_a ^ i_b;
    end
endmodule

`default_nettype wire
```

> [!NOTE]
> **Ghi chú kỹ thuật về cơ chế trễ `#5` trong `assign` so với trong `always`:**
> Trong `ex01_sim_only`, sử dụng `assign #5 o_y = i_a & i_b;` (*inertial delay*): mọi thay đổi kéo dài đủ $5\text{ ns}$ sẽ lan truyền ra `o_y` sau đúng $5\text{ ns}$. Nếu viết trễ thủ tục ở đầu khối `always @(i_a or i_b) #5 o_y = i_a & i_b;`, lệnh `#5` sẽ **chặn (block) toàn bộ tiến trình `always`** suốt cửa sổ $5\text{ ns}$: mọi sự kiện thay đổi ngõ vào xảy ra bên trong cửa sổ $5\text{ ns}$ đó đều bị bỏ qua không kích hoạt lại khối, và biểu thức `i_a & i_b` chỉ được lấy mẫu tại thời điểm kết thúc cửa sổ $t + 5\text{ ns}$ (ví dụ `a` đổi lúc $20\text{ ns}$ thì giá trị được lấy mẫu lúc $25\text{ ns}$). Trong cả hai cách viết, công cụ tổng hợp đều bỏ qua `#5` khi tạo phần cứng thật.

Khi chạy kịch bản kiểm chứng `tb_ex01_sim_vs_synth.v` trên ModelSim, kết quả in ra màn hình Transcript như sau:

```text
=== KIEM CHUNG VI DU 1.1: SIMULATION vs SYNTHESIS ===
 Thoi diem | a b | y_good | y_sim(#5) | sum_mismatch | XOR_dung
   10 ns   | 0 0 |   0    |     0     |      0       |    0
   20 ns   | 0 1 |   0    |     0     |      0       |    1  <-- LECH!
   22 ns   | 1 1 |   1    |     0     |      0       |    0  <-- y_sim tre #5
   30 ns   | 1 1 |   1    |     1     |      0       |    0
   40 ns   | 1 0 |   0    |     0     |      0       |    1  <-- LECH!
```

Phân tích kết quả thực nghiệm:
- **Tại thời điểm 22 ns:** Ngay sau khi in mốc `20 ns`, Testbench đổi `a` từ `0 → 1` tại chính `t = 20 ns` rồi đợi `#2` để lấy mẫu tại `22 ns`. Tín hiệu chuẩn `y_good` lập tức phản ứng ra `1`, trong khi `y_sim(#5)` vẫn giữ giá trị `0` vì còn chờ hết trễ mô phỏng `5 ns` (tới mốc `20 + 5 = 25 ns` mới đổi lên `1`, thể hiện ở lần in `30 ns`). Khi tổng hợp sang FPGA/ASIC, công cụ bỏ qua chỉ thị `#5` kèm cảnh báo, nên phần cứng thật không có độ trễ 5 ns này.
- **Tại thời điểm 20 ns và 40 ns:** Chỉ có tín hiệu `i_b` thay đổi còn `i_a` giữ nguyên. Do danh sách độ nhạy `always @(i_a)` thiếu `i_b`, trình mô phỏng không kích hoạt lại khối lệnh và giữ nguyên giá trị cũ `sum_mismatch = 0`. Ngược lại, công cụ tổng hợp phân tích biểu thức logic bên trong và vẫn tạo ra cổng XOR thực tế giữa `i_a` và `i_b`, dẫn đến ngõ ra mạch thật bằng `1`. Đây chính là sự sai lệch nghiêm trọng giữa mô phỏng và phần cứng thật.

### 1.2.3. Các công đoạn bên trong Công cụ Tổng hợp Logic *(Đọc thêm)*
Quá trình biến đổi từ văn bản mã RTL sang sơ đồ cổng diễn ra qua các chặng xử lý nội tại:
1. **Analysis & Elaboration (Phân tích cú pháp & Khai triển):** Kiểm tra ngữ pháp, liên kết các tham số và phân rã các khối cấu trúc phân cấp.
2. **Generic Technology Independent Synthesis (Tổng hợp phần cứng tổng quát):** Chuyển đổi mã nguồn thành lưới cổng logic lý thuyết độc lập công nghệ (mạng logic Boole và Flip-Flop tổng quát).
3. **Logic Optimization (Tối ưu hóa logic):** Áp dụng các định lý đại số Boole để loại bỏ phần tử dư thừa, tối thiểu hóa diện tích và rút ngắn số tầng logic trên đường truyền dữ liệu.
4. **Technology Mapping (Ánh xạ công nghệ):** Thay thế các cổng lý thuyết bằng các phần tử vật lý cụ thể trong thư viện đích (LUT của FPGA hoặc Standard Cell của ASIC).
5. **Kiểm chứng tương đương (Formal Equivalence Checking):** Đối chiếu bằng phương pháp hình thức để xác nhận Netlist sau tổng hợp tương đương về mặt chức năng logic với mô tả RTL ban đầu.

<p align="center"><img src="../assets/ch01/fig01_05_synthesis_stages.png" alt="Các công đoạn bên trong công cụ tổng hợp logic" width="520"/></p>
<p align="center"><em>Hình 1.4: Tiến trình biến đổi từ mã RTL đến mạng cổng công nghệ bên trong bộ tổng hợp.</em></p>

### 1.2.4. Phân tích định thời tĩnh (STA) và Mô phỏng hậu tổng hợp *(Đọc thêm)*
Mô phỏng RTL chức năng ban đầu không phản ánh độ trễ dây dẫn và cổng bán dẫn. Sau tổng hợp và sau triển khai vật lý, các bước kiểm tra định thời được thực hiện:
- **Phân tích định thời tĩnh (STA — Static Timing Analysis):** Công cụ phân tích các đường truyền tín hiệu trong thiết kế dựa trên các ràng buộc định thời (như *Clock period*, *Clock uncertainty*, *Input delay*, *Output delay*, yêu cầu *Setup* và *Hold*), bao gồm các nhóm đường truyền: **Input-to-Register**, **Register-to-Register**, **Register-to-Output** và **Input-to-Output**. Từ đó STA xác định các đường có nguy cơ vi phạm yêu cầu Setup hoặc Hold; đường truyền có thời gian trễ lớn nhất trong một nhóm đường cần xét được gọi là **Critical Path** (đường găng), giúp đánh giá tần số hoạt động tối đa $f_{\max}$ *(chi tiết hai bất đẳng thức Setup và Hold được trình bày ở Chương 9, Mục 9.2)*.
  - **Thời gian thiết lập** (*Setup time*, $T_{su}$): Dữ liệu phải đến và ổn định trước cạnh xung nhịp một khoảng thời gian tối thiểu.
  - **Thời gian duy trì** (*Hold time*, $T_h$): Dữ liệu phải được giữ ổn định sau cạnh xung nhịp một khoảng thời gian tối thiểu.
- **Phân biệt các mức mô phỏng:**
  - **RTL Simulation:** Dùng mã RTL, thường không xét độ trễ vật lý.
  - **Post-synthesis Gate-level Simulation:** Dùng Netlist ngay sau tổng hợp, có thể sử dụng thông tin thời gian phù hợp.
  - **Post-implementation / Post-layout Simulation:** Dùng Netlist sau triển khai vật lý (đặt mạch và đi dây), có thể sử dụng thông tin trễ ký sinh và tệp **SDF** (*Standard Delay Format*) để phát hiện lỗi định thời hoặc xung nhọn (*Glitch*). Mức độ sử dụng mô phỏng hậu tổng hợp/hậu bố trí phụ thuộc vào quy trình thiết kế và công cụ, không nhất thiết bắt buộc cho mọi dự án nhỏ. *(Lưu ý: hiện tượng Race Condition liên quan đến thứ tự xử lý sự kiện mô phỏng và cách viết mã đồng thời sẽ được học ở Chương 3 và Chương 6, tách biệt với lỗi trễ vật lý).*

> [!WARNING]
> **Góc Vi Mạch:**
> Để triệt tiêu nguy cơ sai lệch giữa mô phỏng và tổng hợp đối với mạch tổ hợp, chuẩn Verilog-2001 đưa ra cú pháp `always @(*)` hoặc `always @*`. Cú pháp này yêu cầu trình mô phỏng tự động đưa tất cả các tín hiệu xuất hiện ở vế phải của các phép gán vào danh sách độ nhạy.

> [!NOTE]
> **Ô Tự Kiểm Tra 1.2:**
> 1. Tại sao chỉ thị `#10` rất hữu ích khi viết Testbench nhưng lại bị cấm đưa vào khối mã thiết kế mạch RTL?
> 2. Hiện tượng sai lệch giữa mô phỏng và tổng hợp (Simulation-Synthesis Mismatch) nguy hiểm hơn lỗi không tổng hợp được như thế nào?
> 3. Trong phân tích định thời tĩnh (STA), đường găng (Critical Path) quyết định tham số vật lý quan trọng nào của vi mạch?
> 
> *Đáp án gợi ý:*
> 1. Vì phần cứng vật lý không có linh kiện nào tạo ra trễ nano-giây cố định độc lập với công nghệ và nhiệt độ; trễ phần cứng do điện dung và điện trở ký sinh quyết định, không thể tạo ra bằng dòng lệnh mô phỏng.
> 2. Lỗi không tổng hợp được sẽ bị công cụ EDA phát hiện và chặn lại ngay lập tức. Sai lệch mô phỏng - tổng hợp cho phép mã vượt qua cả hai khâu nhưng mạch thật sản xuất ra hoạt động sai chức năng.
> 3. Đường găng quyết định chu kỳ xung nhịp tối thiểu ($T_{\min}$) và từ đó xác định tần số hoạt động tối đa ($f_{\max} = 1 / T_{\min}$) của con chip.

---

## 1.3. Ngôn ngữ mô tả phần cứng (HDL) & Tư duy phần cứng song song

> **Mục tiêu mục 1.3:** Định hình tư duy thiết kế phần cứng số, nhận biết sự khác biệt bản chất giữa luồng thực thi tuần tự của phần mềm và hoạt động đồng thời của các mạch vật lý.

### 1.3.1. Tư duy Phần cứng Song song khác Lập trình Tuần tự
Rào cản tư duy lớn nhất của người bắt đầu tiếp cận Verilog là thói quen suy nghĩ theo mô hình thực thi tuần tự của các bộ xử lý Von Neumann (ngôn ngữ C, C++, Java, Python): các câu lệnh được thực thi lần lượt từng dòng từ trên xuống dưới, câu lệnh trước kết thúc thì câu lệnh sau mới bắt đầu.

Trong một hệ thống mạch số, mỗi khối logic được hiện thực bằng một vùng silicon chứa các cổng bán dẫn và dây dẫn kim loại thật. Khi toàn mạch được cấp nguồn điện:
- Khối tính toán số học thực hiện phép cộng trên một cụm cổng logic.
- Khối đếm xung nhịp thực hiện chuyển trạng thái trên một cụm Flip-Flop khác.
- Đường dây truyền dữ liệu liên tục lan truyền điện thế theo các định luật vật lý.

Tất cả các thành phần này hoạt động **hoàn toàn đồng thời và liên tục**. Một phép gán ngoài khối thủ tục (như câu lệnh `assign`) tương đương với việc nối một đường dây liên kết logic giữa hai điểm mạch. Do đó, khi viết Verilog, người thiết kế không điều khiển bộ vi xử lý thực thi một chuỗi mệnh lệnh, mà đang **mô tả cấu trúc và hành vi của một hệ thống phần cứng**.

Cần phân biệt hai khái niệm để tránh hiểu nhầm khi chuyển sang Chương 5:
- **Hành vi đồng thời (*Concurrent behavior*):** Các khối `always`, câu lệnh `assign` và các module con được khởi tạo (*module instance*) hoạt động song song với nhau.
- **Thực thi thủ tục (*Procedural execution*):** Các câu lệnh bên trong một khối `begin...end` của `always` có thứ tự thực thi theo quy tắc của ngôn ngữ mô phỏng; tuy nhiên phần cứng được suy diễn không phải là một CPU lần lượt chạy từng lệnh, mà biểu diễn quan hệ logic liên tục giữa các tín hiệu (ví dụ nối tầng các khối tổ hợp):

```verilog
always @(*) begin
    w_sum = i_a + i_b;
    w_y   = w_sum + i_c; // Suy diễn hai tầng cộng nối tiếp, không phải CPU chạy 2 bước
end
```

### 1.3.2. Vai trò của HDL trong Công nghiệp Bán dẫn
Sơ đồ nguyên lý vẫn được sử dụng trong thiết kế số, nhưng khi số lượng transistor trên một vi mạch tăng từ vài nghìn lên hàng tỷ phần tử, việc vẽ tay sơ đồ chi tiết cho toàn hệ thống trở nên kém khả thi. Ngôn ngữ HDL giúp mô tả, tái sử dụng, kiểm chứng và quản lý các hệ thống quy mô lớn hiệu quả hơn:
- Cho phép mô hình hóa hệ thống ở nhiều cấp độ: từ giải thuật trừu tượng cấp cao xuống tới mức cổng bán dẫn chi tiết.
- Cho phép kiểm chứng tự động toàn diện bằng mô phỏng máy tính trước khi gửi sản xuất.
- Độc lập với công nghệ chế tạo: cùng một tệp mã RTL có thể tổng hợp sang nhiều công nghệ FPGA hoặc thư viện ASIC khác nhau.
- Tạo điều kiện đóng gói và tái sử dụng các khối thiết kế (**IP Core**). *(Lưu ý: `module` chỉ là đơn vị mô tả trong ngôn ngữ Verilog, không đồng nhất hoàn toàn với IP Core; một IP Core là khối thiết kế hoàn chỉnh có thể tái sử dụng, ở dạng RTL gọi là soft IP, dạng netlist hoặc dạng vật lý gọi là hard IP).*

### 1.3.3. Các Ngôn ngữ Mô tả Phần cứng Phổ biến
Trong nền công nghiệp thiết kế vi mạch toàn cầu, các ngôn ngữ HDL chính bao gồm:
- **Verilog HDL (IEEE 1364):** Có cú pháp súc tích gần gũi với ngôn ngữ C, chu kỳ học tập nhanh, được áp dụng rộng rãi trong thiết kế mạch số thương mại và viễn thông.
- **VHDL (IEEE 1076):** Phát triển từ chương trình VHSIC của Bộ Quốc phòng Hoa Kỳ, hệ thống kiểu dữ liệu rất chặt chẽ, kiểm tra lỗi nghiêm ngặt khi biên dịch. Cả Verilog và VHDL đều được sử dụng phổ biến trong công nghiệp; việc lựa chọn phụ thuộc vào hệ sinh thái, tổ chức và dự án.
- **SystemVerilog (IEEE 1800):** Sự tiến hóa hợp nhất của Verilog, vừa tăng cường tính an toàn cho mã thiết kế RTL, vừa tích hợp mô hình hướng đối tượng (OOP) và kiểm chứng ngẫu nhiên có ràng buộc theo phương pháp luận UVM.

> [!NOTE]
> **Kiến thức mở rộng — SystemC và Chisel:**
> Ngoài ba ngôn ngữ trên, trong thiết kế hệ thống còn có **SystemC** (thư viện C++ và môi trường mô hình hóa hệ thống, thường dùng ở mức kiến trúc và *Transaction-Level Modeling* — TLM) và **Chisel** (ngôn ngữ xây dựng phần cứng dựa trên Scala, thường sinh ra mã Verilog để đưa vào các công cụ thiết kế tiếp theo).

> [!WARNING]
> **Góc Vi Mạch:**
> Đừng bao giờ viết code Verilog như một chuỗi thuật toán xử lý dữ liệu. Trước khi viết bất kỳ một dòng mã nào, cần phác họa được cấu trúc phần cứng tương ứng: có bao nhiêu cổng logic, bao nhiêu thanh ghi chốt dữ liệu, và tín hiệu đồng hồ nào điều khiển chuyển mạch.

> [!NOTE]
> **Ô Tự Kiểm Tra 1.3:**
> 1. Nếu trong cùng một module Verilog khi viết hai câu lệnh `assign y1 = a & b;` và `assign y2 = c | d;`, thứ tự câu nào viết trước câu nào viết sau có làm thay đổi hoạt động của mạch phần cứng không? Tại sao?
> 2. Điểm khác biệt lớn nhất về mục đích sử dụng giữa Verilog và SystemVerilog trong quy trình công nghiệp là gì?
> 
> *Đáp án gợi ý:*
> 1. Không thay đổi. Hai câu lệnh `assign` mô tả hai cổng logic độc lập tồn tại song song trong phần cứng; thứ tự viết trong văn bản không quyết định thứ tự thực thi vật lý.
> 2. Verilog chủ yếu dùng mô tả phần cứng ở mức RTL; SystemVerilog vừa mở rộng mạnh cho **thiết kế RTL an toàn hơn** (bổ sung `logic`, `always_comb`, `always_ff`, `enum`, `interface` — xem Chương 9, Mục 9.6), vừa bổ sung lập trình hướng đối tượng (OOP), kiểm chứng ngẫu nhiên có ràng buộc và chuẩn **UVM** phục vụ xác minh chức năng chuyên sâu.

---

## 1.4. Tổng quan về Verilog HDL và các chuẩn IEEE

> **Mục tiêu mục 1.4:** Nắm bắt lịch sử tiến hóa của các chuẩn Verilog và kiểm soát các lỗi suy diễn ngầm định nguy hiểm của ngôn ngữ.

### 1.4.1. Lịch sử Tiến hóa và Các Mốc Chuẩn hóa IEEE
Verilog được tạo ra vào giữa thập niên 1980 bởi Phil Moorby tại Gateway Design Automation ban đầu như một ngôn ngữ phục vụ bộ mô phỏng Verilog-XL. Sau khi được mở công khai cho cộng đồng, ngôn ngữ được tổ chức IEEE chuẩn hóa qua các mốc:
1. **IEEE 1364-1995 (Verilog-95):** Bản chuẩn hóa đầu tiên. Khai báo cổng vào/ra còn rời rạc và rườm rà, chưa hỗ trợ mảng đa chiều cho bộ nhớ.
2. **IEEE 1364-2001 (Verilog-2001):** Bản nâng cấp mang tính bước ngoặt, đưa Verilog trở thành ngôn ngữ thiết kế RTL chủ lực. Các bổ sung cốt lõi gồm: khai báo cổng gộp theo kiểu ANSI (**ANSI-style port declaration**), danh sách độ nhạy tự động `always @(*)`, từ khóa hằng số phạm vi cục bộ `localparam`, cấu trúc `generate` để sinh phần cứng lặp lại, xử lý toán học có dấu `signed`, và mảng 2 chiều.
3. **IEEE 1364-2005 (Verilog-2005):** Bản hiệu đính kỹ thuật, bổ sung hàm tính logarit cơ số 2 `$clog2` (phục vụ tính độ rộng bus tham số hóa) và kiểu dây đơn nguồn lái `uwire`. *(Lưu ý: `$clog2` không thuộc chuẩn Verilog-2001; nếu dự án yêu cầu biên dịch thuần Verilog-2001 thì không dùng trực tiếp `$clog2` mà cần giải pháp thay thế tương thích như Constant Function.)*
4. **IEEE 1800 (SystemVerilog):** SystemVerilog được chuẩn hóa lần đầu là **IEEE 1800-2005**. Từ **IEEE 1800-2009**, chuẩn Verilog (`IEEE 1364`) được hợp nhất vào `IEEE 1800` và `IEEE 1364` không còn được duy trì độc lập.

*Toàn bộ giáo trình này sử dụng thống nhất tập con chuẩn **Verilog (IEEE Std 1364-2001/2005)**; khả năng hỗ trợ từng cú pháp cụ thể vẫn phụ thuộc vào công cụ, phiên bản và thiết bị đích.*

### 1.4.2. Các Lỗi Ngầm định Dễ Gặp trong Verilog
Verilog là một ngôn ngữ "lỏng" về mặt kiểu dữ liệu (*weakly typed language*). Ngôn ngữ cho phép một số cơ chế suy diễn tự động nhằm tạo sự linh hoạt, nhưng đây cũng chính là nguồn gốc của các lỗi thiết kế tiềm ẩn:
- **Ngầm định tạo dây dẫn 1-bit (`implicit wire`):** Nếu một tín hiệu chưa được khai báo trước đó mà xuất hiện ở ngõ ra của một phép khởi tạo module hoặc vế phải phép gán (ví dụ viết `assign o_y = i_a & i_bb;` khi gõ nhầm tên `i_b` thành `i_bb`), trong cấu hình mặc định, trình biên dịch Verilog có thể tự động tạo ra một đường dây kiểu `wire` độ rộng 1-bit thay vì báo lỗi ngay. Nếu tín hiệu đó thực tế là một bus dữ liệu nhiều bit, các bit cao sẽ bị cắt bỏ âm thầm mà không làm dừng biên dịch.
- **Tự động ép kiểu độ rộng bit và dấu:** Khi gán giữa hai bus khác độ rộng, các bit cao bị cắt bỏ nếu bus đích hẹp hơn; ngược lại, nếu bus đích rộng hơn, biểu thức chỉ được **mở rộng bit dấu (*sign-extension*) khi mọi toán hạng trong biểu thức đều có dấu (`signed`)**, còn nếu có bất kỳ toán hạng không dấu nào thì biểu thức được mở rộng bù `0`. Quy tắc khai báo `net`/`variable`, độ rộng biểu thức và `signed`/`unsigned` sẽ được học chi tiết ở Chương 2 và Chương 3.

Để phòng tránh triệt để hai nhóm lỗi này, kỹ sư thiết kế cần tuân thủ hai quy tắc kỷ luật:
1. Đặt chỉ thị biên dịch `` `default_nettype none `` ở đầu các tệp mã nguồn để bắt buộc mọi tín hiệu phải được khai báo tường minh.
2. Luôn bật cờ kiểm tra nghiêm ngặt `-lint` của công cụ biên dịch để phát hiện sớm các cảnh báo về không đồng nhất độ rộng bit.

> [!WARNING]
> **Góc Vi Mạch:**
> Trong môi trường công nghiệp, cảnh báo (Warning) trong khâu biên dịch RTL được xử lý nghiêm ngặt như lỗi (Error). Mục tiêu của mọi tệp thiết kế chuẩn là đạt **`0 Errors, 0 Warnings`** (ngoại lệ duy nhất là các tệp phản mẫu `_bug` / `_antipatterns` cố ý tạo lỗi để minh họa — xem Phụ lục C).

> [!NOTE]
> **Ô Tự Kiểm Tra 1.4:**
> 1. Việc đưa khai báo danh sách cổng theo kiểu ANSI (**ANSI-style port declaration**) trong chuẩn Verilog-2001 mang lại lợi ích gì so với chuẩn Verilog-95 cũ?
> 2. Nếu bỏ qua chỉ thị `` `default_nettype none ``, điều gì sẽ xảy ra khi khi gõ nhầm tên một tín hiệu bus 8-bit trong một module?
> 
> *Đáp án gợi ý:*
> 1. Cho phép gộp khai báo chiều (input/output), kiểu dữ liệu (wire/reg) và độ rộng bit vào cùng một dòng ngay tại danh sách cổng, giúp mã ngắn gọn, trực quan và loại bỏ trùng lặp dễ gây lỗi.
> 2. Tên gõ nhầm tạo một đường dây `wire` ngầm định rộng **1 bit** nối vào cổng 8 bit; **7 bit còn lại** của cổng không có nguồn lái (trạng thái trở kháng cao `z`), và trình biên dịch thường chỉ phát cảnh báo lệch độ rộng cổng mà không dừng báo lỗi, gây sai chức năng khó truy vết.

---

## 1.5. Các cấp độ trừu tượng và phong cách mô hình hóa trong Verilog

> **Mục tiêu mục 1.5:** Phân biệt khái niệm mức độ trừu tượng phần cứng (*Levels of Abstraction*) với phong cách mô hình hóa (*Modeling Styles*); sử dụng bốn phong cách mô tả chính (*Behavioral*, *Dataflow*, *Gate-level*, *Structural*) và nhận biết mức *Switch-level* qua các mạch mẫu kế thừa.

### 1.5.1. Tháp Cấp độ Trừu tượng Phần cứng (Levels of Abstraction)
Trong kỹ thuật số, một thiết kế phức tạp được nhìn nhận dưới nhiều mức độ chi tiết khác nhau, từ mô tả hệ thống, thuật toán, RTL, mức cổng, mức transistor đến thiết kế vật lý:

<p align="center"><img src="../assets/ch01/fig01_abstraction_levels_pyramid.png" alt="Tháp 6 cấp độ trừu tượng phần cứng từ System Level xuống Physical Layout" width="780"/></p>
<p align="center"><em>Hình 1.5: Tháp các cấp độ trừu tượng phần cứng (Levels of Abstraction), trong đó cấp <strong>Register Transfer Level (RTL)</strong> là trọng tâm của thiết kế vi mạch số bằng Verilog.</em></p>

Tầng **RTL (Register Transfer Level)** là trung tâm của kỹ thuật vi mạch hiện đại: thiết kế được đặc tả thông qua trạng thái lưu trữ của các thanh ghi và các hàm logic tổ hợp biến đổi dữ liệu giữa các thanh ghi theo từng chu kỳ xung nhịp.

```mermaid
flowchart LR
    IN["Ngõ vào (Inputs)"] --> COMB["Logic tổ hợp (Combinational Logic)"]
    COMB --> FF["Thanh ghi / Flip-Flop"]
    CLK["Clock & Reset"] --> FF
    FF --> OUT["Ngõ ra (Outputs)"]
```

<p align="center"><em>Hình 1.6: Sơ đồ khối kiến trúc RTL điển hình gồm mạch logic tổ hợp và thanh ghi lưu trữ.</em></p>

**Phân tích kiến trúc RTL (4 bước):**
1. **Các khối chức năng:** Khối logic tổ hợp tính toán hàm Boole và khối thanh ghi (Flip-Flop) lưu trữ trạng thái.
2. **Nhiệm vụ từng khối:** Logic tổ hợp xử lý dữ liệu ngõ vào tức thời; thanh ghi chốt và giữ giá trị ổn định giữa các cạnh xung nhịp.
3. **Luồng tín hiệu:** Dữ liệu đi từ ngõ vào qua logic tổ hợp tới ngõ vào D của thanh ghi; tín hiệu `Clock` điều khiển thời điểm lấy mẫu, tín hiệu `Reset` đưa thanh ghi về trạng thái ban đầu.
4. **Nguyên lý vận hành:** Toàn mạch phối hợp đồng bộ để tách biệt khâu tính toán và khâu lưu trữ, giúp hệ thống hoạt động ổn định theo tần số xung nhịp.

### 1.5.2. Phân loại Phong cách Mô hình hóa và Mạch mẫu `half_adder`
Cần phân biệt rõ hai khái niệm: **Levels of Abstraction** phản ánh mức độ chi tiết của phần cứng, còn **Modeling Styles** thể hiện cách sử dụng cú pháp Verilog để mô tả phần cứng đó. Đặc biệt, các phong cách mô tả có thể kết hợp trong cùng một thiết kế chứ không loại trừ lẫn nhau. Có thể phân thành ba nhóm:
- **Nhóm mô tả RTL:** *Behavioral* (mô tả hành vi bằng khối thủ tục `always`) và *Dataflow* (mô tả quan hệ dữ liệu bằng phép gán liên tục `assign`).
- **Nhóm mô tả cấu trúc:** *Gate-level* (dùng các cổng nguyên thủy `and`, `or`, `xor`, `not` hoặc cấu trúc phân cấp) và *Structural* (phương pháp kết nối các module/thành phần với nhau, không phải một cấp độ trừu tượng độc lập ngang hàng).
- **Nhóm mô hình mức transistor *(Đọc thêm / Tham khảo)*:** *Switch-level* (mô tả bằng `pmos`, `nmos`, `cmos`, chỉ yêu cầu nhận biết trong Chương 1; xem chi tiết tại Phụ lục B).

Xét mạch `half_adder` (Bảng 1.1) được hiện thực trong tệp `ex02_half_adder_styles.v`:

#### 1. Phong cách Mức cổng (Gate-level Modeling)
Mô tả mạch bằng cách gọi trực tiếp các phần tử cổng nguyên thủy (*built-in primitives*) của Verilog (`xor`, `and`, `or`, `not`). Cách viết này ánh xạ 1-1 với sơ đồ nguyên lý mạch logic:

```verilog
`timescale 1ns/1ps
`default_nettype none

module half_adder_gate (
    input  wire i_a,
    input  wire i_b,
    output wire o_sum,
    output wire o_carry
);
    xor u_xor (o_sum,   i_a, i_b);
    and u_and (o_carry, i_a, i_b);
endmodule

`default_nettype wire
```

#### 2. Phong cách Mức luồng dữ liệu (Dataflow Modeling)
Sử dụng câu lệnh gán liên tục `assign` kết hợp các toán tử logic và số học. Phong cách này diễn tả trực tiếp cách tín hiệu chạy qua các phép toán logic, rất gọn gàng và tối ưu cho các biểu thức tổ hợp:

```verilog
module half_adder_dataflow (
    input  wire i_a,
    input  wire i_b,
    output wire o_sum,
    output wire o_carry
);
    assign o_sum   = i_a ^ i_b;
    assign o_carry = i_a & i_b;
endmodule
```

#### 3. Phong cách Mức hành vi (Behavioral Modeling)
Mô tả mạch thông qua giải thuật xử lý bên trong khối thủ tục `always`. Với mạch tổ hợp, sử dụng danh sách độ nhạy tự động `always @(*)` và các biến ngõ ra phải được khai báo kiểu `reg`:

```verilog
module half_adder_behav (
    input  wire i_a,
    input  wire i_b,
    output reg  o_sum,
    output reg  o_carry
);
    always @(*) begin
        o_sum   = i_a ^ i_b;
        o_carry = i_a & i_b;
    end
endmodule
```

#### 4. Phong cách Mức cấu trúc phân cấp (Structural Modeling)
Không trực tiếp tính toán biểu thức logic bên trong, mà đóng vai trò liên kết: khởi tạo (*instantiate*) các module con đã thiết kế sẵn và kết nối dây dẫn giữa chúng. Đây là phương pháp chủ đạo để ghép nối các khối lớn trong thiết kế vi mạch. *(Lưu ý: Trong ví dụ dưới đây, hai module con `cell_xor2` và `cell_and2` được mô tả bằng Dataflow; điều này minh họa rằng thiết kế phân cấp Structural thường kết hợp nhiều phong cách mô tả bên trong các khối con, chứ không phải một phong cách tách biệt hoàn toàn.)*

```verilog
module cell_xor2 (input wire i_x, i_y, output wire o_z);
    assign o_z = i_x ^ i_y;
endmodule

module cell_and2 (input wire i_x, i_y, output wire o_z);
    assign o_z = i_x & i_y;
endmodule

module half_adder_struct (
    input  wire i_a,
    input  wire i_b,
    output wire o_sum,
    output wire o_carry
);
    cell_xor2 u_sum   (.i_x(i_a), .i_y(i_b), .o_z(o_sum));
    cell_and2 u_carry (.i_x(i_a), .i_y(i_b), .o_z(o_carry));
endmodule
```

#### 5. Phong cách Mức chuyển mạch transistor (Switch-level Modeling — Tham khảo)
Mô tả mạch ở tầng vật lý thấp nhất bằng các khóa chuyển mạch transistor **PMOS** và **NMOS** công nghệ CMOS gắn vào đường cấp nguồn `supply1` (Vdd) và `supply0` (Gnd) — ví dụ ghép 4 cổng `cmos_nand2` và 1 cổng đảo `cmos_inv` để hiện thực `half_adder_switch`. Vì phong cách này không dùng trong luồng tổng hợp RTL hiện đại, toàn văn mã nguồn cài đặt (`src/appB/ex01_switch_level_cmos.v`), phân tích bán dẫn và các toán tử độ mạnh tín hiệu được tách gọn sang **[Phụ lục B](phu-luc-b-switch-level-udp-va-strength.md)** để tập trung tối đa thời lượng Chương 1 cho bốn phong cách cốt lõi trên.

<table align="center">
  <thead>
    <tr>
      <th align="center">Nhóm mô hình</th>
      <th align="center">Phong cách mô hình</th>
      <th align="center">Từ khóa đặc trưng</th>
      <th align="center">Khả năng tổng hợp RTL</th>
      <th align="center">Ứng dụng điển hình</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td align="left" rowspan="2"><strong>Mô tả RTL</strong></td>
      <td align="left"><strong>Behavioral</strong></td>
      <td align="center"><code>always</code>, <code>if-else</code>, <code>case</code></td>
      <td align="center">Rất tốt (khi tuân thủ chuẩn)</td>
      <td align="justify">Mô tả mạch tuần tự, máy trạng thái FSM, logic có điều kiện phức tạp.</td>
    </tr>
    <tr>
      <td align="left"><strong>Dataflow</strong></td>
      <td align="center"><code>assign</code>, toán tử <code>^ &amp; | ?:</code></td>
      <td align="center">Tổng hợp tốt khi không dùng trễ (<code>#delay</code>) và tránh toán tử không tổng hợp được (<code>/</code>, <code>%</code>, <code>**</code> với biến)</td>
      <td align="justify">Mô tả mạch tổ hợp, biểu thức Boole, dồn kênh MUX, phép toán số học bus.</td>
    </tr>
    <tr>
      <td align="left" rowspan="2"><strong>Mô tả cấu trúc</strong></td>
      <td align="left"><strong>Gate-level</strong></td>
      <td align="center"><code>and</code>, <code>or</code>, <code>xor</code>, <code>not</code></td>
      <td align="center">Tổng hợp được (netlist)</td>
      <td align="justify">Xuất hiện trong tệp Netlist sau tổng hợp hoặc khi cần chèn cell chuyên biệt.</td>
    </tr>
    <tr>
      <td align="left"><strong>Structural</strong></td>
      <td align="center">Khởi tạo module <code>u_name (...)</code></td>
      <td align="center">Rất tốt</td>
      <td align="justify">Tích hợp hệ thống phân cấp tầng trên cùng (Top-level Integration), kết hợp các khối con.</td>
    </tr>
    <tr>
      <td align="left"><strong>Transistor *(Đọc thêm)*</strong></td>
      <td align="left"><strong>Switch-level</strong></td>
      <td align="center"><code>pmos</code>, <code>nmos</code>, <code>cmos</code></td>
      <td align="center">Không dùng cho tổng hợp RTL</td>
      <td align="justify">Thiết kế thư viện ô chuẩn tùy biến (Custom Standard Cell Library) — tham khảo Phụ lục B.</td>
    </tr>
  </tbody>
</table>

<p align="center"><em>Bảng 1.3: Bảng đối chiếu các phong cách mô hình hóa trong Verilog theo 3 nhóm.</em></p>

#### Ví dụ 1.2: Thiết kế mạch cộng bán phần 1-bit theo 5 phong cách mô hình hóa Verilog
Để xác minh 5 phong cách trên mô tả hoàn toàn cùng một chức năng logic, đưa cả 5 module vào cùng một Testbench `tb_ex02_half_adder_compare.v`. Kết quả chạy trên ModelSim:

```text
=== DOI CHIEU 5 PHONG CACH HALF ADDER ===
a b | Behav | Dataflow | Gate | Struct | Switch | Trang thai
0 0 |  0 0  |   0 0    | 0 0  |  0 0   |  0 0   | PASS
0 1 |  1 0  |   1 0    | 1 0  |  1 0   |  1 0   | PASS
1 0 |  1 0  |   1 0    | 1 0  |  1 0   |  1 0   | PASS
1 1 |  0 1  |   0 1    | 0 1  |  0 1   |  0 1   | PASS
KET LUAN: Ca 5 phong cach khop nhau 100% (0 loi).
```

### 1.5.3. Kế thừa Mạch Tổ hợp thành Thiết kế RTL có Thanh ghi *(Ví dụ xem trước)*
Trong hệ thống số thực tế, các khối tổ hợp không đứng cô lập mà thường được chốt ngõ ra bằng các thanh ghi Flip-Flop theo xung đồng hồ (*Clock*). Mô hình chuẩn của vi mạch số là: **Logic tổ hợp + Thanh ghi lưu trạng thái**.

#### Ví dụ 1.3: Thiết kế mạch cộng bán phần có thanh ghi ngõ ra (`half_adder_rtl_sync` — Preview Chương 6)
Đây là một khối RTL gồm mạch tổ hợp và các thanh ghi đầu ra (`ex03_half_adder_rtl_sync.v`). Dữ liệu đầu vào được xử lý bởi mạch tổ hợp (`half_adder_dataflow`), sau đó được lưu vào các Flip-Flop tại cạnh lên của xung clock (`posedge i_clk`). Các Flip-Flop sử dụng **reset bất đồng bộ mức thấp** (`negedge i_rst_n`) để đưa đầu ra về `0` khi reset được kích hoạt.

*(Lưu ý sư phạm: Cơ chế cạnh clock, Flip-Flop và Reset đồng bộ/bất đồng bộ sẽ được trình bày đầy đủ ở **Chương 6**. Tại Chương 1, sinh viên chỉ cần nhận biết bốn điểm: mạch tổ hợp tạo kết quả, thanh ghi lưu kết quả, ngõ ra chỉ cập nhật theo cạnh clock, và Reset có thể làm thay đổi trạng thái lưu trữ.)*

<p align="center"><img src="../assets/ch01/fig01_half_adder_rtl_sync_arch.png" alt="Kiến trúc bộ cộng bán phần đồng bộ half_adder_rtl_sync" width="780"/></p>
<p align="center"><em>Sơ đồ khối phần cứng của module <code>half_adder_rtl_sync</code>: lõi tổ hợp <code>half_adder_dataflow</code> kết nối tới cặp D-FF chốt ngõ ra đồng bộ theo <code>posedge i_clk</code> và xóa bất đồng bộ mức thấp <code>negedge i_rst_n</code>.</em></p>

```verilog
`timescale 1ns/1ps
`default_nettype none

module half_adder_rtl_sync (
    input  wire i_clk,
    input  wire i_rst_n,
    input  wire i_a,
    input  wire i_b,
    output reg  o_sum,
    output reg  o_carry
);
    wire w_sum_comb;
    wire w_carry_comb;

    // Ke thua truc tiep loi to hop tu Vi du 1.2
    half_adder_dataflow u_comb (
        .i_a     (i_a),
        .i_b     (i_b),
        .o_sum   (w_sum_comb),
        .o_carry (w_carry_comb)
    );

    // Thanh ghi ngo ra dong bo theo xung clock, Reset bat dong bo muc thap
    always @(posedge i_clk or negedge i_rst_n) begin
        if (!i_rst_n) begin
            o_sum   <= 1'b0;
            o_carry <= 1'b0;
        end else begin
            o_sum   <= w_sum_comb;
            o_carry <= w_carry_comb;
        end
    end
endmodule

`default_nettype wire
```

Kết quả mô phỏng trên ModelSim qua tệp `tb_ex03_half_adder_rtl_sync.v` (chu kỳ clock $10\text{ ns}$, cạnh lên tại $25, 35, 45, 55, 65\text{ ns}$) khẳng định ngõ ra cập nhật đúng sau mỗi cạnh lên xung clock **và bị xóa về `0` tức thời tại mốc `59 ns` khi hạ `rst_n = 0` giữa chu kỳ clock** (chưa đến cạnh lên `65 ns`), chứng minh trực tiếp bản chất **Reset bất đồng bộ** (mở đường cho Bài 1.10):

```text
=== KIEM CHUNG VI DU 1.3: HALF ADDER RTL DONG BO ===
Thoi diem | rst_n a b | o_sum o_carry | Ghi chu
   26 ns  |   1   0 0 |   0     0     | Chot tai canh len clk
   36 ns  |   1   0 1 |   1     0     | Chot tai canh len clk
   46 ns  |   1   1 0 |   1     0     | Chot tai canh len clk
   56 ns  |   1   1 1 |   0     1     | Chot tai canh len clk
   59 ns  |   0   1 1 |   0     0     | Reset bat dong bo giua chu ky!
KET LUAN: Mach dong bo RTL chot dung va xoa Reset bat dong bo tuc thoi (0 loi).
```

### 1.5.4. Ôn tập Kỹ thuật Số: Bộ chọn kênh MUX 2:1 theo 4 Phong cách Thiết kế

#### Ví dụ 1.4: Thiết kế bộ chọn kênh MUX 2:1 theo 4 phong cách mô hình hóa
Để củng cố kỹ năng mô hình hóa, xây dựng bộ chọn kênh 1-bit MUX 2:1 ($y = sel \cdot d_1 + \overline{sel} \cdot d_0$) bằng 4 phong cách song song trong `ex04_mux2_styles_compare.v`:
1. **`mux2_gate` (Mức cổng cơ bản):** Cổng `not`, `and`, `or`.
2. **`mux2_nand` (Cổng phổ quát NAND2):** Biến đổi De Morgan chỉ dùng đúng 4 cổng `nand`.
3. **`mux2_dataflow` (Mức luồng dữ liệu):** Dùng toán tử điều kiện `assign o_y = i_sel ? i_d1 : i_d0;`.
4. **`mux2_behav` (Mức hành vi):** Dùng `always @(*)` kết hợp rẽ nhánh `if-else`.

```verilog
`timescale 1ns/1ps
`default_nettype none

module mux2_gate (input wire i_d0, i_d1, i_sel, output wire o_y);
    wire w_sel_n, w_t0, w_t1;
    not u_inv  (w_sel_n, i_sel);
    and u_and0 (w_t0, i_d0, w_sel_n);
    and u_and1 (w_t1, i_d1, i_sel);
    or  u_or   (o_y, w_t0, w_t1);
endmodule

module mux2_nand (input wire i_d0, i_d1, i_sel, output wire o_y);
    wire w_sel_n, w_n0, w_n1;
    nand u_inv (w_sel_n, i_sel, i_sel);
    nand u_n0  (w_n0, i_d0, w_sel_n);
    nand u_n1  (w_n1, i_d1, i_sel);
    nand u_out (o_y, w_n0, w_n1);
endmodule

module mux2_dataflow (input wire i_d0, i_d1, i_sel, output wire o_y);
    assign o_y = i_sel ? i_d1 : i_d0;
endmodule

module mux2_behav (input wire i_d0, i_d1, i_sel, output reg o_y);
    always @(*) begin
        if (i_sel)
            o_y = i_d1;
        else
            o_y = i_d0;
    end
endmodule

`default_nettype wire
```

Kết quả kiểm chứng vét cạn cả 8 tổ hợp trên ModelSim bằng `tb_ex04_mux2_compare.v` đạt tính tương đương 100% (`PASS 8/8 tổ hợp`). Module `mux2_dataflow` sẽ được kế thừa trực tiếp sang Chương 2 để ghép thành MUX 4:1 phân cấp.

> [!WARNING]
> **Góc Vi Mạch:**
> Trong thiết kế vi mạch hiện đại, hơn 90% mã nguồn RTL được xây dựng từ sự phối hợp giữa phong cách **Dataflow** (cho các phép toán bus và điều kiện ngắn) và **Behavioral** (cho máy trạng thái và logic rẽ nhánh phức tạp). Phong cách **Structural** được sử dụng ở tầng đỉnh để liên kết các khối lại với nhau.

> [!NOTE]
> **Ô Tự Kiểm Tra 1.5:**
> 1. Tại sao trong phong cách Behavioral, ngõ ra `o_sum` của module `half_adder_behav` bắt buộc phải được khai báo bằng từ khóa `reg`, mặc dù mạch tổng hợp ra hoàn toàn là mạch tổ hợp không có Flip-Flop?
> 2. Phong cách mô hình hóa nào trong 5 phong cách trên không được các công cụ tổng hợp RTL thương mại chấp nhận để sinh mạch ASIC/FPGA?
> 3. Mô hình RTL chuẩn mực kết hợp giữa thành phần nào và thành phần nào?
> 
> *Đáp án gợi ý:*
> 1. Vì quy tắc cú pháp Verilog bắt buộc mọi biến nhận giá trị gán bên trong khối thủ tục (`always`, `initial`) phải mang kiểu `reg`; từ khóa `reg` ở đây chỉ là quy ước ngữ pháp, không đồng nghĩa với thanh ghi vật lý.
> 2. Phong cách Switch-level (sử dụng `pmos`, `nmos`, `cmos`).
> 3. Kết hợp giữa khối mạch logic tổ hợp (tính toán hàm Boole) và khối thanh ghi đồng bộ (Flip-Flop chốt trạng thái theo nhịp xung clock).

---

## 1.6. Thực hành biên dịch và kiểm chứng trên ModelSim

> **Mục tiêu mục 1.6:** Áp dụng thành công quy trình thao tác trên công cụ kiểm chứng ModelSim, tự động hóa quy trình chạy và biết cách khai thác cửa sổ dạng sóng.

### 1.6.1. Tự động hóa kiểm chứng bằng Kịch bản `.do`
Để loại bỏ các thao tác chuột lặp đi lặp lại và đảm bảo tính tái lập kết quả, các ví dụ của Chương 1 được tổ chức trong gói mã nguồn thực hành `src/ch01/` (xem hướng dẫn nhận/tải mã nguồn tại **Phụ lục C**) kèm tệp kịch bản `run_all_ch01.do`. Các lệnh và kết quả minh họa trong chương này được kiểm chứng trên **ModelSim – Intel FPGA Edition 2020.1**; nếu sử dụng phiên bản khác, cú pháp hoặc tùy chọn có thể có khác biệt nhỏ.

Quy trình thực hiện:
1. Mở phần mềm **ModelSim**.
2. Chọn menu **File → Change Directory...** và trỏ đến thư mục `src/ch01`.
3. Tại cửa sổ **Transcript**, gõ lệnh:
   ```tcl
   do run_all_ch01.do
   ```
   *(Hoặc thực thi nhanh từ cửa sổ dòng lệnh PowerShell/Command Prompt: `vsim -c -do "do run_all_ch01.do; quit -f"`).*
4. Trình mô phỏng thực hiện **biên dịch cho mô phỏng** bằng lệnh `vlog` *(lưu ý: `vlog` là lệnh biên dịch mã để mô phỏng, **không phải** lệnh tổng hợp phần cứng)*. Kịch bản biên dịch riêng nhóm tệp mã sạch (`ex01_rtl_good.v`, `ex02`–`ex04` và các Testbench) với cờ chuẩn `-vlog01compat -lint` (trên bản kiểm chứng đạt `Errors: 0, Warnings: 0`; các phiên bản công cụ khác nhau có thể có mức cảnh báo khác nhau), sau đó biên dịch riêng tệp phản mẫu `ex01_antipatterns.v` (nơi các cảnh báo về trễ `#5` hoặc thiếu độ nhạy là dự kiến) và in toàn bộ kết quả kiểm chứng các Ví dụ 1.1 đến 1.4 lên cửa sổ Transcript.

### 1.6.2. Quy trình 4 bước Mở và Phân tích Dạng sóng (Waveform)
Khi làm bài tập thực hành hoặc xử lý lỗi logic phức tạp, cần quan sát diễn biến tín hiệu trên trục thời gian:

```tcl
# Bước 1: Khởi tạo thư viện làm việc chuẩn
vlib work
vmap work work

# Bước 2: Biên dịch tệp mã sạch, tệp phản mẫu và tệp testbench với cờ kiểm tra nghiêm ngặt
vlog -vlog01compat -lint ex01_rtl_good.v ex01_antipatterns.v tb_ex01_sim_vs_synth.v

# Bước 3: Nạp Testbench vào trình mô phỏng, bảo toàn tín hiệu nội bộ
vsim -voptargs=+acc work.tb_ex01_sim_vs_synth

# Bước 4: Đưa tín hiệu lên cửa sổ sóng, chạy hết mô phỏng và căn chỉnh góc nhìn
add wave -r /*
run -all
wave zoom full
```

Khi chỉnh sửa mã Verilog, không cần tắt phần mềm. Chỉ cần gõ lại lệnh biên dịch `vlog` cho tệp vừa sửa, rồi gõ `restart -f; run -all`, dạng sóng sẽ lập tức cập nhật trạng thái mới.

<p align="center"><img src="../assets/ch01/fig01_03_simulation_example.png" alt="Minh họa cửa sổ dạng sóng mô phỏng trên ModelSim" width="680"/></p>
<p align="center"><em>Hình 1.7: Minh họa cửa sổ dạng sóng (Wave) trên ModelSim giúp quan sát trực tiếp tín hiệu đầu vào, đầu ra và mối liên hệ theo trục thời gian.</em></p>

> [!WARNING]
> **Góc Vi Mạch:**
> Cờ `-voptargs=+acc` trong lệnh `vsim` chỉ thị công cụ tối ưu hóa giữ lại đầy đủ khả năng truy cập các nút tín hiệu nội bộ. Nếu không có cờ này, bộ tối ưu hóa có thể lược bỏ các dây trung gian, khiến cửa sổ Wave không hiển thị được tín hiệu cần khảo sát.

> [!NOTE]
> **Ô Tự Kiểm Tra 1.6:**
> 1. Tệp kịch bản `.do` trong ModelSim sử dụng ngôn ngữ kịch bản nào?
> 2. Lệnh nào trong ModelSim cho phép xóa trạng thái mô phỏng hiện tại để chạy lại từ thời điểm 0 ns mà không cần nạp lại môi trường từ đầu?
> 
> *Đáp án gợi ý:*
> 1. Ngôn ngữ kịch bản Tcl (Tool Command Language).
> 2. Lệnh `restart -f`.

---

## 1.7. Tóm tắt Chương 1 & Nguyên tắc Cốt lõi trong Thiết kế Vi mạch

1. **Quy trình vi mạch tách rõ mô phỏng và triển khai:** Đi theo luồng chung: Đặc tả → Thiết kế RTL → Mô phỏng chức năng → Tổng hợp logic (kèm kiểm chứng tương đương), sau đó rẽ nhánh riêng cho **FPGA** (Technology Mapping → Place & Route → Timing Analysis → Bitstream) và **ASIC** (Floorplan → Placement & CTS → Routing → STA, DRC, LVS → GDSII & Tape-out).
2. **Ranh giới Biên dịch – Mô phỏng – Tổng hợp:** Biên dịch (`vlog`) và chạy đúng trên simulator chưa chứng minh thiết kế tổng hợp đúng hay chạy đúng trên phần cứng thật. Cần tránh dùng `#delay` trong RTL; với `initial`, chỉ dùng trong Testbench/mô phỏng trừ khi bài học quy định rõ trường hợp khởi tạo được công cụ FPGA hỗ trợ.
3. **Danh sách độ nhạy đầy đủ:** Sử dụng `always @(*)` cho mạch tổ hợp để tránh hiện tượng mô phỏng chạy lệch so với phần cứng thật (*Simulation–Synthesis Mismatch*).
4. **Tư duy phần cứng song song:** Mạch số là tập hợp các khối vật lý hoạt động đồng thời. Thứ tự các câu lệnh `assign` hoặc các khối `always` trong văn bản không quyết định thứ tự thực thi vật lý.
5. **Phân nhóm phong cách mô hình hóa:** Kết hợp nhóm **mô tả RTL** (*Dataflow*, *Behavioral*) và nhóm **mô tả cấu trúc** (*Gate-level*, *Structural*) trong thiết kế (các phong cách này không loại trừ nhau); *Switch-level* ở mức tham khảo/đọc thêm. Đồng thời nhận biết các thiết kế RTL có thanh ghi có thể dùng reset bất đồng bộ hoặc đồng bộ (chi tiết ở Chương 6).
6. **Kỷ luật thiết kế sạch:** Luôn khai báo tường minh kiểu tín hiệu (`` `default_nettype none ``), sử dụng cờ kiểm tra `-lint` và giữ mã sạch, hạn chế tối đa cảnh báo.

**Ba thông điệp cốt lõi cần nhớ sau Chương 1:**
- *Verilog là ngôn ngữ mô tả phần cứng.*
- *Mô phỏng, tổng hợp và triển khai phần cứng là các bước khác nhau.*
- *Khi viết Verilog, phải luôn liên hệ mã nguồn với cấu trúc phần cứng mà nó mô tả.*

### Câu hỏi định hướng tư duy thiết kế
1. Vì sao Verilog không được xem là ngôn ngữ lập trình tuần tự như C?
2. Vì sao mô phỏng thành công chưa chứng minh thiết kế có thể tổng hợp và chạy đúng trên phần cứng?
3. Một module Verilog có thể mô tả đồng thời cả mạch tổ hợp và mạch tuần tự không?
4. Vì sao cùng một chức năng có thể được mô tả bằng nhiều phong cách Verilog?
5. Vai trò của Testbench trong quá trình thiết kế là gì?


### Bảng Kế thừa IP Chương 1

| Hạng mục | Tệp / Module cốt lõi | Vai trò trong chuỗi kế thừa toàn giáo trình |
| :--- | :--- | :--- |
| **Kế thừa từ chương trước** | *(Chương nền tảng mở đầu)* | Khởi lập kỷ luật `` `timescale 1ns/1ps ``, `` `default_nettype none `` và biên dịch `vlog -vlog01compat -lint` |
| **Xây dựng tại Chương 1** | `ex01_rtl_good.v`, `ex01_antipatterns.v`, `ex02_half_adder_styles.v`, `ex03_half_adder_rtl_sync.v`, `ex04_mux2_styles_compare.v` | Đóng gói 4 phong cách thiết kế cho `half_adder` và `mux2`; chuẩn hóa mô-đun dùng chung sang `src/lib/half_adder.v` và `src/lib/mux2.v` |
| **Tái sử dụng ở chương sau** | `src/lib/half_adder.v`, `src/lib/mux2.v` | Ghép phân cấp `full_adder_1bit`, `adder_4bit`, `mux4_from_mux2`, `dec3to8` ở **Chương 2** và **Chương 4** |
---

## 1.8. Câu hỏi ôn tập và Bài tập thực hành

> Các bài tập dưới đây áp dụng cơ chế tham số hóa cá nhân mật độ cao theo 3 chữ số cuối của Mã số cá nhân (MSSV, ký hiệu $D_2, D_1, D_0$), chỉ số phân nhóm $M = (D_1 + D_0) \bmod 4 \in \{0, 1, 2, 3\}$ và chuỗi nhận diện `ID_TAG` theo quy định tại **Phụ lục C**. Mọi tệp mã nguồn bài nộp phải mở đầu bằng `` `timescale 1ns/1ps `` và `` `default_nettype none `` (kết thúc bằng `` `default_nettype wire ``), biên dịch `vlog -vlog01compat -lint` đạt `0 Errors, 0 Warnings`.

### Phần A: Bài tập Cốt lõi (Bắt buộc)

#### Bài 1.1: Luồng thiết kế vi mạch & So sánh bản chất thực thi C vs Verilog
1. Vẽ lại sơ đồ luồng thiết kế số định hướng từ Đặc tả kỹ thuật đến phần cứng đích (theo Hình 1.1), phân định rõ chặng chung (Đặc tả, RTL, Functional Simulation & Verification, RTL Synthesis + Equivalence Check) và hai nhánh triển khai riêng cho **FPGA** (Technology Mapping, Place & Route, Timing Analysis, Bitstream) và **ASIC** (Floorplan, Placement & CTS, Routing, STA/DRC/LVS, GDSII & Tape-out).
2. Cho đoạn mã tính toán:
   - Trong C: `y = a + b; z = y * c;`
   - Trong Verilog: `assign y = a + b; assign z = y * c;`
   
   Phân tích chi tiết sự khác nhau về cơ chế hoạt động bên trong: CPU thực thi đoạn mã C như thế nào (thanh ghi lệnh, ALU, chu kỳ máy) và mạch phần cứng Verilog vận hành ra sao (cổng logic, dây dẫn lan truyền tín hiệu).

#### Bài 1.2: Xây dựng cổng logic cơ bản từ Cổng phổ quát NAND2 / NOR2 *(Bắt buộc — 45 phút)*
Tính $M = (D_1 + D_0) \bmod 4$ và độ rộng vector $W = 1 + (D_2 \bmod 2)$ bit ($1$-bit hoặc $2$-bit) trong tệp `<MSSV>_bai1_2.v`. Bộ 3 hàm logic và loại cổng phổ quát được quy định theo bảng sau:

| Chỉ số $M$ | Loại cổng phổ quát | 3 hàm logic cần hiện thực |
| :---: | :---: | :--- |
| $M = 0$ | Chỉ dùng `nand` | `NOT`, `AND2`, `OR2` |
| $M = 1$ | Chỉ dùng `nor` | `NOT`, `AND2`, `OR2` |
| $M = 2$ | Chỉ dùng `nand` | `NOT`, `OR2`, `XOR2` |
| $M = 3$ | Chỉ dùng `nor` | `NOT`, `AND2`, `XNOR2` |

1. **Module 1 (Dataflow):** Dùng phép gán liên tục `assign` hiện thực đúng 3 hàm logic tương ứng với chỉ số $M$ trong bảng trên (áp dụng từng bit nếu $W = 2$).
2. **Module 2 (Universal Gate):** Chỉ sử dụng duy nhất loại cổng nguyên thủy (`nand` hoặc `nor`) theo bảng trên để ghép lại đúng 3 hàm logic đó.
3. Viết Testbench `<MSSV>_tb_bai1_2.v` quét vét cạn toàn bộ $2^{2W}$ tổ hợp ngõ vào bằng phép so sánh 4-trạng thái `!==`, in thông báo `PASS` lên Transcript.

#### Bài 1.3: Hiện thực hàm logic 2 biến có chân cho phép theo 3 phong cách (8 biến thể)
Xác định hàm mục tiêu theo $M = (D_1 + D_0) \bmod 4$ và cực tính chân cho phép `i_en` theo $D_2$:
- Hàm mục tiêu:
  - $M = 0$: **`XOR2`** ($y = a \oplus b$)
  - $M = 1$: **`XNOR2`** ($y = \overline{a \oplus b}$)
  - $M = 2$: **Hàm kéo theo ngược** ($y = a \cdot \overline{b}$)
  - $M = 3$: **Hàm kéo theo** ($y = \overline{a} + b$)
- Chân cho phép `i_en`: $D_2$ chẵn → tích cực mức cao (`i_en = 0` ép ngõ ra về `0`); $D_2$ lẻ → tích cực mức thấp (`i_en_n = 1` ép ngõ ra về `0`).

Yêu cầu thực hiện trong `<MSSV>_bai1_3.v` bằng 3 module độc lập (Gate-level, Dataflow `assign`, Behavioral `always @(*)` với `if-else`) và viết Testbench đối chiếu song song cả 3 module trên đủ 8 tổ hợp ngõ vào.

#### Bài 1.4: Thiết kế MUX 2:1 đa bit và Bộ giải mã 1-sang-2 có Enable (8 biến thể)
Xác định $M = (D_1 + D_0) \bmod 4$ và độ rộng dữ liệu MUX $W = 1 + (D_2 \bmod 2)$ bit:
1. **MUX 2:1 (`mux2_custom`, độ rộng** $W$ **bit):** Hiện thực theo 2 phong cách (Gate-level và Dataflow):
   - $M \in \{0, 2\}$: `i_sel = 1` chọn `i_d1`, `i_sel = 0` chọn `i_d0`.
   - $M \in \{1, 3\}$: `i_sel = 0` chọn `i_d1`, `i_sel = 1` chọn `i_d0`.
2. **Bộ giải mã 1-sang-2 (`dec1to2_en`, ngõ vào `i_en`, `i_a`; ngõ ra `o_y[1:0]`):**
   - $M = 0$: `i_en` tích cực mức cao, `o_y` tích cực mức cao (khi tắt: `2'b00`).
   - $M = 1$: `i_en` tích cực mức cao, `o_y` tích cực mức thấp (khi tắt: `2'b11`).
   - $M = 2$: `i_en` tích cực mức thấp (`i_en_n`), `o_y` tích cực mức cao (khi tắt: `2'b00`).
   - $M = 3$: `i_en` tích cực mức thấp (`i_en_n`), `o_y` tích cực mức thấp (khi tắt: `2'b11`).
3. Viết Testbench quét vét cạn toàn bộ trạng thái cho cả hai module trên ModelSim.

#### Bài 1.5: Rút gọn Bìa Karnaugh cá nhân hóa không suy biến *(Bắt buộc — 45 phút)*
1. Xét các hàm Boole 2 biến $f(a, b)$ có bảng chân trị 4-bit $N = (b_3 b_2 b_1 b_0)_2$. Loại bỏ toàn bộ 6 hàm suy biến ($N \in \{0, 15\}$ là hàm hằng; $N \in \{3, 5, 10, 12\}$ chỉ phụ thuộc 1 biến $a$ hoặc $b$), tập 10 giá trị hợp lệ là:

$$
\mathcal{S} = \{1,\; 2,\; 4,\; 6,\; 7,\; 8,\; 9,\; 11,\; 13,\; 14\}
$$

2. Tính chỉ số $k = (D_2 \times 3 + D_1 \times 2 + D_0) \bmod 10$ (kết hợp cả 3 chữ số cuối MSSV) và chọn $N_{\text{dung}} = \mathcal{S}[k]$ (đánh chỉ số từ $0$ đến $9$); chọn dạng rút gọn chuẩn theo $D_2$: $D_2$ chẵn rút gọn dạng **SOP** (*Sum of Products*), $D_2$ lẻ rút gọn dạng **POS** (*Product of Sums*) → tạo 20 biến thể.
3. Biểu diễn $N_{\text{dung}}$ thành 4 bit $b_3 b_2 b_1 b_0$ và lập bảng chân trị $f(a, b)$ theo thứ tự:
   - $(a=0, b=0) \rightarrow b_3$, $(a=0, b=1) \rightarrow b_2$, $(a=1, b=0) \rightarrow b_1$, $(a=1, b=1) \rightarrow b_0$.
4. Sau khi xác định giá trị hàm theo thứ tự bảng chân trị (`00 → 01 → 10 → 11`), chuyển các giá trị tương ứng vào bản đồ Karnaugh 2 biến theo thứ tự **Gray Code** (`00 → 01 → 11 → 10`), rồi rút gọn biểu thức tối thiểu theo dạng đã chọn ở bước 2.
5. Từ biểu thức Boole rút gọn ở bước 4, vẽ sơ đồ cổng logic tương ứng, sau đó viết 2 module trong `<MSSV>_bai1_5.v`: một module dùng `assign` theo biểu thức rút gọn, một module lắp từ các cổng `and`, `or`, `not`. Viết Testbench kiểm chứng đối chiếu hai ngõ ra bằng `!==`.

---

### Phần B: Bài tập Nâng cao (Khuyến khích)

#### Bài 1.6: Thí nghiệm đối chiếu Sai lệch Mô phỏng và Tổng hợp (4 biến thể chắc chắn lệch)
Mở rộng từ Ví dụ 1.1 trong tệp phản mẫu `<MSSV>_bai1_6.v`, tính $M = (D_1 + D_0) \bmod 4$:
1. Thiết kế module cố ý thiếu danh sách độ nhạy và kịch bản kích thích 4 bước (mỗi bước $10\text{ ns}$) tương ứng:
   - $M = 0$: `always @(i_a) o_y = i_a | i_b;` (thiếu `i_b`) — Bước 1 `(0,0)` → Bước 2 `(0,1)` → Bước 3 `(1,1)` → Bước 4 `(0,1)`.
   - $M = 1$: `always @(i_b) o_y = i_a & i_b;` (thiếu `i_a`) — Bước 1 `(1,1)` → Bước 2 `(0,1)` → Bước 3 `(0,0)` → Bước 4 `(0,1)`.
   - $M = 2$: `always @(i_a) o_y = i_a ^ i_b;` (thiếu `i_b`) — Bước 1 `(0,0)` → Bước 2 `(0,1)` → Bước 3 `(1,0)` → Bước 4 `(0,0)`.
   - $M = 3$: `always @(i_b) o_y = ~(i_a | i_b);` (thiếu `i_a`) — Bước 1 `(0,0)` → Bước 2 `(1,0)` → Bước 3 `(1,1)` → Bước 4 `(1,0)`.
2. Chạy trên ModelSim, đặt cursor tại **Bước 2** để xác định thời điểm đầu tiên mà kết quả mô phỏng không còn phù hợp với hàm logic mong đợi, giải thích nguyên nhân do danh sách độ nhạy không đầy đủ và dự đoán cấu trúc logic mà công cụ tổng hợp có thể suy luận.
3. Sửa lại bằng `always @(*)` và chứng minh sai lệch biến mất hoàn toàn trên cả 4 bước.

#### Bài 1.7: Bộ Cộng/Trừ bán phần kế thừa `half_adder_dataflow` (4 biến thể)
Kế thừa trực tiếp module `half_adder_dataflow` của Ví dụ 1.2, tính $M = (D_1 + D_0) \bmod 4$:
1. Thiết kế module `<MSSV>_half_add_sub` có 3 ngõ vào (`i_a`, `i_b`, `i_mode`) và 3 ngõ ra: `o_res` (Sum/Diff), `o_cb` (Carry/Borrow), và cờ so sánh `o_cmp`.
2. Cực tính `i_mode`: $M \in \{0, 2\}$ thì `i_mode = 0` là Cộng ($a+b$), `i_mode = 1` là Trừ ($a-b$, $\text{Borrow} = \overline{a}\cdot b$); $M \in \{1, 3\}$ đảo ngược lại.
3. Cờ so sánh `o_cmp`: $M = 0 \rightarrow (a == b)$; $M = 1 \rightarrow (a > b)$; $M = 2 \rightarrow (a < b)$; $M = 3 \rightarrow (a \ne b)$.
4. Tận dụng ngõ ra của `half_adder_dataflow`, viết Testbench kiểm tra đủ 8 tổ hợp.

#### Bài 1.8: Thiết kế mức chuyển mạch Switch-level CMOS *(Tự chọn / Nâng cao — Đọc thêm)*
Dựa trên `cmos_inv` và `cmos_nand2` của Ví dụ 1.2, tính $M = (D_1 + D_0) \bmod 4$:
1. Xây dựng thêm cell `cmos_nor2` chỉ dùng `pmos`, `nmos`, `supply1`, `supply0` (2 PMOS nối tiếp kéo lên `vdd`, 2 NMOS song song kéo xuống `gnd`).
2. Hiện thực mạch đích tương ứng: $M = 0 \rightarrow$ `OR2` từ `cmos_nor2` + `cmos_inv`; $M = 1 \rightarrow$ `AND2` từ `cmos_nand2` + `cmos_inv`; $M = 2 \rightarrow$ `XOR2` từ 4 `cmos_nand2`; $M = 3 \rightarrow$ `XNOR2` từ 4 `cmos_nand2` + `cmos_inv`.
3. Chạy ModelSim với `add wave -r /*` và khảo sát các nút nội bộ `w_mid`.

#### Bài 1.9: Mạch tạo bit Chẵn - Lẻ (Parity Generator — 4 biến thể)
*(Lưu ý: Cần phân biệt **Parity bit** là bit được thêm vào dữ liệu để tổng số bit 1 thỏa mãn quy tắc chẵn/lẻ: $p_{\text{even}} = d_{W-1} \oplus \dots \oplus d_0$, $p_{\text{odd}} = \overline{d_{W-1} \oplus \dots \oplus d_0}$, với **Parity checker** là mạch kiểm tra dữ liệu nhận được có vi phạm quy tắc parity hay không. Trong bài này, `o_parity` là bit parity được tạo ra, không phải tín hiệu báo lỗi parity.)*
Tính $M = (D_1 + D_0) \bmod 4$:
1. Độ rộng dữ liệu $W = 3$ bit nếu $M \in \{0, 1\}$, $W = 4$ bit nếu $M \in \{2, 3\}$.
2. Kiểu Parity: Even Parity nếu $M \in \{0, 2\}$, Odd Parity nếu $M \in \{1, 3\}$.
3. Hiện thực đồng thời bằng 3 phong cách (Gate-level `xor`/`xnor`, Dataflow toán tử rút gọn `^`, Behavioral `always @(*)`) và viết Testbench quét vét cạn $2^W$ tổ hợp.

#### Bài 1.10: Kế thừa RTL có thanh ghi và Phân tích xung Reset giữa chu kỳ *(Mở rộng — Liên kết Chương 6, 45 phút)*
Kế thừa `half_adder_rtl_sync` từ Ví dụ 1.3, tính $M = (D_1 + D_0) \bmod 4$ và $P = D_2 \bmod 2$:
1. Cạnh lấy mẫu clock: $P = 0 \rightarrow$ `posedge i_clk`; $P = 1 \rightarrow$ `negedge i_clk`.
2. Tùy biến kiểu Reset theo $M$:
   - $M = 0$: Reset bất đồng bộ mức thấp (`negedge i_rst_n`).
   - $M = 1$: Reset đồng bộ mức thấp (`if (!i_rst_n)` trong khối `always @(posedge i_clk)` khi $P=0$ hoặc `always @(negedge i_clk)` khi $P=1$).
   - $M = 2$: Reset bất đồng bộ mức cao (`posedge i_rst`).
   - $M = 3$: Reset đồng bộ mức cao (`if (i_rst)` trong khối `always @(posedge i_clk)` khi $P=0$ hoặc `always @(negedge i_clk)` khi $P=1$).
3. Thiết lập chu kỳ clock $10\text{ ns}$ (xem thêm hướng dẫn chi tiết tạo clock/reset trong Testbench tại Mục 2.7.3 Chương 2). Sau khi chốt ngõ ra lên mức `1`, tạo xung Reset ngắn rộng $2\text{ ns}$ nằm hoàn toàn giữa hai cạnh tích cực liên tiếp của clock và giải thích phản ứng của `o_sum`, `o_carry`.

*(Ghi chú: Kiến thức nền tảng đầy đủ về cạnh xung nhịp, Flip-Flop và Reset đồng bộ/bất đồng bộ sẽ được học ở **Chương 6**; sinh viên thực hiện bài này ở mức quan sát trước và quay lại giải thích sâu cơ chế phần cứng khi học Chương 6.)*

---

### Phần C: Câu hỏi Phân tích mã nguồn và Suy luận Dạng sóng

#### Câu C1.1: Phân tích danh sách độ nhạy và Dự đoán dạng sóng
Xét đoạn mã Verilog sau mô tả một mạch tổ hợp:

```verilog
`timescale 1ns/1ps
`default_nettype none

module mystery_comb (
    input  wire in_a,
    input  wire in_b,
    output reg  out_y
);
    always @(in_a) begin
        out_y = in_a & in_b;
    end
endmodule

`default_nettype wire
```

Giả sử tại thời điểm $t = 0\text{ ns}$, Testbench thực hiện phép gán khởi tạo `in_a = 1'b0; in_b = 1'b0;` (làm `in_a` chuyển từ `x` sang `0` nên khối `always @(in_a)` kích hoạt lần đầu và gán `out_y = 0`). Tiến trình kích thích tiếp theo diễn ra như sau:
- Tại $t = 10\text{ ns}$: `in_b` chuyển từ `0` lên `1`, `in_a` giữ nguyên mức `0`.
- Tại $t = 20\text{ ns}$: `in_a` chuyển từ `0` lên `1`, `in_b` giữ nguyên mức `1`.
- Tại $t = 30\text{ ns}$: `in_b` chuyển từ `1` xuống `0`, `in_a` giữ nguyên mức `1`.
- Tại $t = 40\text{ ns}$: `in_a` chuyển từ `1` xuống `0`, `in_b` giữ nguyên mức `0`.

**Yêu cầu:**
1. Vẽ dạng sóng của `out_y` theo thời gian mô phỏng (ModelSim). Nhận xét thêm: nếu trước $t = 0\text{ ns}$ khối `always @(in_a)` chưa từng được kích hoạt (không có sự kiện trên `in_a`), giá trị ban đầu của `out_y` là gì (`x`)?
2. Vẽ dạng sóng của `out_y` trên mạch phần cứng thực tế sau khi đoạn mã trên được đưa qua công cụ tổng hợp logic (cổng AND 2 ngõ vào).
3. Chứng minh rằng tại $10\text{–}20\text{ ns}$ kết quả mô phỏng chỉ *ngẫu nhiên trùng khớp* với mạch thật, còn khoảng sai lệch thực sự duy nhất xảy ra trong $30\text{ ns} \le t < 40\text{ ns}$ (mô phỏng giữ `1` trong khi phần cứng thật ra `0`), và giải thích nguyên nhân gốc rễ.

#### Câu C1.2: Phân tích Phần cứng Suy diễn từ Phép gán
Cho hai đoạn mã Verilog sau:

```verilog
// Đoạn mã 1:
module code_opt1 (
    input  wire       clk,
    input  wire [3:0] in_a,
    input  wire [3:0] in_b,
    output wire [3:0] out_s
);
    assign out_s = in_a + in_b;
endmodule

// Đoạn mã 2:
module code_opt2 (
    input  wire       clk,
    input  wire [3:0] in_a,
    input  wire [3:0] in_b,
    output reg  [3:0] out_s
);
    always @(posedge clk) begin
        out_s <= in_a + in_b;
    end
endmodule
```

**Yêu cầu:**
1. Vẽ sơ đồ khối phần cứng tương ứng được sinh ra bởi công cụ tổng hợp cho Đoạn mã 1 và Đoạn mã 2. Chỉ rõ các khối tổ hợp và các phần tử nhớ nhị phân nếu có.
2. Giả sử tần số xung clock `clk` là 100 MHz. Ở Đoạn mã 1, nếu ngõ vào `in_a` thay đổi ở giữa chu kỳ clock, ngõ ra `out_s` phản ứng như thế nào? Ở Đoạn mã 2, ngõ ra `out_s` phản ứng như thế nào?
3. Trong hai đoạn mã trên, đoạn mã nào có khả năng chống lan truyền xung nhọn tạm thời (Glitch) sang tầng mạch tiếp theo tốt hơn? Tại sao?
