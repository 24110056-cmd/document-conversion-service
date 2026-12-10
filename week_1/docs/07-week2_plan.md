# 07 — Kế Hoạch Tuần 2

**Đề tài:** Document Format Conversion Service (`DOCX/XLSX → PDF, images` trên Lambda).

**Người phụ trách:** Đào Nguyên Phương Thảo — MSSV `24110056`.

## Mục tiêu
Đóng gói Headless LibreOffice vào container image và kiểm thử từng thành phần lõi trên `us-east-1`. Ưu tiên chạy được worker chuyển đổi trước, sau đó nối S3 → SQS và mở API.

## Thứ tự triển khai và kiểm thử

| Thứ tự | Công việc | Kết quả cần kiểm tra |
| :---: | :--- | :--- |
| 1 | Viết `Dockerfile` sử dụng Lambda base image phù hợp; cài LibreOffice, font tiếng Việt và Poppler (`pdftoppm`) để xuất PDF sang ảnh. Chọn kiến trúc image tương thích với kiến trúc Lambda. | Build Docker image thành công; kiểm tra LibreOffice, font tiếng Việt và `pdftoppm` hoạt động; không thiếu thư viện phụ thuộc. |
| 2 | Đăng nhập Amazon ECR, gắn tag và push image lên `151055672046.dkr.ecr.us-east-1.amazonaws.com/doc-converter-lambda`. | Image tag mới xuất hiện trong repository `doc-converter-lambda`; kiểm tra đúng kiến trúc image. |
| 3 | Tạo Converter Worker Lambda từ container image, sử dụng `LabRole`, Memory `2048 MB`, Timeout `180s`, `HOME=/tmp` và Ephemeral storage tối thiểu `1024 MB`. | Gọi thử Lambda và xác nhận có thể chuyển đổi tệp, tạo kết quả trong S3 `output/`; thư mục tạm được dọn dẹp sau xử lý. |
| 4 | Cập nhật cấu hình Main Queue: Visibility Timeout tối thiểu `1080s`; giữ `maxReceiveCount = 2` theo cấu hình dự kiến của dự án. Bổ sung SQS Access Policy cho `s3.amazonaws.com`, giới hạn bằng `aws:SourceArn` của bucket và `aws:SourceAccount` của tài khoản. Cấu hình S3 Event Notification với prefix `input/`. | Tải tệp vào S3 `input/` tạo được message trong `doc-conversion-queue-24110056`; chỉ bucket của dự án được phép gửi message vào queue. |
| 5 | Tạo SQS Event Source Mapping từ Main Queue đến Converter Worker Lambda, đặt `BatchSize = 1`. Tạo DLQ Handler Lambda và cấu hình DLQ Event Source Mapping để xử lý message lỗi, cập nhật trạng thái `FAILED` vào `status.json`. | Converter Worker nhận và xử lý được message từ Main Queue; message lỗi được chuyển vào DLQ sau số lần nhận theo cấu hình; DLQ Handler cập nhật được trạng thái thất bại. |
| 6 | Tạo API Handler Lambda cho `POST /upload` và `GET /result/{file_id}`, sau đó tích hợp API Gateway. API Handler tạo `file_id`, ghi trạng thái ban đầu `PROCESSING` và cấp Presigned PUT URL; API truy vấn trạng thái và cấp Presigned GET URL cho kết quả khi hoàn tất. | Upload được tệp không vượt quá `20 MB`; API trả về `file_id`, trạng thái xử lý và URL truy cập kết quả phù hợp. Worker kiểm tra lại kích thước thực tế của tệp sau khi nhận từ S3. |
| 7 | Kiểm thử DOCX/XLSX sang PDF và PNG/JPG; kiểm thử tệp hỏng, tệp có mật khẩu và định dạng không hỗ trợ. | Kiểm tra đủ trạng thái `PROCESSING`, `COMPLETED`, `FAILED`; có `status.json`, `timing.json`; kết quả nhiều trang có danh sách URL tương ứng; lỗi được ghi log và chuyển DLQ theo cấu hình. |

**Quy ước đường dẫn S3:** Tệp nguồn được lưu theo cấu trúc `input/<target_format>/<file_id>/<filename>`. Tệp kết quả và các tệp trạng thái được lưu theo cấu trúc đã quy định trong tài liệu kiến trúc và `data-sources.md`.

## Chưa làm ở Tuần 2 (để Tuần 3)
- Dashboard/alarm CloudWatch, tự động hóa IaC và dọn dẹp tổng thể.

## Phân công và nhật ký thực hiện
Đào Nguyên Phương Thảo phụ trách toàn bộ các mục trên (tối thiểu `8` giờ thực tế). Ghi ngày, nhiệm vụ, số giờ thực tế và phần có LLM/AI hỗ trợ vào worklog Tuần 2.

Đây là kế hoạch chuyển tiếp từ Tuần 1. Kết quả triển khai và minh chứng được ghi riêng ở Tuần 2.
