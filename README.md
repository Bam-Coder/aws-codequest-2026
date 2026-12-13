# aws-codequest-2026
AWS CodeQuest 2026 - Hackathon Project


# CERTITRUST
### Making physical paper certificates easy to verify and difficult to forge.

**AWS CodeQuest 2026 – Track 4: REAL PAPER**

## 1. The Problem

Event certificates and official letters are easy to forge, modify and misuse. Students, clubs, recruiters and college offices often face difficulties verifying their authenticity because confirmation requires contacting the issuing organization manually.

Furthermore, generating and distributing hundreds of certificates individually is time-consuming for institutions and event organizers.

## 2. Our Solution

CERTITRUST is a secure, AWS-powered certificate authentication platform that connects physical paper certificates to trusted digital records.

It allows authorized institutions, universities and event organizers to generate, digitally sign and distribute certificates in bulk.

Every certificate receives a unique ID and QR code, allowing anyone to verify its authenticity and current status instantly.

**We are not replacing paper certificates. We are making them verifiable.**

## 3. Key Features

**A. Secure Certificate Issuance**
- Authorized issuer authentication.
- Individual certificate generation.
- Custom certificate templates.
- Unique certificate ID and QR code.
- Cryptographic digital signatures using AWS KMS.

**B. Bulk Certificate Generation**
- Upload participant lists through CSV files.
- Automatically generate personalized PDF certificates.
- Digitally sign every certificate.
- Generate unique QR codes.
- Automatically distribute certificates through email.

**C. Instant Verification**
- Scan QR codes or enter certificate IDs.
- Verify the issuing organization.
- Validate cryptographic signatures.
- Check certificate status.
- Detect modifications to uploaded original PDF files.

**D. Certificate Revocation**
- Authorized issuers can revoke certificates.
- Revocation status updates immediately.
- Previous records remain available for audit.

**E. Issuer Dashboard**
- Manage organizations and events.
- View issued certificates.
- Track distribution.
- Manage revocations.
- Review issuance history.

## 4. AWS Technologies

### Core AWS Services – Starter Services

| AWS Service | Responsibility |
|---|---|
| AWS Lambda | Backend processing and business logic |
| Amazon S3 | Secure storage of PDF certificates and uploaded files |
| Amazon DynamoDB | Certificate records, signatures and statuses |
| AWS KMS | Cryptographic signing and signature verification |
| Amazon API Gateway | REST API management |

### Extended AWS Services – Go Further

| AWS Service | Responsibility |
|---|---|
| Amazon Cognito | Issuer authentication and access control |
| AWS Step Functions | Orchestrating bulk certificate generation |
| Amazon SES | Automated certificate email delivery |
| Amazon CloudFront | Frontend content distribution |
| AWS CloudTrail | AWS activity auditing and traceability |

### Supporting Service

| AWS Service | Responsibility |
|---|---|
| Amazon CloudWatch | Application monitoring, logs, error tracking and alarms |

We will use CloudFront with an S3 frontend origin rather than introducing AWS Amplify as a second hosting solution.

CloudWatch and CloudTrail have separate responsibilities: CloudWatch monitors application health, while CloudTrail records AWS API activity.

## 5. How CERTITRUST Works

### Certificate Issuance

1. An authorized institution logs into CERTITRUST.
2. The institution creates an event or certificate campaign.
3. It uploads a CSV file containing participant information.
4. The platform validates the uploaded data.
5. PDF certificates are generated automatically.
6. Each certificate receives a unique ID and QR code.
7. The final PDF is hashed using SHA-256.
8. AWS KMS digitally signs the hash.
9. PDFs are stored securely in Amazon S3.
10. Certificate records and signatures are stored in DynamoDB.
11. Amazon SES distributes certificates to participants.

### Certificate Verification

1. A recruiter scans the certificate's QR code.
2. The verification page retrieves its digital record.
3. The platform checks the issuer and certificate status.
4. AWS KMS verifies the stored digital signature.
5. The recruiter sees the verification result.

For an additional integrity check, the recruiter can upload the original digital PDF. CERTITRUST calculates its SHA-256 hash and compares it with the registered hash.

### Verification Results

| Status | Meaning |
|---|---|
| AUTHENTIC | Valid signature and active certificate record |
| TAMPERED | Uploaded digital document does not match the registered original |
| REVOKED | Certificate withdrawn by its authorized issuer |
| NOT FOUND | Certificate record does not exist |

For printed documents, the public verification page also displays the essential registered details so that the reader can compare them with the paper certificate.

## 6. Security and Privacy

Security is a fundamental part of CERTITRUST.

- Only approved institutions can issue certificates.
- Amazon Cognito manages issuer authentication.
- Backend authorization checks prevent unauthorized issuance and revocation.
- AWS KMS protects private signing keys.
- Amazon S3 stores documents privately.
- DynamoDB maintains certificate records and statuses.
- AWS CloudTrail provides AWS-level audit records.
- Application-level audit records track issuer actions.
- Public verification reveals only the personal information necessary for the check.

We will not expose unnecessary information such as email addresses, phone numbers or private institutional records.

## 7. System Architecture

```text
                  USERS
                    |
                    v
              CLOUDFRONT
                    |
                    v
              REACT FRONTEND
                    |
          +---------+---------+
          |                   |
          v                   v
       COGNITO           API GATEWAY
     Authentication           |
                              v
                         AWS LAMBDA
                              |
              +---------------+---------------+
              |               |               |
              v               v               v
          DYNAMODB           S3              KMS
          Records          Documents       Signatures
              |               |               |
              +---------------+---------------+
                              |
                              v
                       STEP FUNCTIONS
                              |
                              v
                             SES
                       Email Delivery

              CLOUDTRAIL: AWS AUDITING
              CLOUDWATCH: MONITORING
```

## 8. Team Organization

Our team consists of three members.

| Member | Role | Responsibilities |
|---|---|---|
| Member 1 | Frontend Developer | React, dashboard, issuer interface and public verification page |
| Member 2 | Backend & AWS Developer | Lambda, API Gateway, DynamoDB, S3, KMS and Cognito |
| Member 3 | Document Engine & Integration | PDF generation, QR codes, CSV processing, Step Functions and SES |

All three members will participate in integration, testing and the final demonstration.

## 9. Development Plan

**Phase 1 – Foundation**
- Initialize frontend and backend.
- Design the database.
- Configure AWS services.
- Implement issuer authentication.

**Phase 2 – Certificate Generation**
- Create certificate templates.
- Generate PDF certificates.
- Generate QR codes.
- Implement SHA-256 hashing.
- Implement AWS KMS signatures.
- Store documents and records.

**Phase 3 – Verification**
- Develop public verification APIs.
- Implement signature verification.
- Implement PDF integrity checking.
- Implement certificate revocation.

**Phase 4 – Bulk Processing**
- Implement CSV uploads.
- Integrate AWS Step Functions.
- Automate certificate generation.
- Integrate Amazon SES.

**Phase 5 – Deployment and Testing**
- Deploy the frontend through CloudFront.
- Deploy backend functions.
- Test the complete workflow.
- Configure CloudWatch and CloudTrail.
- Validate security and privacy.

**Phase 6 – Final Submission**
- Complete GitHub documentation.
- Prepare the architecture diagram.
- Record the application demonstration.
- Record the AWS demonstration.
- Submit the deployed application URL.

## 10. Final Demonstration

Our demonstration will simulate a university organizing an event with 100 participants.

1. An authorized administrator logs into CERTITRUST.
2. The administrator uploads a CSV containing 100 participants.
3. The platform generates 100 PDF certificates.
4. Every certificate receives a unique QR code and digital signature.
5. Certificates are stored in S3 and registered in DynamoDB.
6. Participants receive their certificates through SES.
7. A recruiter scans one certificate's QR code.
8. CERTITRUST confirms its authenticity and active status.
9. We modify a copy of the original digital PDF and upload it.
10. CERTITRUST detects the document modification.
11. The administrator revokes a certificate.
12. A new verification displays REVOKED.

## 11. Expected Impact

CERTITRUST aims to:

- Reduce certificate and document forgery.
- Simplify certificate verification.
- Automate bulk certificate generation.
- Save time for institutions and recruiters.
- Improve trust in physical documents.
- Provide a scalable and secure verification system.

## Our Vision

To establish a trusted digital verification layer for physical certificates, making document authentication faster, more accessible and more reliable.

**CERTITRUST — Issue. Sign. Verify.**

*Built for AWS CodeQuest 2026 – REAL PAPER Track.*

*Think Big. Code Smart. Win Big.*

