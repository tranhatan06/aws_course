# BÁO CÁO TỔNG KẾT ĐỒ ÁN MÔN HỌC — PHASE 1

**Đề tài:** Workplace Safety Monitoring: Detecting Personal Protective Equipment (PPE) (Group: AI/ML)  
**Môn học:** Cloud Computing đợt 2 – HK1 2026–2027 (Trường Đại học Sư phạm Kỹ thuật TP.HCM – HCMUTE)  
**Giảng viên hướng dẫn (GVHD):** ThS. Huỳnh Xuân Phụng  
**Nhóm thực hiện:**
- **Trần Nhật Tân** — MSSV: `24110324` (Trưởng nhóm)
- **Phan Thiện Khởi** — MSSV: `24110260` (Thành viên)

**Kho mã nguồn công khai (GitHub):** https://github.com/KhoiPhanT/aws_course  
**Môi trường triển khai:** AWS Academy Learner Lab — Account `6821-3367-2917`, Region `us-east-1`, IAM Role `LabRole`

---

## Chương 1. Giới thiệu đề tài và bài toán thực tế
Tai nạn lao động tại công trường và nhà máy thường bắt nguồn từ việc người lao động không tuân thủ đầy đủ trang bị bảo hộ cá nhân (Personal Protective Equipment — PPE) như mũ bảo hộ, khẩu trang và găng tay. Việc giám sát thủ công tốn nhân lực, khó liên tục và dễ bỏ sót.

Đề tài xây dựng hệ thống **Workplace Safety Monitoring (Phase 1)** hoàn toàn **Serverless Event-Driven** trên AWS: tự động tiếp nhận ảnh định kỳ từ camera mô phỏng theo từng khu vực, dùng **Amazon Rekognition (`DetectProtectiveEquipment`)** nhận diện PPE, lưu trữ lịch sử vi phạm theo khu vực trên **Amazon DynamoDB**, gửi cảnh báo thời gian thực qua **Amazon SNS**, cung cấp **REST API + Dashboard** thống kê theo khu vực và giám sát vận hành bằng **Amazon CloudWatch**.

## Chương 2. Mục tiêu, phạm vi và ràng buộc AWS Learner Lab
- **Sản phẩm Phase 1 (4 tuần):** Pipeline hoạt động thực tế trên AWS Learner Lab gồm 6 dịch vụ cốt lõi (`S3`, `Lambda`, `Rekognition`, `DynamoDB`, `SNS`, `API Gateway`) + `CloudWatch` + `CloudFormation IaC` + `Dashboard` + bộ bằng chứng 4 tuần + mã nguồn công khai trên GitHub.
- **Tuân thủ ràng buộc AWS Learner Lab:**
  - Region duy nhất: `us-east-1`.
  - Không tạo mới IAM User/Role; tái sử dụng `LabRole` (và truyền `LabRoleArn` qua Parameter trong IaC).
  - 100% Serverless (0 EC2, 0 EBS — không tốn phí tài nguyên chạy chờ).
  - Gắn thẻ tài nguyên `Project=PPE-Monitoring`, `Owner=24110324-24110260`.
  - Kiểm soát chi phí và dọn sạch toàn bộ tài nguyên kiểm thử sau mỗi chặng.

## Chương 3. Tổng quan các dịch vụ AWS sử dụng
1. **Amazon S3 (`ppe-monitoring-2026`):** Lưu trữ ảnh đầu vào theo cấu trúc `images/zone-a/`, `zone-b/`, `zone-c/` và phát sự kiện `s3:ObjectCreated:*` cho prefix `images/`.
2. **AWS Lambda (`PPEImageProcessor` & `PPEStatsAPI`):** Tách biệt trách nhiệm giữa luồng ghi/xử lý ảnh (`256 MB`, `30s`) và luồng đọc/thống kê (`128 MB`, `15s`).
3. **Amazon Rekognition (`DetectProtectiveEquipment`):** Nhận diện `HEAD_COVER`, `FACE_COVER`, `HAND_COVER` với ngưỡng `MinConfidence = 80%`, model `1.0`.
4. **Amazon DynamoDB (`PPEViolations`):** Chế độ `PAY_PER_REQUEST`, Partition Key `area (S)` + Sort Key `event_key (S)` (`<UTC_ISO8601>#<uuid4>`).
5. **Amazon SNS (`PPE-Safety-Alerts`):** Gửi email cảnh báo tức thời khi có vi phạm PPE (`status == "VIOLATION"`) và cảnh báo lỗi Lambda từ CloudWatch Alarm.
6. **Amazon API Gateway (`PPEMonitoringAPI`):** REST API Regional (`es50datc95`), resource `GET /stats` tích hợp Lambda Proxy tới `PPEStatsAPI`, stage `prod`.
7. **Amazon CloudWatch:** Log retention `7 days`, Alarm `PPEImageProcessor-Errors` (`Errors >= 1 / 5m`), Operational Dashboard `PPEMonitoring-Operations`.
8. **AWS CloudFormation (`infrastructure/template.yaml`):** 647 dòng IaC triển khai tự động toàn bộ hệ thống Phase 1 không tạo IAM Role mới.

## Chương 4. Thiết kế kiến trúc hệ thống
![Sơ đồ kiến trúc Phase 1](diagrams/architecture-diagram.png)

- **Luồng Ingestion & Alerting:** `Simulated Camera → S3 (images/zone-*/) → Event Trigger → PPEImageProcessor Lambda → Rekognition PPE → DynamoDB (PutItem) → SNS (nếu VIOLATION) → Email`.
- **Luồng Analytics & Dashboard:** `Browser (127.0.0.1:8000) → Local Proxy (serve.py) → API Gateway (GET /prod/stats?area=...) → PPEStatsAPI Lambda → DynamoDB (Query by area) → JSON Stats`.
- **Luồng Monitoring:** `Lambda Logs → CloudWatch Log Groups (7d) → Metric Errors → Alarm → SNS` và `CloudWatch Dashboard (PPEMonitoring-Operations)`.

## Chương 5. Thiết kế dữ liệu và thuật toán phân loại
- **S3 Key Convention:** `images/<area>/<filename>` cho phép trích xuất `area = key.split("/")[1]` và lọc nghiêm ngặt prefix `images/` + đuôi `.jpg/.jpeg/.png`.
- **DynamoDB Composite Key `(area, event_key)`:** Tối ưu hóa truy vấn `table.query(KeyConditionExpression=Key("area").eq(area))` thay vì `Scan` toàn bảng, hỗ trợ sắp xếp thời gian tự nhiên và phân trang `LastEvaluatedKey`.
- **Thuật toán phân loại 4 trạng thái (Safety-First):**
  1. `len(Persons) == 0` → `NO_PERSON_DETECTED`
  2. `len(PersonsWithoutRequiredEquipment) > 0` → `VIOLATION` (ưu tiên cao nhất để không bỏ sót vi phạm ngay cả khi có người `indeterminate`)
  3. `len(PersonsIndeterminate) > 0` → `REVIEW_REQUIRED` (không coi chưa xác định là an toàn)
  4. `len(PersonsWithRequiredEquipment) == len(Persons)` → `SAFE`

## Chương 6. Triển khai hệ thống (Tuần 1 – Tuần 4)
- **Tuần 1 (Đã duyệt):** Khởi tạo nền tảng S3, DynamoDB `PPEViolations`, SNS `PPE-Safety-Alerts` + xác nhận Email Subscription; hoàn thiện sơ đồ kiến trúc (11 ảnh minh chứng).
- **Tuần 2 (Đã duyệt):** Triển khai `PPEImageProcessor` (`LabRole`), gắn S3 Trigger, kiểm thử manual (`cn1.jpeg`) và End-to-End tự động (`cn4.jpg`), nhận email SNS thời gian thực (10 ảnh minh chứng).
- **Tuần 3:** Triển khai `PPEStatsAPI`, dựng REST API `PPEMonitoringAPI` stage `prod`, cấu hình CloudWatch Retention 7 ngày / Alarm / Dashboard, audit S3 Block Public Access và tạo bản IaC + Dashboard đầu tiên (24 ảnh minh chứng).
- **Tuần 4:** Hoàn thiện `dashboard/index.html` + proxy `serve.py`, sửa triệt để `template.yaml` (647 dòng), chạy kiểm thử tổng thể đa vùng/đa trạng thái (`SAFE`, `NO_PERSON_DETECTED`, `VIOLATION`, `400 Invalid area`), deploy & dọn sạch stack IaC `ppe-week4-check`, thống kê chi phí thực tế **\$0.82** và chuẩn hóa kho GitHub (4 ảnh tổng hợp CloudShell/Console).

## Chương 7. Bảo mật, Giám sát và Infrastructure as Code
- **Security:** Bật đủ 4 cờ `Block Public Access` + mã hóa `SSE-S3` trên S3; mã hóa tại chỗ DynamoDB; tái sử dụng `LabRole`; không hardcode credentials trong code/frontend; `serve.py` chỉ lắng nghe `127.0.0.1` và whitelist regex vùng `us-east-1`/`us-west-2`; `PPEStatsAPI` kiểm tra `VALID_AREAS`.
- **Monitoring:** Retention `7 days` cho 2 log groups; Alarm `PPEImageProcessor-Errors` trạng thái `OK`; Operational Dashboard `PPEMonitoring-Operations`.
- **IaC Verified:** `template.yaml` vượt qua `validate-template`, triển khai độc lập thành công (`ppe-week4-check CREATE_COMPLETE`), chạy end-to-end với `cn1.jpeg` (DynamoDB + API 200 + log SNS) và xóa sạch không để lại tài nguyên mồ côi (`DELETE_COMPLETE`).

## Chương 8. Kết quả kiểm thử tổng thể và Hiệu năng thực đo
- **Phân loại PPE thực nghiệm:**
  - `images/zone-a/cn1.jpeg` (3 người): `VIOLATION` (`2` thiếu PPE, `1` indeterminate) → nhận email SNS.
  - `images/zone-a/cn4.jpg` (5 người): `VIOLATION` (`4` thiếu PPE, `1` indeterminate) → nhận email SNS.
  - `images/zone-b/cn5.png` (1 người đủ mũ, khẩu trang N95, găng tay): `SAFE` (`1` đủ PPE) → không gửi SNS, thời gian xử lý S3 → DynamoDB ~**2 giây** (`06:10:08` → `06:10:10 UTC`).
  - `images/zone-b/w4-no-person-1798653526.png` (ảnh trắng 256×256): `NO_PERSON_DETECTED` (`0` người) → không gửi SNS, đã dọn sạch sau kiểm thử.
- **Hiệu năng API Gateway `prod` (CloudShell curl):**
  - Cold start (`zone-a`): `1.249 s` (HTTP `200`).
  - Warm requests (`zone-b`, `zone-c`, `zone-x`): **`67 ms – 72 ms`** (HTTP `200` / `400`).
  - Lambda `PPEStatsAPI` internal duration: `5.26 ms – 72.97 ms`, Max memory used `95 MB / 128 MB`.

## Chương 9. Chi phí thực tế, Dọn dẹp tài nguyên và Hạn chế
- **Chi phí thực tế:** Learner Lab hiển thị **\$0.80 / \$50.00** đầu phiên 30/12; AWS Console Home hiển thị **US\$0.82** cho tháng hiện tại (dự báo cuối tháng **US\$0.89**), tiết kiệm >98% ngân sách Lab.
- **Dọn dẹp tài nguyên:** Đã xóa hoàn toàn ảnh thử trắng, item DynamoDB thử và stack CloudFormation `ppe-week4-check` (`DELETE_COMPLETE`). Stack gốc được giữ tối giản cho phản biện/hội đồng và sẽ dọn dẹp hoàn toàn sau khi kết thúc bảo vệ.
- **Hạn chế:** Chưa chống trùng tuyệt đối (idempotency) nếu S3/Lambda retry; `PPEStatsAPI` tổng hợp toàn lịch sử partition `area`; API demo `GET /stats` chưa bật xác thực IAM/Cognito để tiện gọi từ proxy demo.

## Chương 10. Kết luận và Hướng phát triển (Phase 2, Phase 3 & Research)
Hệ thống Phase 1 đã đáp ứng đầy đủ mục tiêu kỹ thuật, bảo mật, giám sát, tự động hóa IaC và tối ưu chi phí trên AWS Learner Lab. Nền tảng mã nguồn và `template.yaml` sẵn sàng tái sử dụng cho:
- **Phase 2:** Phát hiện xâm nhập vùng nguy hiểm (hazardous zones) và người bị ngã (fallen persons).
- **Phase 3:** Xử lý video tại biên (Edge Video Processing) để lọc frame trước khi gửi lên đám mây.
- **Research:** Đo đạc thực nghiệm và cải thiện độ chính xác nhận diện PPE trong điều kiện ánh sáng yếu.
