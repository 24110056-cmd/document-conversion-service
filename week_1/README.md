# Tuần 1 — Khảo sát, thiết kế và dựng hạ tầng nền tảng

Tuần 1 hoàn thành việc phân tích yêu cầu bài toán, chốt đặc tả giao tiếp dữ liệu, thiết kế kiến trúc bất đồng bộ và dựng hạ tầng nền tảng cho dịch vụ chuyển đổi tài liệu trên AWS Learner Lab.

## Kết quả trên AWS

Ngày 09/12/2026, đã dựng trực tiếp trên AWS Console tại vùng `us-east-1` 4 tài nguyên nền tảng gồm S3 Bucket riêng tư (`doc-conversion-24110056`), SQS Main Queue (`doc-conversion-queue-24110056`), SQS Dead-Letter Queue (`doc-conversion-dlq-24110056`) và ECR Repository (`doc-converter-lambda`), sau đó bấm `End Lab`. Toàn bộ tài nguyên sử dụng `LabRole` có sẵn và gắn đủ 2 thẻ `Project=DocConversionService`, `Owner=24110056`. Template CloudFormation [`infra/foundation.yaml`](./infra/foundation.yaml) mô tả lại đúng hạ tầng này làm nền IaC cho tuần 3 (không deploy đè).

Tuần 1 **chưa triển khai** Lambda Container (Headless LibreOffice), API Lambda hay Amazon API Gateway. Đó là các thành phần tính toán và giao tiếp dự kiến đóng gói, triển khai và kiểm thử ở tuần 2. Xem [nguồn dữ liệu và giao thức hệ thống](../docs/data-sources.md).

## Tài liệu và minh chứng

- [Kế hoạch tuần 1](./docs/00-plan.md)
- [Đặc tả yêu cầu và dịch vụ AWS](./docs/01-requirements.md)
- [Thiết kế kiến trúc hệ thống](./docs/02-architecture.md)
- [Đặc tả thiết lập hạ tầng nền tảng](./docs/03-foundation_setup.md)
- [Đặc tả lõi chuyển đổi LibreOffice](./docs/04-conversion_specs.md)
- [Minh chứng và tự rà soát tuần 1](./docs/05-evidence_and_review.md)
- [Hồ sơ triển khai hạ tầng tuần 1](./docs/06-deployment_record.md)
- [Kế hoạch tuần 2 — tài liệu riêng](./docs/07-week2_plan.md)
- [Phân công, mốc thời gian và khai báo AI](./docs/08-week1-assignment_and_time.md)
- [Nguồn dữ liệu và giao thức hệ thống](../docs/data-sources.md)
- [Template CloudFormation nền tảng](./infra/foundation.yaml)
- [Sơ đồ kiến trúc `diagrams/architecture.png`](./diagrams/architecture.png)
- [Ảnh minh chứng AWS Learner Lab `evidence/`](./evidence/)
- [Worklog tuần 1](./docs/worklog.csv)

## Minh chứng commit

Các mốc dưới đây ghi nhận từ lịch sử Git của nhánh `main`, theo giờ Việt Nam (UTC+07):

- **08/12/2026:** Khởi tạo cấu trúc repository, hoàn thiện bộ tài liệu thiết kế từ `00` đến `04`, đặc tả nguồn dữ liệu dùng chung và template CloudFormation [`infra/foundation.yaml`](./infra/foundation.yaml).
- **09/12/2026:** Bổ sung sơ đồ kiến trúc `diagrams/architecture.png`, dựng hạ tầng nền tảng trên AWS Console, lưu 5 ảnh chụp trong `evidence/`, hoàn thiện `05`–`08`, `docs/worklog.csv`, đối chiếu bảo mật và xác minh chi phí `$0.00`.

## Phân công và thời lượng tuần 1

Mở tài liệu [Worklog tuần 1](./docs/worklog.csv), ghi nhận phân bổ công việc cá nhân của sinh viên Đào Nguyên Phương Thảo (`24110056`) trong ngày 08–09/12/2026 với tổng thời lượng 8.5 giờ (đạt mức tối thiểu ≥ 8 giờ/tuần) và tách riêng phần có AI (LLM) hỗ trợ tra cứu giới hạn dịch vụ, rà soát câu chữ.

## Kế hoạch tuần 2

Mở tài liệu [Kế hoạch tuần 2](./docs/07-week2_plan.md). Tài liệu trình bày chi tiết mục tiêu, thứ tự 6 bước triển khai (viết `Dockerfile` cài Headless LibreOffice, đẩy image lên ECR, tạo Converter Lambda RAM ≥ 2 GB, thêm SQS Access Policy và bật S3 Event Notification, dựng API Upload/Result trên API Gateway, chạy thử), các tiêu chí kiểm thử tệp `DOCX`/`XLSX` cũng như kịch bản bắt lỗi tệp hỏng (corrupt files).
