# Odoo 19 ERP Lab – Quản lý và phát triển hệ thống ERP

## 1. Giới thiệu dự án

Dự án **Odoo 19 ERP Lab** được thực hiện nhằm tìm hiểu, triển khai và phát triển hệ thống quản trị doanh nghiệp ERP bằng nền tảng Odoo 19 Community.

Dự án sử dụng Docker Compose để xây dựng môi trường hoạt động, PostgreSQL để quản lý cơ sở dữ liệu và Git/GitHub để lưu trữ, quản lý mã nguồn.

Bên cạnh các chức năng có sẵn của Odoo, dự án xây dựng các Custom Module nhằm bổ sung và mở rộng chức năng theo yêu cầu thực hành.

### Mục tiêu dự án

- Tìm hiểu kiến trúc và cách hoạt động của hệ thống Odoo ERP.
- Triển khai Odoo 19 Community bằng Docker.
- Làm quen với cơ sở dữ liệu PostgreSQL.
- Xây dựng và quản lý các Custom Module.
- Thực hành quản lý mã nguồn bằng Git/GitHub.
- Tìm hiểu quy trình kiểm thử, phân quyền và bảo mật.

## 2. Công nghệ sử dụng

| Công nghệ | Vai trò |
|---|---|
| Odoo 19 Community | Nền tảng ERP |
| Python | Ngôn ngữ lập trình phát triển module |
| PostgreSQL 15 | Hệ quản trị cơ sở dữ liệu |
| Docker Desktop | Môi trường triển khai container |
| Docker Compose | Quản lý các dịch vụ của hệ thống |
| XML | Xây dựng giao diện và cấu hình module |
| Git / GitHub | Quản lý phiên bản và lưu trữ mã nguồn |
| Visual Studio Code | Môi trường viết và chỉnh sửa mã nguồn |

## 3. Cấu trúc thư mục dự án

```text
odoo-lab/
├── compose.yaml
├── .env.example
├── .gitignore
├── README.md
├── config/
│   └── odoo.conf.example
├── addons/
│   ├── lab_equipment/
│   │   ├── __init__.py
│   │   ├── __manifest__.py
│   │   ├── models/
│   │   ├── security/
│   │   ├── data/
│   │   ├── views/
│   │   └── tests/
│   └── lab_sale_extension/
│       ├── __init__.py
│       ├── __manifest__.py
│       ├── models/
│       └── views/
├── data/
│   ├── contacts.csv
│   └── products.csv
└── docs/
    ├── SRS.md
    ├── SWD.md
    ├── TEST_PLAN.md
    ├── DATA_DICTIONARY.md
    ├── ROLE_MATRIX.md
    └── DEPLOYMENT.md
```

### Mô tả

- `compose.yaml`: khai báo và quản lý các dịch vụ Docker.
- `.env.example`: file mẫu chứa biến môi trường.
- `.gitignore`: loại trừ file không đưa lên GitHub.
- `config/`: file cấu hình Odoo mẫu.
- `addons/`: các module tùy chỉnh của dự án.
- `data/`: dữ liệu mẫu (CSV) để import.
- `docs/`: tài liệu phân tích, thiết kế và kiểm thử.

## 4. Các Custom Module

### 4.1. Lab Equipment

Quản lý danh mục thiết bị và thông tin thiết bị trong phòng thực hành.

- Quản lý danh mục thiết bị (3 danh mục mặc định).
- Thêm, sửa thông tin thiết bị; không cho xóa, dùng Archive.
- Mã thiết bị duy nhất; số lượng > 0; đơn giá >= 0.
- Tự tính tổng giá trị = số lượng x đơn giá (VND).
- Trạng thái: Available, In Use, Maintenance; lọc và nhóm theo danh mục.
- Phân quyền: user nội bộ đọc/thêm/sửa; portal không có quyền.

### 4.2. Lab Sales Extension

Mở rộng Sales có sẵn của Odoo.

- Thêm trường Internal Project Code vào báo giá và đơn bán hàng.
- Kế thừa model `sale.order`, mở rộng giao diện bằng XML View Inheritance.
- Không sửa mã nguồn lõi Odoo; mã không được sao chép khi Duplicate đơn.

## 5. Hướng dẫn cài đặt và chạy dự án

### 5.1. Yêu cầu môi trường

Docker Desktop, Git, Visual Studio Code, trình duyệt web.

### 5.2. Clone repository

```bash
git clone <GITHUB_REPOSITORY_URL>
cd odoo-lab
```

### 5.3. Tạo file cấu hình

macOS / Linux / WSL:

```bash
cp .env.example .env
cp config/odoo.conf.example config/odoo.conf
```

Windows PowerShell:

```powershell
Copy-Item .env.example .env
Copy-Item config/odoo.conf.example config/odoo.conf
```

Mở `.env` và đổi mật khẩu:

```env
ODOO_DB_USER=odoo
ODOO_DB_PASSWORD=YOUR_PASSWORD
ODOO_HTTP_PORT=8069
```

Mở `config/odoo.conf`, đổi `admin_passwd` thành mật khẩu riêng (khác mật khẩu DB).

**Lưu ý:** không đưa `.env` và `config/odoo.conf` lên GitHub.

### 5.4. Khởi động hệ thống

```bash
docker compose config --quiet
docker compose pull
docker compose up -d
docker compose ps
docker compose logs --tail=100 web
docker compose logs --tail=50 db
```

### 5.5. Truy cập Odoo

Mở http://localhost:8069 (dùng cổng khác nếu đã đổi trong `.env`) và tạo database:

- Database Name: `odoo_lab`
- Master Password: giá trị `admin_passwd` trong `odoo.conf`
- Email / Password: tài khoản quản trị dùng cho lab
- Country: Vietnam
- Demo Data: bỏ chọn

Sau đó vào Apps cài CRM, Sales, Purchase, Inventory, Invoicing (Manufacturing nếu làm kịch bản sản xuất).

## 6. Hướng dẫn quản lý Custom Module

Cài đặt:

```bash
docker compose stop web
docker compose run --rm web odoo -d odoo_lab -i lab_equipment,lab_sale_extension --stop-after-init --no-http
docker compose up -d web
```

Cập nhật sau khi sửa code:

```bash
docker compose stop web
docker compose run --rm web odoo -d odoo_lab -u lab_equipment,lab_sale_extension --stop-after-init --no-http
docker compose up -d web
```

Chạy test tự động (tạo database `odoo_test` trước, bỏ demo data):

```bash
docker compose stop web
docker compose run --rm web odoo -d odoo_test -i lab_equipment --test-enable --test-tags /lab_equipment --stop-after-init --no-http
docker compose up -d web
```

Kiểm tra exit code sau mỗi lệnh (`echo $?` trên macOS/WSL, `$LASTEXITCODE` trên PowerShell); khác 0 là lỗi.

## 7. Quy trình làm việc với Git/GitHub

1. Clone repository.
2. Tạo branch theo chức năng: `git checkout -b feature/lab-equipment`
3. Lập trình hoặc cập nhật tài liệu.
4. Commit: `git add .` rồi `git commit -m "Add lab equipment module"`
5. Push: `git push origin feature/lab-equipment`
6. Tạo Pull Request, review, merge vào `main`.

Nguyên tắc:

- Không sửa trực tiếp `main` khi chưa thống nhất.
- Đặt tên commit rõ ràng.
- Kiểm tra code trước khi tạo Pull Request.
- Không đưa mật khẩu hoặc dữ liệu thật lên GitHub.
- Cập nhật tài liệu khi đổi chức năng.

## 8. Kiểm thử và nghiệm thu

- Khởi động Odoo bằng Docker Compose, kết nối PostgreSQL.
- Cài được hai module tùy chỉnh.
- Thêm, sửa, lọc, nhóm, archive thiết bị.
- Kiểm tra ràng buộc dữ liệu (số lượng, đơn giá, trùng mã).
- Kiểm tra mã dự án trên đơn bán hàng.
- Kiểm tra quyền user nội bộ và portal.
- Nâng cấp module không mất dữ liệu.
- Backup và restore.

Chi tiết trong `docs/TEST_PLAN.md`. Kết quả và hình ảnh minh chứng cập nhật vào thư mục `docs/`.

## 9. Quản lý dữ liệu và bảo mật

- Không commit `.env` và `config/odoo.conf`.
- Không đưa database dump, backup lên repository.
- Không dùng dữ liệu cá nhân hoặc khách hàng thật.
- Backup trước các thao tác có thể ảnh hưởng dữ liệu.
- Kiểm tra quyền truy cập bằng user thường, không dùng superuser.

Các file loại trừ được khai báo trong `.gitignore`.

## 10. Tài liệu dự án

| File | Nội dung |
|---|---|
| docs/SRS.md | Đặc tả yêu cầu phần mềm |
| docs/SWD.md | Tài liệu thiết kế phần mềm |
| docs/TEST_PLAN.md | Kế hoạch và kết quả kiểm thử |
| docs/DATA_DICTIONARY.md | Từ điển dữ liệu |
| docs/ROLE_MATRIX.md | Ma trận phân quyền |
| docs/DEPLOYMENT.md | Hướng dẫn triển khai |

## 11. Kết luận

Dự án giúp thực hành triển khai và phát triển một hệ thống ERP trên nền tảng Odoo Community, từ dựng môi trường Docker, quản lý mã nguồn bằng Git đến mở rộng chức năng, phân quyền và kiểm thử.

## 12. Tài liệu tham khảo

[1] Odoo 19 ERP Docker Custom Module Guide Illustrated, tài liệu thực hành do giảng viên cung cấp.

[2] Roger S. Pressman, *Software Engineering: A Practitioner's Approach*, Seventh Edition, McGraw-Hill, 2010. Chapter 22 – Software Configuration Management, pp. 584–612.
