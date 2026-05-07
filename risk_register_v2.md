# AI-Augmented Risk Register (Top 10) - ZenPrep AI

**1. iPOS API Rate Limit Cutoff (Type: Vendor) - KILL ZONE 🛑**
* **If:** Nền tảng POS coi việc kéo data liên tục là tấn công DDoS và khóa IP / **Then:** Không có data cập nhật.
* **Leading to:** 4 tháng runway.
* **Score:** L(4) x I(4) = 16. 
* **Mitigation:** Ký hợp đồng Data-sharing B2B; Code tính năng Import Excel dự phòng; Kéo data vào giờ off-peak (2h sáng).

**2. Override Loop Corruption (Type: Customer-facing) - KILL ZONE 🛑**
* **If:** Bếp trưởng cố tình Override thành con số sai liên tục / **Then:** AI học lại từ data rác và dự báo sai hàng loạt.
* **Leading to:** 5 tháng runway.
* **Score:** L(4) x I(5) = 20. 
* **Mitigation:** Cấp trọng số (weight) thấp cho Override thủ công; Gắn cờ cảnh báo cho Quản lý nếu Bếp trưởng sửa >30%.

**3. Weather/Event Data Hallucination (Type: Customer-facing) - KILL ZONE 🛑**
* **If:** LLM hiểu sai một sự kiện nhỏ thành sự kiện chấn động / **Then:** Nhà hàng nhập dư thừa nguyên liệu giá cao.
* **Leading to:** 6 tháng runway.
* **Score:** L(3) x I(5) = 15.
* **Mitigation:** Thiết lập "Safe Range" hard-code (không vượt sức chứa nhà hàng); Cảnh báo qua SMS cho Founder nếu lượng dự báo vượt 200%.

**4. Privacy Violation (Type: Regulatory) - KILL ZONE 🛑**
* **If:** Thông tin khách hàng (từ POS) vô tình bị đẩy lên Public LLM / **Then:** Bị kiện vì vi phạm bảo mật dữ liệu.
* **Leading to:** 10 tháng runway.
* **Score:** L(2) x I(5) = 10 (Nhưng tiềm ẩn tử vong tức tì).
* **Mitigation:** Setup pipeline ẩn danh (anonymize) mọi data trước khi đưa vào CSDL; Chỉ dùng Enterprise LLM.

**5. OpenAI/Gemini Deprecation or 5x Price Hike (Type: Vendor) - KILL ZONE 🛑**
* **If:** Google đột ngột bỏ Gemini 1.5 Flash hoặc tăng giá API 5 lần / **Then:** Lỗ vốn trên mỗi User (âm Unit Economics).
* **Leading to:** 3 tháng runway.
* **Score:** L(3) x I(4) = 12.
* **Mitigation:** Abstract LLM layer (sẵn sàng chuyển sang Claude 3 Haiku trong 24h); Cache các response ngoại cảnh trùng lặp.

**6. Cloud Provider Down (Type: Vendor) - Watch**
* **If:** GCP sập đúng 5:00 sáng / **Then:** Dashboard không hiển thị kịp cho ca sơ chế.
* **Leading to:** 2 tháng runway / **Score:** L(1) x I(3) = 3.

**7. OpenWeather API inaccuracies (Type: Vendor) - Mitigate**
* **If:** API thời tiết báo sai / **Then:** Dự báo bị lệch biên độ 10%.
* **Leading to:** <1 tháng runway / **Score:** L(3) x I(2) = 6.

**8. Founder Burnout/Bus Factor (Type: Founder-bandwidth) - Watch**
* **If:** Founder đột ngột không thể làm việc / **Then:** Không có ai xử lý server sập.
* **Leading to:** 2 tháng runway / **Score:** L(2) x I(2) = 4.

**9. Competitor UI Copying (Type: Reputational) - Accept**
* **If:** Đối thủ chép giao diện Dashboard / **Then:** Mất đi một phần tính độc quyền.
* **Leading to:** <1 tháng runway / **Score:** L(2) x I(1) = 2.

**10. Staff Sabotage (Type: Customer-facing) - Mitigate**
* **If:** Nhân viên bếp cố tình phá hoại việc đối soát để chứng minh AI vô dụng / **Then:** App mất tín nhiệm trong mắt Quản lý.
* **Leading to:** 2 tháng runway / **Score:** L(3) x I(3) = 9.