# Phân tích Nhiệm vụ & Kế hoạch Đẩy Source Code GitHub (Nhóm 3 Người) — QLCafeXML

> Tài liệu này chia toàn bộ source code dự án **QLCafeXML V2** (Website quản lý quán cà phê bằng **ASP.NET Core MVC .NET 10 + SQL Server + XML: XmlDocument, XDocument, XSD, XPath, LINQ, XSLT**) cho **3 thành viên** theo **bảng phân chia công việc của nhóm** (`Phan_cong_3_thanh_vien.docx`) và **4 mốc thực hiện**, kèm danh sách **file source code cụ thể từng người từng giai đoạn** và quy trình Git/GitHub để đẩy code không bị xung đột (conflict).
>
> **Lưu ý**: Đây là phương án phân công rà soát, hoàn thiện tài liệu và bảo vệ dự án hiện có (xem thêm quy ước nhánh thực tế trên kho chung tại [docs/HuongDanGitNhom.md](docs/HuongDanGitNhom.md) và tài liệu ôn bảo vệ tại [docs/HuongDanBaoVe.md](docs/HuongDanBaoVe.md)).

---

## 1. Tổng quan phân vai 3 thành viên

| Thành viên | Phần phụ trách | Tệp chính | Sản phẩm báo cáo / bàn giao | Phần thuyết trình |
|---|---|---|---|---|
| **Nguyễn Đăng Thắng** (2415053122339) — *Trưởng nhóm, merge `main`/`master`* | **Nền tảng SQL, danh mục, tài khoản và tích hợp** | `CafeSchema`, `SqlCafeService`, `AccountSecurityService`, `DatabaseMigration`, `AccountController`, `AdminController`, `CatalogController` | Sơ đồ CSDL; Chương 1; phần khảo sát, phân tích và CSDL ([docs/BaoCao_Chuong1_CSDL.md](docs/BaoCao_Chuong1_CSDL.md)); kiểm tra phân quyền và fixture | Bài toán, CSDL và phân quyền |
| **Trần Nhật Hoàng** (2415053122115) | **Bàn phục vụ, hóa đơn, thanh toán và giao diện** | `InvoiceService`, `InvoicesController`, `Views/Invoices`, `Views/Catalog`, giao diện V3, `HoaDon.xslt` (bản in) | Luồng thanh toán 65.000 đồng, tiền thừa; ảnh giao diện; hướng dẫn chạy | Nghiệp vụ phục vụ và giao diện |
| **Nguyễn Hữu Tài** (2415141122118) | **XML, truy vấn, xác thực và báo cáo chuyển đổi** | `XmlCafeService`, `XmlLinqService`, `XmlSchemaValidator`, `XmlXPathService`, `XmlXsltService`, `XmlController`, `QLCAFE.xsd`, XSLT | Phần cài đặt XML; kiểm tra XML; kịch bản demo XML | Công nghệ XML |

**Bốn mốc thực hiện của nhóm** (tương ứng 4 giai đoạn ở mục 3):
1. Rà soát mã nguồn và dữ liệu.
2. Hoàn thiện từng module.
3. Tổng hợp báo cáo và bằng chứng kiểm thử.
4. Kiểm tra mục lục, thông tin thành viên và video trước bàn giao.

Mỗi người chịu trách nhiệm kiểm tra phần mình phụ trách và giải thích được luồng xử lý khi bảo vệ.

---

## 2. Quy ước nhánh GitHub & Quy tắc tránh Conflict

### Cấu trúc nhánh trên kho chung (`https://github.com/nhathoang206/QLCapheXML`)
- Nhánh cá nhân chính trên kho chung (theo [docs/HuongDanGitNhom.md](docs/HuongDanGitNhom.md)):
  - `Dang-Thang` (Nguyễn Đăng Thắng)
  - `Nhat-Hoang` (Trần Nhật Hoàng)
  - `Huu-Tai` (Nguyễn Hữu Tài)
- Khi phát triển theo từng giai đoạn, có thể tách nhánh phụ từ nhánh cá nhân hoặc `main`/`master` rồi tạo Pull Request:
  - `thang/gd1-rasoat-nenmong`, `thang/gd2-sql-taikhoan-danhmuc`, `thang/gd3-baocao-kiemthu`, `thang/gd4-ban-giao`
  - `hoang/gd1-rasoat-giaodien`, `hoang/gd2-hoadon-giaodien`, `hoang/gd3-baocao-kiemthu`, `hoang/gd4-ban-giao`
  - `tai/gd1-rasoat-xml`, `tai/gd2-xml-module`, `tai/gd3-baocao-kiemthu`, `tai/gd4-ban-giao`

### Quy tắc xử lý file dùng chung (Shared Files)
Các tệp dùng chung **được trao đổi trước khi sửa** và chạy kiểm tra trước khi hợp nhất:

| # | File dùng chung | Chủ sở hữu | Người thêm phần của mình (sau khi chủ sở hữu merge) |
|---|---|---|---|
| 1 | `QLCafeXML/Program.cs` | Thắng | Hoàng, Tài chỉ thêm đăng ký DI (nếu cần) |
| 2 | `QLCafeXML/Models/CafeSchema.cs` *(Entity/Field + ViewModel)* | Thắng | Hoàng thêm ViewModel giao diện nếu cần |
| 3 | `QLCafeXML/Models/UpgradeModels.cs` *(Record dùng chung: `AccountIdentity`, `SyncChange`, `SyncPreview`, `XmlBackup`, `TableServiceView`, `ReceiptView`)* | Thắng | Tài dùng cho đồng bộ XML; Hoàng dùng cho Bàn phục vụ / Bản in |
| 4 | `QLCafeXML/Services/SqlCafeUpgradeService.cs` *(partial `SqlCafeService`)* | Thắng | Tài thêm `PreviewImport` / `NormalizeLegacyPayments` |
| 5 | `QLCafeXML/Controllers/CatalogController.cs` | Thắng | Tài nối nhánh `source=xml`; Hoàng dùng `Views/Catalog` |
| 6 | `QLCafeXML/Views/Shared/_Layout.cshtml` | Hoàng | Thắng thêm menu Quản trị/Tài khoản; Tài thêm menu XML/Báo cáo |
| 7 | `QLCafeXML/wwwroot/css/cafe-theme.css` | Hoàng | Thắng, Tài chỉ thêm style trang của mình |

**Nguyên tắc**: Ở cuối mỗi giai đoạn, **Thắng merge trước**, sau đó **Hoàng pull → thêm phần của mình vào file đầu mối → tạo PR**, cuối cùng **Tài pull → thêm phần của mình → tạo PR**. Nhờ vậy mỗi người chỉ thêm vài dòng vào file đầu mối và không đè code nhau.

**Ranh giới giữa các phân hệ**:
- Tài cung cấp `XmlCafeService.List/Save/Delete(…, engine)` và `XmlXsltService.Transform(...)` → Thắng (Catalog) và Hoàng (bản in hóa đơn) chỉ **gọi**, không sửa nội dung.
- Thắng cung cấp `SqlCafeService.Snapshot()/Import(...)`, `[Authorize]`, `AccountIdentity` và `WriteAudit` → Hoàng, Tài chỉ **gọi**.
- Hoàng sở hữu `HoaDon.xslt`; Tài sở hữu `ThucDon.xslt`, `NhanVien.xslt` và dịch vụ chuyển đổi.

> **Lưu ý khi đẩy GitHub**: thư mục `QLCafeXML/tài liệu Công Nghệ XML/` có nhiều PDF lớn và ảnh menu `.png` (bản publish dùng `.webp`). `.gitignore` đã loại `docs/pdf-*.pdf`, `appsettings.Local.json`, `App_Data/Keys/`, `XMLData/Backups/`.

---

## 3. Phân chia công việc & Source code theo từng giai đoạn

---

### GIAI ĐOẠN 1: Rà soát mã nguồn và dữ liệu (Tuần 1–2)

#### Nguyễn Đăng Thắng — Khởi tạo repo, rà soát CSDL SQL & Schema nghiệp vụ
- **Nhiệm vụ**:
  - Khởi tạo repo, solution, project ASP.NET Core MVC .NET 10, cấu hình `Program.cs`.
  - Rà soát CSDL `QLCAFE` (7 bảng gốc: `TaiKhoan`, `NhanVien`, `LoaiMon`, `Mon`, `Ban`, `HoaDon`, `ChiTietHoaDon` trong `Quanlyquancafe.sql`), vẽ **sơ đồ CSDL**.
  - Rà soát `CafeSchema` (Entity/Field), `CafeIntegrity` và lớp `SqlCafeService`.
  - Bắt đầu **Chương 1** và phần **khảo sát, phân tích, CSDL** của báo cáo ([docs/BaoCao_Chuong1_CSDL.md](docs/BaoCao_Chuong1_CSDL.md)).
- **Source code chính giai đoạn 1**:
  - **Root & Cấu hình**: `.gitignore`, `.gitattributes`, `.editorconfig`, `.dockerignore`, `NuGet.Config`, `QLCafeXML.slnx`, `QLCafeXML/QLCafeXML.csproj`, `QLCafeXML/Dockerfile`, `QLCafeXML/appsettings.json`, `QLCafeXML/appsettings.Development.json`, `QLCafeXML/Properties/launchSettings.json`, `QLCafeXML/Program.cs`
  - **CSDL & Dịch vụ SQL**: `QLCafeXML/tài liệu Công Nghệ XML/Quanlyquancafe.sql`, `QLCafeXML/Models/CafeSchema.cs`, `QLCafeXML/Services/CafeIntegrity.cs`, `QLCafeXML/Services/SqlCafeService.cs`, `QLCafeXML/Services/CafeClock.cs`, `QLCafeXML/Services/UiErrors.cs`
  - **Công cụ**: `tools/DbProbe/*`, `tools/SqlSyntax/*`
  - **Báo cáo**: [docs/BaoCao_Chuong1_CSDL.md](docs/BaoCao_Chuong1_CSDL.md)

#### Trần Nhật Hoàng — Rà soát khung giao diện, ảnh & tài nguyên tĩnh
- **Nhiệm vụ**:
  - Rà soát khung giao diện dùng chung (`_Layout`, theme cà phê, icon, Bootstrap/jQuery) và trang lỗi.
  - Rà soát bộ ảnh đồ uống (ánh xạ `HinhAnh` → ảnh cục bộ qua `CafeImages`), dashboard và trang hướng dẫn.
- **Source code chính giai đoạn 1**:
  - `QLCafeXML/Views/_ViewImports.cshtml`, `Views/_ViewStart.cshtml`, `Views/Shared/_Layout.cshtml`, `_Layout.cshtml.css`, `Problem.cshtml`, `_Pager.cshtml`
  - `QLCafeXML/Views/Home/Index.cshtml`, `Guide.cshtml`, `Controllers/HomeController.cs`, `Models/CafeImages.cs`
  - `QLCafeXML/wwwroot/css/*`, `wwwroot/js/*`, `wwwroot/favicon.ico`, `wwwroot/images/*`, `wwwroot/lib/**`
  - `docs/Bo-anh-CafeXML.md`, `docs/CapNhatGiaoDien.md`

#### Nguyễn Hữu Tài — Rà soát dữ liệu XML, XSD & tài liệu tham chiếu
- **Nhiệm vụ**:
  - Rà soát cấu trúc `QLCAFE.xml` (6 bảng nghiệp vụ; không xuất `TaiKhoan` vì chứa mật khẩu) và lược đồ `QLCAFE.xsd` (kiểu dữ liệu, `key/keyref`, độ dài, trạng thái).
  - Rà soát `XmlSchemaValidator` (XSD validation thật, có dòng lỗi) và khung đọc XML an toàn.
  - Đối chiếu tài liệu môn Công nghệ XML với mã nguồn.
- **Source code chính giai đoạn 1**:
  - `QLCafeXML/XMLData/QLCAFE.xml`, `QLCafeXML/Schemas/QLCAFE.xsd`, `QLCafeXML/Services/XmlSchemaValidator.cs`, `tools/Generate-XmlData.ps1`
  - `QLCafeXML/tài liệu Công Nghệ XML/**` *(trừ `Quanlyquancafe.sql` của Thắng)*
  - `docs/pdf-index.txt`, `docs/pdf-1.txt` … `docs/pdf-20.txt`, `docs/DoiChieuTaiLieu.md`, `docs/Bai 3_Windows Forms Application with XML_V2.0.txt`, `docs/Mau bao cao.txt`, `docs/huong dan bai tap lon.txt`

---

### GIAI ĐOẠN 2: Hoàn thiện từng module (Tuần 3–6)

#### Nguyễn Đăng Thắng — Module Tài khoản, Phân quyền, Danh mục & Nâng cấp CSDL
- **Nhiệm vụ**:
  - **Tài khoản & phân quyền**: đăng nhập Cookie Authentication (CSDL gốc có `sp_DangNhap`, bản V2 nâng cấp sang `AccountSecurityService.Authenticate` đọc `MatKhauHash`, `Khoa`, `SecurityStamp` và kiểm tra bằng `PasswordHasher<string>`), phân quyền `Admin`/`NhanVien`, giới hạn 10 lượt đăng nhập/phút theo IP, xác thực phiên cookie; quản lý tài khoản (tạo/sửa, liên kết nhân viên, khóa/mở khóa), đổi mật khẩu (8–100 ký tự, có chữ và số), thu hồi phiên cũ, bảo vệ quản trị viên cuối cùng.
  - **Danh mục**: `CatalogController` (danh sách, lọc, chi tiết, thêm/sửa/xóa chỉ Admin) cho Thực đơn, Loại món, Bàn, Nhân viên; phân trang SQL `OFFSET/FETCH`.
  - **Nâng cấp CSDL V2**: `SchemaVersions`, `AuditLog`, `DataBackups`, index/ràng buộc; chuyển mật khẩu cũ sang hash; sao lưu trước nâng cấp; Nhật ký thay đổi và Sao lưu SQL.
- **Source code chính giai đoạn 2**:
  - `QLCafeXML/Controllers/AccountController.cs`, `AdminController.cs`, `CatalogController.cs`
  - `QLCafeXML/Services/AccountSecurityService.cs`, `CafeCookieEvents.cs`, `DatabaseMigration.cs`, `SqlCafeUpgradeService.cs`, `SqlCafeService.cs`
  - `QLCafeXML/Models/UpgradeModels.cs`, `QLCafeXML/Sql/UpgradeV2.sql`
  - `QLCafeXML/Views/Account/*`, `QLCafeXML/Views/Admin/*`
  - `tools/DatabaseSetup/*`, `docs/NangCapV2.md`

#### Trần Nhật Hoàng — Module Bàn phục vụ, Hóa đơn, Thanh toán & Giao diện V3
- **Source code chính giai đoạn 2**:
  - `QLCafeXML/Controllers/InvoicesController.cs`, `QLCafeXML/Services/InvoiceService.cs`
  - `QLCafeXML/Views/Invoices/*`, `QLCafeXML/Views/Catalog/*`, `QLCafeXML/XSLT/HoaDon.xslt`
  - Cập nhật `Views/Shared/_Layout.cshtml`, `wwwroot/css/cafe-theme.css`, `Views/Home/Index.cshtml`
  - `docs/GiaoDienV3_20261211.md`, `docs/RaSoatMenuVaChiTiet.md`

#### Nguyễn Hữu Tài — Module XML: CRUD, LINQ, XPath, XSLT & Đồng bộ SQL ↔ XML
- **Source code chính giai đoạn 2**:
  - `QLCafeXML/Services/XmlCafeService.cs`, `XmlLinqService.cs`, `XmlXPathService.cs`, `XmlXsltService.cs`
  - `QLCafeXML/Controllers/XmlController.cs`, `QLCafeXML/Views/Xml/*`
  - `QLCafeXML/XSLT/ThucDon.xslt`, `NhanVien.xslt`
  - `docs/HoanThienDoAnXML.md`

---

### GIAI ĐOẠN 3: Tổng hợp báo cáo và bằng chứng kiểm thử (Tuần 7–8)

- **Nguyễn Đăng Thắng**: `tools/HttpVerification/*`, `tools/SqlVerification/*`, `tools/UpgradeVerification/*`, `docs/KetQuaNangCapV2.md`, `docs/KiemThuToanDien_20261209.md`, `docs/MaTranKiemThu_20261209.csv`, `docs/KiemThuFixtureAdmin_20261217.md`.
- **Trần Nhật Hoàng**: `tools/Check-DrinkNavigation.ps1`, `tools/Smoke-Http.ps1`, cập nhật `README.md`, `docs/GiaoDienV3_20261211.md`.
- **Nguyễn Hữu Tài**: `tools/Verification/*`, `tools/Check-XmlErrors.ps1`, `docs/KetQuaKiemTra.md`, `docs/DoiChieuTaiLieu.md`, `docs/HoanThienDoAnXML.md`.

---

### GIAI ĐOẠN 4: Kiểm tra mục lục, thông tin thành viên và video trước bàn giao (Tuần 9–10)

- **Nguyễn Đăng Thắng**: kiểm tra mục lục báo cáo, thông tin thành viên (họ tên, MSSV), rà soát video phần bài toán/CSDL/phân quyền (`docs/HuongDanBaoVe.md`), hợp nhất nhánh qua PR.
- **Trần Nhật Hoàng**: kiểm tra ảnh giao diện, hướng dẫn chạy, video nghiệp vụ phục vụ (`Smoke-Http.ps1`, `Check-DrinkNavigation.ps1`).
- **Nguyễn Hữu Tài**: kiểm tra phần XML, video demo công nghệ XML (`tools/Verification`, `tools/Check-XmlErrors.ps1`).
