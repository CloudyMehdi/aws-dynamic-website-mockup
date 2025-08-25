![AWS](https://img.shields.io/badge/AWS-Cloud-orange)
![Status](https://img.shields.io/badge/Status-Mockup-blue)
# Dynamic Website Mockup
## Table of Contents
- [Introduction](#introduction)
- [Architecture and Why](#architecture-and-why)
- [Network Flow](#network-flow)
- [Security Preventions](#security-preventions)
- [Evolution](#evolution)
- [Conclusion](#evolution)

## Introduction
This is a conceptual mockup for a 3-tier web application hosted on the cloud, specifically on AWS.
I made this rather simple mockup as part of my internship search to demonstrate my cloud skills and interest in the subject.
It represents a static website architecture with a backend API and a secured database in a professional cloud environment.

## Architecture and Why
- Route 53 : Public DNS -> scalable DNS service with global coverage
- CloudFront : CDN + cache -> low latency, global CDN
- S3 : Frontend file storage, private and only accessible through CloudFront -> high durability static storage
- EC2 : Backend API, in a public subnet with restricted inbound rules -> flexible backend hosting
- RDS : MySQL database -> managed relational database
- VPC : Private network with a public and a private subnet -> to secure the database
- IAM : Permission management -> fine-grained access control
- Security Groups : Network filtering -> virtual firewall rules

![Architecture Diagram](schema.png)
The architecture can also be viewed and edited directly with [draw.io](https://app.diagrams.net/) using the provided `schema.drawio` file.

## Network Flow
Here is how it works :
1. When the user searches for the website in their browser, Route 53 resolves the domain name to CloudFront's distribution, which connects them to the nearest edge location.
2. CloudFront delivers the static content from S3, or forwards requests to EC2 for the dynamic content.
3. EC2 queries RDS in the private subnet for required data.
4. CloudFront returns the response to the user.
In all cases, it is CloudFront that will respond to the user.

## Security preventions
- RDS database is in the private subnet, which means that it is not directly accessible from the Internet; only from EC2.
- EC2 is within a restricted security group: it only allows incoming HTTP/HTTPS requests from CloudFront, outgoing SQL output queries to RDS, and corresponding responses. For testing and setup purposes, we would temporary SSH access may be allowed.
- With IAM, the roles for CloudFront and EC2 allow them to access the files stored in S3. CloudFront uses an Origin Access Control (OAC) or an Origin Access Identity (OAI) to read files from S3. EC2's IAM role may allow it to store logs in S3 or read configuration data.
- There is no direct public access to the HTML files stored in S3: they can only be retrieved through CloudFront, which either serves them directly from S3 or requests dynamic content from EC2.

## Evolution
- Creating a way to deploy the project on AWS via scripts and/or CI/CD pipelines.
- Adding a Load Balancer and an Auto Scaling Group.
- Including a Web Application Firewall.
- Setting up a CloudWatch monitoring setup.
- Integrating Infrastructure as Code (IaC) with AWS CloudFormation or Terraform
- Enabling SSL/TLS certificates via AWS Certificate Manager (ACM)

## Conclusion
This mockup demonstrates my ability to design a secure and functional cloud infrastructure on AWS, applying best practices for networking, storage, and access control. While simplified, it reflects a professional architecture that can be extended for real-world deployments. This project also illustrates my motivation to learn and apply cloud computing concepts in a practical context.

Through this project, I strengthened my understanding of AWS networking, CDN integration, and secure service-to-service communication.
