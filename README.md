# 🖼️ AWS Image Resizer

A fast, serverless, and highly scalable microservice designed to handle on-demand image uploading and automatic resizing. Built using an event-driven AWS architecture, this application processes and optimizes image dimensions instantly without managing continuous server infrastructure.

This project provides an automated solution for modern web applications that require various image sizes (e.g., thumbnails, mobile layouts, desktop banners). Instead of straining frontend resources or running a heavy, idle server, this platform uses serverless computation to intercept image uploads, resize them efficiently, and store them for quick asset delivery.

---

## ✨ Features

- **Automated Image Processing:** Automatically generates multiple output dimensions (e.g., Thumbnail, Medium, Large) from a single master upload.
- **Secure Direct Uploads:** Generates presigned URLs, allowing clients to upload heavy media files safely and directly to cloud storage.
- **Aspect Ratio Preservation:** Resizes images intelligently while maintaining original constraints to prevent squishing or distortion.
- **Pay-Per-Use Scaling:** Zero idle server maintenance fees; the system scales up instantly during high traffic spikes and costs $0 when idle.

---

## 🛠️ AWS Services Used

*   **Amazon S3:** Operates two separate storage buckets: an **Ingest Bucket** for raw, high-resolution source images, and a **Processed Bucket** for storing optimized, resized variants.
*   **AWS Lambda:** Executes the backend image manipulation code (utilizing optimized compression engines like `sharp` or `Pillow`) instantly when triggered by database or file system events.
*   **Amazon API Gateway:** Exposes secure REST endpoints enabling the frontend user interface to request secure upload tokens or query image URLs.
*   **Amazon DynamoDB (Optional):** Stores image profile metadata, tracking upload timestamps, original file sizes, and paths to processed image variants.

---

## ⚙️ How It Was Implemented
### 1. Direct-to-S3 Upload Pipeline
To avoid loading down backend APIs with massive file streams, the frontend talks to an **Amazon API Gateway** endpoint. This routes to an **AWS Lambda** function that securely generates an isolated **Amazon S3 Presigned URL**. The client web browser then uses this temporary token to upload the raw image directly into the **S3 Ingest Bucket**.

### 2. Event-Driven Compute Trigger
Once the raw image is successfully written to the S3 Ingest Bucket, an automated **S3 Event Notification** (`s3:ObjectCreated:*`) instantly triggers our core image-processing **AWS Lambda** microservice. This function operates completely asynchronously in the background.

### 3. Serverless Image Manipulation Engine
The triggered Lambda function streams the raw image data out of S3 into its lightweight virtual memory runtime. Using a powerful image processing library (such as **Sharp** for Node.js or **Pillow** for Python), it scripts down the image files into pre-configured dimensions (e.g., `150x150` for profile thumbnails, `800x600` for main feeds).

### 4. Optimized Asset Storage
The newly generated, compressed image variants are instantly pushed out into the separate **S3 Processed Bucket** with clean, predictable folder pathways (e.g., `/thumbnails/image123.jpg`). The file resources are now saved, optimized, and ready to be served back directly to user profiles.
