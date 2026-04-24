# Day 17 Submission — Version A (End-of-session)
**Student:** Bùi Minh Ngọc — 2A202600354
**Date:** 25/04/2026
**Product idea:** Nền tảng OCR + AI số hóa và dữ liệu hóa thông minh kho hồ sơ giấy hành chính nhà nước Việt Nam

---

## 1. MVP Boundary Sheet

**Riskiest Assumption:**
> Cán bộ văn thư cấp xã/huyện sẽ tin tưởng và sử dụng kết quả OCR tự động thay vì nhập tay — dù tài liệu hành chính cũ (viết tay, giấy ố, mực nhòe) có thể cho accuracy chưa hoàn hảo.

**In-Scope** (tối đa 3):
- [ ] **OCR trích xuất metadata từ hồ sơ hộ tịch scan** — test giả định: AI có thể nhận diện và trích xuất chính xác (>90%) các trường metadata cốt lõi (họ tên, ngày sinh, số CCCD, ngày lập) từ mẫu giấy khai sinh/kết hôn scan
- [ ] **Giao diện tra cứu full-text search** — test giả định: cán bộ sẽ thực sự dùng search thay vì lục kho giấy, và thời gian tra cứu giảm từ 30 phút xuống dưới 1 phút
- [ ] **Human-in-the-loop review UI** — test giả định: cán bộ sẵn sàng review và xác nhận kết quả OCR (thay vì nhập lại từ đầu) khi hệ thống flag confidence thấp

**Out-of-Scope:**
- Tự động chuẩn hóa dữ liệu theo schema CSDL quốc gia — lý do: cần hiểu rõ API/schema đích trước
- Hỗ trợ nhiều loại hồ sơ (đất đai, xây dựng, tư pháp) — lý do: mỗi loại có format khác nhau, MVP chỉ cần chứng minh giá trị với 1 loại
- Tích hợp trực tiếp với phần mềm một cửa (iGate, Viettel) — lý do: cần partnership và API access
- Batch processing hàng nghìn hồ sơ/ngày — lý do: MVP cần chứng minh accuracy trước throughput
- Dashboard thống kê tiến độ số hóa — lý do: nice-to-have, không cần để test hypothesis

**Non-Goals:**
- Thay thế phần mềm một cửa điện tử hiện tại (VNPT iGate, Viettel) — sản phẩm bổ sung, không cạnh tranh
- Xử lý hồ sơ mật hoặc có phân loại bảo mật đặc biệt — vượt scope compliance giai đoạn MVP

---

## 2. PRD Skeleton

### Problem Statement
> Cán bộ văn thư–lưu trữ tại UBND cấp huyện/xã đang mất 30 phút đến nửa ngày mỗi lần tra cứu hồ sơ giấy khi công dân yêu cầu xác nhận/cấp lại giấy tờ, đồng thời phải hoàn thành số hóa hàng chục nghìn hồ sơ theo deadline pháp lý (Thông tư 05/2025) với nguồn nhân lực chỉ 1–2 người kiêm nhiệm — gây trễ thủ tục, phiền hà cho dân, và rủi ro xử lý kỷ luật cho cán bộ.

### Target User
> Chị Lan, 42 tuổi, cán bộ văn thư kiêm lưu trữ tại UBND xã Phú Thịnh, huyện Phú Ninh, Quảng Nam. Quản lý ~35.000 hồ sơ hộ tịch tích lũy từ năm 1995. Mỗi ngày tiếp nhận 15–30 yêu cầu tra cứu từ công dân. Sử dụng máy tính thành thạo mức cơ bản (Word, Excel, phần mềm một cửa). Đang chịu áp lực từ UBND huyện phải hoàn thành số hóa 100% hồ sơ hộ tịch trước Q4/2026.

### User Stories

**Story 1:**
> As a cán bộ văn thư tại bộ phận một cửa, I want nhập tên hoặc số CCCD của công dân vào ô tìm kiếm và nhận kết quả hồ sơ hộ tịch gốc (bản scan + metadata đã trích xuất) trong vòng 5 giây, so that I can tra cứu và xác nhận thông tin ngay trong buổi tiếp dân thay vì hẹn họ quay lại sau 2–3 ngày.

**Story 2:**
> As a cán bộ lưu trữ được giao nhiệm vụ số hóa, I want upload một batch giấy khai sinh scan và hệ thống tự động trích xuất metadata (họ tên, ngày sinh, nơi sinh, tên cha mẹ, số đăng ký) rồi hiển thị kết quả để tôi review và xác nhận, so that I can số hóa 200 hồ sơ/ngày thay vì 40 hồ sơ/ngày khi nhập tay — hoàn thành target 35.000 hồ sơ trong 6 tháng thay vì 3 năm.

### AI-Specific

**Model Selection:**
- Model: PaddleOCR fine-tuned + GPT-4o-mini (structured extraction)
- Lý do chọn: PaddleOCR vì hỗ trợ tốt tiếng Việt có dấu, open-source (deploy on-premise được), đã có pre-trained model cho layout analysis. GPT-4o-mini cho structured extraction vì cần hiểu ngữ cảnh mẫu biểu để map đúng trường.
- Trade-offs chấp nhận: Latency cao hơn (2–5 giây/trang thay vì <1 giây) do pipeline 2 bước; chi phí API GPT-4o-mini cho extraction (~$0.01/trang)
- Trade-offs không chấp nhận: Accuracy dưới 85% trên tài liệu in rõ; gửi dữ liệu cá nhân công dân lên cloud nước ngoài

**Data Requirements:**
- Nguồn: Hồ sơ hộ tịch scan (JPEG/PDF) từ máy scan tại UBND
- Owner: UBND xã/huyện sở hữu dữ liệu gốc
- Update frequency: Batch (hàng ngày hoặc hàng tuần khi có đợt số hóa)
- Rủi ro data quality: Tài liệu cũ trước 2000 thường viết tay, giấy ố vàng, mực nhòe → accuracy giảm đáng kể

**Fallback UX:**
- Chiến lược: **Human-in-the-loop**
- Trigger: Khi confidence score của OCR < 80% cho bất kỳ trường metadata nào, hoặc khi hệ thống phát hiện >20% ký tự không nhận diện được
- Hành động: Trường có confidence thấp được highlight màu vàng, hiển thị bản scan gốc bên cạnh để cán bộ đối chiếu và sửa trực tiếp
- User options: (1) Chấp nhận kết quả OCR, (2) Sửa trực tiếp trên form, (3) Đánh dấu "cần xử lý sau" để chuyên viên CNTT review

### Success Metrics
- Primary metric: Số hồ sơ được số hóa thành công (metadata trích xuất + cán bộ confirm) / ngày
- Ngưỡng thành công: ≥150 hồ sơ/ngày/người (gấp 3x so với nhập tay ~40–50 hồ sơ/ngày)
- Timeframe: 4 tuần sau khi pilot bắt đầu

### Dependencies & Constraints
- Máy scan chất lượng tối thiểu 300 DPI tại UBND
- Kết nối mạng nội bộ (nếu deploy on-premise) hoặc internet ổn định (nếu dùng cloud)
- Quy định bảo mật dữ liệu cá nhân — không gửi PII ra ngoài hệ thống nội bộ
- Timeline: Pilot trong 8 tuần tại 2 UBND xã

---

## 3. Hypothesis Table

### Hypothesis 1 (OCR trích xuất metadata)
> "Chúng tôi tin rằng hệ thống OCR fine-tuned cho mẫu giấy khai sinh
> sẽ giúp cán bộ lưu trữ tại UBND xã
> đạt được tốc độ số hóa gấp 3x so với nhập tay.
> Chúng tôi sẽ biết mình đúng khi thấy số hồ sơ số hóa thành công đạt ≥150/ngày/người
> trong vòng 4 tuần sau khi bắt đầu pilot."

Riskiest assumption: OCR có thể đạt accuracy >90% trên giấy khai sinh scan thực tế (bao gồm tài liệu cũ viết tay, giấy ố) — chưa có benchmark cho tài liệu hành chính tiếng Việt cụ thể.

Cách test cheapest: Thu thập 100 mẫu giấy khai sinh scan từ 1 UBND xã (mix tài liệu mới và cũ), chạy OCR pipeline, đo accuracy so với ground truth do cán bộ confirm. Chi phí: 1–2 tuần engineering + 1 buổi làm việc với UBND.

### Hypothesis 2 (Tra cứu full-text search)
> "Chúng tôi tin rằng giao diện tra cứu full-text
> sẽ giúp cán bộ bộ phận một cửa
> giảm thời gian tra cứu hồ sơ công dân từ 30 phút xuống dưới 1 phút.
> Chúng tôi sẽ biết mình đúng khi thấy 80% yêu cầu tra cứu được giải quyết trong <2 phút
> trong vòng 2 tuần sau khi có ≥5.000 hồ sơ trong hệ thống."

Riskiest assumption: Cán bộ sẽ thực sự chuyển sang dùng hệ thống tra cứu mới thay vì tiếp tục lục sổ giấy theo thói quen — adoption risk.

Cách test cheapest: Ngồi cạnh cán bộ một cửa trong 1 ngày, quan sát quy trình tra cứu hiện tại, rồi demo prototype tra cứu trên 500 hồ sơ đã số hóa — đo thời gian và hỏi willingness to switch.

---

## 4. PMF Scorecard

**Aha Moment:**
> Lần đầu tiên cán bộ nhập tên công dân vào ô tìm kiếm → hồ sơ gốc (bản scan + metadata) hiện ra trong 3 giây — thay vì phải đi vào kho, lục tủ, tìm cặp mất 30 phút.

**Actionable Metric:**
> % cán bộ sử dụng hệ thống tra cứu ≥5 lần/ngày sau 2 tuần triển khai (Daily Active Usage Rate)

**PMF Method:**
> Sean Ellis Test — hỏi cán bộ đã dùng hệ thống 2 tuần: "Nếu ngày mai không còn dùng được hệ thống này, bạn sẽ cảm thấy thế nào?"
> Ngưỡng thành công: >40% trả lời "Rất thất vọng"

**Vanity Metrics tôi sẽ không dùng:**
- Số lượng hồ sơ đã scan (không đo được giá trị thực — scan xong nhưng metadata sai thì vô dụng)
- Số lần đăng nhập hệ thống (đăng nhập ≠ thực sự tra cứu thành công)

---

## 5. AI Critique Log

*(Chưa chạy AI Stress-Test — sẽ hoàn thành trong Version B)*

---

## 6. Self-assessment

Mắt xích nào trong [MVP Boundary → PRD → Hypothesis → PMF] bạn đang yếu nhất?
> **Hypothesis** — chưa có data thực tế để validate riskiest assumption (OCR accuracy trên tài liệu cũ). Toàn bộ ngưỡng metric (>90% accuracy, ≥150 hồ sơ/ngày) đều là ước tính, cần benchmark thực tế.

Open questions:
1. OCR accuracy trên tài liệu viết tay trước năm 2000 thực tế là bao nhiêu? Có cần phương án xử lý riêng (ví dụ: chuyển hẳn sang nhập tay cho loại này)?
2. Cán bộ cấp xã có đủ kỹ năng để review và confirm kết quả OCR không, hay cần đào tạo trước?
