# Alphabet Universe (Signly) — Interactive English Learning Platform

> **Học từ vựng tiếng Anh qua tương tác cử chỉ tay 3D & nền tảng đám mây AWS**  
> **Live Demo (AWS Amplify):** <https://main.d3ffvw6ykpsyix.amplifyapp.com>  
> **Video Demo (YouTube):** <https://youtu.be/9OHaWDznOig>  
> **HTTPS API & Swagger UI (CloudFront):** <https://dbnmkfeh4hw8u.cloudfront.net/swagger-ui/index.html>  
> **FCAJ Internship Report (GitHub Pages):** <https://ntdxnoted.github.io/fcaj-internship-report/>

---

## 1. Kiến trúc Hệ thống trên AWS (AWS Cloud Architecture)

![Signly AWS Architecture](./docs/architecture-overview.png)

Hệ thống được thiết kế theo mô hình Cloud-Native tách biệt Frontend & Backend trên AWS (17 luồng tích hợp):

- **Frontend Hosting (`ap-southeast-2` — Sydney):** **AWS Amplify (Frontend)** tự động build & deploy giao diện **TypeScript và CSS** từ nhánh `main` trên GitHub (luồng `1–2`).
- **Authentication (`us-east-1` — N. Virginia):** **Amazon Cognito** hỗ trợ đăng ký OTP Email, JWT và đăng nhập Google OAuth 2.0 (PKCE S256) (luồng `3`, `7`).
- **HTTPS API Edge & Protection (Global):** **Amazon CloudFront (HTTPS API Proxy)** kết hợp **AWS WAF (on the API CloudFront)** làm lớp HTTPS Reverse Proxy riêng cho Backend API trên EC2 `:8080` (tắt cache cho dữ liệu cá nhân, tránh lỗi *Mixed Content*) (luồng `4–5`).
- **Backend Compute, Storage & Database (`VPC 10.20.0.0/16` — `us-east-1`):** **Spring Boot 4.1.1 REST API** chạy trên **Amazon EC2** (`t3.small`, Public Subnet `10.20.1.0/24`) kèm **Amazon EBS** (`16 GiB gp3`, mã hóa) kết nối nội bộ qua mạng riêng tới **Amazon RDS for PostgreSQL** (`db.t4g.micro`, Private Subnet `10.20.11.0/24`) (luồng `6`, `11–12`).
- **Media, Private S3 Routing & AI Text-to-Speech:** **Amazon EC2** gọi **Amazon Polly** (`Joanna`, luồng 2 chiều `8`) để tổng hợp phát âm MP3 rồi đẩy ảnh/MP3 lên **Amazon S3** (`wordmotion-topic-images`) thông qua **VPC Endpoint (S3 Gateway — `alphabet-lab-s3-gateway`, `$0,00`)** không cần NAT Gateway (luồng `9`); trình duyệt tải trực tiếp media từ S3 qua Presigned URL 15 phút (luồng `10`).
- **Operations & Audit (`us-east-1`):** **AWS Systems Manager** (Session Manager không mở SSH `22`), **Amazon CloudWatch** + **Amazon SNS** (cảnh báo CPU/RAM/Disk qua email), và **AWS CloudTrail** lưu log kiểm toán vào **Amazon S3 (Logs)** (luồng `13–17`).

---

## 2. Cấu trúc Monorepo

```text
signly-english-learn-game/
├── frontend/               # TypeScript + CSS + Vite + MediaPipe GPU Hand Tracking
│   ├── public/workers/     # Web Worker nhận diện cử chỉ tay (GPU WebGL2 + CPU fallback)
│   ├── src/features/       # Auth, Topics, 5-Word Learning, Gesture Game Session, Progress, Admin
│   └── package.json
├── backend/                # Spring Boot 4.1.1 + Java 17 + Spring Security OAuth2 Resource Server
│   ├── src/main/java/      # Controllers, Services, JPA Entities, AWS Cognito/S3/Polly Clients
│   ├── src/main/resources/ # application.properties.example (mẫu cấu hình biến môi trường)
│   ├── docs/               # Tài liệu thiết kế API, Google OAuth2 PKCE & hướng dẫn triển khai EC2
│   └── pom.xml
├── docs/
│   └── architecture-overview.png  # Sơ đồ kiến trúc tổng thể 17 luồng trên AWS
└── .github/workflows/
    └── ci.yml              # GitHub Actions CI kiểm tra đồng thời Frontend & Backend
```

---

## 3. Hướng dẫn Chạy Dự án ở Môi trường Local

### 3.1. Chạy Backend (`backend/`)
1. Yêu cầu **JDK 17+** và **PostgreSQL**.
2. Tạo file cấu hình từ file mẫu:
   ```bash
   cd backend
   cp .env.example .env
   cp src/main/resources/application.properties.example src/main/resources/application.properties
   ```
3. Điền thông số kết nối Database & AWS (`DB_URL`, `DB_USERNAME`, `DB_PASSWORD`, `AWS_COGNITO_CLIENT_ID`, `AWS_S3_BUCKET`, ...) vào `.env` / `application.properties`.
4. Khởi chạy server tại cổng `8080`:
   ```bash
   ./mvnw spring-boot:run
   ```

### 3.2. Chạy Frontend (`frontend/`)
1. Yêu cầu **Node.js 20+ (khuyến nghị Node 22)**.
2. Cài đặt thư viện và cấu hình biến môi trường:
   ```bash
   cd frontend
   cp .env.example .env
   npm install
   ```
3. Chạy máy chủ phát triển hoặc bộ kiểm thử:
   ```bash
   npm run dev        # Mở giao diện tại http://localhost:3000
   npx vitest run     # Chạy 185 bài kiểm thử tự động
   npm run build      # Kiểm tra TypeScript & đóng gói bản Production
   ```

---

## 4. Triển khai AWS Amplify với Monorepo (Tùy chọn)
Nếu kết nối trực tiếp kho Monorepo này vào **AWS Amplify**, đặt **App root directory** = `frontend` trong mục *Hosting → Build settings*. Amplify sẽ tự động build lại khi thư mục `frontend/` có thay đổi và bỏ qua các thay đổi riêng lẻ bên `backend/`.
