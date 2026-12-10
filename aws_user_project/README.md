# Cloud Computing and AWS Practical Lab

**Author:** Kaviya R.  
**Focus:** AWS IAM, Amazon EC2, Amazon S3, and basic Linux terminal practice

## Project overview

This repository documents AWS practical activities shown in my *Cloud Computing and AWS* practical record. The screenshots are included as evidence of the activities recorded in that document.

## AWS services and activities documented

### 1. AWS Identity and Access Management (IAM)
- Viewed IAM roles in the AWS Management Console.
- Created an IAM role for an EC2 use case.
- Selected the `AmazonS3FullAccess` managed policy for the role, as shown in the practical record.
- Attached the IAM role to an EC2 instance.

### 2. Amazon Elastic Compute Cloud (EC2)
- Opened the EC2 dashboard and launched an instance.
- Viewed the instance in the EC2 console.
- Modified the instance's IAM role association.
- Opened the instance connection workflow.

### 3. Linux terminal practice
- Connected to the EC2 instance using the console connection workflow shown in the record.
- Practised basic Linux terminal commands. The screenshots document the terminal session; they are not intended as a reusable deployment script.

### 4. Amazon Simple Storage Service (S3)
- Opened the S3 console and viewed the bucket list.

## Evidence

The `screenshots/` folder contains page images exported from my *Cloud Computing and AWS* practical PDF. Each image preserves the corresponding page, including its console screenshots and any visible activity description.

| File | Evidence shown |
|---|---|
| `page-1.png` | Day 4 IAM activity: create an IAM role with `AmazonS3FullAccess` and attach it to an EC2 instance |
| `page-2.png` | IAM role creation and permissions selection |
| `page-3.png` | AWS console and EC2 launch workflow |
| `page-4.png` | EC2 launch workflow and instance list |
| `page-5.png` | EC2 instance details and IAM role attachment workflow |
| `page-6.png` | EC2 connection workflow and Linux terminal screenshots |
| `page-7.png` | Amazon S3 bucket list in the AWS console |

## Learning outcomes

- Understood the purpose of IAM roles and managed policies.
- Practised associating an IAM role with an EC2 instance.
- Explored the EC2 instance launch and connection workflow.
- Practised basic Linux commands in an EC2 terminal.
- Explored the Amazon S3 console and bucket list.

## Scope and clarification

This repository is a practical-work record with screenshots. It is **not** a deployable application, a live working prototype, or an AWS-issued certification. The screenshots document the activities visible in the supplied practical record; they do not by themselves prove that the AWS resources are still running.
