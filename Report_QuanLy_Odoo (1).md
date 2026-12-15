# Báo cáo: Triển khai Odoo 19 Community bằng Docker và phát triển module

Họ tên: Trần Trọng Nhật Anh  MSSV: 079207040549  Lớp: 012012210514
Môn học: Công nghệ phần mềm  Giảng viên: Nguyễn Văn Chiến

## 1. Giới thiệu

ERP (Enterprise Resource Planning) là hệ thống tích hợp dữ liệu và quy trình của doanh nghiệp: bán hàng, mua hàng, kho, kế toán, sản xuất dùng chung một mô hình dữ liệu và liên kết chứng từ với nhau.

Bài thực hành triển khai Odoo 19 Community trên Docker, cấu hình một doanh nghiệp thương mại nhỏ, chạy các quy trình nghiệp vụ liên thông và phát triển hai module tùy chỉnh.

Mục tiêu:
- Dựng môi trường Odoo 19 và PostgreSQL 15 bằng Docker Compose, dữ liệu persistent.
- Cấu hình công ty, danh mục, người dùng, phân quyền.
- Thực hành quy trình Purchase-to-Pay và Order-to-Cash.
- Xây dựng module Lab Equipment và Lab Sales Extension.
- Kiểm thử, backup/restore, quản lý mã nguồn bằng Git.

## 2. Công nghệ sử dụng

| Công nghệ | Vai trò |
|---|---|
| Odoo 19 Community | Nền tảng ERP |
| Python | Viết model và logic nghiệp vụ |
| XML | Giao diện, menu, dữ liệu mặc định |
| PostgreSQL 15 | Cơ sở dữ liệu |
| Docker Desktop, Docker Compose | Môi trường chạy và quản lý dịch vụ |
| Git, GitHub | Quản lý phiên bản |
| VS Code | Soạn mã nguồn |

## 3. Kiến trúc triển khai

```text
Web Browser (localhost:8069)
        |
Docker Compose
   |-- web: odoo:19.0   (addons ./addons, config ./config/odoo.conf)
   |-- db : postgres:15 (volume db_data)
   Volume odoo_data: filestore (tệp đính kèm)
```

- Odoo chỉ bind 127.0.0.1, không mở ra mạng LAN.
- PostgreSQL không publish cổng ra máy host; Odoo kết nối qua hostname `db`.
- Named volume giữ dữ liệu khi xóa container. Bind mount `addons` đưa code từ máy vào container.
- Mật khẩu nằm trong `.env` và `config/odoo.conf`, không đưa lên Git; repo chỉ chứa file `.example`.

## 4. Các bước cài đặt

1. Cài Docker Desktop (Windows dùng WSL 2).
2. Clone repo, tạo `.env` và `config/odoo.conf` từ file mẫu, đổi mật khẩu.
3. Chạy `docker compose config --quiet`, `docker compose pull`, `docker compose up -d`.
4. Kiểm tra bằng `docker compose ps` và `docker compose logs --tail=100 web`.
5. Mở http://localhost:8069, tạo database `odoo_lab` (Country Vietnam, bỏ demo data).
6. Cài các app CRM, Sales, Purchase, Inventory, Invoicing.

[Chèn ảnh: kết quả `docker compose ps`]
[Chèn ảnh: màn hình đăng nhập/App Launcher của Odoo]

## 5. Cấu hình hệ thống

| Hạng mục | Giá trị |
|---|---|
| Công ty | ABC Trading & Manufacturing (dữ liệu giả lập) |
| Quốc gia / Tiền tệ | Vietnam / VND |
| Múi giờ | Asia/Ho_Chi_Minh |
| Kho mặc định | WH / Kho chính |

### Người dùng và phân quyền
| Vai trò | Quyền |
|---|---|
| Salesperson | Tạo báo giá và đơn bán |
| Purchase officer | RFQ, PO |
| Warehouse operator | Nhập/xuất kho |
| Finance officer | Hóa đơn, thanh toán |
| ERP administrator | Cài addon, quản trị (dùng tài khoản riêng) |

Nhân viên nghiệp vụ không được cấp quyền Settings/Administration. Cần kiểm thử bằng user thật vì quyền chuẩn có thể rộng hơn mong muốn.

### Danh mục và dữ liệu mẫu
Thứ tự khai báo: công ty và tiền tệ, user và quyền, đơn vị tính, nhóm sản phẩm, kho, thuế, đối tác, sản phẩm. Dữ liệu import từ `data/contacts.csv` và `data/products.csv`.

| Mã | Tên | Loại | Giá mua (VND) | Giá bán (VND) |
|---|---|---|---|---|
| P001 | Chuột USB | Goods, Track Inventory | 100.000 | 150.000 |
| P002 | Bàn phím USB | Goods, Track Inventory | 200.000 | 300.000 |
| KIT-01 | Bộ bàn phím và chuột | Goods, Track Inventory | 0 | 430.000 |
| SV001 | Dịch vụ lắp đặt | Service | 0 | 100.000 |

Đối tác: CUS001 Công ty Khách hàng ABC; SUP001 Nhà cung cấp XYZ.

[Chèn ảnh: danh sách sản phẩm và đối tác sau khi import]

## 6. Quy trình ERP

### 6.1. Purchase-to-Pay
1. RFQ: mua 10 P001 từ SUP001, đơn giá 100.000 VND, Confirm thành PO (tổng trước thuế 1.000.000).
2. Receipt: nhập đủ 10, Validate. On Hand P001 = 10.
3. Tạo Vendor Bill từ PO, kiểm tra số lượng/đơn giá, post và đăng ký thanh toán.

[Chèn ảnh: PO, Receipt, Vendor Bill, On Hand]

### 6.2. Order-to-Cash
CRM opportunity -> Quotation -> Sales Order -> Delivery -> Customer Invoice -> Payment.
1. Tạo opportunity cho CUS001, tạo quotation.
2. Bán 3 P001, đơn giá 150.000 VND (tổng 450.000), Confirm.
3. Delivery: Validate. On Hand P001 = 7.
4. Create Invoice, kiểm tra tổng 450.000, post, đăng ký payment.

[Chèn ảnh: Sales Order, Delivery, Invoice, On Hand]

### 6.3. Manufacturing (tùy chọn)
Nhập thêm 2 P002; BOM: 1 KIT-01 = 1 P001 + 1 P002; MO sản xuất 2 KIT-01. Kết quả kỳ vọng: P001 = 5, P002 = 0, KIT-01 = 2.

Lưu ý: doanh số 450.000 không phải lợi nhuận vì còn giá vốn, thuế và chi phí.

## 7. Phát triển module tùy chỉnh

### 7.1. Lab Equipment

Yêu cầu:
| ID | Yêu cầu |
|---|---|
| REQ-01 | Khai báo nhóm thiết bị và thiết bị có mã duy nhất |
| REQ-02 | Thiết bị thuộc một nhóm, có tên, ngày mua, số lượng, đơn giá VND |
| REQ-03 | Tổng giá trị = số lượng x đơn giá; số lượng > 0, đơn giá >= 0 |
| REQ-04 | Trạng thái Available, In Use, Maintenance; lọc và nhóm theo danh mục |
| REQ-05 | User nội bộ đọc/thêm/sửa, không xóa, có Archive; portal không có quyền |

Cấu trúc module:
```text
lab_equipment/
├── __manifest__.py
├── models/equipment.py
├── security/ir.model.access.csv
├── data/category_data.xml
├── views/equipment_views.xml
└── tests/test_equipment.py
```

Thiết kế chính:
- Hai model: `lab.equipment.category` và `lab.equipment`.
- `total_value` là computed field lưu DB (`store=True`, `@api.depends('quantity','unit_price','currency_id')`).
- Ràng buộc SQL bằng `models.Constraint`: mã duy nhất, số lượng > 0, đơn giá >= 0, tên danh mục duy nhất.
- `category_id` dùng `ondelete='restrict'` để không xóa danh mục đang được dùng.
- Dữ liệu 3 danh mục mặc định (Computers, Network Devices, Accessories) đặt trong `noupdate="1"`.
- Quyền: `base.group_user` được read, write, create, không được unlink; portal không có ACL.
- Giao diện: list, form (nút đổi trạng thái, statusbar), search (lọc theo trạng thái, nhóm theo danh mục), action và menu.

Đoạn code trọng tâm:
```python
@api.depends('quantity', 'unit_price', 'currency_id')
def _compute_total_value(self):
    for record in self:
        amount = record.quantity * record.unit_price
        record.total_value = record.currency_id.round(amount) if record.currency_id else amount
```

### 7.2. Lab Sales Extension

- Thêm trường Internal Project Code vào báo giá và đơn bán, lưu mã dự án nội bộ.
- Kế thừa `sale.order` bằng `_inherit`; giao diện mở rộng bằng view inheritance (XPath chèn sau `partner_id`).
- `copy=False` để Duplicate đơn không sao chép mã.
- Không sửa mã nguồn lõi Odoo, không thêm ACL mới.

```python
class SaleOrder(models.Model):
    _inherit = 'sale.order'
    lab_project_code = fields.Char(string='Internal Project Code', copy=False)
```

### 7.3. Cài đặt và nâng cấp
```bash
docker compose stop web
docker compose run --rm web odoo -d odoo_lab -i lab_equipment,lab_sale_extension --stop-after-init --no-http
docker compose up -d web
```
Nâng cấp dùng `-u` thay cho `-i`. Kiểm tra exit code sau mỗi lệnh.

[Chèn ảnh: menu Lab Equipment, form thiết bị với tổng giá trị 36.000.000, trường Project Code trên báo giá]

## 8. Kiểm thử

### 8.1. Test tự động
| Test | Kiểm tra |
|---|---|
| test_total_value | 3 x 12.000.000 = 36.000.000; đổi số lượng 2 -> 24.000.000 |
| test_state_buttons | Chuyển đủ 3 trạng thái |
| test_user_cannot_delete | User nội bộ xóa bị AccessError |
| test_portal_cannot_read | Portal đọc bị AccessError |

Kết quả chạy: [dán log hoặc ảnh, ghi rõ số test pass].

### 8.2. Kiểm thử thủ công (UAT)
| ID | Thao tác | Kỳ vọng | Kết quả |
|---|---|---|---|
| EQ-T01 | Cài Lab Equipment trên DB sạch | Có app, 3 danh mục | |
| EQ-T02 | quantity=3, price=12.000.000 | total=36.000.000 | |
| EQ-T03 | Sửa quantity=2 | total=24.000.000 | |
| EQ-T04 | quantity=0 hoặc -1 | Không lưu được | |
| EQ-T05 | unit_price=-1 | Không lưu được | |
| EQ-T06 | Hai thiết bị cùng mã | Lần hai bị từ chối | |
| EQ-T07 | Lọc Maintenance | Thiết bị xuất hiện | |
| EQ-T08 | Archive thiết bị | Ẩn; tìm trong Archived | |
| EQ-T09 | User thường bấm Delete | Không được xóa | |
| EQ-T10 | Portal truy cập model | Bị từ chối | |
| SO-T01 | Nhập mã dự án trên báo giá | Lưu, mở lại đúng | |
| SO-T02 | Duplicate báo giá | Không sao chép mã | |
| SO-T03 | Confirm báo giá | Workflow chuẩn tiếp tục | |
| OPS-T01 | compose down rồi up (không `-v`) | Dữ liệu còn | |
| OPS-T02 | Backup rồi restore sang DB khác | Dữ liệu khớp | |

### 8.3. Nghiệm thu quy trình
| Checkpoint | Kỳ vọng | Kết quả |
|---|---|---|
| Purchase 10 P001 | Tổng 1.000.000 | |
| Sau receipt | On hand = 10 | |
| Sales 3 P001 | Tổng 450.000 | |
| Sau delivery | On hand = 7 | |
| Manufacturing (tùy chọn) | P001=5, P002=0, KIT-01=2 | |
| Persistence | Dừng/chạy lại, chứng từ còn | |

## 9. Vận hành, backup và xử lý sự cố

Backup: vào `/web/database/manager`, chọn Backup, định dạng ZIP (gồm database và filestore). Restore sang tên khác (ví dụ `odoo_restore_test`) và kiểm tra dữ liệu, tệp đính kèm; không ghi đè DB đang dùng. SQL dump chỉ gồm database, không gồm filestore.

Không chạy `docker compose down -v` khi chưa backup vì sẽ xóa toàn bộ dữ liệu.

| Sự cố | Xử lý |
|---|---|
| Port đã bị dùng | Đổi `ODOO_HTTP_PORT` trong `.env`, chạy lại `docker compose up -d` |
| Không kết nối DB | Xem `docker compose ps`, log db/web, kiểm tra `.env` |
| Không thấy module | Kiểm tra manifest, restart, Update Apps List, bỏ bộ lọc Apps |
| XML ParseError | Xem dòng lỗi trong log, kiểm tra tên field và XPath |
| AccessError | Kiểm tra user, nhóm, ACL; không chữa bằng sudo |

## 10. Bảo mật và quản lý mã nguồn

- Không commit `.env`, `config/odoo.conf`, database dump, backup, dữ liệu thật.
- Dùng 3 mật khẩu độc lập: role PostgreSQL, master password, mật khẩu đăng nhập Odoo.
- Quản lý bằng Git: mỗi chức năng một branch, commit rõ ràng, merge vào `main`.
- Nút `invisible`/`readonly` chỉ là giao diện, không thay thế kiểm soát quyền ở server.
- Cấu hình hiện tại chỉ phù hợp lab local, chưa phải production (chưa có HTTPS, role DB là superuser, `list_db=True`).

## 11. Kết luận

Bài thực hành đã triển khai được Odoo 19 Community trên Docker, cấu hình doanh nghiệp mẫu, thực hiện quy trình mua và bán liên thông, và xây dựng hai module tùy chỉnh có ràng buộc dữ liệu, phân quyền và kiểm thử.

Hạn chế: chỉ chạy trên một công ty, chưa có quy trình phê duyệt, chưa đánh giá localization kế toán/thuế Việt Nam. Hướng mở rộng: tự sinh mã thiết bị bằng sequence, quy trình duyệt mua thiết bị, báo cáo QWeb, dashboard.

## 12. Tài liệu tham khảo

[1] Odoo 19 ERP Docker Custom Module Guide Illustrated, tài liệu thực hành do giảng viên cung cấp.
[2] Odoo 19 Documentation, https://www.odoo.com/documentation/19.0/
[3] Roger S. Pressman, *Software Engineering: A Practitioner's Approach*, Seventh Edition, McGraw-Hill, 2010. Chapter 22.
