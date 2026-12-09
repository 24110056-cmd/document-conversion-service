# 02 — Thiết Kế Kiến Trúc & Luồng Dữ Liệu Hệ Thống

- **Môn học:** Điện toán đám mây (CLCO332779) — Đợt 2, HK1 2026–2027
- **Đề tài:** Document Format Conversion Service (DOCX/XLSX → PDF, Images) on AWS Lambda
- **Sinh viên thực hiện:** Đào Nguyên Phương Thảo — MSSV: `24110056`
- **Nhóm:** Serverless (Thực hiện cá nhân)
- **Môi trường triển khai:** AWS Academy Learner Lab (`us-east-1`)

---

## 1. Kiến trúc tổng thể (System Architecture)

Hệ thống áp dụng mô hình **Event-Driven Serverless Architecture** kết hợp **Queue-Based Load Leveling** (điều phối tải qua hàng đợi SQS) và **Claim-Check Pattern** (dùng S3 Presigned URL để truyền tải tệp lớn).

*(Sơ đồ kiến trúc trực quan được lưu tại: `week_1/diagrams/architecture.png`)*

![Kiến trúc tổng thể Document Conversion Service](../diagrams/architecture.png)

### Các thành phần chính trong kiến trúc:
1. **Lớp giao tiếp (API Layer):**
   - **Amazon API Gateway (REST API):** Tiếp nhận yêu cầu từ Client qua hai endpoint chính `POST /upload` và `GET /result/{file_id}`.
   - **API Handler Lambda (Python):** Xử lý nhẹ, tạo mã định danh tác vụ (`file_id`), sinh *S3 Presigned URL* để tải tệp lên/xuống và truy vấn trạng thái xử lý.
2. **Lớp lưu trữ & Điều phối (Storage & Messaging Layer):**
   - **Amazon S3 (`doc-conversion-24110056`):** Phân tách thành 2 tiền tố thư mục logic:
     - `input/`: Chứa tệp văn phòng gốc (`DOCX`, `XLSX`) do Client tải lên.
     - `output/`: Chứa tệp kết quả (`PDF`, `PNG`/`JPG`) sau khi chuyển đổi thành công.
   - **Amazon SQS (`doc-conversion-queue-24110056`):** Hàng đợi chuẩn nhận sự kiện từ S3 để kích hoạt Worker bất đồng bộ.
   - **Amazon SQS DLQ (`doc-conversion-dlq-24110056`):** Hàng đợi lưu giữ các thông điệp lỗi sau khi vượt quá số lần thử lại (`maxReceiveCount = 2`).
3. **Lớp xử lý tính toán (Compute & Registry Layer):**
   - **Amazon ECR (`doc-converter-lambda`):** Kho lưu trữ Private Docker Image chứa runtime Python và bộ thư viện Headless LibreOffice.
   - **Converter Worker Lambda (Container Image, RAM ≥ 2 GB):** Thực thi tác vụ chuyển đổi tài liệu trong không gian tạm `/tmp`, đo lường thời gian xử lý và đẩy kết quả về S3.
4. **Lớp bảo mật & Giám sát (Security & Observability):**
   - **IAM `LabRole`:** Cấp quyền tương tác giữa API Gateway, Lambda, S3, SQS và ECR theo đúng giới hạn Learner Lab.
   - **Amazon CloudWatch:** Thu thập log thực thi và số liệu đo thời gian chuyển đổi theo từng định dạng tệp.

---

## 2. Quyết định thiết kế kỹ thuật (Architecture Decision Records)

| Vấn đề kỹ thuật | Giải pháp lựa chọn | Lý do đánh đổi (Trade-offs) |
| :--- | :--- | :--- |
| **Giới hạn payload 10 MB của API Gateway** | Sử dụng **S3 Presigned URL** | Cho phép Client upload trực tiếp tệp lên tới **20 MB** vào S3 mà không đi qua băng thông của API Gateway/API Lambda, giảm chi phí và độ trễ. |
| **Giới hạn timeout 29 giây của API Gateway** | Tách luồng bất đồng bộ qua **Amazon SQS** | Việc khởi động LibreOffice (Cold Start) và render tệp nặng có thể mất 10–45 giây. SQS giúp tách biệt việc nhận file và xử lý nền, tránh lỗi `504 Gateway Timeout`. |
| **Giới hạn gói ZIP 250 MB của AWS Lambda** | Đóng gói dưới dạng **Lambda Container Image (ECR)** | Bộ cài Headless LibreOffice + font chữ tiêu chuẩn chiếm > 350 MB, chỉ có thể đóng gói qua Docker Image (hỗ trợ tối đa **10 GB**). |
| **Cô lập tệp hỏng (Corrupt files)** | Cấu hình **SQS Redrive Policy + Dead-Letter Queue** | Tránh vòng lặp vô hạn làm tốn ngân sách Lambda khi gặp tệp bị lỗi cấu trúc; dễ dàng kiểm tra lại các tệp lỗi trong DLQ. |

---

## 3. Luồng dữ liệu chi tiết (End-to-End Sequence)

1. **Yêu cầu cấp quyền tải lên:** Client gọi `POST /upload` (gửi kèm `filename` và `target_format`) tới **API Gateway** → **API Lambda** tạo `file_id` (UUID), sinh Presigned URL cho đường dẫn `input/<target_format>/<file_id>/<filename>` và trả về cho Client.
2. **Tải tệp nguồn lên S3:** Client dùng phương thức `HTTP PUT` tải trực tiếp tệp `DOCX`/`XLSX` (≤ 20 MB) lên **S3 Bucket**.
3. **Phát sự kiện sang SQS:** Sự kiện `s3:ObjectCreated:*` trên tiền tố `input/` tự động gửi bản tin JSON vào **SQS Main Queue**.
4. **Chuyển đổi định dạng tài liệu:** **Converter Lambda** nhận bản tin từ SQS:
   - Tách chuỗi S3 Key (`input/<target_format>/<file_id>/<filename>`) để lấy định dạng đầu ra (`target_format`) và tải tệp về thư mục `/tmp/<file_id>/`.
   - Ghi nhận mốc thời gian bắt đầu (`t_start`).
   - Gọi `libreoffice --headless --convert-to pdf --outdir /tmp/<file_id>/out /tmp/<file_id>/<filename>` (nếu `target_format` là ảnh thì tách tiếp trang PDF bằng `pdftoppm`).
   - Tính thời gian chuyển đổi (`duration_ms = t_end - t_start`) và ghi log theo loại tệp (`DOCX`/`XLSX`).
   - Tải tệp kết quả lên `output/<file_id>/` trên S3 và xóa dữ liệu tạm trong `/tmp`.
5. **Xử lý lỗi (Error Path):** Nếu tiến trình LibreOffice trả về mã lỗi khác `0` hoặc không sinh ra tệp kết quả, Lambda ném ngoại lệ để SQS thử lại tối đa `2` lần trước khi đẩy bản tin vào **SQS DLQ**.
6. **Truy vấn & Tải kết quả:** Client gọi `GET /result/{file_id}` → **API Lambda** kiểm tra sự tồn tại của tệp trong `output/<file_id>/`:
   - Nếu đã có kết quả: Trả về trạng thái `COMPLETED` kèm Presigned URL tải tệp.
   - Nếu đang xử lý: Trả về trạng thái `PROCESSING`.

---

## 4. Khai báo minh bạch sử dụng AI

- **Hỗ trợ từ AI (LLM):** Tra cứu giới hạn dịch vụ (API Gateway, SQS, Lambda container) và rà soát câu chữ, bảng quyết định kiến trúc.
- **Tự thực hiện bởi sinh viên:** Chốt mô hình Presigned URL + SQS + DLQ, thiết kế luồng dữ liệu 6 bước, phân chia tiền tố S3 và vẽ sơ đồ kiến trúc.
