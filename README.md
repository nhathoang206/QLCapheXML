# QLCafeXML V2

Website quản lý quán cà phê bằng ASP.NET Core MVC, .NET 10, SQL Server, XmlDocument, XDocument, XSD, XPath, LINQ và XSLT.

Mở **QLCafeXML.slnx** bằng **Visual Studio màu tím**, đặt QLCafeXML làm Startup Project, chọn **IIS Express**, bấm **F5**. Địa chỉ HTTP trong cấu hình hiện tại: http://localhost:63446.

Kết nối SQL được giữ trong **QLCafeXML/appsettings.Local.json**, không đưa lên Git hoặc bản publish. Trong Development, ứng dụng tự thử nâng cấp schema V2 lúc khởi động; nếu SQL chưa bật, bật dịch vụ rồi chạy lại ứng dụng. Các tài khoản cũ giữ nguyên mật khẩu sử dụng; mật khẩu trong database được chuyển thành hash.

Chi tiết chức năng, migration, bản sao lưu và kiểm thử: [docs/NangCapV2.md](docs/NangCapV2.md).

Nhánh tích hợp của kho chung hiện là **main**; nhánh làm việc của Hoàng là **Nhat-Hoang**. [Hướng dẫn chạy trên máy mới](docs/Hoang/HuongDanChay.md). [Bàn giao phần Nhật Hoàng và quy trình Pull Request](docs/Hoang/BanGiaoNhatHoang.md).

Kết quả mới ngày 17/12/2026: **162 ca phân biệt đều đạt** (66 XML, 44 MVC fixture, 52 SQL thật); bộ SQL đạt ở cả Debug và Release. [Chi tiết fixture Admin](docs/KiemThuFixtureAdmin_20261217.md). [Hướng dẫn ôn bảo vệ](docs/HuongDanBaoVe.md).

Kết quả kiểm thử trên IIS Express ngày 09/12/2026: [110 ca tự động và 46 bước thực tế](docs/KiemThuToanDien_20261209.md).

```powershell
dotnet restore QLCafeXML
dotnet run --project tools/DatabaseSetup -- --upgrade
dotnet run --project QLCafeXML --launch-profile http
```

Kiểm tra không cần mạng/database:

```powershell
dotnet run --project tools/Verification
dotnet run --project tools/HttpVerification
```

Kiểm tra SQL trên database tạm khi SQL Server sẵn sàng:

```powershell
dotnet run --project tools/UpgradeVerification
```

Kiểm tra riêng luồng phục vụ và giao diện của Hoàng trên Windows, cần SQL Server có quyền tạo/xóa database thử:

```powershell
dotnet run --project tools/ServingFlowVerification
```

Công cụ tạo database `QLCafe_HoangVerify_<GUID>`, chạy hóa đơn **65.000đ → nhận 100.000đ → thừa 35.000đ**, điều hướng đủ 15 món qua các trang SQL/DOM/XDocument và smoke giao diện; sau đó dọn database thử, đối chiếu dữ liệu nghiệp vụ gốc. Kết quả mới nhất ngày 17/12/2026: **40 kiểm tra luồng, 94 điều hướng và 35 smoke đều đạt**. Đã bổ sung kiểm tra lọc ngày biên, đầu vào thanh toán sai, thao tác lặp và rollback khi chuyển bàn sai nhân viên. Đây là các nhóm của lượt chạy riêng, có phạm vi giao nhau với các bộ trước; không cộng vào 162 ca như các chức năng mới.

[Đối chiếu Git với phân công phần Hoàng](docs/Hoang/RaSoatGit_20261217.md): đủ tệp mã nguồn được phân công trên `Nhat-Hoang`; ảnh giao diện và video minh chứng vẫn còn thiếu. Lượt rà soát này chỉ cập nhật nhánh `Nhat-Hoang` hiện có.

Migration không xóa database. Dữ liệu nghiệp vụ được sao lưu trước nâng cấp và trước mỗi lần đồng bộ XML. Báo cáo doanh thu dùng ngày thu tiền; dữ liệu lịch sử dùng ngày lập ước tính có đánh dấu.

Khi áp dụng bản nâng cấp vào dự án cũ, dùng gói ApDungNangCapQLCafeXML.ps1: kiểm tra checksum, dừng nếu mã nguồn đã thay đổi, sao lưu file trước khi ghi và giữ cấu hình kết nối riêng. Không cần file ZIP.
