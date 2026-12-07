# Tuần 1 — Khảo sát, thiết kế và dựng hạ tầng nền tảng

Tuần 1 hoàn thành việc phân tích yêu cầu bài toán, chốt đặc tả giao tiếp dữ liệu, thiết kế kiến trúc bất đồng bộ và chuẩn bị template hạ tầng nền tảng cho dịch vụ chuyển đổi tài liệu trên AWS Learner Lab.

## Kết quả trên AWS

Theo kế hoạch ngày 09/12/2026, template CloudFormation [`infra/foundation.yaml`](./infra/foundation.yaml) sẽ được triển khai tại vùng `us-east-1` để tạo 4 tài nguyên nền tảng gồm S3 Bucket riêng tư (`doc-conversion-24110056`), SQS Main Queue (`doc-conversion-queue-24110056`), SQS Dead-Letter Queue (`doc-conversion-dlq-24110056`) và ECR Repository (`doc-converter-lambda`). Toàn bộ tài nguyên sử dụng `LabRole` có sẵn và gắn đủ 2 thẻ `Project=DocConversionService`, `Owner=24110056`.

Tuần 1 **chưa triển khai** Lambda Container (Headless LibreOffice), API Lambda hay Amazon API Gateway. Đó là các thành phần tính toán và giao tiếp dự kiến đóng gói, triển khai và kiểm thử ở tuần 2. Xem [nguồn dữ liệu và giao thức hệ thống](../docs/data-sources.md).

## Tài liệu và minh chứng

- [Kế hoạch tổng thể 4 tuần](./docs/00_plan.md)
- [Đặc tả yêu cầu và dịch vụ AWS](./docs/01_requirements.md)
- [Thiết kế kiến trúc hệ thống](./docs/02_architecture.md)
- [Đặc tả thiết lập hạ tầng nền tảng](./docs/03_foundation_setup.md)
- [Đặc tả lõi chuyển đổi LibreOffice](./docs/04_conversion_specs.md)
- [Nguồn dữ liệu và giao thức hệ thống](../docs/data-sources.md)
- [Template CloudFormation nền tảng](./infra/foundation.yaml)
- Sơ đồ kiến trúc `diagrams/architecture.png` *(cập nhật ngày 09/12/2026)*
- Ảnh minh chứng AWS Learner Lab `evidence/` *(cập nhật ngày 09–10/12/2026)*
- [Worklog tuần 1](./worklog.md)
- [Kế hoạch tuần 2 — tài liệu riêng](./docs/05_week2_plan.md)

## Minh chứng commit

Các mốc dưới đây ghi nhận từ lịch sử Git của nhánh `main`, theo giờ Việt Nam (UTC+07):

- **08/12/2026:** Khởi tạo cấu trúc repository, hoàn thiện bộ tài liệu thiết kế từ `00` đến `05`, đặc tả nguồn dữ liệu dùng chung và template CloudFormation [`infra/foundation.yaml`](./infra/foundation.yaml).
- **09/12/2026 *(kế hoạch)*:** Bổ sung sơ đồ kiến trúc `diagrams/architecture.png` và ảnh chụp kết quả triển khai hạ tầng nền tảng trên AWS Console.
- **10/12/2026 *(kế hoạch)*:** Đối chiếu bảo mật, xác minh chi phí `$0.00` và chốt hồ sơ tuần 1 trước hạn nộp 15:00 ngày 11/12/2026.

## Phân công và thời lượng tuần 1

Mở tài liệu [Worklog tuần 1](./worklog.md), ghi nhận phân bổ công việc cá nhân của sinh viên Đào Nguyên Phương Thảo (`24110056`) xuyên suốt từ 08/12 đến 10/12/2026 với tổng thời lượng 9.0 giờ (đạt mức tối thiểu ≥ 8 giờ/tuần) và tách riêng phần có AI (LLM) hỗ trợ tham khảo kiến trúc, rà soát định dạng Markdown.

## Kế hoạch tuần 2

Mở tài liệu [Kế hoạch tuần 2](./docs/05_week2_plan.md). Tài liệu trình bày chi tiết mục tiêu, thứ tự triển khai 4 thành phần lõi (đóng gói Docker Image chứa Headless LibreOffice, đẩy lên ECR, tạo Converter Lambda RAM ≥ 2 GB nối trigger SQS, dựng API Upload/Result trên API Gateway), các tiêu chí kiểm thử tệp `DOCX`/`XLSX` cũng như kịch bản bắt lỗi tệp hỏng (corrupt files).
