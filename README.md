# AWS Cloud Portfolio Project

## Project Overview
A hands-on AWS cloud computing project demonstrating static website hosting, identity and access management, monitoring, logging, notifications, and security auditing.

## AWS Services Used
- Amazon S3 – Static website hosting and access log storage.
- AWS IAM – User management and access control.
- Amazon SNS – Email notifications.
- Amazon CloudWatch – Monitoring, alarms, and dashboards.
- AWS CloudTrail – Account activity tracking and auditing.
- AWS Trusted Advisor – Security assessment.
- AWS Billing – Cost monitoring.

## Features Implemented
- S3 static website hosting.
- IAM user-based access management.
- S3 server access logging.
- SNS email notification testing.
- CloudWatch alarm creation and testing.
- CloudWatch monitoring dashboard.
- CloudTrail management event auditing.
- Trusted Advisor bucket permission review.
- AWS billing verification.

## Project Architecture
```mermaid
flowchart TD
    A[Website Visitor] --> B[S3 Static Website]
    B --> C[S3 Access Logs Bucket]
    D[IAM User] --> B
    D --> E[CloudTrail Event History]
    F[CloudWatch Alarm] --> G[SNS Topic]
    G --> H[Email Notification]
    G --> I[CloudWatch Dashboard]
    J[Trusted Advisor] -. Security Review .-> B
```

## Project Results
- SNS test email successfully received.
- CloudWatch alarm entered the ALARM state during testing.
- S3 access logs successfully generated.
- CloudTrail recorded bucket creation events.
- Trusted Advisor identified a public-access bucket policy.
- Estimated AWS bill was $0.00 at the time of verification.

## Skills Demonstrated
Cloud Computing, AWS Administration, IAM, Cloud Monitoring, Security Auditing, Logging, Cost Management and Troubleshooting.

## Author
Nithin Jayakumar

## Conclusion
This project demonstrates practical experience in deploying, monitoring and auditing AWS cloud infrastructure.
