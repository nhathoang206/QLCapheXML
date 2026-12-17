# Bàn giao phần Trần Nhật Hoàng — 2415053122115

Phạm vi theo `PHAN_CONG_NHIEM_VU_3_NGUOI_QLCAFEXML.md` do người dùng cung cấp: bàn phục vụ, hóa đơn, thanh toán, giao diện, kiểm thử luồng, hướng dẫn chạy, ảnh và phần video nghiệp vụ. Tài liệu này ghi công việc rà soát hiện tại trên mã đã có; không gán lại lịch sử tạo mã cho các thành viên.

Nhánh làm việc được Hoàng xác nhận là **`Nhat-Hoang`**. Kho chung dùng remote **`nhom`** và nhánh tích hợp **`main`**. `master` của kho chung đã được xóa; không tạo lại theo hướng dẫn cũ. Thắng phụ trách review/hợp nhất vào `main`.

## 1. Đối chiếu bốn giai đoạn

| Giai đoạn trong phân công | Kết quả rà soát/làm mới | Bằng chứng |
|---|---|---|
| 1 — Khung giao diện, ảnh, tài nguyên | Mã hiện có gồm layout, dashboard, menu, ảnh WebP, biểu tượng và trang lỗi. Kiểm tra HTTP các tài nguyên giao diện và cú pháp JS đạt. | `Views/Shared`, `Views/Home`, `Models/CafeImages.cs`, `wwwroot`; bộ smoke mới. |
| 2 — Bàn, hóa đơn, thanh toán, bản in | Xác nhận bằng MVC thật các thao tác gọi/sửa/bỏ món, chuyển bàn/nhân viên, thiếu tiền, thanh toán tiền mặt/chuyển khoản, khóa sửa sau thanh toán, hủy/xóa và in từ SQL hiện tại. | `tools/ServingFlowVerification`; hóa đơn 65.000đ, nhận 100.000đ, tiền thừa 35.000đ. |
| 3 — Kiểm thử, ảnh, hướng dẫn | Đã sửa hai script kiểm thử lỗi thời; thêm công cụ tự chạy trên database tạm và hướng dẫn máy mới. Ảnh trực quan mới chưa chụp do công cụ chặn trình duyệt hiện tại. | [Hướng dẫn chạy](HuongDanChay.md); [danh sách ảnh cần chụp](AnhGiaoDien/README.md). |
| 4 — Rà soát trước bàn giao, video | Debug và Release build đạt; script điều hướng/smoke đã chạy lại. Đã soạn kịch bản thao tác và lời thuyết trình. Chưa xác minh tệp video vì chưa có tệp video xác định trong phạm vi được cung cấp. | [Kịch bản nghiệp vụ](KichBanNghiepVu.md); kết quả kiểm thử bên dưới. |

Tệp đầu mối của Thắng/Tài được gọi qua giao diện hiện có. Lượt này không sửa controller/service tài khoản, migration, schema, service XML hay logic đồng bộ của hai bạn.

## 2. Kết quả kiểm thử ngày 17/12/2026

| Bộ kiểm tra | Kết quả | Phạm vi |
|---|---:|---|
| Build ứng dụng Debug | 0 lỗi, 0 cảnh báo | `dotnet build QLCafeXML --no-restore` |
| Build ứng dụng Release | 0 lỗi, 0 cảnh báo | `dotnet build QLCafeXML -c Release --no-restore` |
| Cú pháp JavaScript | Đạt | `node --check QLCafeXML/wwwroot/js/site.js` |
| ServingFlowVerification | 40 đạt, 0 lỗi | MVC + SQL thật trên database riêng, dọn database thử và đối chiếu dữ liệu gốc. |
| Check-DrinkNavigation | 94 đạt, 0 lỗi | 15 món qua hai trang ở ba nguồn; nhóm, chi tiết, thứ tự giá và 404. |
| Smoke-Http | 35 đạt, 0 lỗi | Render trang thật, biểu mẫu theo trạng thái hóa đơn, bản in, tài nguyên và CSRF. |

Ba nhóm trong lượt kiểm tra riêng có 169 assertion đạt. Chúng có phạm vi giao nhau với các bộ 162 ca cũ; không cộng thành tổng chức năng độc lập mới. Bộ smoke HTTP không kiểm chứng hành vi JS hay bố cục trên màn hình. Bộ MVC fixture cũng được chạy lại: 44 đạt, 0 lỗi.

Lượt chạy mới nhất đã xác minh: `artifacts/hoang-serving/489a23dfb3e341b9b5c088a4b70ce501/`. Hai log script và `result.txt` nằm trong thư mục này; `receipt-65000.html` là HTML do XSLT thật tạo ra. Các tệp runtime và log nằm ngoài Git theo `.gitignore`. Cuối lượt chạy ghi `SERVING FLOW RESULT: 40 passed, 0 failed` và xác nhận database nghiệp vụ gốc giữ nguyên. XML chính cũng được so sánh byte trước/sau, không đổi.

## 3. Sửa lỗi kiểm thử thực tế

- Rà soát Git theo yêu cầu chỉ dùng nhánh `Nhat-Hoang`: đủ 35 tệp được nêu cụ thể trong phân công, 31 tài nguyên menu và 60 tài nguyên thư viện. [Biên bản đối chiếu và kết quả mới](RaSoatGit_20261217.md) phân biệt phần mã đã có với ảnh/video còn thiếu.
- Tái hiện HTTP 500 tại `/Invoices?to=9999-12-31`, sửa bộ lọc so sánh ngày trực tiếp để tránh vượt giới hạn `DateTime`. Bổ sung 19 kiểm tra: ngày cuối hỗ trợ, khoảng cùng ngày/ngày bắt đầu, ngày sai/đảo ngược; hóa đơn rỗng, bàn bận, số lượng/món sai, xóa hóa đơn mở; chuyển bàn sai nhân viên phải rollback cả hai bàn; tiền âm/lẻ/sai định dạng/quá lớn, phương thức sai, thanh toán lặp và sửa hóa đơn đã hủy. Các POST bị từ chối phải hiện lỗi và giữ nguyên snapshot sáu bảng nghiệp vụ thử.
- Bổ sung kiểm tra tiền khách tại `InvoicesController.Finish`: thanh toán tiền mặt bỏ trống số tiền bị từ chối trước khi gọi service, giữ nguyên hóa đơn và bàn. Ô tiền khách có `required`; JS tắt yêu cầu này khi chọn Chuyển khoản. Bổ sung ba kiểm tra HTTP: mở bàn bận về đúng hóa đơn, bỏ trống tiền mặt bị chặn và Admin không xóa được hóa đơn đã thanh toán. API service cũ của các công cụ khác được giữ tương thích.

- Script điều hướng cũ đòi 15 món trên trang đầu và chỉ kiểm tra thứ tự trong trang đó. Bản mới duyệt liên tiếp `Trang sau`, gộp danh sách, loại trùng liên kết chi tiết và kiểm tra thứ tự giá trên toàn bộ kết quả.
- Smoke cũ giả định một host fixture không có trong dự án, gọi `/VerificationPages/*` và chưa đăng nhập vào session dùng để đọc trang. Bản mới đăng nhập một ứng dụng MVC thật, kiểm tra trang phục vụ/hóa đơn/catalog và tài nguyên giao diện; bỏ thao tác ghi dữ liệu XML khỏi smoke của Hoàng.
- Công cụ mới tạo dữ liệu thử từ SQL mẫu sau phần DROP DATABASE, áp dụng migration V2 trên database riêng, khởi chạy ứng dụng với XML/keys trong artifacts rồi chạy hai script. Các thay đổi hóa đơn chỉ diễn ra trong database có tiền tố được kiểm tra trước dọn.

Commit triển khai đầu tiên: `9045b1b` — `test(hoang): verify serving flow and paginated drink navigation`. Commit dùng danh tính Git hiện tại `nhathoang206 <loonlinh@gmail.com>`; đã đưa sang `Nhat-Hoang` bằng fast-forward.

## 4. Commit và Pull Request của Hoàng

Làm trực tiếp trên `Nhat-Hoang` theo yêu cầu mới, không cần tạo nhánh giai đoạn khác:

```powershell
git switch Nhat-Hoang
git fetch nhom
git merge --ff-only nhom/Nhat-Hoang
git status --short
```

Trước commit, xem diff và chọn đúng tệp mình đã sửa, ví dụ:

```powershell
git diff -- tools/Check-DrinkNavigation.ps1 tools/Smoke-Http.ps1
git add -- tools/Check-DrinkNavigation.ps1 tools/Smoke-Http.ps1
git diff --cached
git diff --cached --check
git commit -m "test(hoang): update serving UI checks"
git push nhom Nhat-Hoang
```

Mỗi phần hoàn thiện được commit và push ngay. Không tạo commit rỗng cho đủ giai đoạn hoặc đổi tác giả thành người khác. Không stage `appsettings.Local.json`, `bin`, `obj`, khóa hoặc dữ liệu tạm.

Mở [Pull Request Nhat-Hoang → main](https://github.com/nhathoang206/QLCapheXML/compare/main...Nhat-Hoang?expand=1), kiểm tra base `main`, compare `Nhat-Hoang`; ghi rõ hành vi thay đổi và kết quả chạy. Thắng review rồi merge. Hiện `main` mới chứa README ban đầu, nên PR đầu tiên từ nhánh thành viên còn hiển thị toàn bộ bản mã nền đã có từ các commit cũ; không xem số dòng đó là toàn bộ đóng góp mới của Hoàng. Các thay đổi mới thuộc lượt này bắt đầu sau `472e71d`.

## 5. Việc còn cần thao tác trực quan

Chưa đánh dấu hoàn thành ảnh, responsive mới, in giấy hay video. Công cụ Computer Use đã dừng với lý do chưa hỗ trợ kiểm soát URL trên Cốc Cốc của máy này; không chụp ảnh thay thế từ giao diện dựng giả. Danh sách ảnh và kịch bản đủ để Hoàng thao tác trên dữ liệu thử bằng chế độ `--serve`.

Sau khi bổ sung ảnh, kiểm tra ảnh không lộ cấu hình SQL; đối chiếu đúng số tiền và trạng thái, cập nhật bảng minh chứng rồi commit/push ảnh thật. Video cần xác minh riêng nội dung phần Hoàng, thời lượng cảnh và khả năng phát/giải mã; kịch bản chưa phải bằng chứng video đã được quay.
