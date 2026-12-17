# Kiểm chứng và sửa fixture Admin ngày 17/12/2026

Dự án sử dụng: C:\Users\nhath\Documents\Codex\2026-12-08\new-chat\QLCafeXML.

| Bộ kiểm tra | Kết quả | Điều kiện |
|---|---:|---|
| Verification | 66 đạt, 0 lỗi | XML và quy tắc nghiệp vụ |
| HttpVerification | 44 đạt, 0 lỗi | MVC trong bộ nhớ, SQL được thay bằng fixture chỉ đọc |
| UpgradeVerification Debug | 52 đạt, 0 lỗi | Database tạm trên SQL Server thật |
| UpgradeVerification Release | 52 đạt, 0 lỗi | Chạy lại cùng 52 ca ở Release |

Có **162 ca phân biệt**, không cộng trùng lần chạy Release. Các nhật ký được kèm trong Minh_chung_kiem_thu. Mỗi lần chạy SQL xác nhận snapshot sáu bảng nghiệp vụ QLCAFE gốc giữ nguyên và dọn database thử.

## Sửa lỗi kiểm thử

Mã sửa nằm trong tools/UpgradeVerification/Program.cs. Dữ liệu mẫu có hai Admin; ca cũ giả định admin là người quản trị cuối cùng nên hai thao tác được phép, dẫn đến sáu ca HTTP phía sau bị ảnh hưởng. Fixture mới tự thiết lập một hoặc nhiều Admin trên database thử, kiểm tra đúng thông báo từ chối Admin cuối và phục hồi Quyen, Khoa, MaNV, SecurityStamp trong finally. Bổ sung kiểm tra cho phép khóa/hạ quyền khi có Admin khác, phục hồi trước HTTP, và phục hồi cả khi callback phát sinh lỗi. Máy chủ thử lấy đúng thư mục build Debug/Release.

Chỉ mã kiểm thử và tài liệu được cập nhật; không sửa quy tắc nghiệp vụ để ép kiểm thử đạt. Bản vá Sua_fixture_Admin.patch được kèm để đối chiếu với mã trước sửa; mã trong dự án đã được áp dụng, không cần áp dụng lại.

## Tài liệu và video

Báo cáo dựa vào BTL_XML_Nhóm21.docx trong RAR; bìa theo Mau bao cao.docx, giữ trường, giảng viên và lớp đã xác nhận. Thành viên Nguyễn Hữu Tài dùng MSSV 2415141122118. Tài liệu ôn bảo vệ có 25 câu hỏi, vị trí mã và phần trình bày cho ba người.

Video 179 giây gồm 38 cảnh thao tác thật: CRUD bốn danh mục; tài khoản, mật khẩu và quyền; bàn, gọi/sửa/bỏ món, chuyển bàn, tiền mặt, chuyển khoản, hủy/xóa/in hóa đơn; DOM, XDocument, LINQ, XPath, XSD; tải/lưu/nhập/phục hồi XML; ba XSLT; gộp và đồng bộ toàn bộ; sao lưu SQL, nhật ký, hướng dẫn và đăng xuất. Có chú thích tiếng Việt, không âm thanh. Video đã được kiểm tra giải mã toàn bộ. Database demo được dọn; snapshot nghiệp vụ QLCAFE gốc giữ nguyên sau quay.

Chưa thử máy in vật lý, giao dịch ngân hàng, tải nhiều người hoặc nhiều instance cùng ghi XML. Chuyển khoản được ghi nhận thủ công. Sao lưu XML/SQL là snapshot nghiệp vụ, không phải bản backup đầy đủ SQL Server. Ảnh báo cáo và video có thể thuộc các thời điểm minh họa khác nhau.
