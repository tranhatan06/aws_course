# BÁO CÁO TIẾN ĐỘ TUẦN 4 & BÀN GIAO PHASE 1 (WEEK 4 REPORT)

**Đề tài:** Workplace Safety Monitoring: Detecting Personal Protective Equipment (PPE) (Group: AI/ML)  
**Môn học:** Cloud Computing đợt 2 – HK1 2026–2027 (Trường Đại học Sư phạm Kỹ thuật TP.HCM – HCMUTE)  
**Giảng viên hướng dẫn (GVHD):** ThS. Huỳnh Xuân Phụng  
**Thời gian Tuần 4:** 26/12/2026 – 01/01/2027  

---

## 1. Thông tin nhóm, môi trường AWS & Mã nguồn bàn giao

| Hạng mục | Thông tin chi tiết |
| --- | --- |
| **Trưởng nhóm** | Trần Nhật Tân — `24110324` (`24110324@student.hcmute.edu.vn`) |
| **Thành viên** | Phan Thiện Khởi — `24110260` (`24110260@student.hcmute.edu.vn`) |
| **AWS Account ID** | `6821-3367-2917` (`voclabs/user5793899=24110260@student.hcmute.edu.vn`) |
| **Region** | `us-east-1` (US East – N. Virginia) |
| **IAM Role** | `LabRole` (không tạo mới IAM User/Role) |
| **GitHub Repository (Công khai)** | https://github.com/KhoiPhanT/aws_course (Commit `0e90e4e` trên `main`) |
| **API Endpoint (Stage `prod`)** | `https://es50datc95.execute-api.us-east-1.amazonaws.com/prod/stats` |
| **CloudFormation IaC** | `PPE-Monitoring/infrastructure/template.yaml` (647 dòng — đã kiểm thử deploy & cleanup thành công) |
| **Chi phí thực tế cuối đợt** | AWS Learner Lab: **\$0.80 / \$50.00** (đầu phiên 30/12); AWS Console Home: **\$0.82** tháng hiện tại / dự báo cuối tháng **\$0.89** |

---

## 2. Đánh giá phạm vi Phase 1 & Đối chiếu yêu cầu đề tài

Toàn bộ yêu cầu của **Phase 1 (đồ án môn học 4 tuần)** đã được hoàn thiện và kiểm chứng thực tế trên AWS Learner Lab:
- **Đủ 6 dịch vụ AWS bắt buộc:** Amazon S3 (`ppe-monitoring-2026`), AWS Lambda (`PPEImageProcessor`, `PPEStatsAPI`), Amazon Rekognition (`DetectProtectiveEquipment` — `HEAD_COVER`, `FACE_COVER`, `HAND_COVER`, `MinConfidence = 80`), Amazon DynamoDB (`PPEViolations`, `PK: area`, `SK: event_key`, `PAY_PER_REQUEST`), Amazon SNS (`PPE-Safety-Alerts`), Amazon API Gateway (`PPEMonitoringAPI`, stage `prod`), cùng Amazon CloudWatch (Log Retention 7 ngày, Alarm `PPEImageProcessor-Errors`, Dashboard `PPEMonitoring-Operations`) và AWS CloudFormation IaC (`template.yaml`).
- **Định nghĩa nhất quán chỉ số thống kê:** Tỷ lệ vi phạm (`violation_rate`) trong API là **tỷ lệ phần trăm số ảnh được phân loại `VIOLATION` trên tổng số ảnh đã xử lý của khu vực** (bao gồm cả `SAFE`, `VIOLATION`, `REVIEW_REQUIRED` và `NO_PERSON_DETECTED`).
- **Ranh giới mở rộng (không nằm trong phạm vi code 4 tuần Phase 1):** Phase 2 (phát hiện vùng nguy hiểm và người bị ngã), Phase 3 (xử lý video tại biên — Edge Video Processing) và hướng nghiên cứu độ chính xác dưới điều kiện ánh sáng yếu được trình bày ở mục định hướng phát triển và thiết kế tái sử dụng IaC/mã nguồn Phase 1.

---

## 3. Kiểm thử tổng thể hệ thống Live trên AWS Learner Lab

### 3.1. Xác minh cấu hình Live trên CloudShell (`us-east-1`, Account `6821-3367-2917`)
- Trong quá trình kiểm tra, terminal nhúng Vocareum trả `AccessDenied` do chạy dưới role máy chủ lab; nhóm chuyển sang **AWS Management Console → AWS CloudShell**, xác nhận đúng Account `682133672917`, Region `us-east-1` và cả 2 Lambda đều dùng `LabRole` (`PPEImageProcessor` chạy `Python 3.12`, `PPEStatsAPI` live chạy `Python 3.15` — bản IaC chuẩn hóa `python3.12`).
- Xác nhận trực tiếp trên tài nguyên live:
  - S3 `ppe-monitoring-2026`: bật đủ 4 cờ **Block Public Access**, trigger `s3:ObjectCreated:*` ở prefix `images/` trỏ đúng vào `PPEImageProcessor`.
  - DynamoDB `PPEViolations`: trạng thái `ACTIVE`, `PAY_PER_REQUEST`.
  - CloudWatch: cả 2 log groups giữ log **7 ngày**; Alarm `PPEImageProcessor-Errors` ở trạng thái **`OK`**; Dashboard `PPEMonitoring-Operations` đang hoạt động.
  - SNS Topic `PPE-Safety-Alerts`: subscription email đã xác nhận (minh chứng nhận email vi phạm đã được chứng minh thực tế ở Tuần 2).

### 3.2. Đo độ trễ & Kiểm thử API Gateway Stage `prod` (30/12/2026, 17:58 UTC)
Đo bằng `curl` trực tiếp trong CloudShell (thời gian gồm kết nối TLS + API Gateway + Lambda + DynamoDB Query):

| Khu vực (`area`) | HTTP | Kết quả trước khi upload Tuần 4 | Thời gian phản hồi | Ghi chú |
| --- | --- | --- | --- | --- |
| `zone-a` | **200** | `2 ảnh, 2 vi phạm, 8 người, 6 người thiếu PPE, violation_rate: 100.0%` | `1.249 s` | Gồm cold start Lambda lần gọi đầu |
| `zone-b` | **200** | `0 ảnh, violation_rate: 0` | `0.069 s` | Warm invocation |
| `zone-c` | **200** | `0 ảnh, violation_rate: 0` | `0.067 s` | Warm invocation |
| `zone-x` | **400** | `{"error": "Invalid area"}` | `0.072 s` | Validate danh sách `VALID_AREAS` |

### 3.3. Kiểm thử nhánh `NO_PERSON_DETECTED` & Dọn dẹp trên `zone-b` (30/12/2026 — `W4-01`)
1. Tạo ảnh PNG trắng `256 × 256` bằng Python và tải lên `s3://ppe-monitoring-2026/images/zone-b/w4-no-person-1798653526.png`.
2. S3 tự động kích hoạt `PPEImageProcessor`; Rekognition model `1.0` trả về `0 người` → phân loại **`NO_PERSON_DETECTED`** (không phát cảnh báo SNS).
3. DynamoDB ghi bản ghi `event_key: 2026-12-30T17:58:48.715203+00:00#0165b5cf-644a-4ad7-acfc-fff18df67108` (`status: NO_PERSON_DETECTED`, `person_count: 0`). *(Ghi chú thao tác CLI: lần truy vấn JMESPath đầu dùng nhầm alias biểu thức DynamoDB, sau đó sửa đúng `status.S` và xác nhận bản ghi.)*
4. API `GET /prod/stats?area=zone-b` trả về `total_images: 1, no_person_detected: 1, violation: 0`.
5. **Dọn dẹp dữ liệu thử:** Xóa đúng object S3 và item DynamoDB thử nghiệm → API `zone-b` quay về `0 ảnh` (`HTTP 200`), log CloudWatch vẫn lưu đầy đủ vết kiểm thử (`evidence/W4-01-Live-Pipeline.jpg`).

### 3.4. Kiểm thử nhánh `SAFE` với ảnh công nhân đủ PPE `cn5.png` trên `zone-b` (31/12/2026 — `W4-03`, `W4-04`)
1. Upload ảnh công nhân mặc đầy đủ mũ bảo hộ vàng, khẩu trang N95 và găng tay bảo hộ (`cn5.png`, `2.3 MB` / `2,422,106 bytes`) lên `s3://ppe-monitoring-2026/images/zone-b/cn5.png` lúc `2026-12-31T06:10:08+00:00` (`evidence/W4-03-S3-Upload-Prepared.jpg`).
2. CloudWatch log của `PPEImageProcessor` (RequestId `f52553e0-9ef4-4588-bdd0-fc0da3ca5809`) ghi nhận bắt đầu xử lý lúc `06:10:09.082Z`.
3. DynamoDB lưu bản ghi lúc `06:10:10 UTC` (~2 giây End-to-End từ S3 upload đến DynamoDB): **`status: SAFE`**, `person_count: 1`, `persons_with_equipment: 1`, `persons_without_equipment: 0`, `persons_indeterminate: 0`, model `1.0` — **không gửi email cảnh báo giả**.
4. API Gateway `GET /prod/stats?area=zone-b` trả về **HTTP 200**:
   ```json
   {"area": "zone-b", "total_images": 1, "safe": 1, "violation": 0, "review_required": 0, "no_person_detected": 0, "total_persons": 1, "persons_without_equipment": 0, "violation_rate": 0.0}
   ```
   Nhóm giữ lại ảnh `cn5.png` và bản ghi `SAFE` ở `zone-b` cùng 2 bản ghi `VIOLATION` ở `zone-a` để trình diễn đối chiếu đa khu vực khi demo (`evidence/W4-04-CN5-Pipeline.jpg`).

### 3.5. Tổng hợp ma trận kiểm thử toàn hệ thống (Tuần 2 – Tuần 4)

| Mã kiểm thử | Kịch bản / Đầu vào | Kết quả thực tế trên AWS | Trạng thái |
| --- | --- | --- | --- |
| **TC-01** | Manual Test Event (`images/zone-a/cn1.jpeg`, 3 người) | `VIOLATION` (`2` thiếu PPE, `1` indeterminate), lưu DynamoDB, nhận email SNS (Tuần 2) | **PASS** |
| **TC-02** | E2E Auto-Trigger (`images/zone-a/cn4.jpg`, 5 người) | `VIOLATION` (`4` thiếu PPE, `1` indeterminate), lưu DynamoDB, nhận email SNS tức thì (Tuần 2) | **PASS** |
| **TC-03** | E2E Auto-Trigger đủ PPE (`images/zone-b/cn5.png`, 1 người) | `SAFE` (`1` đủ PPE, `0` thiếu), lưu DynamoDB (~2s), không bắn SNS, API `zone-b` `safe: 1` (Tuần 4) | **PASS** |
| **TC-04** | E2E Auto-Trigger ảnh trắng (`images/zone-b/w4-no-person-*.png`) | `NO_PERSON_DETECTED` (`0` người), không bắn SNS, xóa sạch sau test (Tuần 4) | **PASS** |
| **TC-05** | Nhánh `Indeterminate` / `REVIEW_REQUIRED` | Trong `cn1.jpeg` và `cn4.jpg`, Rekognition đã ghi nhận `persons_indeterminate: 1`; do cùng có người thiếu PPE nên quy tắc an toàn ưu tiên phân loại `VIOLATION` (không bỏ sót vi phạm) | **Verified Logic** |
| **TC-06** | API Gateway `GET /prod/stats` (`zone-a`, `zone-b`, `zone-c`) | HTTP `200`, warm latency `67–69 ms`, dữ liệu khớp DynamoDB (Tuần 3 & 4) | **PASS** |
| **TC-07** | API Gateway khu vực không hợp lệ (`area=zone-x`) | HTTP `400`, `{"error": "Invalid area"}` (`72 ms`) (Tuần 3 & 4) | **PASS** |
| **TC-08** | Dashboard qua proxy cục bộ (`serve.py` → `127.0.0.1:8000`) | HTTP `200` (`zone-a`), HTTP `400` (`zone-x`), không lỗi CORS, không hiển thị nhầm vùng cũ khi đổi nhanh (Tuần 4) | **PASS** |
| **TC-09** | CloudFormation IaC Smoke Test (`ppe-week4-check`) | `CREATE_COMPLETE` → copy `cn1.jpeg` → `VIOLATION` + DynamoDB + API 200 + log SNS → xóa sạch `DELETE_COMPLETE` (Tuần 4) | **PASS** |

---

## 4. Hoàn thiện Dashboard & Proxy cục bộ (`dashboard/serve.py`)

So với bản Tuần 3, nhóm đã rà soát và khắc phục 3 vấn đề thực tế:
1. **Loại bỏ fallback snapshot tĩnh:** Thay vì hiển thị dữ liệu mẫu khi gọi API lỗi, `dashboard/index.html` hiển thị rõ trạng thái `Loading` và `Unavailable` để đảm bảo trung thực dữ liệu vận hành.
2. **Chống race condition:** Bổ sung biến đếm `requestId` trong `loadArea()` để hủy kết quả trả về muộn khi người dùng chuyển vùng (`Zone A` / `Zone B` / `Zone C`) liên tục.
3. **Bổ sung localhost proxy (`dashboard/serve.py`):** Chạy cục bộ tại `127.0.0.1:8000`, chỉ chuyển tiếp yêu cầu `/stats` tới đúng URL API Gateway hợp lệ theo regex `https://<id>.execute-api.(us-east-1|us-west-2).amazonaws.com/prod/stats`. Giải pháp này giải quyết triệt để lỗi CORS phía trình duyệt mà không cần mở public S3 bucket hay đưa AWS key xuống frontend.

---

## 5. Nâng cấp, Kiểm thử Triển khai & Dọn dẹp IaC CloudFormation

### 5.1. Các lỗi trong `template.yaml` Tuần 3 đã được phát hiện và sửa ở Tuần 4
- **Mã nguồn Lambda thật:** Nhúng toàn bộ mã nguồn thực tế của cả `PPEImageProcessor` và `PPEStatsAPI` vào 2 block `ZipFile` (thay cho code giữ chỗ ở Tuần 3).
- **Handler cho inline ZipFile:** Sửa `Handler` thành `index.lambda_handler` theo đúng đặc tả AWS CloudFormation đối với Lambda inline code.
- **S3 Event Notification & Tránh vòng phụ thuộc (Circular Dependency):** Bổ sung `NotificationConfiguration` (`s3:ObjectCreated:*`, prefix `images/`) và `AWS::Lambda::Permission` (`S3InvokePermission`) dùng `!Sub "arn:${AWS::Partition}:s3:::${BucketName}"` kèm `SourceAccount: !Ref AWS::AccountId` và `DependsOn: S3InvokePermission`.
- **An toàn tham số & Khả năng tái triển khai:** Bỏ default cứng ARN tài khoản/email (thêm `Condition: HasAlertEmail`), đặt tên động theo `${AWS::StackName}` cho SNS Topic, 2 Lambda, API Gateway và Alarm để deploy song song nhiều stack không đụng tên.

### 5.2. Kết quả Smoke Test & Cleanup Stack độc lập `ppe-week4-check` (`W4-02`)
1. Upload `infrastructure/template.yaml` lên CloudShell → chạy `aws cloudformation validate-template` hợp lệ → deploy stack độc lập `ppe-week4-check` với `LabRoleArn` sẵn có và `AlertEmail=""` → đạt **`CREATE_COMPLETE`**.
2. Copy ảnh `cn1.jpeg` vào bucket thử `ppe-week4-check-682133672917/images/zone-a/cn1.jpeg`:
   - DynamoDB bảng thử ghi bản ghi `VIOLATION` (`3 người, 2 người thiếu PPE`).
   - API Gateway của stack thử trả **HTTP 200**: `total_images: 1, violation: 1, total_persons: 3, persons_without_equipment: 2, violation_rate: 100.0`.
   - CloudWatch log ghi `[WARNING] ... SNS alert sent for area: zone-a`.
3. **Dọn dẹp triệt để:** Xóa object `images/zone-a/cn1.jpeg` trong bucket thử → chạy `aws cloudformation delete-stack --stack-name ppe-week4-check` → chờ `wait stack-delete-complete` → xác nhận **`ppe-week4-check DELETE_COMPLETE`** và xóa tệp `~/template.yaml` khỏi CloudShell (`evidence/W4-01-Live-Pipeline.jpg`, `evidence/W4-02-IaC-Pipeline.jpg`). Stack gốc của nhóm được giữ lại ở trạng thái sạch để phục vụ buổi demo phản biện (04/01) và hội đồng (12/01), sau đó sẽ dọn dẹp hoàn toàn.

---

## 6. Tối ưu chi phí & Báo cáo chi phí cuối đợt

### 6.1. Số liệu chi phí thực tế trên AWS Learner Lab
- **AWS Academy Learner Lab Budget (đầu phiên 30/12/2026):** **US\$0.80 / US\$50.00** (1.6% ngân sách cấp phát).
- **AWS Console Home — Cost and usage (cuối phiên 30/12/2026, sau khi xóa stack `ppe-week4-check`, chụp trong `W4-01` & `W4-02`):**
  - **Current month:** **US\$0.82**
  - **Forecasted month end:** **US\$0.89**

### 6.2. Các biện pháp tối ưu chi phí đã áp dụng
| Dịch vụ | Chiến lược tối ưu trong kiến trúc của nhóm |
| --- | --- |
| **Compute (Lambda)** | 100% Serverless (0 EC2, 0 EBS — không tốn phí chạy ngầm); tối ưu RAM vừa đủ (`256 MB` cho xử lý ảnh, `128 MB` cho Stats API) |
| **Storage (S3)** | Chỉ giữ bộ ảnh demo gọn nhẹ; tự động xóa ảnh test trắng và bucket thử ngay sau khi xác minh |
| **Database (DynamoDB)** | Chế độ `PAY_PER_REQUEST` (On-Demand); dùng `Query` theo Partition Key `area` thay vì `Scan` toàn bảng |
| **Monitoring (CloudWatch)** | Đặt Log Retention **7 ngày** thay vì `Never expire` cho cả 2 Log Groups |
| **Notification (SNS)** | Chỉ `publish` cảnh báo khi `status == "VIOLATION"` (không gửi cho `SAFE` hoặc `NO_PERSON_DETECTED`) |
| **IaC Testing** | Xóa sạch stack thử `ppe-week4-check` (`DELETE_COMPLETE`) ngay sau khi hoàn tất smoke test |

---

## 7. Giới hạn Phase 1 & Định hướng mở rộng (Phase 2, Phase 3 & Research)

### 7.1. Giới hạn kỹ thuật đã nhận diện trung thực của Phase 1
1. **Idempotency khi retry:** S3/Lambda giao sự kiện theo mô hình `at-least-once`; mã nguồn hiện tại sinh `uuid4()` mới cho mỗi lần chạy nên nếu có retry có thể tạo bản ghi hoặc gửi email trùng. Hướng khắc phục: dùng khóa định danh ổn định theo `(image_key, etag)` kèm `ConditionExpression` khi `PutItem` vào DynamoDB.
2. **Mở rộng quy mô truy vấn thống kê:** `PPEStatsAPI` hiện `Query` toàn bộ lịch sử của một `area`; khi dữ liệu lớn cần thêm bộ lọc khoảng thời gian theo Sort Key `event_key` (`BETWEEN`) hoặc bảng tổng hợp định kỳ.
3. **Đồng bộ phiên bản Python & Bảo vệ API:** Lambda `PPEStatsAPI` live đang chạy `Python 3.15` trong khi `template.yaml` chuẩn hóa `python3.12` (cả hai đều tương thích và đã kiểm thử đạt). Endpoint `GET /stats` hiện mở công khai chỉ đọc số liệu tổng hợp phục vụ demo; khi đưa lên production sẽ bật IAM Authorization / Cognito và throttling Usage Plan.

### 7.2. Lộ trình mở rộng theo yêu cầu đề tài
- **Phase 2 (Hazardous Zones & Fallen Persons):** Bổ sung vùng đa giác nguy hiểm (polygon geofencing) trên tọa độ bounding box của `Persons` và kết hợp mô hình tư thế (pose/aspect ratio) để cảnh báo người ngã.
- **Phase 3 (Edge Video Processing):** Chuyển bước lọc khung hình và phát hiện chuyển động xuống thiết bị biên (AWS IoT Greengrass / Jetson) để chỉ gửi frame bất thường lên S3/Cloud, giảm mạnh băng thông và chi phí gọi Rekognition.
- **Research Direction (Accuracy under Poor Lighting Conditions):** Xây dựng tập dữ liệu đối chứng nhiều mức độ sáng (lux), đo Precision/Recall/F1 và so sánh ảnh hưởng của tiền xử lý tăng cường ánh sáng (CLAHE / Low-Light Enhancement) trước khi gọi `DetectProtectiveEquipment`.

---

## 8. Kịch bản Video Demo (≤ 10 phút) & Danh mục bằng chứng Tuần 4

### 8.1. Kịch bản quay Video Demo (9 phút)
- **0:00 – 1:00:** Giới thiệu đề tài, thành viên (`24110324`, `24110260`) và sơ đồ kiến trúc Phase 1.
- **1:00 – 4:00:** Upload ảnh thực tế lên S3 (`zone-a` vi phạm & `zone-b` an toàn `cn5.png`), đối chiếu log CloudWatch, bản ghi DynamoDB và email cảnh báo SNS.
- **4:00 – 6:00:** Chạy `python3 dashboard/serve.py`, chuyển vùng `Zone A / Zone B / Zone C` trực tiếp trên Dashboard và test gọi API với `area=zone-x` (HTTP `400`).
- **6:00 – 8:00:** Giải thích bảo mật (`LabRole`, S3 Block Public Access), CloudWatch Retention 7 ngày / Alarm / Dashboard và CloudFormation IaC (`template.yaml`).
- **8:00 – 9:00:** Báo cáo chi phí thực tế (**\$0.82**), quy trình dọn dẹp (`DELETE_COMPLETE`), giới hạn Phase 1 và hướng phát triển Phase 2–3.

### 8.2. Danh mục 4 ảnh bằng chứng Tuần 4 (`evidence/`)
| STT | Tệp bằng chứng | Nội dung minh chứng (Account `6821-3367-2917`, `us-east-1`) |
| --- | --- | --- |
| 1 | `evidence/W4-01-Live-Pipeline.jpg` | AWS Console Home hiển thị chi phí **US\$0.82** (dự báo **US\$0.89**) + CloudShell xác nhận log `NO_PERSON_DETECTED` cho `zone-b`, API `zone-b` sau dọn dẹp (`0 ảnh`, HTTP 200) và `ppe-week4-check DELETE_COMPLETE` |
| 2 | `evidence/W4-02-IaC-Pipeline.jpg` | AWS Console Home chi phí + CloudShell smoke test stack IaC `ppe-week4-check`: `CREATE_COMPLETE`, DynamoDB `VIOLATION` (`3` người, `2` thiếu PPE), API HTTP 200, log `SNS alert sent for area: zone-a` và lệnh xóa sạch `DELETE_COMPLETE` |
| 3 | `evidence/W4-03-S3-Upload-Prepared.jpg` | S3 Console chọn tệp `cn5.png` (`2.3 MB`) chuẩn bị upload vào `s3://ppe-monitoring-2026/images/zone-b/` |
| 4 | `evidence/W4-04-CN5-Pipeline.jpg` | S3 báo `Upload succeeded` + CloudShell đối chiếu đủ 4 bước cho `cn5.png`: S3 object (`06:10:08 UTC`), log CloudWatch Lambda (`06:10:09 UTC`), DynamoDB `SAFE` (`1` người đủ PPE, model `1.0`) và API Gateway `zone-b` HTTP 200 (`safe: 1, violation: 0`) |

---

## 9. Nhật ký công việc Tuần 4 & Tổng hợp 4 tuần (Worklog)

*Yêu cầu tối thiểu: ≥ 8 giờ / sinh viên / tuần.*

| Tuần | Trần Nhật Tân (`24110324` — Trưởng nhóm) | Giờ | Phan Thiện Khởi (`24110260` — Thành viên) | Giờ |
| --- | --- | --- | --- | --- |
| **Tuần 1** | Thiết kế kiến trúc & dữ liệu, vẽ sơ đồ hệ thống (`PNG`/`SVG`/`Mermaid`), tổng hợp báo cáo Tuần 1 | 9.5 | Khởi tạo S3, DynamoDB, SNS & xác nhận email trên Learner Lab, chụp 11 minh chứng | 9.5 |
| **Tuần 2** | Phát triển logic phân loại PPE (`lambda_function.py`), kịch bản kiểm thử, tổng hợp báo cáo Tuần 2 | 10.0 | Triển khai `PPEImageProcessor` (`LabRole`), gắn S3 trigger, test `cn1.jpeg`/`cn4.jpg` & email SNS (10 minh chứng) | 10.0 |
| **Tuần 3** | Viết code `PPEStatsAPI`, dựng Dashboard HTML, khởi tạo CloudFormation IaC, mở PR #1 GitHub, báo cáo Tuần 3 | 10.0 | Triển khai API Gateway `prod`, CloudWatch Retention/Alarm/Dashboard, kiểm tra S3 Security (24 minh chứng) | 10.0 |
| **Tuần 4** | Rà soát & chuẩn hóa CloudFormation IaC (`template.yaml` 647 dòng), hoàn thiện `dashboard/index.html` & proxy `serve.py`, kiểm định kết quả kiểm thử toàn hệ thống, hoàn thiện báo cáo Tuần 4 & Báo cáo tổng kết cuối kỳ | **10.0** | Thực hiện kiểm thử tổng thể trên CloudShell (`zone-a/b/c/x`, `NO_PERSON_DETECTED`, `SAFE` `cn5.png`), deploy & smoke test stack IaC `ppe-week4-check`, dọn dẹp tài nguyên (`DELETE_COMPLETE`), thống kê chi phí thực tế (`$0.82`), đồng bộ GitHub (`0e90e4e`) & chụp minh chứng `W4-01..04` | **10.0** |
| **Tổng 4 tuần** | | **39.5 giờ** | | **39.5 giờ** |

---

## 10. Khai báo sử dụng LLM / AI hỗ trợ (Tuần 4)

- **Có sử dụng LLM/AI trong Tuần 4:** **Có** (ChatGPT / AI Coding Assistant).
- **Phạm vi sử dụng:** Hỗ trợ rà soát đối chiếu báo cáo 3 tuần trước, tra cứu cú pháp AWS CLI / CloudShell (JMESPath, CloudFormation waiter), sửa cấu trúc `template.yaml` (inline handler `index.lambda_handler`, phá vỡ vòng phụ thuộc S3 Notification), viết khung proxy cục bộ `dashboard/serve.py` và biên tập báo cáo tổng kết.
- **Phần nhóm tự thực hiện & kiểm chứng:** Toàn bộ quá trình chạy lệnh trên AWS CloudShell (`6821-3367-2917`, `us-east-1`), upload & kiểm chứng `cn5.png` (`SAFE`) và ảnh trắng (`NO_PERSON_DETECTED`), deploy & xóa stack `ppe-week4-check` (`CREATE_COMPLETE` → `DELETE_COMPLETE`), đối chiếu chi phí thực tế **\$0.82**, đồng bộ mã nguồn lên GitHub `KhoiPhanT/aws_course` và chuẩn bị giải trình chi tiết cho buổi vấn đáp phản biện/hội đồng đều do 2 thành viên trực tiếp thực hiện.
