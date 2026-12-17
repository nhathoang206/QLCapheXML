# Chương 1: Khảo sát, Phân tích Bài toán & Cơ sở dữ liệu `QLCAFE`

> Tài liệu phần phụ trách **Giai đoạn 1** của **Nguyễn Đăng Thắng (2415053122339)** — Rà soát bài toán, lược đồ CSDL `QLCAFE` và lớp dịch vụ SQL nền tảng cho hệ thống **QLCafeXML V2**.

---

## 1.1. Đặt vấn đề & Phạm vi hệ thống

**QLCafeXML** là ứng dụng web quản lý quán cà phê xây dựng trên **ASP.NET Core MVC (.NET 10)**, kết hợp **SQL Server** để vận hành nghiệp vụ trực tiếp và hệ sinh thái **XML** (`XmlDocument`, `XDocument`, `XSD`, `XPath`, `LINQ to XML`, `XSLT`) để trao đổi, kiểm tra, truy vấn và kết xuất báo cáo.

### Hai nhóm người dùng và phân quyền
- **Quản trị viên (`Admin`)**:
  - Quản lý danh mục: Thực đơn (`Mon`), Loại món (`LoaiMon`), Danh mục bàn (`Ban`), Nhân viên (`NhanVien`).
  - Quản lý tài khoản (`AdminController.Accounts`): tạo/sửa tài khoản, gán nhân viên, đổi quyền, khóa/mở khóa (có cơ chế bảo vệ quản trị viên hoạt động cuối cùng).
  - Truy cập Trung tâm XML (`XmlController`), Báo cáo LINQ, Nhật ký thay đổi (`AuditLog`) và Sao lưu SQL (`DataBackups`).
- **Nhân viên (`NhanVien`)**:
  - Phục vụ bàn và hóa đơn (`InvoicesController`): mở bàn, tạo hóa đơn, thêm/sửa/xóa dòng món, chuyển bàn, thanh toán (tiền mặt có kiểm tra tiền khách đưa và tính tiền thừa; chuyển khoản), hủy hóa đơn chưa thanh toán, in hóa đơn 80 mm (`HoaDon.xslt`).
  - Xem thực đơn và chi tiết đồ uống (`CatalogController` với `entity=Mon`, `source=sql`).
  - Đổi mật khẩu cá nhân (`AccountController.Password`).

---

## 1.2. Kiến trúc dữ liệu & Sơ đồ Cơ sở dữ liệu `QLCAFE`

CSDL gốc được định nghĩa trong [Quanlyquancafe.sql](../QLCafeXML/tài%20liệu%20Công%20Nghệ%20XML/Quanlyquancafe.sql) gồm **7 bảng** chính, sau đó được mở rộng thêm cột và 3 bảng hệ thống ở [UpgradeV2.sql](../QLCafeXML/Sql/UpgradeV2.sql) (thực thi tự động trong transaction qua `DatabaseMigration` hoặc công cụ `tools/DatabaseSetup -- --upgrade`).

### Sơ đồ quan hệ thực thể (ERD)

```mermaid
erDiagram
    NhanVien ||--o{ TaiKhoan : "MaNV (V2)"
    NhanVien ||--o{ HoaDon : "MaNV"
    Ban ||--o{ HoaDon : "MaBan"
    LoaiMon ||--o{ Mon : "MaLoai"
    HoaDon ||--|{ ChiTietHoaDon : "MaHD"
    Mon ||--o{ ChiTietHoaDon : "MaMon"

    TaiKhoan {
        nvarchar50 TenDangNhap PK
        nvarchar100 MatKhau
        nvarchar20 Quyen
        nvarchar512 MatKhauHash "V2"
        bit Khoa "V2"
        uniqueidentifier SecurityStamp "V2"
        nvarchar10 MaNV FK "V2"
    }
    NhanVien {
        nvarchar10 MaNV PK
        nvarchar100 HoTen
        nvarchar10 GioiTinh
        date NgaySinh
        nvarchar200 DiaChi
        nvarchar15 SDT
        nvarchar50 ChucVu
    }
    LoaiMon {
        nvarchar10 MaLoai PK
        nvarchar100 TenLoai
        nvarchar250 MoTa
    }
    Mon {
        nvarchar10 MaMon PK
        nvarchar100 TenMon
        nvarchar10 MaLoai FK
        decimal18_0 DonGia
        nvarchar250 MoTa
        nvarchar250 HinhAnh
        nvarchar50 TrangThai
    }
    Ban {
        nvarchar10 MaBan PK
        nvarchar50 TenBan
        nvarchar50 TrangThai
    }
    HoaDon {
        nvarchar10 MaHD PK
        nvarchar10 MaBan FK
        nvarchar10 MaNV FK
        datetime NgayLap
        decimal18_0 TongTien
        nvarchar50 TrangThai
        datetime2 NgayThanhToan "V2"
        bit NgayThanhToanUocTinh "V2"
        nvarchar20 PhuongThucThanhToan "V2"
        decimal18_0 TienKhachDua "V2"
    }
    ChiTietHoaDon {
        nvarchar10 MaHD PK,FK
        nvarchar10 MaMon PK,FK
        int SoLuong
        decimal18_0 DonGia
        decimal18_0 ThanhTien
    }
```

### Bảng hệ thống bổ sung trong V2 (`UpgradeV2.sql`)
- **`SchemaVersions(VersionNumber PK, AppliedAt)`**: ghi nhận phiên bản schema đã nâng cấp (hiện tại `VersionNumber = 2`).
- **`AuditLog(Id PK, CreatedAt, Actor, ActionName, Resource, Detail)`**: lưu nhật ký thao tác quản trị, hóa đơn, tài khoản và đồng bộ.
- **`DataBackups(Id PK, CreatedAt, Actor, Reason, XmlContent)`**: lưu snapshot XML trước khi nâng cấp hoặc trước khi nhập XML → SQL để có thể tải về và phục hồi.

---

## 1.3. Chi tiết rà soát Schema, Ràng buộc toàn vẹn & Lớp dịch vụ nền tảng

### 1. Lược đồ thực thể thống nhất — `QLCafeXML/Models/CafeSchema.cs`
- Định nghĩa tập 6 bảng nghiệp vụ xuất/nhập giữa SQL Server và XML (`LoaiMon`, `NhanVien`, `Ban`, `Mon`, `HoaDon`, `ChiTietHoaDon`) trong `CafeSchema.Entities`.
- Không đưa bảng `TaiKhoan` vào `CafeSchema` / `QLCAFE.xml` nhằm tránh rò rỉ thông tin xác thực khi xuất/nhập XML.
- Hàm `CafeSchema.Parse(...)` chuẩn hóa dữ liệu đầu vào: kiểm tra bắt buộc, độ dài chuỗi, tập giá trị hợp lệ (`TrangThaiBan`, `TrangThaiMon`, `TrangThaiHD`, `PhuongThucThanhToan`), định dạng mã `[A-Za-z0-9_-]+`, số điện thoại, ngày sinh không ở tương lai, và số tiền nguyên không âm tối đa 18 chữ số.
- `CafeSchema.EmptyDataSet()` khởi tạo `DataSet("NewDataSet")` với `Locale = CultureInfo.InvariantCulture` và khóa chính (`ChiTietHoaDon` dùng khóa ghép `(MaHD, MaMon)`).

### 2. Kiểm tra toàn vẹn nghiệp vụ — `QLCafeXML/Services/CafeIntegrity.cs`
Hàm `CafeIntegrity.Ensure(DataSet ds)` kiểm tra chéo toàn bộ `DataSet` trước khi xác nhận nhập XML hoặc kiểm chứng dữ liệu:
- Đúng khóa ngoại giữa `Mon → LoaiMon`, `HoaDon → Ban`, `HoaDon → NhanVien`, `ChiTietHoaDon → HoaDon`, `ChiTietHoaDon → Mon`.
- `ThanhTien == SoLuong * DonGia` trên từng dòng `ChiTietHoaDon`.
- `TongTien` trên `HoaDon` bằng tổng `ThanhTien` các dòng chi tiết của hóa đơn đó.
- **Ràng buộc 2 chiều Bàn ↔ Hóa đơn**: mỗi bàn chỉ có tối đa 1 hóa đơn `Chưa thanh toán`; nếu có hóa đơn đang mở thì bàn phải có trạng thái `Có khách`, và ngược lại bàn `Có khách` bắt buộc phải có hóa đơn đang mở (tương ứng unique filtered index `UX_HoaDon_BanDangMo` trong SQL).
- **Ràng buộc thanh toán**: hóa đơn `Đã thanh toán` phải có `TongTien > 0`, có `NgayThanhToan >= NgayLap`; nếu thanh toán `Tiền mặt` và có `TienKhachDua` thì `TienKhachDua >= TongTien` (khớp check constraint `CK_HoaDon_NgayThuTien` và `CK_HoaDon_TienKhachDua`).

### 3. Dịch vụ SQL nền tảng — `QLCafeXML/Services/SqlCafeService.cs`
- Dùng `Microsoft.Data.SqlClient` với truy vấn tham số hóa (`SqlParameter`) tránh SQL Injection (kể cả thoát ký tự wildcard trong bộ lọc `LIKE ... ESCAPE '~'`).
- Cung cấp các phương thức lõi: `Connect()`, `List(...)`, `Snapshot()` (đọc nhất quán 6 bảng dưới `IsolationLevel.Serializable`), `MenuXml()`, `Insert(...)`, `Update(...)`, `Delete(...)`, `Import(...)`.
- Kết hợp với `CafeClock.cs` (múi giờ Việt Nam `SE Asia Standard Time` / `Asia/Ho_Chi_Minh`) và `UiErrors.cs` (`CafeExceptionFilter`) để chuẩn hóa thông báo lỗi thân thiện khi hiển thị ra giao diện.

### 4. Công cụ kiểm tra SQL giai đoạn 1
- **`tools/DbProbe`**: kiểm tra kết nối SQL Server qua `ConnectionStrings:QLCAFE`.
- **`tools/SqlSyntax`**: kiểm tra cú pháp tách batch `GO` trên `Quanlyquancafe.sql` và `UpgradeV2.sql`.
