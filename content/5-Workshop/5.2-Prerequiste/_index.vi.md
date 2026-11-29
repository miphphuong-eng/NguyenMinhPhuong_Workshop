
---
title: "Điều kiện tiên quyết"
date: 2026-11-29
weight: 2
chapter: false
pre: "<b> 5.2. </b>"
---

## HỆ THỐNG GIÁM SÁT TÀI XẾ BUỒN NGỦ TẠI EDGE

### 1. Tổng quan dự án

Edge Driver Drowsiness Monitoring System là ứng dụng tích hợp trí tuệ nhân tạo (AI), được thiết kế để phát hiện tình trạng buồn ngủ, ngáp và mất tập trung của tài xế theo thời gian thực bằng công nghệ thị giác máy tính (Computer Vision).

Hệ thống được thiết kế với hai luồng xử lý độc lập:

- **Flow 1 – Local Edge AI:** Xử lý trực tiếp các khung hình từ webcam trên thiết bị Edge (Laptop), nhận diện hành vi của tài xế và phát cảnh báo bằng giọng nói tiếng Việt thông qua loa laptop ngay khi phát hiện dấu hiệu bất thường.
- **Flow 2 – AWS Serverless Cloud:** Tiếp nhận metadata sự kiện từ thiết bị Edge, lưu trữ lịch sử giám sát và cung cấp Web Dashboard để xem lại các sự kiện cũng như thống kê hoạt động.

Ứng dụng Edge vẫn tiếp tục nhận diện hành vi và phát cảnh báo cục bộ ngay cả khi kết nối Internet không khả dụng. Khi kết nối được khôi phục, các sự kiện đang chờ sẽ tự động được đồng bộ lên AWS.

Tuân theo nguyên tắc Privacy-by-Design (Thiết kế ưu tiên quyền riêng tư), hệ thống chỉ gửi metadata của sự kiện lên Cloud thay vì liên tục tải hình ảnh hoặc video của tài xế lên máy chủ.

---

### 2. Flow 1 – Môi trường xử lý AI cục bộ tại Edge

#### 2.1. GitHub Repository và cấu trúc mã nguồn

Để đảm bảo khả năng triển khai gọn nhẹ và hoạt động hiệu quả trên các thiết bị Edge (Laptop), mã nguồn dự án đã được chuẩn hóa, loại bỏ các tệp môi trường ảo không cần thiết và tối ưu dung lượng repository xuống khoảng 9.15 MB.

Mã nguồn chính thức của dự án được lưu trữ tại:

[GitHub Repository – miphphuong-eng/fcaj-driver-monitoring](https://github.com/miphphuong-eng/fcaj-driver-monitoring)

Repository được tổ chức thành sáu thư mục chính cùng các tập lệnh khởi chạy hỗ trợ:

- **backend/:** Chứa FastAPI Server, Temporal Driver State Engine, dịch vụ xác thực OTP thông qua Gmail SMTP và cầu nối đồng bộ dữ liệu với AWS DynamoDB.
- **models/:** Lưu trữ hai mô hình AI chạy cục bộ: MediaPipe Face Landmarker (`face_landmarker.task`) dùng để trích xuất 478 điểm đặc trưng khuôn mặt ba chiều và MobileNetV3-Small (`mobilenet_webcam.pth`) dùng để phân loại ảnh vùng mắt đã cắt với kích thước 64x64.
- **src/:** Chứa các thuật toán Computer Vision để tính toán Eye Aspect Ratio (EAR), Mouth Aspect Ratio (MAR), tư thế đầu ba chiều (Pitch, Yaw, Roll) và thành phần tiền xử lý vùng mắt `EyeROIPreprocessorV2`.
- **data/:** Lưu trữ cấu hình hiệu chuẩn tư thế đầu của tài xế (`calibration/head_pose.json`), thông tin tài khoản và bộ đệm sự kiện ngoại tuyến (`driver_events.json`).
- **fcaj-driver-monitoring/:** Chứa mã nguồn giao diện người dùng React + Vite và các tệp âm thanh cảnh báo bằng tiếng Việt.
- **Startup scripts:** Hai tập lệnh `1_INSTALL_FIRST_TIME.bat` và `2_START_ALL_LOCAL.bat` tự động hóa quá trình cài đặt môi trường và khởi chạy cả hai luồng xử lý chỉ bằng một thao tác.

<div style="text-align: center; margin: 20px 0;">
  <img src="/NguyenMinhPhuong_Workshop/images/01-github-repository.png" alt="GitHub Repository" style="width: 90%; max-width: 850px; border-radius: 8px;">
  <p><em>Hình 1 - Sáu thư mục chính và các mô hình AI tại Edge trong GitHub Repository miphphuong-eng/fcaj-driver-monitoring.</em></p>
</div>

#### 2.2. Khởi chạy FastAPI AI Backend

Backend cục bộ được khởi chạy thông qua tập lệnh `run_backend.bat`.

Khi thực thi, tập lệnh tự động giải phóng cổng 8000 và khởi động máy chủ FastAPI sử dụng Uvicorn tại địa chỉ:

`http://127.0.0.1:8000`

Trong quá trình thực thi sự kiện `startup_event`, backend thực hiện bốn nhiệm vụ quan trọng:

1. Tải mô hình phân loại trạng thái mắt MobileNetV3-Small vào bộ nhớ bằng CPU hoặc CUDA.
2. Tải mô hình MediaPipe Face Landmarker vào RAM, chuẩn bị cho quá trình suy luận AI có độ trễ thấp (dưới 25 ms mỗi khung hình).
3. Khởi chạy tiến trình nền **Cloud OTP Relay Worker**. Worker này liên tục theo dõi hàng đợi `__fcaj_otp_queue__` trong AWS DynamoDB và gửi mã xác minh OTP gồm sáu chữ số thông qua Gmail SMTP cho người dùng truy cập ứng dụng CloudFront.
4. Khởi chạy **AWS Offline Event Retry Queue Worker**. Worker này tự động đồng bộ các sự kiện đang chờ với AWS DynamoDB khi kết nối Internet được khôi phục.

Các tiến trình nền này cho phép backend đồng thời xử lý suy luận AI cục bộ, hỗ trợ xác thực người dùng và đồng bộ dữ liệu với Cloud.

<div style="text-align: center; margin: 20px 0;">
  <img src="/NguyenMinhPhuong_Workshop/images/02-fastapi-backend.png" alt="FastAPI Backend" style="width: 90%; max-width: 850px; border-radius: 8px;">
  <p><em>Hình 2 - Command Prompt hiển thị quá trình khởi chạy thành công FastAPI AI Backend, MobileNetV3-Small, MediaPipe và các tiến trình đồng bộ nền trên cổng 8000.</em></p>
</div>

#### 2.3. Tài liệu API cục bộ – FastAPI Swagger UI

Tất cả endpoint trong Flow 1 đều tuân theo kiến trúc RESTful và được tài liệu hóa thông qua giao diện OpenAPI Swagger UI tại:

`http://127.0.0.1:8000/docs`

Hệ thống tổ chức các API thành ba nhóm chính:

**AI Inference APIs (`/api/v1/...`):**

- `POST /api/v1/inference/frame`: Tiếp nhận từng khung hình từ webcam và trả về tọa độ mắt/miệng, chỉ số EAR, MAR, góc Head Pose (Pitch, Yaw, Roll), trạng thái phát hiện kính râm (`sunglasses_detected`) và trạng thái hành vi từ DriverStateEngine.
- `POST /api/v1/head-pose/calibration/start`: Hiệu chuẩn vị trí nhìn thẳng tiêu chuẩn của tài xế (0°) tương ứng với từng tư thế ngồi.
- `GET /api/v1/models`: Kiểm tra trạng thái tải các mô hình AI.

**Authentication & Profile APIs (`/api/v1/auth/...`):**

Xử lý các chức năng đăng ký, đăng nhập (sử dụng SHA-256 để băm mật khẩu và đồng bộ với AWS DynamoDB), cập nhật hồ sơ cá nhân và khôi phục mật khẩu thông qua xác minh OTP bằng Gmail.

**Driver Events Telemetry API (`/events`):**

Ghi nhận các sự kiện vi phạm vào bộ đệm cục bộ và đồng bộ trực tiếp với AWS API Gateway.

<div style="text-align: center; margin: 20px 0;">
  <img src="/NguyenMinhPhuong_Workshop/images/03-fastapi-swagger-ui.png" alt="FastAPI Swagger UI" style="width: 90%; max-width: 850px; border-radius: 8px;">
  <p><em>Hình 3 - Giao diện FastAPI Swagger UI tại http://127.0.0.1:8000/docs hiển thị các REST API endpoint của Flow 1.</em></p>
</div>

#### 2.4. Edge Monitor theo thời gian thực và cảnh báo bằng giọng nói tiếng Việt

FCAJ Edge Monitor là giao diện điều khiển chính của Flow 1. Các khung hình từ webcam được phân tích theo thời gian thực với tần suất khoảng năm chu kỳ suy luận AI mỗi giây từ luồng camera 30 FPS.

Giao diện hiển thị bốn thành phần giám sát sinh trắc học chính:

**1. Eye Aspect Ratio (EAR) – Tỷ lệ mở mắt**

Hiển thị tỷ lệ mở mắt trung bình và trạng thái riêng của từng mắt (Trái / Phải: Mở, Mở một phần, Nhắm).

Khi cả hai mắt duy trì trạng thái nhắm (EAR < 0.195) trong ít nhất 1.4 giây, hệ thống kích hoạt cảnh báo buồn ngủ. Ngay khi tài xế mở mắt trở lại, âm thanh cảnh báo sẽ được dừng ngay lập tức (độ trễ 0 ms).

**2. Mouth Aspect Ratio (MAR) – Tỷ lệ mở miệng**

Đo mức độ mở miệng dựa trên các điểm đặc trưng vùng môi trên khuôn mặt.

Khi phát hiện hành vi ngáp (MAR >= 0.50) kéo dài ít nhất 0.70 giây, hệ thống kích hoạt cảnh báo nhắc nhở tình trạng buồn ngủ. Thuật toán bù trừ độ dịch chuyển hàm dưới cũng được áp dụng nhằm hạn chế nhận diện nhầm hành vi ngáp khi tài xế cúi đầu.

**3. Head Pose & Gaze (Pitch, Yaw, Roll) – Tư thế đầu và hướng nhìn**

Theo dõi hướng xoay đầu ba chiều của tài xế.

Để tránh cảnh báo nhầm khi tài xế thực hiện thao tác quan sát gương chiếu hậu thông thường:

- Xoay đầu theo phương ngang (|Yaw| >= 19.5°) chỉ kích hoạt cảnh báo khi trạng thái này được duy trì liên tục ít nhất 3.0 giây.
- Chuyển động đầu lên hoặc xuống (|Pitch| >= 11.5° khi miệng đóng) sử dụng ngưỡng phát hiện nhạy hơn với thời gian 0.55 giây.

**4. Local Alert Output & Edge Watchdog – Cảnh báo cục bộ và giám sát thiết bị**

Hiển thị hệ thống cảnh báo bằng giọng nói tiếng Việt với ba nhóm cảnh báo:

- **Buồn ngủ / Ngáp:** "Cảnh báo! Bạn đang buồn ngủ, hãy tỉnh táo ngay!"
- **Mất tập trung (Trái / Phải / Lên / Xuống):** "Bạn đang mất tập trung, vui lòng nhìn thẳng phía trước."
- **Sự cố thiết bị / Ngắt kết nối camera:** "Cảnh báo sự cố kết nối thiết bị."

<div style="text-align: center; margin: 20px 0;">
  <img src="/NguyenMinhPhuong_Workshop/images/04-edge-monitor-dashboard.png" alt="Edge Monitor Dashboard" style="width: 90%; max-width: 850px; border-radius: 8px;">
  <p><em>Hình 4 - Giao diện FCAJ Edge Monitor hiển thị hình ảnh webcam trực tiếp, các chỉ số giám sát khuôn mặt, trạng thái hành vi của tài xế và thông báo cảnh báo cục bộ.</em></p>
</div>

#### 2.5. Bộ đệm sự kiện cục bộ và đồng bộ ngoại tuyến

Một trong những yêu cầu quan trọng của ứng dụng Edge là duy trì khả năng giám sát khi kết nối Internet không ổn định hoặc không khả dụng.

Để đáp ứng yêu cầu này, hệ thống duy trì một bộ đệm sự kiện cục bộ được lưu tại:

`data/driver_events.json`

Khi phát hiện một hành vi vi phạm, backend sẽ ghi nhận metadata của sự kiện vào bộ nhớ cục bộ trước khi thực hiện đồng bộ với AWS.

Quy trình đồng bộ được thực hiện theo các bước sau:

1. Edge AI phát hiện hành vi của tài xế như buồn ngủ, ngáp hoặc mất tập trung.
2. Backend tạo bản ghi sự kiện bao gồm metadata liên quan và dấu thời gian (timestamp).
3. Sự kiện được lưu tạm thời vào bộ đệm JSON cục bộ.
4. Nếu có kết nối Internet, sự kiện sẽ được chuyển tiếp đến endpoint AWS API Gateway.
5. Nếu quá trình đồng bộ thất bại, sự kiện vẫn được giữ trong bộ đệm cục bộ và tự động thử gửi lại khi kết nối được khôi phục.

Cơ chế này giúp hạn chế tình trạng mất dữ liệu giám sát do các sự cố gián đoạn mạng tạm thời.

<div style="text-align: center; margin: 20px 0;">
  <img src="/NguyenMinhPhuong_Workshop/images/05-local-event-buffer.png" alt="Local Event Buffer" style="width: 90%; max-width: 850px; border-radius: 8px;">
  <p><em>Hình 5 - Bộ đệm sự kiện JSON cục bộ lưu trữ các sự kiện giám sát tài xế đang chờ được tự động đồng bộ.</em></p>
</div>

---

### 3. Flow 2 – Môi trường AWS Serverless Cloud

Flow 2 chịu trách nhiệm tiếp nhận, xử lý, lưu trữ và hiển thị dữ liệu sự kiện giám sát được tạo ra từ ứng dụng Edge.

Môi trường AWS sử dụng các dịch vụ Serverless nhằm giảm khối lượng công việc quản lý hạ tầng và đáp ứng các yêu cầu giám sát của hệ thống.

Các thành phần chính bao gồm:

- **Amazon API Gateway:** Cung cấp các REST API endpoint phục vụ giao tiếp giữa ứng dụng Edge và AWS.
- **AWS Lambda:** Xử lý các yêu cầu đầu vào và thực thi logic nghiệp vụ phía backend.
- **Amazon DynamoDB:** Lưu trữ thông tin người dùng, dữ liệu liên quan đến xác thực và bản ghi sự kiện giám sát tài xế.
- **Amazon S3:** Lưu trữ các tệp tĩnh của Web Dashboard.
- **Amazon CloudFront:** Phân phối Web Dashboard một cách an toàn và hiệu quả.
- **Amazon CloudWatch:** Thu thập log thực thi của Lambda và hỗ trợ quá trình khắc phục sự cố.

#### 3.1. Amazon DynamoDB – Cấu hình cơ sở dữ liệu

Amazon DynamoDB được sử dụng làm cơ sở dữ liệu NoSQL chính để lưu trữ dữ liệu của ứng dụng.

Cơ sở dữ liệu đáp ứng các yêu cầu sau:

- Lưu trữ thông tin tài khoản và hồ sơ người dùng.
- Quản lý các bản ghi sự kiện giám sát tài xế.
- Hỗ trợ dữ liệu liên quan đến xác thực và xử lý OTP.
- Cho phép backend truy xuất và truy vấn lịch sử giám sát.

Ứng dụng Edge chỉ gửi metadata của sự kiện thay vì video camera gốc. Điều này giúp giảm lượng dữ liệu truyền tải không cần thiết và hỗ trợ nguyên tắc Privacy-by-Design của hệ thống.

<div style="text-align: center; margin: 20px 0;">
  <img src="/NguyenMinhPhuong_Workshop/images/06-dynamodb-table-overview.png" alt="DynamoDB Table Overview" style="width: 90%; max-width: 850px; border-radius: 8px;">
  <p><em>Hình 6 - Tổng quan các bảng Amazon DynamoDB được sử dụng trong ứng dụng giám sát.</em></p>
</div>

#### 3.2. Bản ghi sự kiện giám sát tài xế

Khi ứng dụng Edge phát hiện một hành vi vi phạm, metadata của sự kiện sẽ được truyền lên AWS thông qua endpoint API Gateway.

Backend tiếp nhận và xử lý yêu cầu, sau đó lưu bản ghi tương ứng vào DynamoDB.

Thông tin của một sự kiện thường bao gồm:

- Mã định danh sự kiện (Event ID).
- Mã định danh người dùng hoặc tài xế.
- Loại sự kiện, chẳng hạn như buồn ngủ, ngáp hoặc mất tập trung.
- Thời điểm xảy ra sự kiện (Timestamp).
- Các thông tin liên quan đến quá trình phát hiện.
- Trạng thái đồng bộ và xử lý, nếu có.

Các bản ghi này là nguồn dữ liệu cho Cloud Dashboard, cho phép người dùng xem lại lịch sử giám sát mà không cần truy cập hình ảnh hoặc video camera gốc.

<div style="text-align: center; margin: 20px 0;">
  <img src="/NguyenMinhPhuong_Workshop/images/07-dynamodb-event-records.png" alt="DynamoDB Event Records" style="width: 90%; max-width: 850px; border-radius: 8px;">
  <p><em>Hình 7 - Các bản ghi sự kiện giám sát tài xế được lưu trữ trong Amazon DynamoDB.</em></p>
</div>

#### 3.3. AWS Lambda – Các hàm xử lý Serverless Backend

AWS Lambda cung cấp môi trường thực thi Serverless để xử lý các yêu cầu API đầu vào.

Thay vì phải duy trì một máy chủ backend hoạt động liên tục trên Cloud, các hàm Lambda được kích hoạt khi có yêu cầu được gửi đến thông qua API Gateway.

Các hàm này chịu trách nhiệm xử lý những hoạt động của ứng dụng như:

- Tiếp nhận và xử lý các sự kiện giám sát tài xế.
- Đọc và ghi dữ liệu ứng dụng vào DynamoDB.
- Xử lý xác thực người dùng và các yêu cầu liên quan.
- Hỗ trợ quy trình xử lý OTP và đồng bộ dữ liệu.

Kiến trúc này cho phép backend trên Cloud thực thi theo nhu cầu mà không yêu cầu người dùng quản lý hạ tầng máy chủ.

<div style="text-align: center; margin: 20px 0;">
  <img src="/NguyenMinhPhuong_Workshop/images/08-aws-lambda-functions.png" alt="AWS Lambda Functions" style="width: 90%; max-width: 850px; border-radius: 8px;">
  <p><em>Hình 8 - Giao diện AWS Lambda hiển thị các hàm Serverless được cấu hình cho ứng dụng.</em></p>
</div>

#### 3.4. Lambda Execution Role và quyền IAM

Mỗi hàm Lambda cần một IAM Execution Role phù hợp để truy cập các dịch vụ AWS khác.

Execution Role tuân theo nguyên tắc Least Privilege (Đặc quyền tối thiểu), chỉ cấp những quyền cần thiết cho chức năng tương ứng.

Tùy theo nhiệm vụ của từng hàm, các quyền có thể bao gồm:

- Truy cập các bảng DynamoDB cụ thể.
- Đọc hoặc ghi những bản ghi dữ liệu cần thiết.
- Ghi log thực thi vào Amazon CloudWatch.
- Truy cập các tài nguyên AWS khác theo yêu cầu.

Việc phân tách quyền thực thi giúp cải thiện tính bảo mật và khả năng quản lý của kiến trúc Serverless.

<div style="text-align: center; margin: 20px 0;">
  <img src="/NguyenMinhPhuong_Workshop/images/09-lambda-code-iam-role.png" alt="Lambda IAM Role" style="width: 90%; max-width: 850px; border-radius: 8px;">
  <p><em>Hình 9 - Cấu hình IAM Execution Role được liên kết với các hàm AWS Lambda.</em></p>
</div>

#### 3.5. Amazon API Gateway – Các REST API Routes

Amazon API Gateway đóng vai trò là điểm giao tiếp đầu vào giữa ứng dụng Edge và backend trên AWS Cloud.

Dịch vụ này cung cấp các HTTP endpoint cho phép FastAPI backend cục bộ truyền tải sự kiện giám sát và thực hiện những thao tác được hỗ trợ trong ứng dụng.

Các API route kết nối những yêu cầu đầu vào với Lambda integration tương ứng.

Các chức năng chính bao gồm:

- Tiếp nhận HTTP request từ ứng dụng Edge.
- Điều hướng request đến các hàm Lambda phù hợp.
- Trả kết quả xử lý về cho bên gọi API.
- Cung cấp một điểm truy cập API tập trung cho ứng dụng Cloud.

<div style="text-align: center; margin: 20px 0;">
  <img src="/NguyenMinhPhuong_Workshop/images/10-api-gateway-routes.png" alt="API Gateway Routes" style="width: 90%; max-width: 850px; border-radius: 8px;">
  <p><em>Hình 10 - Amazon API Gateway hiển thị các REST API route đã cấu hình và những Lambda integration tương ứng.</em></p>
</div>

#### 3.6. Cấu hình CORS cho API Gateway

Cross-Origin Resource Sharing (CORS) được cấu hình để cho phép Web Dashboard được lưu trữ tại một origin khác giao tiếp với các endpoint API Gateway.

Cấu hình xác định các origin được phép truy cập, HTTP method và request header cần thiết cho ứng dụng frontend.

Việc cấu hình CORS phù hợp giúp trình duyệt cho phép các yêu cầu cross-origin hợp lệ, đồng thời hạn chế những truy cập không cần thiết từ các origin chưa được phê duyệt.

<div style="text-align: center; margin: 20px 0;">
  <img src="/NguyenMinhPhuong_Workshop/images/11-api-gateway-cors.png" alt="API Gateway CORS" style="width: 90%; max-width: 850px; border-radius: 8px;">
  <p><em>Hình 11 - Cấu hình CORS trên API Gateway phục vụ giao tiếp giữa Web Dashboard và các API backend.</em></p>
</div>

#### 3.7. Amazon S3 – Lưu trữ Static Website

Amazon S3 được sử dụng để lưu trữ bản build frontend tĩnh của Cloud Web Dashboard.

Sau khi ứng dụng React + Vite được build, các tệp HTML, CSS, JavaScript và tài nguyên hỗ trợ được tạo ra sẽ được tải lên S3 bucket.

Bucket đóng vai trò là origin lưu trữ nội dung website tĩnh, sau đó nội dung được phân phối đến người dùng thông qua lớp phân phối Cloud.

Phương pháp này giúp tách biệt môi trường lưu trữ frontend với hạ tầng xử lý API backend.

<div style="text-align: center; margin: 20px 0;">
  <img src="/NguyenMinhPhuong_Workshop/images/12-s3-static-hosting.png" alt="S3 Static Hosting" style="width: 90%; max-width: 850px; border-radius: 8px;">
  <p><em>Hình 12 - Amazon S3 bucket được cấu hình để lưu trữ các tệp frontend tĩnh của Web Dashboard giám sát.</em></p>
</div>

#### 3.8. Amazon CloudFront – Phân phối Web Dashboard

Amazon CloudFront được cấu hình để phân phối nội dung Web Dashboard tĩnh được lưu trữ trong Amazon S3.

CloudFront cung cấp một distribution endpoint mà người dùng có thể truy cập thông qua trình duyệt web.

Các lợi ích chính bao gồm:

- Phân phối tài nguyên frontend tĩnh thông qua các CloudFront Edge Location.
- Giảm mức độ tiếp xúc trực tiếp của S3 website origin.
- Cải thiện hiệu suất phân phối nội dung.
- Cung cấp khả năng truy cập Web Dashboard thông qua HTTPS.

Cloud Dashboard cho phép người dùng truy cập thông tin giám sát và xem lại lịch sử sự kiện của tài xế thông qua một giao diện tập trung.

<div style="text-align: center; margin: 20px 0;">
  <img src="/NguyenMinhPhuong_Workshop/images/13-cloudfront-distribution.png" alt="CloudFront Distribution" style="width: 90%; max-width: 850px; border-radius: 8px;">
  <p><em>Hình 13 - Amazon CloudFront Distribution được cấu hình để phân phối Cloud Web Dashboard.</em></p>
</div>

#### 3.9. Amazon CloudWatch – Giám sát và khắc phục sự cố

Amazon CloudWatch được sử dụng để giám sát quá trình thực thi các hàm AWS Lambda và thu thập application log.

Các log giúp nhà phát triển điều tra những vấn đề phát sinh trong quá trình xử lý backend và xác minh liệu các yêu cầu API đầu vào có được xử lý thành công hay không.

Quá trình giám sát hỗ trợ:

- Kiểm tra log thực thi của Lambda.
- Xác định các ngoại lệ trong thời gian chạy và lỗi xử lý.
- Kiểm tra quá trình tiếp nhận request và hành vi đồng bộ dữ liệu.
- Khắc phục sự cố giữa API Gateway, Lambda và DynamoDB.

CloudWatch cung cấp khả năng quan sát hoạt động của môi trường AWS và hỗ trợ duy trì độ tin cậy của backend Serverless.

<div style="text-align: center; margin: 20px 0;">
  <img src="/NguyenMinhPhuong_Workshop/images/14-cloudwatch-logs.png" alt="CloudWatch Logs" style="width: 90%; max-width: 850px; border-radius: 8px;">
  <p><em>Hình 14 - Amazon CloudWatch Logs hiển thị các bản ghi thực thi từ các hàm DriverEventWriter và DriverEventReader Lambda.</em></p>
</div>

---

### 4. Kết luận

Dự án kết hợp khả năng xử lý AI cục bộ với các dịch vụ AWS Serverless để xây dựng hệ thống giám sát tài xế có thể hoạt động ổn định ngay cả khi kết nối Internet không khả dụng.

Luồng Local Edge AI đảm nhiệm việc xử lý webcam, nhận diện hành vi tài xế và phát cảnh báo âm thanh ngay lập tức. Trong khi đó, luồng AWS Cloud quản lý quá trình đồng bộ sự kiện, lưu trữ dữ liệu, giám sát tập trung và thống kê.

Việc tách biệt hai luồng xử lý giúp giảm sự phụ thuộc của hệ thống vào kết nối Cloud, đồng thời vẫn duy trì khả năng quản lý và phân tích sự kiện tập trung.

---

### 5. Các điều kiện tiên quyết và yêu cầu

Trước khi chạy dự án, cần chuẩn bị các tài nguyên và cấu hình sau:

**Môi trường Local Edge:**

- Laptop Windows hoặc máy tính tương thích.
- Webcam hoặc camera tích hợp trên laptop.
- Môi trường Python tương thích với các thư viện phụ thuộc của dự án.
- Node.js và npm để chạy frontend React + Vite.
- Các tệp mô hình AI cần thiết, bao gồm MediaPipe Face Landmarker và MobileNetV3-Small.
- Kết nối Internet để cài đặt ban đầu và đồng bộ dữ liệu với AWS.
- Cấu hình Gmail SMTP phục vụ việc gửi mã OTP.

**Môi trường AWS Cloud:**

- Một tài khoản AWS đang hoạt động.
- Các bảng Amazon DynamoDB được cấu hình để lưu trữ dữ liệu ứng dụng.
- Các hàm AWS Lambda và IAM Execution Role tương ứng.
- Amazon API Gateway REST API cùng các route cần thiết.
- Cấu hình CORS phù hợp cho API Gateway.
- Amazon S3 bucket để lưu trữ frontend tĩnh.
- Amazon CloudFront Distribution.
- Các nhóm log Amazon CloudWatch phục vụ giám sát Lambda.

**Các yêu cầu về bảo mật:**

- Cấu hình quyền IAM theo nguyên tắc Least Privilege.
- Bảo vệ thông tin xác thực AWS và cấu hình SMTP.
- Không commit thông tin đăng nhập nhạy cảm hoặc các tệp môi trường lên GitHub.
- Sử dụng HTTPS cho các dịch vụ Cloud được công khai.
- Chỉ truyền metadata sự kiện thay vì liên tục tải video camera lên Cloud.

Sau khi hoàn tất các điều kiện và cấu hình trên, ứng dụng Edge và môi trường AWS Cloud đã sẵn sàng cho các giai đoạn triển khai và kiểm thử hệ thống tiếp theo.
