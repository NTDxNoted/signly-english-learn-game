# Alphabet Universe (Signly) — Interactive English Learning Platform

> **Học từ vựng tiếng Anh qua tương tác cử chỉ tay 3D & nền tảng đám mây AWS**  
> **Live Demo (AWS Amplify):** [https://main.d3ffvw6ykpsyix.amplifyapp.com](https://main.d3ffvw6ykpsyix.amplifyapp.com)

---

## 1. Kiến trúc Hệ thống trên AWS (AWS Cloud Architecture)

![Signly AWS Architecture](./docs/architecture-overview.png)

Hệ thống được thiết kế theo mô hình Cloud-Native tách biệt Frontend & Backend trên AWS:

- **Frontend Hosting:** **AWS Amplify Hosting** (`ap-southeast-2`) tự động CI/CD từ nhánh `main`.
- **Edge Security & API Acceleration:** **AWS WAF** + **Amazon CloudFront** bảo vệ và phân phối HTTPS tới Backend.
- **Authentication:** **Amazon Cognito** (`us-east-1`) hỗ trợ đăng ký OTP Email, JWT và đăng nhập Google OAuth 2.0 (PKCE S256).
- **Backend Compute & Database:** **Spring Boot REST API** trên **Amazon EC2** (Public Subnet) kết nối **Amazon RDS for PostgreSQL** (Private Subnet) trong `VPC 10.20.0.0/16`.
- **Media & AI Text-to-Speech:** **Amazon Polly** tổng hợp giọng đọc phát âm chuẩn lưu trữ trên **Amazon S3** (cùng ảnh minh họa chủ đề/từ vựng).
- **Operations & Audit:** **AWS Systems Manager**, **Amazon CloudWatch**, **Amazon SNS** và **AWS CloudTrail**.

---

## 2. Cấu trúc Monorepo

```text
signly-english-learn-game/
├── frontend/               # React 19 + TypeScript + Vite + MediaPipe GPU Hand Tracking
│   ├── public/workers/     # Web Worker xử lý cử chỉ tay tốc độ cao (GPU WebGL2 + CPU fallback)
│   ├── src/features/       # Auth, Topics, 5-Word Learning, Gesture Game Session, Progress, Admin
│   └── package.json
├── backend/                # Spring Boot + Java 17 + Spring Security OAuth2 Resource Server
│   ├── src/main/java/      # Controllers, Services, JPA Entities, AWS Cognito/S3/Polly Clients
│   ├── src/main/resources/ # application.properties.example (mẫu cấu hình biến môi trường)
│   ├── docs/               # Tài liệu thiết kế API, Google OAuth2 PKCE & hướng dẫn triển khai EC2
│   └── pom.xml
├── docs/                   # Sơ đồ kiến trúc tổng thể AWS
└── .github/workflows/      # GitHub Actions CI kiểm tra đồng thời cả Frontend & Backend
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
Nếu kết nối trực tiếp kho Monorepo này vào **AWS Amplify**, chỉ cần đặt **App root directory** = `frontend` trong mục *Hosting → Build settings*. Amplify sẽ chỉ tự động build lại khi thư mục `frontend/` có thay đổi và bỏ qua các thay đổi riêng lẻ bên `backend/`.
