---
title: "Self-Assessment"
date: 2026-11-29
weight: 6
chapter: false
pre: "<b> 6. </b>"
---

During my 12-week internship in the **AWS First Cloud AI Journey (FCAJ)** program, I had the valuable opportunity to bridge academic theory with production-grade cloud and artificial intelligence engineering. Throughout this journey, I systematically studied core AWS cloud services across compute, storage, networking, database, security, and serverless architectures, culminating in the design and full-stack implementation of the **FCAJ – Real-Time Driver Drowsiness & Distraction Detection System**.

In this flagship capstone project, I architected and built a **Hybrid Edge–Cloud System** consisting of two tightly integrated processing flows:
- **Flow 1 (Local Edge AI)**: Developed a real-time computer vision inference backend using **Python 3.12, FastAPI, OpenCV, Google MediaPipe Face Landmarker (478 3D facial landmarks), and PyTorch MobileNetV3-Small** to monitor Eye Aspect Ratio (`EAR`), Mouth Aspect Ratio (`MAR`), and 3D Head Pose (`Pitch, Yaw, Roll`). I implemented low-latency (`< 30 ms`) native **Vietnamese Voice Alerts**, jaw-drop pitch compensation during yawning, and an offline survival event buffer (`data/driver_events.json`) that operates reliably without Internet connectivity.
- **Flow 2 (AWS Serverless Cloud)**: Provisioned and integrated **six core AWS services** in the **Asia Pacific (Singapore) – `ap-southeast-1`** region — **Amazon DynamoDB** (`DriverMonitoringEvents`), **AWS Lambda** (`DriverEventWriter` & `DriverEventReader`) with **Least-Privilege AWS IAM Execution Roles**, **Amazon API Gateway** (`HTTP API /events` with CORS enforcement), **Amazon CloudWatch** (Logs, Metrics & Alarms), **Amazon S3**, and **Amazon CloudFront HTTPS** hosting a responsive **React 19 + Vite** monitoring dashboard while strictly enforcing **Privacy-by-Design** (synchronizing only `~220–300 bytes` of JSON metadata rather than raw camera footage).

Through this hands-on engineering experience, I significantly strengthened my technical proficiency in **AWS Serverless architecture, Edge AI optimization, RESTful API design, CORS & HTTPS security troubleshooting, cost estimation with AWS Pricing Calculator, and technical documentation using Hugo**.

To objectively reflect on my performance and growth throughout the internship, I evaluate myself across the following 12 criteria:

---

## 1. Self-Evaluation Matrix

| No. | Criteria | Detailed Reflection Based on the FCAJ Project | Good | Fair | Average |
| :-: | :--- | :--- | :-: | :-: | :-: |
| **1** | **Professional knowledge & skills** | Applied Computer Vision (`MediaPipe`, `MobileNetV3`, `EAR/MAR/3D Head Pose`) and 6 AWS Serverless services (`DynamoDB`, `Lambda`, `IAM`, `API Gateway`, `S3`, `CloudFront`, `CloudWatch`) to deliver a working end-to-end Hybrid Edge–Cloud system. | ✅ | ☐ | ☐ |
| **2** | **Ability to learn** | Rapidly absorbed new cloud concepts across the 12-week curriculum, from VPC networking and IAM security to Serverless event-driven pipelines, and translated them into practical deployment. | ✅ | ☐ | ☐ |
| **3** | **Proactiveness** | Proactively researched and implemented offline retry queues (`ERR-08`), jaw-drop pitch suppression to reduce false distraction alerts, and Base64 embedded Vietnamese audio to prevent CDN fetch latency. | ✅ | ☐ | ☐ |
| **4** | **Sense of responsibility** | Completed all 12 weekly worklogs, blog posts, project proposal, live AWS deployment, and bilingual workshop documentation on schedule with verified live endpoints. | ✅ | ☐ | ☐ |
| **5** | **Discipline** | Adhered to project rules and security guidelines, though personal time allocation between coding phases and documentation updates occasionally required last-minute adjustments. | ☐ | ☐ | ✅ |
| **6** | **Progressive mindset** | Actively iterated on model thresholds (`1.4s` eye closure, `0.70s` yawning, `3.0s` head rotation) and UI/UX feedback to make the driver monitoring experience practical and accurate. | ✅ | ☐ | ☐ |
| **7** | **Communication** | Documented complex architectural flows (17-step Hybrid Edge–Cloud diagram, API contracts, and cost breakdowns) in both English and Vietnamese, while continuing to improve verbal presentation fluency. | ☐ | ✅ | ☐ |
| **8** | **Teamwork** | Collaborated effectively with peers and mentors within the First Cloud AI Journey community, sharing troubleshooting insights and reviewing architectural decisions. | ✅ | ☐ | ☐ |
| **9** | **Professional conduct** | Maintained a respectful, ethical, and safety-conscious mindset, prioritizing driver data privacy (**Privacy-by-Design**) and cloud cost governance (**AWS Budgets**). | ✅ | ☐ | ☐ |
| **10** | **Problem-solving skills** | Diagnosed and resolved real-world integration challenges including browser WebRTC HTTPS requirements via CloudFront, API Gateway CORS preflight handling, DynamoDB `Decimal` serialization, and bidirectional account sync. | ✅ | ☐ | ☐ |
| **11** | **Contribution to project/team** | Delivered a complete, reproducible open-source repository (`fcaj-driver-monitoring`) with 1-click startup scripts and a live CloudFront production deployment. | ✅ | ☐ | ☐ |
| **12** | **Overall** | Successfully fulfilled all technical, documentation, and professional objectives of the AWS First Cloud AI Journey internship program. | ✅ | ☐ | ☐ |

---

## 2. Key Technical & Professional Takeaways

1. **Architecting for Real-World Constraints (Hybrid Edge–Cloud Trade-offs)**:
   I learned why safety-critical AI workloads cannot rely solely on cloud round-trips. By keeping 30 FPS computer vision inference and Vietnamese voice alerting at the Edge (`< 30 ms`) while delegating historical persistence, analytics, and multi-device dashboard delivery to AWS Serverless services, the system achieves both life-saving responsiveness and centralized fleet visibility at an estimated cost of only **`~$2.60/month`**.
2. **Security and Privacy by Design on AWS**:
   I gained practical experience crafting scoped **IAM Execution Roles**, enforcing **HTTPS via Amazon CloudFront** to unlock browser hardware APIs (`getUserMedia` and Web Audio), protecting credentials, and designing telemetry schemas that never expose raw facial imagery to the cloud.
3. **End-to-End Debugging & Observability**:
   Using **Amazon CloudWatch Log Groups** (`/aws/lambda/DriverEventWriter` and `/aws/lambda/DriverEventReader`) alongside FastAPI Swagger UI allowed me to trace every event from the local webcam frame all the way to its DynamoDB item record.

---

## 3. Needs Improvement

Based on my self-evaluation above (particularly regarding **Discipline / Time Management** and **Communication**), I have identified key areas to improve in future projects:

- **Strengthen Time Management & Personal Discipline**: Plan development milestones more evenly across sprints so that documentation, testing, and code refactoring progress in parallel rather than clustering near deadlines.
- **Enhance Technical Communication & Presentation Skills**: Practice presenting complex cloud architecture trade-offs and live technical demonstrations more concisely and confidently in both daily discussions and formal reviews.
- **Automate Deployment Workflows (IaC & CI/CD)**: Transition manual AWS Management Console configurations into automated **AWS SAM / Terraform** templates and **GitHub Actions CI/CD pipelines** to enforce standardized engineering workflows.
