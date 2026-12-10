# Nguồn Dữ Liệu Và Đặc Tả Giao Tiếp Hệ Thống (Data Sources & Schemas)

- **Đề tài:** Document Format Conversion Service (DOCX/XLSX → PDF, Images) on AWS Lambda
- **Sinh viên thực hiện:** Đào Nguyên Phương Thảo — MSSV: `24110056`
- **Phạm vi áp dụng:** Tài liệu tham chiếu kỹ thuật dùng chung từ Tuần 1 đến Tuần 4.

---

## 1. Đặc tả dữ liệu đầu vào và đầu ra (Document Formats)

| Phân loại | Định dạng (MIME Type) | Giới hạn dung lượng | Nguồn gốc / Công cụ xử lý |
| :--- | :--- | :---: | :--- |
| **Tệp nguồn hợp lệ** | `.docx` (`application/vnd.openxmlformats-officedocument.wordprocessingml.document`)<br>`.xlsx` (`application/vnd.openxmlformats-officedocument.spreadsheetml.sheet`) | ≤ 20 MB | Tệp văn phòng chuẩn Office Open XML tải lên qua S3 Presigned URL (`input/`). |
| **Tệp nguồn lỗi (Corrupt)** | Tệp 0 byte, tệp sai cấu trúc ZIP/XML, hoặc tệp đặt mật khẩu | ≤ 20 MB | Bộ dữ liệu kiểm thử ngoại lệ dùng để xác minh luồng đẩy lỗi sang SQS DLQ. |
| **Tệp kết quả** | `.pdf` (`application/pdf`)<br>`.png` (`image/png`) / `.jpg` (`image/jpeg`) | Phụ thuộc số trang | Sinh ra từ tiến trình `libreoffice --headless` (và `pdftoppm` cho ảnh), lưu tại `output/`. |

---

## 2. Cấu trúc thông điệp và API Schema (Data Contracts)

### 2.1. API Cấp quyền tải lên (`POST /upload`)
- **Request Body (JSON):**
  ```json
  {
    "filename": "bao-cao-thuc-tap.docx",
    "target_format": "pdf"
  }
  ```
- **Response Body (JSON):**
  ```json
  {
    "file_id": "550e8400-e29b-41d4-a716-446655440000",
    "upload_url": "https://amazonaws.com...",
    "expires_in": 300
  }
  ```

### 2.2. Sự kiện S3 → SQS Queue Message
Khi tệp tải lên `input/<target_format>/<file_id>/<filename>`, S3 Event Notification đẩy bản tin gốc sang `doc-conversion-queue-24110056`. Worker tách chuỗi S3 key để lấy `target_format` và `file_id`.

### 2.3. API Truy xuất kết quả (`GET /result/{file_id}`)

API sử dụng `file_id` để truy vấn trạng thái và kết quả chuyển đổi của tài liệu.

Hệ thống quản lý ba trạng thái:

- `PROCESSING`: Tài liệu đã được tiếp nhận và đang chờ hoặc đang được xử lý.
- `COMPLETED`: Tài liệu đã chuyển đổi thành công.
- `FAILED`: Quá trình chuyển đổi thất bại sau khi kết thúc các lần thử lại theo cấu hình SQS.

**a. Response khi đang xử lý (`200 OK`):**

```json
{
  "file_id": "550e8400-e29b-41d4-a716-446655440000",
  "status": "PROCESSING",
  "message": "Tài liệu đang được xử lý."
}
```

**b. Response khi hoàn tất (`200 OK`):**

```json
{
  "file_id": "550e8400-e29b-41d4-a716-446655440000",
  "status": "COMPLETED",
  "download_url": "https://example.com/download",
  "timing_ms": {
    "download": 120,
    "convert": 3450,
    "upload": 180
  }
}
```

**c. Response khi thất bại (`200 OK`):**

```json
{
  "file_id": "550e8400-e29b-41d4-a716-446655440000",
  "status": "FAILED",
  "message": "Không thể chuyển đổi tài liệu."
}
```

**d. Quy ước lưu trữ trạng thái và thời gian xử lý:**

- Trạng thái xử lý được lưu tại `output/<file_id>/status.json`.
- Thời gian xử lý được lưu riêng tại `output/<file_id>/timing.json`.
- Khi tiếp nhận tài liệu, hệ thống khởi tạo trạng thái `PROCESSING`.
- Khi chuyển đổi thành công, Worker cập nhật trạng thái thành `COMPLETED` và lưu kết quả.
- Khi xử lý thất bại sau các lần thử lại, hệ thống cập nhật trạng thái thành `FAILED`.
- API `GET /result/{file_id}` đọc `status.json` để xác định trạng thái hiện tại. Khi trạng thái là `COMPLETED`, API trả thêm đường dẫn tải kết quả và thông tin thời gian xử lý.

Worker ghi thông tin đo lường vào CloudWatch Logs và lưu tại `output/<file_id>/timing.json` để API truy xuất mà không cần DynamoDB.
---

## 3. Tài liệu kỹ thuật AWS và Thư viện tham chiếu chính thức
- **AWS Lambda Container Images:** Xem [AWS Lambda container images docs](https://amazon.com "AWS Lambda container images documentation"); sử dụng base image chính thức từ Amazon ECR Public Gallery (`public.ecr.aws/lambda/python:3.11`) đã tích hợp sẵn Runtime Interface Client (chỉ cài riêng `awslambdaric` nếu dùng base Debian/Ubuntu).
- **AWS SDK for Python (`boto3`):** Xem [boto3 S3 docs](https://amazonaws.com "boto3 S3 client documentation"); sử dụng `s3.generate_presigned_url()`, `s3.download_file()`, `s3.upload_file()` và sự kiện `SQSEvent` cho Lambda trigger.
- **Headless LibreOffice CLI:** Xem [LibreOffice command-line guide](https://libreoffice.org "LibreOffice start parameters CLI"); tài liệu tham số dòng lệnh chuyển đổi không giao diện (`--headless`, `--convert-to`, `-env:UserInstallation`).
- **Ràng buộc AWS Academy Learner Lab:** Giới hạn vùng `us-east-1`, phân quyền qua `LabRole` và chính sách quản lý chi phí theo thẻ `Project`/`Owner`.
