---
title: "Điều kiện tiên quyết"
date: 2026-11-29
weight: 1
chapter: false
---

# ĐIỀU KIỆN TIÊN QUYẾT – HỆ THỐNG GIÁM SÁT BUỒN NGỦ TÀI XẾ BẰNG AI EDGE

## 1. Tổng quan dự án

Edge Driver Drowsiness Monitoring là hệ thống ứng dụng trí tuệ nhân tạo (AI) và thị giác máy tính để phát hiện tình trạng buồn ngủ, ngủ gật, ngáp và mất tập trung của tài xế theo thời gian thực.

Hệ thống được thiết kế với hai luồng xử lý độc lập:

- **Luồng 1 – Local Edge AI:** Xử lý hình ảnh trực tiếp từ Webcam trên Laptop, nhận diện hành vi của tài xế và phát cảnh báo âm thanh ngay tại loa thiết bị.
- **Luồng 2 – AWS Serverless Cloud:** Tiếp nhận metadata sự kiện từ thiết bị Edge, lưu trữ dữ liệu giám sát và cung cấp giao diện Web Dashboard để xem lại lịch sử và thống kê.

Ứng dụng Edge vẫn có thể tiếp tục nhận diện và phát cảnh báo tại chỗ ngay cả khi mất kết nối Internet. Khi kết nối mạng được khôi phục, các sự kiện đang chờ sẽ tự động được đồng bộ lên AWS.

Để bảo vệ quyền riêng tư, hệ thống chỉ gửi metadata của sự kiện lên Cloud, không truyền video liên tục hoặc hình ảnh khuôn mặt của tài xế.

## 2. Luồng 1 – Môi trường xử lý Local Edge AI

### 2.1. GitHub Repository và cấu trúc mã nguồn

Toàn bộ mã nguồn và trọng số mô hình AI được quản lý tập trung tại GitHub Repository:

[GitHub Repository – fcaj-driver-monitoring](https://github.com/miphphuong-eng/fcaj-driver-monitoring)

Repository có dung lượng khoảng 9.15 MB, bao gồm sáu thư mục chính và các tệp hỗ trợ cài đặt, khởi chạy hệ thống.

Các thành phần chính bao gồm:

- **backend/:** Chứa FastAPI Server, Temporal Driver State Engine, các dịch vụ xác thực, chức năng gửi mã OTP qua email và đồng bộ dữ liệu với AWS.
- **models/:** Lưu trữ hai mô hình AI chạy cục bộ: MediaPipe Face Landmarker (`face_landmarker.task`) dùng để trích xuất 478 điểm mốc khuôn mặt và MobileNetV3-Small (`mobilenet_webcam.pth`) dùng để phân loại vùng mắt.
- **src/:** Chứa các thuật toán thị giác máy tính để tính toán EAR, MAR, góc đầu 3 chiều (Pitch, Yaw, Roll) và tiền xử lý vùng mắt.
- **data/:** Lưu thông số hiệu chỉnh tư thế đầu (`calibration/head_pose.json`), thông tin tài khoản và dữ liệu sự kiện ngoại tuyến (`driver_events.json`).
- **fcaj-driver-monitoring/:** Chứa mã nguồn giao diện React + Vite và các tệp âm thanh cảnh báo bằng tiếng Việt.
- **Các tệp khởi chạy:** `1_INSTALL_FIRST_TIME.bat` và `2_START_ALL_LOCAL.bat` hỗ trợ cài đặt môi trường và khởi động hệ thống tự động.

<div style="text-align: center; margin: 20px 0;">
  <img src="/NguyenMinhPhuong_Workshop/images/prerequisites-01-github-repository.png" alt="Cấu trúc GitHub Repository" style="width: 90%; max-width: 850px; border-radius: 8px;">
  <p><em>Hình 1 - Cấu trúc các thư mục chính, trọng số mô hình AI và các tệp khởi chạy trong GitHub Repository của dự án.</em></p>
</div>

### 2.2. Khởi chạy FastAPI AI Backend

Backend cục bộ được khởi chạy thông qua tệp `run_backend.bat`.

Khi thực thi, chương trình kiểm tra và giải phóng cổng 8000 nếu cần thiết, sau đó khởi động máy chủ Uvicorn FastAPI tại địa chỉ:

`http://127.0.0.1:8000`

Trong quá trình khởi động, Backend thực hiện các tác vụ sau:

1. Nạp mô hình phân loại vùng mắt MobileNetV3-Small vào bộ nhớ, sử dụng CPU hoặc CUDA nếu thiết bị hỗ trợ.
2. Nạp mô hình MediaPipe Face Landmarker để sẵn sàng nhận diện các điểm mốc khuôn mặt.
3. Khởi chạy tiến trình nền Cloud OTP Relay Worker. Tiến trình này xử lý các yêu cầu OTP từ hàng đợi `__fcaj_otp_queue__` trên AWS DynamoDB và gửi mã xác thực gồm 6 chữ số thông qua Gmail SMTP.
4. Khởi chạy AWS Offline Event Retry Queue Worker để tự động gửi lại các sự kiện đang chờ đồng bộ khi kết nối Internet được khôi phục.

Backend đóng vai trò cung cấp các dịch vụ xử lý cục bộ và đồng bộ dữ liệu cho ứng dụng Edge.

<div style="text-align: center; margin: 20px 0;">
  <img src="/NguyenMinhPhuong_Workshop/images/prerequisites-02-fastapi-backend.png" alt="Khởi chạy FastAPI Backend" style="width: 90%; max-width: 850px; border-radius: 8px;">
  <p><em>Hình 2 - Cửa sổ CMD thể hiện FastAPI Backend đã khởi chạy thành công cùng các mô hình AI và tiến trình đồng bộ nền tại cổng 8000.</em></p>
</div>

### 2.3. Tài liệu REST API cục bộ – FastAPI Swagger UI

Backend cung cấp các REST API và tích hợp giao diện tài liệu OpenAPI Swagger UI để hỗ trợ kiểm tra và thử nghiệm.

Đường dẫn truy cập:

`http://127.0.0.1:8000/docs`

Các API được chia thành ba nhóm chính:

**Nhóm AI Inference (`/api/v1/...`)**

- `POST /api/v1/inference/frame`: Nhận từng khung hình từ Webcam và trả về thông tin điểm mốc khuôn mặt, EAR, MAR, góc đầu, trạng thái phát hiện kính râm và trạng thái hiện tại của tài xế.
- `POST /api/v1/head-pose/calibration/start`: Bắt đầu quá trình hiệu chỉnh góc đầu để xác định tư thế nhìn thẳng bình thường của tài xế.
- `GET /api/v1/models`: Kiểm tra trạng thái tải các mô hình AI.

**Nhóm Authentication & Profile (`/api/v1/auth/...`)**

- Xử lý đăng ký và đăng nhập tài khoản.
- Hỗ trợ cập nhật thông tin hồ sơ và khôi phục mật khẩu.
- Xử lý xác thực email thông qua mã OTP gồm 6 chữ số được gửi bằng Gmail SMTP.

**Nhóm Driver Event Telemetry (`/events`)**

- Tiếp nhận các sự kiện giám sát tài xế.
- Lưu metadata sự kiện vào bộ đệm cục bộ.
- Chuyển tiếp dữ liệu lên AWS API Gateway khi có kết nối Internet.

Swagger UI giúp lập trình viên xem danh sách API, kiểm tra tham số đầu vào và thử nghiệm kết quả phản hồi trong quá trình phát triển.

<div style="text-align: center; margin: 20px 0;">
  <img src="/NguyenMinhPhuong_Workshop/images/prerequisites-03-fastapi-swagger-ui.png" alt="FastAPI Swagger UI" style="width: 90%; max-width: 850px; border-radius: 8px;">
  <p><em>Hình 3 - Giao diện FastAPI Swagger UI hiển thị các REST API được sử dụng trong hệ thống Local Edge AI.</em></p>
</div>

### 2.4. Giao diện Edge Monitor và cảnh báo âm thanh thời gian thực

FCAJ Edge Monitor là giao diện chính phục vụ việc theo dõi tình trạng tài xế theo thời gian thực.

Ứng dụng tiếp nhận hình ảnh từ Webcam với tốc độ camera 30 FPS và thực hiện khoảng 5 chu kỳ suy luận AI mỗi giây.

Giao diện hiển thị bốn nhóm chỉ số giám sát chính:

**1. Eye Aspect Ratio (EAR) – Tỷ lệ mở mắt**

EAR được sử dụng để đo mức độ mở hoặc nhắm của mắt tài xế.

- Hệ thống theo dõi riêng trạng thái mắt trái và mắt phải.
- Khi cả hai mắt nhắm với EAR nhỏ hơn 0.195 trong ít nhất 1.4 giây, hệ thống kích hoạt cảnh báo buồn ngủ.
- Âm thanh cảnh báo được ngắt ngay khi tài xế mở mắt trở lại.

**2. Mouth Aspect Ratio (MAR) – Tỷ lệ mở miệng**

MAR được sử dụng để đo độ mở miệng nhằm phát hiện hành vi ngáp.

- Hệ thống xác định sự kiện ngáp khi MAR đạt từ 0.50 trở lên và duy trì ít nhất 0.70 giây.
- Thuật toán bù trừ chuyển động xương hàm giúp giảm tình trạng nhận diện nhầm do các chuyển động đầu thông thường.

**3. Head Pose và Gaze Direction – Góc đầu và hướng nhìn**

Hệ thống theo dõi hướng và tư thế đầu của tài xế theo ba chiều:

- Pitch: Góc cúi đầu hoặc ngẩng đầu.
- Yaw: Góc quay đầu sang trái hoặc phải.
- Roll: Góc nghiêng đầu.

Để hạn chế cảnh báo nhầm khi tài xế quan sát gương chiếu hậu:

- Góc quay ngang được xác định khi giá trị tuyệt đối của Yaw đạt ít nhất 19.5 độ và duy trì liên tục trong 3 giây.
- Góc cúi hoặc ngẩng đầu được xác định khi giá trị tuyệt đối của Pitch đạt ít nhất 11.5 độ trong lúc miệng đóng, với thời gian phát hiện 0.55 giây.

**4. Local Audio Alert và Edge Watchdog – Cảnh báo âm thanh và giám sát thiết bị**

Hệ thống cảnh báo tại chỗ sử dụng giọng nói tiếng Việt với các thông báo tương ứng:

- **Buồn ngủ / Ngáp:** "Cảnh báo! Bạn đang buồn ngủ, hãy tỉnh táo ngay!"
- **Mất tập trung:** "Bạn đang mất tập trung, vui lòng nhìn thẳng phía trước."
- **Lỗi thiết bị hoặc Camera:** "Cảnh báo sự cố kết nối thiết bị."

Edge Watchdog theo dõi tình trạng hoạt động của Camera và thiết bị. Âm thanh cảnh báo được phát trực tiếp qua loa Laptop, không phụ thuộc vào kết nối AWS.

<div style="text-align: center; margin: 20px 0;">
  <img src="/NguyenMinhPhuong_Workshop/images/prerequisites-04-edge-monitor.png" alt="Giao diện FCAJ Edge Monitor" style="width: 90%; max-width: 850px; border-radius: 8px;">
  <p><em>Hình 4 - Giao diện FCAJ Edge Monitor hiển thị Webcam trực tiếp, các chỉ số giám sát tài xế, trạng thái Edge Watchdog và cảnh báo giọng nói tiếng Việt.</em></p>
</div>

### 2.5. Local Event Buffer và cơ chế đồng bộ khi mất mạng

Hệ thống áp dụng nguyên tắc Privacy-by-Design nhằm bảo vệ quyền riêng tư của tài xế bằng cách không tải hình ảnh khuôn mặt hoặc video liên tục lên AWS.

Thay vào đó, mỗi khi phát hiện một hành vi vi phạm, hệ thống tạo một bản ghi JSON Metadata có dung lượng khoảng 220 bytes.

Mỗi bản ghi bao gồm:

- `id`: Mã định danh duy nhất của sự kiện.
- `timestamp`: Thời điểm xảy ra sự kiện.
- `driverId`: Mã tài xế.
- `violationType`: Loại hành vi được phát hiện.
- `severity`: Mức độ nghiêm trọng.
- `edgeIntervention`: Hành động cảnh báo được thực hiện tại Edge.
- `ear`, `mar`, `pitch`, `yaw`: Các chỉ số giám sát tại thời điểm xảy ra sự kiện.
- `synced_to_aws`: Trạng thái đồng bộ dữ liệu.

Các sự kiện được lưu tại tệp:

`data/driver_events.json`

Khi mất kết nối Internet, dữ liệu vẫn được lưu cục bộ với trạng thái `synced_to_aws: false`.

Tiến trình đồng bộ nền sẽ tự động gửi lại các sự kiện đang chờ lên AWS DynamoDB sau khi kết nối mạng được khôi phục.

Cơ chế này giúp hệ thống tiếp tục giám sát và phát cảnh báo ngay cả khi xảy ra sự cố mạng.

<div style="text-align: center; margin: 20px 0;">
  <img src="/NguyenMinhPhuong_Workshop/images/prerequisites-05-local-event-buffer.png" alt="Local Event Buffer" style="width: 90%; max-width: 850px; border-radius: 8px;">
  <p><em>Hình 5 - Tệp driver_events.json lưu trữ metadata sự kiện và trạng thái đồng bộ, không chứa hình ảnh khuôn mặt hoặc video.</em></p>
</div>

## 3. Luồng 2 – Môi trường AWS Serverless Cloud

### 3.1. Amazon DynamoDB – Cấu hình cơ sở dữ liệu sự kiện

Hạ tầng Cloud của hệ thống được triển khai tại AWS Singapore Region (`ap-southeast-1`).

Một bảng Amazon DynamoDB có tên `DriverMonitoringEvents` được tạo với chế độ On-Demand Capacity (Pay-per-request).

Bảng sử dụng khóa chính tổ hợp gồm hai thành phần:

- **Partition Key – `driver_id` (String):** Phân chia dữ liệu sự kiện theo từng tài khoản tài xế.
- **Sort Key – `timestamp` (String):** Lưu thời gian xảy ra sự kiện theo định dạng ISO 8601, cho phép truy vấn và sắp xếp dữ liệu theo thời gian.

Thiết kế này giúp hệ thống truy xuất lịch sử giám sát của từng tài xế một cách hiệu quả.

<div style="text-align: center; margin: 20px 0;">
  <img src="/NguyenMinhPhuong_Workshop/images/prerequisites-06-dynamodb-overview.png" alt="DynamoDB Table Overview" style="width: 90%; max-width: 850px; border-radius: 8px;">
  <p><em>Hình 6 - Giao diện Overview của bảng Amazon DynamoDB DriverMonitoringEvents, thể hiện Partition Key, Sort Key và trạng thái Active tại Region ap-southeast-1.</em></p>
</div>

### 3.2. Kiểm tra dữ liệu sự kiện được đồng bộ lên DynamoDB

Sau khi ứng dụng Edge phát hiện hành vi vi phạm, metadata sự kiện sẽ được gửi lên AWS và lưu trữ trong bảng `DriverMonitoringEvents`.

Thông qua chức năng Explore table items, lập trình viên có thể kiểm tra các bản ghi thực tế đã được đồng bộ từ Local Edge AI lên AWS Cloud.

Mỗi bản ghi lưu trữ các thuộc tính như:

- `driver_id`
- `timestamp`
- `event_id`
- `event_type`
- `severity`
- `edge_intervention`
- `ear`
- `mar`

Một số loại sự kiện ví dụ gồm Drowsiness, Distraction và Camera Occluded.

Đây là cách trực tiếp để xác minh quá trình truyền dữ liệu giữa thiết bị Edge và AWS Cloud.

<div style="text-align: center; margin: 20px 0;">
  <img src="/NguyenMinhPhuong_Workshop/images/prerequisites-07-dynamodb-records.png" alt="DynamoDB Event Records" style="width: 90%; max-width: 850px; border-radius: 8px;">
  <p><em>Hình 7 - Các bản ghi sự kiện giám sát tài xế thực tế được đồng bộ từ ứng dụng Local Edge AI và lưu trữ trong Amazon DynamoDB.</em></p>
</div>

### 3.3. AWS Lambda – Xử lý sự kiện Serverless

Hệ thống sử dụng hai hàm AWS Lambda độc lập với môi trường thực thi Python 3.x để xử lý việc ghi và đọc dữ liệu sự kiện.

Thiết kế này áp dụng mô hình CQRS (Command Query Responsibility Segregation), giúp tách biệt hai chức năng ghi và truy vấn dữ liệu.

**DriverEventWriter – Chức năng ghi dữ liệu**

- Tiếp nhận dữ liệu sự kiện từ API `POST /events`.
- Xử lý gói JSON Metadata.
- Ghi bản ghi vào DynamoDB.

**DriverEventReader – Chức năng đọc dữ liệu**

- Tiếp nhận yêu cầu từ API `GET /events?driver_id=...`.
- Truy vấn dữ liệu thuộc tài xế tương ứng.
- Trả về lịch sử giám sát cho Cloud Dashboard.

Việc tách hai hàm Lambda giúp hệ thống dễ bảo trì, quản lý từng chức năng độc lập và không cần duy trì máy chủ EC2 hoạt động liên tục.

<div style="text-align: center; margin: 20px 0;">
  <img src="/NguyenMinhPhuong_Workshop/images/prerequisites-08-lambda-functions.png" alt="AWS Lambda Functions" style="width: 90%; max-width: 850px; border-radius: 8px;">
  <p><em>Hình 8 - Giao diện AWS Lambda Console hiển thị hai hàm xử lý Serverless DriverEventWriter và DriverEventReader.</em></p>
</div>

### 3.4. Mã nguồn Python và quyền IAM của Lambda

Các hàm Lambda sử dụng thư viện `boto3` (AWS SDK for Python) để giao tiếp với bảng DynamoDB.

**DriverEventWriter**

Khi nhận được một sự kiện thông qua API Gateway, hàm thực hiện:

1. Đọc dữ liệu JSON đầu vào.
2. Chuyển đổi các giá trị số thực như EAR và MAR sang kiểu Decimal theo yêu cầu của DynamoDB.
3. Thực hiện lệnh `table.put_item(Item=item)`.
4. Trả về HTTP `201 Created` khi lưu dữ liệu thành công.

**DriverEventReader**

Khi Cloud Dashboard yêu cầu truy xuất lịch sử sự kiện, hàm thực hiện:

1. Nhận tham số `driver_id`.
2. Sử dụng DynamoDB `Query` với `KeyConditionExpression` để truy xuất dữ liệu của đúng tài xế.
3. Sắp xếp sự kiện theo thời gian giảm dần để ưu tiên các bản ghi mới nhất.
4. Trả về HTTP `200 OK` cùng danh sách sự kiện.

Cả hai hàm được gắn IAM Execution Role để cấp quyền truy cập DynamoDB và ghi nhật ký thực thi thông qua CloudWatch.

<div style="text-align: center; margin: 20px 0;">
  <img src="/NguyenMinhPhuong_Workshop/images/prerequisites-09-lambda-iam.png" alt="Lambda Code and IAM Role" style="width: 90%; max-width: 850px; border-radius: 8px;">
  <p><em>Hình 9 - Mã nguồn Python của Lambda và cấu hình IAM Execution Role để cấp quyền truy cập các dịch vụ AWS.</em></p>
</div>

### 3.5. Amazon API Gateway – Cấu hình REST API

Amazon API Gateway đóng vai trò là cổng giao tiếp HTTPS giữa ứng dụng Edge, giao diện Web và các hàm AWS Lambda.

API được đặt tên là `fcaj-driver-monitoring-api`.

API ID là `o0ffwvi2v5`, với Invoke URL:

`https://o0ffwvi2v5.execute-api.ap-southeast-1.amazonaws.com`

Tại tài nguyên `/events`, hệ thống cấu hình hai phương thức HTTP chính:

- `POST /events`: Tích hợp với hàm Lambda `DriverEventWriter` để tiếp nhận và lưu metadata sự kiện.
- `GET /events`: Tích hợp với hàm Lambda `DriverEventReader` để truy xuất lịch sử giám sát.

Cấu trúc này cho phép ứng dụng Edge gửi dữ liệu và Cloud Dashboard lấy lại lịch sử sự kiện thông qua một cổng API tập trung.

<div style="text-align: center; margin: 20px 0;">
  <img src="/NguyenMinhPhuong_Workshop/images/prerequisites-10-api-gateway.png" alt="API Gateway Routes" style="width: 90%; max-width: 850px; border-radius: 8px;">
  <p><em>Hình 10 - Cấu hình các tuyến API POST và GET cho tài nguyên /events trên Amazon API Gateway.</em></p>
</div>

### 3.6. Cấu hình Cross-Origin Resource Sharing (CORS)

Giao diện React của hệ thống cần giao tiếp với API Gateway từ nhiều nguồn khác nhau trong quá trình phát triển và triển khai.

Vì vậy, hệ thống cấu hình CORS để cho phép các địa chỉ sau gửi yêu cầu:

- Môi trường phát triển cục bộ: `http://localhost:5173`
- Môi trường triển khai CloudFront: `https://di8pw2yp8likv.cloudfront.net`

Các thiết lập CORS chính bao gồm:

- **Access-Control-Allow-Origin:** Chỉ định các nguồn ứng dụng được phép truy cập.
- **Access-Control-Allow-Methods:** Cho phép các phương thức GET, POST và OPTIONS.
- **Access-Control-Allow-Headers:** Cho phép các header `content-type` và `authorization`.

Cấu hình này giúp trình duyệt giao tiếp với API Gateway mà không bị chặn bởi chính sách bảo mật Same-Origin.

<div style="text-align: center; margin: 20px 0;">
  <img src="/NguyenMinhPhuong_Workshop/images/prerequisites-11-api-cors.png" alt="API Gateway CORS" style="width: 90%; max-width: 850px; border-radius: 8px;">
  <p><em>Hình 11 - Cấu hình CORS trên Amazon API Gateway để cho phép giao tiếp giữa React Localhost, CloudFront và AWS API.</em></p>
</div>

### 3.7. Amazon S3 – Lưu trữ giao diện Web tĩnh

Giao diện Frontend được xây dựng bằng React 19 + Vite và biên dịch thành các tệp tĩnh đã được tối ưu hóa bằng lệnh:

`npm run build`

Sau khi biên dịch, các tệp được tạo ra trong thư mục `dist/`, bao gồm:

- `index.html`
- `assets/`
- Các tệp âm thanh cảnh báo tiếng Việt.
- Các tài nguyên MediaPipe WASM cần thiết cho giao diện.

Toàn bộ thư mục build được tải lên Amazon S3 Bucket:

`fcaj-driver-monitoring-phuong2026`

Bucket được cấu hình Static Website Hosting và chính sách truy cập phù hợp để cho phép đọc các đối tượng cần thiết.

Cách triển khai này giúp lưu trữ giao diện Web mà không cần duy trì một máy chủ Web riêng.

<div style="text-align: center; margin: 20px 0;">
  <img src="/NguyenMinhPhuong_Workshop/images/prerequisites-12-s3-hosting.png" alt="Amazon S3 Static Hosting" style="width: 90%; max-width: 850px; border-radius: 8px;">
  <p><em>Hình 12 - Amazon S3 Bucket lưu trữ giao diện React sau khi biên dịch, bao gồm index.html và các tài nguyên tĩnh.</em></p>
</div>

### 3.8. Amazon CloudFront – Phân phối giao diện qua HTTPS

Amazon CloudFront được triển khai phía trước S3 Bucket để phân phối giao diện Web thông qua kết nối bảo mật.

Lý do quan trọng khi sử dụng CloudFront là cung cấp HTTPS. Các trình duyệt hiện đại yêu cầu môi trường bảo mật (Secure Context) để sử dụng các tính năng như truy cập Webcam thông qua `navigator.mediaDevices.getUserMedia()` và Web Audio API, ngoại trừ các môi trường cục bộ đáng tin cậy như localhost.

Cấu hình CloudFront bao gồm:

- **Distribution ID:** `E1KN2MX5SSCDN2`
- **Domain Name:** `https://di8pw2yp8likv.cloudfront.net`
- **Viewer Protocol Policy:** Redirect HTTP to HTTPS.
- **Default Root Object:** `index.html`

Nhờ đó, giao diện Web có thể được truy cập thông qua đường dẫn HTTPS trên Laptop, đồng thời sử dụng các tính năng Camera và âm thanh cục bộ được trình duyệt hỗ trợ.

<div style="text-align: center; margin: 20px 0;">
  <img src="/NguyenMinhPhuong_Workshop/images/prerequisites-13-cloudfront.png" alt="CloudFront Distribution" style="width: 90%; max-width: 850px; border-radius: 8px;">
  <p><em>Hình 13 - Cấu hình Amazon CloudFront Distribution cung cấp đường dẫn HTTPS để truy cập giao diện React được lưu trữ trên Amazon S3.</em></p>
</div>

### 3.9. Amazon CloudWatch – Giám sát nhật ký và hiệu năng

Amazon CloudWatch được sử dụng để theo dõi hoạt động của các thành phần Serverless trên AWS.

Hệ thống sử dụng hai nhóm nhật ký Lambda chính:

**/aws/lambda/DriverEventWriter**

- Ghi nhận các yêu cầu POST /events gửi từ thiết bị Edge.
- Theo dõi quá trình xử lý sự kiện và thao tác ghi dữ liệu vào DynamoDB.
- Cung cấp thông tin về thời gian thực thi, bộ nhớ sử dụng và trạng thái hoạt động.

**/aws/lambda/DriverEventReader**

- Ghi nhận các yêu cầu GET /events từ Cloud Dashboard.
- Hỗ trợ kiểm tra quá trình đọc dữ liệu và xử lý các lỗi phát sinh.
- Phục vụ việc kiểm toán và theo dõi hoạt động của hệ thống.

CloudWatch giúp lập trình viên dễ dàng theo dõi Backend, phát hiện lỗi và đánh giá hiệu năng của các hàm Lambda.

<div style="text-align: center; margin: 20px 0;">
  <img src="/NguyenMinhPhuong_Workshop/images/prerequisites-14-cloudwatch.png" alt="CloudWatch Logs" style="width: 90%; max-width: 850px; border-radius: 8px;">
  <p><em>Hình 14 - Amazon CloudWatch Logs hiển thị nhật ký thực thi của hai hàm Lambda DriverEventWriter và DriverEventReader.</em></p>
</div>

## 4. Tổng kết

Dự án kết hợp xử lý AI cục bộ với các dịch vụ AWS Serverless nhằm xây dựng hệ thống giám sát tài xế có khả năng hoạt động ổn định ngay cả khi kết nối Internet không khả dụng.

Luồng Local Edge AI đảm nhiệm việc xử lý Webcam, nhận diện hành vi tài xế và phát cảnh báo âm thanh tức thì. Trong khi đó, luồng AWS Cloud đảm nhiệm việc đồng bộ sự kiện, lưu trữ dữ liệu và cung cấp chức năng thống kê, theo dõi lịch sử.

Việc tách biệt hai luồng xử lý giúp hệ thống giảm sự phụ thuộc vào kết nối Cloud, đồng thời vẫn duy trì khả năng quản lý và phân tích sự kiện tập trung.
