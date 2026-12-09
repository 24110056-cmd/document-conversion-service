# 04 — Đặc Tả Kỹ Thuật Lõi Chuyển Đổi Tài Liệu (Headless LibreOffice Specs)

- **Môn học:** Điện toán đám mây (CLCO332779) — Đợt 2, HK1 2026–2027
- **Đề tài:** Document Format Conversion Service (DOCX/XLSX → PDF, Images) on AWS Lambda
- **Sinh viên thực hiện:** Đào Nguyên Phương Thảo — MSSV: `24110056`
- **Nhóm:** Serverless (Thực hiện cá nhân)
- **Môi trường:** AWS Lambda Container Image (`RAM ≥ 2048 MB`, `us-east-1`)

---

## 1. Ma trận định dạng chuyển đổi hỗ trợ (Supported Format Matrix)

Hệ thống tiếp nhận tệp văn phòng đầu vào có dung lượng **≤ 20 MB** và thực hiện chuyển đổi theo các nhánh sau:

| Định dạng nguồn | Định dạng đích | Cơ chế chuyển đổi trên Headless LibreOffice | Ghi chú kỹ thuật |
| :--- | :--- | :--- | :--- |
| **`.docx`** (Word) | **`.pdf`** | Chuyển đổi trực tiếp 1 bước: `libreoffice --headless --convert-to pdf` | Giữ nguyên bố cục trang, bảng biểu và định dạng văn bản. |
| **`.docx`** (Word) | **`.png` / `.jpg`** | Chuyển đổi 2 bước: `DOCX → PDF` (LibreOffice) sau đó `PDF → Images` (`pdftoppm` / `pdf2image`) | Hỗ trợ xuất từng trang tài liệu thành ảnh độ phân giải cao. |
| **`.xlsx`** (Excel) | **`.pdf`** | Chuyển đổi trực tiếp: `libreoffice --headless --convert-to pdf` | Tự động ngắt trang theo vùng in (Print Area) của bảng tính. |
| **`.xlsx`** (Excel) | **`.png` / `.jpg`** | Chuyển đổi 2 bước: `XLSX → PDF` sau đó xuất từng sheet/trang ra ảnh | Tránh lỗi mất định dạng khung bảng khi xuất ảnh trực tiếp từ Calc. |

---

## 2. Thiết kế môi trường thực thi Lambda Container

Do môi trường AWS Lambda chuẩn chỉ cung cấp hệ điều hành tối giản và giới hạn gói ZIP 250 MB, Container Image của Converter Worker cần đáp ứng các đặc tả kỹ thuật sau:
1. **Quản lý không gian làm việc tạm (`/tmp`):**
   - Toàn bộ thao tác tải tệp từ S3 và xuất tệp trung gian đều thực hiện trong thư mục riêng biệt `/tmp/<file_id>/`.
   - Cấu hình biến môi trường `HOME=/tmp` (hoặc tham số `-env:UserInstallation=file:///tmp/lo_profile`) để LibreOffice có quyền ghi thư mục cấu hình tạm trên hệ thống tệp chỉ-đọc (read-only) của Lambda.
   - Bắt buộc giải phóng dung lượng (`shutil.rmtree`) thư mục `/tmp/<file_id>/` trong khối `finally` sau mỗi lần chạy để tránh đầy dung lượng `/tmp` khi Lambda tái sử dụng container (Warm Start).
2. **Hỗ trợ bộ font chữ tiếng Việt (Unicode Fonts):**
   - Cài đặt sẵn các gói font tiêu chuẩn (`fonts-dejavu`, `fonts-liberation`, `fonts-noto-core`) trong `Dockerfile` nhằm tránh lỗi vỡ chữ hoặc hiển thị ký tự ô vuông (`□□□`) khi render văn bản tiếng Việt sang PDF/Ảnh.
3. **Cấu hình tài nguyên tính toán:**
   - **Memory:** `2048 MB` (2 GB) — đảm bảo đủ RAM nạp bộ thư viện LibreOffice và xử lý tệp `DOCX`/`XLSX` lên tới 20 MB.
   - **Timeout:** `180 seconds` (3 phút) — nằm gọn trong ngưỡng `Visibility timeout = 300s` của SQS Main Queue để tránh trùng lặp tác vụ.

---

## 3. Cơ chế đo lường thời gian & Xử lý tệp hỏng (Timing & Error Handling)

### 3.1. Đo lường hiệu năng theo từng loại tệp (Per-File-Type Timing)
Worker ghi nhận 3 mốc thời gian độc lập (đơn vị: mili-giây) cho mỗi tác vụ để phục vụ phân tích hiệu năng ở Tuần 4:
- `download_ms`: Thời gian tải tệp nguồn từ S3 về `/tmp`.
- `convert_ms`: Thời gian thực thi tiến trình chuyển đổi (phân tách thống kê theo `file_type`: `docx` vs `xlsx` và `target_format`: `pdf` vs `image`).
- `upload_ms`: Thời gian đẩy tệp kết quả từ `/tmp` lên S3 `output/`.

### 3.2. Xử lý lỗi tệp hỏng (Corrupt-File Error Handling)
Các trường hợp tệp đầu vào bị lỗi (tệp 0 byte, sai phần mở rộng giả mạo, cấu trúc XML bên trong bị hỏng, hoặc tệp đặt mật khẩu bảo vệ) được xử lý theo quy trình 3 lớp:
1. **Kiểm tra sơ bộ (Pre-Validation):** Xác minh kích thước tệp (`> 0 byte` và `≤ 20 MB`) và kiểm tra chữ ký định dạng (magic bytes / cấu trúc ZIP hợp lệ của `.docx`, `.xlsx`) trước khi gọi LibreOffice.
2. **Bắt lỗi tiến trình (Subprocess Guard):** Thiết lập `timeout` cho lệnh `subprocess.run(..., check=True)` và kiểm tra sự tồn tại của tệp đầu ra sau khi tiến trình kết thúc.
3. **Cô lập qua SQS DLQ:** Khi phát hiện tệp hỏng, Worker ghi log chi tiết mã lỗi (`CORRUPT_FILE_ERROR`) và ném ngoại lệ (raise exception) để SQS thử lại tối đa 2 lần trước khi đẩy bản tin vào **doc-conversion-dlq-24110056**, ngăn chặn vòng lặp vô hạn gây tiêu tốn ngân sách.

---

## 4. Khai báo minh bạch sử dụng AI
- **Hỗ trợ từ AI (LLM):** Tham khảo các lưu ý kỹ thuật khi chạy Headless LibreOffice trên AWS Lambda (cấu hình `HOME=/tmp`, dọn dẹp `/tmp` tránh đầy bộ nhớ khi Warm Start và cài gói font tiếng Việt).
- **Tự thực hiện bởi sinh viên:** Thiết kế ma trận định dạng chuyển đổi, quy trình đo thời gian 3 giai đoạn và cơ chế xử lý lỗi 3 lớp phù hợp với yêu cầu đề tài.
