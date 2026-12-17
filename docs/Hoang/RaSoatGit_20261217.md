# Đối chiếu Git và bổ sung phần Nhật Hoàng — 17/12/2026

Thành viên: **Trần Nhật Hoàng — 2415053122115**. Nguồn đối chiếu là bản `PHAN_CONG_NHIEM_VU_3_NGUOI_QLCAFEXML.md` người dùng cung cấp. Kho: `https://github.com/nhathoang206/QLCapheXML.git`, remote `nhom`.

Theo yêu cầu, làm trực tiếp trên **`Nhat-Hoang`**, không tạo nhánh. Sau `git fetch nhom`, HEAD và `nhom/Nhat-Hoang` cùng ở `b1db32d` trước lượt bổ sung. Việc rà soát dựa trên cây Git của nhánh này, không chỉ dựa vào tệp đang nằm trên máy. Các tệp đã tồn tại không được ghi nhận thành mã mới của lượt này. Không hợp nhất sang `main`.

## 1. Phần đã có trong Git

Đối chiếu `git ls-tree -r --name-only nhom/Nhat-Hoang` với danh sách riêng của Hoàng: **35/35 tệp cụ thể**, **31 tệp ảnh menu** và **60 tệp thư viện** đều được theo dõi. Các tệp cập nhật lặp lại giữa giai đoạn chỉ tính một lần.

| Phạm vi | Các tệp/nhóm đã có |
|---|---|
| Khung Razor | `Views/_ViewImports.cshtml`, `Views/_ViewStart.cshtml`; `Views/Shared/_Layout.cshtml`, `_Layout.cshtml.css`, `Problem.cshtml`, `_Pager.cshtml` |
| Trang chủ, hướng dẫn, ảnh | `Controllers/HomeController.cs`, `Models/CafeImages.cs`; `Views/Home/Index.cshtml`, `Guide.cshtml` |
| Tài nguyên giao diện | `wwwroot/css/cafe-theme.css`, `site.css`; `wwwroot/js/site.js`, `wwwroot/favicon.ico`, `wwwroot/images/icons.svg`, `cafe-hero.png`, `cafe-hero.webp`; `anh1.png` |
| Ảnh menu | `wwwroot/images/menu/`: 15 PNG, 15 WebP, `placeholder.svg` |
| Thư viện | `wwwroot/lib/`: 60 tệp Bootstrap, jQuery, validation và giấy phép |
| Bàn, hóa đơn, thanh toán | `Controllers/InvoicesController.cs`, `Services/InvoiceService.cs`; `Views/Invoices/Index.cshtml`, `Detail.cshtml`, `Tables.cshtml`; `XSLT/HoaDon.xslt` |
| Giao diện danh mục | `Views/Catalog/Index.cshtml`, `Detail.cshtml`, `Edit.cshtml`, `DrinkNotFound.cshtml` |
| Tài liệu được giao | `docs/Bo-anh-CafeXML.md`, `CapNhatGiaoDien.md`, `GiaoDienV3_20261211.md`, `RaSoatMenuVaChiTiet.md`; `README.md` |
| Script được giao | `tools/Check-DrinkNavigation.ps1`, `tools/Smoke-Http.ps1` |

Các đường dẫn mã ứng dụng trong bảng nằm dưới `QLCafeXML/`. Bộ kiểm tra bổ sung `tools/ServingFlowVerification` và tài liệu `docs/Hoang/` cũng đã có trong nhánh trước lượt rà soát.

## 2. Phần bổ sung trong lượt này

**Sửa lỗi lọc hóa đơn:** `/Invoices?to=9999-12-31` trước sửa trả HTTP 500. Nguyên nhân là `to.Date.AddDays(1)` vượt giới hạn ngày của .NET. Controller hiện so sánh trực tiếp phần ngày, vẫn bao gồm toàn bộ ngày kết thúc. Ca tái hiện thất bại trước sửa và đạt sau sửa.

**Bổ sung 19 kiểm tra tích hợp:** ngày cuối hỗ trợ; khoảng cùng ngày; ngày bắt đầu; ngày sai và khoảng đảo ngược; thanh toán hóa đơn rỗng; tạo trùng bàn bận; số lượng 0/10.001; món không tồn tại; xóa hóa đơn mở; rollback chuyển bàn khi nhân viên không tồn tại; tiền âm, lẻ, sai định dạng và vượt 18 chữ số; phương thức sai; gửi lại thanh toán; sửa hóa đơn đã hủy.

Các POST bị từ chối được kiểm tra cả thông báo lỗi và snapshot trước/sau của sáu bảng nghiệp vụ thử, trong đó có trạng thái hai bàn khi chuyển bàn thất bại. Dữ liệu nghiệp vụ gốc chỉ được đọc để đối chiếu.

## 3. Kết quả chạy lại

| Kiểm tra | Kết quả |
|---|---:|
| Build Debug ứng dụng | 0 lỗi, 0 cảnh báo |
| Build Release ứng dụng | 0 lỗi, 0 cảnh báo |
| `node --check QLCafeXML/wwwroot/js/site.js` | Đạt |
| `ServingFlowVerification` | 40 đạt, 0 lỗi |
| `Check-DrinkNavigation.ps1` | 94 đạt, 0 lỗi |
| `Smoke-Http.ps1` | 35 đạt, 0 lỗi |
| `HttpVerification` — MVC fixture chỉ đọc | 44 đạt, 0 lỗi |

Luồng 65.000đ, nhận 100.000đ, thừa 35.000đ, chuyển khoản và bản in XSLT từ SQL hiện tại đều đạt. Database thử đã được dọn; snapshot dữ liệu nghiệp vụ gốc và byte XML chính không đổi. Không cộng các số này với tổng kiểm thử cũ vì có phạm vi giao nhau.

Log cục bộ: `artifacts/hoang-serving/489a23dfb3e341b9b5c088a4b70ce501/` gồm `result.txt`, `Check-DrinkNavigation.log`, `Smoke-Http.log`, `receipt-65000.html`. Artifacts không đưa lên Git. Lượt chạy trong sandbox ban đầu bị chính sách thực thi chặn script PowerShell; lần chạy ngoài sandbox theo phê duyệt đã hoàn tất cả hai script, không đổi chính sách hệ thống.

## 4. Phần còn thiếu có xác nhận

Git hiện chưa có ảnh trong `docs/Hoang/AnhGiaoDien/`, và không có video MP4/MOV/WebM/AVI. Công cụ Computer Use dừng khi chọn Cốc Cốc với lý do chưa hỗ trợ thực thi chính sách URL cho trình duyệt này. Vì vậy chưa có ảnh chụp mới, chưa kiểm tra lại JavaScript/responsive bằng trình duyệt và chưa xác minh video; các kiểm thử HTTP không thay thế những minh chứng này.

- [Danh sách sáu ảnh cần chụp](AnhGiaoDien/README.md).
- [Hướng dẫn khởi chạy dữ liệu thử bằng `--serve`](HuongDanChay.md).
- [Kịch bản và lời thuyết trình nghiệp vụ](KichBanNghiepVu.md).

Tài liệu kịch bản đã sẵn sàng; không đánh dấu video hoàn thành khi chưa có bản ghi thực tế. Phần mã, kiểm thử và hướng dẫn có thể bàn giao trên nhánh `Nhat-Hoang` hiện tại.
