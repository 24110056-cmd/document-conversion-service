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
| **`.docx`** (Word) | **`.pdf`** | Chuyển đổi trực tiếp 1 bước: `libreoffice --headless --convert-to pdf` | Cố gắng bảo toàn bố cục trang, bảng biểu và định dạng văn bản. |
| **`.docx`** (Word) | **`.png` / `.jpg`** | Chuyển đổi 2 bước: `DOCX → PDF` (LibreOffice) sau đó `PDF → Images` (`pdftoppm`) | Hỗ trợ xuất từng trang tài liệu thành ảnh độ phân giải cao. |
| **`.xlsx`** (Excel) | **`.pdf`** | Chuyển đổi trực tiếp: `libreoffice --headless --convert-to pdf` | Xuất bảng tính theo thiết lập vùng in (Print Range), khổ giấy và ngắt trang được cấu hình trong bảng tính; cần kiểm thử kết quả. |
| **`.xlsx`** (Excel) | **`.png` / `.jpg`** | Chuyển đổi 2 bước: `XLSX → PDF` sau đó xuất từng trang PDF thành ảnh bằng pdftoppm | Tránh lỗi mất định dạng khung bảng khi xuất ảnh trực tiếp từ Calc. |
**Quy ước đầu ra đối với định dạng ảnh:**
- Mỗi trang PDF được xuất thành một tệp ảnh riêng.
- Tệp ảnh được đặt tên theo thứ tự trang, ví dụ: `page-1.png`, `page-2.png` hoặc `page-1.jpg`, `page-2.jpg`.
- Các ảnh của cùng một tài liệu được lưu trong thư mục kết quả riêng theo `file_id`. API truy vấn kết quả cần cung cấp danh sách đường dẫn hoặc URL truy cập tương ứng với từng trang ảnh.
- Việc đóng gói nhiều ảnh thành ZIP không nằm trong phạm vi đặc tả hiện tại.

---

## 2. Thiết kế môi trường thực thi Lambda Container

Do Converter Worker sử dụng AWS Lambda Container Image để đóng gói LibreOffice và các công cụ xử lý PDF/ảnh cùng thư viện phụ thuộc, Container Image cần đáp ứng giới hạn dung lượng tối đa 10 GB sau khi giải nén. Ngoài ra, cần cấu hình bộ nhớ tạm /tmp phù hợp với dung lượng tệp đầu vào, tệp trung gian và kết quả chuyển đổi.
1. **Quản lý không gian làm việc tạm (`/tmp`):**
   - Toàn bộ thao tác tải tệp từ S3, xử lý và lưu tệp trung gian được thực hiện trong thư mục riêng `/tmp/<file_id>/` để tránh xung đột giữa các tác vụ.
   - Cấu hình Lambda Ephemeral storage tối thiểu `1024 MB` (có thể tăng sau khi kiểm thử nếu dung lượng tệp trung gian yêu cầu).
   - Cấu hình biến môi trường `HOME=/tmp` và thiết lập LibreOffice User Profile trong thư mục tạm riêng của tác vụ, ví dụ `-env:UserInstallation=file:///tmp/<file_id>/lo_profile`, để tránh ghi dữ liệu cấu hình lên hệ thống tệp chỉ đọc của Lambda.
   - Bắt buộc giải phóng thư mục `/tmp/<file_id>/` trong khối `finally` sau mỗi lần xử lý. Việc dọn dẹp này giúp hạn chế tích tụ dữ liệu khi Lambda tái sử dụng execution environment (Warm Start).
   - Khi bắt đầu tác vụ mới, kiểm tra và xử lý các thư mục tạm còn sót lại từ lần chạy trước nếu có thể xác định an toàn; không xóa thư mục đang được tác vụ khác sử dụng.
2. **Hỗ trợ bộ font chữ tiếng Việt (Unicode Fonts):**
   - Cài đặt các bộ font hỗ trợ Unicode và tiếng Việt, ưu tiên Noto Sans, DejaVu Sans hoặc Liberation Fonts.
   - Tên gói cài đặt và trình quản lý gói phải tương thích với hệ điều hành của Lambda base image được chọn trong Tuần 2. Không mặc định sử dụng tên gói hoặc lệnh cài đặt của Ubuntu cho image Amazon Linux.
   - Sau khi cài đặt font, cập nhật font cache nếu cần và kiểm thử bằng các tệp DOCX/XLSX có dấu tiếng Việt để phát hiện lỗi mất chữ, sai ký tự hoặc thay thế font.
3. **Cấu hình tài nguyên tính toán:**
   - **Memory:** `2048 MB` (2 GB) — mức cấu hình khởi đầu dự kiến; cần kiểm thử với tệp gần giới hạn 20 MB để đánh giá mức tiêu thụ RAM thực tế.
   - **Timeout:** `180 seconds` (3 phút) — thời gian chạy tối đa dự kiến cho mỗi lần thực thi Converter Worker.
   - **SQS Visibility Timeout:** Khi tích hợp Lambda với SQS trong Tuần 2, cần điều chỉnh Visibility Timeout của Main Queue lên ít nhất `1080 seconds` (6 lần Lambda Timeout 180 giây). Giá trị `300 seconds` hiện tại là cấu hình nền tảng đã tạo trong Tuần 1 và cần được cập nhật trước khi vận hành tích hợp chính thức.

---

## 3. Cơ chế đo lường thời gian & Xử lý tệp hỏng (Timing & Error Handling)

### 3.1. Đo lường hiệu năng theo từng loại tệp (Per-File-Type Timing)
Worker ghi nhận 3 mốc thời gian độc lập (đơn vị: mili-giây) cho mỗi tác vụ để phục vụ phân tích hiệu năng ở Tuần 4:
- `download_ms`: Thời gian tải tệp nguồn từ S3 về `/tmp`.
- `convert_ms`: Thời gian thực thi tiến trình chuyển đổi (phân tách thống kê theo `file_type`: `docx` vs `xlsx` và `target_format`: `pdf` vs `image`).
- `upload_ms`: Thời gian đẩy tệp kết quả từ `/tmp` lên S3 `output/`.

### 3.2. Xử lý lỗi tệp hỏng (Corrupt-File Error Handling)
Các trường hợp đầu vào không thể xử lý gồm tệp 0 byte, sai phần mở rộng, cấu trúc ZIP/XML bị hỏng hoặc tệp DOCX/XLSX được mã hóa bằng mật khẩu. Hệ thống phân loại lỗi để ghi nhận nguyên nhân phù hợp:
- `CORRUPT_FILE_ERROR`: Tệp rỗng, sai định dạng thực tế hoặc cấu trúc tệp bị hỏng.
- `PASSWORD_PROTECTED`: Tệp được mã hóa hoặc yêu cầu mật khẩu để mở.
- `UNSUPPORTED_FORMAT`: Định dạng không thuộc danh sách được hỗ trợ.
1. **Kiểm tra sơ bộ (Pre-Validation):** Xác minh kích thước tệp (`> 0 byte` và `≤ 20 MB`) và kiểm tra chữ ký định dạng (magic bytes / cấu trúc ZIP hợp lệ của `.docx`, `.xlsx`) trước khi gọi LibreOffice.
2. **Bắt lỗi tiến trình (Subprocess Guard):** Thiết lập `timeout` cho lệnh `subprocess.run(..., check=True)`, bắt các ngoại lệ như `subprocess.CalledProcessError` và `subprocess.TimeoutExpired`, đồng thời kiểm tra tệp đầu ra có tồn tại và có dung lượng lớn hơn 0 byte sau khi tiến trình kết thúc.
3. **Cô lập qua SQS DLQ:** Khi phát hiện lỗi, Worker ghi log chi tiết mã lỗi tương ứng (`CORRUPT_FILE_ERROR`, `PASSWORD_PROTECTED` hoặc `UNSUPPORTED_FORMAT`) và ném ngoại lệ (raise exception) để SQS thử lại theo cấu hình `maxReceiveCount = 2` trước khi chuyển bản tin vào **doc-conversion-dlq-24110056**, tránh vòng lặp xử lý vô hạn gây tiêu tốn ngân sách.
**Quy ước nhận message từ SQS:**
- Trong giai đoạn tích hợp ban đầu ở Tuần 2, cấu hình `BatchSize = 1` để mỗi lần Lambda xử lý một message tương ứng với một tệp.
- Nếu thay đổi sang batch lớn hơn 1, cần triển khai cơ chế partial batch response để chỉ đưa các message thất bại trở lại hàng đợi, tránh xử lý lại những tệp đã thành công.

---

## 4. Khai báo minh bạch sử dụng AI
- **Hỗ trợ từ AI (LLM):** Tham khảo các lưu ý kỹ thuật khi chạy Headless LibreOffice trên AWS Lambda (cấu hình `HOME=/tmp`, dọn dẹp `/tmp` tránh đầy bộ nhớ khi Warm Start và cài gói font tiếng Việt).
- **Tự thực hiện bởi sinh viên:** Thiết kế ma trận định dạng chuyển đổi, quy trình đo thời gian 3 giai đoạn và cơ chế xử lý lỗi 3 lớp phù hợp với yêu cầu đề tài.
