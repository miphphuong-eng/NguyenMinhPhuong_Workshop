---
title: "5.2. Điều kiện tiên quyết"
date: 2026-11-29
weight: 2
chapter: false
---

---
title: "Điều kiện tiên quyết"
date: 2026-11-29
weight: 2
chapter: false
pre: "<b> 5.2. </b>"
---

# 5.2. ĐIỀU KIỆN TIÊN QUYẾT

## EDGE DRIVER DROWSINESS MONITORING SYSTEM

### 1. Tổng quan dự án

Edge Driver Drowsiness Monitoring System là hệ thống ứng dụng trí tuệ nhân tạo (AI) và thị giác máy tính nhằm phát hiện tình trạng buồn ngủ, ngáp và mất tập trung của tài xế trong thời gian thực.

Hệ thống được thiết kế với hai luồng xử lý độc lập:

- **Flow 1 – Local Edge AI:** Xử lý trực tiếp hình ảnh từ webcam trên thiết bị Edge (Laptop), nhận diện hành vi của tài xế và phát cảnh báo bằng giọng nói tiếng Việt thông qua loa máy tính.
- **Flow 2 – AWS Serverless Cloud:** Tiếp nhận dữ liệu sự kiện từ thiết bị Edge, lưu trữ lịch sử giám sát và cung cấp Web Dashboard để người dùng theo dõi lịch sử sự kiện và thống kê.

Ứng dụng Edge vẫn tiếp tục nhận diện hành vi và phát cảnh báo ngay cả khi mất kết nối Internet. Khi kết nối được khôi phục, các sự kiện đang chờ sẽ tự động được đồng bộ lên AWS.

Tuân theo nguyên tắc Privacy-by-Design, hệ thống chỉ gửi metadata của các sự kiện lên Cloud thay vì liên tục tải hình ảnh hoặc video của tài xế lên máy chủ.

---

### 2. Flow 1 – Môi trường xử lý AI cục bộ (Local Edge AI)

#### 2.1. GitHub Repository và cấu trúc mã nguồn

Để đảm bảo ứng dụng có dung lượng nhẹ và hoạt động hiệu quả trên các thiết bị Edge (Laptop), mã nguồn dự án đã được chuẩn hóa, loại bỏ các tệp môi trường ảo không cần thiết và tối ưu dung lượng repository xuống khoảng 9.15 MB.

Mã nguồn chính thức của dự án được lưu trữ tại:

[GitHub Repository – miphphuong-eng/fcaj-driver-monitoring](https://github.com/miphphuong-eng/fcaj-driver-monitoring)

Repository được tổ chức thành sáu thư mục chính cùng các tập lệnh khởi chạy hỗ trợ:

- **backend/:** Chứa FastAPI Server, Temporal Driver State Engine, dịch vụ xác thực OTP qua Gmail SMTP và thành phần đồng bộ dữ liệu với AWS DynamoDB.
- **models/:** Lưu trữ hai mô hình AI chạy cục bộ: MediaPipe Face Landmarker (`face_landmarker.task`) để trích xuất 478 điểm mốc khuôn mặt 3D và MobileNetV3-Small (`mobilenet_webcam.pth`) để phân loại ảnh vùng mắt đã được cắt về kích thước 64x64.
- **src/:** Chứa các thuật toán thị giác máy tính để tính toán Eye Aspect Ratio (EAR), Mouth Aspect Ratio (MAR), Head Pose ba chiều (Pitch, Yaw, Roll) và thành phần tiền xử lý vùng mắt `EyeROIPreprocessorV2`.
- **data/:** Lưu trữ thông tin hiệu chuẩn tư thế đầu của tài xế (`calibration/head_pose.json`), thông tin tài khoản và bộ đệm sự kiện ngoại tuyến (`driver_events.json`).
- **fcaj-driver-monitoring/:** Chứa mã nguồn giao diện người dùng React + Vite và các tệp âm thanh cảnh báo bằng tiếng Việt.
- **Startup scripts:** Hai tập lệnh `1_INSTALL_FIRST_TIME.bat` và `2_START_ALL_LOCAL.bat` hỗ trợ tự động cài đặt môi trường và khởi chạy các thành phần cần thiết chỉ bằng một lần nhấn.

![GitHub Repository]({{< relURL "images/01-github-repository.png" >}})

*Hình 1 – Cấu trúc sáu thư mục chính và các mô hình AI cục bộ trong GitHub Repository miphphuong-eng/fcaj-driver-monitoring.*

#### 2.2. Khởi chạy FastAPI AI Backend

Backend cục bộ được khởi chạy thông qua tập lệnh `run_backend.bat`.

Khi thực thi, tập lệnh tự động giải phóng cổng 8000 nếu đang được sử dụng và khởi chạy Uvicorn FastAPI Server tại địa chỉ:

`http://127.0.0.1:8000`

Trong quá trình thực thi sự kiện `startup_event`, backend thực hiện bốn nhiệm vụ quan trọng:

1. Nạp mô hình phân loại vùng mắt MobileNetV3-Small vào bộ nhớ bằng CPU hoặc CUDA.
2. Nạp mô hình MediaPipe Face Landmarker vào RAM, chuẩn bị cho quá trình suy luận AI với độ trễ thấp (dưới 25 ms mỗi frame).
3. Khởi chạy tiến trình nền **Cloud OTP Relay Worker**. Worker này liên tục theo dõi hàng đợi `__fcaj_otp_queue__` trong AWS DynamoDB và gửi mã xác thực OTP gồm sáu chữ số thông qua Gmail SMTP đến người dùng truy cập ứng dụng CloudFront.
4. Khởi chạy **AWS Offline Event Retry Queue Worker**. Worker này tự động đồng bộ các sự kiện đang chờ lên AWS DynamoDB khi kết nối Internet được khôi phục.

Các tiến trình nền này giúp backend đồng thời xử lý suy luận AI cục bộ, hỗ trợ xác thực người dùng và đồng bộ dữ liệu với Cloud.

![FastAPI Backend]({{< relURL "images/02-fastapi-backend.png" >}})

*Hình 2 – Cửa sổ Command Prompt hiển thị quá trình khởi chạy thành công FastAPI AI Backend, MobileNetV3-Small, MediaPipe và các tiến trình đồng bộ dữ liệu trên cổng 8000.*

#### 2.3. Tài liệu API cục bộ – FastAPI Swagger UI

Tất cả các endpoint trong Flow 1 được xây dựng theo kiến trúc RESTful và được tài liệu hóa thông qua giao diện OpenAPI Swagger UI tại địa chỉ:

`http://127.0.0.1:8000/docs`

Hệ thống tổ chức các API thành ba nhóm chính:

**AI Inference APIs (`/api/v1/...`):**

- `POST /api/v1/inference/frame`: Tiếp nhận từng frame hình ảnh từ webcam và trả về tọa độ mắt/miệng, EAR, MAR, các góc Head Pose (Pitch, Yaw, Roll), trạng thái phát hiện kính râm (`sunglasses_detected`) và trạng thái hành vi được xử lý bởi DriverStateEngine.
- `POST /api/v1/head-pose/calibration/start`: Thực hiện hiệu chuẩn tư thế nhìn thẳng tiêu chuẩn (0°) của tài xế theo từng vị trí ngồi.
- `GET /api/v1/models`: Kiểm tra trạng thái tải các mô hình AI và model checkpoint.

**Authentication & Profile APIs (`/api/v1/auth/...`):**

Xử lý các chức năng đăng ký, đăng nhập (với mật khẩu được băm bằng SHA-256 và đồng bộ với AWS DynamoDB), cập nhật hồ sơ cá nhân và khôi phục mật khẩu thông qua xác thực OTP Gmail.

**Driver Events Telemetry API (`/events`):**

Ghi nhận các sự kiện vi phạm vào bộ đệm cục bộ và đồng bộ trực tiếp dữ liệu lên AWS API Gateway.

![FastAPI Swagger UI]({{< relURL "images/03-fastapi-swagger-ui.png" >}})

*Hình 3 – Giao diện FastAPI Swagger UI tại http://127.0.0.1:8000/docs hiển thị các REST API endpoint của Flow 1.*

#### 2.4. Edge Monitor và hệ thống cảnh báo giọng nói tiếng Việt theo thời gian thực

FCAJ Edge Monitor là giao diện điều khiển chính của Flow 1. Hình ảnh từ webcam được phân tích theo thời gian thực với tốc độ khoảng năm chu kỳ suy luận AI mỗi giây từ luồng camera 30 FPS.

Giao diện hiển thị bốn thành phần giám sát sinh trắc học chính:

**1. Eye Aspect Ratio (EAR) – Tỷ lệ mở mắt**

Hiển thị tỷ lệ mở mắt trung bình và trạng thái riêng biệt của từng mắt (Trái / Phải: Open, Half-Open, Closed).

Khi cả hai mắt duy trì trạng thái nhắm (EAR < 0.195) trong ít nhất 1.4 giây, hệ thống kích hoạt cảnh báo buồn ngủ. Khi tài xế mở mắt trở lại, âm thanh cảnh báo được dừng ngay lập tức (độ trễ 0 ms).

**2. Mouth Aspect Ratio (MAR) – Tỷ lệ mở miệng**

Đo mức độ mở miệng thông qua các điểm mốc vùng môi trên khuôn mặt.

Khi phát hiện hành vi ngáp (MAR >= 0.50) kéo dài ít nhất 0.70 giây, hệ thống kích hoạt cảnh báo nhắc nhở tài xế. Ngoài ra, thuật toán bù chuyển động hàm dưới được áp dụng nhằm hạn chế nhận diện nhầm hành vi ngáp khi tài xế cúi đầu.

**3. Head Pose & Gaze (Pitch, Yaw, Roll) – Tư thế đầu và hướng nhìn**

Theo dõi hướng xoay đầu ba chiều của tài xế.

Để hạn chế cảnh báo sai khi tài xế thực hiện thao tác quan sát gương chiếu hậu thông thường, hệ thống áp dụng các ngưỡng sau:

- Xoay đầu theo phương ngang (|Yaw| >= 19.5°) chỉ kích hoạt cảnh báo khi trạng thái được duy trì liên tục ít nhất 3.0 giây.
- Chuyển động đầu hướng lên hoặc xuống (|Pitch| >= 11.5° khi miệng đóng) sử dụng ngưỡng phát hiện nhạy hơn với thời gian 0.55 giây.

**4. Local Alert Output & Edge Watchdog – Cảnh báo cục bộ và giám sát thiết bị**

Hiển thị hệ thống cảnh báo bằng giọng nói tiếng Việt với ba nhóm cảnh báo:

- **Buồn ngủ / Ngáp:** "Cảnh báo! Bạn đang buồn ngủ, hãy tỉnh táo ngay!"
- **Mất tập trung (Trái / Phải / Trên / Dưới):** "Bạn đang mất tập trung, vui lòng nhìn thẳng phía trước."
- **Lỗi thiết bị / Mất kết nối Camera:** "Cảnh báo sự cố kết nối thiết bị."

![Edge Monitor Dashboard]({{< relURL "images/04-edge-monitor-dashboard.png" >}})

*Hình 4 – Giao diện FCAJ Edge Monitor hiển thị hình ảnh webcam trực tiếp, các chỉ số giám sát khuôn mặt, trạng thái hành vi tài xế và thông báo cảnh báo cục bộ.*

#### 2.5. Local Event Buffer và cơ chế đồng bộ khi mất kết nối Internet

Một trong những yêu cầu quan trọng của ứng dụng Edge là duy trì khả năng giám sát khi kết nối Internet không ổn định hoặc bị gián đoạn.

Để đáp ứng yêu cầu này, hệ thống duy trì một bộ đệm sự kiện cục bộ được lưu tại:

`data/driver_events.json`

Khi phát hiện hành vi vi phạm, backend ghi nhận metadata của sự kiện vào bộ đệm cục bộ trước khi thực hiện đồng bộ với AWS.

Quy trình đồng bộ được thực hiện như sau:

1. Edge AI phát hiện hành vi của tài xế như buồn ngủ, ngáp hoặc mất tập trung.
2. Backend tạo bản ghi sự kiện bao gồm metadata liên quan và dấu thời gian.
3. Sự kiện được lưu tạm thời vào bộ đệm JSON cục bộ.
4. Nếu có kết nối Internet, sự kiện được gửi đến endpoint của AWS API Gateway.
5. Nếu quá trình đồng bộ thất bại, sự kiện tiếp tục được giữ trong bộ đệm và tự động thử gửi lại khi kết nối được khôi phục.

Cơ chế này giúp hạn chế tình trạng mất dữ liệu giám sát do các sự cố mạng tạm thời.

![Local Event Buffer]({{< relURL "images/05-local-event-buffer.png" >}})

*Hình 5 – Bộ đệm sự kiện JSON cục bộ lưu trữ các sự kiện giám sát tài xế đang chờ đồng bộ tự động.*

---

### 3. Flow 2 – Môi trường AWS Serverless Cloud

Flow 2 chịu trách nhiệm tiếp nhận, xử lý, lưu trữ và cung cấp dữ liệu sự kiện giám sát được tạo ra từ ứng dụng Edge.

Môi trường AWS sử dụng các dịch vụ Serverless nhằm giảm thiểu công việc quản lý hạ tầng và đáp ứng nhu cầu giám sát của hệ thống.

Các thành phần chính bao gồm:

- **Amazon API Gateway:** Cung cấp các REST API endpoint để giao tiếp giữa ứng dụng Edge và AWS.
- **AWS Lambda:** Xử lý các request đầu vào và thực thi logic nghiệp vụ phía backend.
- **Amazon DynamoDB:** Lưu trữ thông tin người dùng, dữ liệu liên quan đến xác thực và các bản ghi sự kiện giám sát tài xế.
- **Amazon S3:** Lưu trữ các tệp tĩnh của Web Dashboard.
- **Amazon CloudFront:** Phân phối nội dung Web Dashboard đến người dùng một cách hiệu quả và an toàn.
- **Amazon CloudWatch:** Thu thập log thực thi Lambda và hỗ trợ quá trình kiểm tra, xử lý lỗi.

#### 3.1. Amazon DynamoDB – Cấu hình cơ sở dữ liệu

Amazon DynamoDB được sử dụng làm cơ sở dữ liệu NoSQL chính để lưu trữ dữ liệu của ứng dụng.

Cơ sở dữ liệu đáp ứng các nhu cầu sau:

- Lưu trữ thông tin tài khoản và hồ sơ người dùng.
- Quản lý các bản ghi sự kiện giám sát tài xế.
- Hỗ trợ lưu trữ dữ liệu liên quan đến xác thực và xử lý OTP.
- Cho phép backend truy xuất và truy vấn lịch sử giám sát.

Ứng dụng Edge chỉ gửi metadata của sự kiện thay vì video hoặc hình ảnh camera gốc. Điều này giúp giảm lượng dữ liệu truyền tải không cần thiết và hỗ trợ nguyên tắc Privacy-by-Design của hệ thống.

![DynamoDB Table Overview]({{< relURL "images/06-dynamodb-table-overview.png" >}})

*Hình 6 – Tổng quan các bảng Amazon DynamoDB được sử dụng để lưu trữ dữ liệu của ứng dụng giám sát.*

#### 3.2. Driver Monitoring Event Records – Lưu trữ sự kiện giám sát

Khi ứng dụng Edge phát hiện một hành vi vi phạm, metadata của sự kiện sẽ được truyền lên AWS thông qua endpoint của API Gateway.

Backend tiếp nhận, xử lý request và lưu bản ghi tương ứng vào DynamoDB.

Thông tin của một sự kiện thường bao gồm:

- Mã định danh sự kiện (Event ID).
- Mã định danh người dùng hoặc tài xế.
- Loại sự kiện như buồn ngủ, ngáp hoặc mất tập trung.
- Thời điểm xảy ra sự kiện.
- Các thông tin liên quan đến quá trình phát hiện.
- Trạng thái đồng bộ và xử lý nếu được áp dụng.

Các bản ghi này là nguồn dữ liệu cho Cloud Dashboard, cho phép người dùng xem lại lịch sử giám sát mà không cần truy cập hình ảnh camera gốc.

![DynamoDB Event Records]({{< relURL "images/07-dynamodb-event-records.png" >}})

*Hình 7 – Các bản ghi sự kiện giám sát tài xế được lưu trữ trong Amazon DynamoDB.*

#### 3.3. AWS Lambda – Các hàm xử lý Serverless Backend

AWS Lambda cung cấp môi trường thực thi Serverless để xử lý các request API đầu vào.

Thay vì duy trì một backend server hoạt động liên tục trên Cloud, các hàm Lambda được kích hoạt khi có request được gửi đến thông qua API Gateway.

Các hàm Lambda đảm nhiệm những nghiệp vụ như:

- Tiếp nhận và xử lý các sự kiện giám sát tài xế.
- Đọc và ghi dữ liệu ứng dụng vào DynamoDB.
- Xử lý các yêu cầu xác thực người dùng và những nghiệp vụ liên quan.
- Hỗ trợ các quy trình xử lý OTP và đồng bộ dữ liệu.

Kiến trúc này cho phép backend Cloud thực thi theo yêu cầu mà không cần người dùng tự quản lý máy chủ.

![AWS Lambda Functions]({{< relURL "images/08-aws-lambda-functions.png" >}})

*Hình 8 – Giao diện AWS Lambda Console hiển thị các hàm Serverless được cấu hình cho ứng dụng.*

#### 3.4. Lambda Execution Role và IAM Permissions

Mỗi hàm Lambda cần có một IAM Execution Role phù hợp để truy cập các dịch vụ AWS khác.

Execution Role được cấu hình theo nguyên tắc Least Privilege (đặc quyền tối thiểu), chỉ cấp những quyền cần thiết cho từng chức năng tương ứng.

Tùy theo nhiệm vụ của mỗi Lambda function, các quyền có thể bao gồm:

- Truy cập những bảng DynamoDB được chỉ định.
- Đọc hoặc ghi các bản ghi dữ liệu cần thiết.
- Ghi log thực thi vào Amazon CloudWatch.
- Truy cập các tài nguyên AWS khác theo yêu cầu.

Việc phân tách quyền thực thi giúp tăng cường bảo mật và khả năng quản lý trong kiến trúc Serverless.

![Lambda IAM Role]({{< relURL "images/09-lambda-code-iam-role.png" >}})

*Hình 9 – Cấu hình IAM Execution Role được liên kết với các hàm AWS Lambda.*

#### 3.5. Amazon API Gateway – Cấu hình REST API Routes

Amazon API Gateway đóng vai trò là điểm giao tiếp giữa ứng dụng Edge và backend trên AWS Cloud.

Dịch vụ cung cấp các HTTP endpoint cho phép FastAPI backend cục bộ gửi dữ liệu sự kiện giám sát và thực hiện những thao tác được hỗ trợ trên ứng dụng.

Các API route kết nối request đầu vào với Lambda function tương ứng.

Các nhiệm vụ chính bao gồm:

- Tiếp nhận HTTP request từ ứng dụng Edge.
- Định tuyến request đến Lambda function phù hợp.
- Trả về kết quả xử lý cho thành phần gửi request.
- Cung cấp một điểm truy cập API tập trung cho ứng dụng Cloud.

![API Gateway Routes]({{< relURL "images/10-api-gateway-routes.png" >}})

*Hình 10 – Amazon API Gateway hiển thị các REST API route đã cấu hình và các Lambda integration tương ứng.*

#### 3.6. API Gateway CORS Configuration

Cross-Origin Resource Sharing (CORS) được cấu hình nhằm cho phép Web Dashboard được lưu trữ trên một origin khác có thể giao tiếp với các endpoint của API Gateway.

Cấu hình xác định các origin được phép truy cập, HTTP method và request header cần thiết cho hoạt động của frontend.

Việc cấu hình CORS phù hợp giúp trình duyệt cho phép các request cross-origin hợp lệ, đồng thời hạn chế những truy cập không được cho phép.

![API Gateway CORS]({{< relURL "images/11-api-gateway-cors.png" >}})

*Hình 11 – Cấu hình CORS trên API Gateway để hỗ trợ giao tiếp giữa Web Dashboard và các backend API.*

#### 3.7. Amazon S3 – Static Website Hosting

Amazon S3 được sử dụng để lưu trữ các tệp frontend tĩnh của Cloud Web Dashboard.

Sau khi ứng dụng React + Vite được build, các tệp HTML, CSS, JavaScript và tài nguyên liên quan sẽ được tải lên S3 bucket.

Bucket đóng vai trò là nơi lưu trữ nội dung website tĩnh để phân phối đến người dùng thông qua lớp dịch vụ Cloud distribution.

Phương pháp này giúp tách biệt môi trường hosting frontend khỏi hạ tầng xử lý API backend.

![S3 Static Hosting]({{< relURL "images/12-s3-static-hosting.png" >}})

*Hình 12 – Amazon S3 bucket được cấu hình để lưu trữ các tệp frontend tĩnh của Web Dashboard giám sát.*

#### 3.8. Amazon CloudFront – Phân phối Web Dashboard

Amazon CloudFront được cấu hình để phân phối nội dung Web Dashboard tĩnh được lưu trữ trên Amazon S3.

CloudFront cung cấp một distribution endpoint để người dùng truy cập ứng dụng thông qua trình duyệt web.

Các lợi ích chính bao gồm:

- Phân phối tài nguyên frontend thông qua các CloudFront Edge Location.
- Hạn chế việc truy cập trực tiếp vào S3 website origin.
- Cải thiện hiệu suất phân phối nội dung.
- Hỗ trợ truy cập Web Dashboard thông qua HTTPS.

Cloud Dashboard cho phép người dùng truy cập thông tin giám sát và xem lại lịch sử sự kiện của tài xế thông qua một giao diện tập trung.

![CloudFront Distribution]({{< relURL "images/13-cloudfront-distribution.png" >}})

*Hình 13 – Amazon CloudFront Distribution được cấu hình để phân phối Cloud Web Dashboard.*

#### 3.9. Amazon CloudWatch – Giám sát và xử lý sự cố

Amazon CloudWatch được sử dụng để giám sát quá trình thực thi các hàm AWS Lambda và thu thập application log.

Các log giúp nhà phát triển kiểm tra những vấn đề trong quá trình xử lý backend và xác minh các API request có được thực thi thành công hay không.

Quá trình giám sát hỗ trợ:

- Kiểm tra log thực thi của Lambda.
- Phát hiện các ngoại lệ trong runtime và lỗi xử lý.
- Kiểm tra quá trình tiếp nhận request và đồng bộ dữ liệu.
- Xử lý sự cố phát sinh giữa API Gateway, Lambda và DynamoDB.

CloudWatch cung cấp khả năng quan sát hoạt động của môi trường AWS và hỗ trợ duy trì độ tin cậy của backend Serverless.

![CloudWatch Logs]({{< relURL "images/14-cloudwatch-logs.png" >}})

*Hình 14 – Amazon CloudWatch Logs hiển thị các bản ghi thực thi từ những hàm AWS Lambda.*

---

### 4. Quy trình hoạt động tổng thể của hệ thống

Hệ thống kết hợp xử lý AI cục bộ với các dịch vụ AWS Serverless nhằm cung cấp khả năng giám sát tài xế theo thời gian thực và quản lý sự kiện tập trung.

**Quy trình xử lý tại Local Edge:**

1. Webcam trên laptop ghi nhận hình ảnh khuôn mặt tài xế.
2. MediaPipe trích xuất các điểm mốc khuôn mặt.
3. Các thuật toán thị giác máy tính tính toán EAR, MAR và Head Pose.
4. DriverStateEngine đánh giá trạng thái hành vi của tài xế.
5. Hệ thống phát cảnh báo bằng giọng nói tiếng Việt trực tiếp khi phát hiện hành vi vi phạm.
6. Metadata của sự kiện được lưu trữ cục bộ và đưa vào hàng đợi chờ đồng bộ.

**Quy trình xử lý trên AWS Cloud:**

1. Edge backend gửi metadata của các sự kiện đang chờ đến API Gateway.
2. API Gateway chuyển request đến Lambda function tương ứng.
3. Lambda kiểm tra và xử lý dữ liệu đầu vào.
4. Các bản ghi đã xử lý được lưu trữ trong DynamoDB.
5. Web Dashboard truy xuất thông tin giám sát cần thiết thông qua backend API.
6. Amazon S3 và CloudFront phân phối giao diện frontend đến người dùng.
7. CloudWatch thu thập execution log phục vụ giám sát và xử lý sự cố.

Bằng cách tách biệt quá trình xử lý AI thời gian thực với hoạt động quản lý dữ liệu trên Cloud, kiến trúc giúp duy trì khả năng giám sát cục bộ, đồng thời cung cấp khả năng lưu trữ tập trung và truy cập từ xa vào lịch sử sự kiện.

---

### 5. Các điều kiện và yêu cầu cần chuẩn bị

Trước khi triển khai dự án, cần chuẩn bị các tài nguyên và cấu hình sau:

**Môi trường Local Edge:**

- Laptop Windows hoặc máy tính tương thích.
- Webcam hoặc camera tích hợp trên laptop.
- Môi trường Python tương thích với các thư viện của dự án.
- Node.js và npm để chạy frontend React + Vite.
- Các tệp mô hình AI cần thiết, bao gồm MediaPipe Face Landmarker và MobileNetV3-Small.
- Kết nối Internet để cài đặt ban đầu và đồng bộ dữ liệu với AWS.
- Cấu hình Gmail SMTP để gửi mã xác thực OTP.

**Môi trường AWS Cloud:**

- Tài khoản AWS đang hoạt động.
- Các bảng Amazon DynamoDB phục vụ lưu trữ dữ liệu ứng dụng.
- AWS Lambda functions và IAM Execution Role tương ứng.
- Amazon API Gateway REST API và các route cần thiết.
- Cấu hình CORS phù hợp cho API Gateway.
- Amazon S3 bucket để hosting frontend tĩnh.
- Amazon CloudFront Distribution.
- Amazon CloudWatch Log Group để giám sát Lambda.

**Các lưu ý về bảo mật:**

- Cấu hình IAM permissions theo nguyên tắc Least Privilege.
- Bảo vệ AWS credentials và thông tin cấu hình SMTP.
- Không đưa thông tin đăng nhập hoặc các tệp môi trường chứa dữ liệu nhạy cảm lên GitHub.
- Sử dụng HTTPS cho các dịch vụ Cloud được truy cập công khai.
- Chỉ truyền metadata sự kiện thay vì liên tục tải video camera lên Cloud.

Sau khi hoàn tất các điều kiện trên, ứng dụng Edge và môi trường AWS Cloud đã sẵn sàng cho các giai đoạn triển khai và kiểm thử hệ thống tiếp theo.
