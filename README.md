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

## What I Learned
- Configuring bucket policies in S3
- Creating CloudFront distributions
- Managing IAM users using the principle of least privilege
