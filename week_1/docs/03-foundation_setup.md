# 03 — Đặc Tả Thiết Lập Hạ Tầng Nền Tảng (Foundation Setup)

- **Môn học:** Điện toán đám mây (CLCO332779) — Đợt 2, HK1 2026–2027
- **Đề tài:** Document Format Conversion Service (DOCX/XLSX → PDF, Images) on AWS Lambda
- **Sinh viên thực hiện:** Đào Nguyên Phương Thảo — MSSV: `24110056`
- **Nhóm:** Serverless (Thực hiện cá nhân)
- **Môi trường triển khai:** AWS Academy Learner Lab (`us-east-1`)

---

## 1. Quy chuẩn cấu hình chung (Global Standards)

Trước khi khởi tạo bất kỳ tài nguyên nào trên AWS Console, cần đảm bảo tuân thủ 4 quy chuẩn bắt buộc sau:
1. **Khu vực triển khai (AWS Region):** `us-east-1` (US East - N. Virginia).
2. **Quy tắc gắn thẻ định danh (Resource Tagging):** Các tài nguyên được khởi tạo cho dự án và hỗ trợ gắn thẻ phải có đủ 2 cặp Key–Value:
   - `Project` = `DocConversionService`
   - `Owner` = `24110056`

   Riêng `LabRole` là IAM Role có sẵn của AWS Academy Learner Lab, được sử dụng lại và không phải tài nguyên do sinh viên khởi tạo.
3. **Phân quyền (IAM):** Sử dụng trực tiếp `LabRole` có sẵn của Learner Lab (`arn:aws:iam::<ACCOUNT_ID>:role/LabRole`), tuyệt đối không tạo mới IAM User hoặc IAM Role.
4. **Cấu hình mạng (Network):** Dùng hạ tầng mặc định của AWS; chưa dựng VPC hay NAT Gateway riêng vì bài toán chưa cần subnet nội bộ và để tránh tốn phí.

---

## 2. Danh mục thông số khởi tạo tài nguyên Tuần 1

### 2.1. Kiểm tra IAM `LabRole`
- **Mục đích:** Xác nhận `LabRole` có sẵn trong AWS Academy Learner Lab và ghi nhận ARN để sử dụng khi triển khai Lambda. Các quyền truy cập dịch vụ cần thiết sẽ được đối chiếu trong giai đoạn triển khai và tích hợp.
- **Thao tác:** Truy cập **IAM → Roles → `LabRole`**, sao chép ARN phục vụ cấu hình triển khai.
- **Minh chứng dự kiến:** `week_1/evidence/01-iam-labrole.png`

### 2.2. Khởi tạo Amazon S3 Bucket
- **Tên Bucket:** `doc-conversion-24110056`
- **Cấu hình bảo mật & lưu trữ:**
  - **Region:** `us-east-1`
  - **Block Public Access:** Bật toàn bộ (*Block all public access = ON*) — mọi truy cập tải lên/xuống từ Client đều thông qua S3 Presigned URL có giới hạn thời gian.
  - **Bucket Versioning:** `Disabled` (tiết kiệm dung lượng lưu trữ).
  - **Default Encryption:** `SSE-S3` (Amazon S3 managed keys).
- **Cấu trúc thư mục (Prefixes):**
  - `input/` — Lưu trữ tệp văn phòng gốc (`DOCX`, `XLSX` ≤ 20 MB).
  - `output/` — Lưu trữ tệp kết quả sau chuyển đổi (`PDF`, `PNG`/`JPG`).
- **Tags:** `Project=DocConversionService`, `Owner=24110056`
- **Minh chứng dự kiến:** `week_1/evidence/02-s3-bucket-tags.png`

### 2.3. Khởi tạo Amazon SQS (Main Queue & Dead-Letter Queue)
Triển khai theo thứ tự tạo DLQ trước để lấy ARN gán vào Redrive Policy của Main Queue:

1. **Dead-Letter Queue (DLQ):**
   - **Tên hàng đợi:** `doc-conversion-dlq-24110056`
   - **Loại (Type):** `Standard`
   - **Message retention period:** `4 days` (mặc định)
   - **Tags:** `Project=DocConversionService`, `Owner=24110056`

2. **Main Processing Queue:**
   - **Tên hàng đợi:** `doc-conversion-queue-24110056`
   - **Loại (Type):** `Standard`
  - **Visibility timeout:** `300 seconds` (5 phút — cấu hình thực tế khi khởi tạo Main Queue ở Tuần 1; sẽ được đánh giá và điều chỉnh khi tích hợp Lambda Converter ở Tuần 2).
   - **Dead-letter queue (Redrive Policy):** `Enabled` → Trỏ tới ARN của `doc-conversion-dlq-24110056`.
   - **Maximum receives:** `2` (cấu hình thực tế ở Tuần 1; thông điệp được nhận tối đa 2 lần trước khi chuyển sang DLQ nếu vẫn chưa được xử lý thành công).
   - **Tags:** `Project=DocConversionService`, `Owner=24110056`
   - **Minh chứng dự kiến:** `week_1/evidence/03a-sqs-dlq-tags.png`, `week_1/evidence/03b-sqs-main-tags.png`

### 2.4. Khởi tạo Amazon ECR Repository
- **Tên Repository:** `doc-converter-lambda`
- **Chế độ hiển thị (Visibility):** `Private`
- **Tag immutability:** `Disabled` (thuận tiện cập nhật tag `latest` trong quá trình phát triển Tuần 2).
- **Tags:** `Project=DocConversionService`, `Owner=24110056`
- **Minh chứng dự kiến:** `week_1/evidence/04-ecr-repo-tags.png`

---

## 3. Bảng theo dõi trạng thái triển khai & Minh chứng (Verification Matrix)

| STT | Tài nguyên AWS | Tên định danh | Vùng | Gắn Tag (`Project`/`Owner`) | Trạng thái | File minh chứng |
| :---: | :--- | :--- | :---: | :---: | :---: | :--- |
| 1 | IAM Role | `LabRole` | Global | *(Mặc định)* | Đã kiểm tra (09/12) | [01-iam-labrole.png](../evidence/01-iam-labrole.png) |
| 2 | S3 Bucket | `doc-conversion-24110056` | `us-east-1` | Đã gắn | Đã tạo (09/12) | [02-s3-bucket-tags.png](../evidence/02-s3-bucket-tags.png) |
| 3 | SQS DLQ | `doc-conversion-dlq-24110056` | `us-east-1` | Đã gắn | Đã tạo (09/12) | [03a-sqs-dlq-tags.png](../evidence/03a-sqs-dlq-tags.png) |
| 4 | SQS Main Queue | `doc-conversion-queue-24110056` | `us-east-1` | Đã gắn | Đã tạo (09/12) | [03b-sqs-main-tags.png](../evidence/03b-sqs-main-tags.png) |
| 5 | ECR Repository | `doc-converter-lambda` | `us-east-1` | Đã gắn | Đã tạo (09/12) | [04-ecr-repo-tags.png](../evidence/04-ecr-repo-tags.png) |

---

## 4. Quy định chụp ảnh minh chứng (Evidence Guidelines)
Mỗi ảnh chụp màn hình AWS Console lưu vào thư mục `week_1/evidence/` phải đảm bảo:
- Hiển thị rõ **AWS Account ID** ở góc trên bên phải thanh điều hướng.
- Hiển thị rõ vùng **`N. Virginia` (`us-east-1`)**.
- Hiển thị rõ **thời gian hệ thống** (ngày/giờ trên thanh tác vụ) và tab **Tags** của tài nguyên.
- **Tuyệt đối che/không để lộ** các thông tin nhạy cảm (`Access Key`, `Secret Key`, `Session Token`).
