# Python_Django_MES — Kế hoạch triển khai ưu tiên quản lý User

**Phase 1 · System Management · Kế hoạch đề xuất ngày 23/12/2026**

**Bản trình diễn đầu tiên** cho phép quản trị viên tìm một nhân viên, xem hồ sơ, tạo tài khoản chờ kích hoạt và xử lý lỗi nhập liệu. **Bản tích hợp đầu tiên** phải chứng minh được quyền truy cập, giao dịch, nhật ký và thu hồi phiên trên Oracle thử nghiệm. Nhóm sẽ làm các màn hình quản lý Menu, ma trận Role, báo cáo và giám sát sau khi nghiệm thu luồng User.

Bắt đầu tại [TASK-00](#task-00) và [TASK-01](#task-01), sau đó giao ngay [TASK-13A](#user-13a) cho nhóm giao diện. Nhóm dữ liệu có thể làm [TASK-02](#task-02) song song. [Kịch bản nghiệm thu User](#user-demo) là đầu ra chung của hai nhóm.

| Mốc                       | Thứ tự thực hiện                                                                                      | Điều kiện để chuyển mốc                                                                                                                                                  |
| ------------------------- | ----------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| M0 · Duyệt giao diện User | 00 → 01 → 13A                                                                                         | Duyệt UI02, UI03, form tạo và các trạng thái lỗi bằng dữ liệu giả. Không dùng tài khoản nhà máy.                                                                         |
| M1 · User tích hợp        | 02 → 03 → 04A → 05. Sau 05, làm song song 06, 07 và 08. Làm 10 sau 08. Đủ 06, 07, 08, 10 thì làm 09 → 11 → 12A. Đủ 13A và 12A thì làm 13B–H.          | A1 tạo, tìm, sửa, cấp Role, xử lý khóa, yêu cầu reset và vô hiệu hóa User thử. Nhân viên tự kích hoạt và đổi mật khẩu. Kiểm tra rollback, quyền, audit và thu hồi phiên. |
| M2 · Quản trị mở rộng     | Ưu tiên 17 ngay sau 13. Hoàn tất 04B → 12B → 14 → 15 → 16. Làm 18 sau 14 và 17, làm 19 sau 02 và 12B. | Các màn hình quản trị hoạt động với cùng dịch vụ và quy tắc đã dùng ở M1.                                                                                                |
| M3 · Nghiệm thu Phase 1   | 20 → 21                                                                                               | Có bằng chứng kiểm thử, phục hồi và các quyết định còn mở được ghi rõ trước khi xem xét phát hành.                                                                       |

## Cách giao việc

- Mã TASK và TC giữ nguyên theo [roadmap](README.md#qa). Chữ cái là phần việc trong cùng TASK. Chỉ đóng TASK-04, TASK-12 và TASK-13 khi hoàn tất tất cả phần tương ứng. Trong hai TASK 04 và 12, mốc M1 chỉ cần 04A và 12A.
- Tất cả ô kiểm ban đầu đều để trống. TASK-00 đang mở. Chưa có ứng dụng, DDL hoặc kết quả test MES tại thời điểm lập kế hoạch. Các route, tên service và trường bổ sung dưới đây là đề xuất để engineer thống nhất trước khi lập trình.
- Dùng [phiếu quyết định](TASK-00.md) cho F1–F8, D01–D22 và [các điểm review theo TASK](AGENTS.md) cho MES-001–010. Nếu chưa chốt Oracle, có thể duyệt bản mẫu offline và hợp đồng dữ liệu. Chỉ nghiệm thu tích hợp bằng môi trường thử được phép.
- B2 đã chọn Django cho Web, CSRF và công cụ mật khẩu. MES quản lý danh tính, phiên và quyền. Dữ liệu Oracle đi qua Helper. Giữ ranh giới View/Form → Service → Repository → Helper. Không tự thêm ORM, Django Admin, migrations mặc định, database session của Django, kết nối driver trực tiếp hoặc SQLite dự phòng.
- Dùng dữ liệu giả. A1, A2 là hai quản trị viên GLOBAL độc lập. D1 chỉ quản lý phân công trong L01 nếu chính sách cho phép. Nếu chọn D10B, D1 không được phân công. NV01 có Engineer ở L01, Viewer ở L02, không có quyền tại VN02. NV02 là Operator L03. Dùng NV03 để thử tạo mới. Dữ liệu Test Limit và quyền sản xuất chỉ phục vụ kiểm thử phạm vi.

### Chia việc ngay sau khi thống nhất phạm vi mẫu

| Nhóm đề xuất                    | Có thể bắt đầu ngay                                                                     | Phần cần phối hợp                                                |
| ------------------------------- | --------------------------------------------------------------------------------------- | ---------------------------------------------------------------- |
| Người phụ trách nghiệp vụ và QA | Duyệt trường hồ sơ, ma trận A1/D1/NV03, trạng thái và ca U01–U10                        | Chốt quyền còn thiếu, nguồn nhân viên và kênh kích hoạt          |
| Engineer giao diện              | 01 và 13A với Repository giả, dùng mẫu yêu cầu và kết quả thống nhất với 05             | Nối Service thật từ 13B. Giữ nguyên tiêu chí trên màn hình  |
| Engineer backend và DBA         | Đối chiếu Helper, DDL và khóa thời gian. Soạn hợp đồng 05, 08, 11 song song với bản mẫu | Tích hợp theo phụ thuộc dưới đây và cung cấp dữ liệu thử cho 13H |

## Danh sách giao việc

Cột phụ thuộc áp dụng cho bản tích hợp. Có thể soạn hợp đồng và ca thử trước khi có DB. Mã TC là ca chính của TASK, các ca AT được chạy lại ở TASK-20.

| TASK                | Sản phẩm                                  | Phụ thuộc                      | Tiêu chí chính                                                                                                              |
| ------------------- | ----------------------------------------- | ------------------------------ | --------------------------------------------------------------------------------------------------------------------------- |
| [TASK-00](#task-00) | Chốt phạm vi quản lý User                 | Không có                       | TC00 · Thống nhất quy tắc định danh, quyền GLOBAL và lựa chọn cần duyệt trước khi kết nối Oracle.                           |
| [TASK-01](#task-01) | Khung Django và giao diện tối thiểu       | 00                             | TC01 · Khởi động được khi DB chưa sẵn sàng. Trang lỗi hoạt động độc lập.                                                    |
| [TASK-13](#task-13) | Quản lý User · UI01–03, UI12              | 13A sau 01. 13B sau 13A, 12A rồi lần lượt đến 13H | TC13 · Duyệt form và bảng User trước. Nghiệm thu toàn bộ hồ sơ, kích hoạt, phân công, thu hồi và audit trên môi trường thử. |
| [TASK-02](#task-02) | Vòng đời Helper theo worker               | 01                             | TC02 · Tách pool từng worker, tự phục hồi khi Oracle trở lại.                                                               |
| [TASK-03](#task-03) | Triển khai và quản lý phiên bản schema    | 02, phương án DDL đã duyệt     | TC03 · Khởi tạo được DB trống, kiểm tra checksum và xử lý DDL gián đoạn.                                                    |
| [TASK-04](#task-04) | Dữ liệu nền và ràng buộc Oracle           | 04A sau 03. 04B sau 04A        | TC04 · 04A phục vụ User. 04B bổ sung Menu và kiểm tra đủ mô hình cơ sở.                                                     |
| [TASK-05](#task-05) | Repository, DTO và lỗi chung              | 04A                            | TC05 · Đọc, tìm kiếm và ghi hồ sơ đúng quyền, đúng kiểu, không lộ dữ liệu xác thực.                                         |
| [TASK-08](#task-08) | Đối soát thao tác và ghi audit            | 05                             | TC08 · Chống ghi trùng và rollback toàn bộ khi audit lỗi.                                                                   |
| [TASK-06](#task-06) | Mật khẩu, CSRF và giới hạn đăng nhập      | 05                             | TC06 · Chặn yêu cầu sai, đếm đúng khi thử sai đồng thời.                                                                    |
| [TASK-07](#task-07) | Phiên Web và bàn giao trạm                | 05                             | TC07 · Từ chối phiên hết hạn, đã thu hồi hoặc sai phiên bản trên mọi worker.                                                |
| [TASK-10](#task-10) | Scope và danh mục quyền ban đầu           | 04A, 08                        | TC10 · Có dữ liệu thử phân quyền và kiểm tra đúng cây tổ chức.                                                              |
| [TASK-09](#task-09) | Đăng nhập, kích hoạt, khôi phục và logout | 06, 07, 08, 10                 | TC09 · Có tài khoản quản trị khởi tạo hợp lệ. Mã một lần chỉ dùng được một lần.                                             |
| [TASK-11](#task-11) | Phân quyền, gán và thu hồi Role có sẵn    | 09, 10                         | TC11 · Kiểm tra cùng dòng Role–Scope và dùng chung dịch vụ cấp quyền khi tạo User.                                          |
| [TASK-12](#task-12) | Điều hướng và quản lý Menu · UI08         | 12A sau 11. 12B sau 12A, 04B   | TC12 · 12A mở đường tới màn hình User. 12B hoàn thiện menu động và quản trị menu.                                           |
| [TASK-17](#task-17) | Quản lý phiên người dùng · UI09           | 13                             | TC17 · Thu hồi một hoặc mọi phiên, giữ đúng danh tính khi đổi ca.                                                           |
| [TASK-14](#task-14) | Role và ma trận quyền · UI04              | 12B, 13                        | TC14 · Xem trước tác động, chống tự nâng quyền và xử lý hai lần lưu đồng thời.                                              |
| [TASK-15](#task-15) | Phân công và quyền hiệu lực · UI05–06     | 13, 14                         | TC15 · Kiểm tra quyền cấp, thời hạn, chồng lấn và giải thích quyền thực tế.                                                 |
| [TASK-16](#task-16) | Quản trị cây phạm vi · UI07               | 15                             | TC16 · Xem trước ảnh hưởng và chặn quyền trên nhánh bị vô hiệu hóa.                                                         |
| [TASK-18](#task-18) | Tra cứu nhật ký và xuất báo cáo · UI10    | 14, 17                         | TC18 · Đối chiếu theo mã thao tác, phân quyền xem và xuất riêng biệt.                                                       |
| [TASK-19](#task-19) | Giám sát Oracle · UI11                    | 02, 12B                        | TC19 · Phân biệt pool bận, mất DB và sai cấu hình theo worker.                                                              |
| [TASK-20](#task-20) | Kiểm thử tổng hợp và tải đổi ca           | 04, 12, 15, 16, 17, 18, 19     | TC20 · Có kết quả AT01–AT12, kiểm thử bổ sung và số đo tải.                                                                 |
| [TASK-21](#task-21) | Đóng gói, triển khai thử và phục hồi      | 20                             | TC21 · Tái tạo môi trường từ đầu, diễn tập khôi phục và bàn giao bằng chứng.                                                |

## Bắt đầu với màn hình User

<a id="task-00"></a>

### TASK-00 · Chốt phạm vi quản lý User

**Phụ thuộc** — Không có

**Góp ý liên quan** — MES-001, MES-002, MES-004, MES-005, MES-006, MES-009, MES-010

**Đầu ra** — Một bản ghi quyết định có người phụ trách và phạm vi áp dụng cho từng lựa chọn. Tách điều kiện duyệt giao diện và điều kiện truy cập Oracle.

- [ ] Duyệt luồng Admin → danh sách → tạo PENDING → kích hoạt → cập nhật → vô hiệu hóa. Xác nhận trường nào do HR quản lý, ai quản lý danh tính GLOBAL, người địa phương được thấy gì, kênh cấp mã và chính sách dùng máy chung.
- [ ] Làm rõ F4 và D07–D08. Nếu chưa biết mã NV có duy nhất và không tái cấp, đề xuất dùng username đăng nhập, mã NV là thuộc tính. Không tự lựa chọn cấu hình nhà máy từ dữ liệu mẫu.
- [ ] Chốt D10–D12 cho phân công đầu tiên và quản trị viên bảo vệ. Đề xuất D10C nếu IT được phép phân công nhưng không trực tiếp vận hành. Chốt riêng D13–D17 cho xác thực, MFA, phục hồi và phiên.
- [ ] Trước nhánh Oracle, ghi phiên bản DB, charset, Thin/Thick, OS, cơ chế bảo vệ kết nối, schema thử và tài khoản theo D01–D06. Phân công người xử lý DDL ở 03 và khóa thời gian ở 04A. Lập danh sách F7–F8, D18–D22 cần xác minh trước đo tải và phục hồi.
- [ ] Ghi rõ cách xử lý những hành động chưa có trong danh mục quyền, đặc biệt khóa hành chính, bật lại tài khoản và cấp lại mã kích hoạt. Không tự ánh xạ chúng vào quyền sửa hồ sơ.

**TC00** — Đối chiếu từng đường khởi động, login, session, menu, ghi, trang lỗi, export, health, upgrade và test với B2. Mỗi đường có chủ sở hữu và cách kiểm tra. Cho phép xác nhận phạm vi chỉ làm mẫu offline khi đó là phạm vi đã thống nhất. Ghi riêng các kiểm tra runtime còn chờ.

<a id="task-01"></a>

### TASK-01 · Khung Django và giao diện tối thiểu

**Phụ thuộc** — 00

**Góp ý liên quan** — MES-008

**Đầu ra** — Khung Django đồng bộ có thể mở bản mẫu User trên máy phát triển mà không cần Oracle.

- [ ] Tách cấu hình phát triển, test và triển khai. Tạo route tĩnh, trang đăng nhập, khung danh sách User, trang lỗi tối giản và hai endpoint kiểm tra tình trạng process, khả năng phục vụ.
- [ ] Liệt kê route công khai tối thiểu. Khi chưa có cơ chế xác thực, route quản trị thật phải từ chối truy cập. Chỉ gắn Repository giả trong cấu hình demo/test độc lập. Bản triển khai không được tự chuyển sang dữ liệu giả khi mất DB.
- [ ] Tạo mã request an toàn, cấu hình log đã lọc, CSRF và xử lý lỗi 403, 404, 409, 500, 503. Rà middleware, template, trang lỗi và test runner để loại truy vấn ngầm.
- [ ] Bàn giao cho 13A giao diện đọc/ghi dữ liệu mẫu và tình huống thành công, lỗi trường, mất quyền, hết phiên và lỗi kết nối.

**TC01** — Khởi động khi thiếu cấu hình DB. Trang tĩnh và liveness hoạt động, readiness chưa sẵn sàng. Import module và mở trang lỗi không tạo pool. Thử truy cập trực tiếp route quản trị khi chưa xác thực và xác nhận không trả hồ sơ.

<a id="task-13"></a>

### TASK-13 · Quản lý User · UI01–03 và UI12

**TC13** — M0 duyệt giao diện với dữ liệu giả ở 13A. M1 giữ nguyên luồng thao tác, nối dịch vụ thật ở 13B rồi thực hiện lần lượt đến 13H. Chỉ đóng TASK-13 khi có bằng chứng [U01–U10](#user-demo) trên môi trường thử được phép. UI03 dùng Role có sẵn và lịch sử của một User. Quản lý ma trận Role, toàn bộ phiên và xuất nhật ký thuộc M2.

| Phần việc | Phụ thuộc | Đầu ra | Ca kiểm tra chính |
|---|---|---|---|
| [13A](#user-13a) | 01 | Mẫu danh sách, chi tiết và tạo tài khoản | Mô phỏng U01–U03 và lỗi U05 |
| [13B](#user-13b) | 13A, 12A | Tra cứu theo quyền trên Oracle thử | U01 |
| [13C](#user-13c) | 13B | Tạo PENDING và phân công ban đầu | U02, U03 |
| [13D](#user-13d) | 13C | Kích hoạt, đăng nhập và tự phục vụ | U04 |
| [13E](#user-13e) | 13D | Sửa hồ sơ có kiểm tra phiên bản | U05 |
| [13F](#user-13f) | 13E | Khóa, mở khóa, reset và vô hiệu hóa | U06, U07 |
| [13G](#user-13g) | 13F | Gán và thu hồi Role trong UI03 | U08 |
| [13H](#user-13h) | 13G | Lịch sử, đối soát và nghiệm thu M1 | U09, U10 và chạy lại U01–U08 |

<a id="user-13a"></a>

#### TASK-13A · Duyệt giao diện offline

- [ ] Dựng UI02 với tìm kiếm theo username, mã NV và họ tên, lọc trạng thái, Role, Scope, phân trang 25 dòng. Hiển thị tổng theo bộ lọc, trạng thái rỗng, xóa lọc và quay lại đúng trang từ UI03.
- [ ] Dựng UI03 gồm Hồ sơ, Bảo mật, Phân công và Lịch sử. Với A1 cho xem các tab theo quyền mẫu. Với D1 chỉ hiện mã và tên cần cho phân công được phép. NV03 chưa tồn tại lúc bắt đầu.
- [ ] Form tạo gồm username bắt buộc tối đa 64 ký tự, họ tên bắt buộc, mã NV, email, phòng ban và hạn tài khoản theo quy tắc đã duyệt. Cho xem lại thông tin và phân công tùy chọn trước khi lưu. Không nhập mật khẩu thay nhân viên.
- [ ] Dùng Service với Repository giả riêng cho demo/test. Cho đặt lại bộ dữ liệu giữa các lần trình diễn. Mô phỏng trùng mã, lỗi trường, 403, 404, 409, 503, hết phiên và chưa rõ kết quả lưu. Giữ trường hợp lệ khi sửa lỗi nhập, khóa nút khi đang gửi và không tự gửi lại POST.
- [ ] Bàn giao mẫu yêu cầu tìm kiếm, DTO danh sách/chi tiết và kết quả tạo cho TASK-05. QA duyệt bằng bàn phím, kiểm tra focus, lỗi tại trường và thông báo trạng thái. Ghi riêng các tình huống chỉ mô phỏng.

<a id="user-13b"></a>

#### TASK-13B · Nối danh sách và chi tiết với Service

- [ ] Mở UI02 từ điều hướng 12A sau đăng nhập. Lấy actor từ phiên, kiểm tra SYSTEM.USER.VIEW và phạm vi trên máy chủ. Dùng cùng điều kiện cho danh sách, tổng, lựa chọn bộ lọc và chi tiết. Giới hạn trường trả về ngay tại Service.
- [ ] Tìm Unicode bằng bind, chỉ nhận khóa sắp xếp cho phép, dùng USER_ID để ổn định thứ tự khi trùng tên. Kiểm tra quyền từng tab kể cả khi gọi URL trực tiếp hoặc HTMX. Thiếu quyền chức năng trả 403, ngoài phạm vi hoặc không tồn tại trả 404.
- [ ] Khi Oracle lỗi, trả 503 và dọn nội dung riêng tư. Xác minh cấu hình tích hợp không thể chuyển sang Repository giả.

<a id="user-13c"></a>

#### TASK-13C · Tạo User chờ kích hoạt

- [ ] Yêu cầu SYSTEM.USER.CREATE tại GLOBAL. Chuẩn hóa username trước khi kiểm tra trùng. Áp dụng D07–D08 cho mã NV và trường do HR quản lý. Chỉ dùng mã NV để đăng nhập khi chính sách cho phép.
- [ ] Khi có phân công, gọi cùng logic cấp quyền TASK-11 trong giao dịch tạo. Kiểm tra quyền cấp độc lập với quyền tạo. Ghi USER ở trạng thái PENDING, LOGIN_ID, CREDENTIAL chưa có mật khẩu, phân công nếu có, OPERATION và AUDIT_LOG trong cùng tx. Lỗi bất kỳ bước bắt buộc nào phải rollback toàn bộ.
- [ ] Trả USER_ID sau khi xác nhận commit. Tách kết quả tạo tài khoản khỏi kết quả giao mã kích hoạt. Nếu giao mã thất bại, giữ PENDING, đối soát trước khi cấp lại, tránh tạo thêm User.

<a id="user-13d"></a>

#### TASK-13D · Kích hoạt và tài khoản cá nhân

- [ ] Nối UI01 với TASK-09. Chỉ ACTIVATE hợp lệ mới chuyển PENDING sang ACTIVE. Kiểm tra mục đích, hạn, trạng thái thu hồi và khóa bản ghi mã trước khi dùng. Giao mã qua kênh đã duyệt, không đưa vào URL, log hoặc màn hình Admin.
- [ ] Đăng nhập lại sau kích hoạt. Chỉ đặt cookie và xoay CSRF sau khi xác nhận commit. UI12 lấy danh tính từ phiên, cho đọc hồ sơ, lịch sử cá nhân được phép, đổi mật khẩu và logout. Giới hạn CHANGE_ONLY ở đổi mật khẩu và logout.
- [ ] Khi đổi mật khẩu thành công, tăng SECURITY_VERSION, thu hồi các phiên và mã còn lại, ghi audit trong cùng tx. Kiểm tra phiên cũ trên worker khác.

<a id="user-13e"></a>

#### TASK-13E · Cập nhật hồ sơ

- [ ] Kiểm tra SYSTEM.USER.UPDATE tại GLOBAL. Chỉ nhận trường được phép sửa theo D07–D08. Tách trạng thái, Role và thông tin xác thực khỏi form hồ sơ. Không cho sửa USER_ID.
- [ ] Gửi ROW_VERSION đã đọc, khóa và kiểm tra lại quyền, phiên bản cùng hạn tài khoản trước khi ghi. Chặn thay đổi hạn làm mất quản trị GLOBAL cuối cùng. Tăng ROW_VERSION và lưu khác biệt được phép vào audit.
- [ ] Nếu bản ghi đã đổi, trả 409, hiển thị khác biệt trong phạm vi được xem và yêu cầu tải lại trước khi xác nhận lần mới.

<a id="user-13f"></a>

#### TASK-13F · Quản lý bảo mật và trạng thái

- [ ] Hiển thị riêng PENDING, ACTIVE, LOCKED, DISABLED, tình trạng hết hạn và khóa tạm do đăng nhập sai. Hiện thời điểm theo múi giờ nhà máy. Yêu cầu lý do và xác nhận tác động trước thao tác quản trị.
- [ ] Kiểm tra riêng SYSTEM.USER.UNLOCK, SYSTEM.USER.RESET_PASSWORD và SYSTEM.USER.DISABLE tại GLOBAL. Từ chối cả ở endpoint nếu chưa duyệt quyền khóa hành chính, bật lại hoặc cấp lại mã kích hoạt. Không dùng UPDATE thay thế.
- [ ] Khi khóa hành chính hoặc vô hiệu hóa, bảo vệ quản trị cuối cùng, tăng SECURITY_VERSION, thu hồi phiên và mã còn hiệu lực cùng audit trong một tx. Mở khóa không phục hồi phiên cũ. Reset không gỡ khóa hành chính.
- [ ] Tách yêu cầu reset khỏi bước tiêu thụ mã RESET. Thu hồi mã cũ khi cấp mới. Sau đổi mật khẩu áp dụng quy tắc 13D. Tắt tự phục hồi nếu chưa có kênh xác minh.

<a id="user-13g"></a>

#### TASK-13G · Phân công trên hồ sơ User

- [ ] Dùng TASK-11 cho cả tạo kèm Role và chỉnh phân công. Kiểm tra SYSTEM.USER.ASSIGN_ROLE hoặc SYSTEM.USER.REVOKE_ROLE tại Scope thật, giới hạn ủy quyền D10, Role bảo vệ D11 và thời hạn D12. Chặn tự nâng quyền.
- [ ] Xem trước Role, đường dẫn Scope, thời gian và lý do. Khi lưu, khóa theo [thứ tự giao dịch B2](README.md#contract), kiểm tra lại khoảng [VALID_FROM, VALID_TO) bằng giờ Oracle. Chặn giao nhau, cho phép hai khoảng liền kề. Thu hồi giữ nguyên lịch sử.
- [ ] Tăng AUTHZ_VERSION và ghi audit cùng tx. Kiểm tra lại quyền ở request kế tiếp, kể cả quyền nhạy cảm bắt đầu giữa phiên. Áp dụng xác thực lại theo chính sách đã duyệt. Hiển thị nguồn quyền còn hiệu lực nếu có phân công khác.

<a id="user-13h"></a>

#### TASK-13H · Lịch sử và bàn giao User Management

- [ ] Trong UI03, kiểm tra SYSTEM.AUDIT.VIEW tại GLOBAL trước khi trả lịch sử quản trị. Lọc theo User, hiển thị thời gian, actor, hành động, kết quả và thay đổi được phép. Tách lịch sử cá nhân UI12 khỏi nhật ký quản trị.
- [ ] Cho người đủ quyền tra cứu kết quả theo mã thao tác. Phân biệt đã ghi, từ chối, rollback đã xác nhận và chưa xác định. Không tự phát lại DML. Kiểm tra log, trang lỗi và dữ liệu trình duyệt sau đổi người.
- [ ] Chạy [U01–U10](#user-demo), lưu bằng chứng cho từng ca và ghi lỗi còn mở. Bàn giao dịch vụ đã dùng cho TASK-17, 14, 15 và 18. Chỉ chuyển mốc khi các ca bắt buộc đạt.

<a id="user-demo"></a>

## Nghiệm thu User Management · U01–U10

Chạy từng ca với dữ liệu tổng hợp đã mô tả ở đầu tài liệu. Chuẩn bị lại trạng thái ban đầu nếu chạy riêng hoặc sau ca gây lỗi. Ghi rõ lựa chọn D đã duyệt cho môi trường thử. Mỗi lần thử đồng thời cần ít nhất hai luồng xử lý độc lập. Với ca rollback, đọc lại từ kết nối độc lập. Các mã AT bên dưới chỉ ra phần liên quan cần chạy lại đầy đủ tại TASK-20.

| Mã | Chuẩn bị và thao tác | Kết quả cần chứng minh | Đối chiếu |
|---|---|---|---|
| U01 | Tạo hơn 25 hồ sơ giả, có tên trùng, tiếng Việt và dấu nháy. A1 tìm, lọc và chuyển trang. D1 thử đổi Scope, gọi URL chi tiết và HTMX ngoài L01. | Không lặp hoặc thiếu dòng khi dữ liệu ổn định. Tổng khớp danh sách. D1 chỉ thấy dữ liệu được phép, không suy ra số lượng ngoài phạm vi. Thiếu quyền trả 403, ngoài phạm vi trả 404. | TC05, TC11, AT01 |
| U02 | A1 tạo NV03 chưa có Role. Mô phỏng hai request cùng ý định, sau đó thử username khác hoa thường và khoảng trắng biên với mã thao tác mới. | Chỉ một User PENDING, một định danh username và một CREDENTIAL chưa có mật khẩu. Đối soát trả cùng USER_ID. Trùng khóa mới trả 409 đúng trường. Chưa kích hoạt thì không đăng nhập được. | TC04, TC13 |
| U03 | Tạo NV03 kèm phân công hợp lệ trên dữ liệu sạch. Lặp từng lần với Role vượt quyền, gây lỗi sau INSERT USER và gây lỗi ghi audit. | Lần hợp lệ lưu đủ hồ sơ, phân công và audit. Mỗi lần lỗi không còn USER, LOGIN_ID, CREDENTIAL, USER_ROLE hoặc OPERATION thành công dở dang. Sự kiện từ chối ghi riêng sau rollback. | TC08, TC13, AT06 |
| U04 | Với NV03 PENDING, thử mã hết hạn, sai mục đích rồi cho hai worker dùng cùng mã ACTIVATE hợp lệ. Đăng nhập, thử UI12 và phiên CHANGE_ONLY được chuẩn bị riêng. | Chỉ một lần kích hoạt thành công. UI12 không đọc được hồ sơ người khác. CHANGE_ONLY chỉ đổi mật khẩu và logout. Đổi xong phiên cũ bị từ chối trên cả hai worker. | TC09, AT11 |
| U05 | A1 và A2 cùng đọc một ROW_VERSION của NV03. A1 lưu trước, A2 lưu nội dung khác từ form cũ. Thử gửi kèm trường Role ngoài form. | Chỉ thay đổi hợp lệ đầu tiên được ghi và tăng phiên bản một lần. A2 nhận 409, phải tải lại. Không thay đổi Role hoặc ghi audit thành công cho lần bị từ chối. | TC13, AT12 |
| U06 | Chuẩn bị một User khóa tạm và một User LOCKED. Thử reset khi bị khóa, mở khóa theo thẩm quyền, cấp hai mã RESET liên tiếp rồi dùng mã cũ và mã mới. | Phân biệt rõ hai loại khóa. Reset không mở khóa hành chính. Chỉ mã mới còn hạn dùng được một lần. Sau đổi mật khẩu mọi phiên cũ mất hiệu lực. Admin không thấy mã hoặc mật khẩu. | TC06, TC09 |
| U07 | A1 vô hiệu hóa NV03 đang có phiên và mã chưa dùng. Thử lại từ tab cũ. Trên bộ dữ liệu riêng, A1 và A2 đồng thời vô hiệu hóa lẫn nhau. | NV03 không dùng được phiên, mã cũ hoặc đăng nhập mới. Kiểm tra lại actor sau khi khóa. Không làm mất quản trị GLOBAL cuối cùng và tuân thủ số quản trị tối thiểu đã duyệt. | TC07, AT03, AT05 |
| U08 | Người đủ quyền gán Role có thời hạn cho NV01 tại L01. Thử khoảng giao nhau, liền kề, đúng mốc đầu và cuối. Thu hồi sớm từ tab khác. D1 thử cấp ngoài L01. | Khoảng giao nhau bị từ chối, liền kề được phép. Quyền chỉ có hiệu lực trong khoảng và phạm vi được cấp. Kiểm tra xác thực lại khi quyền nhạy cảm bắt đầu. Thu hồi chặn thao tác ở request sau nếu không còn nguồn quyền khác. D10B từ chối mọi phân công của D1. | TC11, AT02, AT04, AT05 |
| U09 | Gửi cùng OPERATION_ID với nội dung khác. Mô phỏng riêng CommitOutcomeUnknownError và PostCommitCleanupError khi sửa User. So sánh lịch sử UI03, OPERATION, audit và log kỹ thuật. | Nội dung khác trả 409. Commit chưa rõ được tra bằng session mới, chưa thấy ngay vẫn giữ trạng thái chưa xác định. Cleanup lỗi sau commit ghi nhận đã lưu. Không lặp DML, không lộ bí mật. | TC08, AT07, AT12 |
| U10 | Mở hai tab, đổi Operator và thử Back, gửi form cũ, dùng lại phiên cũ. Thử riêng mất Oracle lúc login, xem hồ sơ và logout. Nếu duyệt D16A, cho hai worker đăng nhập cùng trạm đã định danh. | Người sau không thấy dữ liệu hoặc gửi được thao tác của người trước. D16A chỉ còn tối đa một phiên Operator trên trạm. Lỗi DB trả 503, không cấp cookie hay tăng đếm sai. Logout xóa cookie cục bộ và báo chưa xác nhận thu hồi trên server. | TC07, TC09, AT08, AT09 |

**Biên bản M1** — Mỗi ca ghi phiên bản, môi trường, dữ liệu giả, bước thử, mong đợi, thực tế, REQUEST_ID và OPERATION_ID khi có, người kiểm tra và trạng thái đạt, lỗi, bỏ qua hoặc chưa chạy. Ghi lý do cho nhánh chính sách không áp dụng. Tách kết quả mô phỏng khỏi kết quả Oracle thử. Không đưa bí mật hoặc dữ liệu nhân viên thật vào bằng chứng.

## Phần tích hợp phục vụ User · M1

<a id="task-02"></a>

### TASK-02 · Vòng đời Helper

Sau 01, triển khai Provider theo worker song song với 13A. Kiểm chứng bộ phiên bản D06 trước khi thay bản tham chiếu. Nếu open() thất bại và Helper đã đóng, tạo instance mới với số lần thử và thời gian chờ giới hạn. **TC02** kiểm tra hai worker có pool riêng, đóng sạch khi dừng, liveness vẫn hoạt động và readiness phục hồi khi Oracle trở lại.

<a id="task-03"></a>

### TASK-03 · Triển khai schema

Sau 02, giải quyết MES-001 trước khi chạy DDL. Chốt API deploy phù hợp B2 hoặc xin duyệt ngoại lệ DBA riêng. Runtime không được cấp DDL. **TC03** thử từ schema trống, chạy lại bản đã áp dụng, thay checksum và ngắt giữa các bước. Dừng để đối chiếu SCHEMA_VERSION và metadata trước khi tiếp tục.

<a id="task-04"></a>

### TASK-04 · Dữ liệu nền

- **04A sau 03** gồm 16 bảng cơ sở phục vụ User, tính cả SCHEMA_VERSION từ 03. Tạo ràng buộc, chỉ mục, policy và AUTHZ_VERSION. Chốt biểu diễn mốc UTC cho khóa USER_ROLE theo MES-002 và dữ liệu đối soát theo MES-003 trước khi viết DDL. Ghi riêng phần mở rộng nếu duyệt D08B/C hoặc D10C.
- **04B sau 04A, tại M2** bổ sung MENU và MENU_PERMISSION cùng dữ liệu điều hướng. **TC04** kiểm tra khóa đăng nhập theo D08, FK mồ côi, một gốc GLOBAL sau seed, khoảng thời gian giao nhau và liền kề. Đối chiếu đủ 18 bảng cơ sở và các phần mở rộng đã duyệt trước khi đóng TASK-04.

<a id="task-05"></a>

### TASK-05 · Repository và DTO

Sau 04A, đối chiếu hợp đồng 13A với [Service và Repository](README.md#contract). Repository nhận session hoặc tx, dùng bind, trả DTO tối thiểu. **TC05** thử tìm Unicode có dấu nháy, khóa sắp xếp ngoài danh sách, dữ liệu rỗng và trường xác thực bị loại khỏi DTO hiển thị.

<a id="task-06"></a>

### TASK-06 · Mật khẩu và CSRF

Sau 05, triển khai kiểm tra mật khẩu, giới hạn tần suất và đếm lần sai theo chính sách. **TC06** thử POST thiếu CSRF, nhập sai đồng thời đến ngưỡng, hết khóa tạm và lỗi Oracle không tăng bộ đếm.

<a id="task-07"></a>

### TASK-07 · Phiên và bàn giao trạm

Sau 05, kiểm tra phiên trên từng request, hạn tuyệt đối, idle, SECURITY_VERSION và thu hồi. D16A cần định danh trạm tin cậy và kiểm soát đồng thời theo trạm. **TC07** thử hai worker, polling không gia hạn, nhiều tab, Back và đổi người. Dùng no-store và hx-history="false" trên trang nhạy cảm có HTMX.

<a id="task-08"></a>

### TASK-08 · Đối soát và audit

Sau 05, tách REQUEST_ID từng request và OPERATION_ID từng ý định ghi. So khớp actor, hành động, đích, nội dung nghiệp vụ đã lọc và kết quả. **TC08** kiểm tra gửi trùng, xung đột, lỗi audit và hai tình huống commit ở U09. Không dùng bí mật làm dữ liệu so sánh.

<a id="task-10"></a>

### TASK-10 · Scope và danh mục quyền

Sau 04A và 08, seed GLOBAL, cây Scope, Permission và Role tối thiểu. Chuẩn bị dữ liệu kiểm thử tách biệt. **TC10** chặn chu trình, sai cấp cha, gốc thứ hai và di chuyển nhánh đang được gán. Vô hiệu hóa tổ tiên phải chặn quyền con.

<a id="task-09"></a>

### TASK-09 · Xác thực và khởi tạo quản trị

Sau 06, 07, 08 và 10, triển khai login, kích hoạt, reset và logout. Thử quy trình khởi tạo quản trị từ schema đã seed, xác minh A1 và A2 theo D10–D11, đóng đường bootstrap và lưu audit. **TC09** thử mã dùng đồng thời, logout và login chưa xác nhận commit. Không phát cookie khi chưa rõ kết quả.

<a id="task-11"></a>

### TASK-11 · Quyền hiệu lực và phân công

Sau 09 và 10, triển khai Service dùng chung cho 13C, 13G và 15. **TC11** kiểm tra NV01 sửa L01, chỉ xem L02, không thấy VN02. Thử cấp Role đầu tiên theo D10 từ dữ liệu thử chưa có phân công sản xuất, chống tự cấp và kiểm tra lại quyền nhạy cảm bắt đầu giữa phiên.

<a id="task-12"></a>

### TASK-12 · Điều hướng

- **12A sau 11** mở liên kết User và tài khoản cá nhân theo quyền, kiểm tra lại tại endpoint. Chưa phụ thuộc bảng Menu. Khi 13A và 12A đạt, chuyển sang [13B](#user-13b).
- **12B sau 12A và 04B, tại M2** hoàn thiện UI08 và cây menu động. **TC12** thử ẩn nhóm rỗng, route ngoài danh sách, truy cập trực tiếp khi mất quyền và đối chiếu điều hướng User với 12A.

## Quản trị mở rộng · M2

<a id="task-17"></a>

### TASK-17 · Phiên người dùng

Ưu tiên sau 13H. UI09 dùng lại TASK-07, tách quyền xem và thu hồi. **TC17** thu hồi một phiên trong hai phiên được phép, sau đó vô hiệu hóa User và kiểm tra mọi phiên. Nếu chính sách chỉ cho một phiên, thử từ chối hoặc thay thế phiên theo quy tắc đã duyệt.

<a id="task-14"></a>

### TASK-14 · Role và ma trận quyền

Sau 12B và 13H, UI04 xem trước quyền thêm, gỡ và số người chịu tác động. **TC14** thử hai Admin lưu đồng thời, tự nâng quyền và hiệu lực ở request sau khi gỡ quyền.

<a id="task-15"></a>

### TASK-15 · Phân công và quyền hiệu lực

Sau 13H và 14, UI05–06 dùng lại TASK-11 để giải thích nguồn quyền. **TC15** thử biên thời hạn, thu hồi khi còn nguồn quyền khác và cấp vượt phạm vi ủy quyền.

<a id="task-16"></a>

### TASK-16 · Quản trị Scope

Sau 15, UI07 hiển thị số phân công chịu tác động trước xác nhận. **TC16** kiểm tra lại tác động khi lưu, chặn di chuyển nhánh đang gán và xác minh mất quyền khi vô hiệu hóa tổ tiên.

<a id="task-18"></a>

### TASK-18 · Nhật ký và xuất báo cáo

Sau 14 và 17, UI10 tách quyền xem và xuất. **TC18** truy theo mã thao tác, so bộ lọc giữa bảng và file, thử thiếu quyền xuất, kiểm tra dữ liệu nhạy cảm và ghi audit xuất file.

<a id="task-19"></a>

### TASK-19 · Giám sát Oracle

Sau 02 và 12B, UI11 trình bày số liệu từng worker và thời điểm đo. **TC19** phân biệt pool bận, mất Oracle và sai cấu hình. Không lộ thông tin kết nối hoặc lỗi driver nguyên văn.

## Nghiệm thu Phase 1 · M3

<a id="task-20"></a>

### TASK-20 · Kiểm thử tổng hợp

Sau khi đóng 04, 12 và 15–19, chạy lại U01–U10 và [AT01–AT12](README.md#qa). **TC20** ghi tải đổi ca, p95, lỗi, worker, thread, pool và mức sử dụng kết nối theo ngưỡng được duyệt. Chưa có số đo thì chưa kết luận đạt.

<a id="task-21"></a>

### TASK-21 · Triển khai thử và phục hồi

Sau 20, tái tạo môi trường thử từ bộ cài đã khóa phiên bản. **TC21** đi từ schema trống tới đăng nhập A1, phân công NV01, kiểm tra audit và diễn tập phục hồi theo D22. Đối soát quyền và vô hiệu hóa phiên cũ trước khi mở lại. Bàn giao bằng chứng và ngoại lệ còn mở để chủ hệ thống xét duyệt phát hành.
