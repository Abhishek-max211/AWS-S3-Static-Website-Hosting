# 🌍 Roamly – Travel Agency Website
### AWS S3 Static Website Hosting Project

<p align="center">
  <img src="https://img.shields.io/badge/AWS-Amazon%20S3-orange?logo=amazonaws" />
  <img src="https://img.shields.io/badge/HTML5-E34F26?logo=html5&logoColor=white" />
  <img src="https://img.shields.io/badge/CSS3-1572B6?logo=css3&logoColor=white" />
  <img src="https://img.shields.io/badge/JavaScript-F7DF1E?logo=javascript&logoColor=black" />
  <img src="https://img.shields.io/badge/Deployment-Completed-success" />
</p>

**Roamly** is a modern travel agency website developed using HTML, CSS, and JavaScript and deployed using **Amazon S3 Static Website Hosting**.

This project demonstrates practical cloud deployment skills, including S3 bucket creation, website file management, static website configuration, access permissions, and deployment verification.

The primary objective was to understand how static websites can be hosted using AWS cloud infrastructure while gaining hands-on experience with Amazon S3.

---

## 📸 Project Preview

![Roamly Homepage](screenshots/homepage.png)

*Roamly – Travel Agency Website Homepage*

---

## 🚀 Project Objectives

- Develop a modern travel agency website.
- Understand static website hosting concepts.
- Deploy website files using Amazon S3.
- Configure an S3 bucket for website hosting.
- Understand S3 bucket policies and public access settings.
- Access a website through an AWS static website endpoint.
- Gain practical experience with cloud infrastructure.

## ✨ Features

- Modern travel agency website interface.
- Responsive website layout.
- Travel destination showcase.
- Interactive elements using JavaScript.
- Organized HTML, CSS, and JavaScript files.
- Deployment using Amazon S3.
- Cloud-based static website hosting.

## 🛠️ Technology Stack

| Technology | Purpose |
|---|---|
| HTML5 | Website structure |
| CSS3 | Styling and responsive design |
| JavaScript | Website interactivity |
| Amazon S3 | Static website hosting |
| Git | Version control |
| GitHub | Source code management |

---

## ☁️ AWS Architecture

The project uses Amazon S3 to store and serve static website files.

### Architecture Diagram

```text
             Website Visitor
                    |
                    v
               Web Browser
                    |
                    v
          Amazon S3 Website Endpoint
                    |
                    v
                S3 Bucket
                    |
          +---------+---------+
          |         |         |
          v         v         v
       HTML5      CSS3    JavaScript
          |         |         |
          +---------+---------+
                    |
                    v
             Roamly Website
```

### AWS Services Implemented

| AWS Service | Purpose |
|---|---|
| Amazon S3 | Stores and hosts website files |
| S3 Bucket | Contains website assets |
| Static Website Hosting | Serves the website through an endpoint |
| Bucket Policy | Controls access to website objects |

---

## 📂 Project Structure

```text
Roamly/
│
├── index.html
├── style.css
├── script.js
├── README.md
│
└── screenshots/
    ├── homepage.png
    ├── destinations.png
    ├── s3-bucket.png
    ├── s3-hosting.png
    ├── bucket-policy.png
    └── live-website.png
```

---

## ⚙️ AWS Deployment Process

The website was deployed on Amazon S3 using the following workflow:

**Step 1 – Create S3 Bucket**

Created a globally unique S3 bucket through the AWS Management Console.

**Step 2 – Upload Website Files**

Uploaded the following files:

- index.html
- style.css
- script.js

**Step 3 – Enable Static Website Hosting**

Navigated to the bucket Properties section and enabled Static Website Hosting.

**Step 4 – Configure Index Document**

Set `index.html` as the default index document.

**Step 5 – Configure Permissions**

Configured the necessary bucket permissions and public access settings to allow website visitors to access the static content.

**Step 6 – Access Website Endpoint**

Used the generated S3 website endpoint to access the deployed Roamly website.

**Step 7 – Deployment Verification**

Verified that the website was accessible and its static resources loaded correctly.

---

## 📷 AWS Deployment Evidence

The following screenshots document the actual AWS implementation.

### 1. Roamly Website Homepage

![Roamly Homepage](screenshots/homepage1.png)
![Roamly Homepage](screenshots/homepage2.png)

### 2. Travel Destinations

![Travel Destinations](screenshots/destinations.png)

### 3. Amazon S3 Bucket

![S3 Bucket](screenshots/s3-bucket.png)

### 4. Static Website Hosting Configuration

![S3 Hosting](screenshots/s3-hosting.png)

### 5. S3 Bucket Policy

![Bucket Policy](screenshots/bucket-policy.png)

### 6. Successfully Deployed Website

![Live Website](screenshots/live-website.png)

---

## 🌐 Deployment Status

| Detail | Status |
|---|---|
| Cloud Platform | Amazon Web Services |
| Hosting Service | Amazon S3 |
| Deployment Type | Static Website Hosting |
| Website Deployment | Successfully completed |
| Deployment Evidence | Preserved in repository |
| Current AWS Bucket | Deleted |

**Cost Optimization Note:**

The S3 bucket was intentionally deleted after successful deployment and verification to avoid unnecessary ongoing cloud infrastructure costs.

All website source files, project documentation, and deployment screenshots are preserved in this GitHub repository.

The original AWS website endpoint is no longer active.

---

## 🔐 Security Considerations

- AWS credentials and secret keys must never be uploaded to GitHub.
- Public access should be restricted to the website content that requires it.
- Bucket policies should follow the principle of least privilege.
- Sensitive information should not be stored in frontend JavaScript.
- For production deployments, Amazon CloudFront with HTTPS is recommended.

**Important:** Amazon S3 static website endpoints support HTTP, not HTTPS directly. CloudFront can provide HTTPS support.

---

## 📚 Key Learnings

Through this hands-on project, I gained practical experience with:

- Understanding AWS cloud infrastructure.
- Creating and configuring Amazon S3 buckets.
- Hosting static websites on AWS.
- Uploading and managing website objects.
- Configuring static website hosting.
- Understanding bucket policies and public access.
- Working with AWS website endpoints.
- Deploying and verifying a cloud-hosted website.
- Documenting cloud projects using GitHub.

---

## 🔮 Future Enhancements

| Enhancement | AWS Technology |
|---|---|
| Global content delivery | Amazon CloudFront |
| HTTPS support | AWS Certificate Manager |
| Custom domain | Amazon Route 53 |
| Automated deployment | GitHub Actions |
| Serverless backend | AWS Lambda |
| API integration | Amazon API Gateway |
| Booking data storage | Amazon DynamoDB |

---

## 👨‍💻 Author

**Abhishek Pundir**

Aspiring Cloud & DevOps Engineer

Interested in AWS Cloud Computing, Linux Administration, Networking, Automation, and DevOps.

- GitHub: [GitHub Profile](https://github.com/Abhishek-max211)
- LinkedIn: [LinkedIn Profile](https://www.linkedin.com/in/abhishek-pundir-334473314?)

---

## ⭐ Acknowledgement

This project was developed as part of my hands-on AWS Cloud learning journey to strengthen my understanding of cloud storage, static website hosting, and deployment workflows.

If you find this project useful, consider giving the repository a ⭐.

**Built with ❤️ | Powered by AWS | Roamly Travel Agency**
