# Ôn bảo vệ đồ án quản lý quán cà phê

Tài liệu giúp ba thành viên tự chạy, giải thích và chứng minh chức năng của QLCafeXML. Mỗi câu trả lời cần đi kèm một vị trí mã nguồn hoặc thao tác thực tế; ưu tiên hiểu luồng dữ liệu thay vì học thuộc lời trình bày.

Giảng viên Ngô Lê Quân. Lớp 126CNX03. Nguyễn Đăng Thắng 2415053122339; Trần Nhật Hoàng 2415053122115; Nguyễn Hữu Tài 2415141122118.

## 1. Chia phần trình bày theo video 179 giây

| Thành viên | Mốc video | Nội dung cần nắm |
|---|---|---|
| Nguyễn Đăng Thắng | 00:00–00:47,5 | Bài toán, tổng quan, CRUD SQL, tài khoản, đổi mật khẩu và phân quyền. |
| Trần Nhật Hoàng | 00:47,5–01:28 | Bàn, gọi món, sửa/bỏ món, chuyển bàn, thanh toán, in, hủy và tra cứu hóa đơn. |
| Nguyễn Hữu Tài | 01:28–02:54,5 | SQL ↔ XML, DOM/XDocument, LINQ, XPath, XSD, XSLT, tải tệp, sao lưu và phục hồi. |
| Cả nhóm | 02:54,5–02:59 | Đăng xuất, kết luận; chuẩn bị trả lời câu hỏi liên quan nhau. |

Đây là phân công thuyết trình và ôn tập. Khi được hỏi, từng người vẫn cần mô tả được luồng tổng thể từ biểu mẫu đến service, SQL hoặc XML và kết quả trả về.

## 2. Lời dẫn ngắn cho ba thành viên

### Nguyễn Đăng Thắng

“Nhóm xây dựng website quản lý quán cà phê có dữ liệu vận hành trên SQL Server và trung tâm XML để trao đổi, kiểm tra, truy vấn và tạo báo cáo. Quản trị viên quản lý danh mục và tài khoản; nhân viên phục vụ bàn và hóa đơn. Video bắt đầu bằng CRUD và phân quyền để thể hiện các thao tác được kiểm tra ở server.”

Mở sẵn: Models/CafeSchema.cs; Services/SqlCafeService.cs; Services/AccountSecurityService.cs; tools/UpgradeVerification/Program.cs. Nắm khóa chính, khóa ngoại, tham số SQL, PasswordHasher và quy tắc giữ một Admin hoạt động.

### Trần Nhật Hoàng

“Khi mở bàn, hệ thống tạo một hóa đơn đang phục vụ. Gọi món sẽ chốt đơn giá, tính thành tiền và tính lại tổng tại máy chủ. Hóa đơn ví dụ gồm hai cà phê đen và một cà phê sữa, tổng 65.000 đồng; nhận 100.000 đồng thì trả 35.000 đồng. Thanh toán ghi ngày thu thực tế, khóa sửa và giải phóng bàn.”

Mở sẵn: Services/InvoiceService.cs; Controllers/InvoicesController.cs; Views/Invoices/Detail.cshtml; XSLT/HoaDon.xslt. Phân biệt ngày lập với ngày thu tiền, cách ghi nhận chuyển khoản và dữ liệu dùng cho bản in.

### Nguyễn Hữu Tài

“Sau khi xuất sáu bảng sang XML, người quản trị có thể thay đổi tài liệu bằng DOM hoặc XDocument. XSD kiểm tra cấu trúc và khóa, còn service kiểm tra tổng tiền và trạng thái. XPath và LINQ truy vấn XML; XSLT tạo HTML. Nhập lại SQL phải qua xem trước, kiểm tra phiên bản và transaction để phát hiện xung đột và rollback khi có lỗi.”

Mở sẵn: Services/XmlCafeService.cs; XmlSchemaValidator.cs; XmlXPathService.cs; XmlLinqService.cs; XmlXsltService.cs; Schemas/QLCAFE.xsd. Chỉ ra tệp XML thật và nơi tạo bản sao trước khi lưu.

## 3. Hai mươi lăm câu hỏi cần tự giải thích

### 01. XML dùng để làm gì trong dự án?

XML biểu diễn và trao đổi sáu bảng nghiệp vụ; có thể sửa, kiểm tra, truy vấn và chuyển đổi độc lập với giao diện SQL. Tệp thật là XMLData/QLCAFE.xml. Chứng minh bằng cách thêm một mã qua XML rồi tải lại hoặc đọc tệp; trước đồng bộ mã đó chưa có trong SQL.

*Mở mã: XmlCafeService; XmlController.*

### 02. SQL và XML có tự cập nhật lẫn nhau không?

Không. CRUD SQL ghi database; CRUD XML ghi tệp. Xuất SQL thay tài liệu XML sau khi kiểm tra phiên bản và sao lưu. Nhập XML cập nhật SQL sau xem trước và xác nhận. Cách tách này giúp quan sát rõ tác động của việc trao đổi dữ liệu.

*Mở mã: CatalogController.Source; XmlController.Export/Import.*

### 03. Tại sao dùng DataSet và gốc NewDataSet?

DataSet chứa sáu DataTable theo CafeSchema. SqlDataAdapter nạp dữ liệu và WriteXml xuất bản ghi dưới phần tử NewDataSet; ReadXml đọc lại theo cấu trúc đã biết. Tài liệu giữ mã liên kết thay vì nhúng mọi quan hệ thành cây lồng nhau.

*Mở mã: CafeSchema.EmptyDataSet; SqlCafeService.Snapshot; XmlCafeService.Export/ToDataSet.*

### 04. XmlDocument khác XDocument ở điểm nào?

XmlDocument thao tác cây DOM bằng XmlElement, CreateElement, AppendChild, ReplaceChild và RemoveChild. XDocument dùng XElement, Add, ReplaceWith, Remove và LINQ. Hai cách cùng ghi một tệp, dùng chung kiểm tra XSD, phiên bản và sao lưu.

*Mở mã: XmlCafeService.Save/Delete.*

### 05. Làm sao chứng minh CRUD XML ghi dữ liệu thật?

Thêm một mã chưa có, tải lại trang bằng một engine khác rồi xem nội dung tệp hoặc tải XML. Bản ghi vẫn tồn tại sau yêu cầu mới. Thao tác xóa chỉ thành công nếu tài liệu kết quả còn hợp lệ; không chỉ xóa phần tử HTML trên màn hình.

*Mở mã: XmlCafeService.WriteUnlocked; XMLData/QLCAFE.xml.*

### 06. XSD kiểm tra những gì?

XSD kiểm tra tên phần tử, thứ tự trường, kiểu, độ dài, tập trạng thái, tiền nguyên không âm và số lượng dương. xs:key kiểm tra khóa; xs:keyref kiểm tra tham chiếu. Giá -1, mã trùng hoặc tham chiếu không tồn tại là các ví dụ để thử.

*Mở mã: Schemas/QLCAFE.xsd; XmlSchemaValidator.Validate.*

### 07. XSD có đảm bảo tổng hóa đơn đúng không?

Không tự đảm bảo phép tính tổng trong lược đồ đang dùng. Sau khi XSD hợp lệ, CafeIntegrity.Ensure kiểm tra thành tiền bằng số lượng nhân đơn giá, tổng hóa đơn bằng tổng chi tiết, bàn với hóa đơn đang mở và quy tắc thu tiền.

*Mở mã: XmlSchemaValidator gọi CafeIntegrity.Ensure.*

### 08. XPath trả về loại kết quả nào?

Có thể trả tập nút hoặc giá trị như count và sum. Ví dụ count(/NewDataSet/Mon) đếm món trong tệp, không tự đọc SQL. XmlXPathService dùng Evaluate và duyệt XPathNodeIterator khi là tập nút; giới hạn tối đa 200 nút hiển thị.

*Mở mã: XmlXPathService.Execute; XmlController.XPath.*

### 09. Báo cáo LINQ nối những bảng nào?

HoaDon nối ChiTietHoaDon theo MaHD, nối Mon theo MaMon, nối Ban theo MaBan và NhanVien theo MaNV. Bộ lọc chọn mã, trạng thái và khoảng ngày; nhóm món và Sum tạo số liệu. Cần phân biệt số dòng chi tiết, số món khác nhau và tổng số phần SoLuong.

*Mở mã: XmlCafeService.Report; XmlLinqService.CountByCategory.*

### 10. XSLT khác Razor như thế nào?

Razor là view MVC nhận mô hình ứng dụng để tạo trang web. XSLT biến đổi một tài liệu XML theo stylesheet. Dự án có mẫu thực đơn, nhân viên và hóa đơn; tham số Data được truyền qua XsltArgumentList để lọc. Kết quả có thể tải thành HTML độc lập.

*Mở mã: XmlXsltService.Transform; XSLT/ThucDon.xslt, NhanVien.xslt, HoaDon.xslt.*

### 11. Vì sao in hóa đơn mới không phải xuất XML trước?

InvoicesController.Receipt lấy snapshot SQL hiện tại, chuyển thành XML trong bộ nhớ rồi dùng HoaDon.xslt. Bản in vì vậy phản ánh hóa đơn mới nhất, khác báo cáo XML đọc tệp đã lưu. Kích thước 80 mm là kiểu trình bày khi in; chưa thử máy in vật lý.

*Mở mã: InvoicesController.Receipt.*

### 12. Vì sao chi tiết hóa đơn có khóa ghép?

Một hóa đơn có nhiều món và một món xuất hiện ở nhiều hóa đơn. Cặp MaHD, MaMon xác định duy nhất dòng món trong một hóa đơn. Gọi thêm cùng món có thể cộng số lượng trên dòng đó thay vì tạo dòng trùng khóa.

*Mở mã: CafeSchema.EmptyDataSet; Quanlyquancafe.sql; QLCAFE.xsd.*

### 13. Tổng tiền và đơn giá lấy ở đâu?

Máy chủ lấy giá món khi gọi và lưu vào chi tiết. Tổng được tính lại từ số lượng nhân đơn giá, không nhận tổng do client quyết định. Đổi giá thực đơn không đổi đơn giá đã chốt của dòng cũ.

*Mở mã: InvoiceService.SetLine và phần tính lại tổng.*

### 14. Transaction giúp gì và khác backup thế nào?

Transaction làm nhóm thay đổi thành một thao tác nguyên tử: thành công thì commit, lỗi thì rollback. Backup lưu trạng thái trước để phục hồi về sau. Một thao tác import vừa dùng transaction để tránh cập nhật dở dang, vừa tạo snapshot trước thay đổi để phục hồi khi cần.

*Mở mã: InvoiceService; SqlCafeService.Import (SqlCafeUpgradeService.cs).*

### 15. Làm sao tránh một bàn có hai hóa đơn mở?

Service kiểm tra bàn và trạng thái trong giao dịch. SQL có unique filtered index UX_HoaDon_BanDangMo cho các hóa đơn Chưa thanh toán. CafeIntegrity còn kiểm tra quan hệ hai chiều giữa bàn Có khách và hóa đơn đang mở khi xử lý XML.

*Mở mã: InvoiceService.Create; Sql/UpgradeV2.sql; CafeIntegrity.*

### 16. Doanh thu theo ngày lập hay ngày thu tiền?

Doanh thu dùng hóa đơn Đã thanh toán và ngày thu tiền. Ngày lập dùng để theo dõi thời điểm mở hóa đơn. Dữ liệu lịch sử chưa có ngày thu được dùng ngày lập làm ước tính và có cờ NgayThanhToanUocTinh; không được nói đó là thời điểm thu thật đã biết.

*Mở mã: CafeClock; HoaDon.NgayThanhToan; DatabaseMigration; báo cáo.*

### 17. Mật khẩu được lưu và thu hồi phiên ra sao?

PasswordHasher tạo và xác minh MatKhauHash; cột mật khẩu cũ được đánh dấu !HASHED! sau chuyển đổi. Cookie chứa thông tin phiên; CafeCookieEvents đối chiếu SecurityStamp và quyền/trạng thái. Đổi mật khẩu, quyền hoặc khóa tài khoản làm phiên cũ không còn hợp lệ.

*Mở mã: AccountSecurityService; CafeCookieEvents.*

### 18. Bảo vệ Admin cuối và lỗi fixture đã sửa là gì?

Ứng dụng phải từ chối khóa hoặc hạ quyền Admin hoạt động cuối cùng, nhưng cho phép nếu còn Admin khác. Fixture cũ giả định SQL mẫu chỉ có một Admin, trong khi có hai. Bản sửa tự tạo tình huống đơn và nhiều Admin, phục hồi vai trò, khóa, MaNV và stamp trong finally, kể cả khi ca kiểm tra ném lỗi.

*Mở mã: WithAdminFixture, RejectLastAdmin trong tools/UpgradeVerification/Program.cs; kết quả 52/52.*

### 19. CSRF, SQL injection và HTML nguy hiểm được xử lý thế nào?

POST có token chống CSRF. Giá trị truy vấn SQL truyền qua tham số; tên bảng/cột lấy từ CafeSchema cho phép. Razor mã hóa văn bản; cây XML dùng textContent. Đây là các biện pháp cụ thể trong dự án, không phải tuyên bố đã kiểm toán toàn bộ bảo mật.

*Mở mã: Program.cs; controllers; SqlCafeService; wwwroot/js/site.js.*

### 20. SHA256 và gate giải quyết đồng thời đến đâu?

SHA256 của nội dung XML là phiên bản để phát hiện người dùng lưu trên dữ liệu đã cũ; gate phối hợp đọc ghi trong một tiến trình. Tệp tạm rồi thay tệp chính hạn chế ghi dở dang. Chưa có khóa phân tán cho nhiều instance cùng ghi tệp, nên không khẳng định hỗ trợ tình huống đó.

*Mở mã: XmlCafeService.CheckVersion, WriteUnlocked và gate.*

### 21. Gộp khác Đồng bộ toàn bộ thế nào?

Gộp thêm/cập nhật theo khóa và giữ bản ghi SQL khác. Đồng bộ toàn bộ còn phản ánh bản ghi bị xóa khỏi XML trong sáu bảng nghiệp vụ. Cả hai phải kiểm tra toàn vẹn, xem trước, xác nhận và dùng transaction; tài khoản không nằm trong sáu bảng bị thay thế.

*Mở mã: XmlController.PreviewImport/Import; SqlCafeUpgradeService.cs.*

### 22. Tại sao cần kiểm tra lại phiên bản sau xem trước?

Dữ liệu có thể bị người khác đổi trong lúc người dùng đọc danh sách thay đổi. Xem trước giữ cả phiên bản XML và SQL. Khi áp dụng, server kiểm tra lại để tránh ghi đè dựa trên trạng thái đã cũ; nếu không khớp phải xem trước lại.

*Mở mã: SyncPreview; XmlCafeService.WithSnapshot; SqlCafeService.Import (SqlCafeUpgradeService.cs).*

### 23. Phục hồi XML và phục hồi SQL có giống nhau không?

Phục hồi XML chọn bản sao tệp trong Trung tâm XML và tạo bản sao trạng thái hiện tại trước khi thay. Phục hồi SQL tải XmlContent của DataBackups, tải lên rồi xem trước/nhập lại. Đây là snapshot sáu bảng nghiệp vụ, không phải bản backup đầy đủ cả SQL Server hay tài khoản.

*Mở mã: XmlCafeService.Restore; AdminController.DownloadBackup; XmlController.Upload/Import.*

### 24. Tại sao cấm DTD và resolver bên ngoài?

Tài liệu tải lên không được phép yêu cầu đọc tài nguyên ngoài qua entity. SafeReader cấm DTD, đặt XmlResolver=null và giới hạn số ký tự. Tệp tải lên giới hạn 5 MB; XSLT tắt document() và script. Các giới hạn này nằm ở server, không chỉ là chú thích giao diện.

*Mở mã: XmlCafeService.SafeReader; XmlXsltService; XmlController.Upload.*

### 25. Đề tài còn hạn chế gì và sẽ nâng cấp thế nào?

Chưa tích hợp giao dịch ngân hàng, nhiều chi nhánh, quản lý nguyên liệu hoặc xử lý ghi XML nhiều instance. Cần kiểm thử tải, đồng thời và máy in thật. Hướng phát triển phải đi kèm thay đổi dữ liệu, khóa hoặc quy trình đối soát phù hợp, không chỉ thêm nút vào giao diện.

*Mở mã: Chương kết luận và phần giới hạn kiểm chứng trong báo cáo.*

## 4. Tự kiểm tra trước buổi bảo vệ

| Việc cần làm | Điều kiện hoàn thành |
|---|---|
| Mở đúng dự án | Solution ở thư mục 2026-12-08/new-chat/QLCafeXML, không dùng nhầm bản source/repos cũ. |
| Kiểm tra môi trường | SQL đang chạy, cấu hình kết nối local hợp lệ, mở được trang đăng nhập. Không đưa mật khẩu SQL vào báo cáo. |
| Mở tài liệu và video | Dùng báo cáo có bìa theo mẫu mới nhất; video 179 giây có 38 cảnh, có thể phát trên máy sẽ trình bày. |
| Thử lại ba minh chứng | Hóa đơn 65.000; XSD từ chối giá âm; xem trước một thay đổi XML rồi tìm thấy trong SQL sau nhập. |
| Chạy kiểm thử | XML 66/66; MVC fixture 44/44; SQL 52/52. Bộ SQL tạo và dọn database riêng; giữ nguyên QLCAFE gốc. |
| Tập hỏi chéo | Mỗi người tự trả lời ít nhất 5 câu của phần khác và mở đúng service để chứng minh. |

Các lệnh sau chạy từ thư mục chứa solution. Bộ SQL cần kết nối SQL thật. Chỉ chạy thao tác minh họa ghi dữ liệu trên bộ dữ liệu demo mà nhóm đã chuẩn bị và có thể phục hồi.

```powershell
dotnet run --project tools/Verification
dotnet run --project tools/HttpVerification
dotnet run --project tools/UpgradeVerification
dotnet run --project tools/UpgradeVerification -c Release
```

## 5. Cách xử lý câu hỏi chưa biết

Nêu phần mình đã kiểm chứng, chỉ ra vị trí mã liên quan và mở lại để xác nhận. Nếu chức năng chưa có, nói rõ phạm vi hiện tại rồi giải thích hướng bổ sung. Ví dụ: chuyển khoản là ghi nhận thủ công, bản in chưa thử máy in vật lý, và gate XML mới có hiệu lực trong một tiến trình. Không biến kết quả kiểm thử fixture thành khẳng định toàn hệ thống đã chịu tải hoặc đã tích hợp ngân hàng.

## 6. Thay đổi kỹ thuật đã hoàn thiện

UpgradeVerification đã sửa trực tiếp trong dự án: ca Admin cuối không phụ thuộc số Admin có trong dữ liệu mẫu; có cả ca cho phép thao tác khi vẫn còn Admin khác; có kiểm tra phục hồi fixture ngay cả khi phát sinh lỗi. Máy chủ HTTP kiểm thử lấy đúng thư mục cấu hình build hiện tại để chạy được cả Debug và Release.

Kết quả mới: 66 ca XML, 44 ca MVC và 52 ca SQL đều đạt. Có 162 ca phân biệt; chạy lại 52 ca SQL ở Release không được cộng thêm như một nhóm chức năng mới. Mỗi lần chạy SQL đều xác nhận snapshot nghiệp vụ QLCAFE gốc giữ nguyên.
