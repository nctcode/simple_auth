# Simple Auth

Dự án **Simple Auth** là một ứng dụng **RESTful API** cơ bản sử dụng **Node.js, Express, MongoDB, Mongoose** để thực hiện các chức năng **đăng nhập với session**.

---

## 🚀 Công nghệ sử dụng
- **Node.js + Express** – Web framework  
- **MongoDB + Mongoose** – Database & ORM   
- **cookie-parser** – Xử lý cookie  

---
## 📂 Cấu trúc thư mục
```bash
simple_auth/
│── cookie_auth.js
│── basic_auth.js
│── package.json
│── README.md
```

---
## ⚙️ Cài đặt

```bash
# Clone repo
git clone https://github.com/username/simple_auth.git
cd simple_auth

# Cài đặt dependency
npm install

# Chạy MongoDB (nếu cài local)
mongod

# Start server
npm start
```
Mặc định server chạy tại:

👉 http://localhost:3000 (basic auth)

👉 http://localhost:3001 (cookie auth)

---
## 🔑 API Endpoints
2. Đăng nhập

**Basic Auth** : POST /auth/login

Body JSON:
```bash
{
  "email": "admin",
  "password": "12345"
}
```

**Basic Auth** : POST /login

Body JSON:
```bash
{
  "email": "admin",
  "password": "12345"
}
```
## 📸 Kết quả demo
## Login basic auth
![Login basic auth](public/results/login_basic_auth.png)

## Login cookie auth
![Cookie auth](public/results/login_cookie_auth.png)

## Cookie Postman
![Cookie auth](public/results/cookie_postman.png)

## Cookie Mongo
![Cookie auth](public/results/cookie_mongodb.png)
