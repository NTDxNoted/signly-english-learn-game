# Tài liệu Kiến trúc AWS & Quy trình Triển khai Hệ thống Signly (Alphabet Universe)

> **Mục đích tài liệu:**  
> 1. Giúp thành viên trong nhóm hiểu **toàn bộ luồng triển khai thực tế (step-by-step)** từ GitHub → AWS Amplify → AWS CloudFront → AWS EC2 → Cognito / S3 / Polly / Supabase.  
> 2. Cung cấp **đặc tả kỹ thuật chuẩn (Nodes, Edges, Ports, Protocols, Security Boundaries)** để **con người hoặc công cụ AI (Draw.io AI, Eraser.io, Mermaid, Lucidchart, ChatGPT/Claude)** đọc vào là vẽ được ngay sơ đồ **AWS Architecture Diagram** chính xác 100%.

---

## 1. Bảng Tổng hợp các Thành phần Thực tế Đã Triển khai (System Inventory)

| Lớp (Layer) | Dịch vụ / Công nghệ | Định danh / Endpoint thực tế | Vai trò trong hệ thống |
|---|---|---|---|
| **Source Control & CI/CD** | GitHub (`NTDxNoted/english-learn-game-FE`) | Nhánh `main` | Lưu mã nguồn Frontend (`React 19 + TypeScript + Vite 8`). Khi có `git push`, kích hoạt webhook sang AWS Amplify. |
| **Frontend Hosting & CDN** | **AWS Amplify Hosting** (chạy trên hạ tầng S3 + CloudFront của AWS) | App ID: `d3ffvw6ykpsyix`<br>URL: `https://main.d3ffvw6ykpsyix.amplifyapp.com` | Tự động build trên container Node 22 (`npm ci && npm run build`), phân phối bundle tĩnh `dist/` và Web Worker nhận diện cử chỉ tay (`MediaPipe`) qua HTTPS toàn cầu. |
| **API Edge / HTTPS Reverse Proxy** | **Amazon CloudFront** | Domain: `https://dbnmkfeh4hw8u.cloudfront.net`<br>API Base: `https://dbnmkfeh4hw8u.cloudfront.net/api` | Đứng trước EC2 để cấp **HTTPS/TLS hợp lệ**, chống lỗi trình duyệt chặn *Mixed Content*, chuyển tiếp toàn bộ HTTP methods (`GET, POST, PUT, PATCH, DELETE, OPTIONS`) và headers (`Authorization`, `Origin`) về EC2 cổng `8080`. |
| **Backend Compute** | **Amazon EC2** (`us-east-1`, Amazon Linux 2023, `t3.small`) | Public IPv4: `44.203.247.65`<br>Public DNS: `ec2-44-203-247-65.compute-1.amazonaws.com`<br>Port: `0.0.0.0:8080` | Chạy `backend-0.0.1-SNAPSHOT.jar` (`Spring Boot 4.1.1`, runtime `Amazon Corretto Java 21`) dưới dạng dịch vụ ngầm `systemd` (`alphabet-backend.service`). |
| **Identity & Auth** | **Amazon Cognito User Pool** (`us-east-1`) | Pool ID: `us-east-1_i2fjAyM0t`<br>Client ID: `2ggkvcbqmfdbni8n7fe1g83sqm`<br>Hosted UI: `https://us-east-1i2fjaym0t.auth.us-east-1.amazoncognito.com` | Quản lý đăng ký, xác thực OTP email, đăng nhập mật khẩu, Google OAuth2 (Authorization Code + PKCE S256), phát hành & xác thực chữ ký JWT (`RS256` qua JWKS). |
| **Object Storage** | **Amazon S3** | Prefix: `topic-images/*` và `vocabulary-audio/*` | Lưu trữ hình ảnh chủ đề và file âm thanh MP3 phát âm từ vựng; cấp quyền đọc tạm thời cho trình duyệt qua **Presigned GET URL**. |
| **Text-to-Speech AI** | **Amazon Polly** (`us-east-1`) | Action: `polly:SynthesizeSpeech` | Tự động tổng hợp giọng đọc tiếng Anh bản xứ (MP3) khi Admin tạo/cập nhật từ vựng rồi đẩy sang S3. |
| **IAM & Security** | **AWS IAM Role & Security Group** | Role: `AlphabetUniverseEc2BackendRole`<br>SG: `alphabet-backend-sg` (Inbound `22`, `8080`) | Cấp quyền tạm thời (Instance Metadata IMDSv2) cho EC2 gọi S3, Polly, Cognito (`AdminDisableUser`/`AdminEnableUser`) mà không cần lưu khóa cứng trong code. |
| **Primary Database** | **PostgreSQL (Supabase)** | Kết nối qua `jdbc:postgresql://...:5432/postgres?sslmode=require` (Session Pooler IPv4, HikariCP pool = 3) | Lưu thông tin người dùng đồng bộ từ Cognito, chủ đề, từ vựng, tiến trình học theo nhóm 5 từ, phiên chơi (`game_sessions`), lịch sử lượt đoán và bảng xếp hạng/streak. |
| **External Dictionary API** | **Merriam-Webster API** | HTTPS REST API | Tra cứu phiên âm chuẩn quốc tế (IPA) tự động khi Admin thêm từ vựng mới. |

---

## 2. Sơ đồ Kiến trúc AWS (Mermaid Diagram — Dùng trực tiếp hoặc đưa cho AI vẽ lại)

```mermaid
flowchart TB
    actor["👤 Người học / Admin<br/>(Trình duyệt Web + Webcam MediaPipe)"]
    dev["💻 Developer<br/>(Git Push / SSH & SCP)"]
    gh["🐙 GitHub Repository<br/>(NTDxNoted/english-learn-game-FE)"]

    subgraph AWS["☁️ AWS Cloud (Region: us-east-1 — N. Virginia)"]
        subgraph FE_Layer["1. Frontend Edge & CI/CD"]
            amplify["AWS Amplify Hosting<br/>(Node 22 Build & CDN)<br/>https://main.d3ffvw6ykpsyix.amplifyapp.com"]
        end

        subgraph API_Edge["2. Backend HTTPS Edge"]
            cf_be["Amazon CloudFront Distribution<br/>(TLS Termination • CachingDisabled • AllViewerExceptHostHeader)<br/>https://dbnmkfeh4hw8u.cloudfront.net"]
        end

        subgraph VPC["3. VPC & Public Subnet (us-east-1)"]
            igw["Internet Gateway"]
            subgraph SG["Security Group (Inbound: TCP 22, TCP 8080)"]
                ec2["Amazon EC2 t3.small (Amazon Linux 2023)<br/>IP: 44.203.247.65:8080<br/>systemd: Spring Boot 4.1.1 (Corretto Java 21)"]
            end
        end

        subgraph AWS_Managed["4. AWS Managed Services"]
            iam["IAM Instance Role<br/>(AlphabetUniverseEc2BackendRole)"]
            cognito["Amazon Cognito User Pool<br/>(us-east-1_i2fjAyM0t)<br/>Email OTP + Google OAuth2 PKCE + JWKS"]
            s3["Amazon S3 Bucket<br/>(topic-images/* • vocabulary-audio/*)"]
            polly["Amazon Polly<br/>(SynthesizeSpeech MP3)"]
        end
    end

    subgraph External["🌐 External Cloud Services"]
        supabase[("Supabase PostgreSQL<br/>(TLS Port 5432 • HikariCP)")]
        google["Google Identity Provider<br/>(OAuth 2.0)"]
        merriam["Merriam-Webster Dictionary API<br/>(Tra cứu phiên âm IPA)"]
    end

    %% CI/CD & Deploy Flows
    dev -->|"1. git push origin main"| gh
    gh -->|"2. Auto-build Webhook"| amplify
    dev -->|"3. SCP .jar & SSH (Port 22)"| ec2

    %% User -> Frontend & Auth Flows
    actor -->|"4. Truy cập Web HTTPS + SPA Rewrite 200"| amplify
    actor <-->|"5a. Redirect Google Sign-In (/oauth2/authorize & /callback)"| cognito
    cognito <-->|"5b. Federated Login"| google

    %% Frontend -> Backend API Flow
    actor -->|"6. REST API (/api/**) + Bearer AccessToken (HTTPS)"| cf_be
    cf_be -->|"7. Forward HTTP :8080 (ec2-44-203-247-65...)"| igw
    igw --> ec2

    %% Backend Internal & Outbound Flows
    iam -.->|"Cấp quyền tạm thời IMDSv2"| ec2
    ec2 -->|"8a. SDK Auth / AdminBlock & Verify JWKS"| cognito
    ec2 -->|"8b. Генерация giọng đọc MP3"| polly
    ec2 -->|"8c. Upload ảnh/MP3 & Ký Presigned URL"| s3
    ec2 -->|"8d. JDBC over TLS (JPA/Hibernate)"| supabase
    ec2 -->|"8e. Tra cứu IPA (HTTPS)"| merriam

    %% Direct Media Playback
    actor -->|"9. Tải ảnh chủ đề & Phát MP3 trực tiếp qua Presigned URL"| s3
```

---

## 3. Giải thích Step-by-Step Cách Chúng ta Đã Triển khai & Kết nối (Để Thuyết trình / Vẽ Luồng)

### Bước 1: Triển khai Backend Spring Boot lên Amazon EC2 (`44.203.247.65:8080`)
1. **Hạ tầng máy chủ:** Khởi tạo máy ảo **EC2 `t3.small`** chạy **Amazon Linux 2023** trong Public Subnet (`us-east-1`), mở Security Group cho cổng `22` (SSH quản trị) và cổng `8080` (Spring Boot REST API).
2. **Bảo mật quyền AWS:** Gắn **IAM Role (`AlphabetUniverseEc2BackendRole`)** cho EC2 (hoặc cấu hình biến môi trường bảo mật `chmod 600` tại `/etc/alphabet/backend.env`) với quyền tối thiểu:
   - `s3:GetObject`, `s3:PutObject` trên 2 thư mục `topic-images/*` và `vocabulary-audio/*`.
   - `polly:SynthesizeSpeech` tại `us-east-1`.
   - `cognito-idp:AdminDisableUser`, `cognito-idp:AdminEnableUser` trên User Pool `us-east-1_i2fjAyM0t`.
3. **Đóng gói & Chạy ngầm 24/7:**
   - Đóng gói `backend-0.0.1-SNAPSHOT.jar` bằng Maven (`./mvnw -DskipTests clean package`), đẩy lên `/opt/alphabet/backend.jar`.
   - Cấu hình tách biệt ngoài JAR tại `/etc/alphabet/application-ec2.properties` (`server.address=0.0.0.0`, `server.port=8080`) và `/etc/alphabet/backend.env` (chứa chuỗi kết nối JDBC Supabase, Cognito, CORS).
   - Chạy bằng `systemd` (`alphabet-backend.service`) dưới user hệ thống `alphabet` không có quyền root, tự động khởi động lại nếu gặp sự cố (`Restart=on-failure`).

---

### Bước 2: Bọc HTTPS cho EC2 bằng Amazon CloudFront (`https://dbnmkfeh4hw8u.cloudfront.net`)
- **Vấn đề kỹ thuật:** EC2 chạy HTTP thuần ở `http://44.203.247.65:8080`, trong khi Frontend trên AWS Amplify chạy `https://`. Trình duyệt hiện đại chặn hoàn toàn việc trang `https://` gọi API `http://` (**lỗi Mixed Content**), đồng thời webcam `MediaPipe` và `Cognito OAuth2` đều bắt buộc `https://`.
- **Giải pháp thuần AWS:** Đặt một **CloudFront Distribution (`dbnmkfeh4hw8u.cloudfront.net`)** đứng trước EC2:
  - **Custom Origin:** `ec2-44-203-247-65.compute-1.amazonaws.com`, giao thức `HTTP only`, cổng `8080`, timeout `60s`.
  - **Viewer Protocol Policy:** `Redirect HTTP to HTTPS` (mã hóa TLS đầu cuối giữa trình duyệt người dùng và CloudFront).
  - **Allowed HTTP Methods:** `GET, HEAD, OPTIONS, PUT, POST, PATCH, DELETE` (hỗ trợ đầy đủ REST API và CORS preflight `OPTIONS`).
  - **Cache Policy:** `CachingDisabled` (không lưu đệm kết quả động của API).
  - **Origin Request Policy:** `AllViewerExceptHostHeader` (chuyển tiếp nguyên vẹn `Authorization: Bearer <token>`, `Origin`, `Content-Type` và query string về Spring Boot).

---

### Bước 3: Triển khai Frontend tự động lên AWS Amplify (`https://main.d3ffvw6ykpsyix.amplifyapp.com`)
1. **Nối CI/CD với GitHub:** Liên kết trực tiếp kho mã nguồn `NTDxNoted/english-learn-game-FE` (nhánh `main`) vào **AWS Amplify Hosting**.
2. **Cấu hình Build (`amplify.yml`):**
   - Dùng **Node.js 22** (`nvm install 22 && nvm use 22`) trong pha `preBuild` để tương thích `Vite 8` và `import.meta.dirname`.
   - Chạy `npm ci` và `npm run build` (`tsc -b && vite build`), xuất thư mục tĩnh `dist/`.
3. **Cấu hình SPA Rewrite (`200 Rewrite`):**
   - Vì ứng dụng dùng `createBrowserRouter` của React Router (`/topics`, `/callback`, `/game/...`, `/progress`, `/leaderboard`, `/admin/...`), thêm rule Rewrite đưa mọi đường dẫn không phải file tĩnh (`.js`, `.css`, `.svg`, `hand-worker.js`...) về `/index.html` với mã `200`, giúp bấm F5 hoặc nhận redirect `/callback` từ Cognito không bị lỗi `404`.
4. **Cấu hình Biến môi trường (`Environment variables`):**
   - Đặt `VITE_API_BASE_URL = https://dbnmkfeh4hw8u.cloudfront.net/api` để mọi request từ `axios` (`apiClient.ts`) trên trình duyệt gọi thẳng tới CloudFront của Backend.

---

### Bước 4: Đồng bộ "Bắt tay 2 chiều" (CORS & Cognito OAuth2 Callback)
1. **Trên EC2 Backend (`/etc/alphabet/backend.env`):**
   - `FRONTEND_URL=https://main.d3ffvw6ykpsyix.amplifyapp.com`
   - `CORS_ALLOWED_ORIGINS=https://main.d3ffvw6ykpsyix.amplifyapp.com,http://localhost:3000,http://localhost:5173`
   - `AWS_COGNITO_ALLOWED_REDIRECT_URIS=https://main.d3ffvw6ykpsyix.amplifyapp.com/callback,http://localhost:3000/callback`
2. **Trên AWS Cognito Hosted UI (`App client 2ggkvcbqmfdbni8n7fe1g83sqm`):**
   - **Allowed callback URLs:** `https://main.d3ffvw6ykpsyix.amplifyapp.com/callback` (nhận `code` sau khi đăng nhập Google).
   - **Allowed sign-out URLs:** `https://main.d3ffvw6ykpsyix.amplifyapp.com/login` (nhận điều hướng sau khi gọi `/api/auth/logout`).

---

## 4. Prompt Mẫu Copy-Paste cho AI Vẽ Sơ đồ (Draw.io / Eraser.io / ChatGPT / Claude)

Nếu thành viên trong nhóm muốn dùng công cụ AI vẽ sơ đồ kiến trúc (như **Eraser.io DiagramGPT**, **Draw.io AI**, **Whimsical AI**, hoặc **ChatGPT/Claude**), chỉ cần copy nguyên đoạn prompt dưới đây dán vào:

```text
Hãy vẽ sơ đồ kiến trúc AWS (AWS Architecture Diagram) chuẩn với các icon chính thức của AWS cho hệ thống học tiếng Anh tương tác "Signly (Alphabet Universe)" theo đúng các thành phần và luồng dữ liệu sau:

1. Actors & CI/CD (Bên trái):
- Người dùng (Learner / Admin) dùng trình duyệt HTTPS có Webcam (chạy MediaPipe Hands ở client).
- Developer đẩy code lên GitHub repository (NTDxNoted/english-learn-game-FE, nhánh main) và deploy file JAR lên EC2 qua SSH/SCP (port 22).

2. AWS Cloud (Region: us-east-1 - N. Virginia):
- Frontend Hosting: AWS Amplify Hosting (https://main.d3ffvw6ykpsyix.amplifyapp.com) nối auto-build với GitHub (Node 22, Vite build ra dist/, có SPA 200 Rewrite về /index.html).
- Backend Edge CDN/Proxy: Amazon CloudFront (https://dbnmkfeh4hw8u.cloudfront.net) dùng để bọc HTTPS/TLS cho Backend, cấu hình CachingDisabled và AllViewerExceptHostHeader, forward toàn bộ REST methods (GET, POST, PUT, PATCH, DELETE, OPTIONS) về EC2 cổng 8080.
- VPC & Public Subnet:
  + Internet Gateway.
  + Security Group (cho phép TCP 22 từ Admin IP và TCP 8080 từ CloudFront).
  + Amazon EC2 t3.small (Amazon Linux 2023, IP 44.203.247.65:8080) chạy Spring Boot 4.1.1 trên Amazon Corretto Java 21 quản lý bởi systemd.
- AWS Managed Services:
  + AWS IAM Role (AlphabetUniverseEc2BackendRole) gắn vào EC2 qua IMDSv2.
  + Amazon Cognito User Pool (us-east-1_i2fjAyM0t): xử lý Email/Password Auth, OTP, Google OAuth2 (Authorization Code + PKCE S256), và cung cấp JWKS để EC2 xác thực Bearer AccessToken.
  + Amazon S3 Bucket: lưu trữ ảnh chủ đề (topic-images/*) và âm thanh từ vựng (vocabulary-audio/*); trả file trực tiếp cho trình duyệt qua Presigned GET URL.
  + Amazon Polly: được EC2 gọi (SynthesizeSpeech) để sinh file MP3 phát âm tiếng Anh rồi lưu vào S3.

3. Dịch vụ ngoài (Bên phải / Bên dưới):
- Supabase PostgreSQL Database: EC2 kết nối qua JDBC TLS port 5432 (HikariCP pool).
- Google Identity Provider: kết nối với Amazon Cognito cho luồng đăng nhập Google.
- Merriam-Webster API: EC2 gọi qua HTTPS để tra phiên âm IPA.

Hãy đánh số thứ tự luồng đi (1 -> 9) rõ ràng trên từng mũi tên, phân tách rõ khung AWS Cloud, khung VPC/Public Subnet, và khung External Services.
```
