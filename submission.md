# Day 17 Submission — Version B (BTVN)
**Student:** Bùi Minh Ngọc — 2A202600354
**Date:** 25/04/2026
**Product idea:** Nền tảng OCR + AI số hóa và dữ liệu hóa thông minh kho hồ sơ giấy hành chính nhà nước Việt Nam

---

## 1. MVP Boundary Sheet

**Riskiest Assumption:**
> Hệ thống OCR fine-tuned có thể đạt accuracy >90% khi trích xuất metadata từ hồ sơ hộ tịch scan thực tế tại UBND xã — bao gồm cả tài liệu cũ trước năm 2005 (viết tay, giấy ố, mực nhòe) — đủ tốt để cán bộ chấp nhận review-and-confirm thay vì nhập lại từ đầu.

**In-Scope** (tối đa 3):
- [x] **OCR trích xuất metadata từ hồ sơ hộ tịch scan** — test giả định: AI có thể nhận diện và trích xuất chính xác (>90%) các trường metadata cốt lõi (họ tên, ngày sinh, số CCCD/CMND, ngày lập, nơi đăng ký) từ mẫu giấy khai sinh/kết hôn scan. *Map về Need #2 Day 16: tự động trích xuất metadata thay vì nhập tay.*
- [x] **Giao diện tra cứu full-text search trên hồ sơ đã số hóa** — test giả định: cán bộ sẽ thực sự dùng search thay vì lục kho giấy, và thời gian tra cứu giảm từ 30 phút xuống dưới 1 phút. *Map về Need #1 Day 16: tìm kiếm hồ sơ gốc trong vài giây.*
- [x] **Human-in-the-loop review UI** — test giả định: cán bộ sẵn sàng review và xác nhận kết quả OCR (thay vì nhập lại từ đầu) khi hệ thống flag trường có confidence thấp. *Map về Need #2 Day 16: hoàn thành số hóa nhanh hơn.*

> **Kill question check:** Nếu cắt Review UI → cán bộ không tin kết quả OCR → không dùng → sản phẩm thất bại. Nếu cắt Search → chỉ còn tool nhập liệu, mất value prop #1 (tra cứu nhanh). Nếu cắt OCR → không còn gì để search. **→ Cả 3 đều bắt buộc, không cắt thêm được.**

**Out-of-Scope:**
- Tự động chuẩn hóa dữ liệu theo schema CSDL quốc gia — lý do: cần hiểu rõ API/schema đích trước, là Need #3 (optional) trong Day 16
- Hỗ trợ đa loại hồ sơ (đất đai, xây dựng, tư pháp) — lý do: mỗi loại có format khác, MVP chỉ cần chứng minh giá trị với hộ tịch (volume cao nhất, format tương đối chuẩn)
- Tích hợp trực tiếp với phần mềm một cửa (iGate, Viettel) — lý do: cần partnership và API access, giai đoạn MVP dùng standalone
- Batch processing >1.000 hồ sơ/ngày — lý do: MVP cần chứng minh accuracy trước throughput
- Dashboard thống kê tiến độ số hóa — lý do: nice-to-have cho quản lý, không cần để test core hypothesis

**Non-Goals:**
- **Thay thế phần mềm một cửa điện tử** (VNPT iGate, Viettel) — sản phẩm bổ sung vào pipeline, không cạnh tranh trực tiếp
- **Xử lý hồ sơ mật hoặc có phân loại bảo mật đặc biệt** — vượt scope compliance giai đoạn MVP, cần audit bảo mật riêng
- **Phục vụ khối tư nhân** (ngân hàng, bảo hiểm) — tập trung 100% vào cơ quan hành chính nhà nước trong giai đoạn này

> *Non-Goal khó bỏ nhất: "Hỗ trợ đa loại hồ sơ" — team rất muốn làm đất đai (giá trị cao), nhưng format sổ đỏ phức tạp hơn nhiều so với khai sinh. Phải chứng minh pipeline hoạt động tốt với hộ tịch trước đã.*

---

## 2. PRD Skeleton

### Problem Statement
> Cán bộ văn thư–lưu trữ tại UBND cấp huyện/xã đang mất 30 phút đến nửa ngày mỗi lần tra cứu hồ sơ giấy khi công dân yêu cầu xác nhận/cấp lại giấy tờ, đồng thời phải hoàn thành số hóa hàng chục nghìn hồ sơ theo deadline pháp lý (Thông tư 05/2025) với nguồn nhân lực chỉ 1–2 người kiêm nhiệm — gây trễ thủ tục, phiền hà cho dân, và rủi ro xử lý kỷ luật cho cán bộ.

### Target User
> Chị Lan, 42 tuổi, cán bộ văn thư kiêm lưu trữ tại UBND xã Phú Thịnh, huyện Phú Ninh, Quảng Nam. Quản lý ~35.000 hồ sơ hộ tịch tích lũy từ năm 1995. Mỗi ngày tiếp nhận 15–30 yêu cầu tra cứu từ công dân. Sử dụng máy tính thành thạo mức cơ bản (Word, Excel, phần mềm một cửa). Đang chịu áp lực từ UBND huyện phải hoàn thành số hóa 100% hồ sơ hộ tịch trước Q4/2026. *(Nối từ Customer Segment Card Day 16)*

### User Stories

**Story 1:**
> As a cán bộ văn thư tại bộ phận một cửa đang tiếp công dân, I want nhập tên hoặc số CCCD vào ô tìm kiếm và nhận kết quả hồ sơ hộ tịch gốc (bản scan + metadata đã trích xuất) trong vòng 5 giây, so that I can tra cứu và xác nhận thông tin ngay trong buổi tiếp dân — giảm thời gian giải quyết TTHC từ 3 ngày xuống còn 15 phút, đúng quy định thời hạn giải quyết hồ sơ.

**Story 2:**
> As a cán bộ lưu trữ được giao nhiệm vụ số hóa theo Thông tư 05/2025, I want upload một batch 50 giấy khai sinh scan và hệ thống tự động trích xuất metadata (họ tên, ngày sinh, nơi sinh, tên cha mẹ, số đăng ký) rồi hiển thị kết quả với các trường confidence thấp được highlight để tôi review, so that I can số hóa 200 hồ sơ/ngày thay vì 40 hồ sơ/ngày nhập tay — hoàn thành 35.000 hồ sơ trong 6 tháng thay vì 3 năm.

### AI-Specific

**Model Selection:**
- Model: **PaddleOCR v2.7 fine-tuned** (text detection + recognition) + **GPT-4o-mini** (structured metadata extraction)
- Lý do chọn:
  - PaddleOCR: Open-source, hỗ trợ tiếng Việt có dấu tốt, có sẵn layout analysis cho document, **deploy on-premise được** (critical cho dữ liệu nhà nước). Đã benchmark trên tiếng Việt in rõ đạt ~96% character accuracy.
  - GPT-4o-mini thay vì GPT-4o: Structured extraction từ text OCR output không cần reasoning phức tạp. Chi phí thấp hơn 10x (~$0.15/1M input tokens vs $2.50), latency thấp hơn, đủ cho task mapping text → JSON fields.
  - Không chọn Google Vision API: Không deploy on-premise được, dữ liệu PII phải gửi lên cloud nước ngoài.
  - Không chọn Tesseract: Accuracy tiếng Việt kém hơn PaddleOCR đáng kể trên layout phức tạp.
- Trade-offs chấp nhận: Latency 2–5 giây/trang (pipeline 2 bước); chi phí API GPT-4o-mini ~$0.01/trang cho extraction
- Trade-offs không chấp nhận: Accuracy <85% trên tài liệu in rõ; gửi dữ liệu cá nhân công dân (PII) ra cloud nước ngoài

**Data Requirements:**
- Nguồn: Hồ sơ hộ tịch scan (JPEG/PDF, ≥300 DPI) từ máy scan tại UBND xã/huyện
- Owner: UBND xã/huyện sở hữu dữ liệu gốc, cán bộ văn thư chịu trách nhiệm upload
- Update frequency: Batch hàng ngày (đợt số hóa) hoặc on-demand (khi có yêu cầu tra cứu hồ sơ chưa số hóa)
- Rủi ro data quality: **(1)** Tài liệu cũ trước 2000: viết tay, giấy ố vàng, mực nhòe → accuracy giảm 15–30% so với tài liệu in. **(2)** Scan chất lượng thấp (<200 DPI) gây mất nét. **(3)** Mẫu biểu thay đổi qua nhiều giai đoạn (1990s vs 2010s vs 2020s) → cần training data đa dạng.

**Fallback UX:**
- Chiến lược: **Human-in-the-loop** (mức rủi ro trung bình — AI thay đổi dữ liệu hành chính quan trọng)
- Trigger cụ thể:
  - Confidence score < 80% cho bất kỳ trường metadata nào
  - Hệ thống phát hiện >20% ký tự không nhận diện được (toàn trang)
  - Mẫu biểu không khớp với template đã train (unknown layout)
- Hành động hệ thống:
  - Trường confidence thấp: **highlight viền vàng**, hiển thị bản scan gốc crop ngay bên cạnh trường đó để cán bộ đối chiếu mắt
  - Toàn trang confidence thấp: **banner cảnh báo** "Tài liệu này cần review thủ công — chất lượng scan thấp hoặc chữ viết tay"
  - Unknown layout: chuyển sang mode "chỉ OCR text, không trích xuất metadata" và đề xuất cán bộ gửi mẫu mới cho team kỹ thuật
- User options: **(1)** Chấp nhận kết quả OCR → lưu vào DB, **(2)** Sửa trực tiếp trên form → lưu bản sửa + ghi log correction để cải thiện model, **(3)** Đánh dấu "Cần xử lý sau" → chuyển vào hàng đợi cho chuyên viên CNTT

### Success Metrics
- Primary metric: **Số hồ sơ được số hóa thành công / ngày / người** (metadata trích xuất + cán bộ confirm)
- Ngưỡng thành công: ≥150 hồ sơ/ngày/người (gấp ≥3x so với nhập tay ~40–50 hồ sơ/ngày)
- Secondary metric: Thời gian tra cứu trung bình (từ nhập query → tìm thấy hồ sơ)
- Ngưỡng: <30 giây (so với baseline 30 phút)
- Timeframe: 4 tuần sau khi pilot có ≥5.000 hồ sơ trong hệ thống

### Dependencies & Constraints
- **Hardware:** Máy scan ≥300 DPI tại UBND (nếu chưa có → cần budget ~5–10 triệu VND/máy)
- **Infrastructure:** Server on-premise hoặc cloud chính phủ (nếu có) cho PaddleOCR; API GPT-4o-mini qua internet (chỉ gửi text đã OCR, không gửi ảnh gốc → giảm rủi ro PII)
- **Legal:** Tuân thủ Nghị định 13/2023 về bảo vệ dữ liệu cá nhân; không lưu trữ PII trên server nước ngoài
- **Timeline:** Pilot 8 tuần tại 2 UBND xã thuộc 1 huyện
- **Budget constraint:** Pilot miễn phí để tạo case study → đấu thầu dự án cho huyện/tỉnh

---

## 3. Hypothesis Table

### Hypothesis 1 — OCR trích xuất metadata (In-Scope #1)
> "Chúng tôi tin rằng hệ thống OCR fine-tuned cho mẫu giấy khai sinh Việt Nam
> sẽ giúp cán bộ lưu trữ tại UBND xã
> đạt được tốc độ số hóa gấp 3x so với nhập tay (từ 40 lên 150 hồ sơ/ngày).
> Chúng tôi sẽ biết mình đúng khi thấy throughput đạt ≥150 hồ sơ/ngày/người
> trong vòng 4 tuần sau khi bắt đầu pilot."

**Riskiest assumption:** OCR accuracy trên tài liệu hành chính tiếng Việt thực tế (đặc biệt viết tay, giấy cũ) đạt >90% — hiện chưa có benchmark cho vertical này. Nếu accuracy chỉ đạt 70% → cán bộ phải sửa quá nhiều trường → không nhanh hơn nhập tay → hypothesis sụp đổ.

**Cách test cheapest:** Thu thập 100 mẫu giấy khai sinh scan từ 1 UBND xã (50 tài liệu in sau 2010 + 50 tài liệu cũ trước 2005), chạy OCR pipeline, đo character-level accuracy và field-level accuracy so với ground truth. **Chi phí:** 1–2 tuần engineering + 1 buổi làm việc tại UBND. **Nếu kết quả <85% trên tài liệu cũ:** pivot sang chỉ hỗ trợ tài liệu in (vẫn chiếm 60–70% kho) + manual entry cho tài liệu viết tay.

### Hypothesis 2 — Tra cứu full-text search (In-Scope #2)
> "Chúng tôi tin rằng giao diện tra cứu full-text trên hồ sơ đã số hóa
> sẽ giúp cán bộ bộ phận một cửa
> giảm thời gian tra cứu hồ sơ công dân từ 30 phút xuống dưới 1 phút.
> Chúng tôi sẽ biết mình đúng khi thấy 80% yêu cầu tra cứu được giải quyết trong <2 phút
> trong vòng 2 tuần sau khi có ≥5.000 hồ sơ trong hệ thống."

**Riskiest assumption:** Cán bộ sẽ thay đổi thói quen từ lục sổ giấy sang dùng hệ thống mới — adoption risk. Nhiều cán bộ lớn tuổi có thể kháng cự thay đổi.

**Cách test cheapest:** Shadowing 1 ngày tại bộ phận một cửa: quan sát quy trình tra cứu hiện tại, rồi demo prototype search trên 500 hồ sơ đã số hóa. Đo thời gian thực tế và phỏng vấn 3–5 cán bộ: "Nếu hệ thống này có sẵn, bạn có dùng thay sổ giấy không? Điều gì khiến bạn ngại dùng?"

### Hypothesis 3 — Human-in-the-loop review (In-Scope #3)
> "Chúng tôi tin rằng giao diện review-and-confirm với highlight confidence thấp
> sẽ giúp cán bộ lưu trữ
> tin tưởng và chấp nhận kết quả OCR thay vì nhập lại từ đầu.
> Chúng tôi sẽ biết mình đúng khi thấy >70% kết quả OCR được accept hoặc sửa nhẹ (≤2 trường)
> trong vòng 2 tuần sử dụng."

**Riskiest assumption:** Cán bộ có đủ kỹ năng và kiên nhẫn để review kết quả OCR, thay vì cảm thấy "review mệt hơn nhập tay" và bỏ dùng.

**Cách test cheapest:** Usability test với 3 cán bộ: cho họ review 20 kết quả OCR (mix tốt và kém), đo thời gian review trung bình và hỏi preference: "Bạn thích review kết quả này hay nhập từ đầu hơn?"

---

## 4. PMF Scorecard

**Aha Moment:**
> Lần đầu tiên cán bộ nhập tên công dân vào ô tìm kiếm → hồ sơ gốc (bản scan khai sinh + metadata đã trích xuất: họ tên, ngày sinh, tên cha mẹ) hiện ra trong 3 giây — thay vì phải đi vào kho, lục tủ, tìm cặp mất 30 phút. Hành vi phản ánh Aha Moment: **cán bộ thực hiện lần tra cứu thành công đầu tiên và ngay lập tức tra cứu thêm hồ sơ thứ 2.**

**Actionable Metric:**
> **% cán bộ sử dụng hệ thống tra cứu ≥5 lần/ngày sau 2 tuần triển khai** (Daily Active Usage Rate). Metric này đo hành vi lặp lại — nếu cán bộ dùng lại nhiều lần/ngày, họ đã thấy giá trị thực sự. Cách đo: log số lần search/user/ngày từ hệ thống.

**PMF Method:**
> **Sean Ellis Test** — sau 2 tuần pilot, hỏi tất cả cán bộ đã dùng hệ thống:
> *"Bạn sẽ cảm thấy thế nào nếu ngày mai không còn dùng được hệ thống này nữa?"*
> - Rất thất vọng / Hơi thất vọng / Không thất vọng / Tôi đã không dùng rồi
>
> **Ngưỡng PMF:** >40% trả lời "Rất thất vọng"
>
> Kết hợp **Aha Moment tracking:** >60% cán bộ thực hiện tra cứu thành công lần đầu trong ngày đầu tiên được cấp tài khoản.
>
> **Thời điểm đo PMF lần đầu:** Tuần thứ 4 sau pilot (đủ thời gian hình thành thói quen)

**Vanity Metrics tôi sẽ không dùng:**
- Số lượng hồ sơ đã scan/upload — scan xong nhưng metadata sai thì vô dụng, không đo được giá trị
- Số lần đăng nhập hệ thống — đăng nhập ≠ thực sự tra cứu hoặc số hóa thành công
- Tổng số trang đã OCR — inflated bởi batch processing, không phản ánh cán bộ có dùng kết quả không

---

## 5. AI Critique Log

**Prompt đã dùng:** PRD Stress-Test Prompt (§4.1 trong sổ tay) — paste toàn bộ MVP Boundary + PRD Skeleton + Hypothesis Table.

**Điểm AI chỉ ra:**

1. **[Scope Creep] Human-in-the-loop Review UI có thể là Out-of-Scope** — AI argue rằng MVP có thể chỉ cần export CSV cho cán bộ review trên Excel, không cần build UI riêng.
   - **Action: Reject** — Lý do: Nếu dùng CSV/Excel, cán bộ không thể xem bản scan gốc bên cạnh metadata để đối chiếu → không tin kết quả → không dùng. Review UI là điều kiện cần cho adoption, không phải nice-to-have. Tuy nhiên, **partial accept:** UI chỉ cần ở mức tối giản (form + preview scan), không cần fancy.

2. **[AI Fallback Hole] Chưa xử lý edge case: hồ sơ bị cắt xén khi scan (cropped, skewed, thiếu góc)**
   - **Action: Accept** — Đã bổ sung vào Fallback UX: thêm pre-processing step phát hiện scan bị cắt/lệch và cảnh báo cán bộ scan lại trước khi chạy OCR. Trigger: khi document boundary detection cho confidence <70% hoặc phát hiện text bị cắt ở rìa.

3. **[Vanity Metric Trap] "Số hồ sơ số hóa thành công/ngày" có thể bị inflate** — nếu cán bộ accept hàng loạt mà không thực sự review → con số cao nhưng data quality thấp.
   - **Action: Accept** — Bổ sung metric phụ: **% hồ sơ cần correction sau khi đã confirm** (đo bằng spot-check random 5% hồ sơ đã confirm). Nếu >15% cần sửa → cán bộ đang "rubber-stamp" kết quả OCR.

4. **[Hypothesis Weakness] Hypothesis 2 (search adoption) thiếu baseline định lượng** — "30 phút tra cứu" là estimate, chưa có data thực tế.
   - **Action: Partial** — Đồng ý cần đo baseline thực tế trước khi chạy pilot. Nhưng con số 30 phút–nửa ngày đã được nhiều báo cáo Đề án 06 đề cập. Sẽ bổ sung: trong tuần đầu pilot, cán bộ ghi log thời gian tra cứu thủ công (3–5 case) để làm baseline chính xác.

5. **[AI Fallback Hole] GPT-4o-mini extraction có thể hallucinate metadata** — ví dụ: generate ngày sinh không có trong tài liệu gốc, hoặc "đoán" tên khi chữ không rõ.
   - **Action: Accept** — Bổ sung validation rule: (1) Cross-check ngày sinh phải nằm trong khoảng hợp lý (1900–2026), (2) Tên không được chứa ký tự đặc biệt hoặc dài bất thường, (3) Mọi trường extracted phải có tọa độ bounding box tương ứng trên ảnh gốc — nếu không map được → flag "uncertain".

**Thay đổi lớn nhất giữa Version A và Version B:**
> **Thay đổi 1 — Bổ sung validation layer chống hallucination cho GPT-4o-mini.** Version A chưa xử lý risk AI "đoán" metadata không có trong tài liệu. Version B thêm cross-validation rules và yêu cầu mọi trường phải có bounding box tương ứng.
>
> **Thay đổi 2 — Bổ sung metric phụ đo data quality.** Version A chỉ đo throughput (số hồ sơ/ngày), dễ bị inflate nếu cán bộ rubber-stamp. Version B thêm spot-check correction rate.
>
> **Thay đổi 3 — Chi tiết hóa Fallback UX.** Version A mô tả chung "highlight vàng", Version B phân biệt 3 trigger cụ thể (field-level low confidence, page-level low quality, unknown layout) với hành động khác nhau cho mỗi trigger.

---

## 6. Self-assessment

Mắt xích nào trong [MVP Boundary → PRD → Hypothesis → PMF] bạn đang yếu nhất?
> **Hypothesis** — dù đã viết đúng công thức và xác định riskiest assumption, toàn bộ ngưỡng metric (>90% accuracy, ≥150 hồ sơ/ngày, <2 phút tra cứu) đều là ước tính chưa được validate bằng dữ liệu thực tế. Đặc biệt, riskiest assumption (OCR accuracy trên tài liệu cũ viết tay) cần benchmark thực tế trước khi commit vào pilot — nếu accuracy chỉ 70% trên tài liệu cũ thì toàn bộ throughput target phải điều chỉnh lại.

Open questions tôi muốn giải đáp tiếp:
1. **OCR accuracy boundary:** Accuracy thực tế trên tài liệu viết tay trước 2000 là bao nhiêu? Có cần tách riêng pipeline cho tài liệu viết tay (handwriting recognition) vs in (printed text)?
2. **Adoption friction:** Cán bộ lớn tuổi (>50 tuổi, chiếm ~40% cán bộ cấp xã) có chấp nhận quy trình mới không? Cần đào tạo bao lâu?
3. **On-premise deployment complexity:** Deploy PaddleOCR trên server cấp huyện (thường cấu hình thấp) có feasible không? Cần GPU hay CPU đủ?
