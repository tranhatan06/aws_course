# BÁO CÁO TIẾN ĐỘ TUẦN 2 (WEEK 2 REPORT)

**Đề tài:** Workplace Safety Monitoring: Detecting Personal Protective Equipment (PPE) (Group: AI/ML)  
**Môn học:** Cloud Computing đợt 2 – HK1 2026–2027 (Trường Đại học Sư phạm Kỹ thuật TP.HCM – HCMUTE)  
**Giảng viên hướng dẫn (GVHD):** ThS. Huỳnh Xuân Phụng  
**Thời gian Tuần 2:** 12/12/2026 – 18/12/2026  

---

## 1. Thông tin nhóm và môi trường triển khai

| Hạng mục | Thông tin chi tiết |
| --- | --- |
| **Trưởng nhóm** | `24110324` (`24110324@student.hcmute.edu.vn`) |
| **Thành viên** | `24110260` (`24110260@student.hcmute.edu.vn`) |
| **AWS Account ID** | `6821-3367-2917` (`voclabs/user5793899=24110260@student.hcmute.edu.vn`) |
| **Region** | `us-east-1` (US East – N. Virginia) |
| **IAM Execution Role** | `LabRole` |
| **Lambda Function ARN** | `arn:aws:lambda:us-east-1:682133672917:function:PPEImageProcessor` |
| **S3 Bucket** | `ppe-monitoring-2026` (Prefix trigger: `images/`) |
| **DynamoDB Table** | `PPEViolations` (`PK: area (S)`, `SK: event_key (S)`) |
| **SNS Topic ARN** | `arn:aws:sns:us-east-1:682133672917:PPE-Safety-Alerts` |

---

## 2. Mục tiêu Tuần 2

Theo kế hoạch 4 tuần của đề tài, mục tiêu Tuần 2 là **triển khai các tính năng lõi trên AWS và kiểm thử từng thành phần**:
1. Tạo và cấu hình AWS Lambda function `PPEImageProcessor` dùng `LabRole`.
2. Viết và triển khai mã nguồn Python Phase 1 (`src/lambda_function.py`) kết nối hoàn chỉnh luồng `S3 → Lambda → Rekognition → DynamoDB → SNS`.
3. Kiểm thử chức năng Lambda bằng Test Event giả lập (`TestPPEUpload`) trên ảnh đã upload trong S3 (`images/zone-a/cn1.jpeg`).
4. Kết nối S3 Event Trigger (`All object create events`, prefix `images/`) để tự động kích hoạt xử lý khi có ảnh công trường mới được tải lên.
5. Kiểm thử End-to-End tự động với ảnh mới (`images/zone-a/cn4.jpg`) và xác nhận cảnh báo email thời gian thực qua Amazon SNS.

---

## 3. Cấu hình AWS Lambda (`PPEImageProcessor`)

### 3.1. Basic Settings & Permissions
- **Function name:** `PPEImageProcessor`
- **Runtime:** Python 3.12 (sử dụng sẵn AWS SDK `boto3` của môi trường Lambda)
- **Memory:** `256 MB`
- **Ephemeral storage:** `512 MB`
- **Timeout:** `30 seconds` (đủ thời gian gọi Rekognition + ghi DynamoDB + publish SNS)
- **Execution role:** `LabRole` (tái sử dụng role mặc định của AWS Learner Lab, không tự tạo IAM Role mới). Các quyền cần thiết được xác minh hoạt động thông qua kết quả chạy thành công gồm: `s3:GetObject`, `rekognition:DetectProtectiveEquipment`, `dynamodb:PutItem`, `sns:Publish`, `logs:CreateLogGroup/CreateLogStream/PutLogEvents`.

### 3.2. Environment Variables
| Key | Value (cấu hình chạy thực tế) | Mục đích |
| --- | --- | --- |
| `TABLE_NAME` | `PPEViolations` | Tên bảng DynamoDB lưu kết quả kiểm tra PPE |
| `SNS_TOPIC_ARN` | `arn:aws:sns:us-east-1:682133672917:PPE-Safety-Alerts` | ARN chủ đề SNS dùng để gửi cảnh báo vi phạm |
| `MIN_CONFIDENCE` | `80` | Ngưỡng độ tin cậy tối thiểu (%) cho `DetectProtectiveEquipment` |

*(Ghi chú gỡ lỗi: Trong lần lưu biến môi trường đầu tiên lúc 16:20 — ảnh `W2-03-Lambda-Environment-Variables.png` — ô giá trị `TABLE_NAME` bị nhập nhầm là chuỗi `TABLE_NAME`; nhóm đã phát hiện và sửa lại chính xác thành `PPEViolations` trước khi thực hiện chạy kiểm thử thành công ở các bước 16:43 và 16:47.)*

---

## 4. Thiết kế & Phân tích mã nguồn lõi (`src/lambda_function.py`)

Mã nguồn đầy đủ được lưu tại [src/lambda_function.py](src/lambda_function.py) (272 dòng Python, phiên bản Phase 1 MVP), gồm 6 phần rõ ràng:

1. **Logger & Environment Variables:** Khởi tạo `logging.INFO` để ghi dấu vết vào CloudWatch Logs; đọc động `TABLE_NAME`, `SNS_TOPIC_ARN`, `MIN_CONFIDENCE` từ `os.environ` (không hardcode thông tin hạ tầng).
2. **AWS Clients (`boto3`):** Khởi tạo `rekognition`, `dynamodb` (`Table`), `sns` ở phạm vi toàn cục để tái sử dụng kết nối giữa các lần gọi ấm (warm invocations).
3. **Hàm `classify_result(response)`:** Phân tích trường `Summary` và `Persons` từ kết quả Rekognition:
   - `len(people) == 0` → `NO_PERSON_DETECTED`
   - `len(without_equipment) > 0` → `VIOLATION`
   - `len(indeterminate) > 0` → `REVIEW_REQUIRED` (nguyên tắc an toàn: **không bao giờ coi trạng thái không xác định là an toàn**)
   - `len(with_equipment) == len(people)` → `SAFE`
4. **Hàm `process_image(bucket, key)`:**
   - Tách tên khu vực `area` từ S3 object key (`images/zone-a/cn1.jpeg` → `area = "zone-a"`, fallback `"unknown"` nếu sai cấu trúc).
   - Gọi `rekognition.detect_protective_equipment()` với `RequiredEquipmentTypes = ["FACE_COVER", "HAND_COVER", "HEAD_COVER"]` và `MinConfidence = 80.0`.
   - Sinh `timestamp` theo chuẩn UTC ISO-8601, `violation_id` (`uuid4`), tạo `event_key = f"{timestamp}#{violation_id}"`.
   - Lưu toàn bộ bản ghi (`area`, `event_key`, `violation_id`, `timestamp`, `image_bucket`, `image_key`, `status`, `person_count`, `persons_with_equipment`, `persons_without_equipment`, `persons_indeterminate`, `rekognition_model_version`) vào DynamoDB `PPEViolations`.
   - Chỉ khi `status == "VIOLATION"` mới gọi `sns.publish()` gửi thông điệp JSON chi tiết tới topic `PPE-Safety-Alerts`.
5. **Hàm `lambda_handler(event, context)`:**
   - Duyệt từng record từ `aws:s3`, giải mã URL (`urllib.parse.unquote_plus`).
   - Lọc nghiêm ngặt: chỉ xử lý tệp nằm trong prefix `images/` và đúng định dạng ảnh `.jpg`, `.jpeg`, `.png` (bỏ qua tệp thư mục rỗng hoặc prefix `processed/` để phòng chống recursive invocation).
   - Bắt lỗi `ClientError` và ngoại lệ hệ thống, ghi log đầy đủ trước khi raise.

### Giới hạn của bản Phase 1 MVP & Hướng cải tiến Tuần 3
- Bản hiện tại sử dụng kết quả tổng hợp `Summary` nên chưa lưu chi tiết từng người/từng bộ phận bị thiếu (mũ, khẩu trang hay găng tay).
- Chưa có cơ chế chống trùng hoàn chỉnh (idempotency key theo `etag`/`image_key`) nếu S3 gửi lặp sự kiện `at-least-once`.
- Cả hai hạng mục trên sẽ được nâng cấp cùng với API Gateway, CloudWatch Dashboard/Alarms và IaC ở Tuần 3.

---

## 5. Kết nối S3 Event Trigger

Sau khi kiểm thử thành công Lambda bằng sự kiện giả lập, nhóm cấu hình trigger tự động tại `PPEImageProcessor → Configuration → Triggers → Add trigger`:
- **Source:** Amazon S3
- **Bucket:** `s3/ppe-monitoring-2026` (`us-east-1`)
- **Event types:** `All object create events` (`s3:ObjectCreated:*`)
- **Prefix:** `images/`
- **Suffix:** để trống (Lambda tự kiểm tra đuôi `.jpg`, `.jpeg`, `.png` linh hoạt cho cả 3 định dạng)

---

## 6. Kết quả kiểm thử (Testing & Verification)

### 6.1. Test Case 1 — Kiểm thử đơn vị qua Lambda Test Event (`TestPPEUpload`)
- **Input:** Event JSON [src/test_event_ppe_upload.json](src/test_event_ppe_upload.json) trỏ tới `s3://ppe-monitoring-2026/images/zone-a/cn1.jpeg`.
- **Thời điểm chạy:** 18/12/2026 lúc 16:43 (UTC+07:00).
- **Kết quả thực tế:**
  - AWS Lambda báo `Executing function: succeeded` (`W2-05-Lambda-Test-Succeeded.png`).
  - Rekognition phân tích ảnh `cn1.jpeg`, ghi bản ghi vào DynamoDB `PPEViolations` và kích hoạt gửi email cảnh báo SNS thành công lúc `16:43` (`W2-06-SNS-Alert-TestEvent-cn1.png`).
  - Nội dung cảnh báo JSON thực tế nhận được qua email:
    ```json
    {
      "project": "PPE-Monitoring",
      "alert": "PPE SAFETY VIOLATION",
      "area": "zone-a",
      "image": "images/zone-a/cn1.jpeg",
      "timestamp": "2026-12-18T09:43:50.808845+00:00",
      "result": {
        "status": "VIOLATION",
        "persons_with_equipment": 0,
        "persons_without_equipment": 2,
        "persons_indeterminate": 1,
        "person_count": 3
      }
    }
    ```

### 6.2. Test Case 2 — Kiểm thử End-to-End tự động qua S3 Event Trigger
- **Input:** Upload trực tiếp ảnh công nhân mới `cn4.jpg` (107.3 KB) lên `s3://ppe-monitoring-2026/images/zone-a/` từ S3 Console (không bấm Test thủ công).
- **Thời điểm chạy:** 18/12/2026 lúc 16:47 (UTC+07:00).
- **Kết quả thực tế:**
  - Ngay sau khi S3 báo `Upload succeeded`, S3 Event Trigger tự động gọi Lambda `PPEImageProcessor` → Rekognition → DynamoDB → SNS.
  - Thông báo Gmail cảnh báo vi phạm xuất hiện tức thì ngay trên màn hình góc phải ở thời điểm vừa upload xong (`W2-09-S3-AutoTrigger-Upload-cn4.png`).
  - Email cảnh báo chi tiết nhận lúc `16:47` (`W2-10-SNS-Alert-AutoTrigger-cn4.png`):
    ```json
    {
      "project": "PPE-Monitoring",
      "alert": "PPE SAFETY VIOLATION",
      "area": "zone-a",
      "image": "images/zone-a/cn4.jpg",
      "timestamp": "2026-12-18T09:47:41.619505+00:00",
      "result": {
        "status": "VIOLATION",
        "persons_with_equipment": 0,
        "persons_without_equipment": 4,
        "persons_indeterminate": 1,
        "person_count": 5
      }
    }
    ```

### 6.3. Bảng tổng hợp kết quả kiểm thử & Gỡ lỗi

| STT | Hạng mục kiểm thử | Trạng thái | Ghi chú |
| --- | --- | --- | --- |
| 1 | Khởi tạo Lambda `PPEImageProcessor` với `LabRole` (256 MB, 30s) | **PASS** | Tuân thủ Learner Lab |
| 2 | Deploy mã nguồn Python `lambda_function.py` & cấu hình Env Vars | **PASS** | Đã sửa giá trị `TABLE_NAME` từ `TABLE_NAME` → `PPEViolations` |
| 3 | Chạy `TestPPEUpload` trên `images/zone-a/cn1.jpeg` | **PASS** | Phát hiện 3 người, 2 vi phạm, 1 indeterminate → gửi SNS lúc 16:43 |
| 4 | Gắn S3 Trigger (`ppe-monitoring-2026`, prefix `images/`) | **PASS** | Trigger hiển thị hoạt động trên Lambda Diagram |
| 5 | Upload thực tế `images/zone-a/cn4.jpg` (End-to-End tự động) | **PASS** | Phát hiện 5 người, 4 vi phạm, 1 indeterminate → gửi SNS tức thì lúc 16:47 |

---

## 7. Danh mục bằng chứng Tuần 2 (`evidence/` và `src/`)

| STT | Tệp tin | Nội dung minh chứng |
| --- | --- | --- |
| 1 | `src/lambda_function.py` | Mã nguồn Python hoàn chỉnh của Lambda `PPEImageProcessor` (Phase 1) |
| 2 | `src/test_event_ppe_upload.json` | JSON Test Event `TestPPEUpload` dùng để kiểm thử Lambda |
| 3 | `evidence/W2-01-Lambda-Created.png` | Tạo thành công Lambda Function `PPEImageProcessor` (`us-east-1`, Account `6821-3367-2917`) |
| 4 | `evidence/W2-02-Lambda-BasicSettings-LabRole.png` | Cấu hình Memory `256 MB`, Ephemeral `512 MB`, Timeout `30s` và Execution role `LabRole` |
| 5 | `evidence/W2-03-Lambda-Environment-Variables.png` | Cấu hình 3 biến môi trường `MIN_CONFIDENCE`, `SNS_TOPIC_ARN`, `TABLE_NAME` |
| 6 | `evidence/W2-04-Lambda-Code-Deployed.png` | Triển khai (`Deploy`) thành công mã nguồn `lambda_function.py` lên Lambda |
| 7 | `evidence/W2-05-Lambda-Test-Succeeded.png` | Chạy Test Event `TestPPEUpload` (`cn1.jpeg`) thành công (`Executing function: succeeded`) |
| 8 | `evidence/W2-06-SNS-Alert-TestEvent-cn1.png` | Email cảnh báo SNS thực tế lúc 16:43 cho `images/zone-a/cn1.jpeg` (3 người, 2 vi phạm) |
| 9 | `evidence/W2-07-S3-Trigger-Config.png` | Cấu hình S3 Trigger (`ppe-monitoring-2026`, `All object create events`, prefix `images/`) |
| 10 | `evidence/W2-08-S3-Trigger-Added.png` | Xác nhận S3 Trigger đã gắn thành công vào `PPEImageProcessor` |
| 11 | `evidence/W2-09-S3-AutoTrigger-Upload-cn4.png` | Upload `cn4.jpg` lên S3 và nhận thông báo cảnh báo Gmail theo thời gian thực ngay trên màn hình |
| 12 | `evidence/W2-10-SNS-Alert-AutoTrigger-cn4.png` | Email cảnh báo SNS thực tế lúc 16:47 cho `images/zone-a/cn4.jpg` (5 người, 4 vi phạm) |

*(Ghi chú: Ảnh chụp màn hình CloudWatch Logs chi tiết và bảng dữ liệu DynamoDB Explore Items sẽ tiếp tục được bổ sung đầy đủ kèm cấu hình CloudWatch Monitoring & Alarms trong Tuần 3.)*

---

## 8. Nhật ký công việc Tuần 2 (Worklog)

*Yêu cầu tối thiểu: ≥ 8 giờ / sinh viên / tuần.*

| Thành viên (MSSV) | Vai trò | Công việc thực hiện trong Tuần 2 | Số giờ |
| --- | --- | --- | --- |
| **24110324** (Trưởng nhóm) | Phát triển mã nguồn Lambda & Kiểm thử logic | Xây dựng và rà soát code Python `lambda_function.py` (phân loại 4 trạng thái PPE, chuẩn hóa `event_key`, xử lý lỗi `ClientError`, lọc prefix/định dạng file); thiết kế kịch bản kiểm thử (`TestPPEUpload` & E2E trigger); kiểm tra cấu trúc payload SNS; tổng hợp báo cáo Tuần 2 | **10.0 giờ** |
| **24110260** (Thành viên) | Triển khai AWS Lambda, S3 Trigger & Vận hành kiểm thử | Tạo Lambda `PPEImageProcessor` dùng `LabRole`; cấu hình Memory/Timeout/Environment Variables; deploy code lên AWS Console; chạy kiểm thử `TestPPEUpload` với `cn1.jpeg`; cấu hình S3 Event Trigger (`images/`); kiểm thử E2E upload `cn4.jpg`, xác nhận email SNS và ghi nhận toàn bộ bằng chứng | **10.0 giờ** |
| **Tổng cộng** | | | **20.0 giờ** |

---

## 9. Khai báo sử dụng LLM / AI hỗ trợ

- **Có sử dụng LLM/AI trong Tuần 2:** **Có** (ChatGPT).
- **Phạm vi sử dụng cụ thể:**
  - Tham khảo ChatGPT để sinh khung mã nguồn Python Phase 1 (`lambda_function.py`) kết nối `S3 → Rekognition → DynamoDB → SNS`.
  - Tham khảo mẫu sự kiện JSON (`TestPPEUpload`), bảng tra cứu các lỗi thường gặp (`AccessDeniedException`, `ResourceNotFoundException`, `ValidationException`, `NoSuchKey`) và danh sách kiểm tra bằng chứng Tuần 2.
- **Phần nhóm tự thực hiện & kiểm chứng:**
  - Nhóm trực tiếp cấu hình Lambda, biến môi trường, S3 Trigger trên AWS Learner Lab (`6821-3367-2917`, `us-east-1`), tự gỡ lỗi giá trị biến môi trường, thực hiện 2 vòng kiểm thử thực tế với ảnh công nhân (`cn1.jpeg`, `cn4.jpg`), đối chiếu email cảnh báo SNS và hiểu rõ từng hàm/cấu hình để giải trình vấn đáp.

---

## 10. Kế hoạch Tuần 3

1. Xây dựng Lambda truy vấn thống kê + tích hợp **Amazon API Gateway** để cung cấp REST API thống kê vi phạm PPE theo từng khu vực (`zone-a`, `zone-b`, `zone-c`) và hiển thị trên Dashboard.
2. Nâng cấp `PPEImageProcessor`: bổ sung chống xử lý trùng (idempotency) và lưu chi tiết từng loại thiết bị bị thiếu (`HEAD_COVER`, `FACE_COVER`, `HAND_COVER`).
3. Thiết lập giám sát **Amazon CloudWatch** (Logs, Metrics, Alarms) và chụp bổ sung ảnh CloudWatch Logs + DynamoDB Explore Items + Resource Tags.
4. Rà soát bảo mật, tối ưu chi phí và đóng gói hạ tầng bằng IaC (CloudFormation / SAM template) trong phạm vi `LabRole`.
