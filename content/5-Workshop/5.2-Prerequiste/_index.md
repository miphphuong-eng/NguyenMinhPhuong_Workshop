---
title: "Prerequisites"
date: 2026-11-29
weight: 1
chapter: false
---

# PREREQUISITES – AI-BASED EDGE DRIVER DROWSINESS MONITORING SYSTEM

## 1. Project Overview

The Edge Driver Drowsiness Monitoring System is an AI-powered application that uses computer vision to detect driver drowsiness, microsleep, yawning, and distraction in real time.

The system is designed with two independent processing flows:

- **Flow 1 – Local Edge AI:** Processes images directly from the Laptop Webcam, detects driver behavior, and triggers immediate audio alerts through the device speaker.
- **Flow 2 – AWS Serverless Cloud:** Receives event metadata from the Edge device, stores monitoring data, and provides a Web Dashboard for reviewing event history and statistics.

The Edge application can continue detecting driver behavior and playing local alerts even when the Internet connection is unavailable. When connectivity is restored, pending events are automatically synchronized with AWS.

To protect driver privacy, the system only sends event metadata to the Cloud instead of continuously transmitting video streams or facial images.

## 2. Flow 1 – Local Edge AI Environment

### 2.1. GitHub Repository and Source Code Structure

The project's source code and AI model weights are centrally managed in the following GitHub Repository:

[GitHub Repository – fcaj-driver-monitoring](https://github.com/miphphuong-eng/fcaj-driver-monitoring)

The repository has an approximate size of 9.15 MB and contains six main directories along with supporting files used to install and launch the system.

The main components include:

- **backend/:** Contains the FastAPI Server, Temporal Driver State Engine, authentication services, email OTP functionality, and AWS data synchronization services.
- **models/:** Stores two locally executed AI models: MediaPipe Face Landmarker (`face_landmarker.task`) for extracting 478 facial landmarks and MobileNetV3-Small (`mobilenet_webcam.pth`) for eye-region classification.
- **src/:** Contains computer vision algorithms for calculating EAR, MAR, 3D head pose (Pitch, Yaw, Roll), and eye-region preprocessing.
- **data/:** Stores head pose calibration settings (`calibration/head_pose.json`), account information, and offline event data (`driver_events.json`).
- **fcaj-driver-monitoring/:** Contains the React + Vite frontend source code and Vietnamese audio alert files.
- **Startup scripts:** `1_INSTALL_FIRST_TIME.bat` and `2_START_ALL_LOCAL.bat` support environment installation and automatic system startup.

<div style="text-align: center; margin: 20px 0;">
  <img src="/NguyenMinhPhuong_Workshop/images/prerequisites-01-github-repository.png" alt="GitHub Repository Structure" style="width: 90%; max-width: 850px; border-radius: 8px;">
  <p><em>Figure 1 - Main directories, AI model weights, and startup scripts in the project's GitHub Repository.</em></p>
</div>

### 2.2. Starting the FastAPI AI Backend

The local backend is started using the `run_backend.bat` file.

When executed, the program checks and releases port 8000 if necessary, then starts the Uvicorn FastAPI server at:

`http://127.0.0.1:8000`

During startup, the Backend performs the following tasks:

1. Loads the MobileNetV3-Small eye classification model into memory using CPU or CUDA if supported by the device.
2. Loads the MediaPipe Face Landmarker model to prepare for facial landmark detection.
3. Starts a background Cloud OTP Relay Worker. This process handles OTP requests from the `__fcaj_otp_queue__` queue in AWS DynamoDB and sends six-digit verification codes through Gmail SMTP.
4. Starts the AWS Offline Event Retry Queue Worker to automatically resend pending events when the Internet connection is restored.

The Backend provides local processing services and data synchronization functionality for the Edge application.

<div style="text-align: center; margin: 20px 0;">
  <img src="/NguyenMinhPhuong_Workshop/images/prerequisites-02-fastapi-backend.png" alt="FastAPI Backend Startup" style="width: 90%; max-width: 850px; border-radius: 8px;">
  <p><em>Figure 2 - CMD window showing the successful startup of FastAPI Backend, AI models, and background synchronization processes on port 8000.</em></p>
</div>

### 2.3. Local REST API Documentation – FastAPI Swagger UI

The Backend provides REST APIs and integrates OpenAPI Swagger UI to support API inspection and testing.

Access URL:

`http://127.0.0.1:8000/docs`

The APIs are divided into three main groups:

**AI Inference Group (`/api/v1/...`)**

- `POST /api/v1/inference/frame`: Receives individual Webcam frames and returns facial landmark information, EAR, MAR, head pose, sunglasses detection status, and the driver's current state.
- `POST /api/v1/head-pose/calibration/start`: Starts the head pose calibration process to determine the driver's normal forward-looking position.
- `GET /api/v1/models`: Checks the loading status of AI models.

**Authentication & Profile Group (`/api/v1/auth/...`)**

- Handles user registration and login.
- Supports profile updates and password recovery.
- Handles email verification through six-digit OTP codes sent using Gmail SMTP.

**Driver Event Telemetry Group (`/events`)**

- Receives driver monitoring events.
- Stores event metadata in the local buffer.
- Forwards data to AWS API Gateway when an Internet connection is available.

Swagger UI allows developers to view available API endpoints, inspect input parameters, and test response results during development.

<div style="text-align: center; margin: 20px 0;">
  <img src="/NguyenMinhPhuong_Workshop/images/prerequisites-03-fastapi-swagger-ui.png" alt="FastAPI Swagger UI" style="width: 90%; max-width: 850px; border-radius: 8px;">
  <p><em>Figure 3 - FastAPI Swagger UI displaying the REST APIs used by the Local Edge AI system.</em></p>
</div>

### 2.4. Edge Monitor Interface and Real-Time Audio Alerts

FCAJ Edge Monitor is the main interface for monitoring driver conditions in real time.

The application receives Webcam images at a camera rate of 30 FPS and performs approximately five AI inference cycles per second.

The interface displays four main monitoring groups:

**1. Eye Aspect Ratio (EAR)**

EAR measures the degree of eye openness or closure.

- The system monitors the left and right eye states separately.
- When both eyes remain closed with an EAR below 0.195 for at least 1.4 seconds, the system triggers a drowsiness alert.
- The audio alert stops when the driver opens their eyes again.

**2. Mouth Aspect Ratio (MAR)**

MAR measures mouth openness to detect yawning behavior.

- The system identifies a yawn when MAR reaches 0.50 or higher and remains at that level for at least 0.70 seconds.
- A jaw-motion compensation algorithm helps reduce false detections caused by normal head movements.

**3. Head Pose and Gaze Direction**

The system monitors the driver's head orientation in three dimensions:

- Pitch: Head movement up or down.
- Yaw: Head rotation to the left or right.
- Roll: Head tilt.

To reduce false alerts when drivers check their rearview mirrors:

- Horizontal head rotation is detected when the absolute Yaw value reaches at least 19.5 degrees and remains there continuously for 3 seconds.
- Head lowering or raising is detected when the absolute Pitch value reaches at least 11.5 degrees while the mouth is closed, with a detection duration of 0.55 seconds.

**4. Local Audio Alert and Edge Watchdog**

The local alert system uses Vietnamese voice notifications for different situations:

- **Drowsiness / Yawning:** "Cảnh báo! Bạn đang buồn ngủ, hãy tỉnh táo ngay!"
- **Distraction:** "Bạn đang mất tập trung, vui lòng nhìn thẳng phía trước."
- **Device or Camera Failure:** "Cảnh báo sự cố kết nối thiết bị."

Edge Watchdog monitors Camera and device operating conditions. Audio alerts are played directly through the Laptop speaker without depending on AWS connectivity.

<div style="text-align: center; margin: 20px 0;">
  <img src="/NguyenMinhPhuong_Workshop/images/prerequisites-04-edge-monitor.png" alt="FCAJ Edge Monitor Dashboard" style="width: 90%; max-width: 850px; border-radius: 8px;">
  <p><em>Figure 4 - FCAJ Edge Monitor displaying the live Webcam feed, driver monitoring indicators, Edge Watchdog status, and Vietnamese voice alerts.</em></p>
</div>

### 2.5. Local Event Buffer and Offline Synchronization

The system applies the Privacy-by-Design principle to protect driver privacy by avoiding continuous uploads of facial images or video to AWS.

Instead, whenever a violation is detected, the system creates a JSON Metadata record with an approximate size of 220 bytes.

Each record includes:

- `id`: Unique event identifier.
- `timestamp`: Time when the event occurred.
- `driverId`: Driver identifier.
- `violationType`: Detected behavior type.
- `severity`: Event severity level.
- `edgeIntervention`: Alert action performed at the Edge.
- `ear`, `mar`, `pitch`, `yaw`: Monitoring indicators recorded when the event occurred.
- `synced_to_aws`: Data synchronization status.

Events are stored in:

`data/driver_events.json`

When the Internet connection is unavailable, events remain stored locally with the status `synced_to_aws: false`.

The background synchronization process automatically resends pending events to AWS DynamoDB after connectivity is restored.

This mechanism allows the system to continue monitoring drivers and generating alerts even during network interruptions.

<div style="text-align: center; margin: 20px 0;">
  <img src="/NguyenMinhPhuong_Workshop/images/prerequisites-05-local-event-buffer.png" alt="Local Event Buffer" style="width: 90%; max-width: 850px; border-radius: 8px;">
  <p><em>Figure 5 - The driver_events.json file storing event metadata and synchronization status without facial images or video.</em></p>
</div>

## 3. Flow 2 – AWS Serverless Cloud Environment

### 3.1. Amazon DynamoDB – Event Database Configuration

The Cloud infrastructure is deployed in the AWS Singapore Region (`ap-southeast-1`).

An Amazon DynamoDB table named `DriverMonitoringEvents` is created using On-Demand Capacity (Pay-per-request).

The table uses a composite primary key consisting of two components:

- **Partition Key – `driver_id` (String):** Separates event data by individual driver account.
- **Sort Key – `timestamp` (String):** Stores event timestamps in ISO 8601 format, allowing records to be queried and sorted chronologically.

This design enables efficient retrieval of monitoring history for individual drivers.

<div style="text-align: center; margin: 20px 0;">
  <img src="/NguyenMinhPhuong_Workshop/images/prerequisites-06-dynamodb-overview.png" alt="DynamoDB Table Overview" style="width: 90%; max-width: 850px; border-radius: 8px;">
  <p><em>Figure 6 - Amazon DynamoDB DriverMonitoringEvents table overview showing its Partition Key, Sort Key, and Active status in ap-southeast-1.</em></p>
</div>

### 3.2. Verifying Event Data Synchronized to DynamoDB

After the Edge application detects a violation, event metadata is sent to AWS and stored in the `DriverMonitoringEvents` table.

Through the Explore table items feature, developers can inspect actual records synchronized from Local Edge AI to AWS Cloud.

Each record stores attributes such as:

- `driver_id`
- `timestamp`
- `event_id`
- `event_type`
- `severity`
- `edge_intervention`
- `ear`
- `mar`

Example event types include Drowsiness, Distraction, and Camera Occluded.

This provides a direct way to verify data transmission between the Edge device and AWS Cloud.

<div style="text-align: center; margin: 20px 0;">
  <img src="/NguyenMinhPhuong_Workshop/images/prerequisites-07-dynamodb-records.png" alt="DynamoDB Event Records" style="width: 90%; max-width: 850px; border-radius: 8px;">
  <p><em>Figure 7 - Driver monitoring event records synchronized from the Local Edge AI application and stored in Amazon DynamoDB.</em></p>
</div>

### 3.3. AWS Lambda – Serverless Event Processing

The system uses two independent AWS Lambda functions with a Python 3.x runtime to handle event writing and reading.

This design applies the CQRS (Command Query Responsibility Segregation) pattern, separating data-writing and data-querying operations.

**DriverEventWriter – Data Writing**

- Receives event data through the `POST /events` API.
- Processes the JSON Metadata payload.
- Writes the event record to DynamoDB.

**DriverEventReader – Data Reading**

- Receives requests through `GET /events?driver_id=...`.
- Queries records belonging to the specified driver.
- Returns monitoring history to the Cloud Dashboard.

Separating the two Lambda functions makes the system easier to maintain and allows each function to be managed independently without requiring a continuously running EC2 server.

<div style="text-align: center; margin: 20px 0;">
  <img src="/NguyenMinhPhuong_Workshop/images/prerequisites-08-lambda-functions.png" alt="AWS Lambda Functions" style="width: 90%; max-width: 850px; border-radius: 8px;">
  <p><em>Figure 8 - AWS Lambda Console showing the two Serverless functions: DriverEventWriter and DriverEventReader.</em></p>
</div>

### 3.4. Python Source Code and Lambda IAM Permissions

The Lambda functions use the `boto3` library (AWS SDK for Python) to communicate with DynamoDB.

**DriverEventWriter**

When an event is received through API Gateway, the function performs the following operations:

1. Reads the incoming JSON data.
2. Converts floating-point values such as EAR and MAR into Decimal types as required by DynamoDB.
3. Executes `table.put_item(Item=item)`.
4. Returns HTTP `201 Created` when the data is successfully stored.

**DriverEventReader**

When the Cloud Dashboard requests event history, the function performs the following operations:

1. Receives the `driver_id` parameter.
2. Uses DynamoDB `Query` with `KeyConditionExpression` to retrieve records belonging to the specified driver.
3. Sorts events by timestamp in descending order to prioritize the latest records.
4. Returns HTTP `200 OK` together with the event list.

Both functions are assigned IAM Execution Roles to grant access to DynamoDB and allow execution logs to be recorded through CloudWatch.

<div style="text-align: center; margin: 20px 0;">
  <img src="/NguyenMinhPhuong_Workshop/images/prerequisites-09-lambda-iam.png" alt="Lambda Source Code and IAM Role" style="width: 90%; max-width: 850px; border-radius: 8px;">
  <p><em>Figure 9 - Lambda Python source code and IAM Execution Role configuration for accessing AWS services.</em></p>
</div>

### 3.5. Amazon API Gateway – REST API Configuration

Amazon API Gateway acts as the HTTPS communication gateway between the Edge application, Web interface, and AWS Lambda functions.

The API is named `fcaj-driver-monitoring-api`.

Its API ID is `o0ffwvi2v5`, with the following Invoke URL:

`https://o0ffwvi2v5.execute-api.ap-southeast-1.amazonaws.com`

Under the `/events` resource, the system configures two main HTTP methods:

- `POST /events`: Integrated with the `DriverEventWriter` Lambda function to receive and store event metadata.
- `GET /events`: Integrated with the `DriverEventReader` Lambda function to retrieve monitoring history.

This structure allows the Edge application to send data and the Cloud Dashboard to retrieve event history through a centralized API gateway.

<div style="text-align: center; margin: 20px 0;">
  <img src="/NguyenMinhPhuong_Workshop/images/prerequisites-10-api-gateway.png" alt="API Gateway Routes" style="width: 90%; max-width: 850px; border-radius: 8px;">
  <p><em>Figure 10 - Amazon API Gateway configuration showing the POST and GET routes for the /events resource.</em></p>
</div>

### 3.6. Cross-Origin Resource Sharing (CORS) Configuration

The system's React frontend needs to communicate with API Gateway from different origins during development and deployment.

Therefore, CORS is configured to allow requests from the following application URLs:

- Local development environment: `http://localhost:5173`
- CloudFront deployment environment: `https://di8pw2yp8likv.cloudfront.net`

The main CORS settings include:

- **Access-Control-Allow-Origin:** Specifies the application origins allowed to access the API.
- **Access-Control-Allow-Methods:** Allows GET, POST, and OPTIONS methods.
- **Access-Control-Allow-Headers:** Allows the `content-type` and `authorization` headers.

This configuration allows browsers to communicate with API Gateway without being blocked by the Same-Origin security policy.

<div style="text-align: center; margin: 20px 0;">
  <img src="/NguyenMinhPhuong_Workshop/images/prerequisites-11-api-cors.png" alt="API Gateway CORS Configuration" style="width: 90%; max-width: 850px; border-radius: 8px;">
  <p><em>Figure 11 - Amazon API Gateway CORS configuration allowing communication between React Localhost, CloudFront, and AWS APIs.</em></p>
</div>

### 3.7. Amazon S3 – Static Web Interface Hosting

The frontend is developed using React 19 + Vite and compiled into optimized static files using the command:

`npm run build`

After compilation, the generated files are stored in the `dist/` directory, including:

- `index.html`
- `assets/`
- Vietnamese audio alert files.
- MediaPipe WASM resources required by the interface.

The entire build directory is uploaded to the following Amazon S3 Bucket:

`fcaj-driver-monitoring-phuong2026`

The bucket is configured with Static Website Hosting and an appropriate access policy to allow reading the required objects.

This approach provides static Web hosting without requiring a dedicated Web server.

<div style="text-align: center; margin: 20px 0;">
  <img src="/NguyenMinhPhuong_Workshop/images/prerequisites-12-s3-hosting.png" alt="Amazon S3 Static Hosting" style="width: 90%; max-width: 850px; border-radius: 8px;">
  <p><em>Figure 12 - Amazon S3 Bucket storing the compiled React interface, including index.html and static assets.</em></p>
</div>

### 3.8. Amazon CloudFront – HTTPS Content Distribution

Amazon CloudFront is deployed in front of the S3 Bucket to distribute the Web interface through a secure connection.

An important reason for using CloudFront is HTTPS support. Modern browsers require a secure context to use features such as Webcam access through `navigator.mediaDevices.getUserMedia()` and the Web Audio API, except for trusted local environments such as localhost.

The CloudFront configuration includes:

- **Distribution ID:** `E1KN2MX5SSCDN2`
- **Domain Name:** `https://di8pw2yp8likv.cloudfront.net`
- **Viewer Protocol Policy:** Redirect HTTP to HTTPS.
- **Default Root Object:** `index.html`

With this configuration, the Web interface can be accessed through an HTTPS URL on a Laptop while using browser-supported Camera and audio features.

<div style="text-align: center; margin: 20px 0;">
  <img src="/NguyenMinhPhuong_Workshop/images/prerequisites-13-cloudfront.png" alt="CloudFront Distribution" style="width: 90%; max-width: 850px; border-radius: 8px;">
  <p><em>Figure 13 - Amazon CloudFront Distribution providing an HTTPS endpoint for the React interface hosted on Amazon S3.</em></p>
</div>

### 3.9. Amazon CloudWatch – Logs and Performance Monitoring

Amazon CloudWatch is used to monitor the activities of the Serverless components deployed on AWS.

The system uses two main Lambda log groups:

**/aws/lambda/DriverEventWriter**

- Records POST /events requests sent from the Edge device.
- Tracks event processing and data-writing operations to DynamoDB.
- Provides information about execution duration, memory usage, and operational status.

**/aws/lambda/DriverEventReader**

- Records GET /events requests from the Cloud Dashboard.
- Helps inspect data retrieval operations and identify processing errors.
- Supports auditing and monitoring of system activities.

CloudWatch makes it easier for developers to monitor the Backend, detect errors, and evaluate Lambda function performance.

<div style="text-align: center; margin: 20px 0;">
  <img src="/NguyenMinhPhuong_Workshop/images/prerequisites-14-cloudwatch.png" alt="CloudWatch Logs" style="width: 90%; max-width: 850px; border-radius: 8px;">
  <p><em>Figure 14 - Amazon CloudWatch Logs showing execution records from DriverEventWriter and DriverEventReader Lambda functions.</em></p>
</div>

## 4. Conclusion

The project combines local AI processing with AWS Serverless services to build a driver monitoring system that can operate reliably even when an Internet connection is unavailable.

The Local Edge AI flow handles Webcam processing, driver behavior detection, and immediate audio alerts. Meanwhile, the AWS Cloud flow manages event synchronization, data storage, and centralized monitoring and statistics.

Separating these two processing flows reduces the system's dependency on Cloud connectivity while maintaining centralized event management and analysis.
