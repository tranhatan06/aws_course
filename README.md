# Workplace Safety Monitoring: Detecting Personal Protective Equipment (PPE) — Phase 1

> **Môn học:** Cloud Computing đợt 2 – HK1 2026–2027 (Trường Đại học Sư phạm Kỹ thuật TP.HCM – HCMUTE)  
> **Giảng viên hướng dẫn (GVHD):** ThS. Huỳnh Xuân Phụng  
> **Nhóm thực hiện (Group: AI/ML):** Trần Nhật Tân (`24110324` — Trưởng nhóm) & Phan Thiện Khởi (`24110260`)  
> **Môi trường AWS Learner Lab:** Account `6821-3367-2917` | Region `us-east-1` | IAM Role `LabRole`

## Kiến trúc hệ thống
![System Architecture](PPE-Monitoring/diagrams/architecture-diagram.png)

## Kết quả nổi bật (Hoàn thành Phase 1 — 4 tuần)
- **Serverless Pipeline đầy đủ 6 dịch vụ AWS + CloudWatch + IaC:** `S3 → Lambda (PPEImageProcessor) → Rekognition DetectProtectiveEquipment → DynamoDB (PPEViolations) → SNS (PPE-Safety-Alerts)` và `Dashboard (serve.py) → API Gateway (PPEMonitoringAPI /prod/stats) → Lambda (PPEStatsAPI) → DynamoDB`.
- **Kiểm thử tổng thể thực tế trên AWS Learner Lab:**
  - `VIOLATION`: `zone-a/cn1.jpeg` (3 người, 2 thiếu PPE) & `zone-a/cn4.jpg` (5 người, 4 thiếu PPE) → lưu DynamoDB + nhận email SNS tức thì.
  - `SAFE`: `zone-b/cn5.png` (1 người đủ mũ, khẩu trang N95, găng tay) → xử lý ~2s End-to-End, không phát cảnh báo giả, API `zone-b` trả `safe: 1, violation: 0`.
  - `NO_PERSON_DETECTED`: ảnh trắng 256×256 trên `zone-b` → không gửi SNS, dọn sạch sau kiểm thử.
  - API validation & warm latency: `67–72 ms` (`HTTP 200` cho `zone-a/b/c`, `HTTP 400 Invalid area` cho `zone-x`).
- **CloudFormation IaC Verified (`PPE-Monitoring/infrastructure/template.yaml`):** 647 dòng tham số hóa `LabRoleArn` (không tạo IAM Role mới), đã deploy độc lập stack `ppe-week4-check` (`CREATE_COMPLETE`), chạy smoke test End-to-End và dọn sạch (`DELETE_COMPLETE`).
- **Chi phí thực tế cuối đợt:** AWS Learner Lab **\$0.80 / \$50.00**; AWS Console Home **US\$0.82** tháng hiện tại (dự báo **US\$0.89**).

## Chạy nhanh Dashboard cục bộ
```bash
python3 PPE-Monitoring/dashboard/serve.py https://es50datc95.execute-api.us-east-1.amazonaws.com/prod/stats
# Mở http://127.0.0.1:8000
```

## Cấu trúc thư mục chính
- [`PPE-Monitoring/README.md`](PPE-Monitoring/README.md) — Hướng dẫn chạy Dashboard & deploy lại bằng AWS CloudFormation trên CloudShell
- [`PPE-Monitoring/source-code/lambda/`](PPE-Monitoring/source-code/lambda/) — Mã nguồn `PPEImageProcessor` và `PPEStatsAPI`
- [`PPE-Monitoring/infrastructure/template.yaml`](PPE-Monitoring/infrastructure/template.yaml) — CloudFormation IaC template (647 dòng)
- [`PPE-Monitoring/dashboard/`](PPE-Monitoring/dashboard/) — Giao diện `index.html` & proxy cục bộ `serve.py`
- [`PPE-Monitoring/tests/`](PPE-Monitoring/tests/) — Bộ Test Event JSON mẫu
- [`PPE-Monitoring/diagrams/`](PPE-Monitoring/diagrams/) — Sơ đồ kiến trúc hệ thống
- [`PPE-Monitoring/reports/`](PPE-Monitoring/reports/) — Báo cáo Tuần 1–4, Báo cáo tổng kết Phase 1 và Worklog 4 tuần
- [`PPE-Monitoring/screenshots/`](PPE-Monitoring/screenshots/) — Toàn bộ ảnh minh chứng AWS Console (`week1,2`, `week3`, `week4`)
