# Python_Django_MES — Kế hoạch triển khai ưu tiên quản lý User

**Phase 1 · System Management · Kế hoạch đề xuất ngày 23/12/2026**

**Bản trình diễn đầu tiên** cho phép quản trị viên tìm một nhân viên, xem hồ sơ, tạo tài khoản chờ kích hoạt và xử lý lỗi nhập liệu. **Bản tích hợp đầu tiên** phải chứng minh được quyền truy cập, giao dịch, nhật ký và thu hồi phiên trên Oracle thử nghiệm. Nhóm sẽ làm các màn hình quản lý Menu, ma trận Role, báo cáo và giám sát sau khi nghiệm thu luồng User.

Bắt đầu tại [TASK-00](#task-00) và [TASK-01](#task-01), sau đó giao ngay [TASK-13A](#user-13a) cho nhóm giao diện. Nhóm dữ liệu có thể làm [TASK-02](#task-02) song song. [Kịch bản nghiệm thu User](#user-demo) là đầu ra chung của hai nhóm.

| Mốc                       | Thứ tự thực hiện                                                                                      | Điều kiện để chuyển mốc                                                                                                                                                  |
| ------------------------- | ----------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| M0 · Duyệt giao diện User | 00 → 01 → 13A                                                                                         | Duyệt UI02, UI03, form tạo và các trạng thái lỗi bằng dữ liệu giả. Không dùng tài khoản nhà máy.                                                                         |
| M1 · User tích hợp        | 02 → 03 → 04A → 05. Từ 05, làm song song 06, 07 và 08. Tiếp theo 10 → 09 → 11 → 12A → 13B–H.          | A1 tạo, tìm, sửa, cấp Role, xử lý khóa, yêu cầu reset và vô hiệu hóa User thử. Nhân viên tự kích hoạt và đổi mật khẩu. Kiểm tra rollback, quyền, audit và thu hồi phiên. |
| M2 · Quản trị mở rộng     | Ưu tiên 17 ngay sau 13. Hoàn tất 04B → 12B → 14 → 15 → 16. Làm 18 sau 14 và 17, làm 19 sau 02 và 12B. | Các màn hình quản trị hoạt động với cùng dịch vụ và quy tắc đã dùng ở M1.                                                                                                |
| M3 · Nghiệm thu Phase 1   | 20 → 21                                                                                               | Có bằng chứng kiểm thử, phục hồi và các quyết định còn mở được ghi rõ trước khi xem xét phát hành.                                                                       |

## Cách giao việc

- Mã TASK và TC giữ nguyên theo [roadmap](README.md#qa). Chữ cái là phần việc trong cùng TASK. Chỉ đóng TASK-04, TASK-12 và TASK-13 khi hoàn tất tất cả phần tương ứng. Trong hai TASK 04 và 12, mốc M1 chỉ cần 04A và 12A.
- Tất cả ô kiểm ban đầu đều để trống. TASK-00 đang mở. Chưa có ứng dụng, DDL hoặc kết quả test MES tại thời điểm lập kế hoạch. Các route, tên service và trường bổ sung dưới đây là đề xuất để engineer thống nhất trước khi lập trình.
- Dùng [phiếu quyết định](TASK-00.md) cho F1–F8, D01–D22 và [bản góp ý](MES_DESIGN_REVIEW.md) cho MES-001–010. Nếu chưa chốt Oracle, có thể duyệt bản mẫu offline và hợp đồng dữ liệu. Chỉ nghiệm thu tích hợp bằng môi trường thử được phép.
- B2 đã chọn Django cho Web, CSRF và công cụ mật khẩu. MES quản lý danh tính, phiên và quyền. Dữ liệu Oracle đi qua Helper. Giữ ranh giới View/Form → Service → Repository → Helper. Không tự thêm ORM, Django Admin, migrations mặc định, database session của Django, kết nối driver trực tiếp hoặc SQLite dự phòng.
- Dùng dữ liệu giả. A1, A2 là hai quản trị viên GLOBAL độc lập. D1 chỉ quản lý phân công trong L01 nếu chính sách cho phép. Nếu chọn D10B, D1 không được phân công. NV01 có Engineer ở L01, Viewer ở L02, không có quyền tại VN02. NV02 là Operator L03. Dùng NV03 để thử tạo mới. Dữ liệu Test Limit và quyền sản xuất chỉ phục vụ kiểm thử phạm vi.

### Chia việc ngay sau khi thống nhất phạm vi mẫu

| Nhóm đề xuất                    | Có thể bắt đầu ngay                                                                     | Phần cần phối hợp                                                |
| ------------------------------- | --------------------------------------------------------------------------------------- | ---------------------------------------------------------------- |
| Người phụ trách nghiệp vụ và QA | Duyệt trường hồ sơ, ma trận A1/D1/NV03, trạng thái và ca U01–U10                        | Chốt quyền còn thiếu, nguồn nhân viên và kênh kích hoạt          |
| Engineer giao diện              | 01 và 13A với Repository giả, dùng mẫu yêu cầu và kết quả thống nhất với 05             | Thay bằng Service thật ở 13B. Giữ nguyên tiêu chí trên màn hình  |
| Engineer backend và DBA         | Đối chiếu Helper, DDL và khóa thời gian. Soạn hợp đồng 05, 08, 11 song song với bản mẫu | Tích hợp theo phụ thuộc dưới đây và cung cấp dữ liệu thử cho 13H |

## Danh sách giao việc

Cột phụ thuộc áp dụng cho bản tích hợp. Có thể soạn hợp đồng và ca thử trước khi có DB. Mã TC là ca chính của TASK, các ca AT được chạy lại ở TASK-20.

| TASK                | Sản phẩm                                  | Phụ thuộc                      | Tiêu chí chính                                                                                                              |
| ------------------- | ----------------------------------------- | ------------------------------ | --------------------------------------------------------------------------------------------------------------------------- |
| [TASK-00](#task-00) | Chốt phạm vi quản lý User                 | Không có                       | TC00 · Thống nhất quy tắc định danh, quyền GLOBAL và lựa chọn cần duyệt trước khi kết nối Oracle.                           |
| [TASK-01](#task-01) | Khung Django và giao diện tối thiểu       | 00                             | TC01 · Khởi động được khi DB chưa sẵn sàng. Trang lỗi hoạt động độc lập.                                                    |
| [TASK-13](#task-13) | Quản lý User · UI01–03, UI12              | 13A sau 01. 13B–H sau 13A, 12A | TC13 · Duyệt form và bảng User trước. Nghiệm thu toàn bộ hồ sơ, kích hoạt, phân công, thu hồi và audit trên môi trường thử. |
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

### TASK-13 · Quản lý User · UI01
