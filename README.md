# Serverless Image Resizer

## Overview

This project automatically resizes images uploaded to an Amazon S3 bucket using AWS Lambda. When a user uploads an image, an S3 event triggers a Lambda function that resizes the image to **300 × 300 pixels**, compresses it, and stores the processed image in the `output/` folder of the same S3 bucket.

---

## Features

* Automatically triggered when an image is uploaded to Amazon S3
* Supports JPG, JPEG, PNG, BMP, WebP, and GIF image formats
* Resizes images to **300 × 300 pixels**
* Converts images to JPEG format
* Compresses images to reduce file size
* Stores resized images in the `output/` folder
* Fully serverless architecture

---

## AWS Services Used

* AWS Lambda
* Amazon S3
* AWS IAM

---

## Technologies Used

* Python 3.x
* Boto3
* Pillow (PIL)

---

## Project Workflow

1. Upload an image to the Amazon S3 bucket.
2. Amazon S3 triggers the AWS Lambda function.
3. Lambda downloads the uploaded image.
4. The image is resized to **300 × 300 pixels**.
5. If required, the image is converted to RGB and saved as a JPEG.
6. The resized image is compressed.
7. The processed image is uploaded to the `output/` folder in the S3 bucket.

---



## Example

**Input**

```text
cat.png
```

**Output**

```text
output/cat.jpg
```

---

## Prerequisites

* AWS Account
* Amazon S3 Bucket
* AWS Lambda Function
* IAM Role with S3 access
* Pillow Layer attached to Lambda

---

## Deployment Steps

1. Create an Amazon S3 bucket.
2. Create an AWS Lambda function.
3. Attach the Pillow layer to the Lambda function.
4. Configure an S3 Object Created event to trigger the Lambda function.
5. Upload the `lambda_function.py` code.
6. Upload an image to the S3 bucket.
7. Verify the resized image in the `output/` folder.

---

## Learning Outcomes

* Event-driven serverless architecture
* Amazon S3 event notifications
* AWS Lambda functions
* Image processing using Pillow
* IAM roles and permissions
* Serverless image processing workflow

---

