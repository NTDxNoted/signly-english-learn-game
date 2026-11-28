# Hướng dẫn Deploy Backend lên AWS EC2 & Kết nối với Frontend trên AWS (Bỏ hoàn toàn Local)

Tài liệu này hướng dẫn **từng bước (step-by-step)** cho phía Backend triển khai Spring Boot lên **AWS EC2**, mở **link HTTPS công khai bằng AWS CloudFront**, và cấu hình bắt tay hai chiều với Frontend trên **AWS Amplify** (hoặc **S3 + CloudFront**) để hệ thống chạy online 100% trên AWS, không còn phụ thuộc `localhost`.

> Đối chiếu trực tiếp với source Backend (`Spring Boot 4.1.1`, Java `17+`, `Cognito`, `S3`, `Polly`, `PostgreSQL Supabase`) và Frontend (`Vite` + `AWS Amplify Hosting`).

---

## Tổng quan kiến trúc 100% trên AWS

Để Frontend chạy trên AWS (`https://main.<app-id>.amplifyapp.com`) gọi được Backend trên EC2 mà **không bị trình duyệt chặn Mixed Content / CORS** và **Google Login Cognito hợp lệ**, ta đặt **AWS CloudFront** đứng trước EC2:

```text
Người dùng (Trình duyệt HTTPS)
   │
   ▼
Frontend trên AWS Amplify (hoặc S3 + CloudFront)
   │   URL FE: https://main.d3ffvw6ykpsyix.amplifyapp.com
   │
   │   Gọi API tới: VITE_API_BASE_URL=https://dbnmkfeh4hw8u.cloudfront.net/api
   ▼
AWS CloudFront cho Backend (HTTPS -> forward mọi header & method)
   │   URL BE: https://dbnmkfeh4hw8u.cloudfront.net
   │
   │   HTTP port 8080 (CachingDisabled + AllViewerExceptHostHeader)
   ▼
AWS EC2 Amazon Linux 2023 (Spring Boot JAR chạy ngầm 24/7 bằng systemd)
   ├──▶ AWS Cognito User Pool (us-east-1_i2fjAyM0t)
   ├──▶ AWS S3 (ảnh topic-images/ & audio vocabulary-audio/)
   ├──▶ AWS Polly (tạo MP3 phát âm tiếng Anh)
   ├──▶ PostgreSQL (Supabase)
   └──▶ Merriam-Webster API (tra phiên âm IPA)
```

---

## Phần A: Quyền AWS trên EC2 (Thay cho file `Loc_accessKeys.csv` ở Local)

Ở máy local, Backend cần nạp `AWS_ACCESS_KEY_ID` và `AWS_SECRET_ACCESS_KEY` để gọi S3, Polly và Cognito. Khi đưa lên **EC2**, chọn **1 trong 2 cách**:

### Cách 1 (Khuyên dùng - Chuẩn AWS): Gắn IAM Role vào EC2
Không cần chép Access Key hay file `.csv` lên server, Java AWS SDK tự nhận quyền từ EC2:
1. Vào **AWS Console → IAM → Roles → Create role**.
2. **Trusted entity:** `AWS service` → **Use case:** `EC2` → **Next** → **Next**.
3. Đặt tên Role: **`AlphabetUniverseEc2BackendRole`** → **Create role**.
4. Mở Role vừa tạo → **Permissions → Add permissions → Create inline policy → JSON** (thay `THAY_TEN_BUCKET` và `THAY_ACCOUNT_ID`):

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "ReadWriteProjectMedia",
      "Effect": "Allow",
      "Action": ["s3:GetObject", "s3:PutObject"],
      "Resource": [
        "arn:aws:s3:::THAY_TEN_BUCKET/topic-images/*",
        "arn:aws:s3:::THAY_TEN_BUCKET/vocabulary-audio/*"
      ]
    },
    {
      "Sid": "GenerateEnglishSpeech",
      "Effect": "Allow",
      "Action": "polly:SynthesizeSpeech",
      "Resource": "*",
      "Condition": {
        "StringEquals": {
          "aws:RequestedRegion": "us-east-1"
        }
      }
    },
    {
      "Sid": "BlockUnblockProjectUsers",
      "Effect": "Allow",
      "Action": [
        "cognito-idp:AdminDisableUser",
        "cognito-idp:AdminEnableUser"
      ],
      "Resource": "arn:aws:cognito-idp:us-east-1:THAY_ACCOUNT_ID:userpool/us-east-1_i2fjAyM0t"
    }
  ]
}
```

5. Đặt tên policy `AlphabetBackendMediaAndCognito` → **Create policy**.

### Cách 2 (Dự phòng): Nếu tài khoản tạo EC2 bị thiếu quyền `iam:PassRole`
Nếu người deploy EC2 là IAM member không được phép tạo/gắn Role vào EC2, có thể khai báo tạm `AWS_ACCESS_KEY_ID` và `AWS_SECRET_ACCESS_KEY` vào file `/etc/alphabet/backend.env` trên EC2 (file này được khóa quyền `chmod 600` chỉ `root` đọc được). **Tuyệt đối không** đưa các key này lên Git hay vào trong file `.jar`.

---

## Phần B: Deploy Spring Boot lên EC2

### Bước 1: Tạo Security Group cho EC2
1. Mở **AWS Console (Region `us-east-1` — N. Virginia)** → **EC2 → Security Groups → Create security group**.
2. **Name:** `alphabet-backend-sg`.
3. **Inbound rules:**
   | Type | Protocol | Port | Source | Mục đích |
   |---|---|---|---|---|
   | `SSH` | TCP | `22` | `My IP` | Để SSH & upload file `.jar` |
   | `Custom TCP` | TCP | `8080` | `Anywhere-IPv4 (0.0.0.0/0)` | Để CloudFront gọi được vào Spring Boot `:8080` |
   > *Mẹo bảo mật sau khi xong hết:* đổi Source của port `8080` từ `0.0.0.0/0` thành Prefix list **`com.amazonaws.global.cloudfront.origin-facing`** để chỉ CloudFront gọi vào EC2 được.
4. **Outbound rules:** giữ mặc định (`All traffic` ra `0.0.0.0/0`).

### Bước 2: Launch EC2 Instance
1. **EC2 → Instances → Launch instances**.
2. **Name:** `alphabet-backend-prod`.
3. **AMI:** **Amazon Linux 2023 AMI** (`x86_64`).
4. **Instance type:** **`t3.small`** (2 vCPU, 2 GiB RAM — tránh bị tràn RAM OOM khi chạy Spring Boot + JPA).
5. **Key pair:** tạo mới hoặc chọn key `.pem` giữ trên máy cá nhân.
6. **Network settings:** **Auto-assign public IP:** `Enable` → chọn **Existing security group:** `alphabet-backend-sg`.
7. **Storage:** `20 GiB` `gp3`.
8. **Advanced details → IAM instance profile:** chọn **`AlphabetUniverseEc2BackendRole`** *(nếu dùng Cách 1 ở Phần A)*.
9. Bấm **Launch instance**. Chờ trạng thái `Running` (`2/2 checks passed`), lưu lại **Public IPv4 address** và **Public IPv4 DNS** (`ec2-xx-xx-xx-xx.compute-1.amazonaws.com`).

> **Khuyên dùng:** Gắn thêm **Elastic IP** (**EC2 → Elastic IPs → Allocate → Associate** vào instance này) để Public IP / Public DNS **không bị thay đổi** nếu sau này khởi động lại EC2.

### Bước 3: SSH vào EC2 & Cài Java 21
Trên PowerShell ở máy cá nhân:

```powershell
$KeyPath = 'C:\duong-dan\alphabet-backend-key.pem'
$EC2_IP  = 'THAY_PUBLIC_IPV4_EC2'
ssh -i $KeyPath "ec2-user@$EC2_IP"
```

Trong terminal EC2 chạy:

```bash
sudo dnf update -y
sudo dnf install -y java-21-amazon-corretto-headless nano
java -version
```

Nếu dùng **IAM Role** (Cách 1), kiểm tra EC2 đã nhận Role chưa:

```bash
aws sts get-caller-identity --region us-east-1
```

### Bước 4: Build file `.jar` & Upload lên EC2
Trên PowerShell mới tại thư mục gốc Backend ở máy cá nhân:

```powershell
./mvnw -DskipTests clean package
# Hoặc: mvn -DskipTests clean package

$KeyPath = 'C:\duong-dan\alphabet-backend-key.pem'
$EC2_IP  = 'THAY_PUBLIC_IPV4_EC2'
scp -i $KeyPath '.\target\backend-0.0.1-SNAPSHOT.jar' "ec2-user@${EC2_IP}:/home/ec2-user/backend-upload.jar"
```

Quay lại SSH trên EC2 để cài vào `/opt/alphabet`:

```bash
sudo useradd --system --home-dir /var/lib/alphabet --shell /sbin/nologin alphabet
sudo install -d -o root -g alphabet -m 0750 /opt/alphabet /opt/alphabet/releases /etc/alphabet
sudo install -d -o alphabet -g alphabet -m 0750 /var/lib/alphabet

sudo install -o root -g alphabet -m 0640 /home/ec2-user/backend-upload.jar /opt/alphabet/releases/backend-01.jar
sudo ln -sfn /opt/alphabet/releases/backend-01.jar /opt/alphabet/backend.jar
```

### Bước 5: Tạo cấu hình Runtime trên EC2 (Bỏ `localhost`)

1. Tạo `/etc/alphabet/application-ec2.properties`:

```bash
sudo nano /etc/alphabet/application-ec2.properties
```

Dán nội dung:

```properties
spring.application.name=backend
server.port=8080
server.address=0.0.0.0

spring.servlet.multipart.max-file-size=2MB
spring.servlet.multipart.max-request-size=3MB

# Cognito & Google Login V2
spring.security.oauth2.resourceserver.jwt.issuer-uri=https://cognito-idp.us-east-1.amazonaws.com/us-east-1_i2fjAyM0t
aws.cognito.client-id=${AWS_COGNITO_CLIENT_ID}
aws.cognito.domain=${AWS_COGNITO_DOMAIN}
aws.cognito.oauth.allowed-redirect-uris=${AWS_COGNITO_ALLOWED_REDIRECT_URIS:}
aws.cognito.oauth.refresh-mode=${AWS_COGNITO_REFRESH_MODE:sdk}
app.frontend-url=${FRONTEND_URL}

# PostgreSQL (Supabase)
spring.datasource.url=${DB_URL}
spring.datasource.username=${DB_USERNAME}
spring.datasource.password=${DB_PASSWORD}
spring.datasource.driver-class-name=org.postgresql.Driver
spring.datasource.hikari.maximum-pool-size=3

spring.jpa.hibernate.ddl-auto=none
spring.jpa.show-sql=false
spring.jpa.open-in-view=false

# AWS SDK & Merriam-Webster
merriam-webster.api-key=${MERRIAM_WEBSTER_API_KEY:}
aws.region=${AWS_REGION:us-east-1}
aws.s3.region=${AWS_S3_REGION:us-east-1}
aws.s3.bucket=${AWS_S3_BUCKET}

# CORS cho phép Frontend trên AWS Amplify / CloudFront gọi vào
app.cors.allowed-origins=${CORS_ALLOWED_ORIGINS}
```

2. Tạo `/etc/alphabet/backend.env`:

```bash
sudo nano /etc/alphabet/backend.env
```

Dán mẫu sau rồi thay `THAY_...` bằng giá trị thật *(nếu lúc này bên Frontend chưa deploy Amplify ra link thật, tạm để `https://main.placeholder.amplifyapp.com`, tới Phần D sẽ cập nhật link Amplify thật vào đây và restart)*:

```ini
AWS_REGION=us-east-1
AWS_S3_REGION=THAY_REGION_BUCKET
AWS_S3_BUCKET=THAY_TEN_BUCKET

# CHI DIEN 2 DONG DUOI NEU KHONG GAN DUOC IAM ROLE (Cach 2 o Phan A):
# AWS_ACCESS_KEY_ID=THAY_ACCESS_KEY
# AWS_SECRET_ACCESS_KEY=THAY_SECRET_KEY

AWS_COGNITO_CLIENT_ID=THAY_COGNITO_CLIENT_ID
AWS_COGNITO_DOMAIN=https://THAY_DOMAIN.auth.us-east-1.amazoncognito.com
AWS_COGNITO_REFRESH_MODE=sdk

# Link Frontend tren AWS Amplify (KHONG co dau / o cuoi)
FRONTEND_URL=https://main.d3ffvw6ykpsyix.amplifyapp.com
CORS_ALLOWED_ORIGINS=https://main.d3ffvw6ykpsyix.amplifyapp.com,http://localhost:3000,http://localhost:5173
AWS_COGNITO_ALLOWED_REDIRECT_URIS=https://main.d3ffvw6ykpsyix.amplifyapp.com/callback,http://localhost:3000/callback

# Supabase DB (dung Session Pooler host cong 5432 de EC2 IPv4 ket noi on dinh)
DB_URL="jdbc:postgresql://THAY_SUPABASE_HOST:5432/postgres?sslmode=require"
DB_USERNAME="THAY_DB_USERNAME"
DB_PASSWORD="THAY_DB_PASSWORD"

MERRIAM_WEBSTER_API_KEY="THAY_MERRIAM_WEBSTER_API_KEY"
```

Khóa quyền bảo mật file:

```bash
sudo chown root:alphabet /etc/alphabet/application-ec2.properties
sudo chmod 640 /etc/alphabet/application-ec2.properties
sudo chown root:root /etc/alphabet/backend.env
sudo chmod 600 /etc/alphabet/backend.env
```

### Bước 6: Chạy Backend bằng `systemd` (tự khởi động 24/7)

```bash
sudo nano /etc/systemd/system/alphabet-backend.service
```

Dán:

```ini
[Unit]
Description=Alphabet Universe Spring Boot Backend
Wants=network-online.target
After=network-online.target

[Service]
Type=simple
User=alphabet
Group=alphabet
WorkingDirectory=/var/lib/alphabet
EnvironmentFile=/etc/alphabet/backend.env
ExecStart=/usr/bin/java -Xms128m -Xmx768m -Duser.timezone=UTC -jar /opt/alphabet/backend.jar --spring.config.location=file:/etc/alphabet/application-ec2.properties
Restart=on-failure
RestartSec=5
TimeoutStopSec=30
SuccessExitStatus=143

[Install]
WantedBy=multi-user.target
```

Khởi chạy và kiểm tra:

```bash
sudo systemctl daemon-reload
sudo systemctl enable --now alphabet-backend
sudo systemctl status alphabet-backend --no-pager
curl -i http://127.0.0.1:8080/v3/api-docs
```

*(Đạt khi thấy `active (running)` và `HTTP/1.1 200` trả về JSON OpenAPI. Nếu lỗi, kiểm tra log bằng `sudo journalctl -u alphabet-backend -n 100 --no-pager`).*

---

## Phần C: Bọc HTTPS cho EC2 (`http://44.203.247.65:8080`) bằng AWS CloudFront

Hiện tại Backend đã chạy tại `http://44.203.247.65:8080`. Tuy nhiên vì Frontend trên AWS Amplify chạy **`https://`**, trình duyệt sẽ **chặn lỗi Mixed Content** nếu gọi trực tiếp vào `http://44.203.247.65:8080`.

Làm 6 bước này trên AWS Console (chỉ mất 3 phút) để bọc `http://44.203.247.65:8080` thành link **`https://...cloudfront.net`**:

1. Vào **AWS Console → CloudFront → Create distribution**.
2. Mục **Origin**:
   - **Origin domain:** dán đúng tên miền DNS của IP `44.203.247.65` dưới đây *(CloudFront không cho nhập số IP trần, bắt buộc nhập DNS của EC2)*:
     ```text
     ec2-44-203-247-65.compute-1.amazonaws.com
     ```
   - **Protocol:** chọn **`HTTP only`**, đổi **HTTP port** từ `80` thành **`8080`**.
   - **Additional settings → Response timeout:** tăng lên **`60`** seconds (giúp các API gọi Polly tạo audio không bị timeout).
3. Mục **Default cache behavior**:
   - **Viewer protocol policy:** **`Redirect HTTP to HTTPS`**.
   - **Allowed HTTP methods:** **`GET, HEAD, OPTIONS, PUT, POST, PATCH, DELETE`**.
   - **Cache policy:** chọn **`CachingDisabled`** *(bắt buộc — không cache response của API)*.
   - **Origin request policy:** chọn **`AllViewerExceptHostHeader`** *(bắt buộc — để giữ nguyên header `Authorization` Bearer token và `Origin` gửi về Spring Boot)*.
   - **Response headers policy:** để **None / Trống** *(để `CorsConfig` của Spring Boot tự trả `Access-Control-Allow-Origin`)*.
4. Mục **WAF:** chọn **Do not enable security protections**.
5. Bấm **Create distribution** và chờ 3–5 phút tới khi triển khai xong.
6. Copy **Distribution domain name** (dạng **`https://dxxxxxxxx.cloudfront.net`**).

Kiểm tra ngay trên trình duyệt bằng cách mở: `https://dxxxxxxxx.cloudfront.net/v3/api-docs` → thấy JSON OpenAPI là **Backend đã lên HTTPS thành công!**

---

## Phần D: Quy trình "Bắt tay 2 đầu" để EC2 nối thẳng với Frontend trên AWS (Không còn `localhost`)

Để Frontend (deploy trên **AWS Amplify** hoặc **S3 + CloudFront**) và Backend (EC2 + CloudFront) nói chuyện được với nhau 100% online:

### 1. Backend bàn giao link API cho Frontend gắn vào AWS Amplify
Bên Backend gửi cho bên Frontend link CloudFront ở Phần C:
`https://dbnmkfeh4hw8u.cloudfront.net`

Bên Frontend vào **AWS Amplify → App settings → Environment variables**, điền các biến lúc build:

```env
# BAT BUOC phai co /api o cuoi (vi mọi controller BE bat dau bang /api/...)
VITE_API_BASE_URL=https://dbnmkfeh4hw8u.cloudfront.net/api

VITE_COGNITO_DOMAIN=https://us-east-1i2fjaym0t.auth.us-east-1.amazoncognito.com
VITE_COGNITO_CLIENT_ID=2ggkvcbqmfdbni8n7fe1g83sqm
VITE_COGNITO_REDIRECT_URI=https://main.d3ffvw6ykpsyix.amplifyapp.com/callback
VITE_COGNITO_SCOPES="openid email profile aws.cognito.signin.user.admin"
```
Rồi bấm **Deploy / Redeploy** Frontend để nhận cấu hình mới cho `https://main.d3ffvw6ykpsyix.amplifyapp.com`.

### 2. Backend cập nhật ngược link Frontend thật vào EC2
SSH vào EC2 (`44.203.247.65`) mở `/etc/alphabet/backend.env` sửa đúng 3 dòng này (không có `/` cuối):

```ini
FRONTEND_URL=https://main.d3ffvw6ykpsyix.amplifyapp.com
CORS_ALLOWED_ORIGINS=https://main.d3ffvw6ykpsyix.amplifyapp.com,http://localhost:3000,http://localhost:5173
AWS_COGNITO_ALLOWED_REDIRECT_URIS=https://main.d3ffvw6ykpsyix.amplifyapp.com/callback,http://localhost:3000/callback
```
Sau đó chạy lệnh restart để Backend nhận cấu hình mới:

```bash
sudo systemctl restart alphabet-backend
```

### 3. Cập nhật AWS Cognito User Pool (để Google Login & Đăng xuất hoạt động)
Người giữ tài khoản AWS chứa Cognito vào **AWS Cognito → User pools → `us-east-1_i2fjAyM0t` → App integration → App client (`2ggkvcbqmfdbni8n7fe1g83sqm`) → Edit Hosted UI**:
- **Allowed callback URLs:** thêm `https://main.d3ffvw6ykpsyix.amplifyapp.com/callback`
- **Allowed sign-out URLs:** thêm `https://main.d3ffvw6ykpsyix.amplifyapp.com/login` *(do API `/api/auth/logout` của Backend ghép `FRONTEND_URL + "/login"`)*.

---

## Checklist nghiệm thu thông 2 đầu

1. **API sống qua HTTPS:**
   `curl.exe -i https://dbnmkfeh4hw8u.cloudfront.net/v3/api-docs` → `200 OK`.
2. **CORS cho đúng domain Amplify:**
   ```powershell
   curl.exe -i -X OPTIONS https://dbnmkfeh4hw8u.cloudfront.net/api/auth/login `
     -H "Origin: https://main.d3ffvw6ykpsyix.amplifyapp.com" `
     -H "Access-Control-Request-Method: POST"
   ```
   Phải trả `200 OK` kèm header `Access-Control-Allow-Origin: https://main.d3ffvw6ykpsyix.amplifyapp.com`.
3. **Test thực tế trên web AWS Amplify (không mở server local trên máy):**
   - Đăng nhập Email/Password thành công, tải được danh sách chủ đề (`/api/topics`).
   - Bấm **Đăng nhập bằng Google** → chuyển về `https://.../callback` → vào được `/topics`.
   - Mở bài học / game → phát được MP3 và ảnh từ S3.
   - Chơi xong 1 ván → lưu điểm và xem được bảng xếp hạng.