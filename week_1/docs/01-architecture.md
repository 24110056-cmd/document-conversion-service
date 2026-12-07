# 01 — Phân Tích Dịch Vụ & Thiết Kế Kiến Trúc Hệ Thống

- **Đề tài:** Document Format Conversion Service (DOCX/XLSX → PDF, Images) on AWS Lambda
- **Sinh viên thực hiện:** Đào Nguyên Phương Thảo — MSSV: `24110056`
- **Nhóm:** Serverless (Thực hiện cá nhân)
- **Môi trường triển khai:** AWS Academy Learner Lab (`us-east-1`)

---

## 1. Phân tích dịch vụ AWS & Ràng buộc thiết kế

Để đáp ứng yêu cầu chuyển đổi tài liệu văn phòng (`DOCX`, `XLSX` ≤ 20 MB) sang `PDF` hoặc hình ảnh (`PNG`/`JPG`) trên môi trường AWS Learner Lab, hệ thống lựa chọn tổ hợp 6 dịch vụ Serverless cốt lõi sau:

| Dịch vụ AWS | Vai trò trong kiến trúc | Lý do lựa chọn & Xử lý giới hạn kỹ thuật |
| :--- | :--- | :--- |
| **Amazon API Gateway** | Cung cấp REST API (`POST /upload`, `GET /result/{id}`) | Làm cổng giao tiếp thống nhất với Client. Vì API Gateway giới hạn payload tối đa **10 MB** và timeout **29 giây**, hệ thống không truyền trực tiếp tệp qua API mà chỉ dùng API để cấp phát *Presigned URL* và truy vấn trạng thái. |
| **Amazon S3** | Lưu trữ tệp nguồn (`input/`) và tệp kết quả (`output/`) | Hỗ trợ **S3 Presigned URL** cho phép Client tải trực tiếp tệp ≤ 20 MB lên S3 an toàn, đồng thời tự động phát sự kiện `ObjectCreated` sang SQS. |
| **Amazon SQS** | Hàng đợi điều phối (`Main Queue`) + Hàng đợi lỗi (`DLQ`) | Tách biệt luồng tiếp nhận và luồng chuyển đổi nặng (decoupling), giúp hệ thống chịu tải tốt và không bị timeout. **DLQ** giữ lại các tệp bị lỗi cấu trúc (*corrupt files*) sau khi thử lại thất bại. |
| **AWS Lambda (Container)** | Thực thi API Handler và Worker chuyển đổi (Python + LibreOffice) | Bộ thư viện Headless LibreOffice có dung lượng lớn (~300–500 MB), vượt quá giới hạn **250 MB** của gói ZIP thông thường nên bắt buộc đóng gói dưới dạng **Container Image** (hỗ trợ tối đa **10 GB**) và cấp phát **RAM ≥ 2 GB**. |
| **Amazon ECR** | Kho lưu trữ Docker Image (`Private Repository`) | Lưu trữ, quản lý phiên bản container image chứa môi trường chạy LibreOffice để Lambda kéo về thực thi tại vùng `us-east-1`. |
| **IAM (`LabRole`)** | Quyền thực thi mặc định cho Lambda, S3, SQS | Tuân thủ quy định bắt buộc của AWS Learner Lab: tái sử dụng ARN của `LabRole` có sẵn, tuyệt đối không tạo mới IAM User hoặc IAM Role. |

---

## 2. Sơ đồ kiến trúc & Luồng dữ liệu (Data Flow)

*(Hình ảnh sơ đồ kiến trúc chi tiết được lưu tại: `week_1/docs/architecture.png`)*

### Quy trình xử lý 6 bước (End-to-End Flow):
1. **Khởi tạo phiên tải lên (`POST /upload`):**
   Client gửi yêu cầu tải tệp (kèm tên tệp và định dạng đích mong muốn: `pdf` hoặc `png/jpg`) tới **API Gateway**. **API Lambda** sinh một mã định danh duy nhất (`file_id`) và tạo một **S3 Presigned URL** (có thời hạn ngắn) trỏ tới đường dẫn `input/<file_id>.<ext>`.
2. **Tải tệp nguồn trực tiếp lên S3:**
   Client sử dụng Presigned URL vừa nhận để upload trực tiếp tệp `DOCX` hoặc `XLSX` (≤ 20 MB) lên **Amazon S3 (`input/`)**.
3. **Kích hoạt sự kiện vào hàng đợi:**
   Ngay khi tệp được ghi hoàn tất vào thư mục `input/`, cơ chế **S3 Event Notification** (`s3:ObjectCreated:*`) tự động đẩy một thông điệp JSON chứa thông tin tệp (`bucket`, `key`, `file_id`) vào **SQS Main Queue**.
4. **Xử lý chuyển đổi bất đồng bộ:**
   **Converter Lambda** (sử dụng Container Image từ **Amazon ECR**, cấu hình RAM ≥ 2 GB) lắng nghe và nhận thông điệp từ SQS:
   - Tải tệp nguồn từ S3 về thư mục tạm `/tmp`.
   - Khởi chạy tiến trình `libreoffice --headless --convert-to` để xuất ra tệp PDF hoặc hình ảnh.
   - Ghi nhận thời gian thực thi (*execution time*) theo từng định dạng (`DOCX` vs `XLSX`) vào log.
   - Tải tệp kết quả lên thư mục **`output/`** trên S3.
5. **Xử lý ngoại lệ tệp hỏng (Corrupt-File Handling):**
   Trường hợp tệp đầu vào bị hỏng định dạng khiến LibreOffice trả về mã lỗi hoặc timeout, Converter Lambda bắt ngoại lệ, ghi nhận trạng thái lỗi và ném lỗi để SQS thực hiện cơ chế thử lại (*retry*) tối đa **2 lần**. Sau 2 lần thất bại, thông điệp tự động chuyển sang **SQS Dead-Letter Queue (DLQ)** để cô lập.
6. **Truy xuất kết quả (`GET /result/{file_id}`):**
   Client gọi API kiểm tra tiến độ. Nếu tệp đã tồn tại trong `output/`, **API Lambda** tạo Presigned URL tải xuống trả về cho Client; nếu thông điệp đã rơi vào DLQ hoặc chưa xong, API trả về trạng thái tương ứng (`FAILED` hoặc `PROCESSING`).

---

## 3. Đặc tả cấu hình hạ tầng nền tảng Tuần 1

Toàn bộ tài nguyên nền tảng được thiết lập tại vùng **`us-east-1` (N. Virginia)** và gắn đồng bộ 2 thẻ định danh (`Tags`) phục vụ quản lý và thống kê chi phí:
- `Project = DocConversionService`
- `Owner = 24110056`

| Dịch vụ | Tên tài nguyên | Thông số cấu hình kỹ thuật |
| :--- | :--- | :--- |
| **IAM Role** | `LabRole` | Sử dụng sẵn `arn:aws:iam::<ACCOUNT_ID>:role/LabRole` của Learner Lab. |
| **Amazon S3** | `doc-conversion-24110056` | Bật *Block all public access*; mã hóa mặc định SSE-S3; tạo sẵn 2 tiền tố thư mục `input/` và `output/`. |
| **Amazon SQS (DLQ)** | `doc-conversion-dlq-24110056` | Loại hàng đợi: `Standard`; lưu trữ các message lỗi không thể xử lý. |
| **Amazon SQS (Main)** | `doc-conversion-queue-24110056` | Loại hàng đợi: `Standard`; `Visibility timeout = 300 giây` (lớn hơn thời gian chạy tối đa của Lambda); bật Redrive Policy trỏ về DLQ với `Maximum receives = 2`. |
| **Amazon ECR** | `doc-converter-lambda` | Kho lưu trữ riêng tư (`Private`) tại `us-east-1`, sẵn sàng nhận Docker Image ở Tuần 2. |

---

## 4. Khai báo minh bạch sử dụng AI
- **Hỗ trợ từ AI (LLM):** Tham khảo giải pháp kiến trúc tách luồng (S3 Presigned URL + SQS + DLQ) nhằm khắc phục giới hạn kích thước payload và thời gian chờ của API Gateway; hỗ trợ chuẩn hóa bố cục tài liệu Markdown.
- **Tự thực hiện bởi sinh viên:** Phân tích yêu cầu đề bài, lựa chọn thông số cấu hình dịch vụ, vẽ sơ đồ kiến trúc trên draw.io và trực tiếp triển khai kiểm chứng trên AWS Learner Lab.
