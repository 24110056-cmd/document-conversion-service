# Document Format Conversion Service (DOCX/XLSX → PDF, Images) on AWS Lambda

- **Môn học:** Điện toán đám mây (CLCO332779) — Đợt 2, HK1 2026–2027
- **Giảng viên hướng dẫn:** ThS. Huỳnh Xuân Phụng
- **Sinh viên thực hiện:** Đào Nguyên Phương Thảo — MSSV: `24110056`
- **Nhóm:** Serverless (Thực hiện cá nhân)
- **Repository:** [thaodao0809-tech/document-conversion-service](https://github.com/thaodao0809-tech/document-conversion-service)

---

## 1. Tổng quan dự án
Hệ thống chuyển đổi định dạng tài liệu văn phòng (`DOCX`, `XLSX` dung lượng ≤ 20 MB) sang `PDF` hoặc hình ảnh (`PNG`/`JPG`) theo kiến trúc Serverless trên AWS. Lõi xử lý sử dụng **Headless LibreOffice** được đóng gói dưới dạng **AWS Lambda Container Image**, kết hợp **SQS** để xử lý bất đồng bộ và cơ chế **Dead-Letter Queue (DLQ)** để lưu giữ các thông điệp không được xử lý thành công sau số lần nhận được cấu hình.

---

## 2. Cấu trúc lưu trữ theo tuần

| Thư mục | Nội dung chính | Trạng thái |
| :--- | :--- | :---: |
| [`week_1/`](./week_1) | Nghiên cứu dịch vụ AWS, thiết kế kiến trúc, sơ đồ luồng dữ liệu, thiết lập hạ tầng nền tảng (`us-east-1`, `LabRole`, S3, SQS, ECR), gắn tag, worklog và minh chứng Tuần 1. | Hoàn thành |
| [`week_2/`](./week_2) | Xây dựng Docker Image tích hợp LibreOffice, font tiếng Việt và công cụ chuyển PDF thành ảnh; đẩy Image lên ECR; triển khai Converter Worker, API Handler, tích hợp S3 → SQS và API Gateway; kiểm thử luồng xử lý. | Đang chờ |
| [`week_3/`](./week_3) | Tích hợp toàn trình, cấu hình bảo mật, giám sát CloudWatch Logs/Metrics và tự động hóa triển khai (IaC). | Đang chờ |
| [`week_4/`](./week_4) | Kiểm thử tổng thể (file ≤ 20 MB, corrupt files, đo thời gian theo định dạng), tối ưu chi phí, dọn dẹp tài nguyên, báo cáo và video demo. | Đang chờ |

---

## 3. Nhật ký tiến độ đã xác minh
- **Tuần 1:** Hoàn tất nghiên cứu dịch vụ (Lambda Container Image, ECR, S3, SQS, API Gateway) và ràng buộc AWS Learner Lab. Đã thiết kế kiến trúc bất đồng bộ (S3 Presigned URL + SQS + DLQ), vẽ sơ đồ hệ thống, khởi tạo hạ tầng nền tảng trên vùng `us-east-1` sử dụng `LabRole` có sẵn và gắn đầy đủ tag `Project`/`Owner`. *(Chi tiết xem tại thư mục [`week_1/`](./week_1))*.
- **Tuần 2:** *(Chưa triển khai)*
- **Tuần 3:** *(Chưa triển khai)*
- **Tuần 4:** *(Chưa triển khai)*

---

## 4. Quy tắc bảo mật & Minh bạch AI
- **Bảo mật thông tin:** Tuyệt đối không lưu trữ `Access Key`, `Secret Key`, `Session Token`, `Presigned URL` còn hiệu lực hoặc thông tin nhạy cảm lên repository.
- **Minh bạch sử dụng AI:** Các công cụ AI (LLM) chỉ được dùng để tra cứu giới hạn dịch vụ, rà soát câu chữ và hỗ trợ gỡ lỗi; mọi quyết định kiến trúc, sơ đồ và cấu hình tài nguyên trên AWS Learner Lab đều do sinh viên trực tiếp thực hiện và kiểm chứng.
