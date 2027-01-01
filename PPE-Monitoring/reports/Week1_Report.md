# BÁO CÁO TIẾN ĐỘ TUẦN 1 (WEEK 1 REPORT)

**Đề tài:** Workplace Safety Monitoring: Detecting Personal Protective Equipment (PPE) (Group: AI/ML)  
**Môn học:** Cloud Computing đợt 2 – HK1 2026–2027 (Trường Đại học Sư phạm Kỹ thuật TP.HCM – HCMUTE)  
**Giảng viên hướng dẫn (GVHD):** ThS. Huỳnh Xuân Phụng  
**Thời gian Tuần 1:** 04/12/2026 – 11/12/2026  

---

## 1. Thông tin nhóm và môi trường AWS Learner Lab

| Hạng mục | Thông tin chi tiết |
| --- | --- |
| **Trưởng nhóm** | `24110324` (`24110324@student.hcmute.edu.vn`) |
| **Thành viên** | `24110260` (`24110260@student.hcmute.edu.vn`) |
| **AWS Account ID** | `6821-3367-2917` (`voclabs/user5793899=24110260@student.hcmute.edu.vn`) |
| **Region triển khai** | `us-east-1` (US East – N. Virginia) |
| **IAM Role sử dụng** | `LabRole` (tuân thủ quy định không tạo IAM User/Role mới) |
| **Kiến trúc** | Serverless Event-Driven (0 EC2, 0 EBS — chi phí chờ gần như bằng \$0) |

---

## 2. Mục tiêu Tuần 1 (Theo kế hoạch 4 tuần)

Theo yêu cầu đề tài Phase 1 (4 tuần), mục tiêu Tuần 1 gồm:
1. Nghiên cứu chi tiết các dịch vụ AWS cần dùng: **Amazon S3**, **AWS Lambda**, **Amazon Rekognition (`DetectProtectiveEquipment`)**, **Amazon DynamoDB**, **Amazon SNS**, **Amazon API Gateway** và **Amazon CloudWatch**.
2. Thiết kế kiến trúc tổng thể cho pipeline giám sát bảo hộ lao động (mũ bảo hộ `HEAD_COVER`, khẩu trang `FACE_COVER`, găng tay `HAND_COVER`) và vẽ sơ đồ kiến trúc.
3. Thiết kế cấu trúc lưu trữ (S3 prefix theo khu vực) và mô hình dữ liệu (DynamoDB Primary Key hỗ trợ truy vấn thống kê theo khu vực).
4. Khởi tạo hạ tầng nền tảng trên AWS Learner Lab (`us-east-1`, `LabRole`), áp dụng quy ước gắn thẻ tài nguyên (`Project` / `Owner`), và xác nhận kênh nhận cảnh báo email qua SNS.

---

## 3. Nghiên cứu dịch vụ AWS & Thiết kế kiến trúc

### 3.1. Vai trò các dịch vụ trong hệ thống Phase 1

| Dịch vụ AWS | Vai trò trong hệ thống | Cấu hình / Đặc điểm chính |
| --- | --- | --- |
| **Amazon S3** | Lưu trữ ảnh công trường từ camera mô phỏng theo từng khu vực và kích hoạt sự kiện khi có ảnh mới | Bucket `ppe-monitoring-2026`, chia nhánh `images/zone-a/`, `zone-b/`, `zone-c/` và `processed/` |
| **AWS Lambda** | Xử lý sự kiện `ObjectCreated` từ S3, điều phối gọi Rekognition, phân loại kết quả, ghi DynamoDB và gửi SNS | Function `PPEImageProcessor` (Python 3.12, 256 MB, Timeout 30s, `LabRole`) — triển khai lõi ở Tuần 2 |
| **Amazon Rekognition** | Phát hiện người và thiết bị bảo hộ cá nhân qua API `DetectProtectiveEquipment` | Kiểm tra 3 loại: `HEAD_COVER`, `FACE_COVER`, `HAND_COVER` với ngưỡng `MinConfidence = 80%` |
| **Amazon DynamoDB** | Lưu lịch sử kết quả kiểm tra (cả an toàn, vi phạm và cần xem xét) phục vụ truy vấn thống kê theo khu vực | Bảng `PPEViolations`, chế độ **On-Demand**, PK: `area (S)`, SK: `event_key (S)` |
| **Amazon SNS** | Gửi cảnh báo tức thời đến người quản lý an toàn khi phát hiện vi phạm PPE | Standard Topic `PPE-Safety-Alerts` (Display name: `PPE Alert`), giao thức Email |
| **Amazon CloudWatch** | Thu thập log thực thi của Lambda phục vụ giám sát và gỡ lỗi | Log group `/aws/lambda/PPEImageProcessor` |
| **Amazon API Gateway** | Cung cấp REST API truy vấn số liệu vi phạm theo khu vực cho Dashboard | Dự kiến tích hợp ở Tuần 3 |

### 3.2. Sơ đồ kiến trúc hệ thống

Sơ đồ kiến trúc chi tiết được lưu dưới dạng ảnh độ phân giải cao tại:
- [diagrams/architecture-diagram.png](diagrams/architecture-diagram.png)
- [diagrams/architecture-diagram.svg](diagrams/architecture-diagram.svg)
- [diagrams/architecture-diagram.mmd](diagrams/architecture-diagram.mmd)

![Sơ đồ kiến trúc hệ thống PPE Monitoring](diagrams/architecture-diagram.png)

**Luồng xử lý dữ liệu chính (Event-Driven Pipeline):**
1. **Simulated Camera Upload:** Ảnh chụp công nhân định kỳ (`.jpg`, `.jpeg`, `.png`) được tải lên S3 theo cấu trúc `images/<zone>/<filename>`.
2. **S3 Event Trigger:** Khi đối tượng mới xuất hiện trong prefix `images/`, S3 tự động kích hoạt Lambda `PPEImageProcessor`.
3. **PPE Detection:** Lambda trích xuất tên khu vực (`area`) từ S3 key và gọi `rekognition.detect_protective_equipment()` với `RequiredEquipmentTypes = ["FACE_COVER", "HAND_COVER", "HEAD_COVER"]` và `MinConfidence = 80`.
4. **Result Classification:** Phân loại rõ 4 trạng thái (không coi trạng thái chưa xác định là an toàn):
   - `SAFE`: Tất cả người được phát hiện đều mặc đủ PPE yêu cầu.
   - `VIOLATION`: Có ít nhất 1 người thiếu PPE yêu cầu (`PersonsWithoutRequiredEquipment > 0`).
   - `REVIEW_REQUIRED`: Không có vi phạm rõ ràng nhưng có người ở trạng thái `PersonsIndeterminate`.
   - `NO_PERSON_DETECTED`: Không phát hiện người trong ảnh.
5. **Persistence:** Ghi toàn bộ kết quả vào bảng DynamoDB `PPEViolations`.
6. **Alerting:** Chỉ khi `status == "VIOLATION"`, Lambda publish thông điệp JSON tới SNS Topic `PPE-Safety-Alerts` để gửi email cảnh báo tức thời.
7. **Monitoring & Analytics (Tuần 3):** Theo dõi log qua CloudWatch và mở REST API (API Gateway) trả về thống kê theo khu vực cho Dashboard.

---

## 4. Thiết kế dữ liệu & Quy ước lưu trữ

### 4.1. Cấu trúc Amazon S3 Bucket (`ppe-monitoring-2026`)
```text
s3://ppe-monitoring-2026/
├── images/
│   ├── zone-a/      # Ảnh từ khu vực A (ví dụ: cn1.jpeg)
│   ├── zone-b/      # Ảnh từ khu vực B
│   └── zone-c/      # Ảnh từ khu vực C
└── processed/       # Dành cho ảnh/metadata đã xử lý (mở rộng Phase 1/2)
```
Quy ước này giúp Lambda tách trực tiếp trường `area` từ `key.split("/")[1]` (ví dụ `images/zone-a/cn1.jpeg` → `area = "zone-a"`), đồng thời giới hạn S3 Trigger chỉ chạy với prefix `images/` để tránh vòng lặp đệ quy.

### 4.2. Thiết kế bảng Amazon DynamoDB (`PPEViolations`)
- **Partition Key (PK):** `area` (`String`) — tên khu vực giám sát (`zone-a`, `zone-b`, `zone-c`).
- **Sort Key (SK):** `event_key` (`String`) — định dạng `<ISO8601_UTC_timestamp>#<uuid4>`.
- **Lý do chọn khóa phức hợp `(area, event_key)` thay vì chỉ `violation_id`:**
  - Cho phép truy vấn hiệu quả (`Query` thay vì `Scan`) tất cả sự kiện vi phạm theo từng khu vực và sắp xếp tự nhiên theo thời gian tăng/giảm dần để phục vụ Dashboard thống kê theo khu vực.
  - Hậu tố `#<uuid4>` đảm bảo khóa sắp xếp là duy nhất kể cả khi có nhiều ảnh đến cùng thời điểm.
- **Billing Mode:** `On-Demand` — tối ưu chi phí cho workload thử nghiệm trên AWS Learner Lab.

---

## 5. Triển khai hạ tầng nền tảng & Tuân thủ AWS Learner Lab

### 5.1. Các tài nguyên nền tảng đã khởi tạo thực tế

| Tài nguyên | Tên / Định danh | Region | Trạng thái |
| --- | --- | --- | --- |
| **S3 Bucket** | `ppe-monitoring-2026` | `us-east-1` | Đã tạo (`images/zone-a,b,c`, `processed/`) + upload mẫu `cn1.jpeg` (36.1 KB) |
| **DynamoDB Table** | `PPEViolations` (`PK: area`, `SK: event_key`) | `us-east-1` | `Active` (On-Demand, Standard) |
| **SNS Topic** | `PPE-Safety-Alerts` (`arn:aws:sns:us-east-1:682133672917:PPE-Safety-Alerts`) | `us-east-1` | `Active` (Standard, Display name: `PPE Alert`) |
| **SNS Subscription** | Email `khoiphanthien618@gmail.com` (`...:b466ae07-d85b-4bc8-bfae-8915c029fe28`) | `us-east-1` | `Confirmed` (đã xác nhận qua email) |
| **IAM Role** | `LabRole` | Global / `us-east-1` | Tái sử dụng sẵn của Learner Lab |

### 5.2. Quy ước Tagging và Tuân thủ ràng buộc Learner Lab
- **Tag chuẩn áp dụng cho tài nguyên dự án:**
  - `Project`: `PPE-Monitoring`
  - `Owner`: `24110324-24110260`
  - `Course`: `CloudComputing-HK1-2627`
- **Kiểm tra tuân thủ ràng buộc:**
  - Chỉ sử dụng region `us-east-1` (trong danh sách cho phép `us-east-1`/`us-west-2`).
  - Không tạo mới IAM User/Role, dùng `LabRole`.
  - Kiến trúc Serverless hoàn toàn: 0 EC2 instance, 0 EBS volume → không vượt giới hạn 9 EC2 / 32 vCPU / 100 GB EBS và không tốn chi phí tài nguyên chạy ngầm.
  - *Ghi chú thời gian bằng chứng:* Do nhóm điều chỉnh lại thiết kế khóa chính bảng DynamoDB (từ `violation_id` sang `area` + `event_key`) và đồng bộ tài nguyên trên phiên AWS Learner Lab mới trước khi chạy kiểm thử Tuần 2, bộ ảnh chụp màn hình xác minh hạ tầng nền tảng được ghi nhận đồng bộ vào ngày 18/12/2026 với đầy đủ Account ID (`6821-3367-2917`), Region (`us-east-1`) và dấu thời gian hệ thống.

---

## 6. Danh mục bằng chứng Tuần 1 (`evidence/`)

| STT | Tên tệp bằng chứng | Nội dung minh chứng |
| --- | --- | --- |
| 1 | `evidence/W1-01-S3-Bucket-List.png` | Danh sách S3 Buckets xác nhận bucket `ppe-monitoring-2026` tại `us-east-1`, Account `6821-3367-2917` |
| 2 | `evidence/W1-02-S3-Bucket-Structure.png` | Cấu trúc thư mục gốc `images/` và `processed/` trong `ppe-monitoring-2026` |
| 3 | `evidence/W1-03-S3-Images-Zones.png` | Phân chia 3 khu vực giám sát `zone-a/`, `zone-b/`, `zone-c/` trong `images/` |
| 4 | `evidence/W1-04-S3-Upload-Sample-Image.png` | Upload thành công ảnh công nhân mẫu `cn1.jpeg` (36.1 KB) lên `s3://ppe-monitoring-2026/images/zone-a/` |
| 5 | `evidence/W1-05-S3-ZoneA-Object.png` | Xác nhận tệp `cn1.jpeg` tồn tại trong `images/zone-a/` |
| 6 | `evidence/W1-06-DynamoDB-Table-PPEViolations.png` | Tạo thành công bảng DynamoDB `PPEViolations` (`Active`, PK `area (S)`, SK `event_key (S)`, On-demand) |
| 7 | `evidence/W1-07-SNS-Topic-Created.png` | Tạo thành công SNS Topic `PPE-Safety-Alerts` (`arn:aws:sns:us-east-1:682133672917:PPE-Safety-Alerts`) |
| 8 | `evidence/W1-08-SNS-Topics-List.png` | Danh sách SNS Topics hiển thị `PPE-Safety-Alerts` (Standard) |
| 9 | `evidence/W1-09-SNS-Subscription-Created.png` | Tạo Email Subscription cho `khoiphanthien618@gmail.com` vào topic `PPE-Safety-Alerts` |
| 10 | `evidence/W1-10-SNS-Confirmation-Email.png` | Email xác nhận đăng ký từ AWS Notifications gửi tới hộp thư Gmail |
| 11 | `evidence/W1-11-SNS-Subscription-Confirmed.png` | Xác nhận thành công (`Subscription confirmed!`) cho Subscription ARN của dự án |

---

## 7. Nhật ký công việc Tuần 1 (Worklog)

*Yêu cầu tối thiểu: ≥ 8 giờ / sinh viên / tuần.*

| Thành viên (MSSV) | Vai trò | Công việc thực hiện trong Tuần 1 | Số giờ |
| --- | --- | --- | --- |
| **24110324** (Trưởng nhóm) | Kiến trúc hệ thống, Thiết kế dữ liệu & Tài liệu | Phân tích yêu cầu đề tài và ràng buộc AWS Learner Lab; nghiên cứu API `Rekognition DetectProtectiveEquipment`; thiết kế kiến trúc Serverless & vẽ sơ đồ hệ thống; thiết kế schema DynamoDB `(area, event_key)` và quy ước đặt tên/tagging; tổng hợp báo cáo Tuần 1 | **9.5 giờ** |
| **24110260** (Thành viên) | Hạ tầng AWS Learner Lab & Triển khai nền tảng | Nghiên cứu cấu hình S3, DynamoDB, SNS và quyền `LabRole`; tạo S3 Bucket `ppe-monitoring-2026` cùng cấu trúc `images/zone-a,b,c`, `processed/`; sưu tầm & upload ảnh công nhân mẫu (`cn1.jpeg`); tạo bảng DynamoDB `PPEViolations`; tạo SNS Topic `PPE-Safety-Alerts`, cấu hình & xác nhận Email Subscription; thu thập ảnh bằng chứng | **9.5 giờ** |
| **Tổng cộng** | | | **19.0 giờ** |

---

## 8. Khai báo sử dụng LLM / AI hỗ trợ

- **Có sử dụng LLM/AI trong Tuần 1:** **Có** (ChatGPT).
- **Phạm vi sử dụng cụ thể:**
  - Tham khảo tư vấn thiết kế kiến trúc event-driven Serverless phù hợp giới hạn AWS Learner Lab (`LabRole`, `us-east-1`).
  - Tham khảo phương án tối ưu hóa khóa chính bảng DynamoDB (`area` + `event_key`) thay cho khóa đơn `violation_id` để phục vụ truy vấn theo khu vực.
  - Tham khảo cấu trúc chuẩn hóa báo cáo và danh mục kiểm tra tài nguyên.
- **Phần nhóm tự thực hiện & kiểm chứng:**
  - Nhóm tự triển khai thực tế toàn bộ tài nguyên (S3, DynamoDB, SNS, Email Subscription) trên AWS Learner Lab Account `6821-3367-2917`, tự chuẩn bị dữ liệu ảnh công nhân, kiểm chứng cấu hình và nắm vững toàn bộ kiến trúc để giải trình khi vấn đáp.

---

## 9. Kế hoạch Tuần 2

1. Tạo AWS Lambda function `PPEImageProcessor` sử dụng `LabRole`, Python 3.12, Memory 256 MB, Timeout 30s.
2. Cấu hình các biến môi trường (`TABLE_NAME`, `SNS_TOPIC_ARN`, `MIN_CONFIDENCE`) và triển khai mã nguồn Python kết nối `S3 → Rekognition → DynamoDB → SNS`.
3. Kiểm thử đơn vị qua Lambda Test Event (`TestPPEUpload`) trên ảnh `cn1.jpeg`.
4. Cấu hình S3 Event Trigger (`All object create events`, prefix `images/`) và kiểm thử End-to-End tự động bằng ảnh mới (`cn4.jpg`).
