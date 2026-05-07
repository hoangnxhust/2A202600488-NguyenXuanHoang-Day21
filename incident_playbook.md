# Founder Incident Playbook - ZenPrep AI

*Tình huống: 9h30 sáng, Quản lý chuỗi bóc phốt trên Facebook Group: "ZenPrep AI xúi làm 80kg bò Wagyu vì nói có trận bóng đá ảo, nhà hàng phải đổ bỏ".*

## Bước 1: Verify (0 - 5 phút)
* Mở dashboard **LangFuse/Helicone**.
* Lọc theo User_ID của bếp trưởng và khoảng thời gian 4:00 - 6:00 sáng nay.
* Kiểm tra prompt gốc và response để xác định đây là lỗi AI Hallucination thật hay do khách hàng cố tình Photoshop/nhập sai số.

## Bước 2: Stop the bleeding (5 - 15 phút)
* **Lựa chọn:** Thực hiện **Soft kill**.
* **Hành động:** Bật Feature Flag tắt module "Phân tích ngoại cảnh bằng LLM Gemini" trên toàn hệ thống. App tự động fallback về chế độ chỉ dùng Prophet dự báo theo lịch sử để các nhà hàng khác không bị ảnh hưởng. (Tránh Hard kill làm sập app 100%).

## Bước 3: Customer Communication (15 - 30 phút)
* Gửi Zalo/Email trực tiếp từ Founder:
> "Chào anh/chị [Tên], em là Hoàng, Founder của ZenPrep. Em đã trực tiếp kiểm tra log và xác nhận sáng nay hệ thống AI nhận diện sai sự kiện ngoại cảnh. Em đã ngay lập tức tắt tính năng này để hệ thống chạy dự báo lịch sử an toàn. Em xin hoàn trả 100% chi phí 80kg bò thừa ngay hôm nay không cần thủ tục. Chiều nay 2h em xin phép gọi điện cho anh để trực tiếp xin lỗi ạ. - Hoàng (09xx.xxx.xxx)"

## Bước 4: Public Response (Trong vòng 1 giờ)
* Đăng Twitter/Facebook ngắn gọn đính chính dưới tư cách Founder:
> "Sáng nay module phân tích thời tiết của ZenPrep AI gặp lỗi cục bộ. Chúng tôi đã đưa hệ thống về chế độ an toàn (fallback) và bồi thường 100% thiệt hại cho khách hàng bị ảnh hưởng. Xin lỗi vì sự bất tiện này."
