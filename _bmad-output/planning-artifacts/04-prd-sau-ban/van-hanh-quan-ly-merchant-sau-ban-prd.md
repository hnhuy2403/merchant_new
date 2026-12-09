---
title: Vận hành & quản lý merchant sau bán (Merchant Plus) - PRD
version: 1.0
date: 08/12/2026
author: Huyhn8
status: In Progress (PRD sơ bộ, dùng để trao đổi và chốt với VTT)
---

# Vận hành & quản lý merchant sau bán (Merchant Plus) - PRD

> **Phạm vi bản này:** các tính năng phía merchant trên app Tendoo sau khi đã bán hàng và thu tiền (phần C, D của hành trình merchant Tendoo), gồm 4 module M1, M2, M4, M5. Công cụ chăm sóc khách hàng (M3: biên nhận, đánh giá, yêu cầu hỗ trợ, hướng dẫn) và đối soát giao dịch giữa VTT, VDF và Visa (M6) viết ở PRD Công cụ chăm sóc khách hàng và đối soát (giữ mã M3, US3.x, M6, US6.x). Đối soát là nghiệp vụ giữa VTT, VDF và Visa, **không có màn đối soát cho merchant**; merchant chỉ thấy kết quả qua trạng thái tiền về (US1.4), biến động số dư (US1.3) và tra soát do VDF mở (US5.3 B5). Back-office cho VDF sẽ viết ở bản sau, khi đã chốt xong nghiệp vụ phía merchant.
>
> **Quy ước:** các giá trị ghi **(đề xuất)** là đề xuất của PO, cần chốt. Các điểm chưa rõ được đánh mã **[Q1], [Q2]...** và liệt kê ở Phụ lục B.

## 1. Phân loại

| Hạng mục | Nội dung |
|----------|----------|
| **Đối tượng tác động** | Tính năng; Dịch vụ. *(Công cụ nội bộ: back-office VDF, bổ sung ở bản sau, không thuộc bản này)* |
| **Hình thức tác động** | Xây mới; Nâng cấp bổ sung tính năng (trên app Tendoo hiện có) |

## 2. Bảng tổng hợp thay đổi

| STT | Thời gian | Phiên bản | Nguồn gốc thay đổi | Căn cứ | Nội dung cũ | Nội dung mới |
|-----|-----------|-----------|-------------------|--------|-------------|--------------|
| 1 | 08/12/2026 | 1.0 | Khởi tạo | Hành trình merchant Tendoo (phần C, D); Tờ trình triển khai Merchant thế hệ mới; phạm vi PO chốt ngày 07/12/2026 | - | Khởi tạo tài liệu |

## 3. Mục tiêu (Objective)

| STT | Hạng mục | Nội dung |
|-----|----------|----------|
| 1 | Thực trạng | - Merchant Plus đã có thiết kế luồng onboard merchant trên Tendoo (mở Visa Accept, tạo TK Viettel Money (VTM), VTM VisaPay) và luồng bán hàng, thu tiền (chạm thẻ, link thanh toán, QR, tiền mặt). Tendoo đã có hóa đơn điện tử kết nối SInvoice (cấu hình, phát hành, quản lý hóa đơn bán ra). Phần sau bán cho giao dịch thẻ mới chỉ có khung: báo cáo cửa hàng, lịch sử giao dịch, hoàn tiền, số dư, rút tiền.<br>- Merchant pilot (Hội An, Đà Nẵng, Phú Quốc) là hộ nhỏ, phần lớn **lần đầu nhận thẻ quốc tế**; 78% đang phải dùng song song tiền mặt, QR, POS (khảo sát 132 merchant, 7/2026). Tiền thẻ về một TK VTM mới tạo, không phải tài khoản ngân hàng quen dùng.<br>- Nếu không có công cụ sau bán, merchant không biết tiền đã về chưa, không tự hoàn tiền hay xử lý khiếu nại thẻ quốc tế được. Khi đó merchant sẽ gọi tổng đài, mất niềm tin và quay về tiền mặt. Chỉ tiêu của tờ trình (tỷ lệ cửa hàng còn giao dịch sau 30 ngày) phụ thuộc trực tiếp vào phần này.<br>- Hạn mức Visa Accept là 100 triệu đồng và 2.000 giao dịch/tháng, 8 triệu đồng/giao dịch. Nếu không được cảnh báo trước, merchant chỉ biết đã hết hạn mức khi giao dịch bị từ chối ngay trước mặt khách.<br>- Từ 01/01/2026 hộ kinh doanh bỏ thuế khoán, hơn 308 nghìn hộ đã dùng hóa đơn điện tử. HKD cần xuất hóa đơn ngay trên công cụ bán hàng; Tendoo đã đáp ứng bằng hóa đơn điện tử kết nối SInvoice, PRD này chỉ bổ sung phần hóa đơn bị giao dịch thẻ tác động. *(Cần bổ sung nguồn số liệu.)*<br>- **Baseline cần thu từ pilot trước go-live** (làm mốc so sánh cho Section 4): tỷ lệ cửa hàng còn giao dịch sau 30 ngày; số yêu cầu hỗ trợ, cuộc gọi tổng đài / 1.000 giao dịch theo loại; tỷ lệ hoàn tiền phải qua tổng đài. Hiện chưa có số. |
| 2 | Nghiên cứu thị trường, đối thủ | - **Tap to Phone của ngân hàng:** phí 2,5–3,9% với thẻ nước ngoài *(cần bổ sung nguồn)* và tách khỏi quản lý bán hàng. Merchant phải tự đối chiếu giữa app ngân hàng và sổ bán hàng; hoàn tiền, khiếu nại xử lý qua ngân hàng.<br>- **SoftPOS quốc tế (Square, SumUp):** gộp trong một app các phần thông báo nhận tiền, lịch sử, hoàn tiền tự phục vụ, xử lý khiếu nại (dispute) có nộp chứng từ, báo cáo và theo dõi tiền về tài khoản. Đây là chuẩn trải nghiệm mà Merchant Plus hướng tới.<br>- **Lợi thế của Merchant Plus:** đơn hàng, thanh toán, hóa đơn, báo cáo nằm chung trong Tendoo; tiền về ví VTM nên merchant xem số dư và rút tiền ngay.<br>- *Cần bổ sung: benchmark chi tiết các app quản lý bán hàng trong nước (KiotViet, Sapo, MoMo Business...) ở phần sau bán.* |
| 3 | Nội dung triển khai (tổng quan) | Xây 4 module phía merchant trên app Tendoo (M3, M6 thuộc PRD Công cụ chăm sóc khách hàng và đối soát):<br>- **M1. Thông báo, biến động số dư, lịch sử giao dịch:** báo nhận tiền (thẻ gần như ngay; QR theo kỳ nếu có), kết quả giao dịch đang xử lý, biến động số dư TK VTM, tra cứu lịch sử kèm trạng thái tiền về TK VTM của từng giao dịch, cảnh báo hạn mức Visa Accept; quản lý Visa Accept tập trung tại màn nguồn tiền Viettel Money.<br>- **M2. Biểu phí, hóa đơn cho giao dịch thẻ:** xem biểu phí áp dụng; bổ sung quy tắc hóa đơn điện tử cho đơn trả bằng thẻ (hình thức thanh toán, điều kiện phát hành) và xử lý hóa đơn khi hoàn tiền thẻ. Cấu hình, phát hành hóa đơn dùng luồng có sẵn của Tendoo.<br>- **M4. Báo cáo cho merchant:** đưa giao dịch Visa Accept vào các báo cáo có sẵn của Tendoo (doanh thu theo đơn, thu chi, lợi nhuận) với chiều phương thức thanh toán mới; báo cáo cuối ngày; mở rộng xuất Excel. Không thêm báo cáo hay tab mới.<br>- **M5. Hoàn tiền, tra soát, chargeback:** merchant tự thực hiện và theo dõi trong app; nhận tra soát do VDF chủ động mở khi đối soát phát hiện lệch tác động tiền của merchant. |
| 4 | Mục tiêu | Đo sau **3 tháng kể từ go-live pilot** **(đề xuất)**:<br>- Merchant tự xử lý được các việc sau bán trong app, không phải gọi tổng đài: ≥ 90% lượt hoàn tiền do merchant tự thực hiện; số yêu cầu hỗ trợ / 1.000 giao dịch giảm ≥ 30% so với baseline **(đề xuất)**.<br>- Giữ merchant giao dịch đều: tỷ lệ cửa hàng còn giao dịch sau 30 ngày ≥ 60% **(đề xuất)**; góp vào KPI 2027 100 giao dịch/merchant/tháng.<br>- Không merchant nào bị chặn giao dịch vì hạn mức mà chưa được cảnh báo trước.<br>- Chỉ tiêu chi tiết tại Section 4. |
| 5 | Lợi ích triển khai | - **Merchant:** biết ngay tiền đã về; tự hoàn tiền (hóa đơn được nhắc điều chỉnh theo), xem báo cáo trong cùng app bán hàng; xử lý khiếu nại thẻ quốc tế có hướng dẫn; không bị gián đoạn vì hạn mức.<br>- **Khách du lịch:** được hoàn tiền đúng thẻ, đúng hạn.<br>- **VDF, VTT:** giảm tải tổng đài và vận hành thủ công; merchant giao dịch đều hơn nên tăng GMV và doanh thu phí; có dữ liệu giao dịch, đối soát sạch làm nền cho dịch vụ tài chính ở giai đoạn sau. |

## 4. Tiêu chí thành công (Success Criteria)

### 4.1. Chỉ số đánh giá hiệu quả (Metrics to measure success)

**Định nghĩa dùng chung:**
- **Merchant hoạt động:** merchant có ≥ 1 giao dịch không tiền mặt (thẻ, link, QR) thành công trong 30 ngày gần nhất.
- **Cohort tháng M:** các cửa hàng có giao dịch không tiền mặt thành công đầu tiên trong tháng M.
- **Kỳ đo:** theo tháng; đánh giá đạt/không đạt tại **tháng thứ 3 sau go-live pilot** **(đề xuất)**, trừ khi ghi khác.

| STT | Chỉ số | Cách đo | Mục tiêu | Nguồn mục tiêu |
|-----|--------|---------|----------|----------------|
| 1 | Tỷ lệ cửa hàng còn giao dịch sau 30 ngày | Số cửa hàng thuộc cohort tháng M có ≥ 1 giao dịch không tiền mặt trong ngày 31–60 tính từ giao dịch đầu tiên / số cửa hàng của cohort tháng M. Đo cho từng cohort, chốt số vào cuối tháng M+2. | ≥ 60% | Chỉ số theo tờ trình; mục tiêu **(đề xuất)** |
| 2 | Số giao dịch không tiền mặt / merchant hoạt động / tháng | Tổng giao dịch thẻ, QR thành công trong tháng / số merchant hoạt động | 100 | KPI 2027. *Chỉ số chung của dự án; PRD này góp một phần, theo dõi để đánh giá tác động, không dùng riêng để đánh giá PRD.* |
| 3 | Tỷ lệ merchant dùng tính năng sau bán | Số merchant hoạt động mở lịch sử, số dư hoặc báo cáo ≥ 1 lần/tuần trong ≥ 3 tuần của tháng / số merchant hoạt động | ≥ 50% | **(đề xuất)** |
| 4 | Tỷ lệ hoàn tiền tự phục vụ | Lượt hoàn tiền merchant tự làm trong app / tổng lượt hoàn tiền (gồm cả lượt do tổng đài, back-office VDF thực hiện; lấy từ hệ thống xử lý thanh toán VDF) | ≥ 90% | **(đề xuất)** |
| 5 | Tỷ lệ merchant được cảnh báo trước khi bị chặn do hạn mức | Số merchant bị chặn chạm thẻ/link do hạn mức (US1.5 B4) và đã nhận cảnh báo 80% trước lần chặn đầu tiên trong tháng / số merchant bị chặn chạm thẻ/link do hạn mức trong tháng | 100% | **(đề xuất)** |
| 6 | Số yêu cầu hỗ trợ / 1.000 giao dịch | Tổng yêu cầu hỗ trợ của merchant (trong app và qua tổng đài) / số giao dịch không tiền mặt × 1.000, chia theo loại | Giảm ≥ 30% so với baseline pilot | **(đề xuất)**; baseline thu trước go-live (Section 3) |

### 4.2. Chỉ số vận hành (Metrics to monitor)

| STT | Chỉ số | Ngưỡng theo dõi **(đề xuất)** |
|-----|--------|-------------------------------|
| 1 | Cơ cấu yêu cầu hỗ trợ theo loại (tiền chưa về, hoàn tiền, hóa đơn, lỗi app) | Theo dõi hằng tuần; cảnh báo khi một loại tăng > 20% so với tuần trước. Mục tiêu tổng tại 4.1 #6 |
| 2 | Thời gian xử lý tra soát trung bình; tỷ lệ tra soát đóng đúng hạn | Đúng hạn ≥ 95% (hạn xử lý: [Q7]) |
| 3 | Tỷ lệ chargeback trên số giao dịch thẻ | Dưới ngưỡng của chương trình giám sát tranh chấp Visa áp dụng cho VDF (con số cụ thể: [Q13]); cảnh báo nội bộ khi một merchant có ≥ 2 chargeback trong 30 ngày **(đề xuất)** |
| 4 | Tỷ lệ giao dịch thẻ có tiền về TK VTM trong thời gian tối đa [Q5]; tỷ lệ kỳ QR về đúng chu kỳ (nếu QR quyết toán theo kỳ) | Về đúng hạn ≥ 99,5%. Tỷ lệ lệch đối soát theo dõi ở M6 (PRD Công cụ chăm sóc khách hàng và đối soát) |
| 5 | Thông báo nhận tiền: tỷ lệ gửi thành công, độ trễ từ lúc có kết quả giao dịch | Thành công ≥ 99%; độ trễ p95 ≤ 5 giây |
| 6 | Hóa đơn của đơn trả bằng thẻ: số hóa đơn phát hành khi giao dịch thẻ chưa thành công (US2.2 B2); tỷ lệ hóa đơn cần xử lý sau hoàn tiền còn tồn quá 3 ngày (US2.3) | Phát hành sai: 0; tồn quá 3 ngày < 5% |
| 7 | Tỷ lệ giao dịch ở trạng thái "Đang xử lý" quá thời gian chờ | Theo dõi hằng ngày, cảnh báo khi tăng |
| 8 | Số đơn bị thu 2 lần (thẻ "Đang xử lý" rồi thành công sau khi đã thu bằng cách khác, US1.2 B3c) và tỷ lệ đã hoàn trong ngày | Theo dõi hằng ngày; hoàn trong ngày ≥ 95% |

### 4.3. Chỉ số chất lượng dịch vụ (KPI)

- [x] Đảm bảo chỉ số chất lượng dịch vụ KPI theo quy định tiêu chuẩn
- Các chỉ số bổ sung (nếu có):
  - Hoàn tiền thẻ: lệnh hoàn được gửi sang Visa trong ngày làm việc merchant thực hiện.
  - Tra soát: phản hồi tiếp nhận cho merchant trong 1 giờ làm việc **(đề xuất)**.
  - Chargeback: merchant được báo trong 1 ngày làm việc kể từ khi VDF nhận khiếu nại, và được nhắc trước hạn nộp chứng từ.

## 5. Yêu cầu sản phẩm (Product Specification)

### 5.1. Khách hàng end-users

#### 5.1.1. Tổng quan

| Hạng mục | Nội dung | Note |
|----------|----------|------|
| Đối tượng sử dụng | - Merchant đã onboard Tendoo, gồm **cá nhân** (dùng app ngay sau onboard) và **hộ kinh doanh** (đã tự bổ sung thông tin cửa hàng, MST).<br>- Merchant đã mở Visa Accept và merchant chỉ nhận QR, tiền mặt.<br>- Giai đoạn pilot: merchant tại Hội An, Đà Nẵng, Phú Quốc. | - Tính năng gắn với thẻ (hoàn tiền thẻ, chargeback, cảnh báo hạn mức) chỉ hiện với merchant đã mở Visa Accept.<br>- Hóa đơn điện tử dùng luồng có sẵn của Tendoo (merchant có MST, đã kết nối SInvoice); M2 chỉ bổ sung quy tắc cho đơn trả bằng thẻ.<br>- Vai trò chủ cửa hàng và nhân viên: [Q1]. |
| Kênh sử dụng | - App Tendoo (Android, iOS) là kênh chính.<br>- Thông báo đẩy (push) và hộp thư thông báo trong app Tendoo.<br>- Viettel Money: xem số dư, rút tiền (Tendoo điều hướng sang). | Chạm thẻ cần Android có NFC; iOS dùng link thanh toán. Phần sau bán dùng được trên cả hai hệ điều hành. |
| Điều kiện | - Đã đăng nhập Tendoo.<br>- Có kết nối Internet. Khi mất mạng, app hiển thị dữ liệu đã lưu và ghi rõ thời điểm cập nhật gần nhất.<br>- Thao tác liên quan đến tiền (hoàn tiền, chấp nhận chargeback) yêu cầu xác thực lại bằng PIN hoặc sinh trắc học.<br>- Hoàn tiền thẻ cần số dư TK VTM đủ để trừ. | |
| Chính sách | - **Phí:** định hướng "merchant 0 đồng", chia sẻ với VTT, thu phí khách hàng. MDR Visa Accept: [Q2]. Việc thu thêm phí của chủ thẻ khi trả bằng thẻ cần xác nhận quy định: [Q15].<br>- **Hạn mức Visa Accept:** 100 triệu đồng và 2.000 giao dịch/tháng; 8 triệu đồng/giao dịch. Khi vượt, merchant đổi sang QR hoặc tiền mặt.<br>- **Hoàn tiền:** về đúng thẻ, đúng phương thức khách đã trả; tổng số hoàn không vượt số đã thu; thời hạn được hoàn: [Q4].<br>- **Tiền về:** Visa Accept là phương thức nhận tiền vào TK VTM có liên kết VisaPay của merchant, nên **báo có của giao dịch thẻ chính là báo có vào TK VTM**. Tiền giao dịch thẻ (Visa Accept) về TK VTM của merchant **gần như ngay (near real time)** sau khi giao dịch thành công, nên không có trạng thái "chờ quyết toán" với thẻ; thời gian tối đa cam kết: [Q5]. Tiền QR về theo chu kỳ [Q5].<br>- **Thẻ VTM VisaPay:** là thẻ ảo, chỉ tồn tại ở backend để xử lý luồng tiền Visa Accept vào TK VTM. **Không hiển thị với merchant** ở bất kỳ đâu trên Tendoo (màn hình, push, hộp thư, báo cáo, file xuất, hướng dẫn, điều khoản) và không hiện trên biên nhận, hóa đơn của khách. Merchant chỉ thấy dịch vụ "Nhận thanh toán thẻ Visa (Visa Accept)" và TK Viettel Money nhận tiền. "Thẻ ****1234" trên các màn luôn là thẻ của khách đã trả.<br>- **Hủy giao dịch thẻ (void):** không áp dụng, vì tiền đã về ví gần như ngay; muốn trả lại tiền cho khách thì dùng hoàn tiền.<br>- **Chargeback:** theo quy định Visa. Vì tiền đã nằm trong TK VTM, số tiền tranh chấp được **tạm giữ** trên TK VTM trong thời gian xử lý, hoặc **trừ thẳng** và trả lại nếu merchant thắng: [Q13].<br>- **Hóa đơn:** dùng luồng hóa đơn điện tử có sẵn của Tendoo (kết nối SInvoice; merchant tự cấu hình mẫu, ký hiệu, chữ ký số, hình thức thanh toán, chế độ phát hành). PRD chỉ bổ sung quy tắc cho đơn trả bằng thẻ (US2.2) và xử lý hóa đơn khi hoàn tiền thẻ (US2.3). Hóa đơn không có số thẻ của khách và không có thông tin thẻ VTM VisaPay.<br>- **Quyền lợi merchant:** dùng miễn phí toàn bộ tính năng sau bán (M1, M2, M4, M5); xem lịch sử, báo cáo tối thiểu 24 tháng; được cảnh báo trước khi hết hạn mức; được báo và nhắc hạn khi có chargeback; biết thời điểm tiền về TK VTM của từng giao dịch [Q5]. | Mức phí, tỷ lệ chia sẻ VDF và VTT được trình phê duyệt riêng (theo tờ trình). |

#### 5.1.2. Yêu cầu chức năng

**Biểu đồ mô tả chức năng**

```mermaid
flowchart LR
    GD["Giao dịch thành công<br/>(C5: thẻ, link, QR, tiền mặt)"] --> M1["M1. Thông báo, biến động số dư,<br/>lịch sử giao dịch, cảnh báo hạn mức"]
    GD --> M2["M2. Biểu phí, hóa đơn<br/>cho giao dịch thẻ"]
    GD -.-> M3["M3. Công cụ chăm sóc khách hàng<br/>(PRD riêng)"]
    M1 --> M4["M4. Báo cáo<br/>cho merchant"]
    M1 --> M5["M5. Hoàn tiền,<br/>tra soát, chargeback"]
    M5 --> M2
    GD -->|"thẻ: gần như ngay<br/>QR: theo chu kỳ"| VTM["Tiền về TK VTM<br/>(số dư, rút tiền)"]
    VTM --> M1
    M5 -->|"trừ số dư"| VTM
    RC["M6. Đối soát VTT – VDF – Visa<br/>(PRD riêng, nội bộ)"] -.->|"lệch tác động tiền merchant:<br/>điều chỉnh, tra soát do VDF mở"| M5
```

**Bảng mô tả hành trình khách hàng (User Story Map)**

| Chặng | User Story | Note |
|-------|------------|------|
| Chặng 1: Nhận thức về thương hiệu | N/a | Thuộc PRD onboard, phát triển merchant |
| Chặng 2: Tìm hiểu thông tin | N/a | Thuộc PRD onboard, phát triển merchant |
| Chặng 3: Onboard/Đăng ký dịch vụ | US1.6: Merchant cài đặt thông báo | Thiết lập ban đầu cho phần sau bán; onboard chính thuộc PRD khác (A1–A12) |
| Chặng 4: Sử dụng | US1.1: Merchant nhận thông báo khi thu tiền thành công | M1 |
| | US1.2: Merchant nhận kết quả giao dịch đang xử lý | M1 |
| | US1.3: Merchant xem biến động số dư TK VTM | M1 |
| | US1.4: Merchant tra cứu lịch sử giao dịch | M1 |
| | US1.7: Merchant quản lý Visa Accept tại màn nguồn tiền Viettel Money | M1; điểm tập trung mọi thông tin Visa Accept |
| | US1.8: Merchant nhận thông báo tiền QR về TK VTM | M1; chỉ khi QR quyết toán theo kỳ [Q5] |
| | US2.1: Merchant xem biểu phí áp dụng (khai phí) | M2 |
| | US2.2: Hệ thống áp quy tắc hóa đơn cho đơn thanh toán bằng thẻ | M2; bổ sung vào luồng hóa đơn có sẵn của Tendoo |
| | US4.1: Merchant xem doanh thu theo phương thức thanh toán | M4; bổ sung vào Báo cáo doanh thu có sẵn |
| | US4.2: Merchant xem thu chi, lợi nhuận có tính giao dịch thẻ | M4; bổ sung vào Báo cáo thu chi, lợi nhuận có sẵn |
| | US4.3: Merchant nhận báo cáo cuối ngày | M4 |
| | US4.4: Merchant xuất báo cáo ra file | M4 |
| Chặng 5: Liên hệ xử lý lỗi, khiếu nại | US5.2: Merchant hoàn tiền cho khách | M5. Không có hủy giao dịch (void) vì tiền thẻ về gần như ngay |
| | US5.3: Merchant tạo và theo dõi yêu cầu tra soát | M5; gồm tra soát do VDF chủ động mở sau đối soát (B5) |
| | US5.4: Merchant xử lý chargeback | M5 |
| | US2.3: Hệ thống xử lý hóa đơn khi hoàn tiền thẻ | M2 |
| Chặng 6: Gắn bó/Rời bỏ | US1.5: Merchant nhận cảnh báo hạn mức Visa Accept | M1; giữ merchant không bị gián đoạn khi đông khách |
| Chặng 7: Kết nối, yêu cầu hỗ trợ | N/a | Thuộc PRD Công cụ chăm sóc khách hàng và đối soát (US3.3 yêu cầu hỗ trợ, US3.4 hướng dẫn) |

**Bảng mô tả chi tiết Sản phẩm theo User Story Map**

##### M1. Thông báo, biến động số dư, lịch sử giao dịch

###### US1.1 - Merchant nhận thông báo khi thu tiền thành công

| User Story | Mô tả | Mockup | Note |
|------------|-------|--------|------|
| US1.1 | B1: Giao dịch thẻ (chạm, link) hoặc QR thành công (bước C5), đơn chuyển "Đã trả". Với thẻ: Visa Accept là phương thức nhận tiền vào TK VTM liên kết VisaPay, nên sự kiện kích hoạt thông báo là **báo có vào TK VTM** của giao dịch đó. | N/a | Tiền mặt chỉ ghi sổ, không gửi push. Với thẻ, đây là push duy nhất cho khoản tiền: báo có TK VTM chính là tiền về, không gửi thêm push "tiền về" (xem US1.3 B3) |
| | B2: Hệ thống gửi push và lưu vào hộp thư thông báo: số tiền, phương thức (Visa ****1234 / QR), mã đơn, thời gian. Với thẻ, nội dung ghi rõ tiền đã vào TK VTM, ví dụ "+500.000 đ vào TK Viettel Money – thẻ Visa ****1234, đơn #…". App đang mở thì hiện banner kèm âm báo. | [Mockup push] | Viettel Money có thể cũng gửi báo có biến động số dư cho cùng khoản tiền: cách tránh merchant nhận 2 push [Q17] |
| | B3: Merchant bấm thông báo → mở chi tiết giao dịch (US1.4). | [Mockup chi tiết GD] | |
| | B4: Nếu thông báo gửi không thành công, giao dịch vẫn hiện ở lịch sử và hộp thư khi merchant mở app. | | Lịch sử là nguồn đúng, push chỉ để báo |

###### US1.2 - Merchant nhận kết quả giao dịch đang xử lý

| User Story | Mô tả | Mockup | Note |
|------------|-------|--------|------|
| US1.2 | B1: Giao dịch chưa có kết quả (bước C4.1) → đơn ở trạng thái "Đang xử lý". | [Mockup màn đang xử lý] | Không cho thực hiện lại giao dịch khi đang xử lý, tránh trừ tiền khách 2 lần |
| | B2: Hệ thống truy vấn lại tự động đến khi có kết quả cuối. | | Thời gian chờ tối đa: [Q6] |
| | B3a: Thành công → đơn chuyển "Đã trả", gửi thông báo như US1.1. | | |
| | B3b: Thất bại → đơn về "Chưa trả", thông báo merchant thu lại bằng cách khác. | | |
| | B3c: Thành công nhưng trong lúc chờ merchant đã đánh dấu đơn thu bằng cách khác (tiền mặt, QR) → không ghi nhận đơn trả 2 lần; giao dịch thẻ gắn nhãn "Thu trùng", gửi push luôn bật "Khách đã bị thu 2 lần cho đơn #…", nút "Hoàn tiền ngay" mở US5.2 với số tiền điền sẵn toàn bộ. | [Mockup cảnh báo thu trùng] | Muốn thu cách khác khi đang chờ, merchant phải xác nhận "Khách sẽ trả bằng cách khác" và được nhắc rủi ro thu trùng |
| | B4: Quá thời gian chờ mà chưa có kết quả → gợi ý merchant tạo tra soát (US5.3), điền sẵn thông tin giao dịch. | | |

###### US1.3 - Merchant xem biến động số dư TK VTM

| User Story | Mô tả | Mockup | Note |
|------------|-------|--------|------|
| US1.3 | B1: Merchant mở mục "Số dư" trên Tendoo → thấy số dư khả dụng TK VTM; số tiền đang tạm giữ do chargeback (chỉ khi [Q13] chọn tạm giữ và đang có chargeback); khoản phải thu (nếu có, US5.4 B6); tiền QR chờ về (chỉ khi QR quyết toán theo kỳ [Q5]). | [Mockup số dư] | Số dư lấy từ Viettel Money [Q8]. Tiền thẻ về gần như ngay nên không có mục "chờ quyết toán" cho thẻ |
| | B2: Danh sách biến động: tiền giao dịch thẻ về (từng giao dịch), tiền QR về, hoàn tiền, trừ hoặc tạm giữ do chargeback, thu khoản phải thu, điều chỉnh sau tra soát hoặc đối soát (ghi có bổ sung, thu hồi; ghi kèm mã tra soát), rút tiền, phí (nếu có). Mỗi dòng có số tiền +/−, số dư sau, thời gian, liên kết tới giao dịch gốc. Tiền từ Visa Accept ghi là "Nhận thanh toán thẻ Visa – đơn #…", không hiện thông tin thẻ VisaPay hay nội dung kỹ thuật từ backend. | | Merchant cá nhân dùng chung TK VTM cho chi tiêu cá nhân: mặc định chỉ hiện biến động phát sinh từ Tendoo, có bộ lọc "Tất cả biến động" nếu VTM cho phép [Q8] |
| | B3: Có biến động số dư thì gửi push (bật/tắt ở US1.6). **Quy tắc gộp:** một sự kiện tiền chỉ gửi một push. Tiền thẻ về (báo có TK VTM từ Visa Accept) dùng push nhận tiền của US1.1, tiền QR theo kỳ dùng push của US1.8, hoàn tiền dùng push của US5.2, chargeback dùng push của US5.4; push biến động số dư chỉ gửi cho biến động không thuộc các sự kiện đó. | | Tránh merchant nhận 2 push cho cùng một khoản tiền |
| | B4: Merchant bấm "Rút tiền" → chuyển sang Viettel Money để rút. | | Rút tiền thực hiện trên VTM, ngoài phạm vi Tendoo |

###### US1.4 - Merchant tra cứu lịch sử giao dịch

| User Story | Mô tả | Mockup | Note |
|------------|-------|--------|------|
| US1.4 | B1: Merchant mở "Lịch sử giao dịch" → danh sách giao dịch mới nhất trước: số tiền, phương thức, trạng thái, giờ. | [Mockup danh sách] | Gồm thẻ, link, QR và tiền mặt (ghi sổ) |
| | B2: Lọc theo khoảng ngày, phương thức (chạm thẻ, link, QR, tiền mặt), trạng thái (Thành công, Đang xử lý, Thất bại, Đã hoàn một phần, Đã hoàn, Đang khiếu nại). Tìm theo mã giao dịch, mã đơn, 4 số cuối thẻ, số tiền. | | Tìm theo 4 số cuối thẻ để xác nhận nhanh khi khách hỏi "tôi trả chưa" |
| | B3: Bấm một giao dịch → chi tiết: mã giao dịch, mã đơn, thời gian, phương thức, thẻ đã che (loại thẻ, 4 số cuối, nước phát hành), số tiền, phí, trạng thái, trạng thái tiền về TK VTM (Đã về lúc hh:mm / Chưa về), lịch sử hoàn và khiếu nại. | [Mockup chi tiết] | Không hiển thị đủ số thẻ |
| | B4: Từ chi tiết, merchant thực hiện được (nếu đủ điều kiện): Hoàn tiền (US5.2), Xem hoặc xuất hóa đơn của đơn hàng (luồng có sẵn của Tendoo), Gửi biên nhận (US3.1, PRD Công cụ chăm sóc khách hàng và đối soát), Tra soát (US5.3). | | Nút chỉ hiện khi giao dịch đủ điều kiện |

###### US1.5 - Merchant nhận cảnh báo hạn mức Visa Accept

| User Story | Mô tả | Mockup | Note |
|------------|-------|--------|------|
| US1.5 | B1: Màn hình chính và màn hình thu tiền có thanh hạn mức tháng rút gọn: đã dùng / 100 triệu đồng và số giao dịch / 2.000. Bấm vào → mở phần hạn mức chi tiết tại màn nguồn tiền VTM (US1.7 B3). | [Mockup thanh hạn mức] | Chỉ với merchant đã mở Visa Accept. Chi tiết hạn mức chỉ đặt một nơi là US1.7 |
| | B1.1: **Quy tắc tính hạn mức (đề xuất, cần Visa xác nhận [Q9]):** chỉ tính giao dịch chạm thẻ, link thành công; giao dịch thất bại không tính; hoàn tiền không trả lại hạn mức. Giao dịch "Đang xử lý" (US1.2) được **tạm tính** vào hạn mức (giữ chỗ) cho đến khi có kết quả: thành công thì tính chính thức, thất bại thì trả lại. Hạn mức theo giao dịch (8 triệu đồng) và hạn mức tháng áp dụng cho **số tiền trả bằng thẻ của lần thanh toán đó**, không phải tổng đơn; mỗi lần thanh toán bằng thẻ tính là 1 giao dịch vào hạn mức 2.000. | | Tạm tính để 2 giao dịch chạy song song không cùng vượt hạn mức |
| | B2: Khi chạm 80% giá trị hoặc số giao dịch → push và banner "Sắp hết hạn mức nhận thẻ tháng này, còn X đồng / Y giao dịch". | | Ngưỡng 80% **(đề xuất)** |
| | B3: Khi chạm 95% → nhắc lần hai, kèm hướng dẫn nhận QR hoặc tiền mặt. | | Ngưỡng 95% **(đề xuất)** |
| | B4: Tại bước chọn cách trả (C2), hệ thống so **số tiền định trả bằng thẻ** với mức tối đa được phép = min(8 triệu đồng, hạn mức tháng còn lại sau tạm tính). Vượt mức → khóa (không ẩn) nút chạm thẻ và link, hiện lý do ("Tối đa 8 triệu/giao dịch thẻ" hoặc "Còn X đồng hạn mức tháng"), gợi ý QR hoặc tiền mặt (C2.1). Hệ thống chặn trước khi gửi sang Visa. | [Mockup C2.1] | Không đưa nhánh nâng gói SMB (ngoài phạm vi) |
| | B4.1: **Đơn trả nhiều phương thức** (nếu Tendoo hỗ trợ trả một đơn bằng nhiều phương thức, [Q21]): khi tổng đơn vượt mức tối đa nhưng mức tối đa còn > 0, C2.1 có thêm lựa chọn "Trả một phần bằng thẻ": điền sẵn phần thẻ bằng mức tối đa (merchant sửa được, không vượt), phần còn lại thu bằng QR hoặc tiền mặt. Đơn chỉ chuyển "Đã trả" khi đủ các phần; ghi nhận theo US4.1 B3. Hết số giao dịch (2.000) thì không có lựa chọn này. | [Mockup trả một phần bằng thẻ] | Không cho tách một đơn thành nhiều giao dịch thẻ để lách hạn mức 8 triệu/giao dịch **(đề xuất)**, cần Visa xác nhận [Q9] |
| | B5: Sang tháng mới → hạn mức đặt lại, gửi thông báo "Hạn mức nhận thẻ đã được làm mới". | | Thời điểm đặt lại: [Q9] |

###### US1.6 - Merchant cài đặt thông báo

| User Story | Mô tả | Mockup | Note |
|------------|-------|--------|------|
| US1.6 | B1: Merchant mở Cài đặt → Thông báo. | [Mockup cài đặt] | |
| | B2: Bật/tắt theo nhóm: nhận tiền, biến động số dư, hoàn tiền, tra soát và khiếu nại, tiền QR về theo kỳ (nếu có), báo cáo cuối ngày. Cảnh báo hạn mức và chargeback luôn bật. | | Thông báo liên quan rủi ro mất tiền không cho tắt |
| | B3: Chọn âm báo; chỉnh giờ gửi báo cáo cuối ngày (US4.3). | | |
| | B4: Thay đổi được lưu ngay, áp dụng cho các thông báo tiếp theo; nếu merchant tắt quyền thông báo của hệ điều hành thì hiện nhắc bật lại kèm hướng dẫn. | | |

###### US1.7 - Merchant quản lý Visa Accept tại màn nguồn tiền Viettel Money

> **Nguyên tắc:** Visa Accept là phương thức nhận tiền vào TK VTM có liên kết VisaPay, nên mọi thông tin quản lý Visa Accept đặt tại màn **"Thông tin tài khoản"** của nguồn tiền Viettel Money (mục quản lý nguồn tiền trên Tendoo). Các màn khác (màn chính, thu tiền, Phí dịch vụ, Hướng dẫn) chỉ hiện phần rút gọn hoặc liên kết về đây.
>
> **Không hiển thị thẻ VTM VisaPay:** thẻ ảo chỉ dùng ở backend (xem Chính sách 5.1.1). Khối Visa Accept không có thông tin, số thẻ hay trạng thái của thẻ VisaPay; khi mở Visa Accept, việc tạo VisaPay chạy ngầm, merchant chỉ thấy kết quả mở nhận thẻ thành công hoặc thất bại.
>
> **Màn hiện có (giữ nguyên):** mã QR nhận tiền của TK VTM, tên chủ tài khoản, ngân hàng "Viettel Money", số tài khoản (sao chép được), Tải QR, Chia sẻ, Liên kết loa báo tiền về, ô đồng ý cho Viettel chia sẻ dữ liệu với Viettel Money, nút xóa nguồn tiền (thùng rác).

| User Story | Mô tả | Mockup | Note |
|------------|-------|--------|------|
| US1.7 | B1: Merchant mở quản lý nguồn tiền → Viettel Money → màn "Thông tin tài khoản". Thêm khối **"Nhận thanh toán thẻ Visa (Visa Accept)"** ngay dưới khối thông tin tài khoản (sau Tải QR, Chia sẻ), trước khối loa báo tiền về. | [Mockup màn nguồn tiền VTM có khối Visa Accept] | Chủ cửa hàng mới thấy khối này [Q1] |
| | B2: Khối hiển thị theo **2 trạng thái Visa Accept**: **Chưa mở** → điểm chạm mời kích hoạt: giới thiệu ngắn (nhận thẻ Visa của khách quốc tế, tiền về TK VTM này gần như ngay) và nút "Mở nhận thẻ Visa", bấm vào luồng mở Visa Accept của PRD onboard; **Đang hoạt động** → hiện các thông tin B3–B6. | | Luồng mở Visa Accept (check VTM → tạo VisaPay ở backend → kết quả) thuộc PRD onboard; ở đây chỉ là điểm vào. Mở xong thì khối chuyển sang "Đang hoạt động" |
| | B3: **Hạn mức tháng (chi tiết):** thanh giá trị đã dùng / 100 triệu đồng, thanh số giao dịch / 2.000, hạn mức mỗi giao dịch 8 triệu đồng, ngày làm mới hạn mức. Có dòng "Cách tính hạn mức" giải thích quy tắc US1.5 B1.1. Bấm "Xem giao dịch tính vào hạn mức" → lịch sử (US1.4) lọc sẵn chạm thẻ, link, tháng hiện tại. Đã chạm ngưỡng 80%/95% thì khối đổi màu cảnh báo, kèm gợi ý nhận QR hoặc tiền mặt. | [Mockup hạn mức chi tiết] | Đây là nơi duy nhất có chi tiết hạn mức; màn chính, màn thu tiền chỉ có thanh rút gọn (US1.5 B1). Không có nút nâng hạn mức (nâng gói SMB ngoài phạm vi) |
| | B4: **Tiền nhận qua thẻ tháng này:** tổng tiền đã về TK VTM qua Visa Accept, số đã hoàn, số chargeback đang mở; số tiền đang tạm giữ hoặc khoản phải thu (chỉ hiện khi có, US5.4). Bấm từng dòng → lịch sử lọc Visa Accept (US1.4), danh sách chargeback (US5.4) hoặc mục Số dư (US1.3). | | Số liệu cùng nguồn với báo cáo (M4) |
| | B5: **Biểu phí Visa Accept:** phí áp dụng cho chạm thẻ, link (MDR, phí khách trả nếu có), ngày hiệu lực; có thay đổi phí sắp hiệu lực thì hiện nhãn "Sắp thay đổi từ dd/mm". Bấm → "Phí dịch vụ" (US2.1) lọc sẵn Visa Accept. | | Biểu phí: [Q2], [Q15] |
| | B6: **Hướng dẫn sử dụng:** các bài chọn lọc về Visa Accept: nhận thẻ bằng chạm, gửi link thanh toán, khi giao dịch đang xử lý, tiền thẻ về TK VTM, hoàn tiền thẻ, chargeback, hạn mức. Bấm "Xem tất cả" → "Hướng dẫn" (US3.4, PRD Công cụ chăm sóc khách hàng và đối soát) lọc chủ đề Visa Accept. | | |
| | B7: **Điều khoản:** xem điều khoản dịch vụ Visa Accept và văn bản chấp thuận xử lý dữ liệu (chia sẻ dữ liệu với Viettel Money) merchant đã đồng ý, kèm thời điểm đồng ý. | | |
| | B8: **Loa báo tiền về (khối đã có trên màn):** vì báo có của giao dịch Visa Accept chính là báo có TK VTM, loa liên kết ở màn này **phát cả tiền thẻ Visa Accept**, nội dung phân biệt được thẻ và QR (VD: "Nhận 500.000 đồng qua thẻ Visa"). | | Loa đang hỗ trợ những nguồn báo có nào: [Q18] |
| | B9: **Xóa nguồn tiền VTM (thùng rác) khi Visa Accept đang hoạt động:** hiện cảnh báo hệ quả "Sau khi xóa, cửa hàng không nhận được thanh toán thẻ Visa nữa". Chặn xóa, kèm lý do và đường dẫn tới việc cần làm, khi còn: lệnh hoàn đang xử lý, chargeback đang mở, tiền tạm giữ hoặc khoản phải thu, tra soát đang mở. | [Mockup cảnh báo xóa nguồn tiền] | Xóa có tắt luôn Visa Accept, có mở lại được không: [Q19]. Vòng đời tài khoản merchant ngoài phạm vi; ở đây chỉ đặt quy tắc chặn, cảnh báo |
| | B10: **Bỏ chọn đồng ý chia sẻ dữ liệu với Viettel Money khi Visa Accept đang hoạt động:** hiện cảnh báo hệ quả trước khi lưu (VD: Tendoo không khớp được báo có VTM với đơn, không có thông báo nhận tiền thẻ). | | Bỏ chọn có làm ngừng Visa Accept không: [Q19] |
| | B11: Mất mạng → hiện dữ liệu đã lưu kèm "Cập nhật lúc hh:mm"; nút "Mở nhận thẻ Visa" và xóa nguồn tiền bị khóa đến khi có mạng. | | Theo 5.1.3 mục 8 |

**Phác thảo khối Visa Accept:**

```
Chưa mở                                   Đang hoạt động
┌ Thông tin tài khoản ──────── [🗑] ┐     ┌ Thông tin tài khoản ──────── [🗑] ┐
│ [QR] HOANG NGUYEN HUY              │     │ [QR] HOANG NGUYEN HUY              │
│ Viettel Money · STK 0843…  [copy]  │     │ Viettel Money · STK 0843…  [copy]  │
│ [Tải QR]  [Chia sẻ]                │     │ [Tải QR]  [Chia sẻ]                │
├ Nhận thanh toán thẻ Visa ──────────┤     ├ Nhận thanh toán thẻ Visa ──────────┤
│ Nhận thẻ Visa của khách quốc tế,   │     │ Hạn mức tháng 12                   │
│ tiền về ngay TK Viettel Money này. │     │ ▓▓▓▓▓▓░░░░ 62/100 tr               │
│      [ Mở nhận thẻ Visa ]          │     │ ▓▓░░░░░░░░ 410/2.000 GD            │
├────────────────────────────────────┤     │ Tối đa 8 tr/GD · làm mới 01/01   > │
│ Liên kết loa báo tiền về [Liên kết]│     │ Tiền thẻ tháng này: 62 tr          │
│ [✓] Đồng ý chia sẻ với VTM…        │     │ 2 đã hoàn · 0 khiếu nại          > │
└────────────────────────────────────┘     │ Biểu phí Visa Accept             > │
                                           │ Hướng dẫn nhận thẻ               > │
                                           │ Điều khoản dịch vụ               > │
                                           ├────────────────────────────────────┤
                                           │ Loa báo tiền về (cả tiền thẻ)      │
                                           │ [✓] Đồng ý chia sẻ với VTM…        │
                                           └────────────────────────────────────┘
```

###### US1.8 - Merchant nhận thông báo tiền QR về TK VTM

| User Story | Mô tả | Mockup | Note |
|------------|-------|--------|------|
| US1.8 | **Chỉ áp dụng khi tiền QR về theo kỳ [Q5].** Tiền thẻ không có push riêng ở đây, vì push nhận tiền của US1.1 đã là push duy nhất (xem US1.3 B3). Nếu QR cũng về gần như ngay thì bỏ story này. | | |
| | B1: Tiền QR của một kỳ về TK VTM → push "Đã nhận X đồng tiền QR, kỳ ngày dd/mm". Đây là push duy nhất cho khoản tiền này. | [Mockup push tiền QR về] | |
| | B2: Bấm → mở lịch sử giao dịch (US1.4) lọc sẵn QR của kỳ đó; mỗi giao dịch có trạng thái tiền về TK VTM. | | |
| | B3: Kỳ có tiền bị trừ (khoản phải thu, chargeback) → push ghi rõ số gốc, số bị trừ, số thực nhận. | | |

##### M2. Biểu phí, hóa đơn cho giao dịch thẻ

> **Phạm vi hóa đơn:** Tendoo đã có hóa đơn điện tử kết nối SInvoice: cấu hình (MST, tài khoản SInvoice, mẫu và ký hiệu hóa đơn, chữ ký số, hình thức thanh toán hiển thị trên hóa đơn), chế độ phát hành (hiển thị khi bán hàng, luôn luôn phát hành, lưu trước và phát hành tự động lúc 22:00), nhập thông tin người mua, phát hành và quản lý hóa đơn bán ra. PRD **không đặc tả lại** các luồng này; chỉ bổ sung phần thay đổi do giao dịch thẻ Visa Accept: quy tắc hóa đơn cho đơn trả bằng thẻ (US2.2) và xử lý hóa đơn khi hoàn tiền thẻ (US2.3).

###### US2.1 - Merchant xem biểu phí áp dụng (khai phí)

| User Story | Mô tả | Mockup | Note |
|------------|-------|--------|------|
| US2.1 | B1: Merchant mở "Phí dịch vụ" → thấy biểu phí theo phương thức: chạm thẻ / link (Visa Accept), QR, rút tiền về ngân hàng (nếu có). Mở từ màn nguồn tiền VTM (US1.7 B5) thì lọc sẵn phần Visa Accept. | [Mockup biểu phí] | Phạm vi "khai phí" cần chốt: [Q2] |
| | B2: Nếu chính sách thu phí khách hàng: hiển thị phí khách trả, và phí đó hiện trên màn thanh toán, biên nhận của khách. | | Theo định hướng "merchant 0 đồng, thu phí khách hàng"; với giao dịch thẻ chỉ làm khi [Q15] xác nhận được phép |
| | B3: Phí thực tế của từng giao dịch hiện trong chi tiết giao dịch (US1.4). | | |
| | B4: Khi biểu phí thay đổi → thông báo merchant trước ngày hiệu lực. | | Số ngày báo trước: [Q2] |
| | B5: Nếu B2 áp dụng cho giao dịch thẻ: phí khách trả là một dòng trên hóa đơn điện tử của đơn (khi merchant phát hành hóa đơn theo luồng có sẵn). Phí Visa Accept trừ vào merchant (MDR) không lên hóa đơn của khách. | | Chỉ khi [Q15] xác nhận được phép |

###### US2.2 - Hệ thống áp quy tắc hóa đơn cho đơn thanh toán bằng thẻ

| User Story | Mô tả | Mockup | Note |
|------------|-------|--------|------|
| US2.2 | B1: **Hình thức thanh toán trên hóa đơn.** Khi merchant chọn "Theo nguồn tiền khi thanh toán" (cấu hình có sẵn), đơn trả bằng chạm thẻ hoặc link Visa Accept ghi hình thức thanh toán theo **phương thức khách trả (thẻ)**, không theo nguồn tiền nhận (TK VTM), để phân biệt với đơn QR cũng báo có vào TK VTM. Khi merchant chọn "Mặc định là TM/CK" thì giữ nguyên. | N/a (không có màn mới) | Giá trị ghi ở trường hình thức thanh toán gửi SInvoice: [Q3] |
| | B2: **Điều kiện phát hành.** Đơn trả bằng thẻ chỉ vào hàng phát hành (gợi ý khi bán hàng, "Luôn luôn bật phát hành hóa đơn", lượt phát hành tự động 22:00) khi giao dịch thẻ **thành công**. Đơn "Đang xử lý" (US1.2) nằm ở "Chưa phát hành" và không được phát hành tự động cho đến khi có kết quả; giao dịch thất bại → không phát hành hóa đơn cho lần thanh toán đó. | | Tránh phát hành hóa đơn cho đơn khách chưa trả |
| | B3: Đơn trả thẻ thất bại rồi trả bằng cách khác (QR, tiền mặt) → hóa đơn ghi theo phương thức của lần thanh toán thành công. Đơn thu trùng (US1.2 B3c) → đơn chỉ có một hóa đơn; khoản thu trùng được hoàn, không lập hóa đơn. | | |

###### US2.3 - Hệ thống xử lý hóa đơn khi hoàn tiền thẻ

| User Story | Mô tả | Mockup | Note |
|------------|-------|--------|------|
| US2.3 | B1: **Thời điểm nhắc:** khi lệnh hoàn thẻ của đơn đã phát hành hóa đơn chuyển trạng thái **"Hoàn thành"** (US5.2 B5) → push và hộp thư "Hóa đơn #… cần xử lý" kèm nút xử lý ngay; giao dịch gắn nhãn "Hóa đơn cần xử lý". Lệnh còn ở "Đã gửi hoàn": màn kết quả hoàn tiền chỉ ghi "Hóa đơn sẽ cần điều chỉnh khi hoàn tiền hoàn thành", chưa cho lập hóa đơn điều chỉnh, thay thế. Lệnh "Hoàn thất bại" (US5.2 B5b): không nhắc; nếu merchant hoàn cho khách bằng cách khác thì nhắc theo lần hoàn đó. | [Mockup xử lý HĐ] | Nếu luồng "Trả hàng" hiện có của Tendoo đã xử lý hóa đơn thì nối hoàn tiền thẻ vào luồng đó, không làm mới: [Q16] |
| | B2: Hoàn toàn bộ → gợi ý lập hóa đơn thay thế hoặc điều chỉnh giảm toàn bộ; hoàn một phần → gợi ý lập hóa đơn điều chỉnh. Thông tin điền sẵn từ hóa đơn gốc và lệnh hoàn. | | Theo quy định hóa đơn hiện hành; cần pháp chế xác nhận |
| | B3: Phát hành thành công → kết quả lưu trong chi tiết giao dịch, gỡ nhãn; hóa đơn điều chỉnh, thay thế gửi khách theo luồng gửi hóa đơn có sẵn. Thất bại → báo lý do, cho phát hành lại, không tạo trùng. | | |
| | B4: Merchant bỏ qua → nhắc lại bằng push sau 1 ngày và 3 ngày **(đề xuất)**; hóa đơn chưa xử lý hiện nhãn "Cần xử lý" trong Quản lý hóa đơn bán ra cho đến khi xử lý xong. | | |

##### M4. Báo cáo cho merchant

> **Nguyên tắc M4:** không làm màn hoặc tab báo cáo mới. Giao dịch Visa Accept được đưa vào các báo cáo **đang có** trong menu BÁO CÁO của Tendoo (Tổng quan báo cáo, Báo cáo lợi nhuận, Báo cáo doanh thu, Báo cáo kho hàng, Báo cáo thu chi, Báo cáo tổng hợp tồn kho). Giữ nguyên định nghĩa chỉ số của Tendoo (Tổng tiền đơn hàng, Tổng doanh thu, Doanh thu thuần, Lợi nhuận gộp, Tổng thu, Tổng chi, Chênh lệch), không thêm định nghĩa doanh thu riêng. Báo cáo kho hàng và tổng hợp tồn kho không đổi; Tổng quan báo cáo không đổi giao diện, chỉ tự có số liệu đơn trả bằng thẻ.
>
> Theo hướng dẫn sử dụng hiện tại, báo cáo Tendoo chưa có chiều **phương thức thanh toán**. Tiền chỉ được tách theo **nguồn tiền** ở Báo cáo thu chi (Tiền mặt, ViettelMoney, tài khoản ngân hàng). Visa Accept là phương thức nhận tiền vào TK VTM nên tiền thẻ thuộc nguồn tiền **ViettelMoney**, cùng nguồn với QR VTM. Vì vậy M4 phải bổ sung chiều phương thức thanh toán để merchant tách được tiền thẻ. Thẻ VTM VisaPay không hiện ở bất kỳ báo cáo hay file xuất nào.

###### US4.1 - Merchant xem doanh thu theo phương thức thanh toán

| User Story | Mô tả | Mockup | Note |
|------------|-------|--------|------|
| US4.1 | B1: Merchant mở BÁO CÁO → Báo cáo doanh thu → Doanh thu theo đơn hàng (luồng có sẵn), chọn kỳ như hiện tại. | [Mockup doanh thu theo đơn hàng] | Mở rộng "Báo cáo cửa hàng" trên sơ đồ hành trình |
| | B2: Bổ sung cột **"Phương thức thanh toán"** vào bảng (có trong "Thiết lập hiển thị" cột) và bộ lọc cùng tên vào bộ lọc có sẵn (cạnh Trạng thái thanh toán, Kênh bán). Giá trị: Tiền mặt, QR, Thẻ Visa – chạm thẻ, Thẻ Visa – link thanh toán. | | Tendoo đã lưu phương thức thanh toán trên đơn chưa: [Q21] |
| | B3: Đơn trả bằng nhiều phương thức (VD: một phần tiền mặt, một phần thẻ): cột hiện "Nhiều phương thức"; bấm vào xem số tiền từng phần. Lọc theo một phương thức thì đơn vẫn hiện, và tổng của bộ lọc chỉ cộng phần tiền trả bằng phương thức đó. | | |
| | B4: "Trạng thái thanh toán" và "Đã thu tiền" cập nhật theo kết quả Visa Accept: thành công → Đã thanh toán, cộng vào Đã thu tiền; đang xử lý (US1.2) → Chờ thanh toán, chưa cộng; thất bại → không cộng; hoàn một phần hoặc toàn bộ (US5.2) → Đã hoàn một phần / Đã hoàn, Đã thu tiền trừ số đã hoàn. | | Giá trị trạng thái theo danh mục hiện có của Tendoo; bổ sung nếu thiếu |
| | B5: Số tiền hoàn thẻ đi vào chỉ tiêu "Hoàn trả" đang có của Báo cáo lợi nhuận và Doanh thu thuần; chargeback đã thua ghi nhận như một khoản hoàn trả của đơn **(đề xuất)**. Không thêm chỉ tiêu doanh thu mới. | | |
| | B6: Bấm mã đơn → chi tiết đơn, có liên kết sang chi tiết giao dịch thẻ (US1.4 B3). | | |

###### US4.2 - Merchant xem thu chi, lợi nhuận có tính giao dịch thẻ

| User Story | Mô tả | Mockup | Note |
|------------|-------|--------|------|
| US4.2 | B1: Mỗi giao dịch Visa Accept thành công tự sinh một **khoản thu**: nguồn tiền ViettelMoney, phân loại "Bán hàng", gắn mã đơn, số tiền bằng số tiền thẻ của đơn. Merchant không phải lập phiếu thu. | [Mockup báo cáo thu chi] | Không tạo nguồn tiền mới cho thẻ. Phiếu thu của đơn hiện đang sinh tự động hay thủ công: [Q21] |
| | B2: Trong "Danh sách nguồn tiền" của Báo cáo thu chi, dòng ViettelMoney bấm mở được để xem tách theo phương thức: QR, Thẻ Visa (Visa Accept). Tổng dòng ViettelMoney giữ nguyên. Tab Khoản thu, Khoản chi có thêm bộ lọc phương thức thanh toán. | | |
| | B3: Nếu có phí Visa Accept trừ vào merchant: mỗi giao dịch (hoặc mỗi kỳ thu phí) tự sinh một **khoản chi** phân loại "Phí thanh toán thẻ", nguồn ViettelMoney, gắn mã đơn hoặc kỳ phí. Với "merchant 0 đồng" thì không sinh. | | Phí trừ theo từng giao dịch hay theo kỳ: [Q2] |
| | B4: Lệnh hoàn thẻ trừ số dư TK VTM (US5.2 B3, trạng thái "Đã gửi hoàn") tự sinh khoản chi phân loại "Hoàn tiền khách", nguồn ViettelMoney, gắn mã đơn gốc. Lệnh hoàn thất bại và được trả lại số dư (US5.2 B5b) sinh khoản thu "Trả lại hoàn tiền thất bại" cùng số tiền. Chargeback bị trừ tiền (US5.4: thua khi tạm giữ, hoặc trừ thẳng) sinh khoản chi phân loại "Chargeback" **đủ số tiền tranh chấp**, kể cả khi số dư không đủ và phần thiếu thành khoản phải thu (US5.4 B6); merchant thắng và được trả lại thì sinh khoản thu tương ứng. Tiền đang tạm giữ chưa sinh khoản nào. | | Tạm giữ hay trừ thẳng: [Q13]. Ghi khoản chi tại thời điểm trừ số dư để thu chi khớp với biến động (B6) |
| | B5: Báo cáo lợi nhuận: khoản chi "Phí thanh toán thẻ" tự cộng vào "Chi phí khác" để Tổng lợi nhuận không bị cao hơn thực tế. | | |
| | B6: Phần thẻ của nguồn ViettelMoney trong thu chi khớp được với biến động số dư TK VTM (US1.3) theo công thức:<br>**Tổng khoản thu thẻ − Tổng khoản chi thẻ = Tổng biến động do Visa Accept trong kỳ − (Khoản phải thu còn lại cuối kỳ − Khoản phải thu còn lại đầu kỳ)**.<br>Quy ước: (i) khoản thu thẻ gồm bán hàng, trả lại hoàn tiền thất bại, trả lại chargeback thắng; khoản chi thẻ gồm phí thanh toán thẻ, hoàn tiền khách, chargeback (B3, B4); (ii) tạm giữ và giải tỏa tạm giữ (US5.4 B2 phương án a) không tính vào biến động trong công thức, vì tiền chưa rời TK VTM; (iii) chargeback khi số dư không đủ (US5.4 B6): khoản chi sinh đủ số tiền, còn biến động chỉ gồm phần đã trừ được và các lần "Thu khoản phải thu" sau đó; phần chưa thu là khoản phải thu còn lại. Khi có khoản phải thu, Báo cáo thu chi hiện thêm dòng "Khoản phải thu còn lại" để merchant hiểu chênh lệch. Có lệch ngoài công thức thì merchant tạo tra soát (US5.3); phía hệ thống, lệch được phát hiện ở đối soát VTT – VDF (M6, PRD Công cụ chăm sóc khách hàng và đối soát). | | Số liệu cùng nguồn với US1.7 B4 |

###### US4.3 - Merchant nhận báo cáo cuối ngày

| User Story | Mô tả | Mockup | Note |
|------------|-------|--------|------|
| US4.3 | B1: Đến giờ chốt (mặc định 22:00, merchant chỉnh được) → push tóm tắt: doanh thu ngày, số đơn, tách tiền mặt, QR và thẻ Visa, số tiền đã về TK VTM trong ngày, tiền QR chờ về (nếu QR quyết toán theo kỳ). | [Mockup push] | Giờ mặc định **(đề xuất)**. Chỉ là push, không thêm màn báo cáo mới |
| | B2: Bấm vào → mở Báo cáo thu chi kỳ "Hôm nay" (US4.2): merchant xem tổng nguồn Tiền mặt để đối chiếu két, nguồn ViettelMoney tách QR và thẻ. Nếu còn giao dịch đang xử lý chưa có kết quả thì có dòng nhắc, bấm vào mở lịch sử giao dịch đã lọc "Đang xử lý" (US1.4). | | |

###### US4.4 - Merchant xuất báo cáo ra file

| User Story | Mô tả | Mockup | Note |
|------------|-------|--------|------|
| US4.4 | B1: Dùng chức năng "Xuất Excel" có sẵn của Tendoo (Doanh thu theo đơn hàng, Lịch sử xuất báo cáo); không làm luồng xuất file mới. | [Mockup xuất file] | |
| | B2: File Doanh thu theo đơn hàng có thêm các cột: Phương thức thanh toán, số tiền theo từng phương thức (đơn nhiều phương thức), Trạng thái thanh toán, Số đã hoàn. | | Dùng để ghi sổ, kê khai thuế HKD |
| | B3: Báo cáo thu chi xuất được Excel danh sách khoản thu, khoản chi kèm nguồn tiền, phương thức thanh toán, phân loại, mã đơn. Nếu Báo cáo thu chi chưa có xuất file thì bổ sung nút "Xuất Excel" theo cùng mẫu với báo cáo khác. | | |
| | B4: File không có số thẻ đầy đủ của khách (chỉ 4 số cuối nếu có cột thẻ) và không có thông tin thẻ VTM VisaPay. | | |
| | B5: Chọn gửi email: mặc định email trong hồ sơ cửa hàng; chưa có email → merchant nhập email (kiểm tra định dạng), có tùy chọn lưu vào hồ sơ. | | Merchant cá nhân có thể chưa khai báo email |
| | B6: Kỳ dài, file lớn → tạo file ở nền, push khi xong; lỗi → báo và cho thử lại. | | |

##### M5. Hoàn tiền, tra soát, chargeback

> Không có story hủy giao dịch (void): tiền thẻ về TK VTM gần như ngay sau giao dịch nên không còn khoảng thời gian "trước quyết toán" để hủy. Merchant muốn trả lại tiền cho khách thì dùng hoàn tiền (US5.2).

###### US5.2 - Merchant hoàn tiền cho khách

| User Story | Mô tả | Mockup | Note |
|------------|-------|--------|------|
| US5.2 | B1: Từ chi tiết giao dịch thành công và tiền đã về TK VTM → "Hoàn tiền". | [Mockup hoàn tiền] | Trong thời hạn được hoàn [Q4]. Giao dịch thẻ vừa thành công mà tiền chưa kịp về ví thì nút hiện mờ kèm "Đang chờ tiền về", thường chỉ vài giây |
| | B1.1: **Chặn hoàn khi đang khiếu nại.** Giao dịch ở trạng thái "Đang khiếu nại" (US5.4) → nút "Hoàn tiền" bị khóa (không ẩn), hiện lý do "Giao dịch đang có khiếu nại từ ngân hàng của khách. Nếu đồng ý trả lại tiền cho khách, hãy chọn Chấp nhận khiếu nại", bấm vào mở chargeback đó (US5.4 B3). Giao dịch có lệnh hoàn đang ở "Đã gửi hoàn" → không cho tạo lệnh hoàn mới cho đến khi lệnh trước có kết quả. | | Tránh khách nhận tiền 2 lần (lệnh hoàn và chargeback). Chargeback đến sau khi đã hoàn: xem US5.4 B1.1 |
| | B2: Chọn hoàn toàn bộ hoặc một phần; nhập số tiền ≤ số còn có thể hoàn; chọn lý do. | | Cho hoàn một phần nhiều lần, tổng không vượt số đã thu |
| | B3: Tiền hoàn luôn trừ từ số dư khả dụng TK VTM (tiền thẻ đã về ví gần như ngay sau giao dịch). Số dư không đủ → báo số còn thiếu và hướng dẫn nạp tiền vào VTM. | | Cách trừ tiền từ VTM: [Q8] |
| | B4: Merchant xác thực PIN hoặc sinh trắc → gửi lệnh. Lệnh có mã duy nhất, bấm lặp hay mất mạng cũng không hoàn hai lần. | | |
| | B5: Thẻ: tiền hoàn về đúng thẻ khách đã trả; trạng thái "Đã gửi hoàn" → "Hoàn thành"; push kết quả cho merchant (theo quy tắc gộp ở US1.3 B3). Biến động số dư hiện ở US1.3. | | Thời gian tiền về thẻ khách phụ thuộc ngân hàng phát hành |
| | B5b: Lệnh hoàn bị từ chối (Visa, ngân hàng phát hành từ chối, thẻ đã đóng…) → trạng thái "Hoàn thất bại", hiện lý do; số tiền đã trừ được trả lại số dư TK VTM và hiện ở US1.3; push cho merchant. Merchant chọn: thử lại, hoàn cho khách bằng cách khác (tiền mặt, ghi nhận tay) hoặc tạo tra soát (US5.3). | [Mockup hoàn thất bại] | Không tự động thử lại để tránh hoàn hai lần |
| | B6: Gửi biên nhận hoàn tiền cho khách (US3.1, PRD Công cụ chăm sóc khách hàng và đối soát); nếu giao dịch có hóa đơn → US2.3. | | |
| | B7: Tiền mặt: merchant ghi nhận hoàn tay, đơn cập nhật; QR: theo [Q12]. | | |

###### US5.3 - Merchant tạo và theo dõi yêu cầu tra soát

| User Story | Mô tả | Mockup | Note |
|------------|-------|--------|------|
| US5.3 | B1: Merchant tạo tra soát từ chi tiết giao dịch trong các trường hợp: giao dịch đang xử lý quá thời gian chờ; khách báo đã bị trừ tiền nhưng merchant không thấy giao dịch; giao dịch thành công nhưng tiền chưa về VTM sau thời gian tối đa (thẻ) hoặc chu kỳ (QR) [Q5]; số tiền lệch. | [Mockup] | Giao dịch không có trong lịch sử: tạo từ mục Hỗ trợ (US3.3 B1.1, PRD Công cụ chăm sóc khách hàng và đối soát), nhập thời gian, số tiền, 4 số cuối thẻ; tra soát tạo ra hiện trong cùng danh sách tra soát này |
| | B2: Thông tin giao dịch điền sẵn; merchant chọn loại, mô tả, đính kèm chứng từ. | | |
| | B3: Nhận mã tra soát và hạn trả lời dự kiến; theo dõi trạng thái; push khi có kết quả. | | Hạn xử lý: [Q7] |
| | B4: Kết quả: tiền được ghi có hoặc điều chỉnh (hiện ở US1.3), hoặc giải thích lý do. | | |
| | B5: **Tra soát do VDF mở:** khi đối soát VTT – VDF – Visa phát hiện lệch có tác động đến tiền hoặc trạng thái đơn của merchant (M6), VDF mở tra soát thay merchant → merchant nhận push "VDF đang kiểm tra giao dịch #…", tra soát hiện trong danh sách như tra soát merchant tạo, ghi rõ nguồn "VDF chủ động kiểm tra". Có điều chỉnh tiền → push ghi số tiền, lý do; biến động hiện ở US1.3. Lệch chỉ nội bộ giữa VTT, VDF, Visa mà không tác động merchant thì không báo merchant. | [Mockup tra soát do VDF mở] | Danh mục lệch nào báo merchant: theo bảng loại lệch ở US6.3, PRD Công cụ chăm sóc khách hàng và đối soát |

###### US5.4 - Merchant xử lý chargeback

| User Story | Mô tả | Mockup | Note |
|------------|-------|--------|------|
| US5.4 | B1: Khi VDF nhận khiếu nại từ ngân hàng phát hành qua Visa → push luôn bật và giao dịch chuyển "Đang khiếu nại": lý do, số tiền, hạn nộp chứng từ. | [Mockup chargeback] | |
| | B1.1: **Chargeback đến khi giao dịch đã có hoàn tiền.** Màn chargeback hiện các lệnh hoàn đã có của giao dịch (số tiền, ngày, trạng thái). Lệnh hoàn "Hoàn thành" hoặc "Đã gửi hoàn" được tự đính kèm làm chứng từ, kèm gợi ý "Phản đối: đã hoàn X đồng cho khách ngày dd/mm". Số tiền bị tạm giữ hoặc trừ (B2) không vượt số tiền giao dịch trừ số đã hoàn thành công **(đề xuất)**. | | Tránh merchant bị trừ cả lệnh hoàn và chargeback. Quy tắc trừ phần đã hoàn khi Visa vẫn xử lý đủ số tiền: [Q13] |
| | B2: Tiền giao dịch đã nằm trong TK VTM, nên xử lý số tiền tranh chấp theo một trong hai cách [Q13]: **(a) Tạm giữ:** khóa số tiền đó trên TK VTM, hiện ở mục "Tạm giữ" (US1.3); **(b) Trừ thẳng:** trừ ngay khỏi số dư, hiện là biến động "Trừ do khiếu nại". | | Phương án (a) cần VTM hỗ trợ khóa một phần số dư [Q8]. Phương án (b) không có trạng thái tạm giữ |
| | B3: Merchant chọn: **Chấp nhận** (đồng ý hoàn cho khách) hoặc **Phản đối** (nộp chứng từ). Gợi ý chứng từ theo lý do khiếu nại: hóa đơn, biên nhận, ảnh đơn hàng hoặc sản phẩm, tin nhắn với khách. Hóa đơn, biên nhận có trên Tendoo được đính kèm sẵn. | | Chứng từ: JPG, PNG, PDF; tối đa 10 file, mỗi file ≤ 5 MB **(đề xuất)**; nộp xong không sửa được, chỉ bổ sung trước hạn |
| | B4: Nhắc trước hạn nộp (VD: còn 3 ngày, còn 1 ngày). Quá hạn không nộp → coi như chấp nhận. | | Thời hạn theo quy định Visa và VDF [Q13] |
| | B5: Có kết quả → push. Thắng: giải tỏa tạm giữ (a) hoặc trả lại số đã trừ vào TK VTM (b). Thua: trừ số tạm giữ (a) hoặc giữ nguyên khoản đã trừ (b). Lịch sử khiếu nại lưu trong chi tiết giao dịch. | | |
| | B6: Số dư TK VTM không đủ để tạm giữ hoặc trừ → ghi nhận **khoản phải thu** của merchant, hiện rõ ở mục Số dư (US1.3); tự trừ dần vào tiền các giao dịch tiếp theo khi về TK VTM; push luôn bật báo số tiền còn nợ và hướng dẫn nạp tiền vào VTM. | [Mockup khoản phải thu] | Cơ chế cuối cùng (âm ví, trừ vào tiền về sau, hạn thanh toán): [Q13] |

#### 5.1.3. Yêu cầu phi chức năng

| STT | Nhóm | Yêu cầu |
|-----|------|---------|
| 1 | Hiệu năng | Push nhận tiền: p95 ≤ 5 giây từ khi có kết quả giao dịch. Danh sách lịch sử giao dịch tải ≤ 2 giây; báo cáo 12 tháng ≤ 3 giây **(đề xuất)**. |
| 2 | Tính sẵn sàng | Lịch sử, số dư, hoàn tiền: ≥ 99,9%/tháng, tính cho phần hệ thống Tendoo, VDF; không gồm thời gian gián đoạn của đối tác (Visa, VTM, nhà cung cấp hóa đơn). Khi hệ thống đối tác (Visa, VTM, nhà cung cấp hóa đơn) lỗi, app báo rõ chức năng tạm gián đoạn, không báo lỗi chung chung. |
| 3 | Toàn vẹn dữ liệu | Trạng thái giao dịch thống nhất giữa Tendoo, VDF và VTM. Hoàn tiền, lập hóa đơn điều chỉnh, thay thế khi hoàn tiền chống trùng: gửi lặp không tạo hai lệnh. Lịch sử giao dịch là nguồn dữ liệu đúng; push chỉ là kênh báo. |
| 4 | Bảo mật | Không hiển thị và không lưu đủ số thẻ trên Tendoo (theo PCI DSS), chỉ hiện loại thẻ và 4 số cuối. Hoàn tiền, chấp nhận chargeback phải xác thực lại. Ghi log mọi thao tác liên quan đến tiền: ai, lúc nào, thiết bị nào. |
| 5 | Phân quyền | Nhân viên (nếu Tendoo có tài khoản nhân viên) không được hoàn tiền, xem số dư, quản lý Visa Accept và nguồn tiền VTM (US1.7); chỉ xem giao dịch mình thu **(đề xuất)** [Q1]. |
| 6 | Lưu trữ | Merchant xem được lịch sử, báo cáo tối thiểu 24 tháng trong app **(đề xuất)**; dữ liệu gốc lưu theo quy định về chứng từ, hóa đơn. |
| 7 | Ngôn ngữ, thời gian | Giao diện merchant bằng tiếng Việt. Thời gian theo GMT+7; thời điểm tiền về TK VTM hiển thị đến phút. |
| 8 | Ngoại tuyến | Mất mạng: hiện dữ liệu đã lưu kèm "Cập nhật lúc hh:mm"; chặn thao tác tiền (hoàn tiền, chấp nhận chargeback) cho đến khi có mạng. |
| 9 | Dễ dùng | Đối tượng là hộ nhỏ, nhiều người lớn tuổi, lần đầu nhận thẻ: hỗ trợ cỡ chữ lớn của hệ điều hành mà không vỡ bố cục; hoàn tiền hoàn thành trong tối đa 4 màn hình từ chi tiết giao dịch **(đề xuất)**; thông báo lỗi và trạng thái viết bằng lời thường, kèm việc merchant cần làm tiếp, không dùng mã lỗi. |

## 6. Yêu cầu đặt event tracking

- [ ] Đặt event tracking trên hệ thống EVT
- [ ] Đặt event tracking trên hệ thống Adjust
- [ ] Không đặt event tracking

> Chưa chọn: Tendoo là app của VTT, cần VTT xác nhận hệ thống tracking đang dùng [Q14]. Event đề xuất tối thiểu:

| Module | Event đề xuất |
|--------|---------------|
| M1 | `push_payment_received_open`, `txn_pending_resolved` (success/fail/timeout), `txn_double_charge_detected`, `txn_history_view`, `txn_history_filter`, `txn_detail_view`, `balance_view`, `withdraw_redirect_vtm`, `limit_warning_shown` (80/95/100), `limit_block_at_checkout`, `notification_setting_change`, `visa_accept_hub_view` (not_opened/active), `visa_accept_open_click`, `visa_accept_limit_detail_view`, `visa_accept_fee_view`, `visa_accept_guide_open`, `visa_accept_terms_view`, `vtm_source_delete_attempt` (warned/blocked/done), `vtm_consent_uncheck`, `push_qr_settlement_open` (nếu có US1.8) |
| M2 | `fee_schedule_view`, `einvoice_card_issue_blocked_pending` (đơn thẻ chưa có kết quả bị giữ lại), `einvoice_adjust_suggest_shown`, `einvoice_adjust_done` (replace/adjust) |
| M4 | `report_view` (theo báo cáo, kỳ), `report_filter_payment_method`, `cashflow_vtm_breakdown_open`, `eod_report_open`, `report_export` (theo báo cáo) |
| M5 | `refund_submit` (full/partial), `refund_result` (success/fail), `refund_insufficient_balance`, `dispute_create`, `dispute_vdf_initiated_view` (US5.3 B5), `dispute_status_view`, `chargeback_open`, `chargeback_evidence_submit`, `chargeback_accept` |

> Mẫu số của chỉ số 4.1 #4 (tổng lượt hoàn tiền, gồm cả lượt do tổng đài, back-office) và 4.1 #6 (yêu cầu hỗ trợ qua tổng đài) lấy từ hệ thống xử lý thanh toán và hệ thống CSKH của VDF/VTT, không lấy từ event trong app.

---

## Phụ lục A. Ngoài phạm vi và phụ thuộc

| Hạng mục | Xử lý trong PRD này |
|----------|---------------------|
| Back-office cho VDF (vận hành tra soát, chargeback, cấu hình phí, hạn mức) | Viết ở bản sau, khi đã chốt xong nghiệp vụ phía merchant |
| Đối soát giao dịch giữa VTT, VDF và Visa; tra cứu giao dịch xuyên hệ thống cho CSKH | Viết ở PRD Công cụ chăm sóc khách hàng và đối soát (M6). Không có màn đối soát cho merchant; PRD này chỉ nhận kết quả qua US1.3, US1.4, US5.3 B5 |
| Cấu hình, phát hành, quản lý hóa đơn điện tử (kết nối SInvoice) | Dùng luồng có sẵn của Tendoo; PRD chỉ bổ sung US2.2, US2.3 |
| Hủy giao dịch thẻ (void) | Không áp dụng: tiền thẻ về TK VTM gần như ngay nên không còn khoảng "trước quyết toán"; merchant dùng hoàn tiền (US5.2) |
| Nâng gói SMB, nhận thẻ đầy đủ | Ngoài phạm vi phase này; cảnh báo hạn mức chỉ gợi ý QR, tiền mặt |
| Vòng đời tài khoản merchant (cập nhật thông tin, khóa, đóng tài khoản) | Ngoài phạm vi phase này |
| Rủi ro, tuân thủ (giám sát gian lận, ngưỡng chargeback theo merchant) | Bộ phận liên quan đánh giá sau; PRD chỉ cung cấp dữ liệu và thông báo |
| Phí affiliate, booking, chương trình ưu đãi; cọc, hoàn cọc booking (B5, B6) | Thuộc PO AI booking |
| Quyết toán voucher, cashback (kể cả phần trong đối soát C6) | Thuộc PO khác |
| Điều hướng sang dịch vụ tài chính VDF | Chưa làm ở giai đoạn này |
| Rút tiền, nạp tiền | Thực hiện trên Viettel Money; Tendoo chỉ điều hướng |
| Đọc to số tiền khi nhận tiền | App Tendoo không tự đọc; thông báo nhận tiền trong app chỉ có push, banner và âm báo. Loa báo tiền về (thiết bị liên kết tại màn nguồn tiền VTM) là tính năng đã có; PRD này chỉ yêu cầu loa phát cả tiền Visa Accept (US1.7 B8) |
| Công cụ chăm sóc khách hàng (M3: biên nhận, đánh giá, yêu cầu hỗ trợ, hướng dẫn) | Viết ở PRD Công cụ chăm sóc khách hàng và đối soát; PRD này chỉ tham chiếu US3.1, US3.3, US3.4 làm điểm nối |
| Merchant tự tắt, tạm dừng Visa Accept; nâng hạn mức | Ngoài phạm vi phase này (vòng đời tài khoản, nâng gói SMB); US1.7 chỉ đặt quy tắc khi xóa nguồn tiền VTM |

## Phụ lục B. Câu hỏi mở cần chốt

| Mã | Câu hỏi | Cần chốt với |
|----|---------|--------------|
| Q1 | Tendoo có tài khoản nhân viên không? Nếu có, phân quyền phần sau bán như đề xuất tại 5.1.3 mục 5 có phù hợp không? | VTT |
| Q2 | "Khai phí" gồm những gì: merchant xem biểu phí, hay merchant tự cấu hình phí thu của khách (theo định hướng thu phí khách hàng)? Biểu phí cụ thể từng phương thức; số ngày báo trước khi đổi phí. | VDF (PO), VTT |
| Q3 | Đơn trả bằng thẻ Visa Accept ghi giá trị gì ở trường hình thức thanh toán gửi SInvoice (ví dụ "Thẻ" hay "TM/CK")? Hiện chế độ "Theo nguồn tiền khi thanh toán" ghi gì cho đơn QR, đơn tiền mặt? | VTT, Pháp chế VDF |
| Q4 | Thời hạn được hoàn tiền tối đa sau giao dịch Visa Accept? | Visa, VDF |
| Q5 | Thẻ: tiền Visa Accept về TK VTM near real time, thời gian tối đa cam kết là bao lâu (dùng cho trạng thái tiền về ở US1.4 và ngưỡng phát hiện lệch ở M6, PRD Công cụ chăm sóc khách hàng và đối soát)? QR: tiền về gần như ngay hay theo chu kỳ (T+0, T+1, giờ chốt kỳ)? | VDF, Visa, NAPAS |
| Q6 | Thời gian chờ tối đa của giao dịch "Đang xử lý" trước khi gợi ý tra soát? | VDF |
| Q7 | Hạn xử lý tra soát theo loại; ai xử lý (VDF hay VTT)? | VDF, VTT |
| Q8 | Tendoo đọc số dư, biến động số dư TK VTM và trừ tiền hoàn từ VTM bằng cách nào (API VTM)? | VDF, Viettel Money |
| Q9 | Hạn mức Visa Accept tính theo tháng dương lịch hay 30 ngày cuốn chiếu? Giao dịch đang xử lý có được tạm tính vào hạn mức không? Một đơn trên 8 triệu đồng có được trả một phần bằng thẻ, phần còn lại bằng QR, tiền mặt không; có cấm tách một đơn thành nhiều giao dịch thẻ không (US1.5 B1.1, B4.1)? | Visa |
| Q10 | *Chuyển sang PRD Công cụ chăm sóc khách hàng và đối soát (Q1).* | - |
| Q11 | *Chuyển sang PRD Công cụ chăm sóc khách hàng và đối soát (Q3).* | - |
| Q12 | QR thanh toán trên Tendoo là loại nào (QR nội địa hay VietQR Global)? Có hủy, hoàn tiền QR và có dữ liệu nước của khách không? *(Màn nguồn tiền VTM hiện có QR tĩnh gắn ngân hàng "Viettel Money" và số TK, dạng QR chuyển khoản; cần xác nhận QR trong luồng thu tiền C2 có cùng loại không.)* | VTT, NAPAS |
| Q13 | Quy trình chargeback: thời hạn merchant nộp chứng từ; vì tiền đã về TK VTM, số tiền tranh chấp được tạm giữ (khóa một phần số dư) hay trừ thẳng rồi trả lại nếu thắng (US5.4 B2)? Khi merchant không đủ tiền: âm ví, trừ vào tiền giao dịch về sau hay ghi nợ có hạn thanh toán (US5.4 B6)? VDF có áp dụng ký quỹ hoặc giữ lại một phần doanh thu với merchant rủi ro cao không? Ngưỡng tỷ lệ chargeback của chương trình giám sát Visa áp dụng cho VDF (4.2 #3)? Chargeback trên giao dịch đã được hoàn một phần hoặc toàn bộ: số tiền tạm giữ, trừ có được giảm theo số đã hoàn không (US5.4 B1.1)? | VDF, Visa |
| Q14 | Hệ thống event tracking của Tendoo (EVT, Adjust hay hệ thống khác)? | VTT |
| Q15 | Định hướng "thu phí khách hàng": việc thu thêm phí của chủ thẻ khi trả bằng thẻ Visa có được phép theo quy định của Visa và quy định trong nước không? Nếu không, phí khách hàng chỉ áp dụng cho phương thức nào? | Visa, Pháp chế VDF |
| Q16 | Luồng "Trả hàng" hiện có của Tendoo đã xử lý hóa đơn điện tử (điều chỉnh, thay thế) chưa? Nếu có, US2.3 nối hoàn tiền thẻ vào luồng đó thay vì làm mới. | VTT |
| Q17 | Khi giao dịch Visa Accept báo có vào TK VTM, app Viettel Money có tự gửi thông báo biến động số dư không? Nếu có: chỉ Tendoo gửi, chỉ VTM gửi, hay cả hai (merchant nhận 2 push)? Báo có VTM trả về cho Tendoo những trường nào (mã giao dịch Visa Accept, mã đơn, 4 số cuối thẻ) để Tendoo khớp với đơn? | VDF, Viettel Money |
| Q18 | Loa báo tiền về liên kết tại màn nguồn tiền VTM nhận dữ liệu từ đâu (báo có TK VTM hay chỉ QR)? Có phát được tiền Visa Accept và phân biệt thẻ với QR không? Nhà cung cấp loa và phạm vi hỗ trợ? | VTT, Viettel Money |
| Q19 | Xóa nguồn tiền VTM trên Tendoo khi Visa Accept đang hoạt động: có tắt Visa Accept không, mở lại có phải làm lại từ đầu không, các điều kiện chặn xóa ở US1.7 B9 có đủ không? Bỏ chọn đồng ý chia sẻ dữ liệu với Viettel Money có làm ngừng Visa Accept không? | VDF, VTT, Pháp chế VDF |
| Q20 | Thẻ VTM VisaPay có hiện trong app Viettel Money không (danh sách thẻ, lịch sử giao dịch, nội dung biến động số dư)? Nếu có, merchant sẽ thấy khi sang VTM rút tiền: cần VTM ẩn đi hoặc đổi cách ghi để khớp với Tendoo (US1.3). | Viettel Money, VDF |
| Q21 | Báo cáo Tendoo hiện tại: đơn hàng có lưu phương thức thanh toán (kể cả đơn nhiều phương thức) không? Phiếu thu của đơn sinh tự động hay merchant tự lập, gắn nguồn tiền theo quy tắc nào? Nguồn tiền ViettelMoney ghi theo đơn trên Tendoo hay theo báo có từ VTM? Báo cáo thu chi đã có xuất file chưa? (US4.1, US4.2, US4.4) | VTT |
