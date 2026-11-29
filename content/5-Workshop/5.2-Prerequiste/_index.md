
---
title: "5.2 Prerequisites"
date: 2026-11-29
weight: 2
chapter: false
pre: "<b> 5.2. </b>"
---

# 5.2. PREREQUISITES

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

![GitHub Repository]({{< relURL "images/01-github-repository.png" >}})

*Figure 1 – Six core directories and Edge AI model weights in the miphphuong-eng/fcaj-driver-monitoring GitHub Repository.*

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

![FastAPI Backend]({{< relURL "images/02-fastapi-backend.png" >}})

*Figure 2 – Command Prompt showing the successful startup of the FastAPI AI Backend, MobileNetV3-Small, MediaPipe, and background synchronization processes on port 8000.*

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

![FastAPI Swagger UI]({{< relURL "images/03-fastapi-swagger-ui.png" >}})

*Figure 3 – FastAPI Swagger UI at http://127.0.0.1:8000/docs displaying the REST API endpoints of Flow 1.*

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

![Edge Monitor Dashboard]({{< relURL "images/04-edge-monitor-dashboard.png" >}})

*Figure 4 – FCAJ Edge Monitor displaying the live webcam feed, facial monitoring metrics, driver behavioral states, and local warning notifications.*

#### 2.5. Local Event Buffer and Offline Synchronization

One of the important requirements of the Edge application is maintaining monitoring functionality when the Internet connection is unstable or unavailable.

To support this requirement, the system maintains a local event buffer stored in:

`data/driver_events.json`

When a violation is detected, the backend records the event metadata locally before attempting to synchronize it with AWS.

The synchronization process follows these steps:

1. The Edge AI detects a driver behavior such as drowsiness, yawning, or distraction.
2. The backend creates an event record containing relevant metadata and a timestamp.
3. The event is temporarily stored in the local JSON buffer.
4. If the Internet is available, the event is forwarded to the AWS API Gateway endpoint.
5. If synchronization fails, the event remains in the local buffer and is retried automatically when connectivity is restored.

This mechanism helps prevent monitoring records from being lost due to temporary network interruptions.

![Local Event Buffer]({{< relURL "images/05-local-event-buffer.png" >}})

*Figure 5 – Local JSON event buffer storing pending driver monitoring events for automatic synchronization.*

---

### 3. Flow 2 – AWS Serverless Cloud Environment

Flow 2 is responsible for receiving, processing, storing, and presenting monitoring event data generated by the Edge application.

The AWS environment uses serverless services to reduce infrastructure management and support the system's monitoring requirements.

The main components include:

- **Amazon API Gateway:** Provides REST API endpoints for communication between the Edge application and AWS.
- **AWS Lambda:** Processes incoming requests and executes backend business logic.
- **Amazon DynamoDB:** Stores user information, authentication-related data, and driver monitoring event records.
- **Amazon S3:** Hosts the static Web Dashboard files.
- **Amazon CloudFront:** Distributes the Web Dashboard securely and efficiently.
- **Amazon CloudWatch:** Collects Lambda execution logs and supports troubleshooting.

#### 3.1. Amazon DynamoDB – Database Configuration

Amazon DynamoDB is used as the primary NoSQL database for storing application data.

The database supports the following requirements:

- Store user account and profile information.
- Maintain driver monitoring event records.
- Support authentication-related data and OTP processing.
- Allow the backend to retrieve and query monitoring history.

The Edge application sends event metadata instead of raw camera footage. This reduces unnecessary data transfer and supports the system's Privacy-by-Design approach.

![DynamoDB Table Overview]({{< relURL "images/06-dynamodb-table-overview.png" >}})

*Figure 6 – Amazon DynamoDB table overview showing the database resources used by the monitoring application.*

#### 3.2. Driver Monitoring Event Records

When the Edge application detects a violation, the event metadata is transmitted to AWS through the API Gateway endpoint.

The backend processes the request and stores the corresponding record in DynamoDB.

Typical event information includes:

- Event identifier.
- User or driver identifier.
- Event type, such as drowsiness, yawning, or distraction.
- Event timestamp.
- Relevant detection information.
- Synchronization and processing status, where applicable.

These records provide the data source for the Cloud Dashboard, allowing users to review historical monitoring events without accessing the original camera footage.

![DynamoDB Event Records]({{< relURL "images/07-dynamodb-event-records.png" >}})

*Figure 7 – Driver monitoring event records stored in Amazon DynamoDB.*

#### 3.3. AWS Lambda – Serverless Backend Functions

AWS Lambda provides the serverless execution environment for processing incoming API requests.

Instead of maintaining a continuously running backend server in the Cloud, Lambda functions are invoked when requests arrive through API Gateway.

The functions are responsible for handling application operations such as:

- Processing incoming driver monitoring events.
- Reading and writing application data in DynamoDB.
- Handling user authentication and related requests.
- Supporting OTP-related processing and synchronization workflows.

This architecture allows the Cloud backend to execute on demand without requiring users to manage server infrastructure.

![AWS Lambda Functions]({{< relURL "images/08-aws-lambda-functions.png" >}})

*Figure 8 – AWS Lambda console showing the serverless functions configured for the application.*

#### 3.4. Lambda Execution Role and IAM Permissions

Each Lambda function requires an appropriate IAM execution role to access other AWS services.

The execution role follows the principle of least privilege, granting only the permissions required by the corresponding function.

Depending on the function's responsibilities, permissions may include:

- Accessing specific DynamoDB tables.
- Reading or writing required application records.
- Writing execution logs to Amazon CloudWatch.
- Accessing other required AWS resources.

Separating execution permissions helps improve the security and manageability of the serverless architecture.

![Lambda IAM Role]({{< relURL "images/09-lambda-code-iam-role.png" >}})

*Figure 9 – IAM execution role configuration associated with the AWS Lambda functions.*

#### 3.5. Amazon API Gateway – REST API Routes

Amazon API Gateway acts as the communication entry point between the Edge application and the AWS Cloud backend.

It exposes HTTP endpoints that allow the local FastAPI backend to transmit monitoring events and perform supported application operations.

The API routes connect incoming requests to their corresponding Lambda integrations.

The main responsibilities include:

- Receiving HTTP requests from the Edge application.
- Routing requests to the appropriate Lambda functions.
- Returning processing results to the caller.
- Providing a centralized API entry point for the Cloud application.

![API Gateway Routes]({{< relURL "images/10-api-gateway-routes.png" >}})

*Figure 10 – Amazon API Gateway showing the configured REST API routes and their Lambda integrations.*

#### 3.6. API Gateway CORS Configuration

Cross-Origin Resource Sharing (CORS) is configured to allow the Web Dashboard hosted on a different origin to communicate with the API Gateway endpoints.

The configuration defines the permitted origins, HTTP methods, and request headers required by the frontend application.

Proper CORS configuration helps the browser authorize legitimate cross-origin requests while preventing unnecessary access from unapproved origins.

![API Gateway CORS]({{< relURL "images/11-api-gateway-cors.png" >}})

*Figure 11 – API Gateway CORS configuration for communication between the Web Dashboard and backend APIs.*

#### 3.7. Amazon S3 – Static Website Hosting

Amazon S3 is used to store the static frontend build of the Cloud Web Dashboard.

After the React + Vite application is built, its generated HTML, CSS, JavaScript, and supporting assets are uploaded to the S3 bucket.

The bucket acts as the origin for the static website content delivered to users through the Cloud distribution layer.

This approach separates the frontend hosting environment from the backend API processing infrastructure.

![S3 Static Hosting]({{< relURL "images/12-s3-static-hosting.png" >}})

*Figure 12 – Amazon S3 bucket configured to store the static frontend files of the monitoring Web Dashboard.*

#### 3.8. Amazon CloudFront – Web Dashboard Distribution

Amazon CloudFront is configured to distribute the static Web Dashboard content stored in Amazon S3.

CloudFront provides a distribution endpoint that users can access through their web browsers.

The main benefits include:

- Delivering static frontend assets through CloudFront edge locations.
- Reducing direct exposure of the S3 website origin.
- Improving content delivery performance.
- Providing HTTPS access to the Web Dashboard.

The Cloud Dashboard allows users to access monitoring information and review historical driver events through a centralized interface.

![CloudFront Distribution]({{< relURL "images/13-cloudfront-distribution.png" >}})

*Figure 13 – Amazon CloudFront distribution configured for delivering the Cloud Web Dashboard.*

#### 3.9. Amazon CloudWatch – Monitoring and Troubleshooting

Amazon CloudWatch is used to monitor the execution of AWS Lambda functions and collect application logs.

The logs help developers investigate backend processing issues and verify whether incoming API requests are handled successfully.

The monitoring process supports:

- Inspecting Lambda execution logs.
- Identifying runtime exceptions and processing errors.
- Checking request handling and synchronization behavior.
- Troubleshooting issues between API Gateway, Lambda, and DynamoDB.

CloudWatch provides operational visibility into the AWS environment and helps maintain the reliability of the serverless backend.

![CloudWatch Logs]({{< relURL "images/14-cloudwatch-logs.png" >}})

*Figure 14 – Amazon CloudWatch Logs displaying execution records from the AWS Lambda functions.*

---

### 4. Overall System Workflow

The system combines local AI inference with AWS serverless services to provide real-time driver monitoring and centralized event management.

**Local Edge Processing:**

1. The laptop webcam captures the driver's face.
2. MediaPipe extracts facial landmarks.
3. The computer vision algorithms calculate EAR, MAR, and Head Pose.
4. The DriverStateEngine evaluates the driver's behavioral state.
5. Vietnamese voice alerts are played locally when a violation is detected.
6. Event metadata is stored locally and queued for synchronization.

**AWS Cloud Processing:**

1. The Edge backend sends pending event metadata to API Gateway.
2. API Gateway forwards the request to the corresponding Lambda function.
3. Lambda validates and processes the incoming data.
4. The processed records are stored in DynamoDB.
5. The Web Dashboard retrieves the required monitoring information through the backend APIs.
6. Amazon S3 and CloudFront deliver the frontend interface to users.
7. CloudWatch collects execution logs for monitoring and troubleshooting.

By separating real-time AI processing from Cloud data management, the architecture maintains local monitoring capabilities while providing centralized storage and remote access to historical events.

---

### 5. Prerequisites and Requirements

Before running the project, the following resources and configurations should be prepared:

**Local Edge Environment:**

- Windows laptop or compatible computer.
- Webcam or built-in laptop camera.
- Python environment compatible with the project dependencies.
- Node.js and npm for the React + Vite frontend.
- Required AI model files, including MediaPipe Face Landmarker and MobileNetV3-Small.
- Internet connection for initial setup and AWS synchronization.
- Gmail SMTP configuration for OTP delivery.

**AWS Cloud Environment:**

- An active AWS account.
- Amazon DynamoDB tables configured for application data.
- AWS Lambda functions and their IAM execution roles.
- Amazon API Gateway REST API and required routes.
- Appropriate API Gateway CORS settings.
- Amazon S3 bucket for static frontend hosting.
- Amazon CloudFront distribution.
- Amazon CloudWatch log groups for Lambda monitoring.

**Security Considerations:**

- Configure IAM permissions according to the principle of least privilege.
- Protect AWS credentials and SMTP configuration.
- Avoid committing sensitive credentials or environment files to GitHub.
- Use HTTPS for public-facing Cloud services.
- Transmit event metadata instead of continuous camera footage.

Once these prerequisites are configured, the Edge application and AWS Cloud environment are ready for the subsequent deployment and system testing stages.
