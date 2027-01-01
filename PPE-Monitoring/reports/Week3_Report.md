# BÁO CÁO TIẾN ĐỘ TUẦN 3 (WEEK 3 REPORT)

**Đề tài:** Workplace Safety Monitoring: Detecting Personal Protective Equipment (PPE) (Group: AI/ML)  
**Môn học:** Cloud Computing đợt 2 – HK1 2026–2027 (Trường Đại học Sư phạm Kỹ thuật TP.HCM – HCMUTE)  
**Giảng viên hướng dẫn (GVHD):** ThS. Huỳnh Xuân Phụng  
**Thời gian Tuần 3:** 19/12/2026 – 25/12/2026  

---

## 1. Thông tin nhóm và hạ tầng AWS Learner Lab (Cập nhật Tuần 3)

| Hạng mục | Thông tin chi tiết |
| --- | --- |
| **Trưởng nhóm** | `24110324` (`24110324@student.hcmute.edu.vn`) |
| **Thành viên** | `24110260` (`24110260@student.hcmute.edu.vn`) |
| **AWS Account ID** | `6821-3367-2917` (`voclabs/user5793899=24110260@student.hcmute.edu.vn`) |
| **Region** | `us-east-1` (US East – N. Virginia) |
| **IAM Role** | `LabRole` (không tạo IAM User/Role mới) |
| **Lambda 1 (Core Pipeline)** | `PPEImageProcessor` (`Python 3.12`, 256 MB, 30s) |
| **Lambda 2 (Stats API — Mới)** | `PPEStatsAPI` (`arn:aws:lambda:us-east-1:682133672917:function:PPEStatsAPI`, 128 MB, 15s) |
| **API Gateway (Mới)** | REST API `PPEMonitoringAPI` (`es50datc95`), Stage `prod` — Invoke URL: `https://es50datc95.execute-api.us-east-1.amazonaws.com/prod/stats` |
| **CloudWatch (Mới)** | Log retention `7 days` (`/aws/lambda/PPEImageProcessor`, `/aws/lambda/PPEStatsAPI`), Alarm `PPEImageProcessor-Errors`, Dashboard `PPEMonitoring-Operations` |
| **IaC & Dashboard (Mới)** | `infrastructure/template.yaml` (CloudFormation), `dashboard/index.html` |
| **GitHub Repository (Công khai)** | https://github.com/KhoiPhanT/aws_course |

---

## 2. Tiếp thu nhận xét GVHD từ Tuần 1 & Tuần 2

Cả hai báo cáo Tuần 1 và Tuần 2 đều đã được GVHD xét duyệt (**Đã duyệt**). Trong Tuần 3, nhóm bám sát 4 góp ý cụ thể của Thầy:

| Góp ý từ GVHD (Tuần 1 & 2) | Trạng thái thực hiện Tuần 3 |
| --- | --- |
| **1. Tích hợp CloudWatch Logs/Metric cho Lambda** | **Hoàn thành:** Cấu hình Log retention `7 days`, tạo CloudWatch Alarm `PPEImageProcessor-Errors` (`Errors >= 1 / 5 phút`, kết nối SNS), dựng CloudWatch Dashboard `PPEMonitoring-Operations` (`Invocations`, `Errors`). |
| **2. Tích hợp API Gateway với Dashboard hiển thị vi phạm** | **Hoàn thành:** Tạo Lambda `PPEStatsAPI`, dựng REST API `PPEMonitoringAPI` (`GET /stats` Lambda Proxy Integration), deploy stage `prod` (`200 OK`, latency `271 ms`), xây dựng giao diện `dashboard/index.html` kết nối endpoint `prod`. |
| **3. Mở rộng kiểm thử đa khu vực & trạng thái biên** | **Hoàn thành phần API (`zone-a`, `zone-c` rỗng, `zone-x` lỗi 400);** bộ kiểm thử ảnh mở rộng (`SAFE`, `NO_PERSON_DETECTED`, `REVIEW_REQUIRED`, `zone-b`) và đo Accuracy/Latency được thực hiện tập trung ở Tuần 4 theo lộ trình. |
| **4. Đưa source code & IaC lên Git công khai + giữ khai báo AI rõ ràng** | **Hoàn thành:** Đã đưa toàn bộ mã nguồn (`PPEImageProcessor`, `PPEStatsAPI`), CloudFormation IaC (`infrastructure/template.yaml`), `dashboard/index.html`, sơ đồ kiến trúc và báo cáo Tuần 1–3 lên GitHub công khai tại https://github.com/KhoiPhanT/aws_course; duy trì khai báo AI minh bạch. |

---

## 3. Triển khai Lambda truy vấn thống kê (`PPEStatsAPI`)

### 3.1. Kiến trúc tách biệt trách nhiệm (Separation of Concerns)
Nhóm tạo mới Lambda `PPEStatsAPI` độc lập với `PPEImageProcessor` nhằm tách biệt luồng ghi/xử lý ảnh thời gian thực khỏi luồng đọc/tổng hợp thống kê, tránh ảnh hưởng đến pipeline cốt lõi đã hoạt động ổn định từ Tuần 2.

### 3.2. Cấu hình thực tế trên AWS Console
- **ARN:** `arn:aws:lambda:us-east-1:682133672917:function:PPEStatsAPI`
- **Execution role:** `LabRole`
- **Memory:** `128 MB` | **Ephemeral storage:** `512 MB` | **Timeout:** `15 seconds`
- **Environment Variable:** `TABLE_NAME = PPEViolations`

### 3.3. Phân tích mã nguồn (`src/PPEStatsAPI/lambda_function.py`)
- **Truy vấn bằng `table.query()` theo Partition Key `area`** (`Key("area").eq(area)`) thay vì `table.scan()` để tối ưu hiệu năng và chi phí đọc DynamoDB, có xử lý phân trang đầy đủ qua `LastEvaluatedKey`.
- **Kiểm tra hợp lệ đầu vào (Input Validation):** Chỉ chấp nhận `VALID_AREAS = ["zone-a", "zone-b", "zone-c"]`; mọi giá trị khác trả về HTTP `400 Bad Request` (`{"error": "Invalid area"}`).
- **Tổng hợp chỉ số nghiệp vụ:** `total_images`, `safe`, `violation`, `review_required`, `no_person_detected`, `total_persons`, `persons_without_equipment`, và `violation_rate` (`%`).

### 3.4. Kết quả kiểm thử đơn vị Lambda `PPEStatsAPI`

| Test Event | Input (`queryStringParameters`) | HTTP Status | Duration | Memory Used | Kết quả JSON thực tế |
| --- | --- | --- | --- | --- | --- |
| `TestStatsZoneA` | `{"area": "zone-a"}` | **200 OK** | `30.17 ms` | `95 MB` | `total_images: 2`, `violation: 2`, `safe: 0`, `total_persons: 8`, `persons_without_equipment: 6`, `violation_rate: 100.0` |
| `TestStatsZoneX` | `{"area": "zone-x"}` | **400 Bad Request** | `5.26 ms` | `95 MB` | `{"error": "Invalid area"}` |
| `TestStatsZoneC` | `{"area": "zone-c"}` | **200 OK** | `72.97 ms` | `95 MB` | `total_images: 0`, tất cả chỉ số = `0`, `violation_rate: 0` (xử lý an toàn không chia cho 0) |

---

## 4. Tích hợp Amazon API Gateway (`PPEMonitoringAPI`) & Dashboard

### 4.1. Cấu hình REST API
- **API Name:** `PPEMonitoringAPI` (API ID: `es50datc95`, Endpoint type: `Regional`, IPv4)
- **Resource & Method:** `GET /stats` tích hợp **Lambda Proxy Integration** tới `arn:aws:lambda:us-east-1:682133672917:function:PPEStatsAPI`.
- **Kiểm thử trên API Gateway Console (`/stats?area=zone-a`):**
  - **Status:** `200` | **Latency:** `271 ms`
  - **Response body:**
    ```json
    {"area": "zone-a", "total_images": 2, "safe": 0, "violation": 2, "review_required": 0, "no_person_detected": 0, "total_persons": 8, "persons_without_equipment": 6, "violation_rate": 100.0}
    ```
- **Deploy Stage `prod`:**
  - Active deployment `38r411` lúc `22/12/2026 15:11 (UTC+07:00)`.
  - **Invoke URL:** `https://es50datc95.execute-api.us-east-1.amazonaws.com/prod`
  - **Stats Endpoint:** `https://es50datc95.execute-api.us-east-1.amazonaws.com/prod/stats?area=zone-a`

### 4.2. Giao diện Dashboard thống kê (`dashboard/index.html`)
Nhóm xây dựng giao diện HTML/CSS/JS gọn nhẹ (`dashboard/index.html`) cho phép chọn khu vực (`Zone A`, `Zone B`, `Zone C`), gọi trực tiếp API Gateway `GET /stats?area=<zone>` và hiển thị trực quan: số ảnh đã xử lý, tỷ lệ vi phạm, tổng lượt người, số người thiếu PPE và phân bổ 4 trạng thái an toàn (không nhúng AWS Access Key/Secret Key vào mã phía trình duyệt).

---

## 5. Giám sát bằng Amazon CloudWatch (Logs, Alarms & Dashboard)

1. **CloudWatch Logs Retention:**
   - Kiểm tra 2 log groups `/aws/lambda/PPEImageProcessor` và `/aws/lambda/PPEStatsAPI`.
   - Cấu hình chính sách hết hạn log **1 week (7 days)** nhằm kiểm soát chi phí lưu trữ trong AWS Learner Lab.
2. **CloudWatch Alarm (`PPEImageProcessor-Errors`):**
   - **Metric:** `AWS/Lambda → PPEImageProcessor → Errors` (`Statistic: Sum`, `Period: 5 minutes`).
   - **Condition:** `Errors >= 1` cho `1 out of 1` datapoints; **Missing data treatment:** `Treat missing data as good (not breaching threshold)`.
   - **Actions:** `Actions enabled` (gửi cảnh báo vận hành qua SNS Topic `PPE-Safety-Alerts` khi Lambda phát sinh lỗi thực thi, tách biệt với cảnh báo nghiệp vụ thiếu PPE).
   - **Trạng thái tạo:** Thành công lúc `2026-12-22 08:21:43 UTC`.
3. **CloudWatch Operational Dashboard (`PPEMonitoring-Operations`):**
   - Tạo Custom Dashboard theo dõi sức khỏe kỹ thuật của hệ thống với các widget `Invocations` (biểu đồ đường) và `Errors` (bảng thống kê Min/Max/Sum = `0`).

---

## 6. Kiểm tra Bảo mật (Security) & Infrastructure as Code (IaC)

### 6.1. Rà soát bảo mật theo yêu cầu AWS Learner Lab
| Thành phần | Cấu hình đã xác minh | Trạng thái |
| --- | --- | --- |
| **Amazon S3 (`ppe-monitoring-2026`)** | `Block all public access: On`, không có public bucket policy (`W3-24-S3-Block-Public-Access-On.jpg`) | Đạt |
| **IAM Permissions** | Tái sử dụng `LabRole` cho cả `PPEImageProcessor` và `PPEStatsAPI`; không tạo IAM User/Role mới | Đạt |
| **Lambda Security** | Không hardcode AWS credentials/ARN nhạy cảm trong code; đọc qua Environment Variables; kiểm tra hợp lệ `VALID_AREAS` | Đạt |
| **CloudWatch Logs** | Giới hạn lưu trữ `7 days` tránh phình dung lượng log | Đạt |
| **API Gateway Protection** | Đã xác định lộ trình bật CORS + API Key / IAM Authorization đồng bộ khi demo Dashboard ở Tuần 4 | Đang hoàn thiện |

### 6.2. Infrastructure as Code (`infrastructure/template.yaml`)
Nhóm xây dựng template **AWS CloudFormation** (`infrastructure/template.yaml`) mô tả đầy đủ kiến trúc Phase 1 để đáp ứng yêu cầu tái sử dụng IaC cho Phase 2–3:
- Khai báo chuẩn các tài nguyên: `AWS::S3::Bucket` (kèm `PublicAccessBlockConfiguration` và `AES256`), `AWS::DynamoDB::Table` (`PAY_PER_REQUEST`, `SSEEnabled`), `AWS::SNS::Topic` + `Subscription`, hai `AWS::Lambda::Function`, `AWS::ApiGateway::RestApi` (`/stats`, `GET`, `Deployment`, `Stage prod`), `AWS::Lambda::Permission`, hai `AWS::Logs::LogGroup` (`RetentionInDays: 7`) và `AWS::CloudWatch::Alarm`.
- **Tuân thủ Learner Lab:** Không khai báo `AWS::IAM::Role`; nhận `LabRoleArn` thông qua `Parameters` và gắn đầy đủ thẻ `Project=PPE-Monitoring`, `Owner=24110324-24110260`.

---

## 7. Danh mục 24 ảnh bằng chứng Tuần 3 (`evidence/`)

| Nhóm hạng mục | Tệp bằng chứng | Nội dung minh chứng |
| --- | --- | --- |
| **Lambda `PPEStatsAPI`** | `W3-01` → `W3-08` (8 ảnh) | Danh sách Functions, General Config (`128 MB`, `15s`), Env `TABLE_NAME=PPEViolations`, Deploy code Python, Test `zone-a` (`200 OK`), `zone-x` (`400 Invalid area`), `zone-c` (`200 OK` rỗng) |
| **API Gateway `PPEMonitoringAPI`** | `W3-09` → `W3-15` (7 ảnh) | Tạo REST API (`es50datc95`), Resource `/stats`, `GET` Lambda Proxy Integration, Test `/stats?area=zone-a` (`200 OK`, `271 ms`), Deploy stage `prod` & Invoke URL |
| **CloudWatch Monitoring** | `W3-16` → `W3-23` (8 ảnh) | Log retention `7 days`, tạo Alarm `PPEImageProcessor-Errors` (`Errors >= 1 / 5m`), tạo và hiển thị Dashboard `PPEMonitoring-Operations` (`Invocations`, `Errors=0`) |
| **Security Audit** | `W3-24` (1 ảnh) | S3 `ppe-monitoring-2026` Permissions xác nhận `Block all public access: On` |

---

## 8. Nhật ký công việc Tuần 3 (Worklog)

*Yêu cầu tối thiểu: ≥ 8 giờ / sinh viên / tuần.*

| Thành viên (MSSV) | Vai trò | Công việc thực hiện trong Tuần 3 | Số giờ |
| --- | --- | --- | --- |
| **24110324** (Trưởng nhóm) | Phát triển Stats API, Dashboard, IaC & Báo cáo | Viết mã nguồn `PPEStatsAPI` (`table.query`, phân trang `LastEvaluatedKey`, validate `VALID_AREAS`), xây dựng giao diện `dashboard/index.html`, soạn CloudFormation IaC `infrastructure/template.yaml` (tham số hóa `LabRoleArn`), tổng hợp báo cáo Tuần 3 theo góp ý GVHD | **10.0 giờ** |
| **24110260** (Thành viên) | Triển khai API Gateway, CloudWatch & Bảo mật AWS | Tạo & deploy Lambda `PPEStatsAPI` (`LabRole`), chạy 3 test case (`zone-a`, `zone-x`, `zone-c`), tạo & deploy API Gateway `PPEMonitoringAPI` (`/stats`, stage `prod`), cấu hình CloudWatch Retention 7 ngày, Alarm `PPEImageProcessor-Errors`, Dashboard `PPEMonitoring-Operations`, kiểm tra S3 Block Public Access và chụp đủ 24 ảnh minh chứng | **10.0 giờ** |
| **Tổng cộng** | | | **20.0 giờ** |

---

## 9. Khai báo sử dụng LLM / AI hỗ trợ

- **Có sử dụng LLM/AI trong Tuần 3:** **Có** (ChatGPT).
- **Phạm vi sử dụng:** Tham khảo hướng dẫn tách Lambda `PPEStatsAPI`, khung code truy vấn DynamoDB bằng `table.query()` có `LastEvaluatedKey`, cấu trúc cấu hình API Gateway REST API + CloudWatch Alarm/Dashboard và khung template CloudFormation IaC tuân thủ `LabRole`.
- **Phần nhóm tự thực hiện & kiểm chứng:** Trực tiếp triển khai, kiểm thử thực tế 3 kịch bản API (`zone-a`, `zone-x`, `zone-c`), deploy stage `prod` (`es50datc95`), cấu hình CloudWatch Retention/Alarm/Dashboard và kiểm tra S3 Security trên AWS Learner Lab (`6821-3367-2917`, `us-east-1`), hoàn thiện `dashboard/index.html` và `template.yaml`, nắm rõ mọi cấu hình để giải trình khi vấn đáp.

---

## 10. Kế hoạch Tuần 4 (Hoàn thiện cuối kỳ)

1. Tiếp tục cập nhật các commit kiểm thử Tuần 4 lên GitHub Repository công khai (https://github.com/KhoiPhanT/aws_course).
2. Kiểm thử tổng thể mở rộng 20–30 ảnh cho đủ 4 trạng thái (`SAFE`, `VIOLATION`, `REVIEW_REQUIRED`, `NO_PERSON_DETECTED`) và các khu vực `zone-a`, `zone-b`, `zone-c`; đo Accuracy, độ trễ (CloudWatch Duration & API Latency) và báo cáo chi phí thực tế AWS Learner Lab.
3. Quay video demo ≤ 10 phút, viết báo cáo tổng kết cuối kỳ và thực hiện dọn dẹp tài nguyên sau khi hoàn tất bảo vệ.
