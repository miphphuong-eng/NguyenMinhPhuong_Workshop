
---
title: "Prerequisites"
date: 2026-11-29
weight: 2
chapter: false
pre: "<b> 5.2. </b>"
---

## EDGE DRIVER DROWSINESS MONITORING SYSTEM

### 1. Project Overview

The Edge Driver Drowsiness Monitoring System is an AI-powered application designed to detect driver drowsiness, yawning, and distraction in real time using computer vision.

The system consists of two independent processing flows:

- **Flow 1 – Local Edge AI:** Processes webcam frames directly on the Edge device (Laptop), detects driver behaviors, and triggers immediate Vietnamese voice alerts through the laptop speaker.
- **Flow 2 – AWS Serverless Cloud:** Receives event metadata from the Edge device, stores monitoring records, and provides a Web Dashboard for viewing event history and statistics.

The Edge application continues detecting driver behaviors and generating local alerts even when the Internet connection is unavailable. Once connectivity is restored, pending events are automatically synchronized with AWS.

Following the Privacy-by-Design principle, the system only sends event metadata to the Cloud instead of continuously uploading driver images or video footage.

---

### 2. Flow 1 – Local Edge AI Environment

#### 2.1. GitHub Repository and Source Code Structure

To ensure lightweight deployment and efficient operation on Edge devices (Laptops), the project source code has been standardized, unnecessary virtual environment files have been removed, and the repository has been optimized to approximately 9.15 MB.

The official source code is available at:

[GitHub Repository – miphphuong-eng/fcaj-driver-monitoring](https://github.com/miphphuong-eng/fcaj-driver-monitoring)

The repository is organized into six core directories and supporting startup scripts:

- **backend/:** Contains the FastAPI Server, Temporal Driver State Engine, Gmail SMTP OTP authentication service, and AWS DynamoDB synchronization bridge.
- **models/:** Stores two local AI model weights: MediaPipe Face Landmarker (`face_landmarker.task`) for extracting 478 three-dimensional facial landmarks and MobileNetV3-Small (`mobilenet_webcam.pth`) for classifying 64x64 cropped eye images.
- **src/:** Contains computer vision algorithms for calculating Eye Aspect Ratio (EAR), Mouth Aspect Ratio (MAR), three-dimensional Head Pose (Pitch, Yaw, Roll), and the `EyeROIPreprocessorV2` eye-region preprocessing component.
- **data/:** Stores driver head-pose calibration settings (`calibration/head_pose.json`), account information, and the offline event buffer (`driver_events.json`).
- **fcaj-driver-monitoring/:** Contains the React + Vite user interface source code and Vietnamese voice alert audio files.
- **Startup scripts:** `1_INSTALL_FIRST_TIME.bat` and `2_START_ALL_LOCAL.bat` automate environment installation and launch both processing flows with a single click.

<div style="text-align: center; margin: 20px 0;">
  <img src="/NguyenMinhPhuong_Workshop/images/01-github-repository.png" alt="GitHub Repository" style="width: 90%; max-width: 850px; border-radius: 8px;">
  <p><em>Figure 1 - Six core directories and Edge AI model weights in the miphphuong-eng/fcaj-driver-monitoring GitHub Repository.</em></p>
</div>

#### 2.2. Starting the FastAPI AI Backend

The local backend is started using the `run_backend.bat` script.

When executed, the script automatically releases port 8000 and starts the Uvicorn FastAPI server at:

`http://127.0.0.1:8000`

During the `startup_event`, the backend performs four important tasks:

1. Loads the MobileNetV3-Small eye classification model into memory using CPU or CUDA.
2. Loads the MediaPipe Face Landmarker model into RAM, preparing it for low-latency inference (less than 25 ms per frame).
3. Starts the **Cloud OTP Relay Worker** background process. This worker continuously monitors the `__fcaj_otp_queue__` queue in AWS DynamoDB and sends six-digit OTP verification codes through Gmail SMTP to users accessing the CloudFront application.
4. Starts the **AWS Offline Event Retry Queue Worker**. This worker automatically synchronizes pending events with AWS DynamoDB when Internet connectivity is restored.

These background processes allow the backend to handle local AI inference, authentication support, and Cloud synchronization.

<div style="text-align: center; margin: 20px 0;">
  <img src="/NguyenMinhPhuong_Workshop/images/02-fastapi-backend.png" alt="FastAPI Backend" style="width: 90%; max-width: 850px; border-radius: 8px;">
  <p><em>Figure 2 - Command Prompt showing the successful startup of the FastAPI AI Backend, MobileNetV3-Small, MediaPipe, and background synchronization processes on port 8000.</em></p>
</div>

#### 2.3. Local API Documentation – FastAPI Swagger UI

All endpoints in Flow 1 follow the RESTful architecture and are documented through the interactive OpenAPI Swagger UI at:

`http://127.0.0.1:8000/docs`

The system organizes its APIs into three main groups:

**AI Inference APIs (`/api/v1/...`):**

- `POST /api/v1/inference/frame`: Receives individual webcam frames and returns eye/mouth coordinates, EAR, MAR, Head Pose angles (Pitch, Yaw, Roll), sunglasses detection status (`sunglasses_detected`), and behavioral states from the DriverStateEngine.
- `POST /api/v1/head-pose/calibration/start`: Calibrates the driver's standard forward-looking position (0°) for each seating posture.
- `GET /api/v1/models`: Checks the loading status of AI model checkpoints.

**Authentication & Profile APIs (`/api/v1/auth/...`):**

Handle user registration, login (with SHA-256 password hashing synchronized with AWS DynamoDB), profile updates, and password recovery through Gmail OTP verification.

**Driver Events Telemetry API (`/events`):**

Records violation events in the local event buffer and synchronizes them directly with AWS API Gateway.

<div style="text-align: center; margin: 20px 0;">
  <img src="/NguyenMinhPhuong_Workshop/images/03-fastapi-swagger-ui.png" alt="FastAPI Swagger UI" style="width: 90%; max-width: 850px; border-radius: 8px;">
  <p><em>Figure 3 - FastAPI Swagger UI at http://127.0.0.1:8000/docs displaying the REST API endpoints of Flow 1.</em></p>
</div>

#### 2.4. Real-Time Edge Monitor and Vietnamese Voice Alerts

The FCAJ Edge Monitor is the main control interface of Flow 1. Webcam frames are analyzed in real time at approximately five AI inference cycles per second from a 30 FPS camera stream.

The interface displays four main biometric monitoring components:

**1. Eye Aspect Ratio (EAR)**

Displays the average eye-opening ratio and the individual status of each eye (Left / Right: Open, Half-Open, Closed).

When both eyes remain closed (EAR < 0.195) for at least 1.4 seconds, the system activates a drowsiness alert. Once the driver opens their eyes again, the audio alert is stopped immediately (0 ms delay).

**2. Mouth Aspect Ratio (MAR)**

Measures mouth opening using facial lip landmarks.

When yawning is detected (MAR >= 0.50) for at least 0.70 seconds, the system triggers a drowsiness reminder. A lower-jaw displacement compensation algorithm is also applied to prevent false yawning detection when the driver lowers their head.

**3. Head Pose & Gaze (Pitch, Yaw, Roll)**

Tracks the driver's three-dimensional head orientation.

To avoid false alerts when the driver normally checks the rear-view mirrors:

- Horizontal head rotation (|Yaw| >= 19.5°) triggers an alert only when maintained continuously for at least 3.0 seconds.
- Downward or upward head movement (|Pitch| >= 11.5° while the mouth is closed) uses a more sensitive detection threshold of 0.55 seconds.

**4. Local Alert Output & Edge Watchdog**

Displays the local Vietnamese voice alert system with three alert categories:

- **Drowsiness / Yawning:** "Cảnh báo! Bạn đang buồn ngủ, hãy tỉnh táo ngay!"
- **Distraction (Left / Right / Up / Down):** "Bạn đang mất tập trung, vui lòng nhìn thẳng phía trước."
- **Device Failure / Camera Disconnection:** "Cảnh báo sự cố kết nối thiết bị."

<div style="text-align: center; margin: 20px 0;">
  <img src="/NguyenMinhPhuong_Workshop/images/04-edge-monitor-dashboard.png" alt="Edge Monitor Dashboard" style="width: 90%; max-width: 850px; border-radius: 8px;">
  <p><em>Figure 4 - FCAJ Edge Monitor Dashboard displaying the live webcam feed, facial monitoring metrics, driver behavior status, and local voice alerts.</em></p>
</div>

#### 2.5. Local Event Buffer and Offline Synchronization

One of the important requirements of the Edge application is to maintain monitoring capabilities when the Internet connection is unstable or unavailable.

To support this requirement, the system maintains a local event buffer stored at:

`data/driver_events.json`

When a violation is detected, the backend records the event metadata locally before attempting synchronization with AWS.

The synchronization process follows these steps:

1. Edge AI detects driver behavior such as drowsiness, yawning, or distraction.
2. The backend creates an event record containing relevant metadata and a timestamp.
3. The event is temporarily stored in the local JSON buffer.
4. If an Internet connection is available, the event is forwarded to the AWS API Gateway endpoint.
5. If synchronization fails, the event remains in the local buffer and is automatically retried when connectivity is restored.

This mechanism helps prevent monitoring data loss caused by temporary network interruptions.

<div style="text-align: center; margin: 20px 0;">
  <img src="/NguyenMinhPhuong_Workshop/images/05-local-event-buffer.png" alt="Local Event Buffer" style="width: 90%; max-width: 850px; border-radius: 8px;">
  <p><em>Figure 5 - Local JSON event buffer storing driver monitoring events that are waiting for automatic synchronization.</em></p>
</div>

---

### 3. Flow 2 – AWS Serverless Cloud Environment

Flow 2 is responsible for receiving, processing, storing, and displaying monitoring event data generated by the Edge application.

The AWS environment uses Serverless services to reduce infrastructure management overhead and support the monitoring requirements of the system.

The main components include:

- **Amazon API Gateway:** Provides REST API endpoints for communication between the Edge application and AWS.
- **AWS Lambda:** Processes incoming requests and executes backend business logic.
- **Amazon DynamoDB:** Stores user information, authentication-related data, and driver monitoring event records.
- **Amazon S3:** Stores static files for the Web Dashboard.
- **Amazon CloudFront:** Distributes the Web Dashboard securely and efficiently.
- **Amazon CloudWatch:** Collects Lambda execution logs and supports troubleshooting.

#### 3.1. Amazon DynamoDB – Database Configuration

Amazon DynamoDB is used as the primary NoSQL database to store application data.

The database supports the following requirements:

- Stores user account information and profiles.
- Manages driver monitoring event records.
- Supports authentication-related and OTP processing data.
- Allows the backend to retrieve and query monitoring history.

The Edge application only sends event metadata instead of original camera footage. This reduces unnecessary data transmission and supports the system's Privacy-by-Design principle.

<div style="text-align: center; margin: 20px 0;">
  <img src="/NguyenMinhPhuong_Workshop/images/06-dynamodb-table-overview.png" alt="DynamoDB Table Overview" style="width: 90%; max-width: 850px; border-radius: 8px;">
  <p><em>Figure 6 - Overview of the Amazon DynamoDB tables used by the monitoring application.</em></p>
</div>

#### 3.2. Driver Monitoring Event Records

When the Edge application detects a violation, the event metadata is transmitted to AWS through an API Gateway endpoint.

The backend receives and processes the request, then stores the corresponding record in DynamoDB.

An event record typically includes:

- Event ID.
- User or driver identifier.
- Event type, such as drowsiness, yawning, or distraction.
- Event timestamp.
- Information related to the detection process.
- Synchronization and processing status, if applicable.

These records provide the data source for the Cloud Dashboard, allowing users to review monitoring history without accessing original camera images or video footage.

<div style="text-align: center; margin: 20px 0;">
  <img src="/NguyenMinhPhuong_Workshop/images/07-dynamodb-event-records.png" alt="DynamoDB Event Records" style="width: 90%; max-width: 850px; border-radius: 8px;">
  <p><em>Figure 7 - Driver monitoring event records stored in Amazon DynamoDB.</em></p>
</div>

#### 3.3. AWS Lambda – Serverless Backend Functions

AWS Lambda provides a Serverless execution environment for processing incoming API requests.

Instead of maintaining a continuously running backend server in the Cloud, Lambda functions are triggered when requests arrive through API Gateway.

These functions handle application operations such as:

- Receiving and processing driver monitoring events.
- Reading and writing application data to DynamoDB.
- Handling user authentication and related requests.
- Supporting OTP processing and data synchronization.

This architecture allows the Cloud backend to execute on demand without requiring users to manage server infrastructure.

<div style="text-align: center; margin: 20px 0;">
  <img src="/NguyenMinhPhuong_Workshop/images/08-aws-lambda-functions.png" alt="AWS Lambda Functions" style="width: 90%; max-width: 850px; border-radius: 8px;">
  <p><em>Figure 8 - AWS Lambda console displaying the Serverless functions configured for the application.</em></p>
</div>

#### 3.4. Lambda Execution Role and IAM Permissions

Each Lambda function requires an appropriate IAM Execution Role to access other AWS services.

The Execution Role follows the Least Privilege principle, granting only the permissions required for the corresponding function.

Depending on the responsibilities of each function, permissions may include:

- Accessing specific DynamoDB tables.
- Reading or writing required data records.
- Writing execution logs to Amazon CloudWatch.
- Accessing other AWS resources when required.

Separating execution permissions improves the security and manageability of the Serverless architecture.

<div style="text-align: center; margin: 20px 0;">
  <img src="/NguyenMinhPhuong_Workshop/images/09-lambda-code-iam-role.png" alt="Lambda IAM Role" style="width: 90%; max-width: 850px; border-radius: 8px;">
  <p><em>Figure 9 - IAM Execution Role configuration associated with AWS Lambda functions.</em></p>
</div>

#### 3.5. Amazon API Gateway – REST API Routes

Amazon API Gateway acts as the main entry point for communication between the Edge application and the AWS Cloud backend.

The service provides HTTP endpoints that allow the local FastAPI backend to transmit monitoring events and perform supported application operations.

API routes connect incoming requests to their corresponding Lambda integrations.

The main functions include:

- Receiving HTTP requests from the Edge application.
- Routing requests to appropriate Lambda functions.
- Returning processing results to API callers.
- Providing a centralized API access point for the application.

<div style="text-align: center; margin: 20px 0;">
  <img src="/NguyenMinhPhuong_Workshop/images/10-api-gateway-routes.png" alt="API Gateway Routes" style="width: 90%; max-width: 850px; border-radius: 8px;">
  <p><em>Figure 10 - Amazon API Gateway displaying configured REST API routes and their corresponding Lambda integrations.</em></p>
</div>

#### 3.6. Configuring CORS for API Gateway

Cross-Origin Resource Sharing (CORS) is configured to allow the Web Dashboard hosted at a different origin to communicate with API Gateway endpoints.

The configuration specifies the permitted origins, HTTP methods, and request headers required by the frontend application.

Proper CORS configuration allows browsers to make valid cross-origin requests while restricting unnecessary access from unapproved origins.

<div style="text-align: center; margin: 20px 0;">
  <img src="/NguyenMinhPhuong_Workshop/images/11-api-gateway-cors.png" alt="API Gateway CORS" style="width: 90%; max-width: 850px; border-radius: 8px;">
  <p><em>Figure 11 - API Gateway CORS configuration supporting communication between the Web Dashboard and backend APIs.</em></p>
</div>

#### 3.7. Amazon S3 – Static Website Hosting

Amazon S3 is used to store the static frontend build of the Cloud Web Dashboard.

After the React + Vite application is built, the generated HTML, CSS, JavaScript, and supporting assets are uploaded to an S3 bucket.

The bucket acts as the storage origin for static website content, which is then distributed to users through the Cloud distribution layer.

This approach separates frontend hosting from the API backend infrastructure.

<div style="text-align: center; margin: 20px 0;">
  <img src="/NguyenMinhPhuong_Workshop/images/12-s3-static-hosting.png" alt="S3 Static Hosting" style="width: 90%; max-width: 850px; border-radius: 8px;">
  <p><em>Figure 12 - Amazon S3 bucket configured to store static frontend files for the monitoring Web Dashboard.</em></p>
</div>

#### 3.8. Amazon CloudFront – Web Dashboard Distribution

Amazon CloudFront is configured to distribute the static Web Dashboard content stored in Amazon S3.

CloudFront provides a distribution endpoint that users can access through a web browser.

The main benefits include:

- Distributing static frontend resources through CloudFront Edge Locations.
- Reducing direct exposure of the S3 website origin.
- Improving content delivery performance.
- Providing HTTPS access to the Web Dashboard.

The Cloud Dashboard allows users to access monitoring information and review driver event history through a centralized interface.

<div style="text-align: center; margin: 20px 0;">
  <img src="/NguyenMinhPhuong_Workshop/images/13-cloudfront-distribution.png" alt="CloudFront Distribution" style="width: 90%; max-width: 850px; border-radius: 8px;">
  <p><em>Figure 13 - Amazon CloudFront Distribution configured to deliver the Cloud Web Dashboard.</em></p>
</div>

#### 3.9. Amazon CloudWatch – Monitoring and Troubleshooting

Amazon CloudWatch is used to monitor AWS Lambda execution and collect application logs.

These logs help developers investigate backend processing issues and verify whether incoming API requests have been processed successfully.

Monitoring supports the following activities:

- Checking Lambda execution logs.
- Identifying runtime exceptions and processing errors.
- Inspecting request handling and data synchronization behavior.
- Troubleshooting issues between API Gateway, Lambda, and DynamoDB.

CloudWatch provides visibility into AWS environment activities and helps maintain the reliability of the Serverless backend.

<div style="text-align: center; margin: 20px 0;">
  <img src="/NguyenMinhPhuong_Workshop/images/14-cloudwatch-logs.png" alt="CloudWatch Logs" style="width: 90%; max-width: 850px; border-radius: 8px;">
  <p><em>Figure 14 - Amazon CloudWatch Logs showing execution records from DriverEventWriter and DriverEventReader Lambda functions.</em></p>
</div>

---

### 4. Conclusion

The project combines local AI processing with AWS Serverless services to build a driver monitoring system that can operate reliably even when an Internet connection is unavailable.

The Local Edge AI flow handles webcam processing, driver behavior detection, and immediate audio alerts. Meanwhile, the AWS Cloud flow manages event synchronization, data storage, centralized monitoring, and statistics.

Separating these two processing flows reduces the system's dependency on Cloud connectivity while maintaining centralized event management and analysis.

---

### 5. Prerequisites and Requirements

Before running the project, the following resources and configurations should be prepared:

**Local Edge Environment:**

- A Windows laptop or compatible computer.
- A webcam or built-in laptop camera.
- A Python environment compatible with the project's dependencies.
- Node.js and npm for running the React + Vite frontend.
- Required AI model files, including MediaPipe Face Landmarker and MobileNetV3-Small.
- Internet connectivity for initial installation and AWS synchronization.
- Gmail SMTP configuration for sending OTP verification codes.

**AWS Cloud Environment:**

- An active AWS account.
- Amazon DynamoDB tables configured to store application data.
- AWS Lambda functions and corresponding IAM Execution Roles.
- Amazon API Gateway REST API with the required routes.
- Appropriate CORS configuration for API Gateway.
- An Amazon S3 bucket for static frontend hosting.
- An Amazon CloudFront Distribution.
- Amazon CloudWatch log groups for Lambda monitoring.

**Security Requirements:**

- Configure IAM permissions following the Least Privilege principle.
- Protect AWS credentials and SMTP configuration.
- Do not commit sensitive credentials or environment files to GitHub.
- Use HTTPS for publicly accessible Cloud services.
- Transmit event metadata instead of continuously uploading camera footage to the Cloud.

After completing these prerequisites and configurations, the Edge application and AWS Cloud environment are ready for the subsequent system deployment and testing stages.
