# HƯỚNG DẪN DEPLOY PROJECT BẰNG DOCKER 
Hướng dẫn này được thực hiện với backend sử dụng Express và Frontend là React (Vite)

## A. BACK-END (Express)
# Deploy Express Application with Docker

### 1. Giới thiệu

Tài liệu này hướng dẫn **từng bước** cách **đóng gói (containerize) và deploy một ứng dụng Express.js bằng Docker**. Nội dung phù hợp cho:

* Đồ án / Capstone / SEP
* Project Node.js – Express thực tế
* Môi trường triển khai production cơ bản

---

### 2. Yêu cầu hệ thống

Trước khi bắt đầu, đảm bảo máy của bạn đã cài:

* **Docker** (>= 20.x)
* **Docker Compose** (>= v2)
* **Node.js** (chỉ cần cho phát triển local)

Kiểm tra nhanh:

```bash
docker -v
docker compose version
```

---

### 3. Cấu trúc thư mục backend

```text
backend/
 ├─ index.js
 ├─ package.json
 ├─ package-lock.json
 └─ Dockerfile
```

---

### 4. Chuẩn bị Express Application

#### 4.1 File `index.js`

```js
const express = require("express");
const cors = require("cors");

const app = express();
app.use(cors());
app.use(express.json());

app.get("/", (req, res) => {
  res.json({
    message: "Express API is running",
    success: true,
  });
});

const PORT = 5000;
app.listen(PORT, () => {
  console.log(`Server running on port ${PORT}`);
});
```

---

#### 4.2 File `package.json`

```json
{
  "name": "express-backend",
  "version": "1.0.0",
  "main": "index.js",
  "scripts": {
    "start": "node index.js"
  },
  "dependencies": {
    "cors": "^2.8.5",
    "express": "^4.19.2"
  }
}
```

---

### 5. Tạo Dockerfile cho Express

#### 5.1 File `Dockerfile`

```dockerfile
FROM node:20-alpine

WORKDIR /app

COPY package*.json ./
RUN npm install --production

COPY . .

EXPOSE 5000

CMD ["npm", "start"]
```

#### 5.2 Giải thích Dockerfile

* `node:20-alpine`: image Node.js nhẹ, phù hợp production
* `WORKDIR /app`: thư mục làm việc trong container
* `npm install --production`: chỉ cài dependency cần thiết
* `EXPOSE 5000`: khai báo cổng API
* `CMD`: lệnh khởi động server

---

### 6. Build và chạy container Express

#### 6.1 Build image

```bash
docker build -t express-backend .
```

#### 6.2 Chạy container

```bash
docker run -d -p 5000:5000 --name express_api express-backend
```

Kiểm tra:

* Truy cập: `http://localhost:5000`
* Kết quả mong đợi:

```json
{
  "message": "Express API is running",
  "success": true
}
```

---

### 7. Các lỗi thường gặp

#### ❌ Container chạy nhưng không truy cập được API

Nguyên nhân:

* Sai port
* Chưa `EXPOSE` đúng

Giải pháp:

* Kiểm tra `EXPOSE 5000`
* Kiểm tra mapping `-p 5000:5000`

---

#### ❌ Lỗi CORS khi frontend gọi API

Giải pháp:

```js
app.use(cors());
```

---

#### ❌ Thay đổi code nhưng container không cập nhật

Giải pháp:

```bash
docker stop express_api
docker rm express_api
docker build -t express-backend .
docker run -d -p 5000:5000 express-backend
```

---

### 8. Best Practices khi deploy Express bằng Docker

* Không dùng `npm run dev` trong production
* Không hardcode biến môi trường
* Sử dụng `.env` cho config (PORT, DB, JWT)
* Tách backend thành container riêng

---

### 9. Mở rộng

Sau khi hoàn thành bước này, bạn có thể:

* Kết hợp với **Docker Compose**
* Thêm **MongoDB / MySQL container**
* Kết nối với **React frontend**
* Deploy lên **VPS / Cloud**

---

### 10. Kết luận

Việc deploy Express bằng Docker giúp:

* Chuẩn hóa môi trường chạy
* Dễ triển khai và bảo trì
* Phù hợp với tiêu chuẩn công nghiệp và đồ án Capstone

---

**Author**: Backend Deployment Guide

## B. FRONT-END (React (Vite))
### 1. Giới thiệu

Tài liệu này hướng dẫn **từng bước** cách **build và deploy một ứng dụng React (sử dụng Vite) bằng Docker**. Nội dung phù hợp cho:

* Đồ án / Capstone / SEP
* React Frontend kết nối với Express API
* Môi trường production cơ bản

---

### 2. Yêu cầu hệ thống

Trước khi bắt đầu, đảm bảo máy của bạn đã cài:

* **Docker** (>= 20.x)
* **Docker Compose** (>= v2)
* **Node.js** (chỉ cần cho phát triển local)

Kiểm tra nhanh:

```bash
docker -v
docker compose version
```

---

### 3. Cấu trúc thư mục frontend

```text
frontend/
 ├─ src/
 ├─ public/
 ├─ index.html
 ├─ package.json
 ├─ vite.config.js
 ├─ Dockerfile
 └─ .env.production
```

---

### 4. Chuẩn bị biến môi trường

#### 4.1 File `.env.production`

```env
VITE_API_URL=http://backend:5000
```

**Lưu ý quan trọng**:

* Không dùng `localhost` trong Docker
* `backend` là **service name** trong Docker Compose

---

### 5. Code React gọi API

#### 5.1 Ví dụ `src/App.jsx`

```jsx
import { useEffect, useState } from "react";

function App() {
  const [message, setMessage] = useState("");
  const [success, setSuccess] = useState("");
  const [error, setError] = useState("");

  useEffect(() => {
    fetch(import.meta.env.VITE_API_URL)
      .then((res) => res.json())
      .then((data) => {
        setMessage(data.message);
        setSuccess(data.success);
      })
      .catch(() => {
        setError("Không kết nối được backend");
      });
  }, []);

  return (
    <div style={{ padding: 24 }}>
      <h1>React + Docker</h1>

      {error && <p style={{ color: "red" }}>{error}</p>}
      {message && <p>{message}</p>}
      {success && <p style={{ color: "green" }}>{success}</p>}
    </div>
  );
}

export default App;
```

---

### 6. Tạo Dockerfile cho React

#### 6.1 File `Dockerfile`

```dockerfile
# Stage 1: Build React
FROM node:20-alpine AS build
WORKDIR /app

COPY package*.json ./
RUN npm install

COPY . .
RUN npm run build

# Stage 2: Serve bằng Nginx
FROM nginx:alpine
COPY --from=build /app/dist /usr/share/nginx/html

EXPOSE 80
CMD ["nginx", "-g", "daemon off;"]
```

---

### 7. Build và chạy React container

#### 7.1 Build image

```bash
docker build -t react-frontend .
```

#### 7.2 Chạy container

```bash
docker run -d -p 3000:80 --name react_app react-frontend
```

Truy cập:

* `http://localhost:3000`

---

### 8. Các lỗi thường gặp

#### ❌ React trắng trang

Nguyên nhân:

* Chạy `npm run dev` trong Docker

Giải pháp:

* Luôn dùng `npm run build` và Nginx để serve

---

#### ❌ Không gọi được API

Nguyên nhân:

* Dùng `localhost` trong code

Giải pháp:

```env
VITE_API_URL=http://backend:5000
```

---

#### ❌ Biến môi trường không có hiệu lực

Nguyên nhân:

* Chưa rebuild image sau khi đổi `.env.production`

Giải pháp:

```bash
docker build --no-cache -t react-frontend .
```

---

### 9. Best Practices khi deploy React bằng Docker

* Không commit file `.env.production` chứa secret
* Luôn build React trước khi deploy
* Dùng Nginx cho production
* Tách frontend thành container riêng

---

### 10. Kết luận

Việc deploy React bằng Docker giúp:

* Chuẩn hóa môi trường frontend
* Dễ kết nối với backend
* Phù hợp tiêu chuẩn đồ án và thực tế

---

**Author**: Frontend Deployment Guide
(Tài liệu này có thể có sai sót, có thể góp ý để hoàn thiện hơn)
