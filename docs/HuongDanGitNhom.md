# Hướng dẫn Git cho nhóm QLCafeXML

Kho chung: https://github.com/nhathoang206/QLCapheXML. Nhánh tích hợp: `master`.

Tên nhánh theo yêu cầu mới dùng dấu gạch nối vì Git không chấp nhận dấu cách. Ba nhánh được tạo từ cùng bản `master` đã bàn giao; sau đó mỗi người phát triển trên nhánh của mình.

| Thành viên | MSSV | Nhánh | Phụ trách |
|---|---|---|---|
| Nguyễn Đăng Thắng | 2415053122339 | `Dang-Thang` | SQL, schema, danh mục, tài khoản và phân quyền |
| Trần Nhật Hoàng | 2415053122115 | `Nhat-Hoang` | Bàn phục vụ, hóa đơn, thanh toán và giao diện |
| Nguyễn Hữu Tài | 2415141122118 | `Huu-Tai` | DOM, XDocument, XSD, XPath, LINQ, XSLT và đồng bộ XML |

## 1. Lấy dự án trên máy mới

Thắng và Tài chạy trong thư mục cha muốn lưu dự án, không clone đè lên một dự án đang có:

```powershell
git clone --origin nhom --branch master https://github.com/nhathoang206/QLCapheXML.git
cd QLCapheXML
git remote -v
git status --short --branch
```

Máy hiện tại của Hoàng dùng dự án ở `C:\Users\nhath\Documents\Codex\2026-12-08\new-chat\QLCafeXML`, không cần clone lại. Remote `origin` của máy này vẫn là kho cũ `https://github.com/nhathoang206/QLCafeXML.git`; remote `nhom` là kho chung có chữ **ph** trong `QLCapheXML`. Các lệnh push trong tài liệu luôn ghi rõ `nhom`.

Nếu đã có một bản clone khác, kiểm tra trước khi thêm remote:

```powershell
git remote -v
git remote get-url --all nhom
git remote get-url --push --all nhom
```

Chỉ khi chưa có remote `nhom`, chạy:

```powershell
git remote add nhom https://github.com/nhathoang206/QLCapheXML.git
```

Nếu `nhom` đang trỏ tới nơi khác, dừng để kiểm tra với Hoàng; giữ nguyên các remote và lịch sử đang có.

## 2. Mỗi người tự cấu hình tác giả

Trong bản clone của mình, thay hai giá trị mẫu dưới đây bằng **họ tên của mình** và **email của chính mình đã xác minh trên GitHub**, hoặc email noreply do trang GitHub Settings → Emails cấp. Không dùng email hay danh tính của người khác.

```powershell
git config --local user.name "HO_TEN_CUA_BAN"
git config --local user.email "EMAIL_GITHUB_CUA_BAN"
git config --show-origin --get-regexp '^user\.(name|email)$'
git var GIT_AUTHOR_IDENT
```

Tên tương ứng: Thắng dùng `Nguyễn Đăng Thắng`; Hoàng dùng `Trần Nhật Hoàng`; Tài dùng `Nguyễn Hữu Tài`. Không chạy nguyên giá trị mẫu. MSSV dùng để nhận diện thành viên, không phải email.

Máy Hoàng khi bàn giao giữ nguyên danh tính Git đã kiểm tra: `nhathoang206 <loonlinh@gmail.com>`. Hoàng có thể tự đổi tên hiển thị cho các commit tương lai. Không sửa tác giả hoặc chia lại các commit cũ để tạo đóng góp giả cho ba người.

## 3. Chuyển sang nhánh của mình

```powershell
git status --short --branch
git fetch nhom
git branch -avv
```

Nếu có thay đổi chưa commit, lưu bằng commit đúng nội dung hoặc sao lưu riêng trước khi đổi nhánh. Không dùng `reset --hard`, `clean`, hoặc ép chuyển nhánh để bỏ thay đổi.

Khi nhánh chưa tồn tại trên máy, mỗi người chỉ chạy **một** lệnh đúng tên mình:

```powershell
# Thắng
git switch --track -c Dang-Thang nhom/Dang-Thang
# Hoàng
git switch --track -c Nhat-Hoang nhom/Nhat-Hoang
# Tài
git switch --track -c Huu-Tai nhom/Huu-Tai
```

Nếu nhánh đã có trên máy, dùng `git switch TEN_NHANH_CUA_BAN`, rồi `git pull --ff-only nhom TEN_NHANH_CUA_BAN` sau khi thay giá trị mẫu. Không xóa hoặc tạo lại nhánh đã có công việc. Nếu pull báo phân kỳ, xem `git log --graph --oneline --all` và phối hợp xử lý bằng merge.

## 4. Commit đúng tệp và push

Trước mỗi commit, đọc diff và kiểm tra đang đứng đúng nhánh. Ví dụ dưới đây dành cho Hoàng khi thực sự sửa hai tệp đó:

```powershell
git branch --show-current
git status --short
git diff -- QLCafeXML/Services/InvoiceService.cs QLCafeXML/Views/Invoices/Detail.cshtml
git add -- QLCafeXML/Services/InvoiceService.cs QLCafeXML/Views/Invoices/Detail.cshtml
git diff --cached --stat
git diff --cached
git diff --cached --check
git commit -m "Fix invoice payment validation and detail view"
git push nhom Nhat-Hoang
```

Thắng và Tài thay đường dẫn, mô tả commit và tên nhánh cho đúng thay đổi thực tế. Chỉ stage tệp hoặc hunk đã hoàn thiện, đọc cả những tệp có sẵn trong staging; tránh `git add .`. Dùng `git add -p -- DUONG_DAN_TEP` nếu một tệp có nhiều phần thay đổi độc lập. Nếu stage nhầm tệp, dùng `git restore --staged -- DUONG_DAN_TEP`; lệnh này giữ nội dung làm việc.

Tệp thường liên quan để tham khảo, không phải giới hạn cứng:

- Thắng: `Models/CafeSchema.cs`, `Services/SqlCafeService.cs`, `Services/AccountSecurityService.cs`, `Services/DatabaseMigration.cs`, `Sql/`, controller/view danh mục và tài khoản, SQL mẫu.
- Hoàng: `Services/InvoiceService.cs`, `Controllers/InvoicesController.cs`, `Views/Invoices/`, `Views/Shared/`, `wwwroot/`.
- Tài: `Services/Xml*.cs`, `Controllers/XmlController.cs`, `Views/Xml/`, `Schemas/`, `XSLT/`, `XMLData/QLCAFE.xml` khi thay đổi dữ liệu mẫu có chủ đích.

Các đường dẫn trên nằm trong `QLCafeXML/`. Với tệp chung như schema, dữ liệu mẫu hoặc giao diện dùng chung, thống nhất trước và nhờ người phụ trách liên quan xem PR.

## 5. Cập nhật master và tạo Pull Request

Trên nhánh cá nhân, khi working tree sạch:

```powershell
git fetch nhom
git merge nhom/master
```

Nếu xung đột: mở từng tệp, thống nhất nội dung, bỏ các dấu xung đột, kiểm tra rồi `git add -- CAC_TEP_DA_GIAI_QUYET` và `git commit`. Nếu chưa thể xử lý, `git merge --abort` để quay lại trước lần merge; không dùng thao tác xóa dữ liệu. Sau đó chạy kiểm tra phù hợp và push nhánh cá nhân.

```powershell
dotnet run --project tools/Verification
dotnet run --project tools/HttpVerification
# Khi sửa SQL/tài khoản/hóa đơn, cần SQL Server và cấu hình local hợp lệ:
dotnet run --project tools/UpgradeVerification
```

Trên GitHub, mở liên kết đúng nhánh:

- [PR của Thắng](https://github.com/nhathoang206/QLCapheXML/compare/master...Dang-Thang?expand=1)
- [PR của Hoàng](https://github.com/nhathoang206/QLCapheXML/compare/master...Nhat-Hoang?expand=1)
- [PR của Tài](https://github.com/nhathoang206/QLCapheXML/compare/master...Huu-Tai?expand=1)

Kiểm tra **base: master**, **compare: nhánh của mình**. Đặt tiêu đề đúng thay đổi, mô tả hành vi và kết quả kiểm tra, đọc Files changed rồi chọn Create pull request. Nhờ thành viên liên quan review; chỉ merge khi đã xử lý góp ý và kiểm tra đạt. Các nhánh mới tạo chưa có khác biệt với master nên chưa thể tạo PR có nội dung ngay; mỗi người cần có commit thực tế trước.

Sau khi PR được merge, cập nhật master cục bộ khi working tree sạch:

```powershell
git switch master
git fetch nhom
git merge --ff-only nhom/master
git switch TEN_NHANH_CUA_BAN
git merge nhom/master
git push nhom TEN_NHANH_CUA_BAN
```

Thay `TEN_NHANH_CUA_BAN` trước khi chạy. Không push trực tiếp vào `master` trong công việc hằng ngày. Lần đưa bản mã bàn giao ban đầu lên master do Hoàng cho phép riêng.

## 6. Cấu hình riêng và quyền truy cập

`appsettings.Local.json`, `bin/`, `obj/`, `artifacts/`, bản sao lưu runtime và khóa Data Protection được loại trừ bởi `.gitignore`. Mỗi người tự cấu hình SQL ở `QLCafeXML/appsettings.Local.json` và tham khảo `docs/NangCapV2.md` để chạy ứng dụng; không sao chép cấu hình riêng của người khác lên kho. Không dùng `git add -f` để vượt quy tắc bỏ qua. Có thể kiểm tra:

```powershell
git check-ignore QLCafeXML/appsettings.Local.json
git diff --cached --name-only
```

Theo xác nhận của Hoàng lúc bàn giao, mật khẩu **demo** có sẵn trong SQL mẫu, kiểm thử và lịch sử được giữ lại. Không dùng mật khẩu demo cho môi trường thực tế. Mật khẩu kết nối riêng, token GitHub và khóa riêng không thuộc nội dung bàn giao.

Hoàng cần vào [Settings → Collaborators](https://github.com/nhathoang206/QLCapheXML/settings/access) để mời đúng tài khoản GitHub của Thắng và Tài với quyền Write; hai bạn tự nhận lời mời. Tên, MSSV chưa đủ để xác định tài khoản GitHub. Có thể thiết lập quy tắc bảo vệ `master` yêu cầu PR và review nếu gói GitHub của kho hỗ trợ.

Nếu Git báo thiếu quyền hoặc không đăng nhập: kiểm tra đúng URL `nhom`, nhận lời mời vào kho và đăng nhập đúng tài khoản qua hộp thoại Git Credential Manager/trình duyệt. GitHub HTTPS không dùng mật khẩu tài khoản để push. Nếu tự dùng token hoặc SSH thì nhập/cấu hình trực tiếp trên máy; không gửi mật khẩu hay token vào chat, tài liệu hoặc URL remote.
