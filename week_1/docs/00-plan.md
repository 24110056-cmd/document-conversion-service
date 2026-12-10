# Kế Hoạch Thiết Kế Và Triển Khai Hạ Tầng Tuần 1 (Week 1 Plan)

- **Môn học:** Điện toán đám mây (CLCO332779) — Đợt 2, HK1 2026–2027
- **Đề tài:** Document Format Conversion Service (DOCX/XLSX → PDF, Images) on AWS Lambda
- **Sinh viên thực hiện:** Đào Nguyên Phương Thảo — MSSV: `24110056`
- **Nhóm:** Serverless (Thực hiện cá nhân)
- **Môi trường:** AWS Academy Learner Lab (`us-east-1`)

---

## 1. Mục tiêu Tuần 1 (Phase 1 — Foundation)
Hoàn thiện toàn bộ phần nghiên cứu dịch vụ, thiết kế kiến trúc luồng dữ liệu và khởi tạo hạ tầng nền tảng tối thiểu trên AWS Learner Lab nhằm phục vụ việc đóng gói và triển khai Lambda Container ở Tuần 2.

**Tiêu chí hoàn thành (Definition of Done):**
- [x] Phân tích đầy đủ vai trò và giới hạn của 5 dịch vụ AWS cốt lõi (`API Gateway`, `Lambda Container`, `ECR`, `S3`, `SQS`).
- [x] Hoàn thiện sơ đồ kiến trúc hệ thống (`architecture.png`) thể hiện rõ luồng xử lý bất đồng bộ và luồng cô lập file lỗi (DLQ).
- [x] Khởi tạo thành công hạ tầng nền tảng trên vùng `us-east-1` sử dụng `LabRole` có sẵn.
- [x] Gắn đầy đủ thẻ định danh (`Tags`) cho 100% tài nguyên đã tạo.
- [x] Lưu trữ đầy đủ ảnh chụp minh chứng AWS Console (hiển thị rõ Account ID, Region, thời gian) và nhật ký công việc (`week_1/docs/worklog.csv`).

---

## 2. Phân tích lựa chọn dịch vụ & Giải pháp kiến trúc

| Dịch vụ AWS | Vai trò trong hệ thống | Vấn đề giải quyết & Ràng buộc Learner Lab |
| :--- | :--- | :--- |
| **Amazon API Gateway** | Cung cấp REST API (`POST /upload`, `GET /result/{file_id}`) | Cổng giao tiếp thống nhất cho Client; giới hạn payload 10 MB và timeout 29 giây nên không truyền file trực tiếp qua đây. |
| **Amazon S3** | Lưu trữ tệp nguồn (`input/`) và tệp kết quả (`output/`) | Sử dụng **S3 Presigned URL** giúp Client upload trực tiếp tệp ≤ 20 MB lên S3, đồng thời kích hoạt sự kiện sang SQS. |
| **Amazon SQS** | Hàng đợi điều phối (`Main Queue`) + Hàng đợi lỗi (`DLQ`) | Tách biệt luồng nhận file và xử lý nặng để tránh timeout API Gateway; DLQ giữ lại các tệp bị hỏng (corrupt files). |
| **AWS Lambda (Container)** | Chạy API Handler và Worker chuyển đổi (Python + LibreOffice) | Dùng **Container Image** (tối đa 10 GB) thay vì ZIP (250 MB) để chứa trọn bộ Headless LibreOffice; cấp phát **RAM ≥ 2 GB**. |
| **Amazon ECR** | Kho lưu trữ Docker Image (`Private Repository`) | Quản lý phiên bản image của Lambda Worker trên vùng `us-east-1`. |
| **IAM (`LabRole`)** | Role thực thi được gán cho các Lambda Function để truy cập tài nguyên AWS theo quyền được cấp. | Tuân thủ quy định Learner Lab: sử dụng `LabRole` có sẵn, không tạo IAM User/Role mới. Quyền API Gateway gọi Lambda và S3 gửi sự kiện sang SQS được kiểm soát riêng bằng cơ chế resource-based policy tương ứng. |

---

## 3. Luồng dữ liệu hệ thống (Data Flow Design)

1. **Bước 1 — Cấp quyền tải lên và khởi tạo trạng thái:** Client gửi yêu cầu `POST /upload` tới **API Gateway**. **API Handler Lambda** kiểm tra thông tin đầu vào, sinh `file_id` duy nhất, tạo S3 Presigned URL trỏ tới đường dẫn `input/<target_format>/<file_id>/<filename>` và khởi tạo `status.json` tại `output/<file_id>/status.json` với trạng thái `PROCESSING`.

2. **Bước 2 — Upload tệp nguồn:** Client sử dụng Presigned URL để tải trực tiếp tệp văn phòng (`DOCX` hoặc `XLSX`, dung lượng không vượt quá 20 MB) lên **S3 Bucket** tại tiền tố `input/`.

3. **Bước 3 — Kích hoạt hàng đợi:** Sự kiện `s3:ObjectCreated:*` tại tiền tố `input/` tự động gửi thông điệp chứa thông tin `bucket` và `key` vào **SQS Main Queue**. Worker phân tích S3 key để xác định `target_format`, `file_id` và tên tệp nguồn.

4. **Bước 4 — Chuyển đổi bất đồng bộ:** **Converter Lambda** (Container Image lưu trên **ECR**, RAM dự kiến từ 2 GB) nhận thông điệp từ SQS, tải tệp về `/tmp/<file_id>/` và thực hiện chuyển đổi bằng `libreoffice --headless --convert-to pdf`. Nếu định dạng đầu ra là ảnh, hệ thống tiếp tục sử dụng `pdftoppm` để tách các trang PDF thành ảnh. Worker ghi nhận thời gian xử lý, tải kết quả lên S3 tại `output/<file_id>/`, cập nhật `status.json` thành `COMPLETED` và dọn dẹp thư mục tạm trong `finally`.

5. **Bước 5 — Xử lý tệp lỗi và chuyển vào DLQ:** Nếu tệp bị hỏng hoặc quá trình chuyển đổi phát sinh lỗi, Converter Lambda ghi nhận lỗi và ném ngoại lệ để SQS thực hiện cơ chế nhận lại thông điệp theo cấu hình `Maximum receives = 2`. Khi vượt ngưỡng nhận lại, SQS tự động chuyển thông điệp sang **Dead-Letter Queue (DLQ)**. Một **DLQ Handler Lambda** được cấu hình tiếp nhận thông điệp từ DLQ, lấy `file_id`, cập nhật `status.json` thành `FAILED` và ghi thông tin lỗi vào CloudWatch Logs. Sau khi xử lý DLQ thành công, thông điệp có thể được SQS xóa khỏi DLQ theo cơ chế xử lý thông điệp của hàng đợi.

6. **Bước 6 — Truy xuất kết quả:** Client gọi `GET /result/{file_id}` thông qua **API Gateway**. **API Handler Lambda** đọc `status.json` trong S3 để xác định trạng thái hiện tại:
   - Nếu `PROCESSING`: trả về thông báo tài liệu đang chờ hoặc đang được xử lý.
   - Nếu `COMPLETED`: trả về trạng thái thành công, Presigned URL để tải kết quả và thông tin thời gian xử lý từ `timing.json`.
   - Nếu `FAILED`: trả về trạng thái thất bại và thông báo lỗi phù hợp.

---

## 4. Đặc tả cấu hình hạ tầng nền tảng (AWS Setup Specification)

Toàn bộ tài nguyên được triển khai tại vùng **`us-east-1` (N. Virginia)** và áp dụng quy tắc gắn thẻ bắt buộc:
- **Tag 1:** `Key = Project` | `Value = DocConversionService`
- **Tag 2:** `Key = Owner` | `Value = 24110056`

| STT | Dịch vụ | Tên tài nguyên | Thông số cấu hình chi tiết |
| :---: | :--- | :--- | :--- |
| 1 | **IAM Role** | `LabRole` | Kiểm tra và sao chép ARN (`arn:aws:iam::151055672046:role/LabRole`). Không tạo role mới. |
| 2 | **Amazon S3** | `doc-conversion-24110056` | Region: `us-east-1`; bật **Block all public access**; tạo 2 thư mục `input/` và `output/`; bật mã hóa mặc định SSE-S3. |
| 3 | **Amazon SQS (DLQ)** | `doc-conversion-dlq-24110056` | Queue Type: `Standard`; lưu trữ message lỗi không thể chuyển đổi. |
| 4 | **Amazon SQS (Main)** | `doc-conversion-queue-24110056` | Queue Type: `Standard`; **Visibility timeout = `300` giây** (5 phút); kích hoạt DLQ trỏ về `doc-conversion-dlq-24110056` với **Maximum receives = `2`**. |
| 5 | **Amazon ECR** | `doc-converter-lambda` | Visibility: `Private`; `Mutable`, mã hóa `AES-256`, tắt quét tự động khi đẩy. |

---

## 5. Lộ trình thực hiện chi tiết trong Tuần 1

| Phiên làm việc | Nội dung triển khai | Sản phẩm đầu ra | Trạng thái |
| :--- | :--- | :--- | :---: |
| **Phiên 1 (08/12/2026)** | Nghiên cứu đề bài, xác định giới hạn Learner Lab, phân tích dịch vụ AWS, thiết kế luồng xử lý bất đồng bộ và khởi tạo cấu trúc repository GitHub. | `README.md`, `week_1/docs/00-plan.md` | Hoàn thành |
| **Phiên 2 (09/12/2026)** | Vẽ sơ đồ kiến trúc hệ thống bằng công cụ draw.io theo chuẩn bộ icon AWS và xuất file ảnh chất lượng cao. | `week_1/diagrams/architecture.png` | Hoàn thành |
| **Phiên 3 (09/12/2026)** | Khởi động AWS Learner Lab, kiểm tra `LabRole`, khởi tạo S3 Bucket, SQS Main + DLQ, ECR Repository trên `us-east-1` và gắn đủ 2 Tag cho từng tài nguyên. | Tài nguyên AWS hoạt động & bộ ảnh chụp màn hình trong `week_1/evidence/` | Hoàn thành |
| **Phiên 4 (09/12/2026)** | Kiểm tra rà soát bảo mật (không lộ credentials/URL nhạy cảm), cập nhật `README.md` và `week_1/docs/worklog.csv` (`8.5` giờ). | Hoàn tất toàn bộ hồ sơ Tuần 1 trên GitHub | Hoàn thành |

---

## 6. Nguyên tắc bảo mật & Kiểm soát chi phí Tuần 1
- **Bảo mật:** S3 Bucket chặn truy cập công khai 100%; tuyệt đối không đưa `Access Key`, `Secret Key`, `Session Token` hoặc `Presigned URL` lên GitHub.
- **Chi phí:** Các tài nguyên khởi tạo trong Tuần 1 (S3 rỗng, SQS chưa có request, ECR chưa đẩy image) phát sinh chi phí bằng `0.00 USD`, đảm bảo an toàn ngân sách Learner Lab.
- **Minh bạch AI:** Sử dụng công cụ AI (LLM) để tra cứu nhanh giới hạn dịch vụ (API Gateway, SQS, `LabRole`) và rà soát câu chữ; toàn bộ kiến trúc, sơ đồ, cấu hình AWS và commit GitHub do sinh viên trực tiếp thực hiện.
