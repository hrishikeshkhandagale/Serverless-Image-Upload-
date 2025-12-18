# 📸 Serverless Image Uploader (AWS)

## 🔹 Project Overview

This project is a **Serverless Image Uploader** where users upload images from a frontend application, and the images are stored in **AWS S3**. The backend is completely serverless, built using **AWS Lambda** and **API Gateway**.

This project is useful for cloud learning, DevOps practice, and as a strong portfolio/resume project.

---

## 🏗️ Architecture

**Flow:**
Frontend (HTML/JavaScript) → API Gateway → Lambda Function → S3 Bucket

---

## 🧰 Technologies Used

* AWS S3 (Image Storage)
* AWS Lambda (Backend Processing)
* AWS API Gateway (REST API)
* IAM (Roles & Permissions)
* HTML, CSS, JavaScript (Frontend)
* Terraform / AWS Console (Infrastructure)

---

## 📁 Project Structure

```
serverless-image-uploader/
│
├── lambda/
│   └── upload_image.py
│
├── frontend/
│   └── index.html
│
├── terraform/   (optional)
│   ├── main.tf
│   ├── variables.tf
│   └── outputs.tf
│
└── README.md
```

---

## 🚀 Step-by-Step Implementation

### Step 1️⃣: Create S3 Bucket

* Created an S3 bucket to store uploaded images
* Enabled public access (optional)
* Configured CORS to allow frontend access
![alt text](image.png)

---

### Step 2️⃣: Create IAM Role for Lambda

* Assigned required permissions to Lambda:

  * `s3:PutObject`
  * `s3:GetObject`
  * `logs:*`

![alt text](image-1.png)
---

### Step 3️⃣: Create Lambda Function

* Developed a Lambda function using Python
* Accepts image data from API Gateway
* Uploads images to the S3 bucket

![alt text](image-2.png)

**Key Features:**

* Handles Base64-encoded images
* Generates unique file names
* Includes basic error handling

---

### Step 4️⃣: Create API Gateway

* Created a REST API
* Configured POST method
* Integrated API Gateway with Lambda
* Enabled CORS support
![alt text](image-3.png)

---

### Step 5️⃣: Frontend (Hosted on S3)

* Built a simple HTML + JavaScript frontend
* Allows users to select and upload images
* Frontend communicates with API Gateway endpoint
* Hosted frontend files on S3
![alt text](image-4.png)

---

## 🌐 API Endpoint

```
POST https://j40txzoy4m.execute-api.ap-south-1.amazonaws.com/prod
```

---

## 🧪 Testing

* Uploaded images via browser frontend
* Verified images were successfully stored in S3
* Checked Lambda logs in CloudWatch
![alt text](image-5.png)

---

## ✅ Output

* Users can upload images from the frontend
* Images are securely stored in S3
* Fully serverless and scalable architecture
![alt text](image-6.png)

---

## 📌 Key Learnings

* Practical implementation of serverless architecture
* Integration of Lambda with API Gateway
* Managing S3 permissions and CORS
* Basic API security concepts

---

## 📄 Use Cases

* Image upload applications
* Profile picture upload systems
* Static websites with serverless backend APIs

---

## 👨‍💻 Author

**Hrishikesh Khandagale**
AWS | DevOps | 

---

