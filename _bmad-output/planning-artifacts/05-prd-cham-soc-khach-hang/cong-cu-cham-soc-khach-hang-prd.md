---
title: Công cụ chăm sóc khách hàng và đối soát (Merchant Plus) - PRD
version: 1.0
date: 08/12/2026
author: Huyhn8
status: In Progress (PRD sơ bộ, dùng để trao đổi và chốt với VTT)
---

# Công cụ chăm sóc khách hàng và đối soát (Merchant Plus) - PRD

> **Phạm vi bản này:** gồm 2 module.
> - **M3. Công cụ chăm sóc khách hàng (phía merchant, app Tendoo):** biên nhận điện tử song ngữ cho khách, xem và phản hồi đánh giá, gửi yêu cầu hỗ trợ, hướng dẫn trong app (mục 5.1).
> - **M6. Đối soát giao dịch VTT – VDF – Visa (nội bộ):** đối soát tự động hằng ngày giữa Tendoo (VTT), VDF (cổng Visa Accept, TK Viettel Money) và Visa; xử lý giao dịch lệch; đối soát phí và doanh thu chia sẻ VDF – VTT hằng tháng; tra cứu giao dịch xuyên hệ thống cho CSKH khi xử lý khiếu nại (mục 5.2). **Đối soát không liên quan đến merchant:** không có màn đối soát trên app Tendoo; merchant chỉ nhận kết quả khi lệch tác động đến tiền hoặc đơn của mình, qua các story của PRD sau bán.
>
> Back-office xử lý yêu cầu hỗ trợ và quản trị nội dung hướng dẫn sẽ viết ở bản sau.
>
> **Liên quan:** M3 và M6 tách từ PRD *Vận hành & quản lý merchant sau bán (Merchant Plus)* (gọi tắt là **PRD sau bán**). Giữ mã module **M3**, **M6** và mã story **US3.x**, **US6.x** để tham chiếu chéo giữa hai tài liệu không đổi; nội dung M6 viết lại theo phạm vi đối soát giữa VTT, VDF và Visa. Mã US1.x, US2.x, US4.x, US5.x nhắc trong tài liệu này là story của PRD sau bán.
>
> **Quy ước:** các giá trị ghi **(đề xuất)** là đề xuất của PO, cần chốt. Các điểm chưa rõ được đánh mã **[Q1], [Q2]...** và liệt kê ở Phụ lục B; câu hỏi của PRD sau bán ghi là **[Q.. PRD sau bán]**.

## 1. Phân loại

| Hạng mục | Nội dung |
|----------|----------|
| **Đối tượng tác động** | Tính năng; Dịch vụ; Công cụ nội bộ (M6: đối soát VTT – VDF – Visa, tra cứu giao dịch cho CSKH). *(Back-office xử lý yêu cầu hỗ trợ, quản trị bài hướng dẫn: bổ sung ở bản sau)* |
| **Hình thức tác động** | Xây mới; Nâng cấp bổ sung tính năng (trên app Tendoo hiện có) |

## 2. Bảng tổng hợp thay đổi

| STT | Thời gian | Phiên bản | Nguồn gốc thay đổi | Căn cứ | Nội dung cũ | Nội dung mới |
|-----|-----------|-----------|-------------------|--------|-------------|--------------|
| 1 | 08/12/2026 | 1.0 | Khởi tạo | Tách module M3, M6 từ PRD sau bán; hành trình merchant Tendoo (phần C, D) | - | Khởi tạo tài liệu |

## 3. Mục tiêu (Objective)

| STT | Hạng mục | Nội dung |
|-----|----------|----------|
| 1 | Thực trạng | - Merchant pilot (Hội An, Đà Nẵng, Phú Quốc) là hộ nhỏ, phần lớn **lần đầu nhận thẻ quốc tế**, khách chủ yếu là khách du lịch không đọc được tiếng Việt.<br>- Sau khi trả bằng thẻ, khách du lịch không có chứng từ nào bằng tiếng Anh; hóa đơn điện tử chỉ phát hành khi merchant có MST và khách yêu cầu. Khi khách hỏi "tôi đã trả chưa", merchant không có gì để đưa cho khách.<br>- Merchant gặp vấn đề (tiền chưa về, hoàn tiền, lỗi chạm thẻ) hiện chỉ có cách gọi tổng đài; không có kênh gửi yêu cầu kèm giao dịch, không theo dõi được tiến độ, không có hướng dẫn trong app cho các tình huống mới với thẻ quốc tế (giao dịch đang xử lý, chargeback, hạn mức).<br>- Đánh giá của khách hiện nằm rải rác ở các nền tảng ngoài; merchant không có nơi xem và phản hồi gắn với giao dịch thực.<br>- **Đối soát:** một giao dịch Visa Accept nằm ở 3 hệ thống: Tendoo (đơn, trạng thái thanh toán, VTT), VDF (giao dịch Visa Accept, ghi có TK VTM của merchant) và Visa (dữ liệu quyết toán). Tiền thẻ được ghi có vào TK VTM của merchant **gần như ngay**, tức là trước khi Visa quyết toán cho VDF *(cần VDF xác nhận [Q8])*. Nếu không đối soát hằng ngày, VDF có thể đã trả tiền cho giao dịch mà Visa không quyết toán; đơn trên Tendoo có thể sai trạng thái so với tiền thực nhận (thu trùng, đơn "Chưa trả" dù tiền đã về); doanh thu phí chia sẻ giữa VDF và VTT không có căn cứ đã khớp.<br>- Khi merchant gọi tổng đài hoặc gửi yêu cầu hỗ trợ về một giao dịch, CSKH hiện phải hỏi từng bên (VTT, VDF, Viettel Money) mới biết giao dịch đang ở đâu; chưa có công cụ tra cứu một giao dịch xuyên các hệ thống.<br>- **Baseline cần thu từ pilot trước go-live:** số cuộc gọi tổng đài / 1.000 giao dịch theo loại; thời gian xử lý yêu cầu của merchant; thời gian CSKH trả lời một khiếu nại về tiền. Hiện chưa có số. |
| 2 | Nghiên cứu thị trường, đối thủ | - **SoftPOS quốc tế (Square, SumUp):** gửi biên nhận điện tử qua email, SMS ngay sau thanh toán; trung tâm trợ giúp trong app; gửi yêu cầu hỗ trợ có gắn giao dịch.<br>- **Tap to Phone của ngân hàng:** không có biên nhận cho khách ngoài màn hình kết quả; hỗ trợ qua tổng đài ngân hàng.<br>- **Lợi thế của Merchant Plus:** biên nhận lấy thẳng dữ liệu đơn hàng, giao dịch trong Tendoo; yêu cầu hỗ trợ tự gắn giao dịch nên tổng đài không phải hỏi lại.<br>- **Đối soát của đơn vị chấp nhận thanh toán:** các bên xử lý thanh toán (acquirer, PSP) đối soát tự động hằng ngày giữa dữ liệu giao dịch nội bộ và file quyết toán của tổ chức thẻ, chia lệch theo loại để xử lý; merchant chỉ thấy tiền về và các khoản điều chỉnh, không tự đối soát với tổ chức thẻ.<br>- *Cần bổ sung: benchmark công cụ CSKH của các app quản lý bán hàng trong nước (KiotViet, Sapo, MoMo Business...); quy trình, công cụ đối soát VDF đang dùng cho Viettel Money (với NAPAS, ngân hàng) để tái sử dụng.* |
| 3 | Nội dung triển khai (tổng quan) | Xây module **M3. Công cụ chăm sóc khách hàng** trên app Tendoo, gồm 4 story:<br>- **US3.1** Biên nhận điện tử song ngữ Việt–Anh cho khách (QR mở web hoặc email), cả biên nhận hoàn tiền.<br>- **US3.2** Xem và phản hồi đánh giá của khách (chờ chốt phạm vi [Q1]).<br>- **US3.3** Merchant gửi yêu cầu hỗ trợ và theo dõi xử lý.<br>- **US3.4** Hướng dẫn, câu hỏi thường gặp trong app, có link từ màn lỗi, trạng thái.<br><br>Xây module **M6. Đối soát giao dịch VTT – VDF – Visa** (công cụ nội bộ cho VDF, VTT), gồm 5 story:<br>- **US6.1** Hệ thống đối soát tự động hằng ngày 3 bên.<br>- **US6.2** Nhân viên đối soát xem kết quả đối soát theo ngày.<br>- **US6.3** Nhân viên đối soát xử lý giao dịch lệch; lệch tác động merchant được chuyển thành tra soát do VDF mở (US5.3 B5, PRD sau bán).<br>- **US6.4** Đối soát phí và doanh thu chia sẻ VDF – VTT hằng tháng.<br>- **US6.5** CSKH tra cứu một giao dịch xuyên hệ thống khi xử lý khiếu nại. |
| 4 | Mục tiêu | Đo sau **3 tháng kể từ go-live pilot** **(đề xuất)**:<br>- Khách trả không tiền mặt nhận được biên nhận: ≥ 30% giao dịch thẻ có gửi biên nhận **(đề xuất)**.<br>- Merchant tự tìm được câu trả lời hoặc gửi yêu cầu trong app thay vì gọi tổng đài: ≥ 60% yêu cầu hỗ trợ của merchant đi qua app **(đề xuất)**.<br>- Góp vào chỉ tiêu chung của PRD sau bán: số yêu cầu hỗ trợ / 1.000 giao dịch giảm ≥ 30% so với baseline; tỷ lệ cửa hàng còn giao dịch sau 30 ngày ≥ 60%.<br>- Đối soát: ≥ 99,9% giao dịch khớp tự động; lệch tác động tiền merchant được VDF phát hiện trước khi merchant báo ≥ 80% **(đề xuất)**.<br>- Chỉ tiêu chi tiết tại Section 4. |
| 5 | Lợi ích triển khai | - **Merchant:** có chứng từ đưa khách ngay tại quầy; được hỗ trợ có theo dõi, không phải gọi lại nhiều lần; có hướng dẫn đúng lúc gặp tình huống lạ; giữ khách qua đánh giá.<br>- **Khách du lịch:** nhận biên nhận song ngữ, dùng để đối chiếu với sao kê thẻ hoặc khi cần hoàn tiền, khiếu nại.<br>- **VDF, VTT:** giảm tải tổng đài; yêu cầu hỗ trợ có sẵn giao dịch và phân loại nên xử lý nhanh; biên nhận là chứng từ sẵn có khi merchant phản đối chargeback (US5.4).<br>- **VDF:** kiểm soát được rủi ro đã ghi có cho merchant nhưng Visa không quyết toán; phát hiện lệch trước khi thành khiếu nại.<br>- **VTT:** trạng thái đơn trên Tendoo khớp với tiền thực nhận; có biên bản đối soát làm căn cứ nhận phần doanh thu phí chia sẻ.<br>- **Merchant:** được điều chỉnh tiền và báo chủ động khi có lệch, không phải tự phát hiện. |

## 4. Tiêu chí thành công (Success Criteria)

### 4.1. Chỉ số đánh giá hiệu quả (Metrics to measure success)

**Định nghĩa dùng chung:** theo PRD sau bán (merchant hoạt động, cohort, kỳ đo). Đánh giá đạt/không đạt tại **tháng thứ 3 sau go-live pilot** **(đề xuất)**.

| STT | Chỉ số | Cách đo | Mục tiêu | Nguồn mục tiêu |
|-----|--------|---------|----------|----------------|
| 1 | Tỷ lệ giao dịch thẻ có gửi biên nhận | Số giao dịch thẻ thành công có ≥ 1 lần gửi biên nhận (QR hoặc email) / số giao dịch thẻ thành công trong tháng | ≥ 30% | **(đề xuất)** |
| 2 | Tỷ lệ yêu cầu hỗ trợ qua app | Yêu cầu hỗ trợ tạo trong app (US3.3) / tổng yêu cầu hỗ trợ của merchant (trong app và qua tổng đài; số tổng đài lấy từ hệ thống CSKH) | ≥ 60% | **(đề xuất)** |
| 3 | Tỷ lệ bài hướng dẫn hữu ích | Lượt bấm "Có" / tổng lượt trả lời "Bài viết có giúp ích không?" (US3.4 B3) | ≥ 70% | **(đề xuất)** |
| 4 | Tỷ lệ yêu cầu hỗ trợ xử lý đúng hạn | Yêu cầu chuyển "Đã xong" trong hạn xử lý theo loại / tổng yêu cầu đến hạn trong tháng | ≥ 90% | **(đề xuất)**; hạn xử lý: [Q2] |
| 5 | Số yêu cầu hỗ trợ / 1.000 giao dịch | Theo 4.1 #6 PRD sau bán | Giảm ≥ 30% so với baseline | *Chỉ số chung với PRD sau bán; theo dõi, không dùng riêng để đánh giá PRD này* |
| 6 | Tỷ lệ giao dịch khớp tự động | Số giao dịch Visa Accept (thanh toán, hoàn tiền, chargeback) có kết quả "Khớp" ở US6.1 mà không cần xử lý tay / tổng giao dịch đã đến hạn đối soát trong tháng | ≥ 99,9% | **(đề xuất)** |
| 7 | Tỷ lệ lệch được xử lý xong đúng hạn | Số giao dịch lệch chuyển "Đã xử lý" trong hạn theo loại lệch (US6.3) / số giao dịch lệch đến hạn trong tháng | ≥ 95% | **(đề xuất)**; hạn theo loại: [Q9] |
| 8 | Tỷ lệ lệch tác động merchant được phát hiện chủ động | Số giao dịch lệch có tác động merchant do US6.1 phát hiện trước khi merchant tạo tra soát hoặc yêu cầu hỗ trợ về giao dịch đó / tổng số giao dịch lệch có tác động merchant | ≥ 80% | **(đề xuất)** |
| 9 | Thời gian CSKH trả lời khiếu nại về tiền | Trung vị thời gian từ khi tiếp nhận yêu cầu hỗ trợ loại "tiền chưa về", "hoàn tiền" (US3.3) đến khi trả lời merchant lần đầu có kết luận | Giảm ≥ 50% so với baseline | **(đề xuất)** |

### 4.2. Chỉ số vận hành (Metrics to monitor)

| STT | Chỉ số | Ngưỡng theo dõi **(đề xuất)** |
|-----|--------|-------------------------------|
| 1 | Biên nhận: tỷ lệ gửi email thành công; tỷ lệ trang biên nhận mở được | Thành công ≥ 99% |
| 2 | Thời gian phản hồi tiếp nhận yêu cầu hỗ trợ đầu tiên | ≤ 1 giờ làm việc |
| 3 | Tỷ lệ yêu cầu bị mở lại sau "Đã xong" | < 10% |
| 4 | Top 10 bài hướng dẫn bị bấm "Không"; top từ khóa tìm kiếm không có kết quả | Rà soát hằng tháng để bổ sung nội dung |
| 5 | Đánh giá mới chưa được merchant phản hồi sau 7 ngày (nếu US3.2 trong phạm vi) | Theo dõi |
| 6 | Tỷ lệ giao dịch lệch đối soát, chia theo loại lệch (US6.3) | Tổng lệch < 0,1% giao dịch; cảnh báo khi một loại tăng > 20% so với tuần trước |
| 7 | Dữ liệu Visa, VDF, VTT nhận đúng giờ cho phiên đối soát ngày; thời gian chạy phiên | Đúng giờ ≥ 99%; cảnh báo ngay khi thiếu nguồn |
| 8 | Giá trị lệch tồn đọng chưa xử lý (tổng tiền, tuổi lệch); riêng giao dịch VDF đã ghi có cho merchant mà chưa có trong dữ liệu Visa | Theo dõi hằng ngày; cảnh báo khi tồn quá hạn theo [Q9] |
| 9 | Biên bản đối soát tháng VDF – VTT được hai bên xác nhận đúng hạn | 100% |

### 4.3. Chỉ số chất lượng dịch vụ (KPI)

- [x] Đảm bảo chỉ số chất lượng dịch vụ KPI theo quy định tiêu chuẩn
- Các chỉ số bổ sung (nếu có):
  - Yêu cầu hỗ trợ: phản hồi tiếp nhận trong 1 giờ làm việc **(đề xuất)**; hạn xử lý theo loại: [Q2].
  - Đối soát: có kết quả đối soát ngày T trước 10:00 ngày T+1 **(đề xuất)**, phụ thuộc giờ nhận dữ liệu Visa [Q6]; lệch có tác động merchant được mở tra soát (US5.3 B5) trong 1 ngày làm việc từ khi phát hiện **(đề xuất)**.

## 5. Yêu cầu sản phẩm (Product Specification)

### 5.1. Khách hàng end-users

#### 5.1.1. Tổng quan

| Hạng mục | Nội dung | Note |
|----------|----------|------|
| Đối tượng sử dụng | - Merchant đã onboard Tendoo (cá nhân và hộ kinh doanh), gồm merchant đã mở Visa Accept và merchant chỉ nhận QR, tiền mặt.<br>- Khách của merchant (chủ yếu khách du lịch): nhận và xem biên nhận, đánh giá quán.<br>- Giai đoạn pilot: merchant tại Hội An, Đà Nẵng, Phú Quốc. | - Biên nhận, yêu cầu hỗ trợ, hướng dẫn dùng cho mọi merchant; bài hướng dẫn về thẻ ưu tiên hiện với merchant đã mở Visa Accept.<br>- Vai trò chủ cửa hàng và nhân viên: [Q1 PRD sau bán]. |
| Kênh sử dụng | - App Tendoo (Android, iOS).<br>- Push và hộp thư thông báo trong app Tendoo (trạng thái yêu cầu hỗ trợ, đánh giá mới).<br>- Khách nhận biên nhận qua email hoặc quét mã QR mở trang web; không cần cài app.<br>- Tổng đài CSKH merchant cho việc gấp. | Đầu mối CSKH merchant: [Q3] |
| Điều kiện | - Đã đăng nhập Tendoo; có kết nối Internet.<br>- Gửi biên nhận: giao dịch đã thành công (hoặc hoàn tiền đã thành công). | |
| Chính sách | - **Phí:** miễn phí cho merchant và khách.<br>- **Biên nhận:** không thay thế hóa đơn điện tử; không có đủ số thẻ (chỉ loại thẻ, 4 số cuối), không có thông tin thẻ VTM VisaPay (theo Chính sách PRD sau bán).<br>- **Dữ liệu khách:** email khách nhập để gửi biên nhận chỉ dùng cho mục đích gửi biên nhận của giao dịch đó, không dùng cho tiếp thị nếu khách chưa đồng ý: [Q5].<br>- **Đánh giá:** phạm vi, kiểm duyệt nội dung theo [Q1]. | |

#### 5.1.2. Yêu cầu chức năng

**Biểu đồ mô tả chức năng**

```mermaid
flowchart LR
    GD["Giao dịch / hoàn tiền thành công<br/>(PRD sau bán)"] --> R["US3.1 Biên nhận<br/>song ngữ"]
    R -->|link đánh giá| RV["US3.2 Đánh giá<br/>của khách"]
    AI["AI tư vấn<br/>(PO AI booking)"] -.-> RV
    ERR["Màn lỗi, trạng thái<br/>(PRD sau bán)"] -->|Tìm hiểu thêm| FAQ["US3.4 Hướng dẫn,<br/>câu hỏi thường gặp"]
    FAQ -->|Vẫn cần hỗ trợ| SP["US3.3 Yêu cầu hỗ trợ"]
    TX["Chi tiết giao dịch<br/>(US1.4)"] --> SP
    SP -.->|vấn đề cần quy trình<br/>với đối tác thanh toán| TS["Tra soát US5.3<br/>(PRD sau bán)"]
```

**Bảng mô tả hành trình khách hàng (User Story Map)**

| Chặng | User Story | Note |
|-------|------------|------|
| Chặng 1: Nhận thức về thương hiệu | N/a | Thuộc PRD onboard, phát triển merchant |
| Chặng 2: Tìm hiểu thông tin | N/a | Thuộc PRD onboard, phát triển merchant |
| Chặng 3: Onboard/Đăng ký dịch vụ | N/a | Thuộc PRD onboard |
| Chặng 4: Sử dụng | US3.1: Merchant gửi biên nhận điện tử cho khách | |
| Chặng 5: Liên hệ xử lý lỗi, khiếu nại | N/a | Hoàn tiền, tra soát, chargeback thuộc PRD sau bán (M5); biên nhận hoàn tiền ở US3.1 B4 |
| Chặng 6: Gắn bó/Rời bỏ | US3.2: Merchant xem và phản hồi đánh giá của khách | Chờ chốt phạm vi [Q1] |
| Chặng 7: Kết nối, yêu cầu hỗ trợ | US3.3: Merchant gửi yêu cầu hỗ trợ và theo dõi xử lý | |
| | US3.4: Merchant xem hướng dẫn, câu hỏi thường gặp trong app | |

**Bảng mô tả chi tiết Sản phẩm theo User Story Map**

##### M3. Công cụ chăm sóc khách hàng

###### US3.1 - Merchant gửi biên nhận điện tử cho khách

| User Story | Mô tả | Mockup | Note |
|------------|-------|--------|------|
| US3.1 | B1: Sau khi thu tiền thành công, màn kết quả có nút "Gửi biên nhận". Gửi lại được từ chi tiết giao dịch (US1.4 B4). | [Mockup] | Khác hóa đơn điện tử: biên nhận dùng cho mọi merchant |
| | B2: Merchant chọn: hiện mã QR cho khách quét để mở biên nhận trên web, hoặc nhập email khách (kiểm tra định dạng). | | Khách không cần cài app |
| | B3: Biên nhận song ngữ Việt–Anh: tên cửa hàng, thời gian, số tiền VND, phương thức, thẻ đã che, mã giao dịch, link đánh giá quán. | | Thêm ngôn ngữ khác: giai đoạn sau. Link đánh giá chỉ có khi US3.2 trong phạm vi [Q1] |
| | B4: Biên nhận hoàn tiền được tạo tương tự khi hoàn (US5.2 B6). | | |
| | B5: Gửi email thất bại → báo merchant, cho gửi lại hoặc chuyển sang mã QR. | | |

###### US3.2 - Merchant xem và phản hồi đánh giá của khách

| User Story | Mô tả | Mockup | Note |
|------------|-------|--------|------|
| US3.2 | **Trạng thái: chờ chốt phạm vi [Q1].** Phục vụ mục tiêu giữ merchant; nếu [Q1] chốt thuộc PO AI booking thì chuyển sang Phụ lục A. | | |
| | B1: Khách đánh giá quán từ biên nhận (US3.1) hoặc từ AI tư vấn → đánh giá hiện trong mục "Đánh giá" của merchant, có push khi có đánh giá mới. | [Mockup] | Đánh giá được AI dùng để cập nhật gợi ý: phụ thuộc PO AI booking [Q1] |
| | B2: Merchant xem điểm trung bình, danh sách đánh giá, lọc theo số sao. | | |
| | B3: Merchant trả lời đánh giá; câu trả lời hiển thị cùng đánh giá. | | Kiểm duyệt nội dung: [Q1] |

###### US3.3 - Merchant gửi yêu cầu hỗ trợ và theo dõi xử lý

| User Story | Mô tả | Mockup | Note |
|------------|-------|--------|------|
| US3.3 | B1: Merchant mở "Hỗ trợ" → chọn loại vấn đề: tiền chưa về, hoàn tiền, hóa đơn, lỗi chạm thẻ, khách báo bị trừ tiền nhưng không thấy giao dịch, khác. Có thể mở từ chi tiết giao dịch để tự gắn giao dịch đó. | [Mockup] | Khác tra soát (US5.3, PRD sau bán): tra soát là yêu cầu có quy trình với đối tác thanh toán |
| | B1.1: **Giao dịch không có trong lịch sử.** Chọn loại "Khách báo bị trừ tiền nhưng không thấy giao dịch" → merchant nhập: thời gian (ngày, khoảng giờ), số tiền, phương thức (thẻ, QR), 4 số cuối thẻ (nếu thẻ), mô tả, ảnh chứng từ của khách (nếu có). Hệ thống tìm trong lịch sử giao dịch (US1.4) theo các thông tin đó: thấy giao dịch khớp → hiện để merchant xác nhận, gắn giao dịch và chuyển sang tạo tra soát từ chi tiết giao dịch (US5.3 B2); không thấy → tạo tra soát loại "Không tìm thấy giao dịch" theo US5.3 với thông tin đã nhập, merchant nhận mã tra soát, theo dõi trong danh sách tra soát (US5.3 B3). | [Mockup tra soát không có giao dịch] | CSKH, VDF tìm giao dịch bằng US6.5 B1 (thời gian, số tiền, 4 số cuối thẻ). Khớp với PRD sau bán US5.3 B1 |
| | B2: Mô tả, đính kèm ảnh chụp màn hình → gửi; nhận mã yêu cầu. | | Đính kèm: JPG, PNG; tối đa 5 ảnh, mỗi ảnh ≤ 5 MB **(đề xuất)** |
| | B3: Theo dõi trạng thái: Đã tiếp nhận, Đang xử lý, Cần bổ sung, Đã xong; nhận push khi trạng thái đổi; trao đổi thêm trong yêu cầu. | | Hạn xử lý theo loại: [Q2]. Phía CSKH tra cứu giao dịch bằng US6.5 |
| | B4: Có nút gọi tổng đài cho việc gấp. | | Đầu mối CSKH merchant (VDF hay VTT): [Q3] |
| | B5: **Mở lại yêu cầu.** Yêu cầu "Đã xong" có nút "Chưa giải quyết được" trong 7 ngày **(đề xuất)**: merchant ghi lý do (bắt buộc), đính kèm thêm nếu cần → yêu cầu về "Đang xử lý", giữ nguyên mã và lịch sử trao đổi, tính lại hạn xử lý. Quá 7 ngày → nút đổi thành "Tạo yêu cầu mới", yêu cầu mới tự liên kết yêu cầu cũ. | [Mockup mở lại yêu cầu] | Số lượt mở lại là tử số của 4.2 #3 |

###### US3.4 - Merchant xem hướng dẫn, câu hỏi thường gặp trong app

| User Story | Mô tả | Mockup | Note |
|------------|-------|--------|------|
| US3.4 | B1: Merchant mở "Hướng dẫn" → các chủ đề: nhận thẻ, khi giao dịch đang xử lý, hoàn tiền, chargeback, hạn mức, hóa đơn, rút tiền. Có ô tìm kiếm theo từ khóa. Mở từ màn nguồn tiền VTM (US1.7 B6) thì lọc sẵn chủ đề Visa Accept. | [Mockup hướng dẫn] | Ai soạn, cập nhật nội dung: [Q4] |
| | B2: Từ màn lỗi hoặc trạng thái (VD: Đang xử lý, Đang khiếu nại), có link "Tìm hiểu thêm" tới đúng bài hướng dẫn. | | |
| | B3: Mỗi bài viết ngắn theo dạng bước, có ảnh minh họa; cuối bài hỏi "Bài viết có giúp ích không?" (Có/Không). | | Dùng để cải thiện nội dung |
| | B4: Cuối bài có "Vẫn cần hỗ trợ" → mở US3.3, tự gắn chủ đề bài đang xem. | | |

#### 5.1.3. Yêu cầu phi chức năng

| STT | Nhóm | Yêu cầu |
|-----|------|---------|
| 1 | Hiệu năng | Mã QR biên nhận hiện ≤ 2 giây; trang biên nhận web tải ≤ 3 giây trên 4G; email biên nhận gửi ≤ 1 phút **(đề xuất)**. |
| 2 | Bảo mật | Biên nhận không chứa đủ số thẻ, không có thông tin thẻ VTM VisaPay. Link biên nhận khó đoán (không dùng mã tăng dần), chỉ xem, không lộ thông tin giao dịch khác của merchant. |
| 3 | Dữ liệu cá nhân | Email khách lưu tối thiểu, chỉ dùng để gửi biên nhận; tuân thủ quy định bảo vệ dữ liệu cá nhân [Q5]. |
| 4 | Lưu trữ | Trang biên nhận mở được tối thiểu 24 tháng **(đề xuất)**; lịch sử yêu cầu hỗ trợ lưu 24 tháng. |
| 5 | Ngôn ngữ | Giao diện merchant bằng tiếng Việt. Biên nhận cho khách song ngữ Việt–Anh. |
| 6 | Ngoại tuyến | Mất mạng: vẫn xem được bài hướng dẫn đã tải; gửi biên nhận, gửi yêu cầu hỗ trợ bị khóa đến khi có mạng. |
| 7 | Dễ dùng | Đối tượng là hộ nhỏ, nhiều người lớn tuổi: hỗ trợ cỡ chữ lớn; gửi biên nhận tối đa 2 thao tác từ màn kết quả **(đề xuất)**. |

### 5.2. Người dùng nội bộ (VDF, VTT)

#### 5.2.1. Tổng quan

| Hạng mục | Nội dung | Note |
|----------|----------|------|
| Đối tượng sử dụng | - **Nhân viên đối soát VDF:** theo dõi kết quả đối soát, xử lý lệch, lập biên bản tháng.<br>- **Người phê duyệt VDF:** duyệt điều chỉnh tiền của merchant (ghi có bổ sung, thu hồi).<br>- **CSKH, vận hành VDF:** tra cứu giao dịch khi xử lý yêu cầu hỗ trợ (US3.3), tra soát (US5.3), chargeback (US5.4).<br>- **Đầu mối đối soát VTT:** xem kết quả đối soát VTT – VDF, xác nhận lệch phía Tendoo, ký biên bản tháng. | Ai là đầu mối CSKH merchant: [Q3]. Phạm vi dữ liệu VTT được xem: [Q13] |
| Kênh sử dụng | Công cụ web nội bộ (back-office VDF); VTT truy cập phần được phân quyền hoặc nhận file kết quả. | Dùng chung back-office với xử lý yêu cầu hỗ trợ (bản sau) **(đề xuất)** |
| Điều kiện | Tài khoản nội bộ được cấp quyền theo vai trò; đăng nhập có xác thực 2 lớp. | |
| Chính sách | - **Merchant không tham gia đối soát.** Không có màn, file hay thông báo "đối soát" trên app Tendoo. Merchant chỉ nhận kết quả khi lệch tác động đến tiền hoặc đơn của mình: điều chỉnh số dư (US1.3), trạng thái đơn, tra soát do VDF mở (US5.3 B5), theo PRD sau bán.<br>- **Phạm vi giao dịch:** giao dịch Visa Accept (chạm thẻ, link thanh toán), hoàn tiền thẻ, chargeback và các khoản phí liên quan. QR và tiền mặt không thuộc phạm vi đối soát này [Q11]. Voucher, cashback thuộc PO khác.<br>- **Ngày đối soát:** ngày giao dịch theo GMT+7 (00:00–23:59). Dữ liệu Visa theo ngày xử lý của Visa được quy đổi sang ngày GMT+7 trước khi khớp [Q6].<br>- **Khóa khớp:** mã giao dịch Visa Accept do VDF sinh, được lưu trên đơn Tendoo và gửi kèm sang Visa; phụ khóa khi thiếu mã: số tiền, thời gian, 4 số cuối thẻ, mã ủy quyền [Q7].<br>- **Điều chỉnh tiền của merchant** (ghi có bổ sung, thu hồi) bắt buộc qua hai bước: nhân viên đối soát đề xuất, người phê duyệt duyệt. Không ai tự duyệt đề xuất của chính mình.<br>- **Thẻ VTM VisaPay** là một trường dữ liệu nội bộ, được hiện trong công cụ này để đối soát; không đưa vào bất kỳ nội dung nào gửi cho merchant. | |

#### 5.2.2. Yêu cầu chức năng

**Biểu đồ mô tả chức năng**

```mermaid
flowchart LR
    T["Tendoo (VTT)<br/>đơn, trạng thái thanh toán"] --> R["US6.1 Đối soát tự động<br/>hằng ngày, 3 bên"]
    V["VDF<br/>giao dịch Visa Accept,<br/>ghi có TK VTM"] --> R
    VS["Visa<br/>dữ liệu quyết toán"] --> R
    R --> D["US6.2 Kết quả<br/>đối soát theo ngày"]
    D --> X["US6.3 Xử lý lệch"]
    X -->|"lệch tác động merchant"| M["Tra soát do VDF mở<br/>US5.3 B5, điều chỉnh US1.3<br/>(PRD sau bán)"]
    X -->|"lệch với Visa"| VQ["Tra soát với Visa"]
    X -->|"lệch trạng thái đơn"| T
    D --> MO["US6.4 Đối soát tháng<br/>phí, doanh thu chia sẻ VDF – VTT"]
    SP["Yêu cầu hỗ trợ US3.3,<br/>tra soát US5.3"] --> L["US6.5 CSKH tra cứu<br/>giao dịch xuyên hệ thống"]
    R --> L
```

**Danh sách User Story**

| Nhóm | User Story | Người dùng |
|------|------------|------------|
| Đối soát ngày | US6.1: Hệ thống đối soát tự động hằng ngày VTT – VDF – Visa | Hệ thống |
| | US6.2: Nhân viên đối soát xem kết quả đối soát theo ngày | Đối soát VDF, đầu mối VTT |
| | US6.3: Nhân viên đối soát xử lý giao dịch lệch | Đối soát VDF, người phê duyệt, đầu mối VTT |
| Đối soát tháng | US6.4: Đối soát phí và doanh thu chia sẻ VDF – VTT hằng tháng | Đối soát VDF, đầu mối VTT |
| Hỗ trợ khiếu nại | US6.5: CSKH tra cứu giao dịch xuyên hệ thống | CSKH, vận hành VDF |

**Bảng mô tả chi tiết Sản phẩm**

##### M6. Đối soát giao dịch VTT – VDF – Visa

> **Hai cặp đối soát, khớp trên từng giao dịch:**
> - **VTT – VDF:** đơn và trạng thái thanh toán trên Tendoo so với giao dịch Visa Accept và khoản ghi có TK VTM tại VDF.
> - **VDF – Visa:** giao dịch Visa Accept, hoàn tiền, chargeback tại VDF so với dữ liệu quyết toán của Visa (số tiền, phí, ngày quyết toán).
>
> Một giao dịch chỉ là **Khớp** khi cả hai cặp đều khớp. Trong VDF còn kiểm tra giao dịch thành công đã được ghi có đúng số tiền vào TK VTM của merchant.

###### US6.1 - Hệ thống đối soát tự động hằng ngày VTT – VDF – Visa

| User Story | Mô tả | Mockup | Note |
|------------|-------|--------|------|
| US6.1 | B1: Hằng ngày, hệ thống nhận dữ liệu ngày T từ 3 nguồn: Tendoo (đơn có thanh toán Visa Accept, trạng thái, số tiền, mã giao dịch), VDF (giao dịch Visa Accept, hoàn tiền, chargeback, phí, khoản ghi có TK VTM) và Visa (dữ liệu quyết toán). Thiếu nguồn nào thì cảnh báo nhân viên đối soát, phiên ngày đó ở trạng thái "Thiếu dữ liệu" và tự chạy lại khi nhận đủ. | N/a | Cách nhận dữ liệu Visa (qua đâu, định dạng, giờ có): [Q6]. VTT cung cấp dữ liệu qua API hay file: [Q7] |
| | B2: Khớp từng giao dịch theo khóa (5.2.1 Chính sách), so: tồn tại ở mỗi bên, trạng thái, số tiền, phí, số tiền ghi có TK VTM. Kết quả mỗi giao dịch: **Khớp**, **Lệch** (kèm loại lệch, US6.3) hoặc **Chờ** (bên kia chưa có dữ liệu, còn trong thời gian chờ). | | |
| | B3: Giao dịch "Chờ" được khớp lại ở các phiên sau. Quá thời gian chờ mà vẫn thiếu thì chuyển "Lệch". | | Thời gian chờ dữ liệu Visa (VD: ngày quyết toán muộn): [Q6] |
| | B4: Hoàn tiền và chargeback được khớp với giao dịch gốc, để một giao dịch có đủ vòng đời: thanh toán → hoàn một phần, hoàn toàn bộ → chargeback, kết quả chargeback. | | |
| | B5: Chạy xong → gửi tóm tắt cho nhân viên đối soát và đầu mối VTT (email hoặc thông báo nội bộ): số giao dịch, số tiền mỗi bên, số khớp, lệch, chờ. | | |
| | B6: Chạy lại được cho một ngày bất kỳ mà không tạo trùng kết quả; mỗi lần chạy lưu phiên bản, xem được lịch sử. | | |

###### US6.2 - Nhân viên đối soát xem kết quả đối soát theo ngày

| User Story | Mô tả | Mockup | Note |
|------------|-------|--------|------|
| US6.2 | B1: Màn "Đối soát" → danh sách theo ngày: tổng số giao dịch và số tiền theo từng bên (Tendoo, VDF, Visa), số khớp, lệch, chờ; trạng thái phiên: Đủ dữ liệu, Thiếu dữ liệu, Đã xử lý hết lệch. | [Mockup đối soát ngày] | |
| | B2: Bấm một ngày → danh sách giao dịch, lọc theo kết quả, loại lệch, loại giao dịch (thanh toán, hoàn, chargeback), merchant, khoảng số tiền. | | |
| | B3: Bấm một giao dịch → so sánh song song dữ liệu ở Tendoo, VDF, TK VTM, Visa; trường lệch được đánh dấu. | [Mockup so sánh 3 bên] | Cùng màn chi tiết với US6.5 |
| | B4: Xuất file kết quả theo ngày hoặc khoảng ngày. Đầu mối VTT chỉ xem và xuất phần đối soát VTT – VDF. | | Phạm vi dữ liệu VTT: [Q13] |

###### US6.3 - Nhân viên đối soát xử lý giao dịch lệch

| User Story | Mô tả | Mockup | Note |
|------------|-------|--------|------|
| US6.3 | B1: Mỗi giao dịch lệch tự tạo một **hồ sơ lệch**: loại lệch, số tiền lệch, hạn xử lý theo loại, có tác động merchant hay không (theo bảng loại lệch bên dưới). Hồ sơ được giao cho nhân viên đối soát; giao lại được. | [Mockup hồ sơ lệch] | Hạn theo loại: [Q9] |
| | B2: Nhân viên ghi chú, đính kèm chứng từ, chọn hướng xử lý: đồng bộ trạng thái đơn sang Tendoo; đề xuất ghi có bổ sung hoặc thu hồi tiền TK VTM; mở tra soát với Visa; chuyển đầu mối VTT kiểm tra; đóng do đã khớp ở phiên sau. | | |
| | B3: Đề xuất điều chỉnh tiền của merchant → người phê duyệt duyệt hoặc từ chối (kèm lý do). Duyệt xong mới thực hiện trên TK VTM. Thu hồi mà số dư không đủ → ghi khoản phải thu theo cơ chế của chargeback (US5.4 B6, PRD sau bán). | | Cơ chế khoản phải thu: [Q13 PRD sau bán] |
| | B4: Lệch có **tác động merchant** → hệ thống mở tra soát do VDF mở (US5.3 B5, PRD sau bán), gắn mã hồ sơ lệch; merchant nhận push và theo dõi trong app. Đóng hồ sơ lệch thì cập nhật kết quả cho tra soát đó. Lệch không tác động merchant thì không báo merchant. | | |
| | B5: Merchant đã tự tạo tra soát hoặc yêu cầu hỗ trợ cho cùng giao dịch → hồ sơ lệch liên kết với yêu cầu đó, không mở tra soát thứ hai. | | |
| | B6: Hồ sơ quá hạn → cảnh báo người được giao và trưởng nhóm. Mọi thao tác được ghi log: ai, lúc nào, thay đổi gì. | | |

**Bảng loại lệch và hướng xử lý (đề xuất):**

| Mã | Loại lệch | Tác động merchant | Hướng xử lý chính |
|----|-----------|-------------------|-------------------|
| L1 | Tendoo ghi "Đã trả", VDF không có giao dịch hoặc giao dịch thất bại | Có: đơn sai trạng thái, merchant tưởng đã thu tiền | Đồng bộ trạng thái đơn sang Tendoo; báo merchant đơn chưa được trả |
| L2 | VDF thành công, Tendoo không có, "Đang xử lý" hoặc "Thất bại" | Có: tiền đã về nhưng đơn chưa trả, có thể thu trùng | Đồng bộ kết quả sang Tendoo (kích hoạt US1.2 B3a hoặc B3c, PRD sau bán) |
| L3 | VDF thành công nhưng chưa ghi có TK VTM quá thời gian tối đa | Có: tiền chưa về | Ghi có bổ sung (qua phê duyệt) |
| L4 | Số tiền ghi có TK VTM khác số tiền giao dịch trừ phí | Có | Ghi có bổ sung hoặc thu hồi phần chênh (qua phê duyệt) |
| L5 | VDF thành công, đã ghi có cho merchant, không có trong dữ liệu Visa sau thời gian chờ | Chưa: VDF đã ứng tiền | Tra soát với Visa; thu hồi từ merchant hay VDF chịu: [Q8] |
| L6 | Có trong dữ liệu Visa (khách đã bị trừ), VDF không có hoặc thất bại | Có: merchant chưa nhận tiền | Ghi nhận giao dịch, ghi có cho merchant, hoặc hoàn cho khách theo quy định Visa |
| L7 | Số tiền hoặc phí giữa VDF và Visa khác nhau | Không (trừ khi làm đổi số tiền ghi có) | Kiểm tra biểu phí, tỷ giá quyết toán [Q12]; tra soát với Visa |
| L8 | Hoàn tiền: VDF đã trừ TK VTM nhưng Visa chưa có lệnh hoàn, hoặc ngược lại | Có nếu khách chưa nhận được tiền hoặc merchant bị trừ sai | Gửi lại lệnh hoặc trả lại số đã trừ (US5.2 B5b, PRD sau bán) |
| L9 | Chargeback có trong dữ liệu Visa nhưng VDF chưa ghi nhận | Có: merchant chưa được báo, có thể lỡ hạn nộp chứng từ | Ưu tiên cao nhất: ghi nhận ngay để kích hoạt US5.4 |

###### US6.4 - Đối soát phí và doanh thu chia sẻ VDF – VTT hằng tháng

| User Story | Mô tả | Mockup | Note |
|------------|-------|--------|------|
| US6.4 | B1: Đầu tháng, hệ thống tổng hợp tháng trước từ kết quả đối soát ngày: số giao dịch, giá trị thanh toán, hoàn tiền, chargeback, phí thu được (phí merchant, phí khách nếu có), phí trả Visa, doanh thu phí chia sẻ cho VTT theo tỷ lệ đã duyệt. Chỉ tính giao dịch "Khớp" hoặc lệch đã xử lý; lệch còn mở được liệt kê riêng và chuyển sang tháng sau. | [Mockup đối soát tháng] | Công thức chia sẻ, ngày chốt: [Q10] |
| | B2: Lập biên bản đối soát (file xuất) kèm danh sách giao dịch chi tiết; gửi đầu mối VTT. | | |
| | B3: VTT xác nhận hoặc phản hồi chênh lệch kèm danh sách giao dịch; VDF xử lý như US6.3 rồi lập lại biên bản. Biên bản đã xác nhận được khóa, lưu lại mọi phiên bản. | | Hình thức xác nhận (ký số, email): [Q10] |
| | B4: Biên bản đã xác nhận là căn cứ thanh toán chia sẻ doanh thu; việc hạch toán, thanh toán do kế toán hai bên thực hiện ngoài công cụ. | | |

###### US6.5 - CSKH tra cứu giao dịch xuyên hệ thống

| User Story | Mô tả | Mockup | Note |
|------------|-------|--------|------|
| US6.5 | B1: CSKH tìm giao dịch theo: mã giao dịch, mã đơn, mã yêu cầu hỗ trợ hoặc tra soát, số điện thoại hoặc mã merchant, hoặc kết hợp thời gian, số tiền, 4 số cuối thẻ (khi khách báo bị trừ tiền mà merchant không thấy giao dịch). | [Mockup tra cứu] | |
| | B2: Kết quả hiện trên một màn: trạng thái đơn trên Tendoo; trạng thái giao dịch tại VDF; thời điểm và số tiền ghi có TK VTM; trạng thái tại Visa (nếu đã có dữ liệu); kết quả đối soát và hồ sơ lệch (nếu có); lịch sử hoàn tiền, chargeback; các yêu cầu hỗ trợ, tra soát liên quan. | | Dữ liệu Visa có từ ngày T+1 trở đi; trước đó hiện "Chưa có dữ liệu Visa" |
| | B3: Gợi ý câu trả lời cho merchant theo tình trạng (VD: "Tiền đã vào TK Viettel Money lúc 14:32"), lời thường, không lộ thông tin thẻ VTM VisaPay. | | |
| | B4: Thấy lệch mà chưa có hồ sơ (giao dịch hôm nay, chưa đến phiên đối soát) → CSKH chuyển cho nhân viên đối soát kiểm tra ngay, gắn với yêu cầu của merchant. | | |
| | B5: CSKH chỉ xem; không điều chỉnh tiền, không đổi trạng thái đơn. Mỗi lượt tra cứu được ghi log. | | |

#### 5.2.3. Yêu cầu phi chức năng

| STT | Nhóm | Yêu cầu |
|-----|------|---------|
| 1 | Hiệu năng | Phiên đối soát ngày xong ≤ 1 giờ từ khi nhận đủ dữ liệu, với khối lượng pilot và gấp 10 lần pilot **(đề xuất)**. Tra cứu US6.5 trả kết quả ≤ 3 giây. |
| 2 | Toàn vẹn dữ liệu | Dữ liệu gốc nhận từ Tendoo, VDF, Visa được lưu nguyên bản, không sửa; kết quả đối soát chạy lại không tạo trùng. Điều chỉnh tiền chống trùng: một hồ sơ lệch chỉ sinh một lệnh điều chỉnh đã duyệt. |
| 3 | Bảo mật | Phân quyền theo vai trò (đối soát, phê duyệt, CSKH, đầu mối VTT); xác thực 2 lớp; không hiển thị đủ số thẻ của khách (chỉ loại thẻ, 4 số cuối) theo PCI DSS. Ghi log mọi lượt xem, xuất file, thao tác. |
| 4 | Phân quyền dữ liệu | VTT chỉ xem phần đối soát VTT – VDF và biên bản tháng; không xem số dư, biến động TK VTM của merchant ngoài giao dịch Visa Accept [Q13]. |
| 5 | Lưu trữ | Dữ liệu đối soát, hồ sơ lệch, biên bản lưu theo quy định lưu trữ chứng từ kế toán và quy định của Visa [Q12]. |
| 6 | Thời gian | Ngày đối soát theo GMT+7; hiển thị thời gian đến giây. |

## 6. Yêu cầu đặt event tracking

- [ ] Đặt event tracking trên hệ thống EVT
- [ ] Đặt event tracking trên hệ thống Adjust
- [ ] Không đặt event tracking

> Chưa chọn: theo [Q14 PRD sau bán]. Event đề xuất tối thiểu:

| Module | Event đề xuất |
|--------|---------------|
| M3 | `receipt_send` (qr/email), `receipt_view` (web), `review_view`, `review_reply`, `support_ticket_create`, `support_ticket_missing_txn_dispute` (tìm thấy/không thấy giao dịch), `support_ticket_reopen`, `support_ticket_status_view`, `faq_article_view`, `faq_search` (có/không kết quả), `faq_article_feedback` (yes/no) |

| M6 | Công cụ nội bộ, đo bằng log hệ thống thay cho event app: `recon_run_complete` (đủ/thiếu dữ liệu), `recon_mismatch_case_open` (theo loại lệch, có/không tác động merchant), `recon_mismatch_case_resolve`, `recon_adjustment_approve` (ghi có/thu hồi), `recon_vdf_dispute_open` (US5.3 B5), `recon_monthly_statement_confirm`, `txn_lookup` (theo cách tìm) |

> Số yêu cầu hỗ trợ qua tổng đài (mẫu số 4.1 #2) lấy từ hệ thống CSKH của VDF/VTT, không lấy từ event trong app. Chỉ số 4.1 #8 so thời điểm mở hồ sơ lệch (US6.3) với thời điểm merchant tạo tra soát, yêu cầu hỗ trợ cho cùng giao dịch.

---

## Phụ lục A. Ngoài phạm vi và phụ thuộc

| Hạng mục | Xử lý trong PRD này |
|----------|---------------------|
| Back-office xử lý yêu cầu hỗ trợ, quản trị bài hướng dẫn | Viết ở bản sau |
| Hóa đơn điện tử | Dùng luồng có sẵn của Tendoo; quy tắc cho giao dịch thẻ thuộc PRD sau bán (M2) |
| Tra soát, hoàn tiền, chargeback | Thuộc PRD sau bán (M5); PRD này chỉ cung cấp biên nhận, điểm vào từ mục Hỗ trợ, và nguồn mở tra soát do VDF mở (US6.3 B4) |
| Màn đối soát cho merchant | Không làm: đối soát là nghiệp vụ giữa VTT, VDF và Visa. Merchant nhận kết quả qua US1.3, US1.4, US5.3 B5 của PRD sau bán |
| Đối soát QR, tiền mặt | Ngoài phạm vi M6 [Q11] |
| Quyết toán voucher, cashback | Thuộc PO khác |
| Hạch toán, thanh toán chia sẻ doanh thu VDF – VTT | Kế toán hai bên thực hiện ngoài công cụ; M6 chỉ cung cấp biên bản đối soát (US6.4) |
| Đánh giá dùng cho AI tư vấn, booking | Thuộc PO AI booking [Q1] |
| Chăm sóc khách hàng của merchant ngoài giao dịch (tiếp thị, chương trình thành viên, gửi tin cho khách) | Ngoài phạm vi phase này |

## Phụ lục B. Câu hỏi mở cần chốt

| Mã | Câu hỏi | Cần chốt với |
|----|---------|--------------|
| Q1 | Đánh giá của khách thuộc phạm vi PO nào (PRD này hay AI booking)? Có kiểm duyệt nội dung không? | PO AI booking |
| Q2 | Hạn xử lý yêu cầu hỗ trợ theo loại? | VDF, VTT |
| Q3 | Đầu mối chăm sóc merchant (tổng đài, xử lý yêu cầu hỗ trợ) là VDF hay VTT? | VDF, VTT |
| Q4 | Ai soạn và cập nhật nội dung hướng dẫn (VDF cho phần Visa Accept, VTM; VTT cho phần Tendoo)? Có công cụ quản trị nội dung sẵn không? | VDF, VTT |
| Q5 | Lưu email khách để gửi biên nhận: thời hạn lưu, có cần khách đồng ý không, có được dùng cho tiếp thị không? | Pháp chế VDF, VTT |
| Q6 | Dữ liệu quyết toán của Visa: VDF nhận trực tiếp từ Visa hay qua ngân hàng thanh toán? Định dạng, tần suất, giờ có file? Ngày xử lý của Visa quy đổi sang ngày GMT+7 thế nào? Giao dịch có thể xuất hiện muộn tối đa bao nhiêu ngày (thời gian chờ ở US6.1 B3)? | VDF, Visa |
| Q7 | Khóa khớp chung giữa Tendoo, VDF, Visa: Tendoo có lưu mã giao dịch Visa Accept trên đơn không? VTT cung cấp dữ liệu đơn cho đối soát qua API hay file, lúc nào? | VTT, VDF |
| Q8 | VDF có ghi có TK VTM cho merchant trước khi Visa quyết toán không? Giao dịch đã ghi có mà Visa không quyết toán (L5): thu hồi từ merchant hay VDF chịu, sau bao lâu? | VDF, Visa |
| Q9 | Hạn xử lý theo từng loại lệch L1–L9; cấp phê duyệt điều chỉnh tiền (có ngưỡng số tiền cần cấp cao hơn không)? | VDF |
| Q10 | Đối soát tháng VDF – VTT: công thức tính doanh thu phí chia sẻ, ngày chốt, hạn xác nhận, hình thức xác nhận biên bản (ký số, email)? | VDF, VTT |
| Q11 | Đối soát giao dịch QR (VDF – NAPAS) có dùng quy trình hiện có của Viettel Money không? Có cần đưa QR vào đối soát VTT – VDF (trạng thái đơn Tendoo) không? | VDF, VTT |
| Q12 | Visa quyết toán cho VDF bằng VND hay ngoại tệ? Nếu ngoại tệ, chênh lệch tỷ giá xử lý ra sao? Thời hạn lưu trữ dữ liệu đối soát theo quy định Visa? | VDF, Visa |
| Q13 | Đầu mối VTT được xem đến mức nào (chỉ giao dịch Visa Accept của merchant Tendoo, hay cả ghi có TK VTM)? Có cần thỏa thuận chia sẻ dữ liệu giữa VDF và VTT không? | VDF, VTT, Pháp chế VDF |
