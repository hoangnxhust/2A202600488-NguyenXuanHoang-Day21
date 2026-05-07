# 3 R's of Governance - ZenPrep AI

**Rủi ro trọng tâm:** AI (Gemini 1.5 Flash) bịa ra dữ liệu (hallucination) khiến dự báo sai lệch trầm trọng, hoặc nhân viên vô tình rò rỉ dữ liệu POS (thông tin khách hàng) lên bản public.

## R1 — RULES (Quy định trên 1 trang Notion)
* **Cấm:** KHÔNG copy/paste dữ liệu hoá đơn, thông tin định danh khách hàng từ POS vào ChatGPT/Gemini bản public. KHÔNG đẩy prompt mới lên Production khi chưa qua Shadow Testing.
* **Cho phép:** CHỈ DÙNG tài khoản Google Cloud Vertex AI / Enterprise đã được setup sẵn bởi công ty (để đảm bảo dữ liệu không bị dùng để train model).
* **Hậu quả:** Vi phạm lần 1 -> Founder nhắc nhở 1-1. Vi phạm lần 2 -> Sa thải ngay lập tức.
* **Cập nhật:** Policy được lưu tại Notion `[AI Safety Rules - ZenPrep]`.

## R2 — RAILS (Chặn tự động bằng công nghệ)
* **Tool 1 (Chặn rò rỉ dữ liệu):** Cài NextDNS hoặc Chrome Admin Policy block truy cập ChatGPT/Gemini bản public trên toàn bộ máy tính công ty. (Chi phí: $0 - $40/tháng).
* **Tool 2 (Audit log & chặn sai số):** Dùng LangFuse/Helicone log 100% prompt/response. Hard-code rule: Nếu AI dự báo lệch >30% so với mô hình Prophet, tự động chặn và chuyển sang giao diện Fallback. (Chi phí: $0 - $50/tháng).

## R3 — RITUAL (Hành vi thường xuyên)
* **Friday 30' Risk Review:** Chiều thứ Sáu hàng tuần, Tech Lead và Founder họp review LangFuse xem có request nào AI bị hallucinate hay bị khách hàng chê không.
* **Customer Friday:** Founder gọi cho 1 quản lý nhà hàng/tuần hỏi: "Tuần này có ngày nào AI đưa ra con số vô lý khiến anh giật mình không?"
