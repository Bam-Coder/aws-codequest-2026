# aws-codequest-2026
AWS CodeQuest 2026 - Hackathon Project
# CertiTrust – AWS CodeQuest 2026

**Making physical paper certificates easy to verify and difficult to forge.**

## 1. The Problem

Paper certificates are widely used as proof of education, training, and professional achievements. However, they are vulnerable to forgery, modification, duplication, and unauthorized use.

Employers and institutions often have difficulty verifying certificates because they must manually contact the issuing organization. This process is time-consuming and creates opportunities for fraudulent documents to be accepted.

## 2. Our Solution

CertiTrust is an AWS-powered certificate authentication platform that connects physical paper certificates to secure digital records.

Our solution allows institutions to issue certificates with unique QR codes and cryptographic signatures. Anyone can scan the QR code or enter a certificate ID to verify its authenticity.

**We are not replacing paper certificates. We are making them verifiable.**

## 3. Key Features

- Secure certificate issuance for authorized institutions.
- Unique certificate ID and QR code generation.
- Cryptographic digital signatures using AWS KMS.
- Instant public certificate verification.
- Detection of modified certificate information.
- Certificate revocation by authorized issuers.
- Dashboard for managing issued certificates.

## 4. AWS Technologies

| AWS Service | Purpose |
|---|---|
| Amazon Cognito | Issuer authentication |
| AWS Lambda | Backend processing |
| Amazon API Gateway | API management |
| Amazon DynamoDB | Certificate records |
| Amazon S3 | Certificate evidence storage |
| AWS KMS | Cryptographic signing and verification |
| Amazon CloudWatch | Monitoring |
| AWS Amplify | Frontend hosting |

## 5. How It Works

1. An institution issues a certificate through CertiTrust.
2. The platform generates a unique certificate ID and QR code.
3. Certificate information is digitally signed using AWS KMS.
4. The QR code is printed on the physical certificate.
5. An employer scans the QR code.
6. CertiTrust verifies the digital signature and current certificate status.
7. The result indicates whether the certificate is authentic, revoked, invalid, or not found.

## 6. Expected Impact

CertiTrust aims to:
- Reduce academic and professional certificate fraud.
- Simplify certificate verification.
- Save time for employers and institutions.
- Improve trust in physical documents.
- Provide an accessible and scalable verification platform.

## 7. Our Vision

To establish a trusted digital verification layer for physical certificates, making document authentication faster, more accessible, and more reliable.

**Built for AWS CodeQuest 2026 – REAL PAPER Track.**

*Think Big. Code Smart. Win Big.*
