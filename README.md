# 📁 File Sharing System

A full-stack **secure file-sharing application** built using **Node.js, Express, MongoDB, Cloudinary, React, Recoil, and Axios**.  
The system allows users to upload files, generate short URLs, and share files via email with automated cleanup of expired links.

---

## 🚀 Features

### 🔒 Secure File Upload & Sharing  
- Upload files securely with Multer  
- Generate **short URLs** for easy access  
- Share files directly via **email**  
- Track file metadata and expiration time  

### ☁️ Cloud Storage  
- Files stored on **Cloudinary**  
- Metadata stored in **MongoDB using Mongoose**

### ⏱ Automated Expiry  
- **Node-Cron** removes expired files from Cloudinary & MongoDB automatically

### 🖥 Full-Stack Architecture  
- **Backend:** Node.js, Express, Multer, JWT, Bcrypt, Nodemailer  
- **Frontend:** React.js, Recoil, Axios  
- **Database:** MongoDB  

---

## 🧱 Tech Stack

| Layer        | Technologies |
|--------------|-------------|
| **Frontend** | React, Recoil, Axios |
| **Backend**  | Node.js, Express, Multer, JWT, Bcrypt, Nodemailer |
| **Database** | MongoDB, Mongoose |
| **Storage**  | Cloudinary |
| **Scheduler** | Node-Cron |

---

## 📦 Installation & Setup

### 1️⃣ Clone the Repository  
```bash
git clone <your-repo-link>
cd file-sharing-system
