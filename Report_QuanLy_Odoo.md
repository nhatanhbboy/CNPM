# BÁO CÁO: QUẢN LÝ DỰ ÁN ODOO BẰNG GIT/GITHUB

## 1. Giới thiệu

Odoo là một hệ thống ERP mã nguồn mở, hỗ trợ doanh nghiệp quản lý nhiều hoạt động như bán hàng, mua hàng, kho hàng, nhân sự và kế toán.

Trong quá trình triển khai và phát triển Odoo, việc sử dụng Git/GitHub rất cần thiết để quản lý mã nguồn, lưu trữ tài liệu và hỗ trợ các thành viên làm việc nhóm.

Mục tiêu của việc quản lý dự án Odoo trên GitHub là:
- Lưu trữ mã nguồn và các module tùy chỉnh.
- Theo dõi lịch sử thay đổi của dự án.
- Hỗ trợ nhiều thành viên cùng phát triển.
- Dễ dàng kiểm tra, sửa lỗi và cập nhật chương trình.
- Đảm bảo dự án có thể được triển khai lại trên máy tính khác.

## 2. Những thành phần cần quản lý trong dự án Odoo

Dựa trên tài liệu hướng dẫn Odoo 19 Community, nhóm xác định các thành phần cần được quản lý trên GitHub như sau:

### 2.1. Cấu hình môi trường triển khai

Bao gồm:
- `compose.yaml`: Cấu hình các dịch vụ Docker như Odoo và PostgreSQL.
- `.env.example`: File mẫu chứa các biến môi trường cần thiết.
- `config/odoo.conf.example`: File cấu hình mẫu của Odoo.
- `.gitignore`: Quy định những file không được đưa lên Git.

Các file này giúp các thành viên có thể thiết lập môi trường Odoo thống nhất.

### 2.2. Mã nguồn các Custom Module

Đây là thành phần quan trọng nhất cần quản lý trong GitHub.

Các module tùy chỉnh được lưu trong thư mục `addons/`.

Ví dụ:

**Module 1: Lab Equipment**
- `__manifest__.py`: Khai báo thông tin module và các thành phần phụ thuộc.
- `__init__.py`: Khởi tạo module.
- `models/`: Chứa các model và xử lý nghiệp vụ bằng Python.
- `views/`: Chứa giao diện XML.
- `security/`: Quản lý quyền truy cập.
- `data/`: Chứa dữ liệu khởi tạo.
- `tests/`: Chứa các chương trình kiểm thử.

**Module 2: Lab Sales Extension**
- Mở rộng chức năng Sales có sẵn của Odoo.
- Bổ sung trường thông tin mã dự án nội bộ vào đơn bán hàng.
- Quản lý mã nguồn Python và giao diện XML.

Nhóm cần lưu trữ đầy đủ mã nguồn của các module để thuận tiện chỉnh sửa và phát triển trong tương lai.

### 2.3. Tài liệu dự án

Nhóm nên quản lý các tài liệu sau trên GitHub:

| Tên file | Nội dung |
|---|---|
| README.md | Giới thiệu và hướng dẫn sử dụng dự án |
| SRS.md | Tài liệu yêu cầu phần mềm |
| SWD.md | Tài liệu thiết kế phần mềm |
| TEST_PLAN.md | Kế hoạch kiểm thử |
| DATA_DICTIONARY.md | Từ điển dữ liệu |
| ROLE_MATRIX.md | Bảng phân quyền người dùng |
| DEPLOYMENT.md | Hướng dẫn triển khai hệ thống |

Việc lưu trữ tài liệu giúp các thành viên hiểu rõ mục tiêu, chức năng và cách vận hành dự án.

### 2.4. Kiểm thử và quản lý thay đổi

GitHub còn hỗ trợ nhóm quản lý quá trình phát triển thông qua:
- Branch: Tạo nhánh riêng cho từng chức năng hoặc nhiệm vụ.
- Commit: Lưu lại những thay đổi trong mã nguồn.
- Pull Request: Gửi yêu cầu hợp nhất mã nguồn.
- Code Review: Kiểm tra mã nguồn trước khi hợp nhất.
- Test Evidence: Lưu lại kết quả kiểm thử.

Nhờ đó, nhóm có thể hạn chế lỗi khi nhiều thành viên cùng chỉnh sửa dự án.

## 3. Những thành phần không nên đưa lên GitHub

Không phải tất cả dữ liệu của Odoo đều cần được lưu trữ trong repository.

Một số thành phần cần loại trừ gồm:

| Thành phần | Lý do |
|---|---|
| `.env` | Có thể chứa mật khẩu cơ sở dữ liệu |
| `config/odoo.conf` | Có thể chứa master password |
| `backups/` | Chứa dữ liệu sao lưu |
| Database dump | Có thể chứa dữ liệu hệ thống |
| Dữ liệu khách hàng thật | Đảm bảo quyền riêng tư và bảo mật |
| `__pycache__/` | File phát sinh trong quá trình chạy Python |
| `*.pyc` | File Python đã biên dịch |
| `.DS_Store` | File hệ thống macOS |
| `.vscode/` | Cấu hình cá nhân của VS Code |

Thay vì đưa các file cấu hình có mật khẩu lên GitHub, nhóm chỉ nên đưa các file mẫu như `.env.example` và `odoo.conf.example`.

## 4. Đề xuất cấu trúc Repository trên GitHub

Nhóm đề xuất tổ chức repository theo cấu trúc sau:

```text
odoo-lab/
│
├── compose.yaml
├── .env.example
├── .gitignore
│
├── config/
│   └── odoo.conf.example
│
├── addons/
│   ├── lab_equipment/
│   │   ├── __init__.py
│   │   ├── __manifest__.py
│   │   ├── models/
│   │   ├── views/
│   │   ├── security/
│   │   ├── data/
│   │   └── tests/
│   │
│   └── lab_sale_extension/
│       ├── __init__.py
│       ├── __manifest__.py
│       ├── models/
│       └── views/
│
├── docs/
│   ├── SRS.md
│   ├── SWD.md
│   ├── TEST_PLAN.md
│   ├── DATA_DICTIONARY.md
│   ├── ROLE_MATRIX.md
│   └── DEPLOYMENT.md
│
└── README.md
```

Cấu trúc trên giúp phân chia rõ ràng giữa cấu hình hệ thống, mã nguồn module và tài liệu dự án.

## 5. Quy trình làm việc nhóm với Git/GitHub

Nhóm đề xuất quy trình làm việc như sau:

**Bước 1:** Tạo repository chung trên GitHub.

**Bước 2:** Các thành viên Clone repository về máy tính cá nhân.

**Bước 3:** Tạo branch riêng cho từng nhiệm vụ được phân công.

**Bước 4:** Thực hiện lập trình, chỉnh sửa module hoặc cập nhật tài liệu.

**Bước 5:** Commit và Push những thay đổi lên GitHub.

**Bước 6:** Tạo Pull Request để các thành viên kiểm tra mã nguồn.

**Bước 7:** Sau khi kiểm tra và xác nhận không có lỗi, tiến hành Merge vào nhánh chính.

Quy trình này giúp nhóm làm việc có tổ chức, hạn chế xung đột mã nguồn và dễ dàng theo dõi tiến độ.

## 6. Kết luận

Qua quá trình tìm hiểu tài liệu Odoo 19 Community, nhóm nhận thấy Git/GitHub đóng vai trò quan trọng trong việc quản lý và phát triển hệ thống Odoo.

Những thành phần cần quản lý bao gồm mã nguồn Custom Module, file cấu hình mẫu, tài liệu dự án và các chương trình kiểm thử. Bên cạnh đó, nhóm cần loại trừ những file chứa mật khẩu, dữ liệu cá nhân và bản sao lưu để đảm bảo an toàn thông tin.

Việc tổ chức repository hợp lý và sử dụng quy trình Branch, Commit, Pull Request sẽ giúp các thành viên phối hợp hiệu quả, dễ dàng bảo trì và mở rộng hệ thống Odoo trong tương lai.

## TÀI LIỆU THAM KHẢO

[1] Roger S. Pressman, *Software Engineering: A Practitioner’s Approach*, Seventh Edition, McGraw-Hill, 2010. Chapter 22: Software Configuration Management, pp. 584–612.

[2] Odoo 19 ERP Docker Custom Module Guide Illustrated. Tài liệu hướng dẫn thực hành Odoo 19 do giảng viên cung cấp.
