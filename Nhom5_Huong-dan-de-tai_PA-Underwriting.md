# Hướng dẫn làm đề tài nhóm 5 – Phương án CÓ đề xuất gói

**AI-Driven Motor Insurance Underwriting, Claim Verification and Fraud Detection on an E-Wallet Platform**

- **Môn:** GRI501 – Thực tập tốt nghiệp (MSA35HN). Giảng viên: Mr. Le Minh Duc.
- **Nhóm 5 và phân công nhánh:**
  - A: Pham Duc Binh
  - B: An Ngoc Quang
  - C: Nguyen Minh Chau
  - D: Ta Quang Minh (trưởng nhóm)
- **Phạm vi:** bảo hiểm vật chất ô tô bán qua app ví điện tử, bao phủ **cả khâu cấp đơn** (đánh giá rủi ro, đề xuất gói) **và khâu bồi thường**.
- **Trạng thái:** **PHƯƠNG ÁN NHÓM ĐÃ CHỌN** (03/11/2026), tổ chức nhánh theo **Cách 1** (4 nhánh theo công nghệ, mỗi nhánh phục vụ cả hai khâu).
- **Sơ đồ nghiệp vụ chuẩn:**
  - `Flow dich vu.jpg` (cập nhật 18/11/2026). Mọi mô tả luồng nghiệp vụ trong file này đã được sửa theo sơ đồ đó.
  - `Nhom5_Luong-nghiep-vu_Underwriting.png` là bản vẽ lại sơ đồ này ở độ phân giải cao, dùng làm **Fig. 1** trong báo cáo.
- **Phương án còn lại** (không làm đề xuất gói, đã loại): `Nhom5_Huong-dan-de-tai.md`.

---

## Thay đổi theo sơ đồ nghiệp vụ mới (18/11/2026)

| # | Nội dung | Bản trước | Theo `Flow dich vu.jpg` | Mục bị ảnh hưởng |
|---|---|---|---|---|
| 1 | Đồng ý xử lý dữ liệu | Chỉ nhắc "nếu khách đồng ý" ở nhánh C | **Bước đầu tiên** của luồng mua: khách nhập nhu cầu, thông tin xe và đồng ý xử lý dữ liệu theo quy định | 1.3, 3.1, Phần II |
| 2 | Thứ tự luồng mua | Câu hỏi nhu cầu nằm sau bước chụp ảnh | Nhu cầu → giấy đăng ký → B → chụp ảnh → A → C → D | 3.1, Phần II |
| 3 | Kết quả OCR lúc mua | Tự điền | Tự điền và đối chiếu, kiểm tra điều kiện cơ bản, rồi **khách xác nhận** | B, 6 |
| 4 | Nhánh C lúc mua | Luôn chấm điểm | Chỉ chấm **nếu đủ dữ liệu** | C, 6 |
| 5 | Nhánh D lúc mua | Nhận bảo hiểm và đề xuất gói | Kiểm tra điều kiện nhận, đề xuất **quyền lợi/gói**, đề xuất **mức khấu trừ**, **tính phí theo biểu phí có sẵn** | D |
| 6 | Kết quả luồng mua | Nhận / chuyển thẩm định viên / đề xuất không nhận | **Đủ điều kiện:** khách xem và xác nhận điều khoản, loại trừ, mức khấu trừ → thanh toán → cấp hợp đồng. **Cần thẩm định:** chuyển người thẩm định. **Đề xuất không nhận:** trình **người có thẩm quyền** phê duyệt | D, Phần II |
| 7 | Dữ liệu lưu cùng hợp đồng | Ảnh mốc, gói đã mua | Ảnh mốc, **thời điểm chụp**, hồ sơ, điều khoản, loại trừ, mức khấu trừ. Cầu nối hai luồng có thêm **lịch sử giao dịch** | 3.2, API contract |
| 8 | Đầu luồng bồi thường | Khách báo tổn thất và tải ảnh | **Thông báo sự cố** (thời gian, địa điểm, mô tả), rồi **tải hồ sơ** (ảnh tổn thất, biên bản, báo giá sửa chữa) | 3.1 |
| 9 | Kiểm tra hợp đồng | Không có bước riêng | **Bước mới** trước A và B: hiệu lực hợp đồng và phạm vi bảo hiểm (quyền lợi, loại trừ, mức khấu trừ) | 3.1, D |
| 10 | Thứ tự A và B khi bồi thường | B rồi A | **A và B chạy song song** | 3.2 |
| 11 | Cách tính số tiền | Chi phí hợp lý − khấu hao − mức khấu trừ, không vượt số tiền bảo hiểm | Số tiền **sơ bộ** từ 4 thành phần: **tổn thất hợp lệ, giới hạn trách nhiệm, mức khấu trừ, phần đã thanh toán (nếu có)** | D, 6 |
| 12 | Vòng lặp | Không có | **Yêu cầu bổ sung hồ sơ / Kết quả giám định** quay về bước Kiểm tra hợp đồng và nhánh D | 3.1, 3.3, D |
| 13 | Kết quả bồi thường | Tự động duyệt chi trả vào ví / chuyển giám định viên / đề xuất từ chối | **Hồ sơ rõ và dưới ngưỡng:** duyệt theo ủy quyền → thanh toán theo quy định. **Thiếu thông tin / rủi ro / cần hiện trường:** giám định viên bổ sung, khảo sát, xác minh. **Có căn cứ loại trừ:** trình người có thẩm quyền xét từ chối và thông báo lý do | D, Phần II, 6 |

---

## So sánh nhanh hai phương án

| | Không đề xuất gói | **Có đề xuất gói (file này)** |
|---|---|---|
| Khâu bao phủ | Bồi thường | **Cấp đơn + bồi thường** |
| Câu hỏi hệ thống phải trả lời | 3 câu | **5 câu** (thêm "có nên nhận bảo hiểm không" và "gói nào phù hợp") |
| Tổ chức nhánh | 4 nhánh theo khâu bồi thường | 4 nhánh **theo công nghệ**, mỗi nhánh phục vụ **cả hai khâu** |
| Khối lượng mỗi người | Chuẩn | **Tăng khoảng 30–50%** |
| Dữ liệu cho phần mới | — | Chỉ có bộ dữ liệu nước ngoài, phải bổ sung dữ liệu giả lập |
| Điểm mạnh | Tập trung, khả thi | **Vòng khép kín**: ảnh tự giám định lúc mua thành mốc so sánh khi bồi thường; đề xuất gói đúng thì giảm tranh chấp khi bồi thường |
| Rủi ro | Thấp | Cao hơn: phạm vi rộng, khó làm sâu trong 12 tuần |

---

## Mục lục

- [Phần 0 – Tổ chức 4 nhánh và quy trình nghiệp vụ chuẩn](#phần-0--tổ-chức-4-nhánh-và-quy-trình-nghiệp-vụ-chuẩn)
- [Phần I – Lộ trình làm đề tài](#phần-i--lộ-trình-làm-đề-tài)
- [Phần II – Bốn nhánh phục vụ đề tài như thế nào](#phần-ii--bốn-nhánh-phục-vụ-đề-tài-như-thế-nào)
- [Phần III – Công nghệ cần tìm hiểu từ bài báo](#phần-iii--công-nghệ-cần-tìm-hiểu-từ-bài-báo)

---

# Phần 0 – Tổ chức 4 nhánh và quy trình nghiệp vụ chuẩn

## 0.1 Tổ chức 4 nhánh (Cách 1)

| Nhánh | Người phụ trách | Khâu cấp đơn (Underwriting) | Khâu bồi thường (Claim) |
|---|---|---|---|
| **A – Giám định xe / Đánh giá tổn thất** (Computer Vision) | Pham Duc Binh | Kiểm tra chất lượng ảnh; phát hiện hư hỏng, tổn thất có sẵn; ghi nhận ảnh mốc | So sánh ảnh tổn thất với ảnh mốc; đánh giá mức độ hư hỏng |
| **B – Giấy tờ** (OCR / Document AI) | An Ngoc Quang | Đọc và đối chiếu thông tin xe từ giấy đăng ký; kiểm tra điều kiện cơ bản; cho khách xác nhận | Đọc, trích xuất và đối chiếu giấy tờ, báo giá sửa chữa |
| **C – Chấm điểm rủi ro** (Machine Learning) | Nguyen Minh Chau | Điểm rủi ro của xe và khách (**nếu đủ dữ liệu**) | Điểm gian lận (bất thường, trùng lặp, không phù hợp…) |
| **D – Quyết định** (Rules / luật + gợi ý) | Ta Quang Minh | Kiểm tra điều kiện nhận bảo hiểm; đề xuất quyền lợi/gói; đề xuất mức khấu trừ; tính phí theo biểu phí có sẵn | Đối chiếu quyền lợi/loại trừ; đề xuất số tiền bồi thường sơ bộ |

**Các bước không gắn nhãn A–D trên sơ đồ** do **nền tảng** đảm nhận: backend, CSDL hợp đồng, luồng phê duyệt. Trưởng nhóm phụ trách phần này. Riêng các luật kiểm tra hợp đồng và ngưỡng ủy quyền nằm trong bộ luật của nhánh D. Đây là cách phân chia tôi đề xuất, vì sơ đồ không ghi rõ ai làm các bước này:
- Nhập nhu cầu, đồng ý xử lý dữ liệu.
- Thanh toán, cấp hợp đồng.
- Lưu dữ liệu hợp đồng và ảnh mốc.
- Thông báo sự cố, tải hồ sơ.
- **Kiểm tra hợp đồng.**
- Vòng **bổ sung hồ sơ / kết quả giám định**.
- **Duyệt theo ủy quyền**, trình người có thẩm quyền.

Cách 2 (thêm nhánh E Underwriting, gộp C và D) không được chọn vì nhánh gộp quá nặng cho một người.

## 0.2 Quy trình nghiệp vụ chuẩn (chép theo `Flow dich vu.jpg`)

Tiêu đề sơ đồ: **Sơ đồ quy trình mua và bồi thường bảo hiểm vật chất ô tô trên ví điện tử.**

### Luồng 1 – Mua bảo hiểm / Cấp đơn (Underwriting)

| Bước | Tên bước | Nội dung | Nhánh |
|---|---|---|---|
| M1 | Nhập nhu cầu / thông tin xe | Khách nhập nhu cầu, thông tin xe và **đồng ý xử lý dữ liệu** (theo quy định) | Nền tảng |
| M2 | Tải giấy đăng ký xe | Khách tải ảnh giấy đăng ký xe | Nền tảng |
| M3 | OCR giấy tờ | Đọc và đối chiếu thông tin xe, kiểm tra điều kiện cơ bản → **khách xác nhận** | **B** |
| M4 | Chụp ảnh xe | 4–8 góc | Nền tảng (app hướng dẫn chụp) |
| M5 | Giám định xe | Kiểm tra chất lượng ảnh; phát hiện hư hỏng, tổn thất có sẵn; ghi nhận ảnh mốc | **A** |
| M6 | Chấm điểm rủi ro | Tính điểm rủi ro của xe và khách (**nếu đủ dữ liệu**) | **C** |
| M7 | Quyết định (Rules) | Kiểm tra điều kiện nhận bảo hiểm; đề xuất quyền lợi/gói; đề xuất mức khấu trừ; tính phí theo biểu phí có sẵn | **D** |
| — | Lưu cùng hợp đồng | Ảnh mốc, thời điểm chụp, hồ sơ, điều khoản, loại trừ, mức khấu trừ (hai chiều với M7) | Nền tảng |

**Ba kết quả của M7:**

| Kết quả | Xử lý |
|---|---|
| **Đủ điều kiện** | Khách xem và xác nhận điều khoản, loại trừ, mức khấu trừ → **thanh toán** → **cấp hợp đồng** |
| **Cần thẩm định** | Chuyển hồ sơ cho **người thẩm định** xem xét |
| **Đề xuất không nhận** | **Trình người có thẩm quyền** phê duyệt |

### Cầu nối hai luồng – Dữ liệu hợp đồng và ảnh mốc

Sau khi cấp hợp đồng, hệ thống lưu: **thông tin hợp đồng, điều khoản/loại trừ, mức khấu trừ, ảnh xe mốc, lịch sử giao dịch**. Dữ liệu này đi vào luồng bồi thường ở hai chỗ:
- Bước **B3 – Kiểm tra hợp đồng**.
- Bước **B6 – Quyết định (D)**.

### Luồng 2 – Bồi thường bảo hiểm (Claim)

| Bước | Tên bước | Nội dung | Nhánh |
|---|---|---|---|
| B1 | Thông báo sự cố | Nhập thời gian, địa điểm, mô tả sự cố | Nền tảng |
| B2 | Tải hồ sơ bồi thường | Ảnh tổn thất; chứng từ liên quan (biên bản, báo giá sửa chữa…) | Nền tảng |
| B3 | Kiểm tra hợp đồng | Hiệu lực hợp đồng; phạm vi bảo hiểm (quyền lợi, loại trừ, mức khấu trừ) | Nền tảng + luật của **D** |
| B4a | Đánh giá tổn thất | So sánh ảnh tổn thất với ảnh mốc, đánh giá mức độ hư hỏng | **A** (song song với B4b) |
| B4b | Giấy tờ (OCR) | Đọc, trích xuất và đối chiếu giấy tờ, báo giá sửa chữa | **B** (song song với B4a) |
| B5 | Chấm điểm rủi ro | Tính **điểm gian lận** (bất thường, trùng lặp, không phù hợp…) | **C** |
| B6 | Quyết định (Rules) | Đối chiếu quyền lợi/loại trừ; đề xuất **số tiền bồi thường sơ bộ** từ: tổn thất hợp lệ, giới hạn trách nhiệm, mức khấu trừ, phần đã thanh toán (nếu có) | **D** |
| ↺ | Yêu cầu bổ sung hồ sơ / Kết quả giám định | Thêm hồ sơ, biên bản giám định, hình ảnh… → quay lại **B3** và **B6** | Nền tảng + giám định viên |

**Ba kết quả của B6:**

| Kết quả | Xử lý |
|---|---|
| **Hồ sơ rõ và dưới ngưỡng** | **Duyệt theo ủy quyền** → thanh toán bồi thường (theo quy định) |
| **Thiếu thông tin / rủi ro / cần hiện trường** | **Giám định viên** bổ sung, khảo sát, xác minh. Kết quả đi vào vòng ↺ |
| **Có căn cứ loại trừ** | **Trình người có thẩm quyền** xét từ chối và **thông báo lý do** cho khách |

### Thuật ngữ thống nhất trong báo cáo

| Tiếng Việt | Tiếng Anh dùng trong báo cáo | Nghĩa |
|---|---|---|
| Người thẩm định | Underwriter | Xét hồ sơ **cấp đơn** cần thẩm định |
| Giám định viên | Claims adjuster / surveyor | Xét, khảo sát hồ sơ **bồi thường** |
| Người có thẩm quyền | Authorized approver | Người phê duyệt quyết định từ chối (cả hai khâu) |
| Duyệt theo ủy quyền | Approval within delegated authority | Duyệt trong hạn mức được phân cấp (có thể gồm duyệt tự động nếu doanh nghiệp ủy quyền cho hệ thống) |
| Giới hạn trách nhiệm | Limit of liability | Mức chi trả tối đa theo hợp đồng |
| Ảnh mốc | Baseline photos | Ảnh tự giám định lúc mua, kèm thời điểm chụp |
| Thông báo sự cố | First notice of loss (FNOL) | Bước mở hồ sơ bồi thường |

---

# Phần I – Lộ trình làm đề tài

## Tổng quan 7 bước

| Bước | Việc cần làm | Gắn với buổi học | Đầu ra |
|---|---|---|---|
| 1 | Chốt đăng ký đề tài | WS 2.2 | Registry đủ tên đề tài nhóm, đề tài cá nhân, Domains, link Google Doc |
| 2 | Dựng lại dàn bài | WS 2.3 | Khung đề mục mới trong Google Doc |
| 3 | Tổng quan tài liệu vòng 1 | WS 2.3 | Bản nháp 1.1, 1.2, 1.3 và các mục của Chương 2 |
| 4 | Tổng quan tài liệu vòng 2 | WS 3.1–3.2 | Chốt câu hỏi nghiên cứu, viết mục 1.4 Methodology (khung ABC) |
| 5 | Tổng quan tài liệu vòng 3 | WS 4.2 | Viết Chương 3–6, chuẩn hóa tài liệu tham khảo |
| 6 | Hoàn thiện, nộp v1.0 và slide | Checklist Session 4 | Báo cáo nhóm và 10–12 slide |
| 7 | Sửa thành v2.0 và thuyết trình | Session 5–6 | v2.0, bài thuyết trình |

**Nên làm thêm trước Bước 1:** hỏi giảng viên xem phạm vi rộng như vậy có phù hợp với khung 12 tuần không.

---

## Bước 1: Chốt đăng ký

| Nhánh | Người phụ trách | Đề tài cá nhân (Individual topic) | Domains |
|---|---|---|---|
| **A** | Pham Duc Binh | Develop a computer-vision-based tool to automate remote vehicle inspection at policy purchase and damage assessment at claim for motor insurance on an e-wallet platform | Computer Vision – Motor Insurance |
| **B** | An Ngoc Quang | Develop an OCR-based tool to automate vehicle document capture for underwriting and document verification for claims in motor insurance on an e-wallet platform | OCR / Document AI – Motor Insurance |
| **C** | Nguyen Minh Chau | Develop a machine-learning-based risk scoring tool to support underwriting risk assessment and claim fraud detection for motor insurance on an e-wallet platform | Machine Learning – Insurance Risk & Fraud |
| **D** | Ta Quang Minh | Develop a rule-based decision engine to automate insurance package recommendation and claim settlement decisions for motor insurance on an e-wallet platform | Rule-based Systems, Recommender Systems – Underwriting & Claims |

- D là nhánh nặng nhất: ngoài các luật quyết định, còn gánh phần luật kiểm tra hợp đồng và ngưỡng ủy quyền. Các thành viên khác nên chia bớt phần viết chung của trưởng nhóm (xem Bước 5).
- **Đề cương cá nhân** dùng cùng khung đề mục, chỉ đi sâu vào nhánh của mình, và viết lại 3 câu hỏi nghiên cứu cho riêng nhánh đó.

---

## Bước 2: Khung đề mục mới cho Google Doc

Dán khung này thay cho các đề mục hiện có, giữ nguyên trang bìa. Xóa các phần mẫu: "Example (Zotero)", 3 tài liệu tham khảo mẫu, mục "Note".

```text
1. Introduction
   1.1 Problem Description
   1.2 Research Objectives and Research Questions
   1.3 Scope of the Project
   1.4 Research Methodology
2. Background and Related Work
   2.1 Motor Physical Damage Insurance, Underwriting and Claims on E-Wallet Platforms
   2.2 Vehicle Image Analysis for Remote Inspection and Damage Assessment   (nhánh A)
   2.3 Document OCR for Vehicle Data Capture and Claim Verification          (nhánh B)
   2.4 Risk Scoring for Underwriting and Claim Fraud Detection               (nhánh C)
   2.5 Rule-Based Decision Engines and Insurance Product Recommendation      (nhánh D)
   2.6 Comparison of Existing Approaches and Research Gaps
3. Proposed Solution
   3.1 Solution Description
       3.1.1 Purchase Flow (Underwriting)
       3.1.2 Contract Data and Baseline Photos
       3.1.3 Claim Flow
   3.2 Software Architecture
   3.3 Technology and Tools
4. Project Plan
   4.1 Main Development Stages
   4.2 Expected Schedule
   4.3 Feasibility Assessment
5. Expected Results
6. Evaluation Plan
   6.1 Evaluation of RQ1
   6.2 Evaluation of RQ2
   6.3 Evaluation of RQ3 (Underwriting and Claims)
   6.4 Threats to Validity
References
Appendix A. Task Allocation  (không bắt buộc)
```

---

## Bước 3: Tổng quan tài liệu

Quy trình theo WS 2.1:
- Tìm trên Google Scholar, chỉ lấy bài **từ 2021 trở lại đây**.
- Duyệt ít nhất 200 kết quả đầu. Chỉ đọc Abstract và Conclusion để lọc.
- Tóm tắt mỗi bài bằng research-summary-template, rồi lưu vào collection của nhánh trong **Zotero Group**.

**Từ khóa gợi ý** (dòng có **[UW]** là phần cho underwriting, **[MỚI]** là phần thêm theo sơ đồ 18/11):

| Nhánh | Từ khóa Google Scholar |
|---|---|
| Chung (mục 2.1) | `"motor insurance" claims process automation`, `"embedded insurance" OR "e-wallet" insurance`, `"auto insurance fraud" types`, **[UW]** `"insurance underwriting" automation machine learning`, **[UW]** `"digital insurance distribution" personalization`, **[MỚI]** `"first notice of loss" digital claims`, **[MỚI]** `"consent management" personal data insurance` |
| A | `"car damage detection" deep learning`, `"vehicle damage assessment" insurance`, `CarDD`, `VehiDE`, **[UW]** `"remote vehicle inspection" insurance`, **[UW]** `"vehicle condition assessment" images` |
| B | `"license plate recognition" Vietnamese`, `"key information extraction" documents`, `OCR insurance claim documents`, **[UW]** `"vehicle registration" OCR`, **[UW]** `"automatic form filling" document AI`, **[MỚI]** `"human-in-the-loop" OCR verification` |
| C | `"insurance claim fraud detection" machine learning`, `"auto insurance fraud" imbalanced`, `explainable fraud detection SHAP`, **[UW]** `"claim frequency" GLM Poisson motor insurance`, **[UW]** `"insurance pricing" gradient boosting`, **[UW]** `"discrimination-free" OR fairness insurance pricing`, **[MỚI]** `"cold start" risk scoring insurance` |
| D | `"claims adjudication" automation rules`, `"straight-through processing" insurance`, `"decision model and notation"`, **[UW]** `"insurance product recommendation"`, **[UW]** `"knowledge-based" OR "constraint-based" recommender system`, **[UW]** `"next best offer" insurance`, **[MỚI]** `"coverage verification" insurance claims`, **[MỚI]** `"delegated authority" OR "approval workflow" claims` |

Gợi ý: mỗi nhánh khoảng **10–12 bài cốt lõi**, chia đều cho hai khâu. Môn học không quy định con số.

---

## Bước 4: Nội dung từng mục

### 1.1 Problem Description: 4 đoạn, mỗi nhận định đều có trích dẫn

1. **Bối cảnh:** bảo hiểm vật chất ô tô bán trực tuyến qua ví điện tử. Khách tự mua, không có tư vấn viên và không có giám định viên kiểm tra xe. Khi có sự cố, khách cũng thông báo và nộp hồ sơ trên app.
2. **Vấn đề ở khâu cấp đơn:**
   - Khách khó hiểu quyền lợi, điều khoản loại trừ và mức khấu trừ, dễ chọn gói **không phù hợp**. Mua thiếu thì bị từ chối bồi thường hoặc tranh chấp; mua thừa thì tốn phí.
   - Không kiểm tra xe khi cấp đơn, dẫn tới rủi ro nhận bảo hiểm cho xe đã hỏng.
   - Gói bán đồng loạt, chưa tận dụng dữ liệu để cá nhân hóa theo rủi ro.
   - Việc xử lý dữ liệu khách phải có **sự đồng ý** theo quy định.
3. **Vấn đề ở khâu bồi thường:**
   - Kiểm tra hợp đồng, thẩm định ảnh và chứng từ thủ công thì chậm và thiếu nhất quán.
   - Hồ sơ thường thiếu chứng từ, phải bổ sung nhiều vòng.
   - Kênh trực tuyến có các kiểu gian lận riêng (bảng dưới).
4. **Khoảng trống nghiên cứu** (giả thuyết, phải kiểm chứng ở vòng 1):
   - Underwriting và bồi thường thường được nghiên cứu **tách rời**; ít nghiên cứu dùng dữ liệu lúc cấp đơn (ảnh mốc, giấy tờ, điều khoản) để hỗ trợ bồi thường.
   - Gợi ý sản phẩm bảo hiểm phần lớn dựa trên lịch sử mua (collaborative filtering), ít nghiên cứu kết hợp **luật nghiệp vụ, nhu cầu khách và điểm rủi ro** cho bảo hiểm xe trên ví điện tử.
   - Thiếu khả năng giải thích cho cả gói được đề xuất lẫn số tiền và quyết định bồi thường; ít nghiên cứu gắn tự động hóa với **phân cấp thẩm quyền phê duyệt**.

   Đoạn này kết thúc bằng tính cấp thiết, có số liệu kèm trích dẫn.

**Các rủi ro và kiểu gian lận theo khâu** (dùng cho 1.1 và làm kịch bản kiểm thử):

| Khâu | Rủi ro / gian lận | Dấu hiệu nhận biết | Bước xử lý |
|---|---|---|---|
| Cấp đơn | Khai sai thông tin xe (năm sản xuất, mục đích sử dụng, giá trị) | Thông tin khai khác giấy đăng ký xe | M3 (B, khách xác nhận), M6 (C) |
| Cấp đơn | Xe không đủ điều kiện nhận bảo hiểm | Không đạt điều kiện cơ bản (ví dụ loại xe, mục đích sử dụng ngoài phạm vi) | M3 (B), M7 (D) |
| Cấp đơn | Mua bảo hiểm cho xe đã hỏng | Ảnh tự giám định có hư hỏng; ảnh thiếu góc hoặc kém chất lượng | M5 (A), M7 (D) |
| Cấp đơn | Chọn gói không phù hợp với nhu cầu và rủi ro | Xe hay đỗ ngoài trời ở vùng ngập nhưng không có điều khoản thủy kích… | M7 (D) |
| Bồi thường | Sự cố ngoài hiệu lực hoặc ngoài phạm vi hợp đồng | Thời điểm sự cố ngoài thời hạn; hạng mục thuộc điều khoản loại trừ | B3 (Kiểm tra hợp đồng) |
| Bồi thường | Dùng lại ảnh cũ hoặc ảnh xe khác | Ảnh trùng; biển số trong ảnh khác hợp đồng | B4a, B4b, B5 |
| Bồi thường | Tổn thất có từ trước | Tổn thất đã có trong ảnh mốc; sự cố ngay sau ngày hiệu lực | B4a (A), B5 (C), B6 (D) |
| Bồi thường | Chứng từ sai hoặc không khớp | Biên bản, báo giá không khớp mô tả sự cố hoặc hợp đồng | B4b (B), B5 (C) |
| Bồi thường | Nâng khống báo giá sửa chữa | Báo giá vượt bảng giá tham chiếu | B4b (B), B6 (D) |
| Bồi thường | Bồi thường trùng hoặc vượt giới hạn | Hạng mục đã thanh toán trước đó; tổng vượt giới hạn trách nhiệm | B6 (D) |
| Bồi thường | Claim lặp lại, đường dây gian lận | Từ 2 claim trong 12 tháng; dùng chung thiết bị hoặc tài khoản ví (lịch sử giao dịch) | B5 (C) |

### 1.2 Mục tiêu và câu hỏi nghiên cứu (đoạn tiếng Anh dán thẳng vào bài)

**Main objective:** *To develop and evaluate, within 12 weeks, a prototype AI-driven platform that supports both the purchase flow (remote vehicle inspection, risk assessment, package and deductible recommendation) and the claim flow (contract check, claim verification, fraud detection and preliminary settlement) of motor physical damage insurance sold through an e-wallet application, with final approval kept within delegated human authority.*

- **O1:** *To review and compare existing approaches to motor insurance underwriting, product recommendation, claim verification and fraud detection (weeks 1–2).*
- **O2:** *To design and implement a prototype integrating four modules (vehicle image analysis, document OCR, risk scoring and a rule-based decision engine) across the purchase and claim flows, linked by contract data and baseline photos (weeks 3–9).*
- **O3:** *To evaluate the prototype against baselines using quantitative metrics, an expert judgment study and a user study (weeks 10–11).*

- **RQ1** (trả lời ở Ch.2): *What approaches have been proposed for automating motor insurance underwriting (risk assessment and product recommendation), claim verification and fraud detection, and what are their strengths and limitations?*
- **RQ2** (trả lời ở Ch.3): *How can an AI-driven platform that combines vehicle image analysis, document OCR, risk scoring and rule-based decision making be designed and implemented to support both the purchase flow and the claim flow on an e-wallet platform, using contract data and baseline photos as the link between them?*
- **RQ3** (trả lời ở **Ch.6**): *To what extent does the platform improve (a) the suitability of recommended packages and deductibles and the consistency of underwriting decisions, and (b) claim fraud detection performance, processing time and the consistency of preliminary settlement decisions, compared with baselines?*

### 1.3 Scope

| Trong phạm vi | Ngoài phạm vi |
|---|---|
| Bảo hiểm vật chất cho **ô tô con cá nhân** | Bảo hiểm TNDS bắt buộc, tai nạn người ngồi trên xe, xe kinh doanh vận tải |
| **Luồng mua** M1–M7: nhập nhu cầu và **ghi nhận sự đồng ý xử lý dữ liệu**, đọc giấy đăng ký (khách xác nhận), chụp ảnh tự giám định, điểm rủi ro, quyết định và đề xuất gói | **Xây dựng biểu phí theo phương pháp định phí bảo hiểm (actuarial)**. Phí tính từ một biểu phí cho sẵn hoặc giả định |
| Đề xuất trong **danh mục có sẵn**: quyền lợi, điều khoản bổ sung, các mức khấu trừ | Thiết kế sản phẩm bảo hiểm mới |
| **Luồng bồi thường** B1–B6: tổn thất bộ phận, kiểm tra hợp đồng, 4 module, số tiền **sơ bộ**, vòng bổ sung hồ sơ | Tổn thất toàn bộ, mất cắp cả xe; **giám định hiện trường thực tế** (hệ thống chỉ tạo yêu cầu và nhận kết quả giám định) |
| Kết quả "hồ sơ rõ và dưới ngưỡng" được **duyệt theo ủy quyền** với ngưỡng cấu hình được | Xây chính sách phân cấp ủy quyền thật của doanh nghiệp |
| Quyết định **không nhận bảo hiểm** và **từ chối bồi thường** luôn **trình người có thẩm quyền**; từ chối bồi thường phải thông báo lý do | Hệ thống tự động từ chối |
| Dữ liệu công khai, giả lập, hoặc đã ẩn danh hóa **có sự đồng ý** của khách | Dùng thuộc tính nhạy cảm (giới tính…) để định giá hay đề xuất; dữ liệu ngoài phạm vi khách đã đồng ý |
| App ví mô phỏng, thanh toán mô phỏng | Tích hợp ví thật, thanh toán thật, hệ thống lõi của công ty bảo hiểm, thiết bị gắn xe (telematics) |

### 1.4 Research Methodology

- **Cách tiếp cận:** Design Science Research, theo quy trình 6 bước của Peffers và cộng sự (2007).
- **Ánh xạ 8 chiến lược của khung ABC:**

| Chiến lược | Áp dụng vào đề tài | Làm được trong 12 tuần? |
|---|---|---|
| Field study | Quan sát quy trình cấp đơn và bồi thường thật | Chỉ khi có quyền tiếp cận |
| Field experiment | Chạy thử đề xuất gói với khách thật trên app | Khó |
| **Experimental simulation** | (a) Người dùng thử luồng mua M1–M7, lần có và lần không có đề xuất gói; (b) giám định viên xử lý hồ sơ giả lập qua B1–B6, kể cả vòng bổ sung | **Chọn (Study 3)** |
| **Laboratory experiment** | Benchmark A, B, C; đánh giá offline bộ đề xuất; kiểm thử bộ luật D | **Chọn (Study 2)** |
| **Judgment study** | Phỏng vấn chuyên gia **cấp đơn, sản phẩm, bồi thường** và **người có thẩm quyền phê duyệt** | **Chọn (Study 1)** |
| Sample study | Khảo sát khách mua bảo hiểm qua ví về khó khăn khi chọn gói | Phù hợp; có thể làm kèm Study 1 |
| Formal theory | Phân loại các tín hiệu rủi ro và gian lận từ tài liệu | Làm phụ, đưa vào 2.6 |
| Computer simulation | Mô phỏng danh mục hợp đồng và dòng hồ sơ để thử ngưỡng ủy quyền | Làm phụ cho nhánh D |

- **Chuỗi 3 nghiên cứu:**
  - **Study 1 – Judgment study (tuần 1–2):** chuyên gia xác nhận luật nhận bảo hiểm, luật đề xuất gói và mức khấu trừ, luật kiểm tra hợp đồng, tín hiệu gian lận, cách tính số tiền sơ bộ, **ngưỡng "dưới ngưỡng" và phân cấp ủy quyền**. Có thể kèm khảo sát ngắn với khách.
  - **Study 2 – Laboratory experiment (tuần 10):** đo từng module trên bộ dữ liệu.
  - **Study 3 – Experimental simulation (tuần 11):** khoảng 15–20 người thử luồng mua; 3–5 giám định viên thử luồng bồi thường.

### Chương 2: Background and Related Work

- **2.1 (nhánh C viết, theo Bước 5):**
  - Sản phẩm bảo hiểm vật chất ô tô: quyền lợi, điều khoản bổ sung, loại trừ, mức khấu trừ, giới hạn trách nhiệm.
  - Quy trình cấp đơn và bồi thường; kênh bán qua ví điện tử.
  - Phân cấp thẩm quyền phê duyệt trong doanh nghiệp bảo hiểm.
  - Pháp lý: Luật Kinh doanh bảo hiểm 2022, quy định về tư vấn, bán bảo hiểm và bảo vệ dữ liệu cá nhân (cần kiểm tra văn bản hiện hành).
- **2.2–2.5 (mỗi người một mục):** cùng mạch viết phương pháp → kết quả → hạn chế, chia **hai tiểu mục** cho khâu cấp đơn và khâu bồi thường.
- **2.6 (trưởng nhóm):** TABLE I so sánh các cách tiếp cận, chốt khoảng trống, khớp với 1.1.

### 3.1 Solution Description

Viết lại **Phần 0.2** thành văn tiếng Anh, theo đúng thứ tự bước M1–M7 và B1–B6, và chèn **Fig. 1** (`Nhom5_Luong-nghiep-vu_Underwriting.png`). Mỗi tiểu mục cần nêu:

- **3.1.1 Purchase Flow:**
  - Sự đồng ý xử lý dữ liệu ở M1.
  - Vai trò người dùng ở M3 (xác nhận kết quả OCR).
  - Điều kiện "nếu đủ dữ liệu" của C ở M6. Khi không đủ dữ liệu, D quyết định chỉ bằng luật.
  - Ba kết quả của M7 và ai xử lý từng kết quả.
- **3.1.2 Contract Data and Baseline Photos:** dữ liệu lưu cùng hợp đồng và vì sao **thời điểm chụp** ảnh mốc quan trọng (làm bằng chứng tổn thất có sẵn).
- **3.1.3 Claim Flow:**
  - B3 chạy trước để loại sớm hồ sơ ngoài hiệu lực hoặc ngoài phạm vi.
  - A và B chạy song song ở B4.
  - 4 thành phần của số tiền sơ bộ ở B6.
  - Vòng bổ sung hồ sơ / kết quả giám định.
  - Ba kết quả gắn với thẩm quyền.

**Cách tính số tiền bồi thường sơ bộ (B6):**

| Thành phần | Nghĩa | Nguồn dữ liệu |
|---|---|---|
| Tổn thất hợp lệ | Chi phí sửa chữa, thay thế hợp lý của các hạng mục **thuộc phạm vi**: đã loại hạng mục trùng tổn thất có sẵn và hạng mục bị loại trừ, đã áp khấu hao nếu điều khoản quy định | A (bộ phận, mức độ, mới hay có sẵn), B (báo giá), bảng giá tham chiếu, điều khoản |
| Giới hạn trách nhiệm | Mức chi trả tối đa theo hợp đồng | Dữ liệu hợp đồng |
| Mức khấu trừ | Phần khách tự chịu mỗi vụ | Dữ liệu hợp đồng (đã chọn lúc mua ở M7) |
| Phần đã thanh toán (nếu có) | Số tiền đã tạm ứng hoặc đã chi trước đó cho hồ sơ | Lịch sử giao dịch, lịch sử bồi thường |

Công thức minh họa: **Số tiền sơ bộ = min(Tổn thất hợp lệ − Mức khấu trừ, Giới hạn trách nhiệm) − Phần đã thanh toán**. Cần **chốt với chuyên gia ở Study 1**, vì mỗi sản phẩm có thể áp các thành phần theo thứ tự khác nhau.

### 3.2 Software Architecture: vẽ thành Fig. 2 (Fig. 1 là sơ đồ nghiệp vụ)

```text
[App ví (mô phỏng)]
  ├─ Luồng mua: M1 nhu cầu + đồng ý ─► M2 giấy đăng ký ─► M4 ảnh xe
  └─ Luồng bồi thường: B1 thông báo sự cố ─► B2 hồ sơ ─► (↺ bổ sung)
                    │
                    ▼
[Backend / Workflow Orchestrator (API + máy trạng thái)]
   ├─► Consent & Customer Service       (lưu bản ghi đồng ý)
   ├─► Document OCR Service       (B)   M3 đọc + đối chiếu → khách xác nhận │ B4b chứng từ, báo giá
   ├─► Vehicle Image Service      (A)   M5 giám định xe, ảnh mốc            │ B4a so với ảnh mốc
   ├─► Risk Scoring Service       (C)   M6 rủi ro (nếu đủ dữ liệu)          │ B5 điểm gian lận
   ├─► Decision Engine (rules)    (D)   M7 nhận + gói + khấu trừ + phí      │ B3 luật kiểm tra hợp đồng, B6 số tiền sơ bộ
   ├─► Policy & Contract Store          hợp đồng, điều khoản/loại trừ, khấu trừ, ảnh mốc + thời điểm chụp, lịch sử giao dịch
   └─► Approval Workflow                duyệt theo ủy quyền │ trình người có thẩm quyền │ giao việc cho người thẩm định / giám định viên
                    │
                    ▼
[Dashboard: người thẩm định, giám định viên, người có thẩm quyền]
      Lưu trữ: CSDL quan hệ + kho lưu file (ảnh mốc, ảnh tổn thất, giấy tờ, biên bản)
      Cấu hình: danh mục quyền lợi/gói, các mức khấu trừ, biểu phí giả định, bảng giá phụ tùng, bộ luật, ngưỡng ủy quyền
```

- **Máy trạng thái** (state machine) là bắt buộc ở luồng bồi thường, vì có vòng bổ sung hồ sơ quay lại B3 và B6.
- B4a và B4b gọi **song song**.
- API contract cần chốt sớm (xem Phần II, mục 5).

### 3.3 Technology and Tools (ứng viên, phải biện luận ở vòng 3)

| Thành phần | Ứng viên |
|---|---|
| Backend, điều phối | Python, FastAPI; máy trạng thái (thư viện state machine) hoặc workflow engine (Camunda/BPMN) cho vòng bổ sung hồ sơ và luồng phê duyệt; hàng đợi cho tác vụ ảnh |
| A | Ultralytics YOLO (phát hiện, phân vùng); Mask R-CNN làm đối chứng; mô hình phân loại góc chụp và chất lượng ảnh |
| B | PaddleOCR, VietOCR hoặc Tesseract; VLM trích xuất trường có cấu trúc; màn hình cho khách xác nhận và sửa trường |
| C | **Cấp đơn:** GLM Poisson/Tweedie (statsmodels, scikit-learn), LightGBM, kèm luật xử lý khi **không đủ dữ liệu**. **Gian lận:** XGBoost hoặc LightGBM, imbalanced-learn. **Chung:** SHAP; Fairlearn |
| D | Bảng quyết định (DMN) hoặc thư viện rule Python cho: luật nhận bảo hiểm, luật đề xuất gói và mức khấu trừ, luật kiểm tra hợp đồng, luật tính số tiền sơ bộ, **ngưỡng ủy quyền**; mô hình gợi ý bằng học máy làm đối chứng (không bắt buộc) |
| Dữ liệu và hạ tầng | PostgreSQL, kho lưu file tương thích S3, Docker, GitHub, GPU của Colab hoặc Kaggle |
| Giao diện | React hoặc Flutter web cho app mô phỏng; Streamlit cho dashboard |

### 4.2 Expected Schedule: 12 tuần

| Tuần | Công việc | Mốc |
|---|---|---|
| 1–2 | Tổng quan tài liệu, Study 1 (chuyên gia cấp đơn, bồi thường, phê duyệt), xin quyền dùng dữ liệu | M1: chốt yêu cầu, danh mục quyền lợi và mức khấu trừ, bộ luật và ngưỡng ủy quyền ban đầu |
| 3–4 | Chuẩn bị dữ liệu (gán nhãn, giả lập hợp đồng, hồ sơ, lịch sử giao dịch), thiết kế kiến trúc, máy trạng thái và API của hai luồng | M2: thiết kế xong |
| 5–7 | Phát triển **luồng mua** và **luồng bồi thường** song song (mỗi nhánh làm cả hai) | |
| 8 | Ghép nối, kể cả vòng bổ sung hồ sơ | M3: demo đầu tiên **cả hai luồng** |
| 9 | Kiểm thử hệ thống, chuẩn bị nghiên cứu với người dùng | |
| 10–11 | Study 2 và Study 3 | M4: có kết quả đánh giá |
| 12 | Viết luận văn, hoàn thiện mã nguồn | M5: nộp bài |

Nếu chậm tiến độ, ưu tiên **luồng bồi thường hoàn chỉnh** (B1–B6 và vòng bổ sung) và **luồng mua tối giản** (đề xuất gói bằng luật, C chỉ chạy khi đủ dữ liệu, không làm mô hình gợi ý bằng học máy).

### 4.3 Feasibility: rủi ro và dữ liệu

| Rủi ro | Cách xử lý |
|---|---|
| **Không có dữ liệu cấp đơn và mua gói của Việt Nam hay của ví điện tử** | Dùng các bộ nước ngoài (bảng dưới) để kiểm chứng phương pháp; dùng dữ liệu giả lập để chạy luồng trên prototype |
| C lúc mua thường **không đủ dữ liệu** (khách mới) | Thiết kế D quyết định được chỉ bằng luật; đo tỷ lệ hồ sơ có điểm rủi ro |
| Luồng bồi thường có vòng lặp, khó kiểm thử | Mô hình hóa bằng máy trạng thái; kịch bản kiểm thử có ít nhất 1 vòng bổ sung |
| Phạm vi rộng, khối lượng tăng | Áp thứ tự ưu tiên ở 4.2; chốt API sớm; demo tích hợp ở tuần 8 |
| Công bằng và quy định trong định giá, tư vấn | Không dùng thuộc tính nhạy cảm; đề xuất kèm lý do; quyết định bất lợi luôn trình người có thẩm quyền |
| Thiếu người tham gia Study 1 và 3 | Tuyển 15–20 người dùng thử, 3–5 chuyên gia (gồm người có thẩm quyền phê duyệt) ngay từ tuần 1 |
| CarDD phải xin phép | Gửi yêu cầu sớm; dùng thêm VehiDE |
| Thiếu GPU | Colab hoặc Kaggle, mô hình cỡ nhỏ |

**Bộ dữ liệu công khai đã kiểm tra:**

| Nhánh | Bộ dữ liệu | Dùng cho | Lưu ý |
|---|---|---|---|
| A | **CarDD**: 4.000 ảnh, 6 loại tổn thất | Phát hiện tổn thất | Phải xin phép PIC Lab; chỉ dùng cho nghiên cứu |
| A | **VehiDE**: 13.945 ảnh, hơn 32.000 vùng, 8 loại (nhóm tác giả Việt Nam, KSE 2023 / JIT 2024) | Phát hiện tổn thất, bối cảnh Việt Nam | Kiểm tra giấy phép |
| B | Biển số Việt Nam (Roboflow); **MC-OCR 2021** (hóa đơn tiếng Việt chụp bằng điện thoại) | Đọc biển số, đọc báo giá | Kiểm tra giấy phép |
| C – gian lận | **Vehicle Claim Fraud Detection** (Kaggle): 15.420 hồ sơ, khoảng 6% gian lận | Chấm điểm gian lận | Không phải dữ liệu Việt Nam |
| C – cấp đơn | **freMTPL2freq** (OpenML): 678.013 hợp đồng, có số claim và thời gian hiệu lực; giấy phép GPL-2 | Mô hình tần suất claim (GLM Poisson so với GBM) | Là bảo hiểm **TNDS** của Pháp, không phải vật chất xe; có lỗi dữ liệu đã được ghi nhận ở một phần hợp đồng |
| C – cấp đơn | **Porto Seguro Safe Driver Prediction** (Kaggle 2017): 595.212 dòng huấn luyện, khoảng 59 cột đã ẩn danh, nhãn "có nộp claim hay không" | Phân loại khả năng phát sinh claim | Đặc trưng đã ẩn danh nên khó giải thích nghiệp vụ |
| D – đề xuất | **Zimnat Insurance Recommendation** (Zindi 2020): khoảng 40.000 khách có từ 2 sản phẩm trở lên | Đánh giá offline mô hình gợi ý sản phẩm | Bảo hiểm nhiều loại ở Zimbabwe, không riêng ô tô |
| D | Không có bộ công khai cho luật gói, luật kiểm tra hợp đồng, luật số tiền sơ bộ, ngưỡng ủy quyền | — | Tự xây danh mục, biểu phí giả định, bảng giá, bộ luật; kiểm chứng bằng Study 1 |

### 5. Expected Results

- Prototype gồm:
  - App mô phỏng: luồng mua M1–M7, luồng bồi thường B1–B6 và vòng bổ sung hồ sơ.
  - Dashboard cho người thẩm định, giám định viên và người có thẩm quyền.
- 4 module phục vụ cả hai luồng, cùng **kho dữ liệu hợp đồng và ảnh mốc** làm cầu nối.
- Bộ luật có tài liệu mô tả: nhận bảo hiểm, đề xuất quyền lợi/gói và mức khấu trừ, kiểm tra hợp đồng, số tiền sơ bộ, ngưỡng ủy quyền.
- Mô hình rủi ro cấp đơn và mô hình gian lận kèm báo cáo đánh giá.
- Bộ dữ liệu: ảnh gán nhãn bổ sung; hợp đồng, hồ sơ và lịch sử giao dịch giả lập.
- Mã nguồn trên GitHub.

### 6. Evaluation Plan

| Câu hỏi / module | Chỉ số đo | Dữ liệu | So với |
|---|---|---|---|
| RQ1 | Bảng so sánh theo tiêu chí | Tài liệu | — |
| RQ2 | Chức năng chạy đúng; kiểm thử đầu-cuối **M1–M7 và B1–B6** theo kịch bản ở bảng 1.1, có ít nhất 1 kịch bản cho mỗi kết quả của M7 và B6, và 1 kịch bản có vòng bổ sung hồ sơ | Dữ liệu giả lập | — |
| RQ3a – A (M5) | Độ chính xác phân loại góc chụp và chất lượng ảnh; khả năng phát hiện tổn thất có sẵn | Ảnh tự thu, VehiDE | Kiểm tra thủ công |
| RQ3a – B (M3) | Độ chính xác theo từng trường của giấy đăng ký; **tỷ lệ khách phải sửa** khi xác nhận | Giấy tờ mẫu, Study 3 | Nhập tay |
| RQ3a – C (M6) | ROC-AUC / Gini (Porto Seguro); Poisson deviance và độ hiệu chỉnh (freMTPL2); **tỷ lệ hồ sơ đủ dữ liệu để chấm** | Bộ công khai, dữ liệu giả lập | GLM so với GBM |
| RQ3a – D (M7) | Tỷ lệ gói và mức khấu trừ đề xuất khớp với lựa chọn của chuyên gia; Hit@k (Zimnat, nếu làm học máy); điểm phù hợp; thời gian hoàn tất mua; SUS | Study 1, Study 3, Zimnat | Không có đề xuất (khách tự chọn) |
| RQ3a – D (M7, quyết định nhận) | Mức khớp với quyết định của người thẩm định (Cohen's kappa) | Hồ sơ giả lập | Thẩm định thủ công |
| RQ3b – B3 | Tỷ lệ phát hiện đúng hồ sơ ngoài hiệu lực hoặc ngoài phạm vi | Hồ sơ giả lập | Kiểm tra thủ công |
| RQ3b – A, B, C (B4–B5) | mAP, CER và độ chính xác theo trường, Precision/Recall/F1/PR-AUC | CarDD/VehiDE, MC-OCR, Kaggle, giả lập | Như phương án không đề xuất gói |
| RQ3b – D (B6) | Mức khớp quyết định với giám định viên; **MAE số tiền sơ bộ**, tách theo từng thành phần; tỷ lệ hồ sơ "rõ và dưới ngưỡng"; số vòng bổ sung trung bình; thời gian từ thông báo sự cố đến quyết định | Hồ sơ giả lập đã được chuyên gia chấm | Xử lý thủ công hoặc chỉ dùng luật |
| Công bằng | So sánh kết quả đề xuất và điểm rủi ro giữa các nhóm khách; xác nhận không dùng thuộc tính nhạy cảm | Dữ liệu giả lập | — |

**6.4 Threats to validity:** dữ liệu cấp đơn là của nước ngoài và thuộc loại bảo hiểm khác (TNDS); dùng nhiều dữ liệu giả lập; ngưỡng ủy quyền là giả định; số người tham gia ít; người thử không phải khách thật.

---

## Bước 5: Phân công

| Người | Phụ trách viết |
|---|---|
| **Ta Quang Minh (D, trưởng nhóm)** | 1.1–1.4, 2.5, 2.6, khung chung 3.1–3.2 (gồm các bước nền tảng: kiểm tra hợp đồng, vòng bổ sung, luồng phê duyệt), Chương 4, biên tập cuối |
| **Nguyen Minh Chau (C)** | 2.4, phần C trong 3.1/3.3/6; **thêm mục 2.1** (sản phẩm, quy trình cấp đơn, phân cấp thẩm quyền) |
| **Pham Duc Binh (A)** | 2.2, phần A trong 3.1/3.3/6; **thêm khung chung Chương 6** |
| **An Ngoc Quang (B)** | 2.3, phần B trong 3.1/3.3/6; **thêm thiết kế Study 3 với người dùng** (gồm đo tỷ lệ khách phải sửa sau OCR) |
| **Cả nhóm** | Trích dẫn qua Zotero Group; Phụ lục A (bảng phân công) |

---

## Bước 6: Slide 10–12 trang

1. Tên đề tài, thành viên.
2. Bối cảnh: bảo hiểm ô tô bán qua ví, hai khâu mua và bồi thường.
3. Vấn đề và rủi ro ở cả hai khâu.
4. Khoảng trống nghiên cứu.
5. Mục tiêu và câu hỏi nghiên cứu.
6. Phạm vi.
7. Bảng so sánh tổng quan tài liệu.
8. Phương pháp: Design Science và 3 nghiên cứu theo ABC.
9. Quy trình nghiệp vụ (Fig. 1) và kiến trúc.
10. Kế hoạch đánh giá.
11. Gantt và rủi ro (nhấn mạnh thứ tự ưu tiên).
12. Kết quả dự kiến, hỏi đáp.

---

## Việc cần làm ngay

1. **Hỏi giảng viên** xem phạm vi có underwriting có quá rộng không, trước khi đổi tên trong registry.
2. Cập nhật tên đề tài nhóm và 4 đề tài cá nhân (đã có người phụ trách) vào registry.
3. Gửi yêu cầu dùng CarDD; tải VehiDE, freMTPL2, Porto Seguro, Zimnat, Kaggle fraud.
4. Dán khung đề mục mới vào Google Doc; chèn `Nhom5_Luong-nghiep-vu_Underwriting.png` làm Fig. 1.
5. Chia từ khóa (gồm cả **[UW]** và **[MỚI]**) để bắt đầu tổng quan tài liệu vòng 1.
6. Chuẩn bị câu hỏi Study 1 về **ngưỡng "dưới ngưỡng"**, **phân cấp ủy quyền** và **cách tính số tiền sơ bộ**: ba điểm mới mà sơ đồ đưa vào nhưng chưa có số liệu.

---

# Phần II – Bốn nhánh phục vụ đề tài như thế nào

## 1. Tách tên đề tài thành các thành phần

Tên đề tài *AI-Driven Motor Insurance **Underwriting**, Claim Verification and Fraud Detection on an E-Wallet Platform* có 6 cam kết. Hệ thống phải trả lời **5 câu hỏi** ở hai khâu:

**Khâu cấp đơn (Underwriting):**
1. **Có nên nhận bảo hiểm chiếc xe này, và rủi ro ra sao?** B (điều kiện cơ bản, M3), A (tổn thất có sẵn, M5), C (điểm rủi ro nếu đủ dữ liệu, M6), D (quyết định, M7).
2. **Quyền lợi/gói và mức khấu trừ nào phù hợp, phí bao nhiêu?** Do D trả lời, dựa trên nhu cầu khách ở M1 và rủi ro từ C.

**Khâu bồi thường:**
3. **Hồ sơ có thật, đúng và thuộc phạm vi không?** Claim Verification: bước Kiểm tra hợp đồng (B3), cùng A và B (B4).
4. **Có dấu hiệu gian lận không?** Fraud Detection: C (B5), có thêm tín hiệu từ A và B.
5. **Bồi thường sơ bộ bao nhiêu, ai được duyệt?** D (B6) và luồng phê duyệt theo thẩm quyền.

```text
LUỒNG MUA:
 M1 Nhu cầu + đồng ý ─► M2 Giấy đăng ký ─► M3 [B] OCR → khách xác nhận ─► M4 Ảnh 4–8 góc ─► M5 [A] Giám định xe
   ─► M6 [C] Rủi ro (nếu đủ dữ liệu) ─► M7 [D] Điều kiện + gói + khấu trừ + phí
         ├─ Đủ điều kiện ─► khách xác nhận điều khoản/loại trừ/khấu trừ ─► thanh toán ─► cấp hợp đồng
         ├─ Cần thẩm định ─► người thẩm định
         └─ Đề xuất không nhận ─► trình người có thẩm quyền
                                   │
             Dữ liệu hợp đồng & ảnh mốc (+ thời điểm chụp, lịch sử giao dịch)  ◄── cầu nối hai luồng
                                   │                          │
LUỒNG BỒI THƯỜNG:                  ▼                          ▼
 B1 Thông báo sự cố ─► B2 Tải hồ sơ ─► B3 Kiểm tra hợp đồng ─┬► B4a [A] So với ảnh mốc ─┬► B5 [C] Điểm gian lận ─► B6 [D] Số tiền sơ bộ
                                         ▲                     └► B4b [B] Chứng từ, báo giá┘                          │
                                         └──────── ↺ Bổ sung hồ sơ / Kết quả giám định ◄───────────────────────────────┤
         ├─ Hồ sơ rõ và dưới ngưỡng ─► duyệt theo ủy quyền ─► thanh toán                                            ◄─┤
         ├─ Thiếu thông tin / rủi ro / cần hiện trường ─► giám định viên bổ sung, khảo sát, xác minh ─► ↺            ◄─┤
         └─ Có căn cứ loại trừ ─► trình người có thẩm quyền xét từ chối, thông báo lý do                            ◄─┘
```

**Điểm then chốt:** hai luồng **nối với nhau** qua dữ liệu hợp đồng và ảnh mốc. Đây là lý do nên ghép underwriting và bồi thường trong cùng một đề tài.

---

## 2. Chi tiết từng nhánh

### Nhánh A: Giám định xe / Đánh giá tổn thất (Computer Vision) – Pham Duc Binh

| | **Khâu cấp đơn (M5)** | **Khâu bồi thường (B4a)** |
|---|---|---|
| **Câu hỏi** | Ảnh có đạt chất lượng không? Xe có hư hỏng, tổn thất sẵn không? | Xe hỏng gì, mức độ ra sao, có phải tổn thất mới so với ảnh mốc không? |
| **Đầu vào** | 4–8 ảnh các góc (M4) | Ảnh tổn thất (B2); ảnh mốc và thời điểm chụp (dữ liệu hợp đồng) |
| **Đầu ra** | Cờ chất lượng ảnh; danh sách hư hỏng có sẵn; **ảnh mốc** (lưu cùng hợp đồng) | Danh sách bộ phận, loại tổn thất, mức độ; đánh dấu **mới** hay **có sẵn** |
| **Phục vụ tên đề tài** | *Underwriting*: thay giám định xe trực tiếp trước khi cấp đơn | *Claim Verification*: xác minh tổn thất. *Fraud Detection*: tổn thất có từ trước |
| **Chuyển cho** | C (tình trạng xe); D (ghi loại trừ tổn thất có sẵn, hoặc chuyển thẩm định) | C (cờ bất thường); D (tổn thất hợp lệ) |

### Nhánh B: Giấy tờ (OCR / Document AI) – An Ngoc Quang

| | **Khâu cấp đơn (M3)** | **Khâu bồi thường (B4b)** |
|---|---|---|
| **Câu hỏi** | Thông tin xe đọc được có khớp thông tin khách nhập ở M1 không? Xe có đạt điều kiện cơ bản không? | Chứng từ có hợp lệ và khớp hợp đồng, khớp mô tả sự cố không? |
| **Đầu vào** | Ảnh giấy đăng ký xe (M2); thông tin khách nhập (M1) | Biên bản, báo giá sửa chữa, các chứng từ khác (B2) |
| **Đầu ra** | Thông tin xe đã đối chiếu (biển số, số khung, hãng, đời, năm sản xuất); cờ điều kiện cơ bản; **trường đã được khách xác nhận hoặc sửa** | Các trường trích xuất; kết quả đối chiếu; **hạng mục và đơn giá trong báo giá** |
| **Phục vụ tên đề tài** | *Underwriting*: thông tin xe chính xác để xét điều kiện và tính phí; ngăn khai sai | *Claim Verification* (cốt lõi). *Fraud Detection*: chứng từ không khớp, báo giá bất thường |
| **Chuyển cho** | C (đặc trưng xe); D (điều kiện nhận) | C (cờ không khớp); D (hạng mục báo giá để tính tổn thất hợp lệ) |

### Nhánh C: Chấm điểm rủi ro (Machine Learning) – Nguyen Minh Chau

| | **Khâu cấp đơn (M6)** | **Khâu bồi thường (B5)** |
|---|---|---|
| **Câu hỏi** | Xe và khách có khả năng phát sinh claim cao không? (**chỉ khi đủ dữ liệu**) | Hồ sơ có rủi ro gian lận cao không? |
| **Đầu vào** | Đặc trưng xe (B), tình trạng xe (A), nhu cầu khách (M1), lịch sử claim và giao dịch (nếu có và khách đã đồng ý) | Kết quả A và B; thời gian, địa điểm sự cố (B1); lịch sử claim và **lịch sử giao dịch**; dữ liệu ẩn trong ảnh |
| **Đầu ra** | **Điểm rủi ro cấp đơn** kèm lý do, hoặc **cờ "không đủ dữ liệu"** | **Điểm gian lận** kèm lý do (bất thường, trùng lặp, không phù hợp…) |
| **Phục vụ tên đề tài** | *Underwriting*: cơ sở định lượng cho quyết định nhận và đề xuất gói | *Fraud Detection* (cốt lõi) |
| **Chuyển cho** | D | D |

### Nhánh D: Quyết định (Rules / luật + gợi ý) – Ta Quang Minh

| | **Khâu cấp đơn (M7)** | **Khâu bồi thường (B3 luật + B6)** |
|---|---|---|
| **Câu hỏi** | Nhận bảo hiểm không? Quyền lợi/gói và mức khấu trừ nào phù hợp? Phí bao nhiêu? | Hồ sơ còn hiệu lực, thuộc phạm vi không? Tổn thất hợp lệ bao nhiêu, số tiền sơ bộ bao nhiêu, hồ sơ thuộc nhánh xử lý nào? |
| **Đầu vào** | Kết quả B, A; điểm rủi ro hoặc cờ không đủ dữ liệu (C); nhu cầu khách (M1); danh mục quyền lợi/gói, mức khấu trừ, biểu phí | Dữ liệu hợp đồng (điều khoản, loại trừ, khấu trừ, giới hạn trách nhiệm); kết quả A, B, C; lịch sử giao dịch (phần đã thanh toán); bảng giá; kết quả giám định (nếu có) |
| **Đầu ra** | Quyết định 3 mức; **gói và mức khấu trừ đề xuất kèm lý do**; phí theo biểu phí; luật đã kích hoạt | Kết quả kiểm tra hợp đồng (B3); **số tiền sơ bộ và 4 thành phần**; quyết định 3 mức; luật đã kích hoạt |
| **Phục vụ tên đề tài** | *Underwriting* (cốt lõi) | *Claim Verification* (áp điều kiện hợp đồng); *Fraud Detection* (báo giá nâng khống, bồi thường trùng) |

**Vì sao đề xuất gói dùng luật kết hợp rủi ro, thay vì chỉ dùng học máy:**
1. Mỗi khách chỉ mua rất ít gói, nên dữ liệu lịch sử mua quá thưa cho các phương pháp gợi ý kiểu collaborative filtering.
2. Gợi ý phải **giải thích được**, vì đây là tư vấn sản phẩm tài chính và khách phải xác nhận điều khoản trước khi thanh toán.
3. Kiến thức sản phẩm nằm ở chuyên gia, nên **hệ gợi ý dựa trên tri thức** là lựa chọn tự nhiên.
4. C có thể không chạy được khi thiếu dữ liệu, nên D vẫn phải ra quyết định được chỉ bằng luật.

Mô hình gợi ý bằng học máy (thử trên Zimnat) chỉ dùng để **so sánh**.

**Phân tầng quyết định (theo sơ đồ):**

| Khâu | Kết quả | Điều kiện (gợi ý, chốt ở Study 1) | Ai xử lý |
|---|---|---|---|
| Cấp đơn | **Đủ điều kiện** | Đạt điều kiện nhận; ảnh đạt; thông tin đã xác nhận; rủi ro thấp hoặc không đủ dữ liệu nhưng không có cờ xấu | Khách xác nhận điều khoản, loại trừ, mức khấu trừ → thanh toán → cấp hợp đồng |
| Cấp đơn | **Cần thẩm định** | Rủi ro cao, có tổn thất sẵn đáng kể, thông tin cần kiểm tra thêm | **Người thẩm định** |
| Cấp đơn | **Đề xuất không nhận** | Không đạt điều kiện nhận bảo hiểm | **Người có thẩm quyền** phê duyệt |
| Bồi thường | **Hồ sơ rõ và dưới ngưỡng** | Hợp đồng hiệu lực, thuộc phạm vi, chứng từ khớp, điểm gian lận thấp, số tiền sơ bộ dưới ngưỡng ủy quyền | **Duyệt theo ủy quyền** → thanh toán theo quy định |
| Bồi thường | **Thiếu thông tin / rủi ro / cần hiện trường** | Thiếu chứng từ, điểm gian lận trung bình hoặc cao, tổn thất cần xem trực tiếp, số tiền trên ngưỡng | **Giám định viên** bổ sung, khảo sát, xác minh → vòng ↺ |
| Bồi thường | **Có căn cứ loại trừ** | Ngoài hiệu lực, ngoài phạm vi, vi phạm điều khoản loại trừ | **Người có thẩm quyền** xét từ chối, thông báo lý do |

**Nếu giảng viên hỏi "AI nằm ở đâu trong nhánh D?":** hệ chuyên gia và hệ gợi ý dựa trên tri thức thuộc nhánh AI biểu tượng (symbolic AI). D là hệ lai, dùng điểm rủi ro từ học máy, đồng thời đảm bảo quyết định minh bạch, kiểm toán được, và luôn để quyết định bất lợi cho người có thẩm quyền.

---

## 3. Ví dụ: một hợp đồng đi qua hai luồng

Đây là tình huống minh họa, không phải dữ liệu thật.

**Lúc mua:**
- **M1:** khách nhập nhu cầu (thường đỗ ngoài trời, khu vực hay ngập, muốn sửa ở gara chính hãng) và **đồng ý xử lý dữ liệu**.
- **M2–M3 (B):** đọc giấy đăng ký, đối chiếu với thông tin đã nhập, xe đạt điều kiện cơ bản. Khách **xác nhận**, sửa 1 trường đọc sai.
- **M4–M5 (A):** đủ 6 góc, ảnh đạt; phát hiện **vết xước nhẹ ở cửa sau phải** → ghi nhận tổn thất có sẵn, lưu **ảnh mốc kèm thời điểm chụp**.
- **M6 (C):** khách mới, **không đủ dữ liệu** để chấm điểm → trả cờ "không đủ dữ liệu".
- **M7 (D):** đủ điều kiện. Đề xuất quyền lợi gồm **không khấu hao phụ tùng thay mới, sửa ở gara chính hãng, thủy kích**, đề xuất **mức khấu trừ** phù hợp, tính phí theo biểu phí, kèm lý do từng điều khoản. Vết xước ở cửa sau phải được ghi là loại trừ.
- Khách xem và xác nhận điều khoản, loại trừ, mức khấu trừ → thanh toán bằng ví → **cấp hợp đồng**.

**Bốn tháng sau khi bồi thường:**
- **B1–B2:** khách thông báo sự cố (thời gian, địa điểm, mô tả va chạm), tải ảnh tổn thất và báo giá sửa chữa, **chưa có biên bản**.
- **B3:** hợp đồng còn hiệu lực; đèn pha và cửa sau đều thuộc phạm vi quyền lợi.
- **B4a (A), chạy song song với B4b:** đèn pha vỡ là tổn thất **mới**; vết ở cửa sau phải **trùng tổn thất có sẵn** trong ảnh mốc.
- **B4b (B):** báo giá có 2 hạng mục, đơn giá trong khung tham chiếu; thiếu biên bản.
- **B5 (C):** điểm gian lận ở mức trung bình (có hạng mục trùng tổn thất có sẵn, thiếu chứng từ).
- **B6 (D):** tổn thất hợp lệ **chỉ gồm đèn pha** (cửa sau bị loại vì trùng tổn thất có sẵn), không trừ khấu hao theo điều khoản đã mua, trừ mức khấu trừ, chưa có phần đã thanh toán. Hồ sơ thiếu biên bản và có điểm trung bình → **"Thiếu thông tin / rủi ro"**.
- **Vòng ↺:** giám định viên yêu cầu bổ sung biên bản và ảnh cận cảnh đèn pha; kết quả giám định quay về B3 và B6.
- **B6 lần 2:** hồ sơ rõ, số tiền dưới ngưỡng → **duyệt theo ủy quyền** → thanh toán. Thông báo cho khách ghi rõ lý do hạng mục cửa sau không được bồi thường.

Ví dụ này cho thấy **giá trị của việc nối hai luồng**: không có ảnh mốc kèm thời điểm chụp thì hạng mục cửa sau rất khó bị loại có căn cứ.

---

## 4. Ma trận: nhánh nào đáp ứng phần nào của tên đề tài

● đáp ứng chính, ○ đáp ứng phụ

| | AI-Driven | Motor Insurance | **Underwriting** | Claim Verification | Fraud Detection | E-Wallet Platform |
|---|---|---|---|---|---|---|
| **A** | ● Computer vision | ● Xe, tổn thất | ● Giám định từ xa, ảnh mốc | ● So với ảnh mốc | ○ Tổn thất có sẵn | ● Ảnh khách tự chụp |
| **B** | ● OCR | ● Giấy tờ xe | ○ Đối chiếu, khách xác nhận | ● Chứng từ, báo giá | ○ Chứng từ không khớp | ○ Không có bản gốc, có eKYC |
| **C** | ● Học máy | ○ | ● Rủi ro cấp đơn (nếu đủ dữ liệu) | ○ | ● Điểm gian lận | ● Lịch sử giao dịch ví |
| **D** | ○ Luật + kết hợp học máy | ● Quy tắc sản phẩm | ● Điều kiện, gói, khấu trừ, phí | ● Kiểm tra hợp đồng, số tiền sơ bộ | ○ Báo giá nâng khống, bồi thường trùng | ● Mua, chi trả trên ví; phê duyệt theo thẩm quyền |

Cột **Underwriting** có cả bốn nhánh đóng góp, nên việc thêm chữ *Underwriting* vào tên nhóm là hợp lý về mặt "khái quát hóa tối thiểu".

---

## 5. Dữ liệu trao đổi giữa các nhánh (API contract)

| Luồng | Bước | Từ → Đến | Dữ liệu |
|---|---|---|---|
| Mua | M1 | App → Nền tảng | `{nhu cầu, thông tin xe khai}`, `bản ghi đồng ý {phạm vi, thời điểm}` |
| Mua | M3 | B → khách → C, D | `{biển số, số khung, hãng, đời, năm sản xuất}`, `cờ điều kiện cơ bản`, `[trường khách đã sửa]` |
| Mua | M5 | A → C, D, Hợp đồng | `cờ chất lượng ảnh`, `[tổn thất có sẵn]`, `{mã ảnh mốc, thời điểm chụp}` |
| Mua | M6 | C → D | `điểm rủi ro cấp đơn + [lý do]` hoặc `cờ không đủ dữ liệu` |
| Mua | M7 | D → Hợp đồng / luồng phê duyệt | `kết quả {đủ điều kiện, cần thẩm định, đề xuất không nhận}`, `quyền lợi/gói`, `mức khấu trừ`, `phí`, `[loại trừ]`, `[luật đã kích hoạt]` |
| Cầu nối | — | Hợp đồng → B3, B6 | `{thông tin hợp đồng, điều khoản/loại trừ, mức khấu trừ, giới hạn trách nhiệm, ảnh mốc + thời điểm chụp, lịch sử giao dịch}` |
| Bồi thường | B1–B2 | App → Nền tảng | `{thời gian, địa điểm, mô tả sự cố}`, `[ảnh tổn thất]`, `[chứng từ]` |
| Bồi thường | B3 | Nền tảng + D → A, B, D | `hiệu lực`, `{quyền lợi, loại trừ, mức khấu trừ áp dụng}` |
| Bồi thường | B4a | A → C, D | `[{bộ phận, loại, mức độ, mới hay có sẵn}]` |
| Bồi thường | B4b | B → C, D | `cờ không khớp`, `[hạng mục báo giá, đơn giá]` |
| Bồi thường | B5 | C → D | `điểm gian lận + [lý do]` |
| Bồi thường | B6 | D → luồng phê duyệt | `{tổn thất hợp lệ, giới hạn trách nhiệm, mức khấu trừ, phần đã thanh toán, số tiền sơ bộ}`, `kết quả {rõ và dưới ngưỡng, thiếu thông tin/rủi ro, có căn cứ loại trừ}`, `[luật đã kích hoạt]` |
| Bồi thường | ↺ | Giám định viên → B3, B6 | `[hồ sơ bổ sung]`, `kết quả giám định` |

---

## 6. Đóng góp riêng của từng nhánh (giả thuyết, cần kiểm chứng)

- **A:** một mô hình phục vụ **hai mục đích**: giám định từ xa lúc mua và đánh giá tổn thất lúc bồi thường; so sánh với ảnh mốc có **thời điểm chụp**.
- **B:** OCR giấy tờ xe tiếng Việt có **bước khách xác nhận** lúc mua, và đối chiếu chứng từ, báo giá lúc bồi thường.
- **C:** cùng một khung đặc trưng (có lịch sử giao dịch ví) cho cả **rủi ro cấp đơn** và **rủi ro gian lận**; xử lý trường hợp **không đủ dữ liệu**; so sánh GLM với GBM; kiểm tra công bằng.
- **D:** bộ máy quyết định **cấu hình được** cho:
  - đề xuất gói và mức khấu trừ dựa trên tri thức và rủi ro;
  - kiểm tra hợp đồng;
  - tính **số tiền sơ bộ theo 4 thành phần**;
  - **phân luồng theo thẩm quyền**.

  Mọi quyết định đều giải thích được.

---

# Phần III – Công nghệ cần tìm hiểu từ bài báo

★ = cốt lõi, ○ = mở rộng, **[UW]** = phần cho underwriting, **[MỚI]** = thêm theo sơ đồ 18/11.

Khi đọc mỗi bài, ghi lại: **phương pháp, dữ liệu, chỉ số đo, kết quả, hạn chế** (các cột của bảng so sánh ở mục 2.6).

## Nhánh A: Giám định xe / Đánh giá tổn thất

| Mức | Công nghệ | Cần tìm hiểu gì |
|---|---|---|
| ★ | Phát hiện và phân vùng tổn thất | YOLO v8/v11 và YOLO-seg; Faster R-CNN, Mask R-CNN; DETR, RT-DETR; backbone CNN so với ViT/Swin; xử lý vết xước nhỏ, bề mặt phản chiếu |
| ★ | Phân vùng bộ phận xe | Gán tổn thất vào bộ phận để tính tổn thất hợp lệ |
| ★ | Ước lượng mức độ tổn thất | Phân loại mức độ, tỷ lệ diện tích tổn thất |
| ★ | Học với ít dữ liệu | Học chuyển giao, tăng cường dữ liệu, SAM hỗ trợ gán nhãn |
| ★ **[UW]** | **Giám định từ xa và hướng dẫn chụp** | Phân loại góc chụp, kiểm tra ảnh mờ hoặc thiếu sáng, kiểm tra đủ bộ 4–8 ảnh; nhận diện xe có trong ảnh hay không |
| ★ **[UW]** | **So sánh ảnh mốc và ảnh claim** | Căn chỉnh ảnh, so khớp đặc trưng, phát hiện thay đổi, mạng Siamese; dùng **thời điểm chụp** làm bằng chứng |
| ○ | VLM cho giám định | GPT-4o, Gemini, Qwen-VL; hạn chế khi định vị vết hỏng nhỏ, nên kết hợp mô hình phân vùng |
| ○ | Nén mô hình chạy trên điện thoại | Lượng tử hóa, ONNX, TFLite |

**Dữ liệu:** CarDD, VehiDE. **Chỉ số đo:** mAP@50, mAP@50-95, IoU, độ chính xác phân loại góc chụp và chất lượng ảnh, thời gian suy luận.

## Nhánh B: Giấy tờ

| Mức | Công nghệ | Cần tìm hiểu gì |
|---|---|---|
| ★ | Tiền xử lý ảnh giấy tờ | Phát hiện mép, nắn phối cảnh, chỉnh nghiêng, khử lóa, đánh giá chất lượng ảnh |
| ★ | OCR hai giai đoạn | DBNet, CRAFT, rồi CRNN-CTC, VietOCR, SVTR, PARSeq; PaddleOCR, Tesseract; tiếng Việt có dấu |
| ★ | Nhận dạng biển số | Biển 1 dòng và 2 dòng của Việt Nam |
| ★ | Trích xuất thông tin chính | Mẫu cố định kết hợp biểu thức chính quy; LayoutLMv3, LiLT; Donut; VLM trả kết quả có cấu trúc |
| ★ | Đối chiếu và xác minh | Chuẩn hóa tiếng Việt, so khớp gần đúng, kiểm tra định dạng biển số và VIN, đối chiếu thông tin khách nhập và eKYC |
| ★ **[UW]** | **Tự điền biểu mẫu từ giấy tờ** | Ánh xạ trường trích xuất vào form mua bảo hiểm, xử lý trường thiếu |
| ★ **[MỚI]** | **Khách xác nhận kết quả OCR** (human-in-the-loop) | Hiển thị độ tin cậy từng trường, cho khách sửa, ghi lại trường đã sửa để cải tiến mô hình |
| ★ **[MỚI]** | **Đọc chứng từ bồi thường** | Biên bản sự cố, báo giá sửa chữa (bảng hạng mục và đơn giá) |
| ○ | Phân loại loại giấy tờ | Đăng ký, đăng kiểm, bằng lái, biên bản, báo giá |
| ○ | Phát hiện giấy tờ bị chỉnh sửa | Chữ hoặc số bị sửa trên ảnh |

**Dữ liệu:** biển số Việt Nam (Roboflow), MC-OCR 2021, giấy tờ và biên bản mẫu tự tạo. **Chỉ số đo:** CER, WER, độ chính xác theo từng trường, độ chính xác biển số, tỷ lệ tự điền đúng, **tỷ lệ khách phải sửa**.

## Nhánh C: Chấm điểm rủi ro

| Mức | Công nghệ | Cần tìm hiểu gì |
|---|---|---|
| ★ | Học có giám sát trên dữ liệu bảng | Hồi quy logistic (mốc so sánh), Random Forest, XGBoost, LightGBM, CatBoost; MLP, TabNet |
| ★ | Dữ liệu mất cân bằng | SMOTE/ADASYN, giảm mẫu, trọng số lớp, focal loss, học có tính chi phí, chọn ngưỡng |
| ★ | Thiết kế đặc trưng | Đặc trưng thời gian (từ ngày hiệu lực đến sự cố), tần suất claim, **lịch sử giao dịch ví**, thời gian và địa điểm sự cố |
| ★ | Giải thích mô hình | SHAP, LIME, lý do dạng mã |
| ★ | Phân tích ảnh để phát hiện gian lận | EXIF, pHash/dHash, tìm ảnh gần trùng (FAISS) |
| ★ **[UW]** | **Mô hình tần suất và mức độ claim** | GLM Poisson (tần suất), Gamma (mức độ), Tweedie; xử lý thời gian hiệu lực (exposure); so sánh GLM với GBM. Sách gợi ý: Ohlsson & Johansson, *Non-Life Insurance Pricing with GLMs*; Wüthrich & Merz, *Statistical Foundations of Actuarial Learning* |
| ★ **[UW]** | **Phân loại khả năng phát sinh claim** | Bài toán kiểu Porto Seguro; đo bằng Gini, ROC-AUC; độ hiệu chỉnh xác suất |
| ★ **[UW]** | **Công bằng trong định giá** | Định giá không phân biệt đối xử; không dùng thuộc tính nhạy cảm và các biến đại diện cho chúng |
| ★ **[MỚI]** | **Chấm điểm khi thiếu dữ liệu** (cold start) | Khi nào coi là "đủ dữ liệu"; trả cờ không đủ dữ liệu thay vì điểm kém tin cậy; dùng đặc trưng xe thay cho lịch sử khách |
| ○ **[UW]** | Dữ liệu thay thế | Hành vi ví làm tín hiệu rủi ro; sự đồng ý và quyền riêng tư |
| ○ | Ảnh chỉnh sửa hoặc ảnh do AI tạo | Copy-move, splicing; ảnh tổn thất do AI tạo sinh |
| ○ | Phát hiện bất thường không cần nhãn | Isolation Forest, autoencoder, LOF |
| ○ | Phân tích đồ thị | Phát hiện cộng đồng, GCN, GraphSAGE |
| ○ | Sinh dữ liệu giả lập | CTGAN, SDV |

**Phương pháp đánh giá:** chia dữ liệu theo thời gian để tránh rò rỉ; trôi khái niệm (concept drift).

**Dữ liệu:** Kaggle Vehicle Claim Fraud; **[UW]** freMTPL2, Porto Seguro; dữ liệu giả lập.

**Chỉ số đo:**
- Gian lận: Precision, Recall, F1, PR-AUC, Precision@k.
- **[UW]** Cấp đơn: Poisson deviance, Gini, ROC-AUC, độ hiệu chỉnh xác suất, **tỷ lệ hồ sơ đủ dữ liệu để chấm**.

## Nhánh D: Quyết định (luật + gợi ý)

| Mức | Công nghệ | Cần tìm hiểu gì |
|---|---|---|
| ★ | Hệ chuyên gia, luật sản xuất | Suy diễn tiến và lùi, thuật toán Rete |
| ★ | Bảng quyết định, chuẩn DMN | Hit policy, ngôn ngữ FEEL |
| ★ | Công cụ quản lý luật (BRMS) | Drools, Camunda DMN, OpenL Tablets, thư viện rule Python, luật trong file cấu hình |
| ★ | Nghiệp vụ bồi thường tự động | Auto-adjudication, straight-through processing, triage, human-in-the-loop |
| ★ | Kết hợp luật và học máy | Điểm học máy làm điều kiện trong luật; xử lý khi C trả cờ không đủ dữ liệu; tối ưu ngưỡng bằng mô phỏng |
| ★ | Giải thích và kiểm toán | Nhật ký quyết định, truy vết luật, thông báo lý do cho khách |
| ★ **[UW]** | **Hệ gợi ý dựa trên tri thức và ràng buộc** | Mô hình hóa nhu cầu khách thành ràng buộc, chọn quyền lợi/gói và **mức khấu trừ** thỏa ràng buộc, giải thích lý do. Bài tổng quan gợi ý: Felfernig & Burke (2008) về constraint-based recommender |
| ★ **[UW]** | **Gợi ý sản phẩm bảo hiểm** | Collaborative filtering, content-based, hybrid, next-best-offer; vì sao bảo hiểm có dữ liệu thưa |
| ★ **[UW]** | **Quy tắc nhận bảo hiểm và tính phí theo biểu phí** | Điều kiện nhận, chuyển thẩm định, đề xuất không nhận; ghi loại trừ tổn thất có sẵn; tra biểu phí theo gói và mức khấu trừ |
| ★ **[MỚI]** | **Kiểm tra hiệu lực và phạm vi hợp đồng** (coverage verification) | Hiệu lực theo thời điểm sự cố; ánh xạ hạng mục tổn thất sang quyền lợi và loại trừ |
| ★ **[MỚI]** | **Tính số tiền bồi thường sơ bộ** | Tổn thất hợp lệ, giới hạn trách nhiệm, mức khấu trừ, phần đã thanh toán; thứ tự áp dụng; khấu hao theo điều khoản |
| ★ **[MỚI]** | **Phân cấp ủy quyền và luồng phê duyệt** | Ngưỡng "dưới ngưỡng", duyệt theo ủy quyền, trình người có thẩm quyền; four-eyes principle (hai người duyệt) |
| ★ **[MỚI]** | **Điều phối quy trình có vòng lặp** | BPMN, Camunda, máy trạng thái cho vòng bổ sung hồ sơ / kết quả giám định |
| ○ **[UW]** | Gợi ý bằng học máy làm đối chứng | Phân loại đa nhãn bằng GBM (như các đội thắng giải Zimnat dùng CatBoost/LightGBM); đánh giá Hit@k |
| ○ **[UW]** | Gợi ý giải thích được, tư vấn phù hợp | Explainable recommendation; yêu cầu tư vấn sản phẩm phù hợp với khách |
| ○ | Kiểm chứng bộ luật | Xung đột, trùng lặp, bỏ sót |
| ○ | Ước lượng chi phí sửa chữa bằng học máy | Mô hình hồi quy làm đối chứng |
| ○ | LLM chuyển điều khoản thành luật | Chỉ nêu ở phần hướng phát triển |

**Dữ liệu:** **[UW]** Zimnat (đánh giá offline mô hình gợi ý); danh mục quyền lợi/gói, mức khấu trừ, biểu phí giả định, bảng giá, ngưỡng ủy quyền và bộ luật tự xây; hồ sơ giả lập.

**Chỉ số đo:**
- **[UW]** Đề xuất gói: tỷ lệ khớp gói và mức khấu trừ chuyên gia chọn, Hit@k, điểm phù hợp, SUS, thời gian hoàn tất mua.
- **[UW]** Nhận bảo hiểm: Cohen's kappa so với người thẩm định.
- Bồi thường: mức khớp quyết định, MAE số tiền sơ bộ theo từng thành phần, tỷ lệ hồ sơ "rõ và dưới ngưỡng", số vòng bổ sung, thời gian xử lý.

## Phần chung (trưởng nhóm)

| Chủ đề | Cần tìm hiểu gì |
|---|---|
| Insurtech, bảo hiểm nhúng | Bán bảo hiểm qua nền tảng số và ví; cá nhân hóa sản phẩm trên kênh số; **[MỚI]** thông báo sự cố trực tuyến (FNOL) |
| Kiến trúc | Service hoặc module; REST API; xử lý bất đồng bộ cho tác vụ ảnh; gọi song song A và B; phục vụ mô hình; Docker; **hai luồng dùng chung các service và kho dữ liệu hợp đồng** |
| Quản trị AI và dữ liệu | **[MỚI]** Quản lý sự đồng ý (consent management); ẩn danh hóa; quyết định bất lợi trình người có thẩm quyền; thông báo lý do; công bằng trong định giá và tư vấn |
| Phương pháp đánh giá | Design Science, SUS, judgment study, thiết kế nghiên cứu với người dùng (đối chứng có và không có đề xuất) |

---

## Nguồn dữ liệu đã kiểm tra

- CarDD: https://cardd-ustc.github.io
- VehiDE: https://doaj.org/article/6e0eb600059440b390431a42dfe8d138
- MC-OCR 2021: https://people.cs.umu.se/sonvx/files/MCOCR_Preprint.pdf
- freMTPL2freq (OpenML): https://api.openml.org/d/41214 và https://api.openml.org/d/43593
- freMTPL (CASdatasets): https://dutangc.github.io/CASdatasets/reference/freMTPL.html
- Porto Seguro (OpenML): https://api.openml.org/d/42206
- Zimnat Insurance Recommendation Challenge: https://zindi.africa/competitions/zimnat-insurance-recommendation-challenge
