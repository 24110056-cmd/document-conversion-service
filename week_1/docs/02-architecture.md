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
   - **Amazon SQS DLQ (`doc-conversion-dlq-24110056`):** Hàng đợi lưu giữ các thông điệp lỗi khi đạt ngưỡng số lần nhận được cấu hình (`maxReceiveCount = 2`).
3. **Lớp xử lý tính toán (Compute & Registry Layer):**
   - **Amazon ECR (`doc-converter-lambda`):** Kho lưu trữ Private Docker Image chứa runtime Python, Headless LibreOffice, `pdftoppm` và các thư viện cần thiết.
   - **Converter Worker Lambda (Container Image, RAM ≥ 2 GB):** Nhận thông điệp từ SQS Main Queue, thực thi tác vụ chuyển đổi tài liệu trong không gian tạm `/tmp`, đo lường thời gian xử lý và lưu kết quả về S3.
   - **DLQ Handler Lambda:** Tiếp nhận thông điệp từ SQS DLQ sau khi tác vụ vượt quá số lần nhận cho phép, cập nhật trạng thái tệp thành `FAILED` và ghi nhận thông tin lỗi.
4. **Lớp bảo mật & Giám sát (Security & Observability):**
   - **IAM `LabRole`:** Role thực thi được gán cho các Lambda Function để truy cập tài nguyên AWS theo quyền được cấp. Quyền cho phép API Gateway gọi Lambda và S3 gửi sự kiện sang SQS được thiết lập riêng bằng resource-based policy tương ứng.
   - **Amazon CloudWatch:** Thu thập log thực thi của các Lambda Function, hỗ trợ theo dõi lỗi và ghi nhận số liệu thời gian chuyển đổi theo từng định dạng tệp.

---

## 2. Quyết định thiết kế kỹ thuật (Architecture Decision Records)

| Vấn đề kỹ thuật | Giải pháp lựa chọn | Lý do đánh đổi (Trade-offs) |
| :--- | :--- | :--- |
| **Giới hạn payload 10 MB của API Gateway** | Sử dụng **S3 Presigned URL** | Cho phép Client upload trực tiếp tệp lên tới **20 MB** vào S3 mà không truyền dữ liệu tệp qua API Gateway hoặc API Handler Lambda, giảm tải cho lớp giao tiếp. |
| **Timeout mặc định 29 giây của API Gateway REST API** | Tách luồng xử lý bất đồng bộ qua **Amazon SQS** | Quá trình chuyển đổi tài liệu có thể kéo dài và không nên phụ thuộc vào thời gian chờ phản hồi của API. SQS giúp API trả kết quả tiếp nhận tác vụ sớm, còn Worker xử lý ở nền. |
| **Giới hạn gói triển khai ZIP 250 MB (sau giải nén) của AWS Lambda** | Đóng gói dưới dạng **Lambda Container Image (ECR)** | Container Image hỗ trợ dung lượng tối đa **10 GB**, phù hợp để đóng gói Python, Headless LibreOffice, công cụ chuyển PDF thành ảnh và các thư viện phụ thuộc. |
| **Cô lập tệp hỏng (Corrupt files)** | Cấu hình **SQS Redrive Policy + Dead-Letter Queue** | Cô lập các thông điệp xử lý thất bại sau số lần nhận được cấu hình, tránh việc tiếp tục xử lý lặp vô hạn và hỗ trợ kiểm tra lỗi. |

---

## 3. Luồng dữ liệu chi tiết (End-to-End Sequence)

1. **Yêu cầu cấp quyền tải lên và khởi tạo trạng thái:** Client gọi `POST /upload` (gửi kèm `filename` và `target_format`) tới **API Gateway**. **API Handler Lambda** kiểm tra dữ liệu đầu vào, tạo `file_id` duy nhất (UUID), sinh S3 Presigned URL cho đường dẫn `input/<target_format>/<file_id>/<filename>` và khởi tạo `status.json` tại `output/<file_id>/status.json` với trạng thái `PROCESSING`. Sau đó, API trả Presigned URL và `file_id` cho Client.

2. **Tải tệp nguồn lên S3:** Client sử dụng phương thức `HTTP PUT` cùng Presigned URL để tải trực tiếp tệp nguồn `DOCX` hoặc `XLSX` (dung lượng không vượt quá 20 MB) lên **S3 Bucket** tại tiền tố `input/`.

3. **Phát sự kiện sang SQS:** Khi S3 nhận được tệp mới, sự kiện `s3:ObjectCreated:*` tại tiền tố `input/` tự động gửi thông điệp chứa thông tin `bucket` và `key` vào **SQS Main Queue**. Converter Worker phân tích S3 Key để xác định `target_format`, `file_id` và tên tệp nguồn.

4. **Chuyển đổi tài liệu bất đồng bộ:** **Converter Worker Lambda** nhận thông điệp từ SQS Main Queue và thực hiện các bước:
   - Tải tệp nguồn từ S3 về thư mục tạm `/tmp/<file_id>/`.
   - Ghi nhận thời điểm bắt đầu xử lý (`t_start`).
   - Gọi `libreoffice --headless --convert-to pdf --outdir /tmp/<file_id>/out /tmp/<file_id>/<filename>` để chuyển đổi tài liệu sang PDF. Nếu định dạng đầu ra là ảnh, tiếp tục sử dụng `pdftoppm` để tách các trang PDF thành ảnh.
   - Ghi nhận thời điểm kết thúc và tính thời gian xử lý (`duration_ms = t_end - t_start`), lưu thông tin vào `timing.json` tại `output/<file_id>/timing.json`.
   - Tải tệp kết quả lên S3 tại `output/<file_id>/`, cập nhật `status.json` thành `COMPLETED` và dọn dẹp dữ liệu tạm trong khối `finally`.

5. **Xử lý lỗi và chuyển thông điệp vào DLQ (Error Path):** Nếu quá trình chuyển đổi thất bại, không tạo được tệp kết quả hoặc phát sinh ngoại lệ, Converter Worker ghi nhận lỗi và ném ngoại lệ để thông điệp được SQS nhận lại theo cơ chế Visibility Timeout và Redrive Policy. Khi số lần nhận thông điệp đạt ngưỡng `maxReceiveCount = 2` đã cấu hình, SQS chuyển thông điệp sang **Dead-Letter Queue (DLQ)**. **DLQ Handler Lambda** tiếp nhận thông điệp từ DLQ, xác định `file_id`, cập nhật `status.json` thành `FAILED` và ghi thông tin lỗi vào CloudWatch Logs. Sau khi xử lý thành công, thông điệp được xử lý theo cơ chế xác nhận và xóa của Lambda event source mapping.

6. **Truy vấn trạng thái và tải kết quả:** Client gọi `GET /result/{file_id}` thông qua **API Gateway**. **API Handler Lambda** đọc `status.json` trong S3 để xác định trạng thái hiện tại:
   - Nếu `PROCESSING`: trả về thông báo tài liệu đang chờ hoặc đang được xử lý.
   - Nếu `COMPLETED`: trả về trạng thái thành công, Presigned URL để tải kết quả và thông tin thời gian xử lý được đọc từ `timing.json`.
   - Nếu `FAILED`: trả về trạng thái thất bại và thông báo lỗi phù hợp.

---

## 4. Sơ đồ quy trình hoạt động (Workflow Diagram)

Sơ đồ dưới đây minh họa trình tự hoạt động tổng thể của Document Conversion Service, từ khi Client gửi yêu cầu tải tài liệu lên, hệ thống tiếp nhận và chuyển đổi tài liệu bất đồng bộ, cho đến khi Client truy vấn trạng thái và tải kết quả.

![Document Conversion Service Workflow](../diagrams/workflow-diagram.png)

**Các luồng xử lý chính:**

- **Upload Flow:** Client gửi yêu cầu `POST /upload`, nhận Presigned PUT URL và tải tài liệu trực tiếp lên S3.
- **Conversion Flow:** S3 gửi sự kiện đến SQS Main Queue, kích hoạt Converter Worker Lambda thực hiện chuyển đổi.
- **Success Flow:** Tệp kết quả được lưu vào S3, trạng thái cập nhật thành `COMPLETED` và thông tin thời gian được ghi vào `timing.json`.
- **Failure Flow:** SQS thực hiện retry theo Redrive Policy. Khi vượt quá `maxReceiveCount`, thông điệp được chuyển vào DLQ để DLQ Handler Lambda cập nhật trạng thái `FAILED`.
- **Result Retrieval Flow:** Client gọi `GET /result/{file_id}` để kiểm tra trạng thái và nhận Presigned GET URL nếu chuyển đổi thành công.

Sơ đồ quy trình hoạt động bổ trợ cho sơ đồ kiến trúc tổng thể: sơ đồ kiến trúc thể hiện các thành phần và mối quan hệ kết nối, trong khi Workflow Diagram thể hiện trình tự xử lý và các nhánh thành công, thất bại của hệ thống.

## 5. Khai báo minh bạch sử dụng AI

- **Hỗ trợ từ AI (LLM):** Tra cứu giới hạn dịch vụ (API Gateway, SQS, Lambda container) và rà soát câu chữ, bảng quyết định kiến trúc.
- **Tự thực hiện bởi sinh viên:** Chốt mô hình Presigned URL + SQS + DLQ, thiết kế luồng dữ liệu 6 bước, phân chia tiền tố S3 và vẽ sơ đồ kiến trúc.
