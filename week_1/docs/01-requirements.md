# 01 — Đặc Tả Yêu Cầu Hệ Thống (System Requirements Specification)

- **Môn học:** Điện toán đám mây (CLCO332779) — Đợt 2, HK1 2026–2027
- **Đề tài:** Document Format Conversion Service (DOCX/XLSX → PDF, Images) on AWS Lambda
- **Sinh viên thực hiện:** Đào Nguyên Phương Thảo — MSSV: `24110056`
- **Nhóm:** Serverless (Thực hiện cá nhân)
- **Môi trường triển khai:** AWS Academy Learner Lab (`us-east-1`)

---

## 1. Mục tiêu bài toán (Problem Statement)
Xây dựng dịch vụ chuyển đổi định dạng tài liệu văn phòng (`DOCX`, `XLSX`) sang `PDF` hoặc hình ảnh (`PNG`/`JPG`) hoạt động hoàn toàn theo mô hình Serverless trên AWS. Hệ thống sử dụng **Headless LibreOffice** đóng gói trong **AWS Lambda Container Image** để xử lý chuyển đổi không cần giao diện đồ họa, kết hợp hàng đợi **SQS** nhằm đảm bảo độ ổn định cho các tệp dung lượng lớn.

---

## 2. Yêu cầu chức năng (Functional Requirements)

- **FR-01 — API Tải tệp lên (Upload API):**
  Cung cấp endpoint cho phép Client yêu cầu tải tệp nguồn (`DOCX` hoặc `XLSX`, dung lượng tối đa **20 MB**) thông qua S3 Presigned URL và nhận về mã định danh tác vụ (`file_id`).
- **FR-02 — Chuyển đổi định dạng tài liệu (Document Conversion):**
  Tự động kích hoạt Worker Lambda khi có tệp mới tải lên S3; chạy `libreoffice --headless` để chuyển đổi sang định dạng đích (`PDF` hoặc `PNG`/`JPG`) và lưu kết quả vào thư mục đầu ra trên S3.
- **FR-03 — Xử lý bất đồng bộ qua hàng đợi (SQS Queue Processing):**
  Tách biệt luồng tiếp nhận tệp và luồng chuyển đổi qua Amazon SQS để tránh lỗi hết thời gian chờ (timeout 29 giây) của API Gateway đối với các tệp nặng.
- **FR-04 — Đo lường hiệu năng xử lý (Per-File-Type Timing):**
  Ghi nhận thời gian xử lý thực tế (tính bằng mili-giây/giây) phân tách theo từng loại định dạng tệp đầu vào (`DOCX` vs `XLSX`) và đầu ra (`PDF` vs `Images`) vào hệ thống log.
- **FR-05 — Xử lý lỗi tệp hỏng (Corrupt-File Error Handling):**
  Phát hiện các tệp đầu vào bị hỏng cấu trúc hoặc sai định dạng, bắt ngoại lệ an toàn mà không làm treo Worker, và chuyển thông điệp lỗi sang **Dead-Letter Queue (DLQ)** sau số lần thử lại quy định.
- **FR-06 — API Truy xuất kết quả (Result-Retrieval API):**
  Cung cấp endpoint cho phép Client tra cứu trạng thái xử lý theo `file_id` (`PROCESSING`, `COMPLETED`, `FAILED`) và nhận liên kết tải tệp kết quả từ S3.

---

## 3. Yêu cầu phi chức năng & Ràng buộc AWS Learner Lab

### 3.1. Thông số kỹ thuật bắt buộc
- **Dịch vụ AWS sử dụng:** Amazon API Gateway, AWS Lambda (Container Image), Amazon ECR, Amazon S3, Amazon SQS.
- **Cấu hình Lambda Converter:** Bộ nhớ cấp phát **RAM ≥ 2 GB** (2048 MB trở lên) để đảm bảo LibreOffice khởi chạy và xử lý mượt mà tệp 20 MB trong thư mục `/tmp`.
- **Giới hạn kích thước đầu vào:** Hỗ trợ tệp kiểm thử có dung lượng **≤ 20 MB**.

### 3.2. Ràng buộc môi trường AWS Academy Learner Lab
- **Khu vực triển khai (Region):** Chỉ sử dụng `us-east-1` (hoặc `us-west-2`).
- **Quản lý quyền (IAM):** Bắt buộc sử dụng `LabRole` có sẵn; tuyệt đối không tạo mới IAM User hoặc IAM Role.
- **Gắn thẻ định danh (Tagging):** Toàn bộ tài nguyên khởi tạo phải gắn đầy đủ 2 thẻ: `Project=DocConversionService` và `Owner=24110056`.
- **Kiểm soát ngân sách:** Tắt/xóa tài nguyên sau mỗi phiên làm việc nếu không sử dụng và thống kê tổng chi phí thực tế cuối đợt.

---

## 4. Sản phẩm bàn giao Phase 1 (Deliverables Checklist)
- [ ] **Lambda Container Image:** Dockerfile và mã nguồn xử lý chuyển đổi bằng Headless LibreOffice lưu trữ trên Amazon ECR.
- [ ] **Hệ thống API & Hàng đợi:** API Upload, API Result-Retrieval, S3 Bucket (`input/`, `output/`), SQS Main Queue và SQS DLQ hoạt động thông suốt.
- [ ] **Báo cáo đo lường & Xử lý lỗi:** Số liệu thời gian chuyển đổi theo từng loại tệp và minh chứng xử lý thành công kịch bản tệp hỏng (corrupt file).
- [ ] **Hồ sơ minh chứng GitHub:** Ảnh chụp AWS Console (rõ Account ID, Region `us-east-1`, thời gian), sơ đồ kiến trúc, nhật ký công việc hàng tuần (≥ 8 giờ/tuần) và video demo ≤ 10 phút.
