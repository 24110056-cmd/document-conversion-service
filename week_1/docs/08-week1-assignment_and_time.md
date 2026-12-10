# 08 — Phân Công, Mốc Thời Gian & Khai Báo AI (Tuần 1)

- **Sinh viên:** Đào Nguyên Phương Thảo — MSSV `24110056`
- **Đề tài:** Document Format Conversion Service (`DOCX/XLSX → PDF, images` trên Lambda)
- **Tổng thời lượng Tuần 1:** `8.5` giờ (`UTC+07:00`)

## 1. Phân công nhiệm vụ (cá nhân)

| Nhóm việc | Người phụ trách | Nội dung | Sản phẩm đối chiếu |
| :--- | :--- | :--- | :--- |
| Tìm hiểu dịch vụ & yêu cầu | Đào Nguyên Phương Thảo | Đọc yêu cầu đề bài, giới hạn Learner Lab và vai trò từng dịch vụ. | `01-requirements.md` |
| Thiết kế kiến trúc & sơ đồ | Đào Nguyên Phương Thảo | Chốt luồng bất đồng bộ, `input/<target_format>/<file_id>/` và vẽ sơ đồ. | `02-architecture.md`, `architecture.png` |
| Dựng nền tảng AWS | Đào Nguyên Phương Thảo | Xem `LabRole`; tạo S3 (`input/`, `output/`), SQS DLQ, SQS Main, ECR ở `us-east-1`. | `06-deployment_record.md` |
| Tag, minh chứng & rà soát | Đào Nguyên Phương Thảo | Gắn `Project`/`Owner`, chụp 5 ảnh có Account ID/Region/giờ, `End Lab`, chốt `worklog.csv`. | `05-evidence_and_review.md`, `worklog.csv` |

## 2. Mốc triển khai AWS ngày 09/12/2026 (`UTC+07:00`)

| Giờ | Hoạt động | Minh chứng |
| :--- | :--- | :--- |
| `10:52` | Kiểm tra `LabRole` | `01-iam-labrole.png` |
| `11:02` | Tạo S3 `doc-conversion-24110056`, `input/`, `output/`, gắn tag | `02-s3-bucket-tags.png` |
| `11:06` | Tạo SQS DLQ `doc-conversion-dlq-24110056`, gắn tag | `03a-sqs-dlq-tags.png` |
| `18:34` | Tạo SQS Main `doc-conversion-queue-24110056`, gắn tag | `03b-sqs-main-tags.png` |
| `11:17` | Tạo ECR `doc-converter-lambda`, gắn tag | `04-ecr-repo-tags.png` |

## 3. Tổng hợp thời lượng Tuần 1

| Hạng mục | Số giờ |
| :--- | :---: |
| Nghiên cứu dịch vụ & ràng buộc Learner Lab | `chưa có mốc bắt đầu/kết thúc` |
| Viết `00`–`04` & chốt luồng `input/<target_format>/<file_id>/` | `chưa có mốc bắt đầu/kết thúc` |
| Vẽ sơ đồ kiến trúc & chèn vào `02-architecture.md` | `chưa có lịch sử sửa riêng` |
| Dựng S3, SQS DLQ, SQS Main, ECR & chụp 5 ảnh minh chứng | `1.0` |
| Hoàn thiện `05`–`08`, `worklog.csv` & rà soát `README.md`, `00-plan.md` | `chưa có mốc bắt đầu/kết thúc` |

## 4. Phần có LLM/AI hỗ trợ
- Tra cứu nhanh giới hạn dịch vụ (API Gateway, SQS, `LabRole`) và rà soát lỗi chính tả, tính nhất quán giữa các tệp tài liệu.
- Tự thực hiện: chốt kiến trúc, viết tài liệu, vẽ sơ đồ, thao tác AWS Learner Lab (`us-east-1`), chụp minh chứng và quản lý commit trên GitHub.
