# Bài 1: Phân Tích & Lựa Chọn Chiến Lược Tài Liệu Hóa (Dạng Phân tích)

**1. Mục tiêu:**
Đánh giá năng lực tư duy chọn lọc công cụ AI phù hợp (Antigravity vs. VSCode + Copilot) để phân tích nghiệp vụ từ các dự án có mã nguồn lớn.

**Đáp án:** Phương án được chọn là **Phương án B**.

**Phân tích lý do chọn Phương án B (Tối ưu nhất):**
- **Hiểu toàn cảnh kiến trúc (Context-awareness):** Antigravity với khả năng index toàn bộ thư mục `Guai-api` sẽ duy trì được ngữ cảnh xuyên suốt từ Controller -> Service -> Repository -> Security Filter. AI hiểu được bức tranh tổng thể và sự liên kết giữa các file, từ đó vẽ ra luồng Checkout trơn tru và chính xác mà không bị đứt đoạn.
- **Tiết kiệm thời gian và tự động hóa cao:** Chỉ cần một prompt đóng vai trò (System Analyst) với mục tiêu rõ ràng (đặc tả Use Case theo chuẩn SRS), AI sẽ tự động duyệt qua các file cần thiết và trả về kết quả định dạng chuẩn, không tốn công copy-paste thủ công.
- **Tránh "Hallucination":** Do AI có quyền truy cập trực tiếp vào source code hiện tại trong workspace, kết quả trả về sẽ bám sát 100% logic đang chạy, không tự bịa ra logic.

**Phân tích lỗ hổng logic/rủi ro của 2 phương án còn lại:**
- **Phương án A (Copilot Chat từng đoạn code):** 
  - *Rủi ro thất thoát ngữ cảnh (Context Loss):* Rất cao. Copilot Chat thường chỉ tập trung vào file đang mở hoặc đoạn code được bôi đen. Khi logic trải dài qua nhiều tầng, Copilot không thể tự động móc nối logic từ Filter sang Controller rồi xuống Repository nếu bạn không mớm từng phần một.
  - *Tính lắp ghép kém:* Bạn phải tự tổng hợp lại các câu trả lời rời rạc của AI thành một tài liệu SRS thống nhất, mất rất nhiều thời gian và dễ sai sót.
- **Phương án C (Copy thủ công vào Web Chat):**
  - *Rủi ro giới hạn Token và "quên" ngữ cảnh:* Các đoạn code Java của 5 file có thể rất dài, vượt qua hoặc chiếm phần lớn cửa sổ ngữ cảnh (context window). LLM dễ bị mất tập trung, "quên" phần code ở đầu và sinh ra kết quả sai lệch.
  - *Khó cập nhật và dễ sai sót thủ công:* Việc copy/paste 5 file dễ dẫn đến copy thiếu. Hơn nữa, nếu code cập nhật, bạn phải làm lại quá trình này từ đầu, không tận dụng được sức mạnh tự động hóa của IDE tích hợp.
