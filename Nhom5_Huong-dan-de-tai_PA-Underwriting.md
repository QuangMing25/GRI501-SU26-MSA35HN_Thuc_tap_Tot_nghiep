# Hướng dẫn làm đề tài nhóm 5 – Phương án CÓ đề xuất gói

**AI-Driven Motor Insurance Underwriting, Claim Verification and Fraud Detection on an E-Wallet Platform**

- **Môn:** GRI501 – Thực tập tốt nghiệp (MSA35HN). Giảng viên: Mr. Le Minh Duc.
- **Nhóm 5:** Ta Quang Minh (trưởng nhóm), Pham Duc Binh, Nguyen Minh Chau, An Ngoc Quang.
- **Phạm vi:** bảo hiểm vật chất ô tô bán qua app ví điện tử, bao phủ **cả khâu cấp đơn** (đánh giá rủi ro, đề xuất gói) **và khâu bồi thường**.
- **Trạng thái:** **PHƯƠNG ÁN NHÓM ĐÃ CHỌN** (03/11/2026), tổ chức nhánh theo **Cách 1** (4 nhánh theo công nghệ, mỗi nhánh phục vụ cả hai khâu).
- **Phương án còn lại** (không làm đề xuất gói): `Nhom5_Huong-dan-de-tai.md` trong cùng thư mục.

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

- [Phần 0 – Tổ chức lại 4 nhánh](#phần-0--tổ-chức-lại-4-nhánh)
- [Phần I – Lộ trình làm đề tài](#phần-i--lộ-trình-làm-đề-tài)
- [Phần II – Bốn nhánh phục vụ đề tài như thế nào](#phần-ii--bốn-nhánh-phục-vụ-đề-tài-như-thế-nào)
- [Phần III – Công nghệ cần tìm hiểu từ bài báo](#phần-iii--công-nghệ-cần-tìm-hiểu-từ-bài-báo)

---

# Phần 0 – Tổ chức lại 4 nhánh

Nhóm có 4 người nhưng đề tài thêm một mảng lớn (underwriting). Có hai cách tổ chức:

**Cách 1 (khuyến nghị): 4 nhánh theo công nghệ, mỗi nhánh phục vụ cả hai khâu**

| Nhánh | Khâu cấp đơn (Underwriting) | Khâu bồi thường (Claim) |
|---|---|---|
| **A – Ảnh xe** | Tự giám định xe bằng ảnh khi mua; ghi nhận tổn thất có sẵn | Đánh giá tổn thất; so với ảnh lúc mua |
| **B – Giấy tờ** | Đọc giấy đăng ký xe để tự điền thông tin, kiểm tra điều kiện nhận bảo hiểm | Xác minh giấy tờ, đọc báo giá gara |
| **C – Chấm điểm rủi ro** | Điểm rủi ro của xe và khách (khả năng phát sinh claim) | Điểm rủi ro gian lận |
| **D – Bộ máy quyết định** | Quyết định nhận bảo hiểm và **đề xuất gói** (điều khoản bổ sung, mức khấu trừ) | Định giá và quyết định bồi thường |

Ưu điểm của cách này:
- Mỗi người giữ **một mảng công nghệ** xuyên suốt, nên phần tổng quan tài liệu không bị tản mát.
- Cả 4 nhánh đều đóng góp vào chữ *Underwriting*, đúng quy tắc "khái quát hóa tối thiểu" của WS 2.2.

**Cách 2: thêm nhánh E (Underwriting và đề xuất gói), gộp C với D**

Nhánh E rõ người chịu trách nhiệm hơn. Đổi lại, nhánh gộp "chấm điểm gian lận + quyết định bồi thường" sẽ rất nặng cho một người, và nhóm phải viết lại phân công. Không khuyến nghị.

**File này viết theo Cách 1.**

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

| Nhánh | Đề tài cá nhân (Individual topic) | Domains |
|---|---|---|
| **A** | Develop a computer-vision-based tool to automate remote vehicle inspection at policy purchase and damage assessment at claim for motor insurance on an e-wallet platform | Computer Vision – Motor Insurance |
| **B** | Develop an OCR-based tool to automate vehicle document capture for underwriting and document verification for claims in motor insurance on an e-wallet platform | OCR / Document AI – Motor Insurance |
| **C** | Develop a machine-learning-based risk scoring tool to support underwriting risk assessment and claim fraud detection for motor insurance on an e-wallet platform | Machine Learning – Insurance Risk & Fraud |
| **D** | Develop a rule-based decision engine to automate insurance package recommendation and claim settlement decisions for motor insurance on an e-wallet platform | Rule-based Systems, Recommender Systems – Underwriting & Claims |

- Gợi ý: trưởng nhóm nhận **D**, vì nhánh này ghép kết quả của A, B, C ở cả hai khâu. D là nhánh nặng nhất, nên các thành viên khác cần chia bớt phần viết chung của trưởng nhóm (xem Bước 5).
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
   3.1 Solution Description (Purchase Flow and Claim Flow)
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

**Từ khóa gợi ý** (dòng có **[UW]** là phần mới cho underwriting):

| Nhánh | Từ khóa Google Scholar |
|---|---|
| Chung (mục 2.1) | `"motor insurance" claims process automation`, `"embedded insurance" OR "e-wallet" insurance`, `"auto insurance fraud" types`, **[UW]** `"insurance underwriting" automation machine learning`, **[UW]** `"digital insurance distribution" personalization` |
| A | `"car damage detection" deep learning`, `"vehicle damage assessment" insurance`, `CarDD`, `VehiDE`, **[UW]** `"remote vehicle inspection" insurance`, **[UW]** `"vehicle condition assessment" images` |
| B | `"license plate recognition" Vietnamese`, `"key information extraction" documents`, `OCR insurance claim documents`, **[UW]** `"vehicle registration" OCR`, **[UW]** `"automatic form filling" document AI` |
| C | `"insurance claim fraud detection" machine learning`, `"auto insurance fraud" imbalanced`, `explainable fraud detection SHAP`, **[UW]** `"claim frequency" GLM Poisson motor insurance`, **[UW]** `"insurance pricing" gradient boosting`, **[UW]** `"discrimination-free" OR fairness insurance pricing` |
| D | `"claims adjudication" automation rules`, `"straight-through processing" insurance`, `"decision model and notation"`, **[UW]** `"insurance product recommendation"`, **[UW]** `"knowledge-based" OR "constraint-based" recommender system`, **[UW]** `"next best offer" insurance` |

Gợi ý: mỗi nhánh khoảng **10–12 bài cốt lõi**, chia đều cho hai khâu. Môn học không quy định con số.

---

## Bước 4: Nội dung từng mục

### 1.1 Problem Description: 4 đoạn, mỗi nhận định đều có trích dẫn

1. **Bối cảnh:** bảo hiểm vật chất ô tô bán trực tuyến qua ví điện tử. Khách tự mua, không có tư vấn viên và không có giám định viên kiểm tra xe. Khi có tổn thất, khách cũng báo và nộp hồ sơ trên app.
2. **Vấn đề ở khâu cấp đơn:**
   - Khách khó hiểu các điều khoản bổ sung, dễ chọn gói **không phù hợp**. Mua thiếu thì bị từ chối bồi thường hoặc tranh chấp; mua thừa thì tốn phí.
   - Không kiểm tra xe khi cấp đơn, dẫn tới rủi ro nhận bảo hiểm cho xe đã hỏng.
   - Gói bán đồng loạt, chưa tận dụng dữ liệu để cá nhân hóa theo rủi ro.
3. **Vấn đề ở khâu bồi thường:** thẩm định ảnh và giấy tờ thủ công chậm, thiếu nhất quán; các kiểu gian lận riêng của kênh trực tuyến (bảng dưới).
4. **Khoảng trống nghiên cứu** (giả thuyết, phải kiểm chứng ở vòng 1):
   - Underwriting và bồi thường thường được nghiên cứu **tách rời**; ít nghiên cứu dùng dữ liệu lúc cấp đơn (ảnh, giấy tờ) để hỗ trợ bồi thường.
   - Gợi ý sản phẩm bảo hiểm phần lớn dựa trên lịch sử mua (collaborative filtering), ít nghiên cứu kết hợp **luật nghiệp vụ, nhu cầu khách và điểm rủi ro** cho bảo hiểm xe trên ví điện tử.
   - Thiếu khả năng giải thích cho cả gói được đề xuất lẫn quyết định bồi thường.

   Đoạn này kết thúc bằng tính cấp thiết, có số liệu kèm trích dẫn.

**Các rủi ro và kiểu gian lận theo khâu** (dùng cho 1.1 và làm kịch bản kiểm thử):

| Khâu | Rủi ro / gian lận | Dấu hiệu nhận biết | Nhánh xử lý |
|---|---|---|---|
| Cấp đơn | Mua bảo hiểm cho xe đã hỏng | Ảnh tự giám định có vết hỏng; ảnh thiếu góc | A, D |
| Cấp đơn | Khai sai thông tin xe (năm sản xuất, mục đích sử dụng, giá trị) | Thông tin khai khác giấy đăng ký xe | B, C |
| Cấp đơn | Chọn gói không phù hợp với nhu cầu và rủi ro | Xe hay đỗ ngoài đường, vùng ngập nhưng không mua điều khoản thủy kích… | D |
| Bồi thường | Dùng lại ảnh cũ hoặc ảnh xe khác | Ảnh trùng; biển số trong ảnh khác hợp đồng | B, C |
| Bồi thường | Tổn thất có từ trước | Tổn thất đã có trong ảnh lúc mua; claim ngay sau ngày hiệu lực | A, C |
| Bồi thường | Người lái hoặc xe không đủ điều kiện | Bằng lái hết hạn hoặc sai hạng; xe hết hạn đăng kiểm | B, D |
| Bồi thường | Nâng khống báo giá sửa chữa | Báo giá vượt bảng giá tham chiếu | D |
| Bồi thường | Claim lặp lại, đường dây gian lận | Từ 2 claim trong 12 tháng; dùng chung thiết bị hoặc tài khoản ví | C |

### 1.2 Mục tiêu và câu hỏi nghiên cứu (đoạn tiếng Anh dán thẳng vào bài)

**Main objective:** *To develop and evaluate, within 12 weeks, a prototype AI-driven platform that supports both the purchase flow (remote vehicle inspection, risk assessment and insurance package recommendation) and the claim flow (claim verification and fraud detection) of motor physical damage insurance sold through an e-wallet application.*

- **O1:** *To review and compare existing approaches to motor insurance underwriting, product recommendation, claim verification and fraud detection (weeks 1–2).*
- **O2:** *To design and implement a prototype integrating four modules (vehicle image analysis, document OCR, risk scoring and a rule-based decision engine) across the purchase and claim flows (weeks 3–9).*
- **O3:** *To evaluate the prototype against baselines using quantitative metrics, an expert judgment study and a user study (weeks 10–11).*

- **RQ1** (trả lời ở Ch.2): *What approaches have been proposed for automating motor insurance underwriting (risk assessment and product recommendation), claim verification and fraud detection, and what are their strengths and limitations?*
- **RQ2** (trả lời ở Ch.3): *How can an AI-driven platform that combines vehicle image analysis, document OCR, risk scoring and rule-based decision making be designed and implemented to support both the purchase flow and the claim flow on an e-wallet platform?*
- **RQ3** (trả lời ở **Ch.6**): *To what extent does the platform improve (a) the suitability of recommended packages and the consistency of underwriting decisions, and (b) claim fraud detection performance, processing time and settlement decision consistency, compared with baselines?*

### 1.3 Scope

| Trong phạm vi | Ngoài phạm vi |
|---|---|
| Bảo hiểm vật chất cho **ô tô con cá nhân** | Bảo hiểm TNDS bắt buộc, tai nạn người ngồi trên xe, xe kinh doanh vận tải |
| **Luồng mua:** chụp ảnh tự giám định, đọc giấy đăng ký xe, câu hỏi nhu cầu, điểm rủi ro, đề xuất gói | **Xây dựng biểu phí theo phương pháp định phí bảo hiểm (actuarial)**. Phí lấy từ một biểu phí cho sẵn hoặc giả định |
| Đề xuất trong **danh mục có sẵn**: các điều khoản bổ sung và các mức khấu trừ | Thiết kế sản phẩm bảo hiểm mới |
| **Luồng bồi thường:** tổn thất bộ phận, 4 module, dashboard cho giám định viên | Tổn thất toàn bộ, mất cắp cả xe |
| **Con người duyệt cuối** mọi quyết định từ chối nhận bảo hiểm hoặc từ chối bồi thường | Hệ thống tự động từ chối |
| Dữ liệu công khai, giả lập, hoặc đã ẩn danh hóa **có sự đồng ý** của khách | Dùng thuộc tính nhạy cảm (giới tính…) để định giá hay đề xuất; dữ liệu tài chính ngoài phạm vi khách đã đồng ý |
| App ví mô phỏng | Tích hợp ví thật, thanh toán thật, hệ thống lõi của công ty bảo hiểm, thiết bị gắn xe (telematics) |

### 1.4 Research Methodology

- **Cách tiếp cận:** Design Science Research, theo quy trình 6 bước của Peffers và cộng sự (2007).
- **Ánh xạ 8 chiến lược của khung ABC:**

| Chiến lược | Áp dụng vào đề tài | Làm được trong 12 tuần? |
|---|---|---|
| Field study | Quan sát quy trình cấp đơn và bồi thường thật | Chỉ khi có quyền tiếp cận |
| Field experiment | Chạy thử đề xuất gói với khách thật trên app | Khó |
| **Experimental simulation** | (a) Người dùng thử mua bảo hiểm trên app mô phỏng, lần có và lần không có đề xuất gói; (b) giám định viên xử lý hồ sơ giả lập | **Chọn (Study 3)** |
| **Laboratory experiment** | Benchmark A, B, C; đánh giá offline bộ đề xuất | **Chọn (Study 2)** |
| **Judgment study** | Phỏng vấn chuyên gia **cấp đơn, sản phẩm và bồi thường** | **Chọn (Study 1)** |
| Sample study | Khảo sát khách mua bảo hiểm qua ví về khó khăn khi chọn gói | Phù hợp hơn ở phương án này; có thể làm kèm Study 1 |
| Formal theory | Phân loại các tín hiệu rủi ro và gian lận từ tài liệu | Làm phụ, đưa vào 2.6 |
| Computer simulation | Mô phỏng danh mục hợp đồng và dòng hồ sơ để thử ngưỡng luật | Làm phụ cho nhánh D |

- **Chuỗi 3 nghiên cứu:**
  - **Study 1 – Judgment study (tuần 1–2):** chuyên gia xác nhận luật đề xuất gói, luật nhận bảo hiểm, tín hiệu gian lận, luật định giá. Có thể kèm khảo sát ngắn với khách.
  - **Study 2 – Laboratory experiment (tuần 10):** đo từng module trên bộ dữ liệu.
  - **Study 3 – Experimental simulation (tuần 11):** khoảng 15–20 người thử luồng mua; 3–5 giám định viên thử luồng bồi thường.

### Chương 2: Background and Related Work

- **2.1 (trưởng nhóm):** sản phẩm bảo hiểm vật chất ô tô (các điều khoản bổ sung, mức khấu trừ); quy trình cấp đơn và bồi thường; kênh bán qua ví điện tử. Phần pháp lý dẫn Luật Kinh doanh bảo hiểm 2022, quy định về tư vấn, bán bảo hiểm và bảo vệ dữ liệu cá nhân (cần kiểm tra văn bản hiện hành).
- **2.2–2.5 (mỗi người một mục):** cùng mạch viết phương pháp → kết quả → hạn chế, chia **hai tiểu mục** cho khâu cấp đơn và khâu bồi thường.
- **2.6 (trưởng nhóm):** TABLE I so sánh các cách tiếp cận, chốt khoảng trống, khớp với 1.1.

### 3.1 Solution Description: hai luồng

**Luồng mua bảo hiểm (Purchase Flow)**
1. Khách chụp giấy đăng ký xe. **B** đọc và tự điền thông tin xe, kiểm tra xe có thuộc diện nhận bảo hiểm không.
2. App hướng dẫn chụp 4–8 góc xe, ảnh số km, số khung. **A** kiểm tra chất lượng ảnh, kiểm tra biển số khớp, ghi nhận tổn thất có sẵn (nếu có).
3. Khách trả lời vài câu hỏi nhu cầu: nơi đỗ xe, vùng hay ngập, có muốn sửa ở gara chính hãng không, ngân sách.
4. **C** tính **điểm rủi ro** của xe và khách: tuổi xe, giá trị xe, mục đích sử dụng, lịch sử claim, tín hiệu từ ví (nếu khách đồng ý).
5. **D** ra **quyết định nhận bảo hiểm** (nhận / chuyển thẩm định viên / đề xuất không nhận) và **đề xuất gói** (điều khoản bổ sung, mức khấu trừ), kèm lý do. Phí tính theo biểu phí cho sẵn.
6. Khách thanh toán bằng ví. **Ảnh tự giám định được lưu làm mốc** để so sánh khi bồi thường.

**Luồng bồi thường (Claim Flow)**
1. Khách báo tổn thất, chụp ảnh và tải giấy tờ lên.
2. **B** đối chiếu giấy tờ với hợp đồng.
3. **A** nhận diện tổn thất, **so với ảnh mốc lúc mua**.
4. **C** chấm điểm gian lận.
5. **D** định giá: chi phí hợp lý − khấu hao − mức khấu trừ, có tính các điều khoản bổ sung đã mua.
6. **D** ra quyết định: tự động duyệt, chuyển giám định viên, hoặc đề xuất từ chối.
7. Dashboard hiển thị kết quả và lý do để giám định viên quyết định cuối.

### 3.2 Software Architecture: vẽ thành Fig. 1

```text
[App ví (mô phỏng)]
   ├─ Luồng mua ──────► [Backend / Orchestrator (API)] ◄────── Luồng bồi thường ─┤
                              ├─► Vehicle Image Service       (A: kiểm tra xe lúc mua / tổn thất lúc claim)
                              ├─► Document OCR Service        (B: đọc giấy tờ lúc mua / xác minh lúc claim)
                              ├─► Risk Scoring Service        (C: rủi ro cấp đơn / rủi ro gian lận)
                              └─► Decision Engine (rules)     (D: nhận bảo hiểm + đề xuất gói / định giá + bồi thường)
                                         └─► [Dashboard cho thẩm định viên và giám định viên]
      Lưu trữ: CSDL (khách, hợp đồng, gói, hồ sơ) + kho lưu file (ảnh mốc lúc mua, ảnh claim, giấy tờ)
      Cấu hình: danh mục điều khoản bổ sung, biểu phí giả định, bảng giá phụ tùng, bộ luật
```

Mỗi service phục vụ cả hai luồng qua **hai nhóm API riêng**. API contract cần chốt sớm vì số luồng gấp đôi phương án kia.

### 3.3 Technology and Tools (ứng viên, phải biện luận ở vòng 3)

| Thành phần | Ứng viên |
|---|---|
| Backend | Python, FastAPI |
| A | Ultralytics YOLO (phát hiện, phân vùng); Mask R-CNN làm đối chứng; mô hình phân loại góc chụp |
| B | PaddleOCR, VietOCR hoặc Tesseract; VLM trích xuất trường có cấu trúc |
| C | **Cấp đơn:** GLM Poisson/Tweedie (statsmodels, scikit-learn), LightGBM. **Gian lận:** XGBoost hoặc LightGBM, imbalanced-learn. **Chung:** SHAP; thư viện kiểm tra công bằng (Fairlearn) |
| D | Bảng quyết định (DMN) hoặc thư viện rule Python cho cả luật đề xuất gói và luật bồi thường; mô hình gợi ý bằng học máy làm đối chứng (không bắt buộc) |
| Dữ liệu và hạ tầng | PostgreSQL, kho lưu file tương thích S3, Docker, GitHub, GPU của Colab hoặc Kaggle |
| Giao diện | React hoặc Flutter web cho app mô phỏng; Streamlit cho dashboard |

### 4.2 Expected Schedule: 12 tuần

| Tuần | Công việc | Mốc |
|---|---|---|
| 1–2 | Tổng quan tài liệu, Study 1 (chuyên gia cấp đơn và bồi thường), xin quyền dùng dữ liệu | M1: chốt yêu cầu, danh mục gói, bộ luật ban đầu |
| 3–4 | Chuẩn bị dữ liệu (gán nhãn, giả lập hợp đồng và hồ sơ), thiết kế kiến trúc và API của hai luồng | M2: thiết kế xong |
| 5–7 | Phát triển **luồng mua** và **luồng bồi thường** song song (mỗi nhánh làm cả hai) | |
| 8 | Ghép nối | M3: demo đầu tiên **cả hai luồng** |
| 9 | Kiểm thử hệ thống, chuẩn bị nghiên cứu với người dùng | |
| 10–11 | Study 2 và Study 3 | M4: có kết quả đánh giá |
| 12 | Viết luận văn, hoàn thiện mã nguồn | M5: nộp bài |

Nếu chậm tiến độ, ưu tiên **luồng bồi thường hoàn chỉnh** và **luồng mua tối giản** (đề xuất gói bằng luật, không làm mô hình gợi ý bằng học máy).

### 4.3 Feasibility: rủi ro và dữ liệu

| Rủi ro | Cách xử lý |
|---|---|
| **Không có dữ liệu cấp đơn và mua gói của Việt Nam hay của ví điện tử** | Dùng các bộ nước ngoài (bảng dưới) để kiểm chứng phương pháp; dùng dữ liệu giả lập để chạy luồng trên prototype |
| Phạm vi rộng, khối lượng tăng | Áp thứ tự ưu tiên ở 4.2; chốt API sớm; demo tích hợp ở tuần 8 |
| Công bằng và quy định trong định giá, tư vấn | Không dùng thuộc tính nhạy cảm; đề xuất phải kèm lý do; con người duyệt các quyết định bất lợi |
| Thiếu người tham gia Study 3 | Tuyển 15–20 người dùng thử và 3–5 chuyên gia ngay từ tuần 1 |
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
| D | Không có bộ công khai cho luật gói và luật bồi thường | — | Tự xây danh mục gói, biểu phí giả định, bảng giá; kiểm chứng bằng Study 1 |

### 5. Expected Results

- Prototype gồm app mô phỏng (luồng mua và luồng bồi thường) và dashboard cho thẩm định viên, giám định viên.
- 4 module phục vụ cả hai luồng.
- Danh mục gói và bộ luật đề xuất, nhận bảo hiểm, định giá, bồi thường có tài liệu mô tả.
- Mô hình rủi ro cấp đơn và mô hình gian lận kèm báo cáo đánh giá.
- Bộ dữ liệu: ảnh gán nhãn bổ sung, hợp đồng và hồ sơ giả lập.
- Mã nguồn trên GitHub.

### 6. Evaluation Plan

| Câu hỏi / module | Chỉ số đo | Dữ liệu | So với |
|---|---|---|---|
| RQ1 | Bảng so sánh theo tiêu chí | Tài liệu | — |
| RQ2 | Chức năng chạy đúng; kiểm thử đầu-cuối **cả hai luồng** theo kịch bản ở bảng 1.1 | Dữ liệu giả lập | — |
| RQ3a – A (lúc mua) | Độ chính xác phân loại góc chụp và chất lượng ảnh; khả năng phát hiện tổn thất có sẵn | Ảnh tự thu, VehiDE | Kiểm tra thủ công |
| RQ3a – B (lúc mua) | Độ chính xác theo từng trường của giấy đăng ký; tỷ lệ tự điền đúng | Giấy tờ mẫu | Nhập tay |
| RQ3a – C (cấp đơn) | ROC-AUC / Gini (Porto Seguro); Poisson deviance và độ hiệu chỉnh (calibration) (freMTPL2) | Bộ công khai | GLM so với GBM |
| RQ3a – D (đề xuất gói) | Tỷ lệ gói đề xuất khớp với gói chuyên gia chọn; Hit@k (Zimnat, nếu làm học máy); điểm phù hợp do chuyên gia chấm; thời gian hoàn tất mua; SUS | Study 1, Study 3, Zimnat | Không có đề xuất (khách tự chọn) |
| RQ3a – D (nhận bảo hiểm) | Mức khớp với quyết định của thẩm định viên (Cohen's kappa) | Hồ sơ giả lập | Thẩm định thủ công |
| RQ3b – A, B, C, D (bồi thường) | Như phương án không đề xuất gói: mAP, CER và độ chính xác theo trường, Precision/Recall/F1/PR-AUC, mức khớp quyết định, MAE số tiền, tỷ lệ tự động duyệt | CarDD/VehiDE, MC-OCR, Kaggle, giả lập | Xử lý thủ công hoặc chỉ dùng luật |
| Công bằng | So sánh kết quả đề xuất và điểm rủi ro giữa các nhóm khách; xác nhận không dùng thuộc tính nhạy cảm | Dữ liệu giả lập | — |

**6.4 Threats to validity:** dữ liệu cấp đơn là của nước ngoài và thuộc loại bảo hiểm khác (TNDS); dùng nhiều dữ liệu giả lập; số người tham gia ít; người thử không phải khách thật.

---

## Bước 5: Phân công

| Người | Phụ trách viết |
|---|---|
| **Trưởng nhóm (D)** | 1.1–1.4, 2.5, 2.6, khung chung 3.1–3.2, Chương 4, biên tập cuối |
| **C** | 2.4, phần C trong 3.1/3.3/6; **thêm mục 2.1** (sản phẩm và quy trình cấp đơn), vì gần với mảng rủi ro |
| **A, B** | 2.2, 2.3, phần của nhánh mình trong 3.1/3.3/6; **thêm khung chung Chương 6** (A) và **thiết kế Study 3 với người dùng** (B) để giảm tải cho trưởng nhóm |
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
9. Giải pháp: hai luồng và kiến trúc.
10. Kế hoạch đánh giá.
11. Gantt và rủi ro (nhấn mạnh thứ tự ưu tiên).
12. Kết quả dự kiến, hỏi đáp.

---

## Việc cần làm ngay

1. **Hỏi giảng viên** xem phạm vi có underwriting có quá rộng không, trước khi đổi tên trong registry.
2. Cập nhật tên đề tài nhóm và 4 đề tài cá nhân.
3. Gửi yêu cầu dùng CarDD; tải VehiDE, freMTPL2, Porto Seguro, Zimnat, Kaggle fraud.
4. Dán khung đề mục mới vào Google Doc.
5. Chia từ khóa (gồm cả từ khóa **[UW]**) để bắt đầu tổng quan tài liệu vòng 1.

---

# Phần II – Bốn nhánh phục vụ đề tài như thế nào

## 1. Tách tên đề tài thành các thành phần

Tên đề tài *AI-Driven Motor Insurance **Underwriting**, Claim Verification and Fraud Detection on an E-Wallet Platform* có 6 cam kết. Hệ thống phải trả lời **5 câu hỏi** ở hai khâu:

**Khâu cấp đơn (Underwriting):**
1. **Có nên nhận bảo hiểm chiếc xe này, và rủi ro ra sao?** Do C (điểm rủi ro) và D (quyết định) trả lời, dựa trên dữ liệu từ A và B.
2. **Gói nào phù hợp với khách?** Do D (đề xuất gói) trả lời, dựa trên rủi ro từ C và nhu cầu của khách.

**Khâu bồi thường:**
3. **Hồ sơ có thật và đúng không?** Claim Verification, do A và B.
4. **Có dấu hiệu gian lận không?** Fraud Detection, do C, có thêm tín hiệu từ A và B.
5. **Bồi thường bao nhiêu, quyết định ra sao?** Do D.

```text
LUỒNG MUA:     Giấy đăng ký ─► [B] ─┐
               Ảnh xe ─────► [A] ───┼─► [C] Rủi ro cấp đơn ─► [D] Nhận bảo hiểm + Đề xuất gói ─► Thanh toán bằng ví
               Câu hỏi nhu cầu ─────┴──────────────────────────► ↑                                    │
                                                                                          Ảnh mốc + gói đã mua
                                                                                                      ▼
LUỒNG BỒI THƯỜNG: Ảnh tổn thất ─► [A] (so với ảnh mốc) ─┐
                  Giấy tờ ──────► [B] ──────────────────┼─► [C] Rủi ro gian lận ─► [D] Định giá + Quyết định ─► Chi trả vào ví / Giám định viên
```

**Điểm then chốt:** hai luồng **nối với nhau** qua ảnh mốc và gói đã mua. Đây là lý do nên ghép underwriting và bồi thường trong cùng một đề tài.

---

## 2. Chi tiết từng nhánh

### Nhánh A: Phân tích ảnh xe (Computer Vision)

| | **Khâu cấp đơn** | **Khâu bồi thường** |
|---|---|---|
| **Câu hỏi** | Xe trong ảnh có đúng là xe được bảo hiểm, đủ góc, và có tổn thất sẵn không? | Xe hỏng gì, ở đâu, mức độ ra sao, và có phải tổn thất mới không? |
| **Đầu vào** | 4–8 ảnh các góc, ảnh số km, ảnh số khung | Ảnh tổn thất, ảnh mốc lúc mua |
| **Đầu ra** | Cờ ảnh đạt hoặc chưa đạt (mờ, thiếu góc); danh sách tổn thất có sẵn; **ảnh mốc** | Danh sách bộ phận, loại tổn thất, mức độ; cờ tổn thất có từ trước |
| **Phục vụ tên đề tài** | *Underwriting*: thay **giám định xe trực tiếp trước khi cấp đơn** | *Claim Verification*: xác minh tổn thất. *Fraud Detection*: tổn thất có từ trước |
| **Chuyển cho** | D (ghi tổn thất có sẵn vào hợp đồng, hoặc chuyển thẩm định viên); C (đặc trưng tình trạng xe) | D (định giá); C (cờ bất thường) |

### Nhánh B: Giấy tờ (OCR / Document AI)

| | **Khâu cấp đơn** | **Khâu bồi thường** |
|---|---|---|
| **Câu hỏi** | Thông tin khách khai có khớp giấy đăng ký xe không? Xe có thuộc diện nhận bảo hiểm không? | Giấy tờ có hợp lệ và khớp hợp đồng không? |
| **Đầu vào** | Giấy đăng ký xe, giấy đăng kiểm | Đăng ký xe, đăng kiểm, bằng lái, báo giá gara, ảnh biển số |
| **Đầu ra** | Thông tin xe **tự điền** (biển số, số khung, hãng, đời, năm sản xuất); cờ khai sai | Các trường trích xuất; kết quả đối chiếu; hạng mục và giá trong báo giá |
| **Phục vụ tên đề tài** | *Underwriting*: thông tin xe chính xác để đánh giá rủi ro, định phí; ngăn khai sai | *Claim Verification* (cốt lõi). *Fraud Detection*: xe khác, người lái không đủ điều kiện |
| **Chuyển cho** | C (đặc trưng xe); D (điều kiện nhận bảo hiểm) | D (điều khoản loại trừ, định giá); C (cờ không khớp) |

### Nhánh C: Chấm điểm rủi ro (Machine Learning)

| | **Khâu cấp đơn** | **Khâu bồi thường** |
|---|---|---|
| **Câu hỏi** | Xe và khách này có khả năng phát sinh claim cao không? | Hồ sơ này có rủi ro gian lận cao không? |
| **Đầu vào** | Đặc trưng xe (tuổi, giá trị, mục đích sử dụng), lịch sử claim, câu trả lời nhu cầu, tín hiệu ví (nếu khách đồng ý), kết quả từ A và B | Lịch sử claim, thời điểm tai nạn và báo tổn thất, dữ liệu ẩn trong ảnh, tín hiệu ví, cờ từ A và B |
| **Đầu ra** | **Điểm rủi ro cấp đơn** kèm lý do | **Điểm gian lận** kèm lý do |
| **Phục vụ tên đề tài** | *Underwriting*: cơ sở định lượng cho việc nhận bảo hiểm và đề xuất gói | *Fraud Detection* (cốt lõi) |
| **Kỹ thuật chung** | Học máy trên dữ liệu bảng, xử lý dữ liệu mất cân bằng, giải thích bằng SHAP: **cùng một bộ kỹ năng** cho hai bài toán | |
| **Chuyển cho** | D | D |

### Nhánh D: Bộ máy quyết định (Rule-based Decision Engine + Recommendation)

| | **Khâu cấp đơn** | **Khâu bồi thường** |
|---|---|---|
| **Câu hỏi** | Nhận bảo hiểm không? Gói nào và mức khấu trừ nào phù hợp? | Bồi thường bao nhiêu? Tự duyệt, chuyển người hay đề xuất từ chối? |
| **Đầu vào** | Điểm rủi ro (C), thông tin xe (B), tổn thất có sẵn (A), nhu cầu khách, danh mục gói, biểu phí | Kết quả A, B, C; gói đã mua; bảng giá; quy tắc sản phẩm |
| **Đầu ra** | Quyết định nhận bảo hiểm; **gói đề xuất kèm lý do** (ví dụ "xe hay đỗ ngoài trời ở vùng ngập → nên mua điều khoản thủy kích") | Số tiền đề xuất; quyết định 3 mức; danh sách luật đã kích hoạt |
| **Phục vụ tên đề tài** | *Underwriting* (cốt lõi): chọn gói phù hợp giúp giảm tranh chấp khi bồi thường | *Claim Verification* (áp điều kiện bảo hiểm); *Fraud Detection* (báo giá nâng khống) |

**Vì sao đề xuất gói dùng luật kết hợp rủi ro, thay vì chỉ dùng học máy:**
1. Mỗi khách chỉ mua rất ít gói, nên dữ liệu lịch sử mua quá thưa cho các phương pháp gợi ý kiểu collaborative filtering.
2. Gợi ý phải **giải thích được**, vì đây là tư vấn sản phẩm tài chính.
3. Kiến thức sản phẩm (điều khoản nào phù hợp với rủi ro nào) nằm ở chuyên gia, nên **hệ gợi ý dựa trên tri thức** (knowledge-based recommender) là lựa chọn tự nhiên.

Mô hình gợi ý bằng học máy (thử trên Zimnat) chỉ dùng để **so sánh**.

**Phân tầng quyết định:**

| Khâu | Điều kiện | Quyết định |
|---|---|---|
| Cấp đơn | Rủi ro thấp, ảnh đạt, giấy tờ khớp | **Nhận bảo hiểm**, đề xuất gói |
| Cấp đơn | Rủi ro cao, có tổn thất sẵn, hoặc thông tin không khớp | **Chuyển thẩm định viên** |
| Bồi thường | Rủi ro thấp + số tiền nhỏ + giấy tờ khớp | **Tự động duyệt** |
| Bồi thường | Rủi ro trung bình hoặc số tiền lớn | **Chuyển giám định viên** |
| Bồi thường | Vi phạm điều khoản loại trừ | **Đề xuất từ chối**, người duyệt cuối |

**Nếu giảng viên hỏi "AI nằm ở đâu trong nhánh D?":** hệ chuyên gia và hệ gợi ý dựa trên tri thức thuộc nhánh AI biểu tượng (symbolic AI). D là hệ lai, dùng điểm rủi ro từ học máy, đồng thời đảm bảo quyết định minh bạch và kiểm toán được.

---

## 3. Ví dụ: một hợp đồng đi qua hai luồng

Đây là tình huống minh họa, không phải dữ liệu thật.

**Lúc mua:** khách mua cho xe 2 năm tuổi, khai thường đỗ ngoài trời ở khu vực hay ngập, muốn sửa ở gara chính hãng.
- **B:** đọc giấy đăng ký, tự điền biển số, hãng, đời xe; thông tin khớp.
- **A:** đủ 6 góc; phát hiện **vết xước nhẹ ở cửa sau phải** → ghi nhận là tổn thất có sẵn.
- **C:** điểm rủi ro cấp đơn ở mức trung bình (đỗ ngoài trời, vùng ngập).
- **D:** nhận bảo hiểm; đề xuất gói gồm **không khấu hao phụ tùng thay mới, sửa ở gara chính hãng, thủy kích**, kèm lý do từng điều khoản; vết xước ở cửa sau phải được ghi là loại trừ.

**Bốn tháng sau khi bồi thường:** khách báo móp cửa sau phải và vỡ đèn pha.
- **A:** đèn pha vỡ là tổn thất mới; **vết ở cửa sau phải trùng với tổn thất có sẵn lúc mua**.
- **B:** giấy tờ khớp, báo giá có 2 hạng mục.
- **C:** điểm gian lận ở mức trung bình (có một hạng mục trùng tổn thất có sẵn).
- **D:** **chỉ bồi thường đèn pha**, theo điều khoản không khấu hao đã mua. Hạng mục cửa sau bị loại theo dữ liệu lúc mua. Hồ sơ được chuyển giám định viên xác nhận phần bị loại.

Ví dụ này cho thấy **giá trị của việc nối hai luồng**: không có ảnh mốc lúc mua thì hạng mục cửa sau rất khó bị phát hiện.

---

## 4. Ma trận: nhánh nào đáp ứng phần nào của tên đề tài

● đáp ứng chính, ○ đáp ứng phụ

| | AI-Driven | Motor Insurance | **Underwriting** | Claim Verification | Fraud Detection | E-Wallet Platform |
|---|---|---|---|---|---|---|
| **A** | ● Computer vision | ● Xe, tổn thất | ● Giám định từ xa lúc mua | ● Xác minh tổn thất | ○ Tổn thất có sẵn | ● Ảnh khách tự chụp |
| **B** | ● OCR | ● Giấy tờ xe | ○ Tự điền, kiểm tra thông tin khai | ● Xác minh giấy tờ | ○ Xe khác, người lái không đủ điều kiện | ○ Không có bản gốc, có eKYC |
| **C** | ● Học máy | ○ | ● Điểm rủi ro cấp đơn | ○ | ● Điểm gian lận | ● Dữ liệu ví |
| **D** | ○ Luật + kết hợp học máy | ● Quy tắc sản phẩm | ● Nhận bảo hiểm, đề xuất gói | ● Áp điều kiện bảo hiểm | ○ Báo giá nâng khống | ● Mua và chi trả ngay trên ví |

Cột **Underwriting** có cả bốn nhánh đóng góp, nên việc thêm chữ *Underwriting* vào tên nhóm là hợp lý về mặt "khái quát hóa tối thiểu". Điều kiện là đề tài cá nhân của **cả 4 người** đều phải có phần cấp đơn.

---

## 5. Dữ liệu trao đổi giữa các nhánh (API contract)

| Luồng | Từ → Đến | Dữ liệu |
|---|---|---|
| Mua | B → C, D | `{biển số, số khung, hãng, đời, năm sản xuất}`, `cờ khai sai` |
| Mua | A → C, D | `cờ ảnh đạt`, `[tổn thất có sẵn]`, `mã ảnh mốc` |
| Mua | C → D | `điểm rủi ro cấp đơn`, `[lý do]` |
| Mua | D → Hợp đồng | `quyết định`, `gói đã chọn`, `mức khấu trừ`, `[loại trừ tổn thất có sẵn]` |
| Bồi thường | A → C, D | `[{bộ phận, loại, mức độ, mới hay có sẵn}]` |
| Bồi thường | B → C, D | `cờ không khớp`, `hiệu lực bằng lái, đăng kiểm`, `[hạng mục báo giá]` |
| Bồi thường | C → D | `điểm gian lận`, `[lý do]` |

---

## 6. Đóng góp riêng của từng nhánh (giả thuyết, cần kiểm chứng)

- **A:** một mô hình phục vụ **hai mục đích**: giám định từ xa lúc mua và nhận diện tổn thất lúc bồi thường; so sánh với ảnh mốc.
- **B:** OCR giấy tờ xe tiếng Việt, vừa **tự điền** lúc mua vừa **đối chiếu** lúc bồi thường.
- **C:** cùng một khung đặc trưng (có dữ liệu ví) cho cả **rủi ro cấp đơn** và **rủi ro gian lận**; so sánh GLM với GBM; kiểm tra công bằng.
- **D:** bộ máy quyết định **cấu hình được** cho cả **đề xuất gói** dựa trên tri thức và rủi ro, lẫn **quyết định bồi thường**, mọi quyết định đều giải thích được.

---

# Phần III – Công nghệ cần tìm hiểu từ bài báo

★ = cốt lõi, ○ = mở rộng, **[UW]** = phần mới cho underwriting.

Khi đọc mỗi bài, ghi lại: **phương pháp, dữ liệu, chỉ số đo, kết quả, hạn chế** (các cột của bảng so sánh ở mục 2.6).

## Nhánh A: Phân tích ảnh xe

| Mức | Công nghệ | Cần tìm hiểu gì |
|---|---|---|
| ★ | Phát hiện và phân vùng tổn thất | YOLO v8/v11 và YOLO-seg; Faster R-CNN, Mask R-CNN; DETR, RT-DETR; backbone CNN so với ViT/Swin; xử lý vết xước nhỏ, bề mặt phản chiếu |
| ★ | Phân vùng bộ phận xe | Gán tổn thất vào bộ phận để định giá |
| ★ | Ước lượng mức độ tổn thất | Phân loại mức độ, tỷ lệ diện tích tổn thất |
| ★ | Học với ít dữ liệu | Học chuyển giao, tăng cường dữ liệu, SAM hỗ trợ gán nhãn |
| ★ **[UW]** | **Giám định từ xa và hướng dẫn chụp** | Phân loại góc chụp, kiểm tra ảnh mờ hoặc thiếu sáng, kiểm tra đủ bộ ảnh; nhận diện xe có trong ảnh hay không |
| ★ **[UW]** | **So sánh ảnh mốc và ảnh claim** | Căn chỉnh ảnh, so khớp đặc trưng, phát hiện thay đổi, mạng Siamese |
| ○ | VLM cho giám định | GPT-4o, Gemini, Qwen-VL; hạn chế khi định vị vết hỏng nhỏ, nên kết hợp mô hình phân vùng |
| ○ | Nén mô hình chạy trên điện thoại | Lượng tử hóa, ONNX, TFLite |

**Dữ liệu:** CarDD, VehiDE. **Chỉ số đo:** mAP@50, mAP@50-95, IoU, độ chính xác phân loại góc chụp, thời gian suy luận.

## Nhánh B: Giấy tờ

| Mức | Công nghệ | Cần tìm hiểu gì |
|---|---|---|
| ★ | Tiền xử lý ảnh giấy tờ | Phát hiện mép, nắn phối cảnh, chỉnh nghiêng, khử lóa, đánh giá chất lượng ảnh |
| ★ | OCR hai giai đoạn | DBNet, CRAFT, rồi CRNN-CTC, VietOCR, SVTR, PARSeq; PaddleOCR, Tesseract; tiếng Việt có dấu |
| ★ | Nhận dạng biển số | Biển 1 dòng và 2 dòng của Việt Nam |
| ★ | Trích xuất thông tin chính | Mẫu cố định kết hợp biểu thức chính quy; LayoutLMv3, LiLT; Donut; VLM trả kết quả có cấu trúc |
| ★ | Đối chiếu và xác minh | Chuẩn hóa tiếng Việt, so khớp gần đúng, kiểm tra định dạng biển số và VIN, đối chiếu eKYC |
| ★ **[UW]** | **Tự điền biểu mẫu từ giấy tờ** | Ánh xạ trường trích xuất vào form mua bảo hiểm, xử lý trường thiếu, cho khách xác nhận lại |
| ○ | Phân loại loại giấy tờ | Đăng ký, đăng kiểm, bằng lái, báo giá |
| ○ | Trích xuất bảng | Hạng mục và đơn giá trong báo giá gara |
| ○ | Phát hiện giấy tờ bị chỉnh sửa | Chữ hoặc số bị sửa trên ảnh |

**Dữ liệu:** biển số Việt Nam (Roboflow), MC-OCR 2021, giấy tờ mẫu tự tạo. **Chỉ số đo:** CER, WER, độ chính xác theo từng trường, độ chính xác biển số, tỷ lệ tự điền đúng.

## Nhánh C: Chấm điểm rủi ro

| Mức | Công nghệ | Cần tìm hiểu gì |
|---|---|---|
| ★ | Học có giám sát trên dữ liệu bảng | Hồi quy logistic (mốc so sánh), Random Forest, XGBoost, LightGBM, CatBoost; MLP, TabNet |
| ★ | Dữ liệu mất cân bằng | SMOTE/ADASYN, giảm mẫu, trọng số lớp, focal loss, học có tính chi phí, chọn ngưỡng |
| ★ | Thiết kế đặc trưng | Đặc trưng thời gian, tần suất claim, **đặc trưng từ ví** |
| ★ | Giải thích mô hình | SHAP, LIME, lý do dạng mã |
| ★ | Phân tích ảnh để phát hiện gian lận | EXIF, pHash/dHash, tìm ảnh gần trùng (FAISS) |
| ★ **[UW]** | **Mô hình tần suất và mức độ claim** | GLM Poisson (tần suất), Gamma (mức độ), Tweedie; xử lý thời gian hiệu lực (exposure); so sánh GLM với GBM. Sách gợi ý: Ohlsson & Johansson, *Non-Life Insurance Pricing with GLMs*; Wüthrich & Merz, *Statistical Foundations of Actuarial Learning* |
| ★ **[UW]** | **Phân loại khả năng phát sinh claim** | Bài toán kiểu Porto Seguro; đo bằng Gini, ROC-AUC; độ hiệu chỉnh xác suất |
| ★ **[UW]** | **Công bằng trong định giá** | Định giá không phân biệt đối xử (ví dụ hướng "discrimination-free insurance pricing"); không dùng thuộc tính nhạy cảm và các biến đại diện cho chúng |
| ○ **[UW]** | **Dữ liệu thay thế** (alternative data) | Dùng hành vi ví làm tín hiệu rủi ro; vấn đề đồng ý và quyền riêng tư |
| ○ | Ảnh chỉnh sửa hoặc ảnh do AI tạo | Copy-move, splicing; phát hiện ảnh tổn thất do AI tạo sinh |
| ○ | Phát hiện bất thường không cần nhãn | Isolation Forest, autoencoder, LOF |
| ○ | Phân tích đồ thị | Phát hiện cộng đồng, GCN, GraphSAGE |
| ○ | Sinh dữ liệu giả lập | CTGAN, SDV |

**Phương pháp đánh giá:** chia dữ liệu theo thời gian để tránh rò rỉ; trôi khái niệm (concept drift).

**Dữ liệu:** Kaggle Vehicle Claim Fraud; **[UW]** freMTPL2, Porto Seguro; dữ liệu giả lập.

**Chỉ số đo:**
- Gian lận: Precision, Recall, F1, PR-AUC, Precision@k.
- **[UW]** Cấp đơn: Poisson deviance, Gini, ROC-AUC, độ hiệu chỉnh xác suất.

## Nhánh D: Bộ máy quyết định và đề xuất gói

| Mức | Công nghệ | Cần tìm hiểu gì |
|---|---|---|
| ★ | Hệ chuyên gia, luật sản xuất | Suy diễn tiến và lùi, thuật toán Rete |
| ★ | Bảng quyết định, chuẩn DMN | Hit policy, ngôn ngữ FEEL |
| ★ | Công cụ quản lý luật (BRMS) | Drools, Camunda DMN, OpenL Tablets, thư viện rule Python, luật trong file cấu hình |
| ★ | Nghiệp vụ bồi thường tự động | Auto-adjudication, straight-through processing, triage, human-in-the-loop; logic định giá |
| ★ | Kết hợp luật và học máy | Điểm học máy làm điều kiện trong luật; rút luật từ mô hình; tối ưu ngưỡng bằng mô phỏng |
| ★ | Giải thích và kiểm toán | Nhật ký quyết định, truy vết luật |
| ★ **[UW]** | **Hệ gợi ý dựa trên tri thức và ràng buộc** (knowledge-based / constraint-based recommender) | Mô hình hóa nhu cầu khách thành ràng buộc, chọn gói thỏa ràng buộc, giải thích lý do gợi ý. Bài tổng quan gợi ý: Felfernig & Burke (2008) về constraint-based recommender |
| ★ **[UW]** | **Gợi ý sản phẩm bảo hiểm** | Tổng quan các hướng: collaborative filtering, content-based, hybrid, next-best-offer; vì sao bảo hiểm có dữ liệu thưa |
| ★ **[UW]** | **Quy tắc nhận bảo hiểm** (underwriting rules) | Điều kiện nhận, chuyển thẩm định, từ chối; ghi nhận loại trừ tổn thất có sẵn |
| ○ **[UW]** | **Gợi ý bằng học máy làm đối chứng** | Phân loại đa nhãn bằng GBM (như các đội thắng giải Zimnat dùng CatBoost/LightGBM); đánh giá Hit@k |
| ○ **[UW]** | **Gợi ý giải thích được, tư vấn phù hợp** | Explainable recommendation; yêu cầu tư vấn sản phẩm phù hợp với khách |
| ○ | Kiểm chứng bộ luật | Xung đột, trùng lặp, bỏ sót |
| ○ | Điều phối quy trình | BPMN, Camunda, máy trạng thái |
| ○ | Ước lượng chi phí sửa chữa bằng học máy | Mô hình hồi quy làm đối chứng |
| ○ | LLM chuyển điều khoản thành luật | Chỉ nêu ở phần hướng phát triển |

**Dữ liệu:** **[UW]** Zimnat (đánh giá offline mô hình gợi ý); danh mục gói và bộ luật tự xây; hồ sơ giả lập.

**Chỉ số đo:**
- **[UW]** Đề xuất gói: tỷ lệ khớp gói chuyên gia chọn, Hit@k, điểm phù hợp, SUS, thời gian hoàn tất mua.
- **[UW]** Nhận bảo hiểm: Cohen's kappa so với thẩm định viên.
- Bồi thường: mức khớp quyết định, MAE số tiền, tỷ lệ tự động duyệt, thời gian xử lý.

## Phần chung (trưởng nhóm)

| Chủ đề | Cần tìm hiểu gì |
|---|---|
| Insurtech, bảo hiểm nhúng | Bán bảo hiểm qua nền tảng số và ví; báo tổn thất trực tuyến; **[UW]** cá nhân hóa sản phẩm trên kênh số |
| Kiến trúc | Service hoặc module; REST API; xử lý bất đồng bộ cho tác vụ ảnh; phục vụ mô hình; Docker; **hai luồng dùng chung các service** |
| Quản trị AI và dữ liệu | Ẩn danh hóa, sự đồng ý của khách, con người duyệt quyết định bất lợi, **[UW]** công bằng trong định giá và tư vấn |
| Phương pháp đánh giá | Design Science, SUS, judgment study, **[UW]** thiết kế nghiên cứu với người dùng (đối chứng có và không có đề xuất) |

---

## Nguồn dữ liệu đã kiểm tra

- CarDD: https://cardd-ustc.github.io
- VehiDE: https://doaj.org/article/6e0eb600059440b390431a42dfe8d138
- MC-OCR 2021: https://people.cs.umu.se/sonvx/files/MCOCR_Preprint.pdf
- freMTPL2freq (OpenML): https://api.openml.org/d/41214 và https://api.openml.org/d/43593
- freMTPL (CASdatasets): https://dutangc.github.io/CASdatasets/reference/freMTPL.html
- Porto Seguro (OpenML): https://api.openml.org/d/42206
- Zimnat Insurance Recommendation Challenge: https://zindi.africa/competitions/zimnat-insurance-recommendation-challenge
