
---
title: "Tổng quan & Kiến trúc Hệ thống"
date: 2026-11-30
weight: 1
chapter: false
pre: "<b> 5.1. </b>"
---

# 5.1. TỔNG QUAN & KIẾN TRÚC HỆ THỐNG

Trước khi bắt đầu triển khai thực hành trên thiết bị biên và AWS Management Console, chúng ta cần nắm rõ kiến trúc tổng thể của hệ thống **FCAJ – Driver Drowsiness & Distraction Detection (Hệ thống phát hiện tài xế buồn ngủ và mất tập trung)**.

Hệ thống được thiết kế theo mô hình **Hybrid Edge-Cloud**, kết hợp xử lý trí tuệ nhân tạo (AI) trực tiếp trên thiết bị biên (Edge Device) với các dịch vụ AWS Serverless trên nền tảng Cloud.

Kiến trúc được chia thành hai luồng xử lý chính:

- **Flow 1 – Edge Device / Local:** Xử lý hình ảnh webcam, nhận diện hành vi tài xế và phát cảnh báo âm thanh trực tiếp trên máy tính. Luồng này vẫn có thể hoạt động khi không có kết nối Internet.
- **Flow 2 – AWS Cloud:** Tiếp nhận metadata sự kiện, lưu trữ lịch sử, xác thực người dùng, cung cấp Dashboard và giám sát hoạt động hệ thống.

Việc tách biệt hai luồng giúp giảm độ trễ cảnh báo, bảo vệ quyền riêng tư và hạn chế lượng dữ liệu truyền lên AWS.

---

## 1. Sơ đồ kiến trúc tổng thể (System Architecture)

<div style="text-align: center; margin: 20px 0;">
  <img src="/NguyenMinhPhuong_Workshop/images/5-workshop/5.1-workshop-overview/fcaj-architecture-diagram.jpg" alt="FCAJ Driver Drowsiness and Distraction Detection System Architecture" style="width: 100%; max-width: 1200px; border-radius: 8px;">
  <p><em>Figure 1 - Overall Hybrid Edge-Cloud Architecture of the Driver Drowsiness & Distraction Detection System.</em></p>
</div>

Kiến trúc bao gồm hai khu vực chính: **Flow 1 – Edge Device / Local** ở bên trái và **Flow 2 – AWS Cloud** ở bên phải.

Các bước được đánh số từ (1) đến (17) mô tả toàn bộ vòng đời dữ liệu, bắt đầu từ lúc webcam ghi nhận khuôn mặt tài xế cho đến khi lịch sử sự kiện được hiển thị trên Dashboard.

### 1.1. Flow A – Xử lý AI và cảnh báo tại thiết bị biên (Steps 1–6)

Đây là luồng xử lý quan trọng nhất của hệ thống. Toàn bộ quá trình phân tích khuôn mặt và nhận diện hành vi tài xế được thực hiện trực tiếp trên thiết bị, không phụ thuộc vào kết nối AWS.

**Bước 1 – Capture Frames (Webcam → Browser Camera Capture)**

Webcam thu nhận hình ảnh khuôn mặt tài xế theo thời gian thực. Hình ảnh thô được xử lý trực tiếp trên thiết bị và không được truyền lên AWS Cloud.

**Bước 2 – JPEG Frames (Browser Camera Capture → FastAPI Local Backend)**

Trình duyệt thu nhận các khung hình video, chuyển đổi thành ảnh JPEG và gửi đến Backend cục bộ chạy bằng FastAPI và Uvicorn.

Địa chỉ API cục bộ:

`http://127.0.0.1:8000`

Backend tiếp nhận các khung hình và chuyển đến những thành phần xử lý AI.

**Bước 3 – Extract Spatial Features (AI Core → Spatial Feature Extraction)**

Hệ thống kết hợp các công nghệ Computer Vision và Deep Learning:

- **OpenCV:** Hỗ trợ xử lý hình ảnh và trích xuất các vùng quan tâm (Region of Interest).
- **MediaPipe Face Landmarker:** Phát hiện khuôn mặt và trích xuất 478 điểm mốc 3D.
- **MobileNetV3-Small:** Phân loại độc lập trạng thái mắt trái và mắt phải thành Open, Half-Open hoặc Closed.

Từ các điểm mốc khuôn mặt, hệ thống tiếp tục tính toán ba nhóm đặc trưng:

- **EAR (Eye Aspect Ratio):** Đánh giá độ mở của mắt.
- **MAR (Mouth Aspect Ratio):** Đánh giá độ mở của miệng để nhận diện hành vi ngáp.
- **Head Pose (Pitch, Yaw, Roll):** Xác định hướng và góc nghiêng của đầu trong không gian ba chiều.

**Bước 4 – Temporal Analysis (Spatial Feature Extraction → Driver State Engine)**

Các đặc trưng được đưa vào bộ máy phân tích hành vi theo thời gian (Spatiotemporal Analysis – Driver State Engine).

Thay vì chỉ đánh giá từng khung hình riêng lẻ, hệ thống sử dụng Sliding-Window Rule-based Temporal Engine để theo dõi hành vi liên tục và xác định thời gian duy trì của từng trạng thái.

Các trạng thái được phân loại bao gồm:

- `NORMAL`: Tài xế đang trong trạng thái bình thường.
- `DROWSY_CANDIDATE`: Có dấu hiệu buồn ngủ.
- `DISTRACTION_CANDIDATE`: Có dấu hiệu mất tập trung.
- `YAWNING_CANDIDATE`: Có dấu hiệu ngáp.
- `UNKNOWN`: Không đủ dữ liệu để xác định trạng thái tài xế.

**Bước 5 – Prediction and Alert Decision (Driver State Engine → Local Alert Output)**

Sau khi phân tích hành vi, Driver State Engine trả kết quả dự đoán và quyết định cảnh báo về giao diện Edge Monitor.

Hệ thống kiểm tra các điều kiện cảnh báo dựa trên những ngưỡng an toàn đã cấu hình, bao gồm thời gian nhắm mắt, hành vi ngáp và thời gian quay đầu hoặc cúi đầu.

**Bước 6 – Warning Sound (Frontend Local Alert Output → Computer Speaker)**

Khi phát hiện hành vi nguy hiểm vượt ngưỡng cấu hình, hệ thống lập tức phát cảnh báo bằng giọng nói tiếng Việt thông qua loa máy tính.

Các ngưỡng tham khảo trong cấu hình hiện tại:

- Nhắm mắt liên tục từ 1.4 giây.
- Ngáp với `MAR ≥ 0.50`.
- Quay đầu hoặc cúi đầu kéo dài từ 3.0 giây.

Điểm quan trọng là cảnh báo được phát trực tiếp tại thiết bị biên, không cần gửi yêu cầu lên AWS và chờ phản hồi từ Cloud.

Ngoài ra, hệ thống còn có hai nhánh xử lý song song:

- **Branch A – Local Alert Output:** Đưa ra quyết định cảnh báo và phát âm thanh qua loa máy tính.
- **Branch C – CSV Feature Logger:** Ghi lại các đặc trưng theo từng khung hình vào tệp CSV cục bộ để phục vụ nghiên cứu và đánh giá phiên lái xe.

### 1.2. Flow B – Đồng bộ Metadata sự kiện lên AWS (Steps 7–10)

Sau khi phát hiện hành vi bất thường, hệ thống tạo bản ghi sự kiện và đồng bộ metadata lên AWS để quản lý tập trung.

**Bước 7 – Event Metadata (Driver State Engine → Event Buffer & Retry)**

Event Metadata Generator tạo bản ghi JSON chứa thông tin sự kiện, bao gồm:

- `event_id`: Mã định danh duy nhất của sự kiện.
- `driver_id`: Mã định danh tài xế.
- `event_type`: Loại hành vi được phát hiện.
- `timestamp`: Thời điểm xảy ra sự kiện.
- `duration`: Thời gian duy trì hành vi.
- `alert_triggered`: Trạng thái cảnh báo.
- `source_device`: Thiết bị phát sinh sự kiện.

Các bản ghi được đưa vào Local Event Buffer & Retry để lưu trữ tạm thời trên thiết bị.

Nếu mất kết nối Internet, sự kiện vẫn được giữ lại và tự động thử đồng bộ khi kết nối được khôi phục. Hệ thống duy trì cùng một `event_id` để hạn chế tạo bản ghi trùng lặp.

**Bước 8 – HTTPS POST /events (Local Event Buffer → Amazon API Gateway)**

Thiết bị Edge gửi yêu cầu HTTPS POST đến Amazon API Gateway.

Endpoint tiếp nhận:

`POST /events`

Chỉ metadata dạng JSON được truyền lên AWS. Hình ảnh webcam và video không được tải lên Cloud.

**Bước 9 – POST /events (Amazon API Gateway → AWS Lambda Event Writer)**

Amazon API Gateway tiếp nhận yêu cầu và định tuyến đến hàm Lambda:

`DriverEventWriter`

Hàm này kiểm tra và xử lý dữ liệu đầu vào trước khi lưu trữ.

**Bước 10 – Conditional PutItem (AWS Lambda → Amazon DynamoDB)**

`DriverEventWriter` thực hiện các thao tác:

- Kiểm tra tính hợp lệ của metadata.
- Kiểm tra mã định danh sự kiện để hạn chế dữ liệu trùng lặp.
- Ghi thông tin sự kiện vào DynamoDB.
- Trả về kết quả xử lý thông qua API Gateway.

Dữ liệu được lưu trong bảng Amazon DynamoDB:

`DriverMonitoringEvents`

Cấu trúc khóa dữ liệu:

- Partition Key: `driver_id`.
- Sort Key: `timestamp`.

Cấu trúc này hỗ trợ truy vấn lịch sử sự kiện theo từng tài xế và thời gian xảy ra sự kiện.

### 1.3. Flow C – Phân phối Dashboard và xác thực người dùng (Steps 11–13)

Flow C chịu trách nhiệm cung cấp giao diện quản lý và xác thực người dùng thông qua các dịch vụ AWS.

**Bước 11 – Load Dashboard (Dashboard User → Amazon CloudFront)**

Người dùng truy cập React Dashboard thông qua Amazon CloudFront.

Địa chỉ CloudFront hiện tại:

`https://di8pw2yp8likv.cloudfront.net`

CloudFront phân phối giao diện thông qua kết nối HTTPS.

**Bước 12 – Origin Access Control (CloudFront → Amazon S3)**

CloudFront lấy các tệp tài nguyên giao diện từ Amazon S3 Private Frontend Assets.

Bucket hiện tại:

`fcaj-driver-monitoring-phuong2026`

Các tài nguyên được lưu trữ bao gồm:

- `index.html`
- Các tệp JavaScript trong thư mục `assets/`.
- CSS và các tài nguyên giao diện khác.

S3 được cấu hình ở chế độ private, trong khi CloudFront sử dụng Origin Access Control (OAC) để truy cập nguồn dữ liệu.

**Bước 13 – Sign In and JWT (Dashboard User ↔ Amazon Cognito)**

Amazon Cognito User Pool đảm nhiệm chức năng xác thực người dùng.

Sau khi đăng nhập thành công, hệ thống cấp JWT (JSON Web Token) để xác thực các yêu cầu truy cập những API được bảo vệ.

Cognito cũng hỗ trợ quy trình khôi phục mật khẩu thông qua mã OTP 6 chữ số theo cấu hình xác thực của ứng dụng.

### 1.4. Flow D – Truy vấn lịch sử và phân tích sự kiện (Steps 14–17)

Flow D cho phép người dùng xem lại các sự kiện đã đồng bộ và theo dõi hành vi tài xế theo thời gian.

**Bước 14 – GET /events + JWT (React Dashboard → Amazon API Gateway)**

Dashboard gửi yêu cầu GET để lấy lịch sử sự kiện theo tài xế.

Endpoint:

`GET /events?driver_id=<username>`

Yêu cầu đi kèm JWT để xác thực người dùng trước khi truy cập dữ liệu.

**Bước 15 – GET /events (Amazon API Gateway → AWS Lambda Event Reader)**

API Gateway định tuyến yêu cầu đến hàm Lambda:

`DriverEventReader`

Hàm này tiếp nhận các tham số truy vấn và xử lý yêu cầu lấy dữ liệu.

**Bước 16 – Query by driver_id and timestamp (Lambda ↔ DynamoDB)**

`DriverEventReader` truy vấn bảng `DriverMonitoringEvents` dựa trên `driver_id`.

Hệ thống có thể áp dụng bộ lọc thời gian và sắp xếp theo timestamp để lấy các sự kiện mới nhất.

**Bước 17 – JSON Response (Amazon API Gateway → React Dashboard)**

Sau khi truy vấn thành công, dữ liệu sự kiện được trả về dưới dạng JSON thông qua API Gateway.

React Dashboard sử dụng dữ liệu này để hiển thị:

- Lịch sử sự kiện của tài xế.
- Biểu đồ xu hướng hành vi theo thời gian.
- Biểu đồ tỷ lệ các loại vi phạm.
- Thống kê số lần cảnh báo.
- Bảng nhật ký sự kiện phục vụ kiểm tra và đánh giá.

### 1.5. Monitoring & Observability – Giám sát hệ thống

Ngoài bốn luồng xử lý chính, hệ thống sử dụng Amazon CloudWatch để theo dõi hoạt động của các thành phần AWS Serverless.

Hai Lambda Log Groups chính:

**`/aws/lambda/DriverEventWriter`**

- Ghi nhận các yêu cầu POST `/events` từ thiết bị Edge.
- Theo dõi quá trình xử lý sự kiện và ghi dữ liệu vào DynamoDB.
- Theo dõi thời gian thực thi, bộ nhớ sử dụng và trạng thái hoạt động.

**`/aws/lambda/DriverEventReader`**

- Ghi nhận các yêu cầu GET `/events` từ Cloud Dashboard.
- Theo dõi hoạt động truy vấn và phát hiện lỗi trong quá trình đọc dữ liệu.
- Hỗ trợ kiểm tra và giám sát hoạt động hệ thống.

CloudWatch giúp nhóm phát triển phát hiện lỗi Backend, theo dõi hiệu năng Lambda và kiểm tra hoạt động của hệ thống.

### 1.6. Account-Level Governance – Quản trị và bảo mật tài khoản

Hệ thống sử dụng thêm ba dịch vụ AWS để quản lý quyền truy cập, kiểm toán và chi phí.

- **AWS IAM:** Quản lý quyền truy cập giữa các dịch vụ AWS và áp dụng nguyên tắc Least Privilege cho Lambda Execution Role.
- **AWS CloudTrail:** Ghi lại lịch sử các thao tác quản trị và hoạt động API trên tài khoản AWS.
- **AWS Budgets:** Theo dõi ngân sách và thiết lập cảnh báo khi chi phí tiến gần hoặc vượt ngưỡng đã cấu hình.

---

## 2. Tóm tắt công nghệ sử dụng (Technology Stack)

| Tầng kiến trúc | Công nghệ / Dịch vụ AWS | Vai trò chính trong hệ thống |
|---|---|---|
| Edge AI & Computer Vision | Python 3.12, OpenCV, MediaPipe Face Landmarker, MobileNetV3-Small | Phát hiện khuôn mặt, phân loại trạng thái mắt, trích xuất EAR, MAR và Head Pose. |
| Local API & Edge Runtime | FastAPI, Uvicorn, React, Vite, Web Audio | Xử lý AI cục bộ, giao diện Edge Monitor và cảnh báo âm thanh. |
| Local Storage & Buffer | CSV, JSON, Local Event Buffer & Retry | Lưu đặc trưng nghiên cứu và metadata sự kiện khi mất kết nối mạng. |
| Frontend Delivery | Amazon CloudFront, Amazon S3 | Phân phối giao diện React Dashboard qua HTTPS. |
| Authentication | Amazon Cognito | Xác thực người dùng, cấp JWT và hỗ trợ khôi phục mật khẩu. |
| API Management | Amazon API Gateway (HTTP API) | Tiếp nhận POST /events và GET /events. |
| Serverless Compute | AWS Lambda | Xử lý ghi và truy vấn dữ liệu sự kiện. |
| Data Storage | Amazon DynamoDB | Lưu trữ metadata và lịch sử sự kiện tài xế. |
| Monitoring | Amazon CloudWatch | Thu thập logs, metrics và theo dõi lỗi hệ thống. |
| Governance | AWS IAM, CloudTrail, AWS Budgets | Quản lý quyền, kiểm toán và kiểm soát chi phí AWS. |

---

## 3. Ước tính chi phí vận hành (Cost Estimation)

Để đánh giá tính khả thi về mặt tài chính của kiến trúc, nhóm sử dụng **AWS Pricing Calculator** để ước tính chi phí vận hành các dịch vụ AWS được triển khai.

Một quyết định quan trọng trong thiết kế là thực hiện toàn bộ tác vụ Computer Vision và AI Inference trực tiếp trên Edge Device. AWS Cloud chỉ tiếp nhận metadata sự kiện thay vì phải xử lý và lưu trữ video liên tục.

Nhờ đó, hệ thống không cần duy trì các máy chủ EC2 hoặc GPU Cloud hoạt động liên tục cho quá trình giám sát tài xế.

### 3.1. Kết quả ước tính từ AWS Pricing Calculator

Theo bảng ước tính hiện tại, hệ thống được cấu hình tại Region **Asia Pacific (Singapore) – `ap-southeast-1`**.

| Hạng mục | Chi phí ước tính |
|---|---:|
| Upfront Cost | $0.00 |
| Monthly Cost | $2.60 |
| Total 12 Months | $31.20 |
| Currency | USD |

### 3.2. Chi tiết chi phí theo từng dịch vụ

| Dịch vụ AWS | Chi phí hàng tháng (USD) | Chi phí 12 tháng (USD) |
|---|---:|---:|
| Amazon API Gateway | $0.0525 | $0.63 |
| AWS Lambda | $0.05 | $0.60 |
| Amazon DynamoDB On-Demand | $0.31 | $3.72 |
| Amazon S3 Standard | $0.03 | $0.36 |
| Amazon CloudFront | $1.15 | $13.80 |
| Amazon Cognito | $0.00 | $0.00 |
| Amazon CloudWatch | $1.0115 | $12.14 |
| **Tổng cộng (theo Calculator)** | **~$2.60** | **$31.20** |

Các cấu hình chính được sử dụng trong bảng ước tính:

- **API Gateway:** HTTP API, tính theo số lượng request và cấu hình API.
- **Lambda:** Kiến trúc x86, 512 MB ephemeral storage, Buffered Invoke Mode và khoảng 42.000 requests/tháng theo cấu hình Calculator.
- **DynamoDB:** Bảng Standard, On-Demand với khoảng 1 GB dữ liệu.
- **S3:** S3 Standard với khoảng 1 GB lưu trữ và các yêu cầu PUT, GET, LIST.
- **CloudFront:** Phân phối dữ liệu và xử lý HTTPS requests theo lưu lượng dự kiến.
- **Cognito:** Khoảng 20 Monthly Active Users (MAUs).
- **CloudWatch:** Thu thập log, metrics và giám sát hoạt động hệ thống.

### 3.3. Đánh giá hiệu quả chi phí

Với chi phí vận hành ước tính khoảng **2.60 USD/tháng**, kiến trúc Hybrid Edge-Cloud giúp giảm nhu cầu sử dụng tài nguyên tính toán liên tục trên AWS.

Các lợi ích chính:

- Không cần thuê máy chủ EC2 hoặc GPU Cloud hoạt động liên tục để xử lý AI từ webcam.
- Không truyền hình ảnh thô và video lên AWS, giúp giảm lượng dữ liệu truyền tải.
- Sử dụng các dịch vụ Serverless để tiếp nhận và truy vấn sự kiện mà không cần tự quản lý máy chủ Backend.
- Kiến trúc có thể thích ứng với sự thay đổi về số lượng người dùng và sự kiện mà không phải quản lý hạ tầng máy chủ thủ công.
- Có thể sử dụng AWS Budgets để theo dõi và kiểm soát ngân sách.

**Lưu ý:** Các con số trên là kết quả ước tính dựa trên cấu hình và mức sử dụng được nhập vào AWS Pricing Calculator, không phải mức giá cố định hoặc cam kết miễn phí. Chi phí thực tế có thể thay đổi tùy theo lưu lượng truy cập, dung lượng lưu trữ, lượng log, Region triển khai, thuế và điều kiện áp dụng Free Tier.

---

## 4. Kết luận (Conclusion)

Dự án kết hợp xử lý AI cục bộ với các dịch vụ AWS Serverless để xây dựng hệ thống giám sát tài xế có khả năng hoạt động ngay cả khi kết nối Internet không ổn định.

Luồng **Edge AI** đảm nhiệm việc xử lý webcam, phát hiện hành vi buồn ngủ và mất tập trung, đồng thời đưa ra cảnh báo âm thanh ngay trên máy tính. Trong khi đó, luồng **AWS Cloud** quản lý việc đồng bộ metadata, lưu trữ lịch sử sự kiện, xác thực người dùng, cung cấp Dashboard và giám sát hệ thống.

Việc tách biệt hai luồng xử lý giúp giảm sự phụ thuộc vào kết nối Cloud đối với các cảnh báo quan trọng, đồng thời vẫn duy trì khả năng quản lý và phân tích dữ liệu tập trung.

Đây là nền tảng kiến trúc phù hợp để tiếp tục triển khai, kiểm thử và mở rộng hệ thống Driver Drowsiness & Distraction Detection trong các giai đoạn tiếp theo.
