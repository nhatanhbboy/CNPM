# Odoo 19 ERP Lab – Quản lý và phát triển hệ thống ERP

## 1. Giới thiệu dự án

Dự án **Odoo 19 ERP Lab** được thực hiện nhằm tìm hiểu, triển khai và phát triển hệ thống quản trị doanh nghiệp ERP bằng nền tảng Odoo 19 Community.

Dự án sử dụng Docker Compose để xây dựng môi trường hoạt động, PostgreSQL để quản lý cơ sở dữ liệu và Git/GitHub để lưu trữ, quản lý mã nguồn cũng như hỗ trợ các thành viên làm việc nhóm.

Bên cạnh các chức năng có sẵn của Odoo, dự án còn hướng đến việc xây dựng các Custom Module nhằm bổ sung và mở rộng chức năng theo yêu cầu thực hành.

### Mục tiêu dự án

- Tìm hiểu kiến trúc và cách hoạt động của hệ thống Odoo ERP.
- Triển khai Odoo 19 Community bằng Docker.
- Làm quen với cơ sở dữ liệu PostgreSQL.
- Xây dựng và quản lý các Custom Module.
- Thực hành quản lý mã nguồn bằng Git/GitHub.
- Tìm hiểu quy trình kiểm thử, phân quyền và bảo mật.
- Rèn luyện kỹ năng làm việc nhóm trong quá trình phát triển phần mềm.

## 2. Công nghệ sử dụng

| Công nghệ | Vai trò |
|---|---|
| Odoo 19 Community | Nền tảng ERP |
| Python | Ngôn ngữ lập trình phát triển module |
| PostgreSQL 15 | Hệ quản trị cơ sở dữ liệu |
| Docker Desktop | Môi trường triển khai container |
| Docker Compose | Quản lý các dịch vụ của hệ thống |
| XML | Xây dựng giao diện và cấu hình module |
| Git | Quản lý phiên bản mã nguồn |
| GitHub | Lưu trữ và phối hợp làm việc nhóm |
| Visual Studio Code | Môi trường viết và chỉnh sửa mã nguồn |

## 3. Cấu trúc thư mục dự án

```text
odoo-lab/
│
├── compose.yaml
├── .env.example
├── .gitignore
├── README.md
│
├── config/
│   └── odoo.conf.example
│
├── addons/
│   ├── lab_equipment/
│   │   ├── __init__.py
│   │   ├── __manifest__.py
│   │   ├── models/
│   │   ├── security/
│   │   ├── data/
│   │   ├── views/
│   │   └── tests/
│   │
│   └── lab_sale_extension/
│       ├── __init__.py
│       ├── __manifest__.py
│       ├── models/
│       └── views/
│
└── docs/
    ├── SRS.md
    ├── SWD.md
    ├── TEST_PLAN.md
    ├── DATA_DICTIONARY.md
    ├── ROLE_MATRIX.md
    └── DEPLOYMENT.md
```

### Mô tả các thư mục và file

- `compose.yaml`: Khai báo và quản lý các dịch vụ Docker.
- `.env.example`: File mẫu chứa các biến môi trường.
- `.gitignore`: Loại trừ những file không cần đưa lên GitHub.
- `config/`: Chứa file cấu hình Odoo mẫu.
- `addons/`: Chứa các module tùy chỉnh của dự án.
- `docs/`: Lưu trữ tài liệu phân tích, thiết kế và kiểm thử.
- `README.md`: Giới thiệu dự án và hướng dẫn sử dụng.

## 4. Các Custom Module

### 4.1. Lab Equipment

Module dùng để quản lý danh mục thiết bị và thông tin thiết bị trong phòng thực hành.

Các chức năng chính:

- Quản lý danh mục thiết bị.
- Thêm và cập nhật thông tin thiết bị.
- Lưu trữ mã thiết bị và tên thiết bị.
- Phân loại thiết bị theo danh mục.
- Quản lý trạng thái thiết bị.
- Thiết lập quyền truy cập và kiểm tra dữ liệu.

Các thành phần chính:

- `models/`: Xây dựng các model và xử lý dữ liệu.
- `views/`: Thiết kế giao diện quản lý thiết bị.
- `security/`: Thiết lập quyền truy cập.
- `data/`: Khai báo dữ liệu danh mục ban đầu.
- `tests/`: Kiểm thử chức năng module.

### 4.2. Lab Sales Extension

Module mở rộng chức năng Sales có sẵn của Odoo.

Chức năng chính:

- Bổ sung trường Internal Project Code vào báo giá và đơn bán hàng.
- Lưu mã dự án nội bộ cho từng đơn hàng.
- Kế thừa model `sale.order` của Odoo.
- Mở rộng giao diện Sales bằng XML View Inheritance.

Module được xây dựng theo hướng mở rộng chức năng có sẵn, không chỉnh sửa trực tiếp mã nguồn lõi Odoo.

## 5. Hướng dẫn cài đặt và chạy dự án

### 5.1. Yêu cầu môi trường

Trước khi chạy dự án, cần chuẩn bị:

- Docker Desktop.
- Git.
- Visual Studio Code.
- Trình duyệt web.

### 5.2. Clone repository

Mở Terminal hoặc VS Code Terminal và chạy:

```bash
git clone <GITHUB_REPOSITORY_URL>
```

Di chuyển vào thư mục dự án:

```bash
cd odoo-lab
```

Thay `<GITHUB_REPOSITORY_URL>` bằng đường dẫn repository thực tế của nhóm.

### 5.3. Tạo file cấu hình môi trường

Tạo file `.env` từ file mẫu:

**macOS / Linux / WSL:**

```bash
cp .env.example .env
```

**Windows PowerShell:**

```powershell
Copy-Item .env.example .env
```

Mở file `.env` và thiết lập các thông số:

```env
ODOO_DB_USER=odoo
ODOO_DB_PASSWORD=YOUR_PASSWORD
ODOO_HTTP_PORT=8069
```

Thay `YOUR_PASSWORD` bằng mật khẩu riêng có độ mạnh phù hợp.

Tiếp theo, tạo file cấu hình Odoo từ file mẫu:

**macOS / Linux / WSL:**

```bash
cp config/odoo.conf.example config/odoo.conf
```

**Windows PowerShell:**

```powershell
Copy-Item config/odoo.conf.example config/odoo.conf
```

Mở `config/odoo.conf` và thay giá trị `admin_passwd` bằng mật khẩu riêng.

**Lưu ý:** Không đưa file `.env` và `config/odoo.conf` chứa mật khẩu thật lên GitHub.

### 5.4. Khởi động hệ thống

Đảm bảo Docker Desktop đang hoạt động, sau đó chạy các lệnh:

```bash
docker compose config --quiet
docker compose pull
docker compose up -d
```

Kiểm tra trạng thái container:

```bash
docker compose ps
```

Theo dõi log của Odoo:

```bash
docker compose logs --tail=100 web
```

Theo dõi log PostgreSQL:

```bash
docker compose logs --tail=50 db
```

### 5.5. Truy cập Odoo

Sau khi hệ thống khởi động thành công, mở trình duyệt và truy cập:

http://localhost:8069

Nếu đã thay đổi cổng trong file `.env`, sử dụng cổng tương ứng.

Tạo database mới với các thông tin theo hướng dẫn thực hành:

- Database Name: `odoo_lab`
- Master Password: Giá trị `admin_passwd` trong `odoo.conf`.
- Email: Tài khoản quản trị sử dụng trong môi trường lab.
- Password: Mật khẩu đăng nhập Odoo.
- Country: Vietnam.

## 6. Hướng dẫn quản lý Custom Module

Các Custom Module được lưu trong thư mục `addons/` và được liên kết với Odoo thông qua cấu hình Docker Compose.

Sau khi thêm hoặc chỉnh sửa module, cần kiểm tra lại mã nguồn và thực hiện cập nhật phù hợp.

Ví dụ cài đặt module Lab Equipment:

```bash
docker compose stop web

docker compose run --rm web odoo \
-d odoo_lab \
-i lab_equipment \
--stop-after-init \
--no-http

docker compose up -d web
```

Cập nhật module sau khi chỉnh sửa:

```bash
docker compose stop web

docker compose run --rm web odoo \
-d odoo_lab \
-u lab_equipment \
--stop-after-init \
--no-http

docker compose up -d web
```

Lưu ý: Kiểm tra exit code sau khi chạy lệnh để xác nhận quá trình cài đặt hoặc cập nhật có thành công hay không.

## 7. Quy trình làm việc nhóm với Git/GitHub

Để đảm bảo việc phát triển dự án được thống nhất, nhóm sử dụng Git/GitHub để quản lý mã nguồn.

### Quy trình thực hiện

**Bước 1: Clone repository**

Mỗi thành viên tải mã nguồn dự án về máy tính cá nhân.

**Bước 2: Tạo branch**

Mỗi thành viên tạo branch riêng theo chức năng hoặc nhiệm vụ được phân công.

Ví dụ:

```bash
git checkout -b feature/lab-equipment
```

**Bước 3: Thực hiện công việc**

Tiến hành lập trình, chỉnh sửa module hoặc cập nhật tài liệu.

**Bước 4: Commit thay đổi**

```bash
git add .
git commit -m "Add lab equipment module"
```

**Bước 5: Push lên GitHub**

```bash
git push origin feature/lab-equipment
```

**Bước 6: Tạo Pull Request**

Gửi yêu cầu hợp nhất mã nguồn để các thành viên khác kiểm tra.

**Bước 7: Review và Merge**

Sau khi kiểm tra mã nguồn và kết quả kiểm thử, nhóm tiến hành hợp nhất vào branch chính.

### Nguyên tắc làm việc

- Không chỉnh sửa trực tiếp branch chính khi chưa được thống nhất.
- Mỗi thành viên nên làm việc trên branch riêng.
- Đặt tên commit rõ ràng, thể hiện nội dung thay đổi.
- Kiểm tra mã nguồn trước khi tạo Pull Request.
- Không đưa mật khẩu hoặc dữ liệu thật lên GitHub.
- Cập nhật tài liệu khi có thay đổi chức năng.

## 8. Kiểm thử và nghiệm thu

Các nội dung cần được kiểm tra trong quá trình phát triển:

- Kiểm tra khả năng khởi động Odoo bằng Docker Compose.
- Kiểm tra kết nối giữa Odoo và PostgreSQL.
- Kiểm tra khả năng cài đặt các module tùy chỉnh.
- Kiểm tra chức năng thêm, sửa và quản lý thiết bị.
- Kiểm tra chức năng bổ sung mã dự án vào đơn bán hàng.
- Kiểm tra quyền truy cập của người dùng.
- Kiểm tra các ràng buộc dữ liệu và trường hợp nhập dữ liệu không hợp lệ.
- Kiểm tra khả năng cập nhật module mà không làm mất dữ liệu ngoài dự kiến.
- Kiểm tra quy trình backup và restore.

Kết quả kiểm thử sẽ được cập nhật trong thư mục `docs/` và lưu lại bằng hình ảnh hoặc báo cáo khi cần thiết.

## 9. Quản lý dữ liệu và bảo mật

Nhóm thực hiện một số nguyên tắc để đảm bảo an toàn cho dự án:

- Không commit file `.env` chứa thông tin mật khẩu.
- Không commit file cấu hình Odoo chứa master password.
- Không đưa database dump và dữ liệu backup lên repository công khai.
- Không sử dụng dữ liệu cá nhân hoặc dữ liệu khách hàng thật trong quá trình thực hành.
- Thực hiện backup trước các thao tác có thể ảnh hưởng đến dữ liệu.
- Kiểm tra quyền truy cập trước khi đưa module vào sử dụng.

Các file cần loại trừ được khai báo trong `.gitignore`.

## 10. Tài liệu dự án

Các tài liệu liên quan được lưu trong thư mục `docs/`:

| File | Nội dung |
|---|---|
| SRS.md | Đặc tả yêu cầu phần mềm |
| SWD.md | Tài liệu thiết kế phần mềm |
| TEST_PLAN.md | Kế hoạch kiểm thử |
| DATA_DICTIONARY.md | Từ điển dữ liệu |
| ROLE_MATRIX.md | Ma trận phân quyền |
| DEPLOYMENT.md | Hướng dẫn triển khai |

## 11. Kết luận

Dự án Odoo 19 ERP Lab giúp nhóm tìm hiểu cách triển khai và phát triển một hệ thống ERP thực tế trên nền tảng Odoo Community.

Thông qua việc sử dụng Docker, PostgreSQL, Python và Git/GitHub, các thành viên có cơ hội thực hành xây dựng môi trường phát triển, quản lý mã nguồn, mở rộng chức năng và phối hợp làm việc nhóm.

Việc tổ chức repository rõ ràng và kiểm soát các thay đổi sẽ giúp dự án dễ dàng bảo trì, nâng cấp và phát triển thêm trong tương lai.

## 12. Tài liệu tham khảo

[1] Odoo 19 ERP Docker Custom Module Guide Illustrated, tài liệu thực hành do giảng viên cung cấp.

[2] Roger S. Pressman, *Software Engineering: A Practitioner’s Approach*, Seventh Edition, McGraw-Hill, 2010. Chapter 22 – Software Configuration Management, pp. 584–612.
