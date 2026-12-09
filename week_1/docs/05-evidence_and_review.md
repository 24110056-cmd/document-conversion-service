# 05 — Minh Chứng & Tự Rà Soát Tuần 1

- **Account ID:** `151055672046`
- **Region:** `us-east-1` (`United States (N. Virginia)`)
- **Ngày thực hiện:** `09/12/2026`

## 1. Ảnh chụp minh chứng

| STT | Hạng mục | Thời điểm | Tệp |
| :--- | :--- | :--- | :--- |
| 1 | IAM `LabRole` | `10:52` | `01-iam-labrole.png` |
| 2 | S3 `doc-conversion-24110056` + Tags | `11:02` | `02-s3-bucket-tags.png` |
| 3 | SQS DLQ `doc-conversion-dlq-24110056` + Tags | `11:06` | `03a-sqs-dlq-tags.png` |
| 4 | SQS Main `doc-conversion-queue-24110056` + Tags | `11:10` | `03b-sqs-main-tags.png` |
| 5 | ECR `doc-converter-lambda` + Tags | `11:17` | `04-ecr-repo-tags.png` |

![IAM LabRole](../evidence/01-iam-labrole.png)
![S3 Bucket Tags](../evidence/02-s3-bucket-tags.png)
![SQS DLQ Tags](../evidence/03a-sqs-dlq-tags.png)
![SQS Main Tags](../evidence/03b-sqs-main-tags.png)
![ECR Repo Tags](../evidence/04-ecr-repo-tags.png)

## 2. Tự rà soát Tuần 1

- [x] Dùng đúng vùng `us-east-1`
- [x] Tái sử dụng `LabRole`, không tạo IAM user/role
- [x] Gắn đủ `Project=DocConversionService` và `Owner=24110056` cho S3, SQS DLQ, SQS Main, ECR
- [x] Ảnh chụp thấy rõ Account ID, Region (`Global` với IAM) và ngày/giờ
- [x] Đã bấm `End Lab` sau khi hoàn tất
