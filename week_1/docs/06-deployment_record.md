# 06 — Hồ Sơ Triển Khai Hạ Tầng Tuần 1

- **Account ID:** `151055672046`
- **Region:** `us-east-1`
- **Ngày ghi nhận:** `09/12/2026`

| Dịch vụ | Tên | Định danh (ARN / URL / URI) | Cấu hình chính |
| :--- | :--- | :--- | :--- |
| IAM Role | `LabRole` | `arn:aws:iam::151055672046:role/LabRole` | Tái sử dụng vai trò có sẵn |
| S3 | `doc-conversion-24110056` | `arn:aws:s3:::doc-conversion-24110056` | Block public access, `SSE-S3`, `input/`, `output/` |
| SQS DLQ | `doc-conversion-dlq-24110056` | `https://sqs.us-east-1.amazonaws.com/151055672046/doc-conversion-dlq-24110056` | Standard |
| SQS Main | `doc-conversion-queue-24110056` | `https://sqs.us-east-1.amazonaws.com/151055672046/doc-conversion-queue-24110056` | Standard, Visibility `300s`, DLQ `maxReceiveCount=2` |
| ECR | `doc-converter-lambda` | `151055672046.dkr.ecr.us-east-1.amazonaws.com/doc-converter-lambda` | Private, `Mutable`, `AES-256` |

## Thẻ áp dụng

- `Project`: `DocConversionService`
- `Owner`: `24110056`
