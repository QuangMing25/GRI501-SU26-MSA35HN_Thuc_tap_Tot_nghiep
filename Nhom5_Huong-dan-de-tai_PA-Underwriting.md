# Hướng dẫn làm đề tài nhóm 5 – Phương án CÓ đề xuất gói

- **Tên đăng ký (tiếng Anh):** AI-Driven Motor Insurance Underwriting, Claim Verification and Fraud Detection on an E-Wallet Platform
- **Tên trên bìa báo cáo (tiếng Việt):** Ứng dụng AI để xác minh hồ sơ bồi thường và phát hiện gian lận bảo hiểm vật chất ô tô trên ví điện tử. Tên này **thiếu phần cấp đơn**, xem lỗi số 1 ở mục "Lỗi cần sửa trong báo cáo".
- **Môn:** GRI501 – Thực tập tốt nghiệp (MSA35HN). Giảng viên: Mr. Le Minh Duc.
- **Nhóm 5 và phân công nhánh:**
  - A: Phạm Đức Bình
  - B: An Ngọc Quang
  - C: Nguyễn Minh Châu
  - D: Tạ Quang Minh (trưởng nhóm)
- **Phạm vi:** bảo hiểm vật chất ô tô con cá nhân bán qua ứng dụng ví điện tử, gồm **luồng mua (cấp đơn, đề xuất gói)** và **luồng bồi thường**.
- **Trạng thái:** phương án nhóm đã chọn (03/11/2026). Đang ở **Sprint 2 (03/12–08/12/2026)**, hạn nộp **08/12/2026**.

**Nguồn chuẩn.** File này tóm tắt và hướng dẫn. Khi có chỗ khác nhau, ưu tiên theo thứ tự sau:

1. `Flow dich vu.jpg`: luồng nghiệp vụ, là **Hình 1** của báo cáo.
2. `[2.1] Bao cao/GRI501-FA26-MSA35HN_Nhom 5.docx`: báo cáo nhóm (mục tiêu, câu hỏi nghiên cứu, phạm vi, kế hoạch 2 sprint, sản phẩm, đánh giá).
3. Kiến trúc (**Hình 2**):
   - `[2.1] Bao cao/Nhom5_Muc_3.2_Kien-truc-tong-the.docx`: bản mục 3.2 mới hơn bản trong báo cáo chính.
   - `Nhom5_Hinh2_Kien-truc-tong-the.png` và `.drawio`: hình kiến trúc.

**File cũ không còn trong thư mục:**
- `Nhom5_Luong-nghiep-vu_Underwriting.png`: bản vẽ lại Hình 1 ở 3600×2340, còn trên GitHub, commit `9838648`.
- `Phan-cong-tim-hieu-bai-bao_Nhom5.docx`: còn trên GitHub.
- Hai file tóm tắt Session 4.
- File của phương án đã loại.

---

## Lịch sử cập nhật

### 06/12/2026 – đối chiếu với báo cáo nhóm

| # | Nội dung | Bản 18/11 | Theo báo cáo (06/12) |
|---|---|---|---|
| 1 | Kế hoạch | 12 tuần | **2 sprint**, 26/11–08/12/2026, Scrum rút gọn. Prototype đầy đủ hai luồng và Study 3 chuyển sang giai đoạn sau |
| 2 | Ngôn ngữ báo cáo | Có các đoạn tiếng Anh để dán thẳng | **Tiếng Việt**; nhãn "Hình n." và "BẢNG I." |
| 3 | Mục tiêu tổng quát | Phát triển và đánh giá prototype trong 12 tuần | **Đề xuất và thiết kế** giải pháp cho hai luồng; người có thẩm quyền quyết định cuối |
| 4 | Mục tiêu cụ thể | O1–O3 theo tuần | (1) so sánh giải pháp, ít nhất 3 khoảng trống; (2) thiết kế hai luồng, kiến trúc, đặc tả dữ liệu; (3) kế hoạch đánh giá |
| 5 | Câu hỏi nghiên cứu | Bản tiếng Anh | Bản tiếng Việt trong báo cáo (mục 1.2 bên dưới) |
| 6 | Số bước | M1–M7, B1–B6; "lưu hợp đồng" và vòng bổ sung không đánh số | Thêm **M8 – Lưu cùng hợp đồng** và **B7 – Bổ sung hồ sơ / kết quả giám định** |
| 7 | Vòng bổ sung (B7) | Quay về B3 và B6, chưa rõ đi đâu | **Đã chốt** (mục 3.2): hồ sơ, ảnh bổ sung → **B3** (chạy lại A, B, C); kết quả giám định → **thẳng B6** |
| 8 | Kiến trúc | Sơ đồ chữ, hàng đợi cho tác vụ ảnh | **5 tầng**; Docker Compose trên một máy; gọi đồng bộ trong PoC; MLflow, Prometheus/Grafana, OAuth2/JWT; nhật ký quyết định chỉ ghi thêm |
| 9 | Study 1 | 3–5 chuyên gia, tuần 1–2 | **2–3 chuyên gia**, Sprint 1 |
| 10 | Study 2, Study 3 | Tuần 10, 11 | Study 2 tùy chọn trong Sprint 2; Study 3 chỉ **thiết kế** trong Sprint 2, thực hiện giai đoạn sau |
| 11 | Sản phẩm | Prototype đầy đủ | **Bắt buộc:** đề cương, slide, bảng so sánh, biên bản Study 1, thiết kế, bộ luật D v0. **Tùy chọn:** PoC A/B/C, kịch bản Study 3 |
| 12 | Hình | Fig. 1 là ảnh vẽ lại | **Hình 1** = `Flow dich vu.jpg`; **Hình 2** = kiến trúc |
| 13 | Pháp lý | Chưa nêu văn bản cụ thể | Luật Kinh doanh bảo hiểm 08/2022/QH15; Luật Bảo vệ dữ liệu cá nhân 91/2025/QH15; Nghị định 356/2025/NĐ-CP (cần kiểm tra lại) |

### 18/11/2026 – theo `Flow dich vu.jpg`

- **Luồng mua:**
  - Đưa bước đồng ý xử lý dữ liệu lên đầu.
  - Khách xác nhận kết quả OCR.
  - C chỉ chấm điểm khi đủ dữ liệu.
  - D đề xuất cả mức khấu trừ và tính phí.
  - Ba kết quả gắn với người thẩm định và người có thẩm quyền.
- **Luồng bồi thường:**
  - Thêm bước thông báo sự cố và bước kiểm tra hợp đồng.
  - A và B chạy song song.
  - Có vòng bổ sung hồ sơ.
  - Số tiền sơ bộ tính theo 4 thành phần.
  - Ba kết quả gắn với thẩm quyền phê duyệt.

---

## Lỗi cần sửa trong báo cáo (phát hiện khi đối chiếu ngày 06/12)

| # | Vị trí trong báo cáo | Vấn đề | Cách sửa |
|---|---|---|---|
| 1 | Bìa | Tên tiếng Việt chỉ nói "xác minh hồ sơ bồi thường và phát hiện gian lận", không có cấp đơn, đề xuất gói. Trong khi đó tên đăng ký, mục tiêu và phạm vi đều có cả hai luồng | Ví dụ: "Ứng dụng AI trong cấp đơn, xác minh hồ sơ bồi thường và phát hiện gian lận bảo hiểm vật chất ô tô trên ví điện tử" |
| 2 | BẢNG V, dòng B6 | Cột "Thực hiện" ghi "Giải pháp OCR giấy tờ (B)" | Sửa thành "Giải pháp Đưa ra quyết định (D)" |
| 3 | BẢNG V, dòng B3 | Ghi "Nền tảng App / OCR giấy tờ (B)" | Sửa thành "Nền tảng App / Đưa ra quyết định (D)", cho khớp BẢNG VII và mục 3.2 |
| 4 | BẢNG IV, dòng M3 | "Khách xác nhận đã chụp giấy tờ xong" | Sơ đồ và mục 2.3 nói khách **xác nhận hoặc sửa kết quả OCR**. Sửa lại cho đúng |
| 5 | BẢNG VII (báo cáo chính), BẢNG XVI | Ghi "13 bước", nhưng BẢNG IV và V có M1–M8 và B1–B7 | Ghi "13 bước xử lý (M1–M7, B1–B6), cùng bước lưu hợp đồng M8 và vòng bổ sung B7" |
| 6 | BẢNG XII | Mốc tiến độ đặt tên M0–M5, **trùng ký hiệu** với bước M1–M8 của luồng mua | Đổi thành "Mốc 0–5" hoặc "MS0–MS5" |
| 7 | Tham chiếu bảng | Bảng so sánh là **BẢNG III**, nhưng nhiều chỗ gọi "BẢNG V" (gợi ý 2.2, gợi ý 2.6, 6.1, BẢNG XVI). Mục 3.2 trong báo cáo chính gọi "BẢNG IX/X" cho bảng thực tế là VII/VIII. Chương 6 và BẢNG XVI gọi "BẢNG XVIII" cho bảng thực tế là **XVII**. Số bảng nhảy từ XIII sang XV, thiếu XIV | Đánh số lại liên tục, sửa mọi chỗ tham chiếu |
| 8 | Mục 3.2 | Báo cáo chính vẫn là bản nháp, chỗ hình vẫn ghi "[Hình 2 … vẽ trong Sprint 2]" | Ghép nội dung từ `Nhom5_Muc_3.2_Kien-truc-tong-the.docx` và chèn Hình 2 |
| 9 | Mục 3.1.3, "Điểm cần chốt" | Câu hỏi về vòng bổ sung đã được trả lời ở mục 3.2 mới | Ghi quy tắc đã chốt vào 3.1.3, xóa câu hỏi |
| 10 | RQ3 (mục 1.2) | Có ý "(b)" nhưng thiếu "(a)"; RQ1 lặp lại câu "trả lời ở Chương 2" | Thêm "(a)" trước "tính phù hợp của gói đề xuất…"; bỏ câu lặp |
| 11 | Mục tiêu tổng quát | Chưa có mốc thời gian, nên chưa đủ chữ T của SMART | Thêm "trong hai sprint (26/11–08/12/2026)" |
| 12 | Chính tả | "Chẩm điềm rủi ro" (3.1.1, 3.1.3); "giây tờ" (BẢNG V) | "Chấm điểm rủi ro"; "giấy tờ" |
| 13 | Chương 6 | Tiêu đề "6. Evaluation Plan" chưa dịch; "6.4" đang ở kiểu chữ thường | "6. Kế hoạch đánh giá"; đặt 6.4 ở kiểu Heading 2 |
| 14 | Chữ mẫu của template | Còn "(should have some introductory paragraphs here)", các gạch đầu dòng tiếng Anh dưới mỗi mục, "Example (Zotero)", 3 tài liệu mẫu về y tế, mục "Note" | Xóa hết, theo tiêu chí hoàn thành ở mục 4.2 |
| 15 | Hình 1 | Dùng ảnh 1280×720; Session 4 yêu cầu ảnh độ phân giải cao | Có thể thay bằng bản vẽ lại 3600×2340 trên GitHub, nhưng bản đó **chưa có nhãn M8, B7** |

---

## Mục lục

- [Phần 0 – Tổ chức 4 nhánh và quy trình nghiệp vụ chuẩn](#phần-0--tổ-chức-4-nhánh-và-quy-trình-nghiệp-vụ-chuẩn)
- [Phần I – Lộ trình làm đề tài](#phần-i--lộ-trình-làm-đề-tài)
- [Phần II – Bốn nhánh phục vụ đề tài như thế nào](#phần-ii--bốn-nhánh-phục-vụ-đề-tài-như-thế-nào)
- [Phần III – Công nghệ cần tìm hiểu từ bài báo](#phần-iii--công-nghệ-cần-tìm-hiểu-từ-bài-báo)

---

# Phần 0 – Tổ chức 4 nhánh và quy trình nghiệp vụ chuẩn

## 0.1 Tổ chức 4 nhánh

| Nhánh | Người phụ trách | Khâu cấp đơn | Khâu bồi thường |
|---|---|---|---|
| **A – Giám định xe / Đánh giá tổn thất** (Computer Vision) | Phạm Đức Bình | M5: kiểm tra chất lượng ảnh; phát hiện hư hỏng, tổn thất có sẵn; ghi nhận ảnh mốc | B4a: so sánh ảnh tổn thất với ảnh mốc; đánh giá mức độ hư hỏng |
| **B – Giấy tờ** (OCR / Document AI) | An Ngọc Quang | M3: đọc và đối chiếu thông tin xe; kiểm tra điều kiện cơ bản; khách xác nhận | B4b: đọc, trích xuất, đối chiếu chứng từ và báo giá sửa chữa |
| **C – Chấm điểm rủi ro** (Machine Learning) | Nguyễn Minh Châu | M6: điểm rủi ro của xe và khách (**nếu đủ dữ liệu**) | B5: điểm gian lận (bất thường, trùng lặp, không phù hợp…) |
| **D – Quyết định** (luật + gợi ý) | Tạ Quang Minh | M7: điều kiện nhận bảo hiểm; đề xuất quyền lợi/gói và mức khấu trừ; tính phí theo biểu phí có sẵn | B3: luật kiểm tra hợp đồng; B6: đối chiếu quyền lợi/loại trừ, số tiền sơ bộ, phân luồng |

**Các bước nền tảng** do bộ điều phối luồng đảm nhận, trưởng nhóm phụ trách:
- M1, M2, M4: nhập nhu cầu và đồng ý, tải giấy tờ, chụp ảnh.
- M8: lưu hợp đồng.
- B1, B2: thông báo sự cố, tải hồ sơ.
- B7: vòng bổ sung hồ sơ.
- Luồng phê duyệt theo thẩm quyền.

Riêng luật kiểm tra hợp đồng (B3) và ngưỡng ủy quyền nằm trong dịch vụ D.

## 0.2 Quy trình nghiệp vụ chuẩn (theo `Flow dich vu.jpg`, đánh số theo báo cáo)

### Luồng mua bảo hiểm / cấp đơn (BẢNG IV trong báo cáo)

| Bước | Tên bước | Nội dung | Thực hiện |
|---|---|---|---|
| M1 | Nhập nhu cầu / thông tin xe | Khách nhập nhu cầu, thông tin xe và **đồng ý xử lý dữ liệu** theo quy định | Nền tảng |
| M2 | Tải giấy đăng ký xe | Khách tải ảnh giấy đăng ký xe | Nền tảng |
| M3 | OCR giấy tờ | Đọc và đối chiếu thông tin xe, kiểm tra điều kiện cơ bản → **khách xác nhận hoặc sửa kết quả** | **B** |
| M4 | Chụp ảnh xe | 4–8 góc; app hướng dẫn chụp đúng và đủ | Nền tảng |
| M5 | Giám định xe | Kiểm tra chất lượng ảnh; phát hiện hư hỏng, tổn thất có sẵn; ghi nhận ảnh mốc | **A** |
| M6 | Chấm điểm rủi ro | Điểm rủi ro của xe và khách (**nếu đủ dữ liệu**, nếu không thì trả cờ "không đủ dữ liệu") | **C** |
| M7 | Quyết định | Kiểm tra điều kiện nhận; đề xuất quyền lợi/gói và mức khấu trừ; tính phí theo biểu phí có sẵn | **D** |
| M8 | Lưu cùng hợp đồng | Ảnh mốc, thời điểm chụp, hồ sơ, điều khoản, loại trừ, mức khấu trừ | Nền tảng |

**Ba kết quả của M7:**
- **Đủ điều kiện:** khách xem và xác nhận điều khoản, loại trừ, mức khấu trừ → thanh toán → cấp hợp đồng.
- **Cần thẩm định:** chuyển hồ sơ cho **người thẩm định**.
- **Đề xuất không nhận:** **trình người có thẩm quyền** phê duyệt. Hệ thống không tự động từ chối.

### Cầu nối hai luồng – Dữ liệu hợp đồng và ảnh mốc

Kho dữ liệu lưu: thông tin hợp đồng, điều khoản/loại trừ, mức khấu trừ, giới hạn trách nhiệm, ảnh mốc kèm thời điểm chụp, lịch sử giao dịch.
- Ảnh mốc **chỉ ghi một lần, không sửa** sau khi cấp hợp đồng.
- Dữ liệu này được dùng ở các bước **B3, B4a và B6**.

### Luồng bồi thường (BẢNG V trong báo cáo)

| Bước | Tên bước | Nội dung | Thực hiện |
|---|---|---|---|
| B1 | Thông báo sự cố | Thời gian, địa điểm, mô tả sự cố | Nền tảng |
| B2 | Tải hồ sơ bồi thường | Ảnh tổn thất; chứng từ (biên bản, báo giá sửa chữa…) | Nền tảng |
| B3 | Kiểm tra hợp đồng | Hiệu lực hợp đồng; phạm vi bảo hiểm (quyền lợi, loại trừ, mức khấu trừ) | Nền tảng + **D** |
| B4a | Đánh giá tổn thất | So ảnh tổn thất với ảnh mốc cùng góc, đánh giá mức độ hư hỏng | **A** (song song B4b) |
| B4b | Giấy tờ (OCR) | Đọc, trích xuất, đối chiếu chứng từ và báo giá sửa chữa | **B** (song song B4a) |
| B5 | Chấm điểm rủi ro | Điểm gian lận kèm lý do | **C** |
| B6 | Quyết định | Đối chiếu quyền lợi/loại trừ; số tiền bồi thường sơ bộ theo 4 thành phần; phân luồng theo ngưỡng ủy quyền | **D** |
| B7 | Bổ sung hồ sơ / kết quả giám định | Hồ sơ, ảnh bổ sung → quay lại **B3** (chạy lại A, B, C); kết quả giám định → đi **thẳng vào B6** | Nền tảng + giám định viên |

**Ba kết quả của B6:**
- **Hồ sơ rõ và dưới ngưỡng:** **duyệt theo ủy quyền** → thanh toán theo quy định (chi trả qua ví, mô phỏng).
- **Thiếu thông tin / rủi ro / cần hiện trường:** **giám định viên** bổ sung, khảo sát, xác minh → vòng B7.
- **Có căn cứ loại trừ:** **trình người có thẩm quyền** xét từ chối và **thông báo lý do** cho khách.

**Quy ước đếm bước:** "13 bước xử lý" gồm M1–M7 và B1–B6 (B4a, B4b tính là một bước). M8 là bước lưu, B7 là vòng lặp.

### Thuật ngữ thống nhất (theo mục 2.1 của báo cáo)

| Tiếng Việt | Tiếng Anh | Nghĩa |
|---|---|---|
| Người thẩm định | Underwriter | Xét hồ sơ **cấp đơn** cần thẩm định |
| Giám định viên | Claims adjuster | Xét, khảo sát hồ sơ **bồi thường** |
| Người có thẩm quyền | Authorized approver | Phê duyệt quyết định từ chối ở cả hai khâu |
| Duyệt theo ủy quyền | Approval within delegated authority | Duyệt trong hạn mức được phân cấp |
| Giới hạn trách nhiệm | Limit of liability | Mức chi trả tối đa theo hợp đồng |
| Ảnh mốc | Baseline photos | Ảnh tự giám định lúc mua, kèm thời điểm chụp |
| Thông báo sự cố | First notice of loss (FNOL) | Bước mở hồ sơ bồi thường |

---

# Phần I – Lộ trình làm đề tài

## Lịch 2 sprint (mục 4 của báo cáo)

| Sprint | Thời gian | Mục tiêu |
|---|---|---|
| Sprint 1 | Thứ Năm 26/11 – Thứ Tư 02/12/2026 | Nháp Chương 1–2; chốt các điểm mở của sơ đồ; Study 1 (phỏng vấn 2–3 chuyên gia) |
| Sprint 2 | Thứ Năm 03/12 – Thứ Ba 08/12/2026 | Chương 3–6; chuẩn hóa tài liệu tham khảo; slide 10–12 trang; nộp bài |

**Các mốc** (báo cáo đặt tên M0–M5, nên đổi để không trùng ký hiệu bước, xem lỗi số 6):

| Mốc | Ngày | Tiêu chí đạt |
|---|---|---|
| Mốc 0 | 26/11 | Chốt khung đề mục, phân công, mục tiêu Sprint 1 |
| Mốc 1 | 30/11 | Mỗi nhánh có ít nhất 6 bài đã tóm tắt trong Zotero Group; nháp 1.1–1.3 |
| Mốc 2 | 02/12 | Nháp Chương 1–2; chốt điểm mở của sơ đồ; biên bản Study 1 |
| Mốc 3 | 05/12 | Nháp Chương 3, Hình 2, bộ luật D v0 |
| Mốc 4 | 07/12 | Bản đầy đủ và slide; đọc chéo xong |
| Mốc 5 | 08/12 | Nộp bài (cần xác nhận là v1.0 hay v2.0) |

**Tiêu chí hoàn thành mỗi mục:**
- Viết bằng tiếng Việt, thành đoạn văn.
- Mọi nhận định có trích dẫn IEEE chèn qua Zotero Group.
- Không còn chữ nền vàng và khung gợi ý.
- Đã được một thành viên khác đọc chéo.

## Tình trạng báo cáo ngày 06/12

| Mục | Phụ trách | Tình trạng | Việc còn lại |
|---|---|---|---|
| 1.1 | Minh | Có đủ 4 đoạn | Điền 3 chỗ "[cần trích dẫn]" số liệu; xóa chữ mẫu và "Example (Zotero)" |
| 1.2 | Minh | Có mục tiêu và RQ1–RQ3 | Sửa lỗi số 10, 11 |
| 1.3, 1.4 | Minh | Có BẢNG I, BẢNG II | Xóa khung gợi ý |
| 2.1 | Châu | Đoạn mở và dàn ý | Viết thành đoạn văn; kiểm tra Nghị định [5] |
| 2.2 | Bình | Có bản nháp, trích dẫn [6]–[13] | Viết đoạn hạn chế và khoảng trống; thêm 2–3 bài so khớp ảnh mốc, phát hiện thay đổi; bổ sung thông tin cho [6], [9], [10] |
| 2.3 | Quang | Có bản nháp, trích dẫn [22]–[26] | Xóa các dòng dàn ý và chỗ giữ chỗ; thêm dòng B vào BẢNG III |
| 2.4 | Châu | Đoạn mở và dàn ý | Viết đoạn tổng quan cho 2.4.1 và 2.4.2; thêm dòng C vào BẢNG III |
| 2.5 | Minh | Đoạn mở và dàn ý | Viết đoạn tổng quan cho 2.5.1 và 2.5.2; thêm dòng D vào BẢNG III |
| 2.6 | Minh | BẢNG III mới có dòng nhánh A | Điền dòng B, C, D; chốt G1–G3, mỗi khoảng trống có ít nhất 2 nghiên cứu làm căn cứ |
| 3.1 | Cả nhóm | Có BẢNG IV–VI | Sửa lỗi 2–4, 9, 12; điền vai trò B, C, D ở 3.1.1 và 3.1.3 |
| 3.2 | Minh | Bản đầy đủ đang ở file riêng | Ghép vào báo cáo chính (lỗi số 8) |
| 3.3 | Từng nhánh | Có BẢNG IX | Điền cột "Lý do lựa chọn" cho B, C, D |
| 4, 5 | Minh, cả nhóm | Đủ | Sửa lỗi số 6, 7; điền "[số tài liệu tham khảo tối thiểu]" |
| 6 | Bình | Có khung, BẢNG XVII | Sửa lỗi số 13; thêm cách giảm thiểu cho từng mục ở 6.4 |
| Tài liệu tham khảo | Cả nhóm | 26 mục, chưa chèn qua Zotero | Nhập Zotero Group, chèn lại để đánh số theo thứ tự xuất hiện |

---

## Bước 1: Đăng ký đề tài

| Nhánh | Người phụ trách | Đề tài cá nhân (Individual topic) | Domains |
|---|---|---|---|
| **A** | Phạm Đức Bình | Develop a computer-vision-based tool to automate remote vehicle inspection at policy purchase and damage assessment at claim for motor insurance on an e-wallet platform | Computer Vision – Motor Insurance |
| **B** | An Ngọc Quang | Develop an OCR-based tool to automate vehicle document capture for underwriting and document verification for claims in motor insurance on an e-wallet platform | OCR / Document AI – Motor Insurance |
| **C** | Nguyễn Minh Châu | Develop a machine-learning-based risk scoring tool to support underwriting risk assessment and claim fraud detection for motor insurance on an e-wallet platform | Machine Learning – Insurance Risk & Fraud |
| **D** | Tạ Quang Minh | Develop a rule-based decision engine to automate insurance package recommendation and claim settlement decisions for motor insurance on an e-wallet platform | Rule-based Systems, Recommender Systems – Underwriting & Claims |

Tên tiếng Việt trên bìa báo cáo nên phản ánh đủ hai luồng như tên đăng ký (lỗi số 1).

---

## Bước 2: Khung đề mục (theo báo cáo hiện tại)

```text
1. Giới thiệu
   1.1 Mô tả vấn đề
   1.2 Mục tiêu nghiên cứu
   1.3 Phạm vi đề tài                          (BẢNG I)
   1.4 Phương pháp nghiên cứu                  (BẢNG II)
2. Cơ sở lý thuyết và các nghiên cứu liên quan
   2.1 Bảo hiểm vật chất ô tô: cấp đơn và bồi thường trên ví điện tử   (C)
   2.2 Phân tích ảnh xe cho giám định từ xa và đánh giá tổn thất       (A)
   2.3 OCR giấy tờ cho thu thập dữ liệu xe và xác minh hồ sơ           (B)
   2.4 Chấm điểm rủi ro cấp đơn và phát hiện gian lận                  (C)
   2.5 Bộ máy quyết định dựa trên luật và đề xuất sản phẩm             (D)
   2.6 So sánh các cách tiếp cận và khoảng trống nghiên cứu            (BẢNG III)
3. Giải pháp đề xuất
   3.1 Mô tả giải pháp                          (Hình 1)
       3.1.1 Luồng mua bảo hiểm (cấp đơn)       (BẢNG IV)
       3.1.2 Dữ liệu hợp đồng và ảnh mốc
       3.1.3 Luồng bồi thường                   (BẢNG V, BẢNG VI)
   3.2 Kiến trúc phần mềm tổng thể              (Hình 2, BẢNG VII, BẢNG VIII)
   3.3 Công nghệ và công cụ sử dụng             (BẢNG IX)
4. Kế hoạch dự án
   4.1 Các giai đoạn phát triển chính           (BẢNG X)
   4.2 Tiến độ dự kiến                          (BẢNG XI, BẢNG XII)
   4.3 Đánh giá tính khả thi                    (BẢNG XIII, bảng dữ liệu)
5. Kết quả dự kiến                              (bảng sản phẩm)
6. Kế hoạch đánh giá                            (hiện còn ghi "Evaluation Plan")
   6.1 Đánh giá RQ1
   6.2 Đánh giá RQ2
   6.3 Đánh giá RQ3 (cấp đơn và bồi thường)     (bảng chỉ số)
   6.4 Các yếu tố ảnh hưởng đến tính hợp lệ
Tài liệu tham khảo
```

Sau khi đánh số lại liên tục (lỗi số 7):
- Bảng dữ liệu ở mục 4.3 → BẢNG XIV.
- Bảng sản phẩm ở mục 5 → BẢNG XV.
- Bảng chỉ số ở mục 6.3 → BẢNG XVI.

**Quy ước nhãn** (theo Session 4, Việt hóa):
- Bảng: "BẢNG I." chữ in hoa, số La Mã, đặt **trên** bảng.
- Hình: "Hình n." đặt **dưới** hình, viết kiểu câu.

---

## Bước 3: Tổng quan tài liệu

Quy trình theo WS 2.1:
- Tìm trên Google Scholar, chỉ lấy bài **từ 2021 trở lại đây**.
- Duyệt ít nhất 200 kết quả đầu, chỉ đọc Abstract và Conclusion để lọc.
- Tóm tắt mỗi bài theo 5 ý: phương pháp, dữ liệu, chỉ số đo, kết quả, hạn chế.
- Lưu vào collection của nhánh trong Zotero Group. Báo cáo đặt mốc **ít nhất 6 bài mỗi nhánh** trước 30/11.

| Nhánh | Từ khóa Google Scholar |
|---|---|
| Chung (2.1) | `"motor insurance" claims process automation`, `"embedded insurance" OR "e-wallet" insurance`, `"insurance underwriting" automation machine learning`, `"first notice of loss" digital claims`, `"consent management" personal data insurance` |
| A | `"car damage detection" deep learning`, `"vehicle damage assessment" insurance`, `CarDD`, `VehiDE`, `"remote vehicle inspection" insurance`, `change detection Siamese image registration` |
| B | `"license plate recognition" Vietnamese`, `"key information extraction" documents`, `"vehicle registration" OCR`, `"automatic form filling" document AI`, `"human-in-the-loop" OCR verification` |
| C | `"insurance claim fraud detection" machine learning`, `"auto insurance fraud" imbalanced`, `explainable fraud detection SHAP`, `"claim frequency" GLM Poisson motor insurance`, `"discrimination-free" insurance pricing`, `"cold start" risk scoring insurance` |
| D | `"claims adjudication" automation rules`, `"straight-through processing" insurance`, `"decision model and notation"`, `"insurance product recommendation"`, `"constraint-based" recommender system`, `"delegated authority" OR "approval workflow" claims` |

---

## Bước 4: Nội dung từng mục (theo báo cáo)

### 1.1 Mô tả vấn đề

Báo cáo đã có 4 đoạn: bối cảnh (kênh ví điện tử, Luật Kinh doanh bảo hiểm, Luật Bảo vệ dữ liệu cá nhân) → vấn đề ở khâu cấp đơn → vấn đề ở khâu bồi thường → ba giả thuyết khoảng trống G1–G3.
- Mỗi nhận định cần trích dẫn.
- Đoạn cuối kết bằng số liệu về tính cấp thiết.
- Ba chỗ "[cần trích dẫn]" cần số liệu: quy mô thị trường và tỷ trọng kênh số; thời gian xử lý hồ sơ; tỷ lệ hoặc thiệt hại do gian lận.

**Rủi ro và gian lận theo bước** (dùng làm kịch bản kiểm thử ở 6.2):

| Khâu | Rủi ro / gian lận | Dấu hiệu | Bước xử lý |
|---|---|---|---|
| Cấp đơn | Khai sai thông tin xe | Thông tin khai khác giấy đăng ký | M3 (B, khách xác nhận), M6 |
| Cấp đơn | Xe không đủ điều kiện nhận | Loại xe, mục đích sử dụng ngoài phạm vi | M3, M7 |
| Cấp đơn | Mua bảo hiểm cho xe đã hỏng | Ảnh tự giám định có hư hỏng; ảnh thiếu góc | M5, M7 |
| Cấp đơn | Chọn gói không phù hợp | Đỗ ngoài trời ở vùng ngập nhưng không có điều khoản thủy kích… | M7 |
| Bồi thường | Ngoài hiệu lực hoặc ngoài phạm vi hợp đồng | Thời điểm sự cố ngoài thời hạn; hạng mục bị loại trừ | B3 |
| Bồi thường | Dùng lại ảnh cũ hoặc ảnh xe khác | Ảnh trùng; biển số không khớp hợp đồng | B4a, B4b, B5 |
| Bồi thường | Tổn thất có từ trước | Tổn thất đã có trong ảnh mốc; sự cố ngay sau ngày hiệu lực | B4a, B5, B6 |
| Bồi thường | Chứng từ sai, không khớp | Biên bản, báo giá không khớp mô tả sự cố hoặc hợp đồng | B4b, B5 |
| Bồi thường | Nâng khống báo giá | Vượt bảng giá tham chiếu | B4b, B6 |
| Bồi thường | Bồi thường trùng hoặc vượt giới hạn | Hạng mục đã thanh toán; tổng vượt giới hạn trách nhiệm | B6 |
| Bồi thường | Claim lặp lại, đường dây | Từ 2 claim trong 12 tháng; dùng chung thiết bị hoặc tài khoản ví | B5 |

### 1.2 Mục tiêu và câu hỏi nghiên cứu (theo báo cáo)

**Mục tiêu tổng quát:** đề xuất và thiết kế một giải pháp ứng dụng AI cho hai luồng:
- **Luồng mua:** giám định xe từ xa, đánh giá rủi ro, đề xuất quyền lợi/gói và mức khấu trừ.
- **Luồng bồi thường:** kiểm tra hợp đồng, xác minh hồ sơ, phát hiện gian lận, đề xuất số tiền bồi thường sơ bộ.

Áp dụng cho ô tô bán qua ứng dụng ví điện tử. Quyết định cuối cùng do người có thẩm quyền đưa ra. Nên thêm mốc "trong hai sprint (26/11–08/12/2026)" (lỗi số 11).

**Mục tiêu cụ thể:**
1. Đề xuất và so sánh các giải pháp cho hai luồng, tổng hợp thành bảng so sánh, chỉ ra **ít nhất ba khoảng trống nghiên cứu**.
2. Hoàn thành **thiết kế** giải pháp cho hai luồng, kèm kiến trúc phần mềm và đặc tả dữ liệu trao đổi giữa các thành phần.
3. Xây dựng **kế hoạch đánh giá** với chỉ số, dữ liệu và mốc so sánh cụ thể cho từng phần và toàn hệ thống.

**Câu hỏi nghiên cứu:**
- **RQ1 (Chương 2):** Những cách tiếp cận nào đã được đề xuất để tự động hóa khâu cấp đơn (đánh giá rủi ro, đề xuất sản phẩm), xác minh hồ sơ bồi thường và phát hiện gian lận trong bảo hiểm xe cơ giới? Điểm mạnh và hạn chế của chúng là gì?
- **RQ2 (Chương 3):** Giải pháp phân tích ảnh xe, OCR giấy tờ, chấm điểm rủi ro và bộ máy quyết định dựa trên luật cần được thiết kế thế nào để phục vụ cả luồng mua và luồng bồi thường trên ví điện tử, với dữ liệu hợp đồng và ảnh mốc làm cầu nối?
- **RQ3 (Chương 6):** Giải pháp được đánh giá bằng tiêu chí, dữ liệu và cách so sánh nào để chứng minh mức cải thiện về **(a)** tính phù hợp của gói đề xuất và tính nhất quán của quyết định cấp đơn, **(b)** hiệu quả phát hiện gian lận, thời gian xử lý và tính nhất quán của số tiền bồi thường sơ bộ? Kết quả đánh giá sơ bộ ra sao?

### 1.3 Phạm vi (BẢNG I)

| Trong phạm vi | Ngoài phạm vi |
|---|---|
| Bảo hiểm vật chất cho ô tô con cá nhân | TNDS bắt buộc, tai nạn người ngồi trên xe, xe kinh doanh vận tải |
| Luồng mua M1–M8: nhu cầu và đồng ý, giấy đăng ký do khách xác nhận, ảnh tự giám định, điểm rủi ro, quyết định và đề xuất gói | Xây biểu phí bằng phương pháp định phí; phí lấy từ biểu phí cho sẵn hoặc giả định |
| Đề xuất trong danh mục có sẵn: quyền lợi, điều khoản bổ sung, các mức khấu trừ | Thiết kế sản phẩm bảo hiểm mới |
| Luồng bồi thường B1–B7: tổn thất bộ phận, kiểm tra hợp đồng, số tiền sơ bộ, vòng bổ sung hồ sơ | Tổn thất toàn bộ, mất cắp cả xe; giám định hiện trường thực tế (hệ thống chỉ gửi yêu cầu, nhận kết quả) |
| Hồ sơ "rõ và dưới ngưỡng" duyệt theo ủy quyền với ngưỡng cấu hình được | Chính sách phân cấp ủy quyền thật của doanh nghiệp |
| Không nhận bảo hiểm và từ chối bồi thường luôn do người có thẩm quyền quyết định; từ chối phải thông báo lý do | Hệ thống tự động từ chối |
| Dữ liệu công khai, giả lập hoặc đã ẩn danh hóa có sự đồng ý | Thuộc tính nhạy cảm; dữ liệu ngoài phạm vi khách đã đồng ý |
| Ứng dụng ví và thanh toán mô phỏng | Ví thật, thanh toán thật, hệ thống lõi, telematics |
| Hai sprint (26/11–08/12/2026): tổng quan, thiết kế, kế hoạch đánh giá, PoC tùy chọn | Prototype tích hợp đầy đủ hai luồng, nghiên cứu với người dùng (giai đoạn sau) |

### 1.4 Phương pháp nghiên cứu (BẢNG II)

- **Cách tiếp cận:** Design Science Research, 6 hoạt động theo Peffers và cộng sự [3]. Đây là nghiên cứu tìm giải pháp (solution-seeking), nên cần thêm các nghiên cứu tìm tri thức (knowledge-seeking) để đánh giá sản phẩm.
- **Ánh xạ khung ABC** [4], cột cuối theo báo cáo:

| Chiến lược | Áp dụng vào đề tài | Trong 2 sprint |
|---|---|---|
| Field study | Quan sát quy trình cấp đơn và bồi thường thật | Chỉ khi có quyền tiếp cận |
| Field experiment | Chạy thử đề xuất gói với khách thật | Không |
| Experimental simulation | Người dùng thử luồng mua có và không có đề xuất gói; giám định viên xử lý hồ sơ giả lập B1–B7 | **Study 3:** thiết kế ở Sprint 2, thực hiện giai đoạn sau |
| Laboratory experiment | Đánh giá offline A, B, C trên dữ liệu công khai; kiểm thử bộ luật D | **Study 2:** Sprint 2, tùy chọn |
| Judgment study | Phỏng vấn chuyên gia cấp đơn, sản phẩm, bồi thường, người có thẩm quyền | **Study 1:** Sprint 1 |
| Sample study | Khảo sát khách mua bảo hiểm qua ví | Có thể làm kèm Study 1 |
| Formal theory | Phân loại tín hiệu rủi ro và gian lận | Phụ, đưa vào 2.6 |
| Computer simulation | Mô phỏng dòng hồ sơ để thử ngưỡng ủy quyền | Phụ, cho nhánh D |

**Study 1 (2–3 chuyên gia), bộ câu hỏi cần có:**
- Luật nhận bảo hiểm; luật đề xuất gói và mức khấu trừ.
- Luật kiểm tra hợp đồng.
- Tín hiệu gian lận.
- Cách tính số tiền sơ bộ.
- Giá trị ngưỡng ủy quyền.
- Điều kiện "đủ dữ liệu" của C.
- Cách xử lý khi người duyệt không đồng ý với đề xuất của hệ thống.

### Chương 2

- **2.1 (Châu):** sản phẩm (quyền lợi, điều khoản bổ sung, loại trừ, khấu trừ, giới hạn trách nhiệm); quy trình truyền thống; bảo hiểm nhúng và FNOL; phân cấp thẩm quyền và nguyên tắc hai người duyệt. Pháp lý dẫn [1] Luật 08/2022/QH15, [2] Luật 91/2025/QH15, [5] Nghị định 356/2025/NĐ-CP. Cần kiểm tra lại tên đầy đủ và ngày ban hành của [5].
- **2.2–2.5:** mạch viết phương pháp → kết quả → hạn chế, chia hai tiểu mục theo khâu cấp đơn và khâu bồi thường.
- **2.6 (Minh):** BẢNG III so sánh theo 5 tiêu chí; chốt G1–G3. Sau đó sửa lại đoạn 4 của mục 1.1 cho khớp.

### 3.1 Mô tả giải pháp

Hình 1 là `Flow dich vu.jpg`.
- **3.1.1 Luồng mua:** BẢNG IV (M1–M8), ba kết quả của M7, vai trò của A, B, C, D.
- **3.1.2 Dữ liệu hợp đồng và ảnh mốc:** thời điểm chụp là bằng chứng phân biệt tổn thất mới với tổn thất có sẵn. Gợi ý: bảo đảm toàn vẹn ảnh mốc bằng **mã băm và nhật ký truy cập**; nêu thời hạn lưu trữ theo quy định.
- **3.1.3 Luồng bồi thường:** BẢNG V (B1–B7), ba kết quả của B6, vai trò của A, B, C, D, **quy tắc vòng B7 đã chốt** (lỗi số 9).

**Số tiền bồi thường sơ bộ (BẢNG VI):**

| Thành phần | Nghĩa | Nguồn dữ liệu |
|---|---|---|
| Tổn thất hợp lệ | Chi phí sửa chữa, thay thế hợp lý của các hạng mục **thuộc phạm vi**: đã loại hạng mục trùng tổn thất có sẵn và hạng mục bị loại trừ, đã áp khấu hao nếu điều khoản quy định | A (bộ phận, mức độ, mới hay có sẵn), B (báo giá), bảng giá tham chiếu, điều khoản |
| Giới hạn trách nhiệm | Mức chi trả tối đa theo hợp đồng | Dữ liệu hợp đồng |
| Mức khấu trừ | Phần khách tự chịu mỗi vụ, chọn ở M7 | Dữ liệu hợp đồng |
| Phần đã thanh toán (nếu có) | Số tiền đã tạm ứng hoặc đã chi trước đó | Lịch sử giao dịch, lịch sử bồi thường |

Công thức minh họa: **Số tiền sơ bộ = min(Tổn thất hợp lệ − Mức khấu trừ; Giới hạn trách nhiệm) − Phần đã thanh toán.** Thứ tự áp dụng các thành phần cần chốt ở Study 1.

### 3.2 Kiến trúc phần mềm tổng thể (theo `Nhom5_Muc_3.2_Kien-truc-tong-the.docx`)

**Kiểu kiến trúc:** hướng dịch vụ. Mỗi dịch vụ A, B, C, D là một container riêng, cung cấp REST API. Bộ điều phối luồng nghiệp vụ dùng máy trạng thái để điều phối M1–M8 và B1–B7.

**Ba lý do chọn kiểu kiến trúc này:**
1. Bốn nhánh phát triển song song bằng các thư viện khác nhau.
2. Mỗi dịch vụ phục vụ cả hai luồng (A ở M5 và B4a; D ở M7, B3 và B6).
3. Luồng bồi thường có bước chạy song song và vòng lặp, nên cần giữ trạng thái hồ sơ tập trung.

**Giới hạn trong 2 sprint:**
- Không dùng API gateway, hàng đợi sự kiện hay CSDL riêng cho từng dịch vụ.
- Toàn bộ chạy bằng Docker Compose trên một máy, dùng chung một kho dữ liệu.
- Bộ điều phối gọi các dịch vụ **đồng bộ**. Nếu xử lý ảnh làm chậm luồng chính, chuyển tác vụ ảnh sang hàng đợi tác vụ.

**Hình 2 – năm tầng:**

| Tầng | Thành phần |
|---|---|
| Kênh người dùng | Ứng dụng ví mô phỏng (M1, M2, M4, B1, B2, B7); bảng điều khiển cho người thẩm định, giám định viên, người có thẩm quyền |
| Điều phối nghiệp vụ | Bộ điều phối (API + máy trạng thái, xác thực, phân quyền); dịch vụ đồng ý và khách hàng; luồng phê duyệt (không tự động từ chối) |
| Dịch vụ AI | A – ảnh xe; B – giấy tờ; C – chấm điểm; D – bộ máy quyết định |
| Dữ liệu | Kho hợp đồng và ảnh mốc (PostgreSQL + MinIO); kho khách hàng và bản ghi đồng ý; **nhật ký quyết định chỉ ghi thêm, không sửa** |
| Vận hành và giám sát | Model registry (MLflow) cho A, B, C; bộ luật D quản lý phiên bản như cấu hình; giám sát (Prometheus, Grafana); huấn luyện lại khi có drift (giai đoạn sau) |
| Xuyên suốt | Xác thực OAuth2/JWT, phân quyền theo vai trò, TLS; kiểm tra phạm vi đồng ý trước khi chuyển dữ liệu cá nhân [2], [5] |

Bên ngoài hệ thống: giám định hiện trường. Hệ thống chỉ gửi yêu cầu và nhận kết quả, dùng ở B6 và B7.

### 3.3 Công nghệ và công cụ (BẢNG IX trong báo cáo)

| Thành phần | Công nghệ ứng viên | Lý do (cần biện luận dựa trên Chương 2) |
|---|---|---|
| A – phát hiện, phân vùng tổn thất | YOLOv8-seg / YOLO11-seg; Mask R-CNN làm mốc so sánh [9], [10] | Cân bằng độ chính xác và độ trễ [11]; xuất được sang ONNX |
| A – góc chụp, chất lượng ảnh | MobileNet-V2 / EfficientNet-B0 [6]; OpenCV (phương sai Laplacian, histogram) | Kiểm tra trước khi nhận ảnh cấp đơn |
| A – so với ảnh mốc | OpenCV (ORB/SIFT, homography); Siamese hoặc SSIM theo bộ phận | **Còn thiếu trích dẫn** |
| B – OCR, trích xuất | PaddleOCR, VietOCR hoặc Tesseract; VLM; màn hình xác nhận và sửa | Quang biện luận (dựa trên [22]–[26]) |
| C – chấm điểm | statsmodels / scikit-learn (GLM Poisson, Tweedie); LightGBM, XGBoost; imbalanced-learn; SHAP; Fairlearn | Châu biện luận |
| D – quyết định, điều phối | Bảng quyết định DMN hoặc thư viện rule Python; Camunda/BPMN hoặc thư viện máy trạng thái | Minh biện luận |
| Nền tảng, dữ liệu | Python, FastAPI, PostgreSQL, MinIO, Docker Compose, GitHub, GPU Colab/Kaggle | — |
| Vận hành, bảo mật | MLflow, Prometheus, Grafana; OAuth2/JWT, TLS | Theo mục 3.2 |
| Giao diện | React hoặc Flutter web (ứng dụng mô phỏng); Streamlit (bảng điều khiển) | — |

### 4. Kế hoạch dự án

- **4.1:** phân bổ 6 hoạt động DSR vào hai sprint (BẢNG X). Đầu ra chính là đề cương và bản thiết kế; PoC là tùy chọn.
- **4.2:** lịch theo ngày (BẢNG XI) và các mốc (BẢNG XII, xem phần "Lịch 2 sprint" ở trên).
- **4.3:** các rủi ro chính và cách xử lý.

| Rủi ro | Mức | Cách xử lý |
|---|---|---|
| Khối lượng lớn so với hai tuần | Cao | Cố định đầu ra; PoC tùy chọn; ưu tiên luồng bồi thường; họp nhanh hằng ngày |
| Không tiếp cận được chuyên gia cho Study 1 | Cao | Liên hệ sớm; dùng quy tắc bảo hiểm công khai làm nguồn thay thế |
| Thiếu dữ liệu cấp đơn của Việt Nam | Trung bình | Bộ dữ liệu nước ngoài để kiểm chứng phương pháp; dữ liệu giả lập cho luồng |
| CarDD phải xin phép | Trung bình | Dùng VehiDE thay thế |
| C thường không đủ dữ liệu khi cấp đơn | Trung bình | D quyết định được chỉ bằng luật; đo tỷ lệ hồ sơ đủ dữ liệu |
| Trích dẫn không thống nhất | Thấp | Zotero Group, chuẩn IEEE |
| Thiếu GPU | Thấp | Colab, Kaggle, mô hình nhỏ |

**Bộ dữ liệu công khai:**

| Nhánh | Bộ dữ liệu | Dùng cho | Lưu ý |
|---|---|---|---|
| A | CarDD: 4.000 ảnh, 6 loại tổn thất | Phát hiện tổn thất | Phải xin phép PIC Lab |
| A | VehiDE: 13.945 ảnh, 8 loại tổn thất | Phát hiện tổn thất, bối cảnh Việt Nam | Kiểm tra giấy phép |
| B | Biển số Việt Nam (Roboflow); MC-OCR 2021 | Đọc biển số, đọc báo giá | Kiểm tra giấy phép |
| C – gian lận | Vehicle Claim Fraud Detection (Kaggle): 15.420 hồ sơ, khoảng 6% gian lận | Điểm gian lận | Không phải dữ liệu Việt Nam |
| C – cấp đơn | freMTPL2freq (OpenML): 678.013 hợp đồng | Tần suất claim (GLM so với GBM) | TNDS của Pháp, có lỗi dữ liệu đã được ghi nhận |
| C – cấp đơn | Porto Seguro (Kaggle): 595.212 dòng | Khả năng phát sinh claim | Đặc trưng đã ẩn danh |
| D | Zimnat (Zindi): khoảng 40.000 khách | Đối chứng cho mô hình gợi ý | Nhiều loại bảo hiểm, ở Zimbabwe |
| D | Không có bộ công khai cho luật | — | Tự xây, kiểm chứng ở Study 1 |

### 5. Kết quả dự kiến (bảng sản phẩm trong báo cáo)

| Sản phẩm | Tiêu chí đo | Loại |
|---|---|---|
| Báo cáo đề cương (6 chương, tiếng Việt, IEEE) | Đủ mục theo khung; số tài liệu tham khảo tối thiểu (cần điền) | Bắt buộc |
| Slide 10–12 trang | Đủ 12 nội dung | Bắt buộc |
| Bảng so sánh tài liệu (BẢNG III) | Ít nhất 3 khoảng trống có căn cứ | Bắt buộc |
| Biên bản Study 1 | 2–3 chuyên gia | Bắt buộc |
| Thiết kế giải pháp (Hình 1, Hình 2, đặc tả dữ liệu) | 13 bước xử lý có module và người xử lý rõ ràng | Bắt buộc |
| Bộ luật D v0 | Ít nhất 1 kịch bản cho mỗi kết quả của M7 và B6 | Bắt buộc |
| PoC module A, B, C | Chỉ số ở bảng đánh giá RQ3 | Tùy chọn |
| Kịch bản Study 3 | Có nhóm đối chứng, đo SUS | Tùy chọn |

### 6. Kế hoạch đánh giá

- **6.1 (RQ1):** mức đầy đủ của tổng quan: số nghiên cứu theo nhánh và khâu, mức bao phủ các tiêu chí của BẢNG III, mỗi khoảng trống có ít nhất 2 nghiên cứu làm căn cứ.
- **6.2 (RQ2):** kiểm thử theo kịch bản trên sơ đồ và bộ luật D:
  - Mỗi kết quả của M7 và B6 có ít nhất 1 kịch bản, thêm 1 kịch bản có vòng B7.
  - Kịch bản xây từ bảng rủi ro ở mục 1.1.
  - Trong 2 sprint, kiểm thử bằng cách đi qua từng bước trên thiết kế (walkthrough), và trên PoC nếu có.
- **6.3 (RQ3):** đo khả năng sử dụng bằng SUS [20]; đo mức khớp với chuyên gia bằng Cohen's kappa [21].

| Module / bước | Chỉ số | Dữ liệu | So với | Trong 2 sprint? |
|---|---|---|---|---|
| A (M5, B4a) | Độ chính xác góc chụp và chất lượng ảnh; mAP@50, mAP@50-95, IoU | VehiDE, CarDD (nếu được phép), ảnh tự thu | Mask R-CNN; kiểm tra thủ công | Tùy chọn |
| B (M3, B4b) | CER, WER, độ chính xác theo trường; tỷ lệ khách phải sửa | MC-OCR 2021, giấy tờ mẫu | Nhập tay | CER, độ chính xác: tùy chọn; tỷ lệ sửa: giai đoạn sau |
| C – cấp đơn (M6) | ROC-AUC/Gini, Poisson deviance, độ hiệu chỉnh; tỷ lệ hồ sơ đủ dữ liệu | freMTPL2, Porto Seguro | GLM so với GBM | Tùy chọn |
| C – gian lận (B5) | Precision, Recall, F1, PR-AUC, Precision@k | Kaggle Vehicle Claim Fraud | Hồi quy logistic | Tùy chọn |
| D – cấp đơn (M7) | Tỷ lệ gói và mức khấu trừ khớp chuyên gia; Cohen's kappa so với người thẩm định | 10–20 hồ sơ giả lập được chuyên gia chấm | Khách tự chọn; thẩm định thủ công | Có |
| D – bồi thường (B3, B6) | Tỷ lệ phát hiện đúng hồ sơ ngoài hiệu lực hoặc phạm vi; MAE số tiền sơ bộ theo thành phần; mức khớp phân luồng | 10–20 hồ sơ giả lập | Xử lý thủ công hoặc chỉ dùng luật | Có |
| Toàn hệ thống | SUS; thời gian mua; số vòng B7; thời gian từ thông báo sự cố đến quyết định | Study 3 | Không có đề xuất | Giai đoạn sau |
| Công bằng | So sánh kết quả giữa các nhóm khách; không dùng thuộc tính nhạy cảm | Dữ liệu giả lập | — | Kiểm tra trên thiết kế |

**6.4 Các yếu tố ảnh hưởng tính hợp lệ:**
- Dữ liệu cấp đơn là của nước ngoài và thuộc loại TNDS.
- Dùng nhiều dữ liệu giả lập; ngưỡng ủy quyền là giả định.
- Ít chuyên gia; người thử không phải khách thật.
- Hai sprint giới hạn độ sâu của PoC.

Với mỗi yếu tố, thêm cách giảm thiểu, ví dụ đối chiếu chéo với chuyên gia, phân tích độ nhạy theo ngưỡng.

---

## Bước 5: Phân công (theo BẢNG XI)

| Người | Phụ trách |
|---|---|
| **Tạ Quang Minh (D)** | 1.1–1.4; 2.5; 2.6; 3.2 và Hình 2; bộ luật D v0 và công thức số tiền sơ bộ; Chương 4; điều phối chung |
| **Nguyễn Minh Châu (C)** | 2.1; 2.4; vai trò C trong 3.1; cột lý do C trong 3.3; PoC C (tùy chọn) |
| **Phạm Đức Bình (A)** | 2.2; vai trò A trong 3.1; khung chung Chương 6; PoC A (tùy chọn) |
| **An Ngọc Quang (B)** | 2.3; vai trò B trong 3.1; cột lý do B trong 3.3; tham gia Chương 4–6; PoC B (tùy chọn) |
| **Cả nhóm** | 3.1–3.3; Chương 5; chuẩn hóa IEEE qua Zotero; đọc chéo; slide và tập dượt |

---

## Bước 6: Slide 10–12 trang

1. Tên đề tài, thành viên.
2. Bối cảnh: bảo hiểm ô tô bán qua ví điện tử, hai luồng.
3. Vấn đề và rủi ro ở cả hai khâu.
4. Khoảng trống nghiên cứu (G1–G3).
5. Mục tiêu và câu hỏi nghiên cứu.
6. Phạm vi.
7. Bảng so sánh tổng quan tài liệu.
8. Phương pháp: Design Science và 3 nghiên cứu theo khung ABC.
9. Quy trình nghiệp vụ (Hình 1).
10. Kiến trúc (Hình 2).
11. Kế hoạch đánh giá, kế hoạch 2 sprint và rủi ro.
12. Kết quả dự kiến, hỏi đáp.

---

## Việc cần làm trước hạn nộp 08/12

1. **Xác nhận** ngày 08/12 là hạn nộp bản v1.0 hay v2.0. Nếu là v1.0, lập kế hoạch sửa sang v2.0 sau buổi thuyết trình.
2. **Sửa 15 lỗi** ở mục "Lỗi cần sửa trong báo cáo". Ưu tiên lỗi 1–4 (sai nội dung) và lỗi 14 (chữ mẫu template).
3. **Ghép mục 3.2 mới** và Hình 2 vào báo cáo chính.
4. **Điền các dòng B, C, D** vào BẢNG III; chốt G1–G3; sửa đoạn 4 của mục 1.1 cho khớp.
5. **Viết đoạn tổng quan** cho 2.1, 2.4, 2.5 (hiện mới có dàn ý).
6. **Điền vai trò** B, C, D ở 3.1 và cột lý do lựa chọn ở 3.3.
7. **Chèn lại tài liệu tham khảo** qua Zotero Group; bổ sung thông tin cho [6], [9], [10]; kiểm tra [5].
8. **Hoàn thiện slide và tập dượt** (Mốc 4: 07/12).

---

# Phần II – Bốn nhánh phục vụ đề tài như thế nào

## 1. Tách tên đề tài thành các thành phần

Tên đăng ký *AI-Driven Motor Insurance **Underwriting**, Claim Verification and Fraud Detection on an E-Wallet Platform* có 6 cam kết. Hệ thống phải trả lời **5 câu hỏi**:

**Khâu cấp đơn:**
1. **Có nên nhận bảo hiểm chiếc xe này, rủi ro ra sao?** B (M3), A (M5), C (M6, nếu đủ dữ liệu), D (M7).
2. **Quyền lợi/gói và mức khấu trừ nào phù hợp, phí bao nhiêu?** D (M7), dựa trên nhu cầu ở M1 và rủi ro từ C.

**Khâu bồi thường:**
3. **Hồ sơ có thật, đúng và thuộc phạm vi không?** B3 (D), B4a (A), B4b (B).
4. **Có dấu hiệu gian lận không?** C (B5), dùng thêm tín hiệu từ A và B.
5. **Bồi thường sơ bộ bao nhiêu, ai được duyệt?** D (B6) và luồng phê duyệt.

```text
LUỒNG MUA:
 M1 Nhu cầu + đồng ý ─► M2 Giấy đăng ký ─► M3 [B] OCR → khách xác nhận ─► M4 Ảnh 4–8 góc ─► M5 [A] Giám định xe
   ─► M6 [C] Rủi ro (nếu đủ dữ liệu) ─► M7 [D] Điều kiện + gói + khấu trừ + phí ◄──► M8 Lưu cùng hợp đồng
         ├─ Đủ điều kiện ─► khách xác nhận điều khoản/loại trừ/khấu trừ ─► thanh toán ─► cấp hợp đồng
         ├─ Cần thẩm định ─► người thẩm định
         └─ Đề xuất không nhận ─► trình người có thẩm quyền
                                   │
        Dữ liệu hợp đồng & ảnh mốc (+ thời điểm chụp, lịch sử giao dịch) ◄── cầu nối hai luồng
                                   │                          │
LUỒNG BỒI THƯỜNG:                  ▼                          ▼
 B1 Thông báo sự cố ─► B2 Tải hồ sơ ─► B3 Kiểm tra hợp đồng ─┬► B4a [A] So với ảnh mốc ─┬► B5 [C] Điểm gian lận ─► B6 [D] Số tiền sơ bộ
                                         ▲                     └► B4b [B] Chứng từ, báo giá┘                          ▲
                                         └── B7: hồ sơ/ảnh bổ sung (chạy lại A, B, C)     B7: kết quả giám định ─────┘
         B6 ├─ Hồ sơ rõ và dưới ngưỡng ─► duyệt theo ủy quyền ─► thanh toán
            ├─ Thiếu thông tin / rủi ro / cần hiện trường ─► giám định viên bổ sung, khảo sát, xác minh ─► B7
            └─ Có căn cứ loại trừ ─► trình người có thẩm quyền xét từ chối, thông báo lý do
```

**Điểm then chốt:** hai luồng **nối với nhau** qua dữ liệu hợp đồng và ảnh mốc. Đây là căn cứ cho khoảng trống G1.

---

## 2. Chi tiết từng nhánh

### Nhánh A: Giám định xe / Đánh giá tổn thất – Phạm Đức Bình

| | **Khâu cấp đơn (M5)** | **Khâu bồi thường (B4a)** |
|---|---|---|
| **Câu hỏi** | Ảnh có đạt chất lượng, đủ góc không? Xe có tổn thất sẵn không? | Xe hỏng gì, mức độ ra sao, tổn thất là mới hay đã có sẵn? |
| **Đầu vào** | 4–8 ảnh các góc (kèm ảnh đồng hồ công-tơ-mét và số khung) | Ảnh tổn thất (B2); ảnh mốc và thời điểm chụp |
| **Đầu ra** | Cờ chất lượng ảnh; danh sách tổn thất có sẵn (ghi thành loại trừ); ảnh mốc | `[{bộ phận, loại tổn thất, mức độ, cờ tổn thất có sẵn}]` |
| **Phục vụ tên đề tài** | *Underwriting*: thay giám định trực tiếp | *Claim Verification*; *Fraud Detection* (tổn thất có từ trước) |
| **Chuyển cho** | C, D, kho hợp đồng | C, D |

### Nhánh B: Giấy tờ (OCR / Document AI) – An Ngọc Quang

| | **Khâu cấp đơn (M3)** | **Khâu bồi thường (B4b)** |
|---|---|---|
| **Câu hỏi** | Thông tin xe đọc được có khớp thông tin khách khai không? Xe đạt điều kiện cơ bản không? | Biên bản, báo giá có khớp hợp đồng và mô tả sự cố không? |
| **Đầu vào** | Ảnh giấy đăng ký (M2); thông tin khách khai (M1) | Biên bản, báo giá, chứng từ (B2) |
| **Đầu ra** | Biển số, số khung, số máy, nhãn hiệu, loại xe, năm sản xuất kèm độ tin cậy; cờ điều kiện cơ bản; trường khách đã sửa | Trường trích xuất; trạng thái khớp, không khớp, cần kiểm tra thủ công; hạng mục và đơn giá báo giá |
| **Phục vụ tên đề tài** | *Underwriting*: dữ liệu xe chính xác, ngăn khai sai | *Claim Verification* (cốt lõi); *Fraud Detection* (chứng từ không khớp) |
| **Chuyển cho** | C, D | C, D |
| **Ranh giới** | B **không** tự quyết định chấp nhận hồ sơ (mục 2.3) | Đánh giá gian lận thuộc C; quyền lợi, loại trừ, số tiền thuộc D |

### Nhánh C: Chấm điểm rủi ro – Nguyễn Minh Châu

| | **Khâu cấp đơn (M6)** | **Khâu bồi thường (B5)** |
|---|---|---|
| **Câu hỏi** | Xe và khách có khả năng phát sinh claim cao không? (chỉ khi đủ dữ liệu) | Hồ sơ có rủi ro gian lận cao không? |
| **Đầu vào** | Đặc trưng xe (B), tình trạng xe (A), nhu cầu (M1), lịch sử claim và giao dịch khi khách đã đồng ý | Kết quả A, B; thời gian, địa điểm sự cố; lịch sử bồi thường và giao dịch; dữ liệu ẩn trong ảnh |
| **Đầu ra** | Điểm rủi ro kèm lý do, **hoặc** cờ "không đủ dữ liệu" | Điểm gian lận kèm lý do |
| **Phục vụ tên đề tài** | *Underwriting* | *Fraud Detection* (cốt lõi) |
| **Chuyển cho** | D | D |

### Nhánh D: Quyết định (luật + gợi ý) – Tạ Quang Minh

| | **Khâu cấp đơn (M7)** | **Khâu bồi thường (B3, B6)** |
|---|---|---|
| **Câu hỏi** | Nhận không? Gói và mức khấu trừ nào? Phí bao nhiêu? | Còn hiệu lực, thuộc phạm vi không? Số tiền sơ bộ bao nhiêu, đi nhánh xử lý nào? |
| **Đầu vào** | Kết quả A, B, C; nhu cầu khách; danh mục gói, mức khấu trừ, biểu phí | Dữ liệu hợp đồng; kết quả A, B, C; lịch sử giao dịch; bảng giá; kết quả giám định (qua B7) |
| **Đầu ra** | 1 trong 3 kết quả; gói và mức khấu trừ kèm lý do; phí; luật đã kích hoạt | Kết quả B3; số tiền sơ bộ và 4 thành phần; 1 trong 3 kết quả; luật đã kích hoạt (ghi vào nhật ký quyết định) |
| **Phục vụ tên đề tài** | *Underwriting* (cốt lõi) | *Claim Verification*; *Fraud Detection* (báo giá nâng khống, bồi thường trùng) |

**Vì sao D dùng luật mà không chỉ dùng học máy** (mục 2.5 của báo cáo):
1. Dữ liệu lịch sử mua bảo hiểm rất thưa.
2. Đề xuất sản phẩm tài chính phải giải thích được.
3. D vẫn phải ra quyết định khi C trả cờ "không đủ dữ liệu".

Nếu bị hỏi "AI nằm ở đâu trong D": hệ luật và hệ gợi ý dựa trên tri thức thuộc **AI biểu tượng**. D là hệ lai, dùng điểm rủi ro do học máy tạo ra.

**Phân tầng quyết định** (điều kiện là gợi ý, chốt ở Study 1):

| Khâu | Kết quả | Điều kiện | Ai xử lý |
|---|---|---|---|
| Cấp đơn | Đủ điều kiện | Đạt điều kiện nhận; ảnh đạt; thông tin đã xác nhận; rủi ro thấp, hoặc không đủ dữ liệu nhưng không có cờ xấu | Khách xác nhận → thanh toán → cấp hợp đồng |
| Cấp đơn | Cần thẩm định | Rủi ro cao; tổn thất có sẵn đáng kể; thông tin cần kiểm tra | Người thẩm định |
| Cấp đơn | Đề xuất không nhận | Không đạt điều kiện nhận | Người có thẩm quyền |
| Bồi thường | Rõ và dưới ngưỡng | Hiệu lực; trong phạm vi; chứng từ khớp; điểm gian lận thấp; số tiền dưới ngưỡng | Duyệt theo ủy quyền → thanh toán |
| Bồi thường | Thiếu thông tin / rủi ro / cần hiện trường | Thiếu chứng từ; điểm trung bình hoặc cao; cần xem trực tiếp; trên ngưỡng | Giám định viên → B7 |
| Bồi thường | Có căn cứ loại trừ | Ngoài hiệu lực; ngoài phạm vi; vi phạm điều khoản loại trừ | Người có thẩm quyền, thông báo lý do |

---

## 3. Ví dụ: một hợp đồng đi qua hai luồng (minh họa, không phải dữ liệu thật)

**Lúc mua:**
- **M1:** khách khai đỗ ngoài trời ở vùng hay ngập, muốn sửa ở gara chính hãng; đồng ý xử lý dữ liệu.
- **M2–M3 (B):** đọc giấy đăng ký; khách xác nhận và sửa 1 trường đọc sai.
- **M4–M5 (A):** đủ 6 góc; phát hiện **vết xước ở cửa sau phải** → ghi là tổn thất có sẵn.
- **M6 (C):** khách mới → cờ "không đủ dữ liệu".
- **M7 (D):** đủ điều kiện. Đề xuất các điều khoản không khấu hao phụ tùng, gara chính hãng, thủy kích, kèm mức khấu trừ, lý do từng điều khoản và phí theo biểu phí. Vết xước được ghi là loại trừ.
- **M8:** lưu hợp đồng và ảnh mốc kèm thời điểm chụp (chỉ ghi một lần). Khách xác nhận → thanh toán bằng ví → cấp hợp đồng.

**Bốn tháng sau, khi bồi thường:**
- **B1–B2:** khách báo va chạm, tải ảnh và báo giá, **chưa có biên bản**.
- **B3 (D):** hợp đồng còn hiệu lực; đèn pha và cửa sau thuộc phạm vi.
- **B4a (A), chạy song song B4b:** đèn pha vỡ là tổn thất **mới**; vết ở cửa sau **trùng ảnh mốc**.
- **B4b (B):** báo giá 2 hạng mục, đơn giá trong khung tham chiếu; thiếu biên bản → "cần kiểm tra".
- **B5 (C):** điểm gian lận trung bình.
- **B6 (D):** tổn thất hợp lệ chỉ gồm đèn pha; không trừ khấu hao theo điều khoản đã mua; trừ mức khấu trừ; chưa có phần đã thanh toán. Kết quả → **"Thiếu thông tin / rủi ro"**.
- **B7:**
  - Khách bổ sung biên bản và ảnh cận cảnh → quay lại **B3**, chạy lại A, B, C.
  - Giám định viên gửi kết quả xác minh → đi **thẳng vào B6**.
- **B6 lần 2:** hồ sơ rõ, dưới ngưỡng → **duyệt theo ủy quyền** → thanh toán. Thông báo cho khách lý do hạng mục cửa sau không được bồi thường.

---

## 4. Ma trận nhánh × tên đề tài

● đáp ứng chính, ○ đáp ứng phụ

| | AI-Driven | Motor Insurance | Underwriting | Claim Verification | Fraud Detection | E-Wallet Platform |
|---|---|---|---|---|---|---|
| **A** | ● CV | ● Xe, tổn thất | ● Giám định từ xa, ảnh mốc | ● So với ảnh mốc | ○ Tổn thất có sẵn | ● Ảnh khách tự chụp |
| **B** | ● OCR | ● Giấy tờ xe | ○ Đối chiếu, khách xác nhận | ● Chứng từ, báo giá | ○ Không khớp | ○ Không có bản gốc, có eKYC |
| **C** | ● ML | ○ | ● Rủi ro cấp đơn | ○ | ● Điểm gian lận | ● Lịch sử giao dịch ví |
| **D** | ○ Luật + kết hợp ML | ● Quy tắc sản phẩm | ● Điều kiện, gói, khấu trừ, phí | ● Kiểm tra hợp đồng, số tiền sơ bộ | ○ Nâng khống, trùng | ● Mua, chi trả trên ví; phê duyệt theo thẩm quyền |

---

## 5. Dữ liệu trao đổi giữa các thành phần (BẢNG VIII trong báo cáo)

| Bước | Từ → Đến | Dữ liệu |
|---|---|---|
| M1 | Ứng dụng → Bộ điều phối, dịch vụ đồng ý | `{nhu cầu, thông tin xe khai}`, `bản ghi đồng ý {phạm vi, thời điểm}` |
| M3 | B → khách → C, D | `{biển số, số khung, số máy, nhãn hiệu, loại xe, năm sản xuất}` + độ tin cậy, `cờ điều kiện cơ bản`, `[trường khách đã sửa]` |
| M5 | A → C, D, kho hợp đồng | `cờ chất lượng ảnh`, `[tổn thất có sẵn]`, `{mã ảnh mốc, thời điểm chụp}` |
| M6 | C → D | `điểm rủi ro + [lý do]` hoặc `cờ không đủ dữ liệu` |
| M7 | D → luồng phê duyệt, nhật ký quyết định | `kết quả`, `quyền lợi/gói`, `mức khấu trừ`, `phí`, `[loại trừ]`, `[luật đã kích hoạt]` |
| M8 | Bộ điều phối → kho hợp đồng | `{hợp đồng, điều khoản/loại trừ, mức khấu trừ, ảnh mốc + thời điểm chụp}` (ghi một lần) |
| Cầu nối | Kho hợp đồng → B3, B4a, B6 | `{hợp đồng, điều khoản/loại trừ, mức khấu trừ, giới hạn trách nhiệm, ảnh mốc + thời điểm chụp, lịch sử giao dịch}` |
| B1–B2 | Ứng dụng → Bộ điều phối | `{thời gian, địa điểm, mô tả sự cố}`, `[ảnh tổn thất]`, `[chứng từ]` |
| B3 | D → Bộ điều phối | `hiệu lực`, `{quyền lợi, loại trừ, mức khấu trừ áp dụng}` |
| B4a | A → C, D | `[{bộ phận, loại, mức độ, cờ tổn thất có sẵn}]` |
| B4b | B → C, D | `[trạng thái khớp]`, `[hạng mục báo giá, đơn giá]` |
| B5 | C → D | `điểm gian lận + [lý do]` |
| B6 | D → luồng phê duyệt, nhật ký quyết định | `{tổn thất hợp lệ, giới hạn trách nhiệm, mức khấu trừ, phần đã thanh toán, số tiền sơ bộ}`, `kết quả`, `[luật đã kích hoạt]` |
| B7 | Ứng dụng → B3 / giám định viên → B6 | `[hồ sơ, ảnh bổ sung]` → B3; `kết quả giám định` → B6 |

Báo cáo đã nhắc: chốt đặc tả này ngay đầu Sprint 2, vì cả bốn nhánh phụ thuộc vào nó.

---

## 6. Đóng góp riêng của từng nhánh (giả thuyết, gắn với G1–G3)

- **A (G1):** một mô hình phục vụ giám định từ xa lúc mua và đánh giá tổn thất lúc bồi thường; so với ảnh mốc có thời điểm chụp.
- **B (G1):** OCR giấy tờ xe tiếng Việt, có bước khách xác nhận lúc mua và bước đối chiếu chứng từ lúc bồi thường.
- **C (G2):** một khung đặc trưng (có lịch sử giao dịch ví) cho cả rủi ro cấp đơn và rủi ro gian lận; xử lý trường hợp không đủ dữ liệu; kiểm tra công bằng.
- **D (G2, G3):** bộ máy quyết định cấu hình được cho đề xuất gói dựa trên tri thức và rủi ro, kiểm tra hợp đồng, số tiền sơ bộ theo 4 thành phần và phân luồng theo thẩm quyền. Mọi quyết định đều giải thích được và có nhật ký.

---

# Phần III – Công nghệ cần tìm hiểu từ bài báo

★ = cốt lõi, ○ = mở rộng. Khi đọc mỗi bài, ghi lại: phương pháp, dữ liệu, chỉ số đo, kết quả, hạn chế (các cột của BẢNG III).

## Nhánh A

| Mức | Công nghệ | Cần tìm hiểu gì |
|---|---|---|
| ★ | Phát hiện và phân vùng tổn thất | YOLO v8/v11 và YOLO-seg; Mask R-CNN; DETR, RT-DETR; vết xước nhỏ, bề mặt phản chiếu |
| ★ | Phân vùng bộ phận xe, ước lượng mức độ | Gán tổn thất vào bộ phận; chỉ số mức độ (ví dụ DSI [12]) |
| ★ | Học với ít dữ liệu | Học chuyển giao, dữ liệu tổng hợp (CrashCar101 [13]), SAM hỗ trợ gán nhãn |
| ★ | Giám định từ xa, chất lượng ảnh | Phân loại góc chụp [6]; ảnh mờ, thiếu sáng; đủ bộ ảnh; đánh giá ở cấp độ xe [7] |
| ★ | So sánh ảnh mốc và ảnh claim | Căn chỉnh ảnh, so khớp đặc trưng, phát hiện thay đổi, mạng Siamese. **Đây là điểm khác biệt của đề tài, báo cáo còn thiếu trích dẫn** |
| ○ | VLM cho giám định | Hạn chế khi định vị vết hỏng nhỏ |
| ○ | Mô hình nhẹ, chạy trên điện thoại | YOLO11 gọn nhẹ [8]; ONNX, TFLite |

**Đã dùng trong báo cáo:** [6]–[13]. **Dữ liệu:** CarDD, VehiDE. **Chỉ số đo:** mAP@50, mAP@50-95, IoU, độ chính xác góc chụp.

## Nhánh B

| Mức | Công nghệ | Cần tìm hiểu gì |
|---|---|---|
| ★ | Tiền xử lý ảnh giấy tờ | Mép giấy, phối cảnh, độ nghiêng, lóa sáng, đánh giá chất lượng |
| ★ | OCR hai giai đoạn | DBNet / PP-OCR [23], CRAFT [22]; CRNN-CTC, VietOCR, SVTR, PARSeq; tiếng Việt có dấu |
| ★ | Trích xuất thông tin chính | Mẫu cố định kết hợp biểu thức chính quy; LayoutLMv3 [24]; Donut [25]; VLM |
| ★ | Khách xác nhận kết quả OCR | Độ tin cậy từng trường; ghi lại trường bị sửa |
| ★ | Nhận dạng biển số | Biển 1 dòng và 2 dòng; kiểm tra định dạng |
| ★ | Chứng từ bồi thường | Biên bản; bảng hạng mục và đơn giá trong báo giá; MC-OCR [26] |
| ★ | Đối chiếu | Chuẩn hóa, so khớp gần đúng, eKYC |
| ○ | Phân loại giấy tờ; phát hiện chỉnh sửa | Chỉ coi là tín hiệu cần xác minh |

**Đã dùng trong báo cáo:** [22]–[26]. **Chỉ số đo:** CER, WER, độ chính xác theo trường, tỷ lệ khách phải sửa.

## Nhánh C

| Mức | Công nghệ | Cần tìm hiểu gì |
|---|---|---|
| ★ | Mô hình tần suất và mức độ | GLM Poisson, Gamma, Tweedie [14]; exposure; GLM so với GBM [15] |
| ★ | Khả năng phát sinh claim | Kiểu bài toán Porto Seguro; Gini, ROC-AUC, độ hiệu chỉnh |
| ★ | Chấm điểm khi thiếu dữ liệu | Định nghĩa "đủ dữ liệu"; trả cờ thay vì điểm kém tin cậy |
| ★ | Công bằng trong định giá | Không dùng thuộc tính nhạy cảm và biến đại diện cho chúng |
| ★ | Gian lận trên dữ liệu bảng | Dữ liệu mất cân bằng (SMOTE, trọng số lớp, học có tính chi phí, chọn ngưỡng); SHAP [16] |
| ★ | Đặc trưng | Từ ngày hiệu lực đến sự cố; tần suất claim; giao dịch ví; thời gian, địa điểm sự cố |
| ★ | Tín hiệu từ ảnh | EXIF, pHash, FAISS |
| ○ | Mở rộng | Phát hiện bất thường không cần nhãn; phân tích đồ thị; CTGAN/SDV |

**Đã dùng trong báo cáo:** mới có tài liệu nền tảng [14]–[16]; **cần thêm bài ứng dụng** cho 2.4.1 và 2.4.2. **Phương pháp đánh giá:** chia dữ liệu theo thời gian để tránh rò rỉ.

## Nhánh D

| Mức | Công nghệ | Cần tìm hiểu gì |
|---|---|---|
| ★ | Hệ gợi ý dựa trên ràng buộc | Felfernig & Burke [17]; gợi ý gói và mức khấu trừ kèm giải thích |
| ★ | Luật sản xuất, Rete; DMN | [18], [19]; hit policy, FEEL; Drools, Camunda DMN, OpenL Tablets, thư viện rule Python |
| ★ | Quy tắc nhận bảo hiểm, tính phí | Điều kiện nhận; ghi loại trừ tổn thất có sẵn; tra biểu phí |
| ★ | Kiểm tra hiệu lực và phạm vi hợp đồng | Hiệu lực theo thời điểm sự cố; ánh xạ hạng mục sang quyền lợi và loại trừ |
| ★ | Số tiền sơ bộ | 4 thành phần, thứ tự áp dụng, khấu hao |
| ★ | Tự động hóa bồi thường | Auto-adjudication, straight-through processing, triage, human-in-the-loop |
| ★ | Phân cấp ủy quyền, luồng phê duyệt | Ngưỡng; nguyên tắc hai người duyệt; điều phối vòng B7 bằng máy trạng thái hoặc BPMN |
| ★ | Kết hợp luật và học máy; nhật ký quyết định | Xử lý cờ không đủ dữ liệu; truy vết, kiểm toán |
| ○ | Gợi ý bằng học máy làm đối chứng | Collaborative filtering, next-best-offer; Zimnat, Hit@k |
| ○ | Kiểm chứng bộ luật; LLM chuyển điều khoản thành luật | Hướng phát triển |

**Đã dùng trong báo cáo:** mới có tài liệu nền tảng [17]–[19]; **cần thêm bài ứng dụng** cho 2.5.1 và 2.5.2.

## Phần chung (trưởng nhóm)

| Chủ đề | Cần tìm hiểu gì |
|---|---|
| Insurtech, bảo hiểm nhúng | Bán bảo hiểm qua ví; FNOL trực tuyến; cá nhân hóa |
| Pháp lý | [1] Luật Kinh doanh bảo hiểm; [2] Luật Bảo vệ dữ liệu cá nhân; [5] Nghị định 356/2025/NĐ-CP (kiểm tra); văn bản về bán bảo hiểm qua phương tiện điện tử |
| Kiến trúc, vận hành | Kiến trúc hướng dịch vụ; máy trạng thái; MLflow; Prometheus, Grafana; drift và huấn luyện lại |
| Bảo mật, dữ liệu | OAuth2/JWT, TLS, phân quyền theo vai trò; quản lý sự đồng ý; ẩn danh hóa; toàn vẹn ảnh mốc (mã băm) |
| Phương pháp đánh giá | DSR [3]; khung ABC [4]; SUS [20]; Cohen's kappa [21] |

---

## Nguồn dữ liệu đã kiểm tra

- CarDD: https://cardd-ustc.github.io
- VehiDE: https://doaj.org/article/6e0eb600059440b390431a42dfe8d138
- MC-OCR 2021: https://people.cs.umu.se/sonvx/files/MCOCR_Preprint.pdf
- freMTPL2freq (OpenML): https://api.openml.org/d/41214 và https://api.openml.org/d/43593
- Porto Seguro (OpenML): https://api.openml.org/d/42206
- Zimnat Insurance Recommendation Challenge: https://zindi.africa/competitions/zimnat-insurance-recommendation-challenge
