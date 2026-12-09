# PRD Validation Report: Vận hành & quản lý merchant sau bán (Merchant Plus)

**Ngày validate:** 07/12/2026
**File PRD:** `_bmad-output/planning-artifacts/04-prd-sau-ban/van-hanh-quan-ly-merchant-sau-ban-prd.md` (v1.0, In Progress)
**Phạm vi validate:** Tất cả sections (1 → 6, gồm 5.1.3 và Phụ lục)

---

## Tóm tắt kết quả

| Section | Completeness | Quality | Consistency | Status |
|---------|--------------|---------|-------------|--------|
| 1. Phân loại | ✅ Pass | N/A | ⚠️ Lệch nhẹ với phạm vi | ✅ PASS |
| 2. Bảng thay đổi | ✅ Pass | N/A | N/A | ✅ PASS |
| 3. Mục tiêu | ✅ Pass | ⚠️ Thiếu baseline, mốc thời gian | ✅ Pass | ⚠️ NEEDS REVIEW |
| 4. Tiêu chí thành công | ✅ Pass | ⚠️ Thiếu kỳ đo, 1 metric định nghĩa sai | ⚠️ 1 mục tiêu chưa có target | ⚠️ NEEDS REVIEW |
| 5.1.1 Tổng quan | ✅ Pass | ⚠️ Chính sách phụ thuộc nhiều [Q] | ✅ Pass | ⚠️ NEEDS REVIEW |
| 5.1.2 + 5.1.3 User Stories & NFR | ✅ Pass (26/26 story có chi tiết) | ⚠️ Thiếu nhánh lỗi ở các luồng tiền | ⚠️ Trùng push, scope US3.2 | ⚠️ NEEDS REVIEW |
| 6. Event Tracking | ⚠️ Chưa tick checkbox | ✅ Có event đề xuất | ⚠️ Thiếu event cho vài metric/story | ⚠️ WARNING |

**Đánh giá chung:** PRD có cấu trúc tốt, đủ để **trao đổi và chốt với VTT** (đúng với trạng thái "PRD sơ bộ"). Chưa đủ để bàn giao dev, vì 6/14 câu hỏi mở chặn trực tiếp M5, M6 (Q2, Q4, Q5, Q8, Q12, Q13).

---

## Chi tiết findings

### Section 1 – Phân loại

**Completeness:** ✅ Đủ cả 2 trường.

**Consistency:** ⚠️ "Công cụ nội bộ (back-office VDF)" được chọn làm đối tượng tác động, nhưng phần back-office lại nằm ngoài bản này (Phụ lục A). Đề xuất: giữ nhưng ghi "(bản sau)" ở cả Section 1 và Section 5, hoặc bỏ ra ở v1.0 và thêm lại khi viết back-office.

---

### Section 2 – Bảng tổng hợp thay đổi

**Completeness:** ✅ 1 dòng, đúng định dạng ngày dd/mm/yyyy và phiên bản x.x, có nguồn gốc và căn cứ.

---

### Section 3 – Mục tiêu

**Completeness:** ✅ Cả 5 hàng đều có nội dung.

**Quality:** ⚠️ NEEDS REVIEW
- ✅ Row 1 (Thực trạng): có số liệu (78% / 132 merchant, hạn mức Visa Accept, 308 nghìn hộ dùng HĐĐT).
- ⚠️ Row 1: chưa có **baseline cho chính các chỉ số sẽ đo** ở Section 4 (tỷ lệ còn giao dịch sau 30 ngày của pilot hiện tại, số cuộc gọi tổng đài/1.000 giao dịch, tỷ lệ hoàn tiền qua tổng đài). Không có baseline thì không chứng minh được phần sau bán đã cải thiện gì.
- ⚠️ Row 1: số "308 nghìn hộ" và mốc "01/01/2026 bỏ thuế khoán" chưa ghi nguồn. Row 2: mức phí "2,5–3,9%" của Tap to Phone ngân hàng chưa ghi nguồn.
- ⚠️ Row 2: PRD tự ghi thiếu benchmark trong nước (KiotViet, Sapo, MoMo Business…). Đây là phần lãnh đạo VTT dễ hỏi nhất vì Tendoo cạnh tranh trực tiếp với các app này.
- ⚠️ Row 4 (Mục tiêu): chưa có **mốc thời gian** (hết pilot? 3 tháng sau go-live? cuối 2027?). Mục tiêu "giữ merchant giao dịch đều" chỉ trỏ sang Section 4, nên ghi thẳng con số ≥ 60% vào đây.
- ✅ Row 5 (Lợi ích): tách rõ Merchant / Khách du lịch / VDF-VTT. Có thể bổ sung 1 con số định lượng (VD: giảm X% cuộc gọi tổng đài).

**Consistency:** ✅ Row 3 liệt kê đúng 6 module M1–M6, khớp 100% với Section 5.1.2.

---

### Section 4 – Tiêu chí thành công

**Completeness:** ✅ 4.1 có 6 metrics, 4.2 có 7 metrics, 4.3 đã tick và có KPI bổ sung.

**Quality:** ⚠️ NEEDS REVIEW
- ⚠️ **Thiếu kỳ đo:** chỉ metric #5 có "sau 3 tháng". Metric #1, #2, #3, #4, #6 cần ghi đo khi nào (theo cohort tháng? cuối pilot?).
- ⚠️ **#1 Tỷ lệ còn giao dịch sau 30 ngày:** cụm "trong kỳ" chưa định nghĩa. Đề xuất: "cohort = cửa hàng có giao dịch đầu tiên trong tháng M; đo tại cuối tháng M+2".
- ⚠️ **#2 100 giao dịch/merchant/tháng:** đây là KPI kết quả của cả dự án; phần sau bán chỉ góp một phần. Nên ghi rõ là chỉ số theo dõi chung, không phải chỉ số riêng của PRD này, để tránh bị đánh giá sai.
- ⚠️ **#3:** chưa định nghĩa "merchant hoạt động" (≥ 1 giao dịch trong 30 ngày?). Định nghĩa này dùng chung cho #2, #3 nên viết một lần ở đầu 4.1.
- ❌ **#6 Cảnh báo hạn mức:** công thức dùng "merchant chạm 100% hạn mức", nhưng US1.5 B4 chặn trước mọi đơn vượt hạn mức còn lại, nên rất ít merchant chạm đúng 100%. Đề xuất đổi mẫu số thành "merchant có ≥ 1 lần bị chặn chạm thẻ/link do hạn mức" (khớp event `limit_block_at_checkout`).
- ⚠️ **4.2 #3 Chargeback:** "dưới ngưỡng cảnh báo của Visa" chưa phải con số. Đề xuất ghi ngưỡng cụ thể theo chương trình giám sát Visa áp dụng cho VDF và ngưỡng nội bộ (VD: x% / tháng).
- ⚠️ **4.2 #2** phụ thuộc [Q7], cần chốt trước khi đưa vào SLA.

**Consistency:** ⚠️
- Mục tiêu "Merchant tự xử lý việc sau bán, **không phải gọi tổng đài**" (Section 3 Row 4) chỉ có metric theo dõi xu hướng (4.2 #1), **không có target**. Đề xuất chuyển vào 4.1 với target, VD: "Yêu cầu hỗ trợ / 1.000 giao dịch giảm ≥ X% sau 3 tháng so với baseline".
- ✅ Các mục tiêu còn lại đều có metric tương ứng: hoàn tiền tự phục vụ ↔ #4, cảnh báo hạn mức ↔ #6, retention ↔ #1, HĐĐT ↔ #5.
- ✅ Logic 4.2 → 4.1 hợp lý: push đúng hạn, đối soát chính xác, tra soát đúng hạn → giảm hỗ trợ → giữ merchant.

---

### Section 5.1.1 – Tổng quan

**Completeness:** ✅ Đủ 4 hàng: Đối tượng, Kênh, Điều kiện, Chính sách.

**Quality:** ⚠️ NEEDS REVIEW
- ✅ Đối tượng tách rõ cá nhân / HKD, merchant có / không Visa Accept; note rõ tính năng nào chỉ hiện với nhóm nào.
- ⚠️ Chính sách: có Phí, Hạn mức, Hoàn tiền, Quyết toán, Chargeback, Hóa đơn, nhưng 4 trong 6 mục còn chờ [Q2], [Q4], [Q5], [Q13]. "MDR Visa Accept gần như bằng 0" cần con số hoặc ghi "[Q2]".
- ⚠️ Chưa có mục **Quyền lợi** của merchant (VD: miễn phí dùng tính năng sau bán, thời gian lưu trữ 24 tháng, cam kết thời gian tiền về). Nên gom thành 1 dòng để làm thông điệp bán hàng.
- ⚠️ "Thu phí khách hàng" (surcharge trên giao dịch thẻ): cần xác nhận quy định của Visa và quy định trong nước về việc thu thêm phí của chủ thẻ trước khi thiết kế US2.1 B2. Nên bổ sung vào [Q2] hoặc thêm câu hỏi riêng.

**Consistency:** ✅ Điều kiện "Hoàn tiền thẻ cần số dư VTM đủ" khớp US5.2 B3; kênh iOS/Android khớp các story.

---

### Section 5.1.2 – User Stories

**Completeness:** ✅ Story Map có 7 chặng, 26 story; cả 26 đều có bảng chi tiết B1, B2… Không có story mồ côi.

**Quality:** ⚠️ NEEDS REVIEW

*Mockup:* 9 story chưa có tham chiếu mockup nào (US2.4, US3.4, US4.2, US4.4, US5.1, US6.2, US6.3, US6.4; US1.1 chỉ có ở B2). Các story còn lại dùng placeholder `[Mockup …]`. Cần gắn link Figma khi có thiết kế.

*Nhánh lỗi và trường hợp biên ở các luồng tiền (ưu tiên cao):*

| Story | Vấn đề | Đề xuất |
|-------|--------|---------|
| US1.2 | Merchant đã thu lại bằng tiền mặt/QR trong lúc giao dịch thẻ "Đang xử lý", sau đó giao dịch thẻ trả về thành công → khách bị thu 2 lần. | Thêm B3c: phát hiện đơn đã trả bằng cách khác → cảnh báo merchant, gợi ý hoàn tiền ngay (US5.2). |
| US1.5 | Chưa nêu cách tính hạn mức: giao dịch hủy, hoàn có được cộng trả lại hạn mức không? Giao dịch thất bại có tính vào 2.000 giao dịch không? B4 ghi "ẩn **hoặc** khóa", chưa chọn. | Thêm quy tắc tính hạn mức (gắn với [Q9]); chốt "khóa + hiện lý do" (merchant hiểu vì sao, hơn là nút biến mất). |
| US5.2 | Chỉ có trạng thái "Đã gửi hoàn" → "Hoàn thành"; thiếu nhánh **hoàn tiền bị từ chối** (tiền trả lại VTM?). Chưa xử lý trường hợp hoàn trước khi kỳ quyết toán về VTM (tiền chưa có trong ví): trừ từ tiền chờ quyết toán hay bắt buộc số dư VTM? | Thêm B5b (thất bại → hoàn số dư, báo lý do); làm rõ nguồn trừ tiền theo [Q8], [Q5]. |
| US5.4 | Thua chargeback khi số dư VTM không đủ → âm ví / ghi nợ / trừ kỳ sau? Chưa có giới hạn định dạng, dung lượng chứng từ. | Bổ sung nhánh thiếu số dư (gắn [Q13]); ghi định dạng và dung lượng file. |
| US1.3 | Với merchant **cá nhân**, TK VTM có thể là ví cá nhân dùng chung → số dư, biến động hiện trên Tendoo lẫn giao dịch cá nhân. | Làm rõ hiển thị toàn bộ biến động hay chỉ biến động liên quan Tendoo (gắn [Q8]). |
| US2.3 | "Thuế lấy từ đơn hàng" chưa rõ loại hóa đơn HKD dùng (hóa đơn bán hàng, GTGT, hay khởi tạo từ máy tính tiền). | Ghi rõ loại hóa đơn hỗ trợ sau khi pháp chế xác nhận (gộp vào [Q3]). |

*Mức độ chi tiết khác:*
- ⚠️ Story chỉ có tên, chưa theo dạng "Là [vai trò], tôi muốn… để…". Không bắt buộc theo template VDS, nhưng thêm vế "để…" giúp map story với mục tiêu rõ hơn.
- ⚠️ US2.4, US1.6, US3.4, US6.4 chỉ 2–3 bước; US2.4 thiếu nhánh merchant bỏ qua không xử lý hóa đơn (có nhắc lại không, sau bao lâu).
- ⚠️ US4.1 B2: "Doanh thu thực = đã trừ hoàn, hủy". Cần nói rõ có trừ chargeback đã thua và phí không.
- ⚠️ US4.4: gửi file qua email, trong khi merchant cá nhân có thể chưa khai báo email. Thêm nhánh nhập email.
- ✅ Điểm tốt: chống trùng lệnh (US5.2 B4, US2.3 B3), "lịch sử là nguồn đúng, push chỉ để báo" (US1.1 B4), tạo tra soát cho giao dịch không có trong lịch sử (US5.3), thông báo rủi ro không cho tắt (US1.6).

**Consistency:** ⚠️
- **Trùng push:** khi tiền quyết toán về VTM, US1.3 B3 (biến động số dư) và US6.4 B1 (tiền quyết toán về) đều gửi push. Cần quy tắc gộp: một sự kiện, một push.
- **US3.2 (đánh giá):** chưa map tới mục tiêu hay metric nào ở Section 3, 4, và scope còn chờ [Q10]. Đề xuất đánh dấu "chờ chốt scope" hoặc chuyển sang Phụ lục A cho tới khi PO AI booking xác nhận.
- **US5.1 (hủy):** toàn bộ story phụ thuộc [Q4]. Nếu Visa Accept không hỗ trợ void, cần bỏ story và cập nhật US1.4 B4, event `void_submit`.
- ✅ Story Map khớp Đối tượng, Kênh ở 5.1.1; các story gắn thẻ đều có note "chỉ với merchant đã mở Visa Accept".

---

### Section 5.1.3 – Yêu cầu phi chức năng

**Completeness:** ✅ 8 nhóm: hiệu năng, sẵn sàng, toàn vẹn, bảo mật, phân quyền, lưu trữ, ngôn ngữ, ngoại tuyến.

**Quality:** ✅ Phần lớn có con số đo được. Góp ý nhỏ:
- Tính sẵn sàng 99,9% của "hoàn tiền" phụ thuộc Visa, VTM. Nên ghi là SLA phía Tendoo, không gồm đối tác.
- Có thể thêm yêu cầu khả dụng cho merchant lớn tuổi, ít dùng app (cỡ chữ, thao tác tối đa N bước cho hoàn tiền), vì đối tượng là hộ nhỏ lần đầu nhận thẻ.

---

### Section 6 – Event Tracking

**Completeness:** ⚠️ WARNING. Chưa tick checkbox nào; lý do đã ghi rõ ([Q14]).

**Quality:** ✅ Có danh sách event theo 6 module, đặt tên nhất quán.

**Consistency:** ⚠️ Còn thiếu event cho:
- US1.2: `txn_pending_resolved` (success/fail/timeout), để đo 4.2 #7.
- US1.6: `notification_setting_change`.
- US2.4: `einvoice_adjust_suggest_shown`, `einvoice_adjust_done`.
- US3.2: `review_view`. US3.3: `support_ticket_status_view`.
- US5.2: `refund_result` (success/fail) để đo kết quả hoàn, không chỉ lượt gửi.
- US5.3: `dispute_status_view`. US6.4: `push_settlement_open`.
- Metric 4.1 #4 cần mẫu số "tổng lượt hoàn tiền" gồm cả lượt do tổng đài, back-office thực hiện. Nguồn dữ liệu này nằm ngoài app, cần ghi rõ lấy từ đâu.

---

## Câu hỏi mở chặn bàn giao dev

| Mức chặn | Câu hỏi | Ảnh hưởng |
|----------|---------|-----------|
| 🔴 Chặn | Q4 (void, thời hạn hoàn), Q8 (API VTM), Q5 (chu kỳ quyết toán), Q13 (chargeback) | M5, M6 và US1.3 |
| 🔴 Chặn | Q2 (khai phí, biểu phí), Q12 (loại QR) | US2.1; nhánh QR ở US5.1, US5.2, US4.2 |
| 🟡 Cần trước UAT | Q1, Q3, Q6, Q7, Q9, Q11, Q14 | Phân quyền, HĐĐT, timeout, SLA tra soát, hạn mức, CSKH, tracking |
| 🟢 Có thể để sau | Q10 | US3.2 |

---

## Điểm tổng thể

| Tiêu chí | Điểm | Ghi chú |
|----------|------|---------|
| Completeness | 92/100 | Đủ mọi section; trừ điểm vì Section 6 chưa chọn hệ thống, 9 story chưa có mockup |
| Quality | 78/100 | Story chi tiết tốt, nhưng thiếu baseline, kỳ đo, và nhánh lỗi ở luồng tiền (US1.2, US5.2, US5.4) |
| Consistency | 85/100 | Mapping module ↔ mục tiêu ↔ metric tốt; lỗi metric #6, trùng push US1.3/US6.4, US3.2 chưa map |
| **Overall** | **🟨 NEEDS REVIEW (≈ 84/100)** | Đủ để trao đổi, chốt với VTT; chưa đủ bàn giao dev |

---

## Hành động tiếp theo

1. **Sửa nhanh (không cần chờ ai):** định nghĩa lại metric 4.1 #6; thêm kỳ đo cho 4.1; định nghĩa "merchant hoạt động"; thêm target cho "giảm gọi tổng đài"; quy tắc gộp push US1.3/US6.4; nhánh lỗi US1.2 B3c, US5.2 B5b; bổ sung event còn thiếu.
2. **Đưa vào buổi chốt với VTT, VDF:** các câu hỏi 🔴 ở bảng trên, cộng câu hỏi surcharge (thu phí khách) và loại hóa đơn HKD.
3. **Thu baseline từ pilot:** tỷ lệ còn giao dịch sau 30 ngày, số cuộc gọi tổng đài theo loại, để điền Section 3 Row 1.
4. **Bổ sung benchmark trong nước** (Section 3 Row 2), có thể dùng `/bmad-create-objectives-vds`.
5. **Re-validate** bằng `/bmad-validate-prd-vds` sau khi cập nhật.

---

*Báo cáo tạo bởi: Validate PRD VDS Skill. Ngôn ngữ: Tiếng Việt.*
