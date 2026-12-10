# 07 — Kế Hoạch Tuần 2

**Đề tài:** Document Format Conversion Service (`DOCX/XLSX → PDF, images` trên Lambda).

**Người phụ trách:** Đào Nguyên Phương Thảo — MSSV `24110056`.

## Mục tiêu
Đóng gói Headless LibreOffice vào container image và kiểm thử từng thành phần lõi trên `us-east-1`. Ưu tiên chạy được worker chuyển đổi trước, sau đó nối S3 → SQS và mở API.

## Thứ tự triển khai và kiểm thử

| Thứ tự | Công việc | Kết quả cần kiểm tra |
| :---: | :--- | :--- |
| 1 | Viết `Dockerfile` cài LibreOffice, font tiếng Việt và công cụ tách trang PDF sang ảnh (`poppler-utils` / `PyMuPDF`). | Build chạy được ở local, không lỗi thiếu thư viện hay vỡ dấu tiếng Việt. |
| 2 | Đăng nhập ECR và push image lên `151055672046.dkr.ecr.us-east-1.amazonaws.com/doc-converter-lambda`. | Thấy image tag mới trong repo `doc-converter-lambda`. |
| 3 | Tạo Converter Lambda từ image (`LabRole`, RAM `>= 2048 MB`, Timeout `180s`, `HOME=/tmp`), dọn `/tmp/<file_id>/` trong `finally`. | Gọi thử tạo được đầu ra trong `output/` và không phình `/tmp` khi chạy lại. |
| 4 | Thêm SQS Access Policy cho `s3.amazonaws.com` và bật S3 Event Notification trên `input/`. | Tải tệp vào `input/<target_format>/<file_id>/` tự đẩy bản tin sang `doc-conversion-queue-24110056`. |
| 5 | Tạo API Handler Lambda (`POST /upload`, `GET /result/{file_id}`) và nối API Gateway. | Nhận được Presigned PUT URL để tải tệp `<= 20 MB` và Presigned GET URL khi có kết quả. |
| 6 | Chạy thử `.docx` và `.xlsx` sang PDF và ảnh; thả thử tệp hỏng. | Ghi đủ thời gian theo loại tệp; tệp hỏng rơi sang `doc-conversion-dlq-24110056` sau 2 lần thử. |

## Chưa làm ở Tuần 2 (để Tuần 3)
- Dashboard/alarm CloudWatch, tự động hóa IaC và dọn dẹp tổng thể.

## Phân công và nhật ký thực hiện
Đào Nguyên Phương Thảo phụ trách toàn bộ các mục trên (tối thiểu `8` giờ thực tế). Ghi ngày, nhiệm vụ, số giờ thực tế và phần có LLM/AI hỗ trợ vào worklog Tuần 2.

Đây là kế hoạch chuyển tiếp từ Tuần 1. Kết quả triển khai và minh chứng được ghi riêng ở Tuần 2.
