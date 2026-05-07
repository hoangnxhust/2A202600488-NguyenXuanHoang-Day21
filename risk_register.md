# Risk Register (Thủ công) - ZenPrep AI

**1. Rủi ro Vendor: API của iPOS/MISA thay đổi**
* **If** hệ thống POS thay đổi policy không cho ZenPrep truy cập dữ liệu mua bán qua API.
* **Then** hệ thống mất nguồn dữ liệu "cứng" đầu vào để chạy mô hình dự báo.
* **Leading to:** Mất **3 tháng runway** (thời gian bù MRR giảm và thuyết phục khách hàng chuyển sang import file Excel).
* **Score:** Likelihood (3) x Impact (3) = **9 (Mitigate)**

**2. Rủi ro Customer-facing: AI Hallucination (KILL ZONE) 🛑**
* **If** LLM bịa ra một sự kiện (ví dụ: bão lớn) và khuyên bếp trưởng giảm 50% nguyên liệu.
* **Then** nhà hàng thiếu đồ ăn bán cho khách, khách review 1 sao hàng loạt.
* **Leading to:** Mất **5 tháng runway** (Tiền đền bù hợp đồng + PR khủng hoảng + VC rút vốn).
* **Score:** Likelihood (4) x Impact (5) = **20 (KILL ZONE)**

**3. Rủi ro Founder Bandwidth: Đứt gãy vận hành**
* **If** Tech Founder (người nắm toàn bộ key server) ốm nặng 3 ngày đúng lúc server sập.
* **Then** hệ thống dự báo không trả kết quả lúc 5h sáng, khách hàng gián đoạn 3 ngày.
* **Leading to:** Mất **1 tháng runway** (Chi phí support và giảm giá đền bù tháng đó).
* **Score:** Likelihood (2) x Impact (1) = **2 (Watch)**
