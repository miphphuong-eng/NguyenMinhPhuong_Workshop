
---
title: "Blog 3"
date: 2026-11-24
weight: 3
chapter: false
pre: "<b> 3.3. </b>"
---

# AMAZON EVENTBRIDGE SCHEDULER – DỊCH VỤ NHỎ NHƯNG MẠNH MẼ CHO CÁC DỰ ÁN AWS

Trong quá trình phát triển ứng dụng, có nhiều tác vụ không cần được thực thi ngay lập tức mà cần chạy tại một thời điểm cụ thể hoặc lặp lại theo những khoảng thời gian nhất định. Ví dụ như gửi lời nhắc lịch hẹn, cập nhật dữ liệu mỗi 30 phút, xóa các bản ghi hết hạn hoặc kiểm tra trạng thái hệ thống vào cuối ngày.

Nếu sử dụng một EC2 Instance để xử lý những tác vụ này, chúng ta cần duy trì máy chủ, cấu hình môi trường và tự quản lý cơ chế lập lịch. Điều này có thể gây lãng phí tài nguyên khi một tác vụ chỉ mất vài giây để hoàn thành.

Để giải quyết vấn đề này, Amazon Web Services cung cấp **Amazon EventBridge Scheduler** – một dịch vụ lập lịch theo mô hình Serverless, cho phép tự động kích hoạt các dịch vụ AWS tại những thời điểm được xác định trước mà không cần duy trì máy chủ riêng.

Trong bài viết này, chúng ta sẽ tìm hiểu cách EventBridge Scheduler hoạt động, các hình thức lập lịch, những tính năng quan trọng và cách sử dụng dịch vụ để tự động gọi AWS Lambda trong một dự án thực tế.

### 1. Amazon EventBridge Scheduler là gì?

Amazon EventBridge Scheduler là dịch vụ lập lịch được AWS quản lý, cho phép người dùng tạo và quản lý các tác vụ chạy một lần tại một thời điểm cụ thể hoặc lặp lại theo lịch trình đã xác định.

Thay vì phải viết một chương trình liên tục kiểm tra thời gian và gọi API, chúng ta chỉ cần tạo một Schedule, xác định thời gian thực thi và lựa chọn dịch vụ đích (Target). EventBridge Scheduler sẽ tự động gửi yêu cầu đến dịch vụ đó khi lịch trình được kích hoạt.

Một số dịch vụ AWS có thể được kích hoạt thông qua EventBridge Scheduler bao gồm:

- **AWS Lambda:** Thực thi mã nguồn để xử lý dữ liệu hoặc Logic nghiệp vụ.
- **Amazon ECS / AWS Fargate:** Khởi chạy Container để thực hiện các tác vụ cần nhiều tài nguyên tính toán hơn.
- **AWS Step Functions:** Khởi chạy các quy trình làm việc gồm nhiều bước xử lý.
- **Amazon SNS:** Gửi thông báo đến những người đăng ký.
- **Amazon SQS:** Đưa thông điệp vào hàng đợi để xử lý sau.
- **Amazon EventBridge Event Bus:** Phát hành sự kiện cho các thành phần khác trong hệ thống.

Với tính năng Universal Targets, EventBridge Scheduler có thể gọi hơn 6.000 API Operations trên hơn 270 dịch vụ AWS. Điều này mang lại khả năng tích hợp linh hoạt với nhiều thành phần khác nhau trong kiến trúc Cloud.

<div style="text-align: center; margin: 20px 0;">
  <img src="/NguyenMinhPhuong_Workshop/images/eventbridge-scheduler-architecture.png" alt="Kiến trúc Amazon EventBridge Scheduler" style="width: 90%; max-width: 850px; border-radius: 8px;">
  <p><em>Hình 1 - Minh họa cách Amazon EventBridge Scheduler tạo lịch trình và kích hoạt các dịch vụ đích trên AWS.</em></p>
</div>

<div style="text-align: center; margin: 20px 0;">
  <img src="/NguyenMinhPhuong_Workshop/images/evidenblog3.png"
       alt="Bằng chứng đăng tải Blog 3"
       style="width: 90%; max-width: 850px; border-radius: 8px;">
  <p><em>Hình 2 - Bằng chứng đăng tải Blog 3</em></p>
</div>

### 2. Các loại lịch trình trong EventBridge Scheduler

Một trong những tính năng hữu ích nhất của EventBridge Scheduler là hỗ trợ nhiều loại lịch trình khác nhau, cho phép lập trình viên lựa chọn phương thức phù hợp với yêu cầu của ứng dụng.

**2.1. One-time Schedule (Lịch trình một lần)**

One-time Schedule kích hoạt một tác vụ duy nhất tại ngày và giờ được xác định trước.

Ví dụ:

- Gửi lời nhắc lịch hẹn cho người dùng.
- Tự động gửi thông báo sau 24 giờ kể từ khi người dùng đăng ký.
- Kích hoạt một tác vụ vào ngày đơn hàng hết hạn.

Tùy chọn này phù hợp với những tác vụ chỉ cần thực hiện một lần thay vì lặp lại liên tục.

**2.2. Rate-based Schedule (Lịch trình theo chu kỳ)**

Rate-based Schedule thực thi các tác vụ lặp lại theo những khoảng thời gian cố định.

Ví dụ:

```text
rate(30 minutes)
```

Biểu thức này yêu cầu EventBridge Scheduler kích hoạt dịch vụ đích sau mỗi 30 phút.

Một số trường hợp sử dụng phổ biến:

- Cập nhật dữ liệu ứng dụng định kỳ.
- Kiểm tra trạng thái hệ thống.
- Tổng hợp dữ liệu theo các khoảng thời gian cố định.
- Tự động đồng bộ thông tin giữa các dịch vụ.

**2.3. Cron-based Schedule (Lịch trình theo Cron)**

Cron-based Schedule sử dụng biểu thức Cron để xác định thời gian thực thi dựa trên phút, giờ, ngày hoặc thứ trong tuần.

Ví dụ:

```text
cron(0 8 ? * MON *)
```

Biểu thức này đại diện cho thời điểm 8:00 sáng vào mỗi thứ Hai theo múi giờ được cấu hình cho Schedule.

Một tính năng hữu ích khác là hỗ trợ múi giờ địa phương. Ví dụ:

```text
Asia/Ho_Chi_Minh
```

Điều này cho phép lập trình viên thiết lập lịch trình theo giờ Việt Nam mà không cần tự chuyển đổi từng thời điểm thực thi sang UTC.

### 3. Các tính năng nổi bật của EventBridge Scheduler

EventBridge Scheduler không chỉ đơn thuần là một bộ hẹn giờ. Dịch vụ còn cung cấp các cơ chế tích hợp giúp cải thiện độ tin cậy của hệ thống và giảm chi phí vận hành.

**3.1. Không cần duy trì máy chủ (Serverless)**

Đây là một trong những lợi ích dễ nhận thấy nhất khi sử dụng EventBridge Scheduler.

Hãy tưởng tượng một ứng dụng cần thực hiện một tác vụ trong vài giây sau mỗi 30 phút. Nếu sử dụng EC2, Instance vẫn có thể phải hoạt động liên tục mặc dù phần lớn thời gian không thực hiện công việc nào.

Với EventBridge Scheduler, AWS chịu trách nhiệm quản lý hạ tầng lập lịch bên dưới. Lập trình viên chỉ cần cấu hình Schedule và Target mà không phải vận hành máy chủ riêng.

Điều này giúp:

- Giảm các công việc quản trị máy chủ.
- Không cần viết chương trình liên tục kiểm tra thời gian.
- Giảm lãng phí tài nguyên hạ tầng khi không có tác vụ.
- Dễ dàng mở rộng khi số lượng lịch trình tăng lên.

**3.2. Retry Policy – Tự động thử lại khi gọi dịch vụ thất bại**

Trong các ứng dụng thực tế, dịch vụ đích có thể tạm thời không khả dụng, gặp tình trạng giới hạn số lượng Request hoặc không thể xử lý yêu cầu.

EventBridge Scheduler hỗ trợ Retry Policy để tự động thử lại những lần gọi Target thất bại.

Một số giới hạn cấu hình quan trọng bao gồm:

- Thời gian lưu giữ tối đa đối với sự kiện chưa được xử lý có thể cấu hình lên đến 24 giờ.
- Số lần thử lại tối đa có thể cấu hình lên đến 185 lần.
- Các lần thử lại sử dụng cơ chế Exponential Backoff để tăng thời gian chờ giữa những lần thử.

Điều này giúp hệ thống có thêm cơ hội hoàn thành tác vụ khi dịch vụ đích gặp lỗi tạm thời.

**3.3. Dead-letter Queue (DLQ) – Hàng đợi lưu trữ sự kiện lỗi**

Nếu Scheduler vẫn không thể gửi sự kiện đến Target sau số lần thử lại đã cấu hình, lập trình viên có thể thiết lập một Amazon SQS Queue làm Dead-letter Queue.

Những sự kiện không thể gửi thành công sẽ được chuyển đến DLQ để phục vụ việc kiểm tra và xử lý tiếp theo.

Ví dụ, một tác vụ gửi thông báo có thể thất bại vì Lambda Function tạm thời không khả dụng. Thay vì mất dấu sự kiện, thông tin của sự kiện có thể được lưu vào DLQ để đội ngũ phát triển kiểm tra nguyên nhân và đưa ra phương án xử lý phù hợp.

**3.4. Flexible Time Window – Khoảng thời gian thực thi linh hoạt**

Hãy tưởng tượng hàng nghìn Schedule được cấu hình chạy vào lúc 12:00 AM. Nếu tất cả Request được gửi đến hệ thống đích cùng một thời điểm, hệ thống có thể gặp tình trạng tăng tải đột ngột.

Flexible Time Window cho phép AWS phân bổ các lần gọi dịch vụ trong một khoảng thời gian được cấu hình.

Ví dụ, nếu lựa chọn khoảng thời gian năm phút, Scheduler có thể kích hoạt Target trong vòng năm phút sau thời điểm đã lên lịch.

Tính năng này phù hợp với những tác vụ không yêu cầu thực thi chính xác tại một thời điểm cụ thể. Nếu tác vụ cần chạy sát thời gian đã lên lịch, có thể tắt Flexible Time Window.

**3.5. Hỗ trợ múi giờ và quản lý tập trung**

EventBridge Scheduler cho phép quản lý Schedule thông qua AWS Management Console, AWS CLI và SDK.

Người dùng cũng có thể lựa chọn múi giờ địa phương khi tạo lịch trình, chẳng hạn như `Asia/Ho_Chi_Minh`.

Đối với các dự án có nhiều tác vụ tự động, Schedule Groups có thể được sử dụng để phân loại lịch trình theo mục đích:

- `development-schedules`
- `production-schedules`
- `notification-schedules`

Việc tổ chức này giúp quản lý và theo dõi lịch trình dễ dàng hơn khi quy mô dự án phát triển.

### 4. Ví dụ thực tế: Tự động gọi AWS Lambda sau mỗi 30 phút

Hãy tưởng tượng dự án của chúng ta có một chức năng thu thập dữ liệu định kỳ. Cứ sau 30 phút, hệ thống cần gọi một Lambda Function để lấy dữ liệu mới và cập nhật cơ sở dữ liệu.

Có hai phương pháp triển khai:

**4.1. Phương pháp truyền thống: Sử dụng EC2 và Crontab**

Nếu sử dụng EC2, chúng ta cần thực hiện các công việc sau:

1. Khởi tạo EC2 Instance và cấu hình hệ điều hành.
2. Cài đặt môi trường cần thiết như Python, Node.js hoặc AWS CLI.
3. Viết Script để gọi Lambda Function.
4. Cấu hình `crontab` để thực thi Script sau mỗi 30 phút.
5. Quản lý Log, xử lý lỗi và duy trì máy chủ.
6. Gắn IAM Role cho EC2 để cấp quyền gọi Lambda.

Phương pháp này có thể hoạt động hiệu quả, nhưng yêu cầu duy trì máy chủ liên tục ngay cả khi tác vụ thực tế chỉ mất vài giây.

**4.2. Sử dụng EventBridge Scheduler**

Với EventBridge Scheduler, quy trình trở nên đơn giản hơn và có thể cấu hình trực tiếp thông qua AWS Management Console.

**Bước 1: Tạo Schedule**

Mở AWS Management Console, truy cập Amazon EventBridge và chọn Scheduler để tạo một Schedule mới.

Chọn Recurring Schedule, sau đó lựa chọn Rate-based Schedule và nhập:

```text
rate(30 minutes)
```

Nếu tác vụ cần chạy theo giờ Việt Nam, hãy chọn `Asia/Ho_Chi_Minh` trong phần cấu hình Schedule.

**Bước 2: Lựa chọn Target**

Chọn AWS Lambda làm dịch vụ đích và chỉ định Lambda Function cần được kích hoạt.

**Bước 3: Cấu hình Execution Role**

Tạo hoặc lựa chọn một IAM Execution Role cho phép EventBridge Scheduler gọi Lambda Function.

AWS có thể hỗ trợ tạo Role trong quá trình cấu hình. Tuy nhiên, lập trình viên cần kiểm tra các quyền đã được cấp và đảm bảo Role chỉ có những quyền thực sự cần thiết.

**Bước 4: Cấu hình xử lý lỗi**

Tùy theo yêu cầu của dự án, lập trình viên có thể cấu hình:

- Retry Policy để tự động thử lại khi gọi Target thất bại.
- Amazon SQS DLQ để lưu trữ các sự kiện không thể gửi thành công.
- Flexible Time Window khi tác vụ không yêu cầu thực thi chính xác tại thời điểm đã lên lịch.

Sau khi hoàn tất cấu hình, EventBridge Scheduler sẽ tự động gọi Lambda theo lịch trình đã xác định mà không cần sử dụng EC2 Instance riêng.

**4.3. Giám sát quá trình thực thi (Monitoring the Execution)**

Để xác minh hệ thống hoạt động chính xác, lập trình viên có thể sử dụng:

- **Amazon CloudWatch Metrics:** Theo dõi số lần gọi, số lần gọi thất bại và các chỉ số liên quan đến Scheduler.
- **AWS Lambda Monitor:** Kiểm tra số lần thực thi, thời gian chạy và lỗi của Lambda.
- **CloudWatch Logs:** Kiểm tra Log được tạo bởi Lambda Function và Log của Scheduler nếu đã cấu hình.
- **Amazon SQS DLQ:** Kiểm tra những sự kiện không thể gửi thành công đến dịch vụ đích.

Việc giám sát thường xuyên giúp phát hiện lỗi sớm và đảm bảo các tác vụ tự động hoạt động đúng như mong đợi.

### 5. Những điểm cần lưu ý

**5.1. Chi phí và Free Tier**

Theo trang định giá AWS, EventBridge Scheduler cung cấp tối đa 14 triệu lượt gọi miễn phí mỗi tháng. Sau khi vượt quá hạn mức sử dụng miễn phí, chi phí được tính dựa trên số lượt gọi và AWS Region đang sử dụng.

Đối với các bài thực hành sinh viên, dự án học thuật và ứng dụng có số lượng tác vụ lập lịch tương đối nhỏ, hạn mức miễn phí này rất hữu ích cho việc thử nghiệm.

Tuy nhiên, lập trình viên cần lưu ý rằng các dịch vụ đích như Lambda, ECS, SQS và CloudWatch có thể phát sinh chi phí riêng. Vì vậy, không nên mặc định toàn bộ quy trình tự động hóa đều hoàn toàn miễn phí.

**5.2. So sánh EventBridge Scheduler và EventBridge Rules**

Trước đây, nhiều lập trình viên sử dụng EventBridge Rules để tạo các tác vụ lập lịch. Tuy nhiên, hai tính năng này phục vụ những mục đích khác nhau:

- **EventBridge Scheduler:** Được thiết kế chuyên biệt cho các tác vụ lập lịch độc lập. Hỗ trợ One-time, Rate và Cron Schedule, cùng với Retry Policy, DLQ và Flexible Time Window.
- **EventBridge Rules:** Chủ yếu được thiết kế để lọc sự kiện trên Event Bus và định tuyến các sự kiện phù hợp đến Target dựa trên Event Patterns. Rules cũng hỗ trợ Scheduled Rules.

AWS khuyến nghị sử dụng EventBridge Scheduler cho các yêu cầu lập lịch mới vì dịch vụ cung cấp nhiều tính năng lập lịch chuyên biệt và khả năng mở rộng tốt hơn.

**5.3. Các thực hành tốt về bảo mật và vận hành**

- Chỉ cấp cho IAM Execution Role những quyền tối thiểu cần thiết.
- Không nên tắt Retry Policy và DLQ nếu chưa đánh giá mức độ quan trọng của tác vụ được lập lịch.
- Theo dõi CloudWatch Metrics để phát hiện các lần gọi dịch vụ thất bại.
- Xóa hoặc cấu hình tự động xóa những One-time Schedule đã hoàn thành nếu không còn sử dụng.
- Kiểm tra chi phí của cả Scheduler và những dịch vụ đích được kích hoạt.

### 6. Kết luận

Amazon EventBridge Scheduler là một dịch vụ nhỏ nhưng giải quyết được một vấn đề rất phổ biến trong quá trình phát triển ứng dụng: tự động thực thi các tác vụ theo lịch trình mà không cần duy trì máy chủ riêng.

Với khả năng tích hợp nhiều dịch vụ AWS, hỗ trợ các loại lịch trình khác nhau, Retry Policy, Dead-letter Queue và Flexible Time Window, Scheduler giúp đơn giản hóa việc triển khai các quy trình tự động hóa.

Đối với các dự án sinh viên và ứng dụng Serverless, đây là một dịch vụ đáng để tìm hiểu và áp dụng. Thay vì tự xây dựng hệ thống lập lịch từ đầu, lập trình viên có thể sử dụng dịch vụ được AWS quản lý để giảm thời gian phát triển và tập trung nhiều hơn vào Logic cốt lõi của ứng dụng.

Cảm ơn mọi người đã đọc bài viết! Nếu bạn đã từng sử dụng EventBridge Scheduler trong các dự án của mình hoặc có kinh nghiệm tối ưu hóa các tác vụ lập lịch trên AWS, hãy chia sẻ suy nghĩ và kinh nghiệm thực tế của bạn nhé!

### 7. Tài liệu tham khảo (References)

1. **AWS Documentation – Amazon EventBridge Scheduler là gì?**
   https://docs.aws.amazon.com/scheduler/latest/UserGuide/what-is-scheduler.html

2. **AWS Documentation – Các loại lịch trình trên EventBridge Scheduler**
   https://docs.aws.amazon.com/scheduler/latest/UserGuide/schedule-types.html

3. **AWS Documentation – Hướng dẫn bắt đầu với EventBridge Scheduler**
   https://docs.aws.amazon.com/scheduler/latest/UserGuide/getting-started.html

4. **AWS Documentation – Cấu hình Flexible Time Window**
   https://docs.aws.amazon.com/scheduler/latest/UserGuide/managing-schedule-flexible-time-windows.html

5. **AWS Documentation – Quản lý Schedule**
   https://docs.aws.amazon.com/scheduler/latest/UserGuide/managing-schedule.html

6. **AWS Pricing – Định giá Amazon EventBridge**
   https://aws.amazon.com/eventbridge/pricing/
