---
title: "Đề xuất dự án (Proposal)"
date: 2026-11-29
weight: 2
chapter: false
pre: "<b> 2. </b>"
---

## FCAJ – Hệ thống Phát hiện Tài xế Buồn ngủ và Mất tập trung theo Thời gian thực
### Nền tảng Giám sát An toàn Giao thông & Đồng bộ Telemetry Lai Biên – Đám mây (Hybrid Edge AI & AWS Serverless Cloud)

---

## 1. Tóm tắt Dự án (Executive Summary)

### 1.1. Giới thiệu
**FCAJ – Driver Drowsiness & Distraction Detection System** được đề xuất nhằm chuyển đổi camera hành trình thụ động truyền thống thành một nền tảng giám sát an toàn tài xế chủ động theo thời gian thực, bảo mật quyền riêng tư và quản lý dữ liệu tập trung trên đám mây. Bằng cách kết hợp **Trí tuệ nhân tạo tại thiết bị biên – Flow 1 (Local Edge AI)** với **Hạ tầng Đám mây Không máy chủ – Flow 2 (AWS Serverless Cloud)** tại khu vực **Asia Pacific (Singapore) – `ap-southeast-1`**, hệ thống tự động phát hiện sớm các dấu hiệu mệt mỏi (nhắm mắt kéo dài, ngáp) và mất tập trung (quay đầu trái/phải hoặc cúi/ngửa đầu) từ luồng video Webcam 30 FPS.

Ngay khi hành vi nguy hiểm vượt ngưỡng thời gian an toàn, ứng dụng tại biên sẽ kích hoạt **cảnh báo giọng nói tiếng Việt tức thời (`< 30 ms`)** qua loa thiết bị để đánh thức và nhắc nhở tài xế — hoạt động ổn định 100% ngay cả khi không có kết nối Internet. Đồng thời, gói dữ liệu **JSON Event Metadata siêu nhẹ (`~220–300 bytes/sự kiện`, hoàn toàn không chứa hình ảnh hay video gốc)** sẽ được lưu vào bộ đệm cục bộ và đồng bộ bất đồng bộ lên **Amazon DynamoDB** thông qua **Amazon API Gateway** và **AWS Lambda**, cung cấp dữ liệu trực quan cho giao diện Web Dashboard **React 19 + Vite** được phân phối toàn cầu qua **Amazon CloudFront HTTPS**.

### 1.2. Vai trò Người dùng (User Roles)
- **Tài xế (Driver / Edge Device User)**: Đăng nhập hệ thống, hiệu chuẩn tư thế đầu chuẩn (`0°`), vận hành màn hình **Edge Monitor** theo dõi sinh trắc học thời gian thực (`EAR`, `MAR`, `Pitch`, `Yaw`, `Roll`), nhận cảnh báo giọng nói tiếng Việt tức thời và xem lại lịch sử phiên lái xe cá nhân.
- **Quản lý Đội xe / Giám sát An toàn (Fleet Manager / Cloud Dashboard User)**: Truy cập **Amazon CloudFront HTTPS Dashboard** (`Dashboard`, `Cloud Sync`, `Event History`, `Analytics`) để theo dõi dữ liệu vi phạm đồng bộ từ các thiết bị biên, phân tích xu hướng rủi ro theo giờ/ngày, lọc danh mục vi phạm và xuất báo cáo kiểm toán (`CSV/JSON`).

### 1.3. Phạm vi Chức năng (Functional Scope)
- Đăng ký tài khoản tài xế, xác thực mật khẩu băm `SHA-256`, quản lý phiên đăng nhập và khôi phục mật khẩu qua mã **OTP 6 chữ số Gmail SMTP** đồng bộ hai chiều với AWS DynamoDB.
- Thu nhận luồng video Webcam 30 FPS và suy luận thị giác máy tính kết hợp **Google MediaPipe Face Landmarker** (478 điểm mốc 3D khuôn mặt + ma trận biến đổi $4 \times 4$) cùng **PyTorch MobileNetV3-Small** (phân loại vùng mắt cắt $64 \times 64$).
- Trích xuất thời gian thực chỉ số mở mắt (**`EAR`**), độ mở miệng (**`MAR`**) và tư thế đầu 3D (**`Pitch, Yaw, Roll`**) tích hợp hiệu chuẩn góc nhìn 1-Click và thuật toán bù góc Pitch khi há hàm ngáp.
- Hệ thống **cảnh báo giọng nói tiếng Việt 3 cấp độ** (`< 30 ms`) tự động ngắt ngay lập tức (`0 ms`) khi tài xế mở mắt tỉnh táo trở lại (`EAR >= 0.195`) cùng bộ giám sát phần cứng **Edge Watchdog**.
- Bộ đệm lưu trữ sự kiện ngoại tuyến (`data/driver_events.json`) tích hợp tiến trình tự động đồng bộ bù (`ERR-08`) lên AWS ngay khi có mạng trở lại.
- Hệ thống API Serverless tiếp nhận sự kiện (`POST /events`) và truy vấn lịch sử (`GET /events`) sử dụng **Amazon API Gateway**, **AWS Lambda (`DriverEventWriter`, `DriverEventReader`)** và **Amazon DynamoDB (`DriverMonitoringEvents`)**.
- Giao diện Web **Dashboard**, **Event History** (tìm kiếm, lọc thời gian/loại vi phạm, xuất `CSV/JSON`) và **Analytics** (biểu đồ xu hướng tuần, biểu đồ tỷ lệ vi phạm và biểu đồ rủi ro 24 giờ) lưu trữ trên **Amazon S3** và phân phối qua **Amazon CloudFront HTTPS**.
- Giám sát nhật ký thực thi, chỉ số vận hành và kiểm soát ngân sách với **Amazon CloudWatch** và **AWS Budgets**.

### 1.4. Giới hạn Phạm vi Đề xuất (Scope Limitations)
Trong khuôn khổ 12 tuần thực tập, dự án tập trung hoàn thiện ứng dụng Web & FastAPI Hybrid Edge–Cloud vận hành trên máy tính biên (Windows/macOS/Linux) sử dụng Webcam tiêu chuẩn (`720p/1080p @ 30 FPS`) kết nối với hạ tầng **AWS Serverless** tại `ap-southeast-1`. Các tính năng can thiệp phần cứng phanh ECU qua mạng CAN-bus thực tế trên ô tô, chế tạo camera hồng ngoại (IR) ban đêm chuyên dụng, ứng dụng di động thuần (Native iOS/Android) và triển khai DynamoDB Global Tables đa vùng sẽ thuộc lộ trình mở rộng tiếp theo.

---

## 2. Mục tiêu Dự án (Project Goals)

### 2.1. Mục tiêu Tổng quát
Thiết kế, xây dựng và triển khai thành công hệ thống **FCAJ – Phát hiện Tài xế Buồn ngủ & Mất tập trung theo mô hình Hybrid Edge–Cloud**, giúp ngăn ngừa tai nạn giao thông thông qua cảnh báo giọng nói tiếng Việt độ trễ cực thấp (`< 30 ms`) tại biên, đồng thời cung cấp nền tảng lưu trữ và phân tích dữ liệu đám mây an toàn, bảo mật quyền riêng tư với chi phí tối ưu (`~$2.60/tháng`) trên AWS.

### 2.2. Mục tiêu Cụ thể
- Đạt tốc độ suy luận điểm mốc khuôn mặt và phân loại trạng thái mắt dưới `25–30 ms/khung hình` ngay trên Laptop phổ thông.
- Nhận diện chính xác 3 nhóm hành vi nguy hiểm: **Nhắm mắt buồn ngủ** (`EAR < 0.195` liên tục $\ge 1.4\text{s}$), **Ngáp kéo dài** (`MAR >= 0.50` liên tục $\ge 0.70\text{s}$) và **Quay/Cúi đầu mất tập trung** (`|Yaw| >= 19.5°` hoặc `|Pitch| >= 11.5°` khi ngậm miệng liên tục $\ge 3.0\text{s}$).
- Loại bỏ hiện tượng báo nhầm lỗi cúi đầu khi tài xế há miệng ngáp nhờ thuật toán bù góc Pitch (`MAR >= 0.42`).
- Phát **cảnh báo giọng nói tiếng Việt** rõ ràng và tự động dừng ngay (`0 ms`) khi tài xế mở mắt nhìn thẳng trở lại.
- Đảm bảo **khả năng hoạt động độc lập 100% khi mất mạng Internet** thông qua bộ đệm `data/driver_events.json` và cơ chế tự động đẩy bù dữ liệu lên Cloud khi kết nối phục hồi.
- Tuân thủ tuyệt đối **Privacy-by-Design**: chỉ đồng bộ gói JSON Metadata (`~220–300 bytes`) thay vì gửi hình ảnh hay video thô lên AWS.
- Triển khai hoàn chỉnh 6 dịch vụ AWS Serverless (**DynamoDB, Lambda, IAM, API Gateway, S3, CloudFront, CloudWatch**) tại Region `ap-southeast-1`.

### 2.3. Tiêu chí Hoàn thành (Completion Criteria)

| Hạng mục Đánh giá | Kết quả Bàn giao Mục tiêu |
| :--- | :--- |
| **Luồng Edge AI (Flow 1)** | Luồng khép kín từ thu hình Webcam 30 FPS $\rightarrow$ suy luận `MediaPipe + MobileNetV3` $\rightarrow$ `DriverStateEngine` $\rightarrow$ phát giọng nói tiếng Việt (`< 30 ms`) và ghi bộ đệm JSON. |
| **Luồng Đồng bộ Cloud (Flow 2)** | Tự động đẩy sự kiện `POST /events` và truy vấn lịch sử `GET /events` (hỗ trợ tới `5,000` bản ghi) thông suốt qua API Gateway, Lambda và DynamoDB. |
| **Bảo mật & Quyền riêng tư** | Phân phối HTTPS qua CloudFront để mở quyền WebRTC Camera, phân quyền IAM Least Privilege, băm mật khẩu `SHA-256` và không tải ảnh/video gốc lên Cloud. |
| **Triển khai AWS Cloud** | Ứng dụng Web hoạt động thực tế trên **Amazon CloudFront (`https://di8pw2yp8likv.cloudfront.net`)** kết nối S3, API Gateway (`o0ffwvi2v5`), Lambda và DynamoDB. |
| **Vận hành & Chi phí** | Hệ thống CloudWatch Log Groups (`/aws/lambda/DriverEventWriter`, `/aws/lambda/DriverEventReader`), CloudWatch Alarms và kiểm soát chi phí dưới `$5.00/tháng`. |

---

## 3. Đặt vấn đề (Problem Statement)

### 3.1. Độ trễ cao và tốn băng thông khi truyền luồng Video trực tiếp lên Cloud
Việc truyền liên tục video 30 FPS từ phương tiện lên máy chủ GPU trên đám mây gây ra độ trễ mạng từ `300–1,500 ms` và tiêu tốn hàng Gigabyte băng thông 4G/5G mỗi giờ. Trong tình huống tài xế chợp mắt (micro-sleep) trên cao tốc, độ trễ 1 giây có thể dẫn tới tai nạn nghiêm trọng. **FCAJ** giải quyết triệt để bằng cách xử lý toàn bộ thị giác máy tính ngay tại thiết bị biên (`< 30 ms`).

### 3.2. Mất khả năng bảo vệ khi xe đi vào vùng mất sóng Internet
Phương tiện giao thông thường xuyên di chuyển qua hầm đường bộ, đèo núi hoặc khu vực sóng yếu. Các hệ thống phụ thuộc hoàn toàn vào Cloud sẽ ngừng hoạt động khi mất mạng. **FCAJ** tách biệt hoàn toàn luồng cảnh báo tại biên khỏi kết nối Internet, đồng thời lưu tạm sự kiện vào `data/driver_events.json` để tự động đồng bộ bù khi có mạng trở lại.

### 3.3. Rào cản về Quyền riêng tư của Tài xế đối với Camera Giám sát Đám mây
Người lái xe rất e ngại việc hình ảnh khuôn mặt và video trong khoang lái bị tải liên tục lên máy chủ đám mây. **FCAJ** áp dụng nguyên tắc **Privacy-by-Design**: hình ảnh thô từ Webcam chỉ tồn tại tạm thời trên RAM của thiết bị biên và bị xóa ngay sau khi trích xuất thành các con số sinh trắc học (`EAR`, `MAR`, `Yaw`, `Pitch`).

### 3.4. Cảnh báo giả do Chớp mắt tự nhiên, Liếc gương chiếu hậu hoặc Há miệng ngáp
Các bộ phát hiện đơn giản theo từng khung hình đơn lẻ thường phát cảnh báo sai khi tài xế chớp mắt, liếc gương chiếu hậu nhanh hoặc khi há to miệng ngáp (làm cằm hạ xuống gây sai lệch góc Pitch). **FCAJ** khắc phục bằng bộ máy trạng thái thời gian `DriverStateEngine` (`1.4s` nhắm mắt, `3.0s` quay đầu) kết hợp thuật toán khóa góc Pitch khi ngáp (`MAR >= 0.42`).

### 3.5. Chi phí Duy trì Máy chủ Đám mây Truyền thống Quá Cao
Việc thuê máy chủ GPU đám mây chạy 24/7 (như Amazon EC2 `g4dn.xlarge` tốn `~$380/tháng`) và cơ sở dữ liệu `Amazon RDS` cho dữ liệu sự kiện rời rạc gây lãng phí lớn khi xe không hoạt động. **FCAJ** sử dụng kiến trúc **100% AWS Serverless** (**API Gateway + Lambda + DynamoDB On-Demand + S3 + CloudFront**), đưa chi phí vận hành đám mây xuống chỉ còn khoảng **`$2.60/tháng`**.

### 3.6. Yêu cầu Bảo mật HTTPS của Trình duyệt đối với Webcam & Web Audio
Các trình duyệt hiện đại chặn hoàn toàn quyền mở Camera (`getUserMedia`) trên các trang web `HTTP` không bảo mật. **FCAJ** phân phối giao diện qua **Amazon CloudFront HTTPS**, đảm bảo trình duyệt cấp quyền Camera và phát âm thanh cảnh báo tiếng Việt ổn định trên mọi thiết bị.

---

## 4. Kiến trúc Giải pháp (Solution Architecture)

**FCAJ** áp dụng kiến trúc **Hybrid Edge–Cloud 2 Luồng (Dual-Flow Architecture)**, phân tách rõ ràng tầng suy luận AI thời gian thực trên **Thiết bị biên – Flow 1** và tầng lưu trữ, thống kê, phân phối giao diện Web trên **AWS Serverless Cloud – Flow 2** tại phân vùng `ap-southeast-1` (Singapore).

### 4.1. Nguyên tắc Thiết kế (Design Principles)
- **Ưu tiên An toàn Tức thời tại Biên (Edge-First Safety)**: Thực thi toàn bộ mô hình học sâu (`MediaPipe + MobileNetV3`) ngay trên máy trạm để phát cảnh báo giọng nói tiếng Việt trong `< 30 ms` mà không phụ thuộc Internet.
- **Bảo mật Quyền riêng tư (Privacy-by-Design)**: Không lưu trữ hay truyền tải hình ảnh/video gốc lên Cloud; chỉ đồng bộ gói JSON Metadata (`~220–300 bytes/sự kiện`) qua HTTPS.
- **Sống sót Ngoại tuyến & Đồng bộ Bù (Offline Survival & Retry)**: Lưu đệm sự kiện vào `data/driver_events.json` khi mất mạng và tự động đồng bộ lên DynamoDB khi có mạng lại.
- **Đám mây Không máy chủ Tối ưu Chi phí (100% Serverless)**: Sử dụng **Amazon API Gateway (HTTP API)**, **AWS Lambda (`Python 3.12`)** và **Amazon DynamoDB (On-Demand)** để triệt tiêu hoàn toàn chi phí máy chủ nhàn rỗi.
- **Phân quyền Tối thiểu & Bảo mật HTTPS (Least-Privilege IAM & HTTPS)**: Giới hạn quyền IAM Role của Lambda chỉ truy cập bảng `DriverMonitoringEvents` và CloudWatch Logs; bắt buộc HTTPS trên **Amazon CloudFront**.

### 4.2. Các Thành phần trong Kiến trúc (Solution Components)

| Thành phần | Vai trò trong Hệ thống FCAJ |
| :--- | :--- |
| **Edge AI Vision Engine (Flow 1)** | **Python 3.12, FastAPI, OpenCV, Google MediaPipe Face Landmarker, PyTorch MobileNetV3-Small** trích xuất 478 điểm mốc 3D, phân loại ảnh mắt $64 \times 64$ và tính `EAR`, `MAR`, `3D Head Pose`. |
| **Temporal Driver State Engine (Flow 1)** | Kiểm tra ngưỡng thời gian liên tục (`1.4s` nhắm mắt, `0.70s` ngáp, `3.0s` mất tập trung), bù góc Pitch khi ngáp, ghi CSV nghiên cứu và bộ đệm `data/driver_events.json`. |
| **Frontend Dashboard & Voice Alert UI** | Ứng dụng **React 19 + Vite** cung cấp màn hình `Edge Monitor`, âm thanh **cảnh báo giọng nói tiếng Việt** nhúng Base64, `Edge Watchdog`, `Dashboard`, `Event History` và `Analytics`. |
| **Amazon CloudFront (Dịch vụ AWS 1)** | Mạng CDN toàn cầu (`Distribution ID: E1KN2MX5SSCDN2` $\rightarrow$ `https://di8pw2yp8likv.cloudfront.net`) bắt buộc `Redirect HTTP to HTTPS` kết nối S3 qua OAC. |
| **Amazon S3 (Dịch vụ AWS 2)** | Bucket lưu trữ đối tượng (`fcaj-driver-monitoring-phuong2026`) chứa bản đóng gói Production của React (`dist/`, `index.html`, `assets/`, `audio/`). |
| **Amazon API Gateway (Dịch vụ AWS 3)** | Cổng HTTP API (`fcaj-driver-monitoring-api`, `ID: o0ffwvi2v5`) cung cấp 2 route `POST /events` và `GET /events` tích hợp kiểm soát Preflight CORS (`OPTIONS`). |
| **AWS Lambda & IAM (Dịch vụ AWS 4)** | Hai hàm Serverless `Python 3.12` (`DriverEventWriter` và `DriverEventReader`) vận hành dưới quyền **AWS IAM Execution Role** tối thiểu. |
| **Amazon DynamoDB (Dịch vụ AWS 5)** | Bảng cơ sở dữ liệu NoSQL (`DriverMonitoringEvents`) với khóa chính phức hợp (`driver_id` Partition Key, `timestamp` Sort Key) ở chế độ On-Demand. |
| **Amazon CloudWatch & Budgets (Dịch vụ AWS 6)** | Thu thập nhật ký thực thi (`/aws/lambda/DriverEventWriter`, `/aws/lambda/DriverEventReader`), theo dõi Metrics, kích hoạt CloudWatch Alarms và giám sát chi phí qua **AWS Budgets**. |

### 4.3. Luồng Hoạt động Chi tiết (Khớp với 17 Bước trên Sơ đồ Kiến trúc)
1. **Bước (1)–(3) [Flow A – Thu hình & Suy luận AI tại Biên]**: Webcam thu nhận khung hình 30 FPS **(1)** trên trình duyệt và gửi frame JPEG cục bộ **(2)** tới FastAPI AI Server (`127.0.0.1:8000`). Máy chủ chạy `MediaPipe Face Landmarker` và `MobileNetV3-Small` **(3)** để tính `EAR`, `MAR` và `3D Head Pose (Pitch, Yaw, Roll)`.
2. **Bước (4)–(6) [Flow A – Đánh giá Chuỗi thời gian & Phát Cảnh báo Giọng nói]**: `DriverStateEngine` kiểm tra ngưỡng thời gian **(4)**. Khi xác nhận buồn ngủ hoặc mất tập trung, hệ thống trả trạng thái cảnh báo **(5)** để phát **cảnh báo giọng nói tiếng Việt tức thời (`< 30 ms`)** qua loa **(6)**, đồng thời ghi log đặc trưng CSV **(6a)** và lưu vào bộ đệm ngoại tuyến `data/driver_events.json` **(6b)**.
3. **Bước (7)–(10) [Flow B – Đồng bộ Sự kiện Bất đồng bộ lên AWS Cloud]**: Thiết bị biên gửi gói JSON Metadata (`~220–300 bytes`) qua `HTTPS POST /events` **(7)** tới **Amazon API Gateway (`o0ffwvi2v5`)**, kích hoạt hàm **AWS Lambda `DriverEventWriter`** **(8)** để kiểm tra và ghi bản ghi vào bảng **Amazon DynamoDB `DriverMonitoringEvents`** **(9)–(10)**.
4. **Bước (11)–(13) [Flow C – Phân phối Giao diện Web qua HTTPS & Xác thực]**: Người dùng truy cập `https://di8pw2yp8likv.cloudfront.net` **(11)**. **Amazon CloudFront** tải giao diện tĩnh từ **Amazon S3 (`fcaj-driver-monitoring-phuong2026`)** qua OAC **(12)** và thực hiện xác thực tài khoản băm `SHA-256` kèm khôi phục mật khẩu qua Gmail SMTP OTP **(13)**.
5. **Bước (14)–(17) [Flow D – Truy vấn Lịch sử, Thống kê & Quản trị Hệ thống]**: Các trang Dashboard, Event History và Analytics gửi yêu cầu `HTTPS GET /events` **(14)** qua **Amazon API Gateway**, gọi hàm **AWS Lambda `DriverEventReader`** **(15)** truy vấn bảng **Amazon DynamoDB** **(16)** để hiển thị biểu đồ phân tích **(17)**, dưới sự giám sát toàn diện của **Amazon CloudWatch, AWS IAM, AWS CloudTrail và AWS Budgets**.

### 4.4. Sơ đồ Kiến trúc Tổng thể (Overall Architecture Diagram)

<div style="text-align: center; margin: 20px 0;">
  <img src="/NguyenMinhPhuong_Workshop/images/fcaj-architecture-diagram.jpg" alt="Sơ đồ Kiến trúc Hybrid Edge-Cloud của Hệ thống Phát hiện Tài xế Buồn ngủ và Mất tập trung FCAJ" style="width: 95%; max-width: 1200px; border-radius: 8px;">
  <p><em>Hình 1. Kiến trúc Hybrid Edge–Cloud tổng thể của Hệ thống Phát hiện Tài xế Buồn ngủ & Mất tập trung (FCAJ).</em></p>
</div>

### 4.5. Bảo mật, Giám sát & Kiểm soát Chi phí
- **Bắt buộc HTTPS & Kiểm soát CORS**: Phân phối giao diện Web qua **Amazon CloudFront HTTPS**; giới hạn **API Gateway CORS** theo đúng phương thức (`GET, POST, OPTIONS`) và Header hợp lệ.
- **Bảo mật Quyền riêng tư (`Privacy-by-Design`)**: Xử lý khung hình Webcam hoàn toàn trên RAM cục bộ; tuyệt đối không tải ảnh hoặc video khuôn mặt tài xế lên S3 hay DynamoDB.
- **Phân quyền IAM Tối thiểu & Bảo vệ Bí mật**: Gán IAM Execution Role riêng cho `DriverEventWriter` và `DriverEventReader`; băm mật khẩu bằng `SHA-256` và bảo vệ thông tin `.env` qua `.gitignore`.
- **Giám sát với Amazon CloudWatch**: Thu thập toàn bộ log vào `/aws/lambda/DriverEventWriter` và `/aws/lambda/DriverEventReader`; thiết lập CloudWatch Alarms khi có lỗi Lambda hoặc lỗi `5XX` trên API Gateway.
- **Kiểm soát Chi phí**: Vận hành 100% theo mô hình Serverless On-Demand và đặt cảnh báo ngân sách trên **AWS Budgets** ở ngưỡng `$5.00/tháng`.

---

## 5. Lộ trình Thực hiện Dự án (12 Tuần)

| Thời gian | Trọng tâm | Công việc Chính | Kết quả Đạt được (Deliverables) |
| :--- | :--- | :--- | :--- |
| **Tuần 1** | **Nghiên cứu Cloud & Khảo sát Bài toán** | Khảo sát bài toán tai nạn do buồn ngủ/mất tập trung; tìm hiểu hạ tầng AWS toàn cầu, bảo mật IAM và tính khả thi của kiến trúc Hybrid Edge–Cloud. | Xác định phạm vi dự án & nền tảng kiến thức AWS. |
| **Tuần 2** | **Phân tích Yêu cầu & Thiết kế Kiến trúc** | Phân định ranh giới Flow 1 (Edge AI) và Flow 2 (AWS Serverless); vẽ sơ đồ kiến trúc 17 bước và thiết kế lược đồ bảng DynamoDB. | Đặc tả yêu cầu & Sơ đồ kiến trúc Hybrid Edge–Cloud. |
| **Tuần 3** | **Nghiên cứu Mô hình Thị giác Máy tính** | Đánh giá `MediaPipe Face Landmarker` (478 điểm mốc 3D) và huấn luyện/tinh chỉnh `PyTorch MobileNetV3-Small` phân loại vùng mắt $64 \times 64$. | Trọng số mô hình `face_landmarker.task` & `mobilenet_webcam.pth`. |
| **Tuần 4** | **Khởi tạo Repo & Module Trích xuất Đặc trưng** | Tạo GitHub Repo (`fcaj-driver-monitoring`); lập trình thuật toán tính `EAR`, `MAR`, `3D Head Pose (Pitch, Yaw, Roll)` và `EyeROIPreprocessorV2`. | Bộ module trích xuất đặc trưng không gian (`src/`). |
| **Tuần 5** | **Driver State Engine & FastAPI Backend** | Xây dựng bộ quy tắc thời gian `DriverStateEngine` (`1.4s` nhắm mắt, `0.70s` ngáp, `3.0s` quay đầu), bù góc Pitch khi ngáp và API FastAPI (`/api/v1/inference/frame`). | Máy chủ FastAPI AI vận hành tại Port `8000` kèm Swagger UI. |
| **Tuần 6** | **Giao diện React 19 & Trang Edge Monitor** | Phát triển giao diện `React 19 + Vite`, khung hình Webcam trực tiếp trên `Edge Monitor`, đồng hồ đo sinh trắc học và hiệu chuẩn góc đầu 1-Click. | Giao diện `Edge Monitor` kết nối thời gian thực với FastAPI. |
| **Tuần 7** | **Giọng nói Tiếng Việt & Bộ đệm Offline** | Tạo 5 file âm thanh cảnh báo giọng nói tiếng Việt `.mp3`, nhúng Base64 Data URL, tích hợp `Edge Watchdog` và bộ đệm ngoại tuyến `data/driver_events.json`. | Cảnh báo giọng nói tiếng Việt `< 30 ms` & bộ đệm sống sót khi mất mạng. |
| **Tuần 8** | **Amazon DynamoDB & AWS Lambda + IAM** | Tạo bảng `DriverMonitoringEvents` (`driver_id` PK, `timestamp` SK) tại `ap-southeast-1`; viết hàm `DriverEventWriter` & `DriverEventReader` (`Python 3.12`) kèm IAM Role. | Tầng cơ sở dữ liệu và xử lý Serverless hoạt động trên AWS. |
| **Tuần 9** | **Amazon API Gateway & Đồng bộ Hai chiều** | Tạo HTTP API `fcaj-driver-monitoring-api` (`o0ffwvi2v5`), cấu hình route `POST /events` & `GET /events`, bật CORS và nối với tiến trình đồng bộ nền tại Edge. | Đồng bộ sự kiện hai chiều thông suốt giữa Edge và AWS Cloud. |
| **Tuần 10** | **Xác thực SHA-256 & Khôi phục Gmail OTP** | Lập trình đăng ký/đăng nhập `SHA-256`, đồng bộ tài khoản qua DynamoDB (`__fcaj_users_registry__`) và gửi mã OTP 6 số qua Gmail SMTP (`__fcaj_otp_queue__`). | Hệ thống xác thực tài xế & khôi phục mật khẩu OTP toàn trình. |
| **Tuần 11** | **Amazon S3, CloudFront HTTPS & Analytics** | Build bản Production (`npm run build`), tải lên S3 (`fcaj-driver-monitoring-phuong2026`), cấu hình CloudFront HTTPS (`E1KN2MX5SSCDN2`) và hoàn thiện `Dashboard`, `Event History`, `Analytics`. | Ứng dụng Web chạy trực tuyến tại `https://di8pw2yp8likv.cloudfront.net`. |
| **Tuần 12** | **CloudWatch, Kiểm thử & Hoàn thiện Báo cáo** | Kiểm tra CloudWatch Log Groups, cấu hình CloudWatch Alarms, tính chi phí trên AWS Pricing Calculator (`$2.60/tháng`) và hoàn thiện báo cáo Hugo song ngữ. | Hệ thống FCAJ hoàn chỉnh & Báo cáo thực tập toàn diện. |

---

## 6. Ước tính Ngân sách (Budget Estimation)

Nhờ quyết định kiến trúc đặt toàn bộ quá trình suy luận thị giác máy tính 30 FPS tại thiết bị biên (**Flow 1**) và sử dụng **100% dịch vụ AWS Serverless trả phí theo mức dùng thực tế (Pay-As-You-Go)** tại khu vực **Asia Pacific (Singapore) – `ap-southeast-1`** (không thuê máy chủ GPU EC2, không dùng RDS hay NAT Gateway chạy 24/7), chi phí vận hành đám mây được tối ưu ở mức cực thấp.

### 6.1. Giả định Ước tính Chi phí

| Thông số | Giả định Cấu hình trên AWS Pricing Calculator |
| :--- | :--- |
| **Khu vực Triển khai (AWS Region)** | `ap-southeast-1` (Asia Pacific – Singapore) |
| **Lưu trữ Web Tĩnh (Amazon S3)** | `5 GB` dung lượng lưu trữ Standard, `1,000 PUT` requests, `10,000 GET` requests / tháng |
| **Phân phối CDN (Amazon CloudFront)** | `10 GB` băng thông truyền dữ liệu ra Internet, `50,000 HTTPS` requests / tháng |
| **Cổng Giao tiếp API (Amazon API Gateway)** | HTTP API (`o0ffwvi2v5`) xử lý `300,000` requests / tháng (`POST /events` & `GET /events`) |
| **Xử lý Không máy chủ (AWS Lambda)** | `100,000` lượt gọi hàm / tháng, cấu hình bộ nhớ `128 MB` RAM |
| **Cơ sở dữ liệu NoSQL (Amazon DynamoDB)** | Chế độ On-Demand: `5 GB` lưu trữ dữ liệu, `100,000 Write Request Units`, `300,000 Read Request Units` / tháng |
| **Giám sát Hệ thống (Amazon CloudWatch)** | `1 GB` dung lượng thu thập Log, `5` custom metrics và `2` cảnh báo vận hành (CloudWatch Alarms) |

### 6.2. Bảng Dự toán Chi phí Hàng tháng & Hàng năm (Theo AWS Pricing Calculator)

| STT | Dịch vụ AWS | Cơ sở Tính toán (`ap-southeast-1`) | Chi phí Hàng tháng (USD) |
| :-: | :--- | :--- | :---: |
| **1** | **Amazon S3** | `5 GB` lưu trữ Standard + `1,000 PUT` + `10,000 GET` requests cho gói giao diện React `dist/` | **$0.0525** |
| **2** | **Amazon CloudFront** | `10 GB` băng thông CDN HTTPS + `50,000` HTTPS requests (`E1KN2MX5SSCDN2`) | **$0.0500** |
| **3** | **Amazon API Gateway (HTTP API)** | `300,000` HTTP API requests trên nhánh `/events` (tiết kiệm ~70% so với REST API) | **$0.3100** |
| **4** | **AWS Lambda** | `100,000` lượt thực thi ở mức `128 MB` RAM (`DriverEventWriter` & `DriverEventReader`) | **$0.0300** |
| **5** | **Amazon DynamoDB (On-Demand)** | `5 GB` lưu trữ + `100,000` lượt ghi (Writes) + `300,000` lượt đọc (Reads) trên bảng `DriverMonitoringEvents` | **$1.1500** |
| **6** | **Amazon CloudWatch** | `1 GB` Log thu thập (`/aws/lambda/DriverEvent*`) + custom metrics & CloudWatch Alarms | **$1.0115** |
| | **TỔNG CHI PHÍ ƯỚC TÍNH** | **`~$2.60 / tháng` (`~$31.20 / 12 tháng`, trả trước `$0.00`; thực tế `$0.00` nếu nằm trong AWS Free Tier)** | **~$2.60 / tháng** |

### 6.3. Các Biện pháp Kiểm soát Chi phí (Cost Control Measures)
- Thiết lập **AWS Budgets** với cảnh báo tự động qua Email ở các ngưỡng `50%`, `80%` và `100%` của hạn mức `$5.00/tháng`.
- Xử lý 100% khung hình video tại thiết bị biên, chỉ gửi gói JSON Metadata (`~220–300 bytes`) lên Cloud khi thực sự phát hiện hành vi vi phạm.
- Lựa chọn **Amazon API Gateway HTTP API** thay vì REST API truyền thống để giảm tới 70% chi phí mỗi triệu lượt gọi API.
- Sử dụng **Amazon DynamoDB On-Demand** và **AWS Lambda (`128 MB` RAM)** để chi phí duy trì bằng `$0.00` khi không có phương tiện hoạt động.
- Giới hạn thời gian lưu trữ nhật ký trên CloudWatch Logs (`14–30 ngày`) và thực hiện quy trình dọn dẹp tài nguyên (Mục `5.6`) ngay sau khi kết thúc giai đoạn nghiệm thu.

### 6.4. Tài liệu Tham khảo Bảng giá AWS
- [AWS Pricing Calculator](https://calculator.aws/)
- [Bảng giá Amazon S3](https://aws.amazon.com/s3/pricing/)
- [Bảng giá Amazon CloudFront](https://aws.amazon.com/cloudfront/pricing/)
- [Bảng giá Amazon API Gateway](https://aws.amazon.com/api-gateway/pricing/)
- [Bảng giá AWS Lambda](https://aws.amazon.com/lambda/pricing/)
- [Bảng giá Amazon DynamoDB](https://aws.amazon.com/dynamodb/pricing/)
- [Bảng giá Amazon CloudWatch](https://aws.amazon.com/cloudwatch/pricing/)

---

## 7. Đánh giá Rủi ro & Giải pháp Giảm thiểu (Risk Assessment & Mitigation)

| STT | Mô tả Rủi ro | Tác động | Khả năng xảy ra | Mức độ Nghiêm trọng | Chiến lược Giảm thiểu & Dự phòng |
| :-: | :--- | :-: | :-: | :-: | :--- |
| **1** | **Mất kết nối Internet khi xe đang di chuyển (`ERR-08`)** | Cao | Cao | Cao | Thực thi suy luận AI và phát cảnh báo giọng nói tiếng Việt 100% cục bộ tại biên; lưu sự kiện vào `data/driver_events.json` (`synced_to_aws: false`) và tự động đẩy bù khi có mạng lại. |
| **2** | **Cảnh báo giả khi tài xế chớp mắt, nhìn gương hoặc ngáp** | Trung bình | Trung bình | Trung bình | Áp dụng cửa sổ trượt thời gian (`1.4s` nhắm mắt, `3.0s` quay đầu) kết hợp thuật toán khóa góc Pitch khi há hàm ngáp (`MAR >= 0.42`) và hiệu chuẩn tư thế đầu 1-Click. |
| **3** | **Lo ngại rò rỉ hình ảnh khuôn mặt và quyền riêng tư** | Rất cao | Thấp | Cao | Áp dụng **Privacy-by-Design**: chỉ xử lý ảnh trên RAM tạm thời tại biên và chỉ gửi các chỉ số dạng số (`~220–300 bytes` JSON) qua HTTPS lên DynamoDB. |
| **4** | **Trình duyệt chặn quyền mở Webcam hoặc Audio trên Cloud** | Cao | Trung bình | Cao | Phân phối giao diện Web qua **Amazon CloudFront HTTPS (`TLS 1.2/1.3`)** để đáp ứng chuẩn bảo mật `WebRTC`; nhúng sẵn giọng nói tiếng Việt dạng Base64 Data URL. |
| **5** | **Lỗi chặn truy cập liên miền (CORS) hoặc lỗi kiểu số thực DynamoDB** | Trung bình | Trung bình | Trung bình | Cấu hình rõ Header CORS (`GET, POST, OPTIONS`) trên API Gateway và chuyển đổi số thực `float` sang `Decimal` trong hàm Lambda `DriverEventWriter` / `DriverEventReader`. |
| **6** | **Mất kết nối Webcam hoặc dừng máy chủ AI cục bộ (`ERR-01/04`)** | Cao | Thấp | Trung bình | Tích hợp bộ giám sát **Edge Watchdog** phát hiện ngay sự cố mất kết nối thiết bị và phát âm thanh cảnh báo lỗi phần cứng tiếng Việt. |
| **7** | **Tăng đột biến lưu lượng API gây vượt ngân sách AWS** | Trung bình | Thấp | Trung bình | Áp dụng phân quyền IAM tối thiểu, chống gửi trùng lặp sự kiện tại biên, bật CloudWatch Alarms và kiểm soát hạn mức chi tiêu qua **AWS Budgets**. |

---

## 8. Kết luận & Kết quả Kỳ vọng (Conclusion & Expected Outcomes)

**FCAJ – Hệ thống Phát hiện Tài xế Buồn ngủ & Mất tập trung** minh chứng hiệu quả của việc kết hợp **Trí tuệ nhân tạo tại thiết bị biên (Local Edge AI)** với **Hạ tầng Đám mây Không máy chủ (AWS Serverless Cloud)** để giải quyết bài toán an toàn giao thông thực tiễn. Việc giữ toàn bộ quá trình xử lý thị giác máy tính tốc độ cao (`MediaPipe Face Landmarker` + `MobileNetV3-Small`) và cảnh báo giọng nói tiếng Việt tại biên (`< 30 ms`), đồng thời khai thác **Amazon DynamoDB, AWS Lambda, AWS IAM, Amazon API Gateway, Amazon S3, Amazon CloudFront và Amazon CloudWatch** để lưu trữ, phân tích và phân phối Dashboard toàn cầu giúp hệ thống đạt được tốc độ phản ứng tức thời, khả năng sống sót khi mất mạng, bảo mật quyền riêng tư tuyệt đối và chi phí vận hành siêu tiết kiệm (`~$2.60/tháng`).

| Nhóm Kết quả Bàn giao | Mục tiêu Đạt được |
| :--- | :--- |
| **Sản phẩm (Product)** | Ứng dụng Web & Edge hoàn chỉnh hỗ trợ giám sát sinh trắc học 30 FPS, cảnh báo giọng nói tiếng Việt tức thời, bộ đệm ngoại tuyến và Dashboard phân tích đám mây. |
| **Kỹ thuật (Technical)** | Tích hợp thành công `FastAPI + MediaPipe + PyTorch MobileNetV3` với 6 dịch vụ AWS Serverless (`DynamoDB, Lambda, IAM, API Gateway, S3, CloudFront, CloudWatch`). |
| **Vận hành (Operations)** | Bộ giám sát Edge Watchdog, CloudWatch Log Groups & Alarms, khôi phục mật khẩu Gmail SMTP OTP và chi phí vận hành tối ưu `~$2.60/tháng`. |
| **Khả năng Mở rộng (Scalability)** | Kiến trúc Serverless phi trạng thái (Stateless) sẵn sàng mở rộng từ quy mô thử nghiệm cá nhân lên hàng ngàn phương tiện đội xe mà không cần quản lý máy chủ thủ công. |
