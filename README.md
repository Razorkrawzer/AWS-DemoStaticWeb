# AWS-DemoStaticWeb
Demo project using AWS to deploy a static website

Static website deployed on AWS using:
- **S3** — static file storage
- **CloudFront** — global CDN with caching and HTTPS
- **IAM** — permission and access management
- **ACM** — free SSL certificate

## Production URL 
https://dzlwjbcca30ay.cloudfront.net

## Architecture
User → CloudFront (CDN) → S3 Bucket (origin)

## Screenshots  

<img width="1052" height="363" alt="Screenshot 2026-04-12 at 10 28 28 p m" src="https://github.com/user-attachments/assets/4a00ee93-e88f-435a-9621-dff9942004a7" />

<img width="1501" height="273" alt="Screenshot 2026-04-12 at 10 27 28 p m" src="https://github.com/user-attachments/assets/5184ff4c-db4d-433a-9313-87b3e3639efc" />



## What I Learned
- Configuring bucket policies in S3
- Creating CloudFront distributions
- Managing IAM users using the principle of least privilege
