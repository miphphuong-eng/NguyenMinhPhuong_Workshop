---
title: "Tự đánh giá"
date: 2026-11-29
weight: 6
chapter: false
pre: "<b> 6. </b>"
---

Trong suốt 12 tuần tham gia chương trình thực tập **AWS First Cloud AI Journey (FCAJ)**, tôi đã có cơ hội quý báu để kết nối kiến thức lý thuyết tại giảng đường với quy trình thiết kế, triển khai hệ thống Điện toán đám mây (Cloud Computing) và Trí tuệ nhân tạo (Artificial Intelligence) thực tế. Xuyên suốt lộ trình thực tập, tôi đã nghiên cứu có hệ thống các nhóm dịch vụ cốt lõi của AWS (Compute, Networking, Storage, Database, Security, Serverless) và trực tiếp vận dụng vào đồ án thực tế: **FCAJ – Hệ thống Phát hiện Tài xế Buồn ngủ & Mất tập trung theo Thời gian thực (Driver Drowsiness & Distraction Detection System)**.

Trong dự án trọng tâm này, tôi đã trực tiếp thiết kế kiến trúc và lập trình hoàn chỉnh mô hình **Hybrid Edge–Cloud** gồm hai luồng xử lý phối hợp chặt chẽ:
- **Luồng 1 (Local Edge AI)**: Xây dựng máy chủ suy luận thị giác máy tính thời gian thực bằng **Python 3.12, FastAPI, OpenCV, Google MediaPipe Face Landmarker (478 điểm mốc 3D khuôn mặt) và PyTorch MobileNetV3-Small** để theo dõi tỷ lệ mở mắt (`EAR`), độ mở miệng (`MAR`) và góc nghiêng đầu 3 chiều (`3D Head Pose: Pitch, Yaw, Roll`). Tôi đã tích hợp hệ thống **cảnh báo giọng nói tiếng Việt tức thời (`< 30 ms`)**, thuật toán bù góc Pitch khi há miệng ngáp nhằm triệt tiêu cảnh báo giả, cùng cơ chế lưu bộ đệm ngoại tuyến (`data/driver_events.json`) giúp hệ thống hoạt động bền bỉ 100% ngay cả khi mất kết nối Internet.
- **Luồng 2 (AWS Serverless Cloud)**: Triển khai và kết nối **6 dịch vụ AWS cốt lõi** tại khu vực **Asia Pacific (Singapore) – `ap-southeast-1`** gồm **Amazon DynamoDB** (`DriverMonitoringEvents`), **AWS Lambda** (`DriverEventWriter` & `DriverEventReader`) đi kèm **AWS IAM Execution Role** theo nguyên tắc đặc quyền tối thiểu, **Amazon API Gateway** (`HTTP API /events` có kiểm soát CORS), **Amazon CloudWatch** (Logs, Metrics & Alarms), **Amazon S3** và **Amazon CloudFront HTTPS** để phân phối giao diện giám sát **React 19 + Vite**, đồng thời tuân thủ nghiêm ngặt nguyên tắc **Privacy-by-Design** (chỉ đồng bộ `~220–300 bytes` JSON metadata thay vì tải hình ảnh/video khuôn mặt tài xế lên Cloud).

Thông qua quá trình thực hành chuyên sâu này, tôi đã nâng cao rõ rệt năng lực **thiết kế kiến trúc AWS Serverless, tối ưu hóa mô hình AI tại biên, xây dựng RESTful API, xử lý lỗi bảo mật CORS/HTTPS, ước tính chi phí bằng AWS Pricing Calculator và viết tài liệu kỹ thuật song ngữ trên nền tảng Hugo**.

Để nhìn nhận khách quan quá trình rèn luyện trong kỳ thực tập, tôi xin tự đánh giá bản thân theo 12 tiêu chí dưới đây:

---

## 1. Bảng Tiêu chí Tự đánh giá

| STT | Tiêu chí | Mô tả & Minh chứng thực tế từ Dự án FCAJ | Tốt | Khá | Trung bình |
| :-: | :--- | :--- | :-: | :-: | :-: |
| **1** | **Kiến thức & Kỹ năng chuyên môn** | Nắm vững và kết hợp hiệu quả thị giác máy tính (`MediaPipe`, `MobileNetV3`, `EAR/MAR/Head Pose`) với 6 dịch vụ AWS Serverless (`DynamoDB`, `Lambda`, `IAM`, `API Gateway`, `S3`, `CloudFront`, `CloudWatch`) thành hệ thống hoàn chỉnh. | ✅ | ☐ | ☐ |
| **2** | **Khả năng học hỏi** | Tiếp thu nhanh kiến thức mới qua 12 tuần học (từ hạ tầng mạng VPC, bảo mật IAM đến kiến trúc Serverless hướng sự kiện) và áp dụng ngay vào bài toán thực tế. | ✅ | ☐ | ☐ |
| **3** | **Tính chủ động** | Chủ động nghiên cứu giải pháp hàng đợi đồng bộ bù khi mất mạng (`ERR-08`), thuật toán khóa góc Pitch khi ngáp và nhúng âm thanh tiếng Việt Base64 để phát cảnh báo không độ trễ trên CloudFront. | ✅ | ☐ | ☐ |
| **4** | **Tinh thần trách nhiệm** | Hoàn thành đầy đủ, đúng hạn toàn bộ 12 tuần Worklog, 3 bài Blog chuyên môn, bản Proposal, hệ thống Demo Live trên AWS và tài liệu Workshop song ngữ. | ✅ | ☐ | ☐ |
| **5** | **Tính kỷ luật** | Tuân thủ quy định chung và quy tắc bảo mật của dự án, tuy nhiên việc phân bổ thời gian giữa giai đoạn lập trình và viết tài liệu đôi lúc chưa đồng đều, cần rèn luyện kỷ luật kế hoạch chặt chẽ hơn. | ☐ | ☐ | ✅ |
| **6** | **Tinh thần cầu tiến** | Luôn lắng nghe góp ý để tinh chỉnh ngưỡng nhận diện AI (`1.4s` nhắm mắt, `0.70s` ngáp, `3.0s` quay đầu) và trải nghiệm người dùng trên Dashboard sát với thực tế lái xe. | ✅ | ☐ | ☐ |
| **7** | **Kỹ năng giao tiếp & Trình bày** | Trình bày đầy đủ sơ đồ kiến trúc 17 bước, đặc tả API và bảng tính chi phí bằng cả tiếng Việt và tiếng Anh, nhưng cần diễn đạt ngắn gọn và tự tin hơn khi thuyết trình trực tiếp. | ☐ | ✅ | ☐ |
| **8** | **Kỹ năng làm việc nhóm** | Phối hợp tích cực với các thành viên và Mentor trong cộng đồng First Cloud AI Journey để trao đổi giải pháp kỹ thuật và rà soát kiến trúc. | ✅ | ☐ | ☐ |
| **9** | **Tác phong chuyên nghiệp** | Tôn trọng đồng nghiệp, đề cao đạo đức nghề nghiệp thông qua việc bảo vệ quyền riêng tư dữ liệu khuôn mặt người dùng (**Privacy-by-Design**) và kiểm soát chi phí đám mây. | ✅ | ☐ | ☐ |
| **10** | **Kỹ năng giải quyết vấn đề** | Trực tiếp chẩn đoán và xử lý triệt để các vấn đề thực tế: yêu cầu HTTPS của trình duyệt khi mở Webcam qua CloudFront, lỗi Preflight CORS trên API Gateway, kiểu dữ liệu `Decimal` của DynamoDB và đồng bộ tài khoản hai chiều. | ✅ | ☐ | ☐ |
| **11** | **Đóng góp cho dự án / tập thể** | Xây dựng kho mã nguồn mở chuẩn hóa (`fcaj-driver-monitoring`) kèm script khởi chạy tự động 1-Click và hệ thống CloudFront hoạt động thực tế. | ✅ | ☐ | ☐ |
| **12** | **Đánh giá chung** | Hoàn thành tốt toàn bộ mục tiêu học thuật, kỹ thuật triển khai thực tế và kỹ năng nghề nghiệp của kỳ thực tập AWS First Cloud AI Journey. | ✅ | ☐ | ☐ |

---

## 2. Các Bài học Kinh nghiệm & Giá trị Đạt được

1. **Tư duy Thiết kế Kiến trúc Lai (Hybrid Edge–Cloud Architecture)**:
   Hiểu rõ bài toán đánh đổi (Trade-off) giữa độ trễ và khả năng quản lý tập trung. Việc đặt mô hình suy luận AI 30 FPS và cảnh báo giọng nói tiếng Việt tại thiết bị biên (`< 30 ms`) kết hợp với tầng lưu trữ, thống kê Serverless trên AWS giúp hệ thống vừa đảm bảo an toàn tức thời cho tài xế, vừa tiết kiệm chi phí vận hành đám mây ở mức tối ưu (**`~$2.60/tháng`**).
2. **Thực hành Bảo mật và Quyền riêng tư trên AWS (Security & Privacy-by-Design)**:
   Nắm vững cách thiết lập **IAM Execution Role** theo quyền tối thiểu, cấu hình **Amazon CloudFront HTTPS** để trình duyệt cấp quyền truy cập phần cứng Camera/Audio và thiết kế gói dữ liệu JSON Metadata không chứa hình ảnh thô.
3. **Kỹ năng Giám sát & Truy vết Lỗi Toàn trình (End-to-End Observability)**:
   Sử dụng thành thạo **Amazon CloudWatch Log Groups** (`/aws/lambda/DriverEventWriter`, `/aws/lambda/DriverEventReader`) kết hợp FastAPI Swagger UI để kiểm tra và tối ưu thời gian phản hồi của từng yêu cầu API.

---

## 3. Các Điểm Cần Cải thiện (Needs Improvement)

Dựa trên bảng tự đánh giá ở trên (đặc biệt ở tiêu chí **Tính kỷ luật / Quản lý thời gian** và **Kỹ năng giao tiếp**), tôi xác định các điểm cần tập trung cải thiện trong thời gian tới:

- **Tăng cường tính kỷ luật và quản lý thời gian làm việc**: Lập kế hoạch phân bổ thời gian đồng đều hơn giữa các giai đoạn phát triển tính năng, kiểm thử và viết tài liệu kỹ thuật, đồng thời tuân thủ nghiêm ngặt quy trình làm việc của tổ chức/doanh nghiệp.
- **Nâng cao kỹ năng giao tiếp và thuyết trình chuyên môn**: Rèn luyện khả năng trình bày các quyết định thiết kế kiến trúc Cloud và demo hệ thống một cách súc tích, mạch lạc và tự tin hơn trong cả giao tiếp hàng ngày lẫn các buổi bảo vệ chuyên môn.
- **Tự động hóa quy trình triển khai (IaC & CI/CD)**: Chuyển đổi việc cấu hình thủ công trên AWS Console sang sử dụng **AWS SAM / Terraform** và **GitHub Actions CI/CD** để chuẩn hóa quy trình phát triển phần mềm chuyên nghiệp.
