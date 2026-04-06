# Ngày 1 — Bài Tập & Phản Ánh
## Nền Tảng LLM API | Phiếu Thực Hành

**Thời lượng:** 1:30 giờ  
**Cấu trúc:** Lập trình cốt lõi (60 phút) → Bài tập mở rộng (30 phút)

---

## Phần 1 — Lập Trình Cốt Lõi (0:00–1:00)

Chạy các ví dụ trong Google Colab tại: https://colab.research.google.com/drive/172zCiXpLr1FEXMRCAbmZoqTrKiSkUERm?usp=sharing

Triển khai tất cả TODO trong `template.py`. Chạy `pytest tests/` để kiểm tra tiến độ.

**Điểm kiểm tra:** Sau khi hoàn thành 4 nhiệm vụ, chạy:
```bash
python template.py
```
Bạn sẽ thấy output so sánh phản hồi của GPT-4o và GPT-4o-mini.

---

## Phần 2 — Bài Tập Mở Rộng (1:00–1:30)

### Bài tập 2.1 — Độ Nhạy Của Temperature
Gọi `call_openai` với các giá trị temperature 0.0, 0.5, 1.0 và 1.5 sử dụng prompt **"Hãy kể cho tôi một sự thật thú vị về Việt Nam."**

**Bạn nhận thấy quy luật gì qua bốn phản hồi?** (2–3 câu)
> Khi temperature tăng từ 0.0 lên 1.5, các phản hồi trở nên đa dạng, sáng tạo và đôi lúc ít nhất quán hơn. Ở mức 0.0, câu trả lời rất tập trung và rập khuôn; trong khi ở mức 1.5, mô hình có thể sinh ra các từ ngữ phá cách hoặc thậm chí sai ngữ pháp/logic (hallucination).

**Bạn sẽ đặt temperature bao nhiêu cho chatbot hỗ trợ khách hàng, và tại sao?**
> Tôi sẽ đặt temperature ở mức thấp, khoảng 0.0 đến 0.3. Lý do là chatbot hỗ trợ khách hàng cần sự chính xác, nhất quán và đáng tin cậy cao, tránh việc tự bịa ra thông tin làm ảnh hưởng đến trải nghiệm khách hàng.

---

### Bài tập 2.2 — Đánh Đổi Chi Phí
Xem xét kịch bản: 10.000 người dùng hoạt động mỗi ngày, mỗi người thực hiện 3 lần gọi API, mỗi lần trung bình ~350 token.

**Ước tính xem GPT-4o đắt hơn GPT-4o-mini bao nhiêu lần cho workload này:**
> Dựa trên chi phí ($0.010 cho GPT-4o và $0.0006 cho GPT-4o-mini trên mỗi 1K token đầu ra), GPT-4o đắt hơn GPT-4o-mini khoảng 16.67 lần ($0.010 / $0.0006).

**Mô tả một trường hợp mà chi phí cao hơn của GPT-4o là xứng đáng, và một trường hợp GPT-4o-mini là lựa chọn tốt hơn:**
> GPT-4o xứng đáng khi xử lý các suy luận phức tạp, phân tích dữ liệu chuyên sâu hoặc viết code lập trình. Ngược lại, GPT-4o-mini là lựa chọn tốt hơn cho các tác vụ đơn giản, lặp đi lặp lại như phân loại văn bản, tóm tắt đoạn văn ngắn hoặc các chức năng nội bộ không yêu cầu suy luận phức tạp.

---

### Bài tập 2.3 — Trải Nghiệm Người Dùng với Streaming
**Streaming quan trọng nhất trong trường hợp nào, và khi nào thì non-streaming lại phù hợp hơn?** (1 đoạn văn)
> Streaming quan trọng nhất khi xây dựng các chatbot tương tác trực tiếp với người dùng (UX) nơi thời gian chờ phản hồi dài có thể gây nản chí; việc hiển thị ngay lập tức từng token giúp người dùng cảm thấy hệ thống đang hoạt động và phản hồi liên tục. Ngược lại, non-streaming phù hợp hơn trong các pipeline xử lý nền (batch processing), hoặc khi cần nhận toàn bộ cấu trúc dữ liệu JSON đầy đủ một lần trước khi phân tích và lưu vào cơ sở dữ liệu.


## Danh Sách Kiểm Tra Nộp Bài
- [x] Tất cả tests pass: `pytest tests/ -v`
- [x] `call_openai` đã triển khai và kiểm thử
- [x] `call_openai_mini` đã triển khai và kiểm thử
- [x] `compare_models` đã triển khai và kiểm thử
- [x] `streaming_chatbot` đã triển khai và kiểm thử
- [x] `retry_with_backoff` đã triển khai và kiểm thử
- [x] `batch_compare` đã triển khai và kiểm thử
- [x] `format_comparison_table` đã triển khai và kiểm thử
- [x] `exercises.md` đã điền đầy đủ
- [x] Sao chép bài làm vào folder `solution` và đặt tên theo quy định 
