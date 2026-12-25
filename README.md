# MES System Management — Hướng dẫn thiết kế B2

**TASK-00 đang mở.** Xem [22 quyết định kiến trúc và phiếu lựa chọn](TASK-00.md). Repo hiện chỉ có tài liệu thiết kế. Chưa triển khai ứng dụng hay kiểm thử trên hệ thống nhà máy.

**Python_Django_MES · Phiên bản tài liệu 0.1 · Thiết kế trước triển khai**

Hướng dẫn dành cho nhóm phát triển, DBA, quản trị nhà máy và QA. Mục tiêu của bản đầu là quản lý danh tính và kiểm soát được **ai được làm gì, ở đâu, trong thời gian nào, do ai cấp**. Mọi bảng, màn hình, chỉ tiêu và ca kiểm thử bên dưới là đặc tả dự kiến.

| Phần | Dùng để |
|---|---|
| [1. Dữ liệu Oracle](#data) | Duyệt ERD, cột, ràng buộc, chỉ mục và cách nâng cấp |
| [2. Xác thực, phiên và phân quyền](#security) | Thống nhất quy tắc cho cả HTML, API và trạm dùng chung |
| [3. Màn hình quản trị](#ui) | Duyệt luồng thao tác và nội dung từng màn hình |
| [4. Service và Repository](#contract) | Xác định chủ sở hữu giao dịch và cách dùng Helper |
| [5. Kế hoạch và nghiệm thu](#qa) | Chuyển thiết kế thành 22 TASK có thể kiểm chứng |

### Quyết định kiến trúc

- **Đã chọn B2.** Django xử lý HTTP, URL, template, form, CSRF, password hash và validation. MES quản lý danh tính, phiên, quyền, menu và nhật ký. Mọi truy cập Oracle của ứng dụng, tác vụ nền, kiểm tra kết nối và công cụ nâng cấp đều qua **Python_OracleDbHelper**.
- Đề xuất Python 3.12+, Django 5.2 LTS, oracle-db-helper 0.2.0, WSGI đồng bộ, giao diện Django Templates + Bootstrap 5 + HTMX. Một ứng dụng chia module, một alias MES cho toàn bộ giao dịch quản trị.
- Loại trừ Django ORM, Django Admin, Django database session, migrations mặc định, kết nối driver trực tiếp và SQLite dự phòng. Rà soát cả middleware, thư viện ngoài, công cụ test và trang lỗi để tránh truy vấn ngầm.
- Phase 1 gồm đăng nhập nội bộ, User, Role, Permission, Scope, Menu, Session, Audit và tình trạng Oracle. LDAP, thẻ + PIN, API máy test, MFA và đồng bộ HR là phần mở rộng. Các quyền sản xuất trong ví dụ dùng để kiểm chứng phạm vi, chưa triển khai nghiệp vụ sản xuất.
- Một **phiên Web** là bản ghi đăng nhập tồn tại qua nhiều request. Một **session Helper** chỉ mượn kết nối Oracle trong thời gian truy vấn. Không giữ kết nối theo người đăng nhập.

**Ví dụ xuyên suốt.** NV01 là Engineer ở L01 và Viewer ở L02 trong VN01. NV01 xem được cả hai line, chỉ sửa giới hạn test ở L01 và không thấy VN02. Khi quản trị viên thu hồi Engineer, lần truy cập sau không còn quyền sửa, kể cả từ tab cũ.

<a id="data"></a>
## 1. Dữ liệu Oracle

### 1.1. ERD logic

Tên trong sơ đồ bỏ tiền tố MES_SYS_. Sơ đồ tập trung vào quan hệ nghiệp vụ. Các khóa tham chiếu người thực hiện được liệt kê trong từ điển để tránh các đường chồng nhau.

```mermaid
erDiagram
    USER ||--|| CREDENTIAL : authenticates
    USER ||--|{ LOGIN_ID : identifies
    USER ||--o{ SESSION : opens
    USER ||--o{ PASSWORD_RESET : requests
    USER ||--o{ USER_ROLE : receives
    ROLE ||--o{ USER_ROLE : assigned
    SCOPE ||--o{ USER_ROLE : limits
    SCOPE o|--o{ SCOPE : contains
    ROLE ||--o{ ROLE_PERMISSION : includes
    PERMISSION ||--o{ ROLE_PERMISSION : grants
    MENU o|--o{ MENU : contains
    MENU ||--o{ MENU_PERMISSION : requires
    PERMISSION ||--o{ MENU_PERMISSION : displays
    USER o|--o{ LOGIN_LOG : attempts
    USER o|--o{ OPERATION : initiates
    OPERATION ||--|{ AUDIT_LOG : records
```

Ba bảng điều khiển độc lập là AUTHZ_VERSION, SECURITY_POLICY và SCHEMA_VERSION. Phiên bản quyền dùng chung toàn hệ thống trong Phase 1. Cây SCOPE là danh mục sản xuất tối thiểu duy nhất. Phòng ban chỉ là thông tin nhân sự, không tự sinh quyền.

### 1.2. Quy ước đọc từ điển dữ liệu

- Tên vật lý ghép **MES_SYS_** với tên bảng bên dưới. ID là NUMBER(19,0) dương, sinh bằng sequence. PK là khóa chính, FK là khóa ngoại, UQ là ràng buộc duy nhất, CK là kiểm tra miền giá trị. Mũi tên trỏ đến PK của bảng đích nếu không ghi cột.
- N là NUMBER(19,0), I là NUMBER(10,0), B là NUMBER(1,0) chỉ nhận 0 hoặc 1, Vn là VARCHAR2(n CHAR), T là TIMESTAMP(6) WITH TIME ZONE, H là RAW(32), J là CLOB chứa JSON đã lọc. Dấu ? chỉ cột cho phép NULL. Các cột còn lại bắt buộc. Ngày giờ lưu theo UTC, hiển thị theo múi giờ nhà máy.
- Nhóm **M** gồm CREATED_AT T, CREATED_BY N? → USER, UPDATED_AT T, UPDATED_BY N? → USER, ROW_VERSION N mặc định 1. Chỉ bootstrap hoặc tác vụ hệ thống mới được khuyết actor và phải nêu nguồn trong audit. Tăng ROW_VERSION khi sửa cấu hình. Các bảng sự kiện chỉ thêm mới.
- FK mặc định chặn xóa bản ghi cha. Khóa nghiệp vụ đã phát sinh lịch sử không tái sử dụng. Chuẩn hóa mã đăng nhập bằng loại khoảng trắng hai đầu, giới hạn chữ Latin ASCII, số, dấu chấm, gạch dưới và gạch nối, chuyển thành chữ hoa. Tên hiển thị giữ nguyên Unicode. Oracle coi chuỗi rỗng là NULL, nên kiểm tra cả chuỗi toàn khoảng trắng.

### 1.3. Danh tính và phiên

| Bảng | Cột | Khóa và quy tắc |
|---|---|---|
| USER | USER_ID N, FULL_NAME V200, EMAIL V254?, DEPT_CODE V50?, STATUS V16, EXPIRE_AT T?, SECURITY_VERSION N, LAST_LOGIN_AT T?, M | PK USER_ID. STATUS thuộc PENDING, ACTIVE, LOCKED, DISABLED. SECURITY_VERSION bắt đầu từ 1. EXPIRED tính từ EXPIRE_AT |
| LOGIN_ID | LOGIN_KEY V64, USER_ID N → USER, KIND V16, DISPLAY_VALUE V64 | PK LOGIN_KEY. UQ (USER_ID, KIND). KIND thuộc USERNAME, EMPLOYEE_NO. Mỗi user có một USERNAME, tối đa một mã nhân viên. Dùng chung không gian tên để tránh đăng nhập nhầm |
| CREDENTIAL | USER_ID N → USER, PASSWORD_HASH V512?, CHANGED_AT T?, MUST_CHANGE B, FAILED_COUNT I, LAST_FAILED_AT T?, LOCKED_UNTIL T?, ROW_VERSION N | PK USER_ID. FAILED_COUNT ≥ 0. Chỉ thiếu hash khi chờ kích hoạt hoặc bị vô hiệu hóa. Khóa tạm độc lập với LOCKED do Admin |
| SESSION | SESSION_ID N, TOKEN_HASH H, USER_ID N → USER, SECURITY_VERSION N, KIND V16, CREATED_AT T, LAST_ACTIVITY T, EXPIRE_AT T, REVOKED_AT T?, REVOKED_BY N? → USER, REASON V100?, IP_ADDRESS V45?, USER_AGENT V512?, DEVICE_ID V100? | PK SESSION_ID, UQ TOKEN_HASH. KIND thuộc FULL, CHANGE_ONLY. CREATED_AT ≤ LAST_ACTIVITY < EXPIRE_AT. Có REVOKED_AT thì cần REASON |
| PASSWORD_RESET | RESET_ID N, USER_ID N → USER, TOKEN_HASH H, PURPOSE V16, ISSUED_AT T, EXPIRE_AT T, USED_AT T?, REVOKED_AT T?, ISSUED_BY N? → USER | PK RESET_ID, UQ TOKEN_HASH. PURPOSE thuộc ACTIVATE, RESET. Hạn sau thời điểm cấp. Không được vừa dùng vừa thu hồi |

### 1.4. Phân quyền và điều hướng

| Bảng | Cột | Khóa và quy tắc |
|---|---|---|
| ROLE | ROLE_ID N, ROLE_CODE V64, ROLE_NAME V150, DESCRIPTION V500?, IS_ACTIVE B, IS_PROTECTED B, M | PK ROLE_ID, UQ ROLE_CODE. Mã bất biến. Vai trò bảo vệ chỉ quản trị qua quy trình đặc biệt |
| PERMISSION | PERMISSION_ID N, PERMISSION_CODE V120, LABEL V150, MODULE_CODE V40, IS_ACTIVE B, IS_SENSITIVE B | PK PERMISSION_ID, UQ PERMISSION_CODE. Danh mục do bản phát hành quản lý |
| ROLE_PERMISSION | ROLE_ID N → ROLE, PERMISSION_ID N → PERMISSION, GRANTED_AT T, GRANTED_BY N? → USER | PK (ROLE_ID, PERMISSION_ID). Gỡ liên kết lưu lịch sử trong audit |
| SCOPE | SCOPE_ID N, PARENT_ID N? → SCOPE, SCOPE_TYPE V16, SCOPE_CODE V64, SCOPE_NAME V150, IS_ACTIVE B, M | PK SCOPE_ID, UQ (PARENT_ID, SCOPE_CODE). CK cha khác chính nó. Chỉ GLOBAL có cha NULL. Chỉ mục duy nhất có điều kiện cho tối đa một gốc |
| USER_ROLE | GRANT_ID N, USER_ID N → USER, ROLE_ID N → ROLE, SCOPE_ID N → SCOPE, VALID_FROM T, VALID_TO T?, GRANTED_AT T, GRANTED_BY N? → USER, GRANT_REASON V500, REVOKED_AT T?, REVOKED_BY N? → USER, REVOKE_REASON V500? | PK GRANT_ID, UQ (USER_ID, ROLE_ID, SCOPE_ID, VALID_FROM). VALID_TO nếu có phải lớn hơn VALID_FROM. Thu hồi phải có lý do |
| MENU | MENU_ID N, PARENT_ID N? → MENU, MENU_CODE V64, LABEL_KEY V120, ROUTE_NAME V150?, ICON_KEY V64?, SORT_ORDER I, IS_ACTIVE B, M | PK MENU_ID, UQ MENU_CODE. Nhóm không có route. Lá phải dùng route Django đã đăng ký |
| MENU_PERMISSION | MENU_ID N → MENU, PERMISSION_ID N → PERMISSION | PK (MENU_ID, PERMISSION_ID). Lá hiển thị khi có ít nhất một quyền tương ứng còn hiệu lực |
| AUTHZ_VERSION | SINGLETON_ID I, VERSION_NO N, UPDATED_AT T | PK SINGLETON_ID, CK bằng 1. Chỉ một dòng bắt buộc. Thiếu dòng thì từ chối thao tác được bảo vệ |

**Ràng buộc liên bảng.** Service kiểm tra khi ghi trong giao dịch và công cụ triển khai kiểm tra sau seed. Cây chỉ có một đường GLOBAL → FACTORY → WORKSHOP → LINE → STATION. Không chu trình, không nhánh mồ côi. Chặn di chuyển nhánh đang được gán quyền trong MVP. Vô hiệu hóa tổ tiên làm mất hiệu lực toàn nhánh. Khoảng hiệu lực dạng [từ, đến), bỏ trống ngày kết thúc nghĩa là vô thời hạn. Khóa dòng USER đích trước khi kiểm tra khoảng giao nhau cho cùng bộ user, role, scope. Hai khoảng nối tiếp được phép. UQ riêng lẻ không đủ để ngăn giao nhau.

### 1.5. Nhật ký, cấu hình và vận hành

| Bảng | Cột | Khóa và quy tắc |
|---|---|---|
| LOGIN_LOG | EVENT_ID N, USER_ID N? → USER, REQUEST_ID V64, EVENT_TYPE V32, RESULT_CODE V40, AT_TIME T, IP_ADDRESS V45?, DEVICE_ID V100? | PK EVENT_ID. USER_ID có thể rỗng khi không tìm thấy tài khoản. Không lưu thông tin xác thực |
| OPERATION | OPERATION_ID V64, ACTOR_ID N? → USER, SOURCE V20, ACTION_CODE V120, TARGET_KEY V128, RECORDED_AT T, REQUEST_ID V64 | PK OPERATION_ID. Một mã duy nhất cho một lần ghi logic. SOURCE thuộc WEB, SYSTEM, DEPLOY. Với WEB phải có actor |
| AUDIT_LOG | AUDIT_ID N, OPERATION_ID V64 → OPERATION, ENTITY_TYPE V50, ENTITY_KEY V128, SCOPE_ID N? → SCOPE, BEFORE_DATA J?, AFTER_DATA J?, REASON V500?, AT_TIME T | PK AUDIT_ID. Một thao tác có nhiều thay đổi. Chỉ ghi các trường thuộc danh sách cho phép |
| SECURITY_POLICY | POLICY_ID I, IDLE_MIN I, ADMIN_IDLE_MIN I, ABSOLUTE_MIN I, FAILURE_LIMIT I, LOCK_MIN I, RESET_MIN I, TOUCH_SEC I, M | PK POLICY_ID, CK bằng 1. Tham số dương, idle không vượt hạn tuyệt đối, nhịp cập nhật nhỏ hơn idle ngắn nhất |
| SCHEMA_VERSION | VERSION_CODE V50, ATTEMPT_NO I, SCRIPT_NAME V200, CHECKSUM V64, STATUS V16, STARTED_AT T, ENDED_AT T?, EXECUTOR V128, ERROR_CODE V50? | PK (VERSION_CODE, ATTEMPT_NO). STATUS thuộc RUNNING, APPLIED, FAILED. Tối đa một lần APPLIED mỗi version |

### 1.6. Chỉ mục và vòng đời dữ liệu

| Bảng | Thứ tự cột đề xuất ngoài PK/UQ | Mục đích |
|---|---|---|
| USER | STATUS, USER_ID | Phân trang ổn định theo trạng thái |
| SESSION | USER_ID, REVOKED_AT, EXPIRE_AT và chỉ mục riêng EXPIRE_AT | Thu hồi hàng loạt và dọn phiên |
| PASSWORD_RESET | USER_ID, EXPIRE_AT | Thu hồi mã cũ trước khi cấp lại |
| USER_ROLE | USER_ID, REVOKED_AT, VALID_FROM và hai chỉ mục bắt đầu bằng ROLE_ID, SCOPE_ID | Tính quyền và xem tác động khi thay đổi |
| ROLE_PERMISSION, MENU_PERMISSION | PERMISSION_ID ở đầu mỗi chỉ mục đảo | Tra ngược quyền |
| MENU | PARENT_ID, SORT_ORDER, MENU_ID | Hiển thị cây ổn định |
| LOGIN_LOG | USER_ID, AT_TIME và chỉ mục riêng AT_TIME | Lịch sử cá nhân và tra cứu theo kỳ |
| OPERATION | ACTOR_ID, RECORDED_AT và REQUEST_ID | Đối soát người thao tác và request |
| AUDIT_LOG | OPERATION_ID và (ENTITY_TYPE, ENTITY_KEY, AT_TIME) | Truy vết giao dịch và đối tượng |

Đánh giá execution plan với dữ liệu gần thực tế trước khi chốt index. Không nhân đôi index đã được PK/UQ bao phủ. Phân quyền đọc nhật ký riêng, chặn UPDATE và DELETE thông thường trên log. Dọn phiên, lưu trữ log và xóa dữ liệu cá nhân theo kỳ hạn được nhà máy duyệt. Không xóa OPERATION khi còn cần đối soát hoặc còn audit tham chiếu.

### 1.7. Triển khai dữ liệu ban đầu

1. DBA cấp schema sở hữu, tài khoản triển khai và tài khoản runtime tối thiểu. Runtime không có DDL. Dùng alias triển khai riêng, không cấp thông tin đăng nhập triển khai cho Web.
2. Tạo SCHEMA_VERSION trước, kiểm tra phiên bản Oracle, charset Unicode, múi giờ và quyền. Chỉ một tiến trình triển khai tại một thời điểm.
3. Áp dụng lần lượt bảng, FK, CK, index và seed theo từng mốc của [roadmap](#qa). Lưu checksum từng script đã duyệt. Dừng nếu bản đã áp dụng bị thay đổi hoặc còn lần RUNNING chưa đối soát.
4. Seed policy và phiên bản quyền ở 04A, GLOBAL, danh mục permission, vai trò quản trị bảo vệ và vai trò chỉ xem ở 10. Seed menu ở 04B. Không tạo mật khẩu mặc định. Tại TASK-09, khởi tạo quản trị đầu tiên bằng quy trình một lần có audit, chuyển mã kích hoạt qua kênh riêng đã xác minh, xác minh A1 và A2 theo quy trình được duyệt rồi đóng bootstrap.
5. Kiểm tra khóa sau mỗi đợt triển khai, gốc sau 10, quản trị viên hoạt động sau 09 và route menu sau 12B. Oracle DDL có thể commit ngầm. Nếu lỗi giữa chừng, so sánh metadata với danh sách bước, sửa tiến bằng bản đã duyệt hoặc phục hồi bản sao theo kế hoạch DBA. Không chạy lại mù quáng. Xem [Oracle transaction processing](https://docs.oracle.com/en/database/oracle/oracle-database/19/lnpls/transaction-processing-and-control.html).

<a id="security"></a>
## 2. Xác thực, phiên và phân quyền

### 2.1. Đăng nhập và khôi phục tài khoản

1. Chỉ nhận thông tin xác thực qua HTTPS và POST có CSRF. Giới hạn tần suất tại reverse proxy theo nguồn truy cập, kết hợp bộ đếm theo tài khoản ở Oracle. Không tin IP chuyển tiếp từ proxy chưa khai báo.
2. Chuẩn hóa mã đăng nhập, tìm LOGIN_ID và đọc snapshot USER, CREDENTIAL. Trả connection trước khi kiểm tra hash bằng Django. Với mã không tồn tại, thực hiện kiểm tra hash giả tương đương. Trả cùng thông báo “Không thể đăng nhập với thông tin đã nhập” cho sai mật khẩu, bị khóa hoặc không tồn tại.
3. Mở giao dịch ngắn, khóa USER rồi CREDENTIAL, kiểm tra lại phiên bản, trạng thái và thời hạn bằng giờ Oracle. Nếu mật khẩu đã đổi trong lúc kiểm tra, hủy kết quả cũ. Xử lý thất bại bằng cập nhật bộ đếm và LOGIN_LOG rồi commit trước khi trả lỗi nghiệp vụ. Không để ngoại lệ HTTP làm rollback bộ đếm.
4. Thành công khi tài khoản ACTIVE, chưa hết hạn, không khóa tạm. Đặt lại bộ đếm, tạo SESSION, cập nhật LAST_LOGIN_AT, ghi LOGIN_LOG cùng giao dịch. Nếu MUST_CHANGE thì phiên CHANGE_ONLY chỉ được đổi mật khẩu hoặc logout. Không cấp phiên FULL qua đường dẫn trực tiếp.
5. Sau khi xác nhận commit mới đặt cookie và xoay CSRF token chủ động trong luồng B2. Không tái sử dụng token trước đăng nhập. Nếu client không nhận phản hồi, lần đăng nhập sau tạo phiên mới theo chính sách, không phát lại token cũ từ DB.

**Kích hoạt và reset.** Cấp mã ngẫu nhiên một lần, lưu hash, ràng buộc user, mục đích và hạn. Thu hồi mã cũ trong giao dịch cấp mới. Thông báo cho người yêu cầu giống nhau dù tài khoản tồn tại hay không. Giao mã qua kênh xác minh độc lập. Khi chưa có kênh được duyệt, tắt tự phục hồi. Không cho Admin xem hoặc đặt mật khẩu lâu dài của nhân viên. Không đưa mã vào URL hoặc log.

**Đổi mật khẩu.** Yêu cầu mật khẩu hiện tại hoặc mã một lần hợp lệ. Kiểm tra chính sách và hash qua Django ngoài lúc giữ khóa. Khi ghi, xác minh lại phiên bản, khóa mã trước khi tiêu thụ, cập nhật hash, tăng SECURITY_VERSION, thu hồi toàn bộ phiên và mã còn lại, ghi audit đã lọc. Chỉ kích hoạt PENDING qua ACTIVATE. Reset không mở khóa hành chính. Yêu cầu đăng nhập lại. Xem [Django password management](https://docs.djangoproject.com/en/5.2/topics/auth/passwords/) và [CSRF](https://docs.djangoproject.com/en/5.2/ref/csrf/).

### 2.2. Vòng đời phiên Web

| Sự kiện | Quyết định máy chủ | Trải nghiệm người dùng |
|---|---|---|
| Đăng nhập | Token ngẫu nhiên 256 bit từ nguồn an toàn. Chỉ lưu hash. Cookie Secure, HttpOnly, SameSite=Lax, Path=/, không Domain | Về màn hình hợp lệ trong ứng dụng, chặn URL chuyển hướng bên ngoài |
| Request bảo vệ | Join SESSION, USER, policy, phiên bản quyền. Kiểm tra thu hồi, SECURITY_VERSION, hạn tuyệt đối, idle và trạng thái | HTML chuyển về đăng nhập nếu hết phiên, API trả 401 |
| Hoạt động | Chỉ cập nhật LAST_ACTIVITY khi qua ngưỡng, chưa hết phiên và mốc mới lớn hơn cũ. Poll tự động không kéo dài phiên | Idle có thể kết thúc sớm tối đa một nhịp cập nhật. Hiển thị cảnh báo trước hạn |
| Đổi Role | Dùng quyền hiện hành ở request tiếp theo. Khi nâng thành quản trị nhạy cảm, thu hồi phiên bị ảnh hưởng và buộc xác thực lại | Tab cũ không tiếp tục thao tác với quyền cũ |
| Logout hoặc đổi Operator | POST có CSRF, thu hồi phiên cũ trên server, xóa cookie, dọn dữ liệu màn hình. Trang riêng tư dùng Cache-Control no-store | Trở về đăng nhập, không kế thừa dữ liệu người trước |
| Khóa hành chính hoặc vô hiệu hóa | Tăng SECURITY_VERSION, thu hồi tất cả phiên và mã reset trong cùng giao dịch | Mở khóa sau này không khôi phục phiên cũ |
| Oracle không khả dụng | Từ chối truy cập, trả 503. Khi logout, xóa cookie cục bộ và báo chưa xác nhận thu hồi server | Không hiển thị dữ liệu cache hoặc báo logout toàn hệ thống thành công |

**Giá trị đề xuất để thử nghiệm.** Idle Admin 30 phút, User 60 phút, hạn tuyệt đối 8 giờ, nhịp cập nhật 60 giây, 5 lần sai liên tiếp khóa tạm 15 phút, mã kích hoạt/reset 15 phút. Sau khi hết khóa tạm bắt đầu cửa sổ đếm mới. Ưu tiên thời hạn ngắn hơn nếu có nhiều vai trò. Cần kiểm chứng trên trạm đổi ca. Tham khảo [OWASP Session Management](https://cheatsheetseries.owasp.org/cheatsheets/Session_Management_Cheat_Sheet.html).

### 2.3. Quy tắc ra quyết định

**Mặc định từ chối.** Máy chủ xác định hành động từ endpoint và scope thật từ đối tượng trong Oracle. Chỉ chấp nhận nếu tồn tại **cùng một dòng gán vai trò** thỏa mãn tất cả điều kiện sau.

1. User và phiên hợp lệ. Role, Permission, Scope và mọi tổ tiên đều hoạt động.
2. Dòng gán chưa thu hồi, VALID_FROM ≤ giờ hiện tại và VALID_TO rỗng hoặc lớn hơn giờ hiện tại.
3. Chính Role trên dòng đó có Permission yêu cầu. Chính Scope trên dòng đó bằng hoặc là tổ tiên của phạm vi đối tượng.
4. Quy tắc nghiệp vụ bổ sung được thỏa mãn, ví dụ người tạo không được phê duyệt thay đổi của chính mình khi chức năng có quy định này.

Không ghép tập quyền và tập phạm vi độc lập. Quyền cha truyền xuống con, quyền con không truyền lên cha hoặc ngang sang nhánh khác. Dùng thời gian Oracle kể cả khi phiên bản quyền không đổi. Không có cơ chế DENY riêng trong Phase 1.

| Tình huống NV01 | Kết quả mong đợi |
|---|---|
| Xem báo cáo chung | Chỉ dữ liệu L01 và L02, cả số dòng và tổng cộng |
| Gửi yêu cầu sửa bản ghi L02 nhưng ghi L01 trong form | Từ chối vì bản ghi thực thuộc L02 |
| Sửa một trạm thuộc L01 | Cho phép nếu nghiệp vụ hợp lệ |
| Sửa toàn bộ VN01 | Từ chối vì quyền L01 không bao phủ nhà máy |
| Hết hạn Engineer đúng 14 giờ | Từ 14 giờ mất quyền sửa dù tab đã mở trước đó |
| Chọn 20 bản ghi, một bản ghi nằm ngoài phạm vi | Hủy toàn bộ thao tác ghi và ghi sự kiện từ chối |

**Phạm vi quản trị tài khoản.** User là danh tính dùng chung nhiều nhà máy. Trong MVP, tạo, sửa danh tính, reset, mở khóa, vô hiệu hóa, xem toàn bộ phiên và thay đổi Role dùng chung đòi quyền tương ứng tại GLOBAL. Quản trị địa phương chỉ thấy mã và tên cần thiết cho các phân công trong phạm vi. Muốn cấp phân công đầu tiên cho người chưa thuộc phạm vi phải qua quản trị GLOBAL. Không dùng DEPT_CODE để suy ra quyền.

**Ủy quyền.** Người cấp cần SYSTEM.USER.ASSIGN_ROLE ở phạm vi đích và sở hữu từng quyền sẽ cấp tại cùng phạm vi, với thời hạn bao phủ toàn bộ thời gian đề nghị. Không cho phép tự cấp, tự mở rộng thời hạn, cấp Role bảo vệ qua giao diện thường hoặc tự sửa Role mình hưởng. Quyền sửa nội dung Role dùng chung yêu cầu GLOBAL và kiểm tra mọi quyền được thêm. Không được làm mất quản trị viên bảo vệ cuối cùng đang hoạt động, có quyền GLOBAL và không có hạn kết thúc. Tuần tự hóa thay đổi này bằng khóa AUTHZ_VERSION trước khi đếm lại. Duy trì ít nhất hai quản trị viên độc lập khi vận hành.

### 2.4. Danh mục quyền khởi đầu

Mỗi hành động trong cột phải ghép với tiền tố bằng dấu chấm. Ví dụ SYSTEM.USER.RESET_PASSWORD. Xem chi tiết, tải file, cập nhật và thu hồi phiên đều cần kiểm tra riêng.

| Tiền tố | Hành động | Giới hạn |
|---|---|---|
| SYSTEM.USER | VIEW, CREATE, UPDATE, DISABLE, UNLOCK, RESET_PASSWORD, ASSIGN_ROLE, REVOKE_ROLE | Thao tác trên danh tính toàn cục cần GLOBAL |
| SYSTEM.ROLE | VIEW, CREATE, UPDATE, DISABLE, GRANT_PERMISSION | Sửa cấu hình dùng chung cần GLOBAL |
| SYSTEM.SCOPE | VIEW, CREATE, UPDATE, DISABLE | Thay đổi cây cần GLOBAL |
| SYSTEM.MENU | VIEW, UPDATE | Cấu hình dùng chung |
| SYSTEM.SESSION | VIEW, REVOKE | Quản trị phiên người khác cần GLOBAL |
| SYSTEM.AUDIT | VIEW, EXPORT | MVP chỉ cấp GLOBAL vì log có thể chứa nhiều phạm vi |
| SYSTEM.DATABASE | MONITOR | Chỉ thông tin vận hành đã lọc |
| TEST.RESULT, TEST.LIMIT | VIEW cho RESULT, UPDATE cho LIMIT | Dữ liệu kiểm thử phạm vi, không seed quyền sản xuất thật |

Người dùng tự xem hồ sơ, đổi mật khẩu và logout theo danh tính từ phiên. Không nhận USER_ID tùy ý cho các chức năng tự phục vụ. Xem [OWASP Authorization](https://cheatsheetseries.owasp.org/cheatsheets/Authorization_Cheat_Sheet.html).

<a id="ui"></a>
## 3. Màn hình và luồng quản trị

### 3.1. Bố cục chung

Thanh trên hiển thị nhà máy đang chọn, người đăng nhập và nút đổi người vận hành. Sidebar nhóm theo Hệ thống, Giám sát và Tài khoản. Vùng nội dung gồm breadcrumb, tiêu đề, hành động chính, bộ lọc, bảng và phân trang từ server. Bộ chọn nhà máy chỉ thu hẹp dữ liệu đã được phép. Trạng thái dùng chữ và biểu tượng kèm màu. Hỗ trợ bàn phím, focus khi mở và đóng hộp thoại, lỗi ngay dưới trường nhập.

| Mã | Màn hình | Nội dung và thao tác chính |
|---|---|---|
| UI01 | Đăng nhập | Mã đăng nhập, mật khẩu, hiện/ẩn mật khẩu, kích hoạt, đổi bắt buộc. Không gợi ý tài khoản tồn tại |
| UI02 | Người dùng | Tìm mã, họ tên, lọc trạng thái, Role, Scope. Cột mã NV, username, họ tên, trạng thái, lần đăng nhập cuối. Mặc định 25 dòng. Tổng số theo bộ lọc được phép |
| UI03 | Chi tiết User | Tab Hồ sơ, Bảo mật, Phân công, Lịch sử. Chỉ hiện tab đủ quyền. Trạng thái hết hạn và khóa tạm có thời điểm cụ thể |
| UI04 | Role và ma trận quyền | Cột trái danh sách Role. Cột phải nhóm Module → Chức năng → Hành động. Có tìm kiếm, đếm quyền đã chọn và xem thay đổi trước lưu |
| UI05 | Phân công | Chọn User, Role, một nhánh Scope, thời gian, lý do. Xem trước quyền kế thừa, nhánh bị ảnh hưởng và phạm vi không được phép |
| UI06 | Quyền hiệu lực | Chọn User, thời điểm hiện tại, đối tượng và hành động. Hiện cho phép/từ chối, Role nguồn, đường dẫn Scope, thời hạn. Giới hạn thông tin theo quyền người xem |
| UI07 | Cây tổ chức | Cây bên trái, mã, tên, cha, trạng thái và số phân công bị ảnh hưởng bên phải. Chặn chuyển nhánh đang có quyền |
| UI08 | Menu | Cây menu, thứ tự, route có sẵn, permission, xem trước theo vai trò. Ẩn nhóm rỗng, không nhận HTML hoặc URL tự do |
| UI09 | Phiên hoạt động | Người dùng, thiết bị, giờ vào, hoạt động gần nhất, hạn phiên, thu hồi một hoặc tất cả. Không hiển thị token hay hash |
| UI10 | Lịch sử | Hai tab đăng nhập và thay đổi. Lọc thời gian, actor, action, đối tượng, request ID. So sánh trước/sau đã ẩn dữ liệu nhạy cảm |
| UI11 | Giám sát Oracle | Alias an toàn, tình trạng, thời gian ping, busy/opened/maximum theo worker, thời điểm đo. Không hiển thị DSN hoặc lỗi driver nguyên văn |
| UI12 | Tài khoản của tôi | Hồ sơ chỉ đọc, đổi mật khẩu, lịch sử cá nhân và đăng xuất. Phiên CHANGE_ONLY chỉ mở đổi mật khẩu và logout |

### 3.2. Ba luồng cần duyệt trước khi lập trình

**A. Thêm nhân viên.** UI02 → Thêm User → nhập họ tên, username, mã NV tùy chọn, phòng ban, hạn tài khoản → chọn phân công ban đầu nếu có quyền → xem tóm tắt → lưu PENDING → cấp mã kích hoạt theo kênh riêng. Username bắt buộc, tối đa 64 ký tự. Nếu trùng mã sau chuẩn hóa, giữ form và đánh dấu trường lỗi. Nếu gán quyền thất bại thì không còn tài khoản tạo dở.

**B. Thay đổi Role.** UI04 → chọn Role → chỉnh các ô → Xem thay đổi → hiển thị quyền thêm/gỡ và số người chịu tác động → nhập lý do → xác nhận. Checkbox nhóm thể hiện trạng thái chọn một phần. Không tự cấp các quyền nhạy cảm đang bị ẩn bởi bộ lọc. Không cho lưu khi quyền phụ thuộc chưa đủ, ví dụ cấp sửa mà thiếu quyền xem cần thiết. Khi phát hiện ROW_VERSION cũ, trả 409, hiển thị khác biệt và yêu cầu tải lại trước khi lưu.

**C. Cấp quyền thay ca.** UI03 → Phân công → chọn Line Leader, VN01/L03, từ 08 giờ đến 16 giờ theo múi giờ nhà máy → nhập lý do → xem trước → lưu → UI06 kiểm tra quyền. Tại 16 giờ quyền tự hết. Thu hồi sớm yêu cầu lý do, giữ lịch sử cũ. Nếu còn Role khác cấp cùng quyền, nêu rõ quyền vẫn còn và nguồn cấp.

### 3.3. Trạng thái và lỗi chung

- Đang lưu thì khóa nút gửi, giữ nguyên mã thao tác khi đối soát. Không tự gửi lại thao tác ghi sau timeout.
- Không có dữ liệu thì cung cấp nút xóa lọc. Thiếu quyền chức năng trả 403. Đối tượng ngoài phạm vi trả 404 nhất quán với đối tượng không tồn tại.
- Form sai trả lỗi từng trường, không điền lại mật khẩu. Khi hết phiên, yêu cầu đăng nhập lại và không tự phát lại POST.
- Khi chưa rõ commit, hiện “Chưa xác nhận được kết quả. Vui lòng kiểm tra trạng thái giao dịch” kèm mã tham chiếu an toàn. Chỉ hiển thị kết quả đối soát cho người có quyền.
- Export kiểm tra quyền riêng và cùng điều kiện lọc với bảng. Giới hạn khoảng ngày, loại bỏ trường nhạy cảm, ngăn công thức nguy hiểm trong file bảng tính, ghi audit có người xuất và bộ lọc đã lọc.

<a id="contract"></a>
## 4. Quy chuẩn Service, Repository và Python_OracleDbHelper

### 4.1. Ranh giới trách nhiệm

| Thành phần | Đầu vào và đầu ra | Quy tắc |
|---|---|---|
| Middleware | Request → request ID, phiên, MES User Context | Chỉ route công khai đã khai báo mới được bỏ xác thực. Không gọi Django Auth mặc định |
| View và Form | HTTP → yêu cầu nghiệp vụ → HTML hoặc JSON | Kiểm tra định dạng, CSRF và quyền chức năng. Không tự mở transaction hoặc chứa SQL |
| Service | Actor lấy từ phiên, dữ liệu đã kiểm tra, operation ID → kết quả nghiệp vụ | Xác định scope thật, kiểm tra quyền, điều phối transaction, quyết định audit |
| Repository | Session hoặc transaction được truyền vào, tham số có kiểu → DTO hoặc số dòng | Chứa SQL hoặc tên routine cố định. Không quyết định commit, không mở giao dịch lồng |
| DTO | Dữ liệu tối thiểu đúng mục đích | Tách hồ sơ hiển thị khỏi dữ liệu xác thực. Không trả hash, token hoặc cursor cho View |
| Database Provider | Cấu hình runtime → Helper theo process | Quản lý open, close, alias, timeout và health. Không chứa nghiệp vụ |
| Oracle | Ràng buộc, khóa, dữ liệu | Thực thi toàn bộ thay đổi liên quan trên một kết nối của alias MES |

**MES User Context** có user ID, session ID nội bộ, ngôn ngữ, phiên bản bảo mật, phiên bản quyền, các dòng Role–Scope–thời hạn và mã request. Chỉ sống trong một request. Tránh dùng biến dùng chung giữa người dùng. Phase 1 không cache quyền xuyên request. Tránh truy vấn cho từng nút. Nếu bổ sung cache, khóa cache phải gồm user, phiên bản quyền và giới hạn thời gian hiệu lực gần nhất, kể cả mốc bắt đầu trong tương lai.

### 4.2. Hợp đồng cho các nghiệp vụ

| Service | Repository tham gia | Kết quả và điều kiện bắt buộc |
|---|---|---|
| Authentication | LoginIdentity, Credential, User, Session, LoginLog | Một kết quả xác thực. Truy vấn không có dòng là tình huống nghiệp vụ. Lỗi Oracle không được tính thành sai mật khẩu |
| Session | Session, User, Policy | Trả Context tối thiểu hoặc hết phiên. Thu hồi lặp lại không phục hồi phiên |
| User | User, LoginIdentity, Credential, Grant, Operation, Audit | Tạo trả USER_ID. Sửa yêu cầu ROW_VERSION. Không cập nhật được dòng dự kiến thì kiểm tra lại xung đột |
| Authorization | Role, Permission, Grant, Scope | Kết luận quyền và phạm vi được phép. Từ chối khi thiếu ánh xạ hoặc scope không hợp lệ |
| Role và Grant | Role, RolePermission, Grant, AuthzVersion, Operation, Audit | Kiểm tra quyền cấp, khoảng hiệu lực, quản trị cuối cùng và phiên bản. Ghi thay đổi cùng audit |
| Menu | Menu, MenuPermission, Authorization | Trả cây đã lọc. Route vẫn kiểm tra quyền khi gọi trực tiếp |
| Audit | LoginLog, Operation, Audit | Tìm theo thời gian và mã liên kết. Không trả dữ liệu ngoài phạm vi hoặc bind values |
| Monitoring | Database Provider | Trạng thái theo alias và process. Health check không thay thế kiểm tra schema và quyền runtime |

### 4.3. Chọn API Helper

Căn cứ bản [API Contract của Python_OracleDbHelper](https://github.com/DoManh2404/Python_OracleDbHelper/blob/69afa20d8a0b29198c22260b52c7d63b5b19e644/docs/API_CONTRACT.md) và [kiến trúc pool](https://github.com/DoManh2404/Python_OracleDbHelper/blob/69afa20d8a0b29198c22260b52c7d63b5b19e644/docs/ARCHITECTURE.md). Bản tham chiếu 0.2.0, commit 69afa20 (mốc ban đầu 8987302).

| Nhu cầu | API và cách sử dụng |
|---|---|
| Khởi động, dừng | Mỗi worker sau khi tạo process sở hữu một Helper. Mở pool khi khởi động worker, dừng nhận request và đóng có timeout khi shutdown. Không mở lúc import hoặc trước fork |
| Đọc một hoặc nhiều bảng | session, query, scalar. Chọn cột cụ thể và alias duy nhất. Phân biệt không có dòng với SQL NULL. Không giả định nhiều SELECT tự có cùng snapshot |
| Ghi nghiệp vụ | transaction, execute, execute_many. Dùng cùng tx cho đọc kiểm tra và ghi. Batch cấp quyền phải toàn vẹn, không bật chế độ chấp nhận một phần |
| Routine Oracle | call_procedure hoặc call_function trong transaction. Kiểm tra mã nghiệp vụ riêng với rowcount. Không dùng routine tự commit hoặc autonomous cho ghi cần rollback cùng nhau |
| Báo cáo | stream hoặc query_iterator. Tiêu thụ REF CURSOR trong transaction trên thread đã mở. Không trả iterator sống ra ngoài scope. Với báo cáo dài, tạo file tạm bảo vệ rồi đóng kết nối trước khi tải |
| Vận hành | health_check, pool_stats, correlation_id. Dùng mã không chứa PII. Phân biệt pool bận với DB unreachable |

Truyền giá trị bằng bind. Tên cột, thứ tự sắp xếp và tên routine phải lấy từ danh sách cố định. Dùng cùng điều kiện phạm vi cho danh sách, đếm, tổng và export. Không truyền trực tiếp danh sách scope do trình duyệt cung cấp vào truy vấn. Giữ kiểu Decimal và datetime có múi giờ khi ánh xạ DTO.

### 4.4. Giao dịch mẫu — cấp Role có thời hạn

1. Xác thực actor từ phiên, kiểm tra định dạng và tạo mã thao tác duy nhất cho lần xác nhận. Tách REQUEST_ID theo từng HTTP request khỏi OPERATION_ID giữ nguyên khi đối soát.
2. Service mở một transaction MES. Với thay đổi quyền, khóa AUTHZ_VERSION trước, sau đó khóa USER liên quan theo USER_ID tăng dần, rồi Role, phân công và phiên liên quan theo thứ tự cố định. Giữ khóa ngắn, không chờ người dùng xác nhận khi đang giữ khóa.
3. Đọc lại quyền của actor trên cùng tx, kiểm tra phạm vi, thời hạn và trạng thái người nhận. Nếu trùng operation ID, so khớp actor, hành động và đích. Không coi thao tác khác có cùng mã là thành công. Xem dữ liệu audit đã ghi để xác minh chi tiết.
4. Ghi OPERATION, USER_ROLE, tăng AUTHZ_VERSION, ghi AUDIT_LOG. Với quyền nhạy cảm, thu hồi các phiên cần xác thực lại. Mọi Repository nhận chính tx ban đầu. Helper mở transaction lồng sẽ mượn kết nối độc lập, nên không dùng để ghép nghiệp vụ.
5. Thoát thành công để commit một lần. Khi routine trả mã từ chối sau khi đã ghi, Service phải làm giao dịch thất bại để rollback. Không nuốt lỗi driver. Sự kiện từ chối cần lưu riêng chỉ ghi sau khi giao dịch chính kết thúc, với OPERATION và AUDIT_LOG riêng, không ghi là thay đổi thành công.
6. Với thao tác nhạy cảm đồng thời thu hồi quyền, dùng cùng thứ tự khóa và kiểm tra lại quyền trước ghi. Nếu thu hồi đã commit trước khi kiểm tra, thao tác phải thất bại. Nếu thao tác đã hoàn tất trước, audit thể hiện đúng thứ tự. Không dùng khóa phiên bản chung cho mọi request đọc.

### 4.5. Lỗi và đối soát

| Tình huống | Phản hồi | Quy tắc tiếp theo |
|---|---|---|
| Trùng khóa nghiệp vụ đã xác định | 409 | Hiển thị lỗi trường phù hợp. Không biến mọi IntegrityError thành trùng username |
| PoolTimeoutError hoặc Oracle không sẵn sàng | 503 | Giữ quyền ở trạng thái từ chối, đo thời gian mượn kết nối, không ghi nhận sai mật khẩu |
| CallTimeoutError | Thông báo quá thời gian | Xác định giai đoạn và kết quả giao dịch, không tự gửi lại lệnh ghi |
| Rollback đã xác nhận | Báo thao tác chưa lưu | Sửa nguyên nhân trước yêu cầu mới. Không còn thay đổi dở dang |
| CommitOutcomeUnknownError | Chưa xác định, trả mã đối soát | Dùng session mới đọc OPERATION và audit theo khóa nghiệp vụ. Có bản ghi khớp thì xác nhận. Chưa tìm thấy ngay không đủ kết luận rollback. Chuyển vận hành xác minh nếu chưa rõ |
| PostCommitCleanupError | Ghi nhận đã lưu nếu kết quả nghiệp vụ thành công | Oracle đã xác nhận commit. Báo lỗi thu hồi connection, không chạy lại DML |
| ThreadOwnershipError | 500 và mã liên hệ | Kiểm tra ranh giới thread, không chuyển session, cursor hay transaction giữa thread |

Đối với login chưa xác định commit, không phát cookie. Kiểm tra LOGIN_LOG theo REQUEST_ID, thu hồi phiên chưa giao được nếu xác định được qua TOKEN_HASH của lần cấp đó. Không lưu raw token để phục vụ đối soát. Với tác vụ đổi mật khẩu hoặc reset, không lưu cả hash mật khẩu trong dữ liệu so sánh.

### 4.6. Vận hành và tải

Tổng mức trần kết nối bằng tổng pool max của mọi alias trên mọi worker và mọi máy, cộng công cụ nền và phần dự phòng khi triển khai song song. Ví dụ 4 worker, một alias, min 2 và max 8 tương ứng 8–32 kết nối cấu hình cho Web. Đây là ví dụ, chưa đo tải. Theo dõi busy, opened, maximum, thời gian acquire và SQL, timeout, p95 request, lỗi commit và số lần thu hồi phiên. Không cộng số liệu worker nếu chưa thu thập đủ. Tránh lưu trạng thái người dùng trong Oracle package hoặc connection dùng lại.

<a id="qa"></a>
## 5. Kế hoạch và nghiệm thu

### 5.1. Dữ liệu thử và cách đọc

Dùng môi trường Oracle kiểm thử được phép, độc lập với sản xuất. Mặc định kiểm thử ngoại tuyến với Repository giả cho logic. Dùng dữ liệu tổng hợp NV01 như ví dụ đầu tài liệu, NV02 là Operator L03, A1 và A2 là hai quản trị GLOBAL, D1 chỉ được phân công trong L01 khi chính sách cho phép. Nếu chọn D10B, mọi phân công của D1 đều bị từ chối. Dùng NV03 để thử tạo User mới. Tạo một trạm ở mỗi line và một nhà máy VN02 ngoài phạm vi. Dùng đồng hồ kiểm thử xác định khi thử biên thời gian. Không đưa mật khẩu, cookie, DSN hoặc dữ liệu nhân viên thật vào bằng chứng.

### 5.2. Roadmap 22 TASK · Ưu tiên User Management

TASK-00 đang mở. Các phần dưới đây **chưa triển khai**. Xem [kế hoạch giao việc](MES_PROPOSAL.md), [chi tiết TASK-13A–H](MES_PROPOSAL.md#task-13) và [ca nghiệm thu U01–U10](MES_PROPOSAL.md#user-demo). Mỗi TASK giữ một mã TC chính. Chỉ đóng 04, 12 và 13 khi hoàn thành mọi phần của TASK tương ứng.

| Mốc | Trình tự và điều kiện hoàn thành |
|---|---|
| M0 · Mẫu User | 00 → 01 → 13A. Duyệt UI02, UI03 và form tạo bằng dữ liệu giả. Nhánh 02 có thể bắt đầu song song với 13A sau 01. |
| M1 · Tích hợp User | 02 → 03 → 04A → 05. Làm song song 06, 07, 08. Sau 08 có thể làm 10. Đợi đủ 06, 07, 08, 10 để làm 09 → 11 → 12A. Khi cả 13A và 12A đạt, làm lần lượt 13B–H và nghiệm thu U01–U10 trên Oracle thử. |
| M2 · Quản trị mở rộng | Ưu tiên 17 sau 13H. Hoàn tất 04B → 12B → 14 → 15 → 16. Làm 18 sau 14 và 17, làm 19 sau 02 và 12B. |
| M3 · Nghiệm thu Phase 1 | 20 → 21. Chạy lại U01–U10, AT01–AT12, đo tải và diễn tập phục hồi trước khi xét phát hành. |

| TASK | Phụ thuộc | Sản phẩm | Ca nghiệm thu chính |
|---|---|---|---|
| 00 | Không có | Phạm vi User, định danh, quyền GLOBAL và điều kiện kết nối Oracle | TC00 — Rà từng đường B2 gồm login, trang lỗi, test, upgrade. Ghi rõ phạm vi offline được duyệt và người phụ trách dữ kiện còn thiếu |
| 01 | 00 | Khung Django đồng bộ và danh sách route công khai | TC01 — Khởi động khi chưa có cấu hình DB. Trang tĩnh không mở pool ngầm, readiness không báo sẵn sàng |
| 13 | 13A sau 01. 13B sau 13A, 12A rồi lần lượt đến 13H | 13A mẫu UI02–03. 13B–H tích hợp UI01–03 và UI12 | TC13 — Duyệt mẫu offline rồi chạy U01–U10. Tạo kèm phân công sai phải rollback. Hai Admin sửa cùng phiên bản thì người lưu sau nhận 409 |
| 02 | 01 | Provider và lifecycle Helper | TC02 — Hai worker tạo hai pool độc lập, đóng worker trả tài nguyên, không mở khi import |
| 03 | 02, phương án DDL đã duyệt | Quản lý phiên bản Oracle | TC03 — Áp dụng lại bản đã thành công không đổi DB. Sửa checksum hoặc ngắt giữa DDL khiến triển khai dừng để đối soát |
| 04 | 04A sau 03. 04B sau 04A | 04A gồm 16 bảng cơ sở kể cả SCHEMA_VERSION từ 03. 04B bổ sung MENU và MENU_PERMISSION | TC04 — Kiểm tra khóa login theo D08, FK mồ côi, một GLOBAL sau seed, khoảng phân công và đủ 18 bảng cơ sở sau 04B |
| 05 | 04A | DTO, Repository, bộ lỗi chung | TC05 — Tìm tên Unicode có dấu nháy, sắp xếp ngoài danh mục bị chặn, DTO hiển thị không có hash |
| 08 | 05 | Login Log, Operation và Audit | TC08 — Mô phỏng lỗi ghi audit. Toàn bộ thay đổi User rollback, sự kiện thất bại tách riêng |
| 06 | 05 | Chính sách mật khẩu, CSRF, rate limit | TC06 — POST thiếu CSRF bị từ chối. Sai đến ngưỡng khóa tạm, bộ đếm đúng khi đăng nhập đồng thời |
| 07 | 05 | Session Service và Middleware | TC07 — Cookie hết hạn, bị thu hồi hoặc sai phiên bản đều không dùng lại được |
| 10 | 04A, 08 | Cây Scope và danh mục quyền | TC10 — Chặn chu trình, sai cấp cha và di chuyển nhánh đã gán. Vô hiệu hóa cha chặn quyền con |
| 09 | 06, 07, 08, 10 | Bootstrap quản trị, login, kích hoạt, reset, logout | TC09 — Xác minh A1, A2 và đóng bootstrap. Hai request cùng dùng mã kích hoạt chỉ một lần thành công. Logout vô hiệu hóa phiên cũ |
| 11 | 09, 10 | Authorization Service và phân công Role có sẵn cho 13C, 13G và 15 | TC11 — NV01 chỉ sửa L01, xem L02, không thấy VN02. Đổi scope trên form không mở rộng quyền |
| 12 | 12A sau 11. 12B sau 12A, 04B | 12A điều hướng User theo quyền. 12B menu động và UI08 | TC12 — Cả hai phần chặn URL trực tiếp thiếu quyền. 12B ẩn nhóm rỗng và chỉ dùng route đã đăng ký |
| 17 | 13 | UI09 phiên đang hoạt động | TC17 — Thu hồi một trong hai phiên, phiên còn lại hợp lệ. Disable User chặn cả hai |
| 14 | 12B, 13 | UI04 Role và ma trận quyền | TC14 — Gỡ quyền ảnh hưởng đúng User ở request tiếp theo. Admin không tự nâng quyền qua Role mình hưởng |
| 15 | 13, 14 | UI05–06 phân công và quyền hiệu lực | TC15 — Thử trước, đúng và sau mốc thời hạn. Cấm cấp vượt quyền hoặc vượt thời gian của người cấp |
| 16 | 15 | UI07 cây phạm vi | TC16 — Xem được số phân công bị ảnh hưởng và yêu cầu xác nhận trước khi vô hiệu hóa nhánh |
| 18 | 14, 17 | UI10 nhật ký, lọc và xuất | TC18 — Đối chiếu thay đổi theo operation ID, export thiếu quyền bị chặn, không có bí mật trong log |
| 19 | 02, 12B | UI11 giám sát Oracle | TC19 — Phân biệt pool bận với DB không tới được, không lộ DSN hoặc stack trace |
| 20 | 04, 12, 15, 16, 17, 18, 19 | Kiểm thử bảo mật, đồng thời, phục hồi và tải | TC20 — Chạy U01–U10 và toàn bộ mục 5.3, ghi kết quả, thông số tải, độ trễ và số kết nối |
| 21 | 20 | Đóng gói, triển khai thử, phục hồi | TC21 — Từ DB sạch đến đăng nhập A1, phân công NV01, kiểm tra audit và diễn tập phục hồi trên môi trường thử |

### 5.3. Các ca bắt buộc trước khi đưa vào nhà máy

| Mã | Tiền điều kiện và thao tác | Kết quả cần chứng minh |
|---|---|---|
| AT01 | NV01 mở bảng, thống kê và export với cùng bộ lọc có VN02 | Danh sách, tổng, file chỉ chứa dòng được cấp. Không lộ số lượng VN02 |
| AT02 | D1 thử cấp quyền GLOBAL, gán thời hạn vượt quyền của mình, rồi sửa Role dùng chung | Cả ba bị từ chối, cấu hình không đổi, có sự kiện từ chối |
| AT03 | A1 và A2 đồng thời vô hiệu hóa lẫn nhau | Tối thiểu một quản trị hợp lệ còn lại. Request thứ hai kiểm tra lại actor và bị từ chối nếu mất quyền |
| AT04 | Hai worker cấp cùng Role và Scope cho thời gian giao nhau | Chỉ một phân công được tạo. Hai khoảng tiếp giáp được chấp nhận |
| AT05 | Tab NV01 đã mở trước khi A1 thu hồi quyền, sau commit NV01 gửi POST từ tab cũ | Không có thay đổi nghiệp vụ, cả HTML và API từ chối |
| AT06 | Lỗi sau khi tạo User nhưng trước khi ghi Role hoặc Audit | Không có User, Login ID, Credential hoặc phân công dở dang |
| AT07 | Giả lập mất xác nhận commit và trường hợp đã commit nhưng lỗi cleanup | Không tự chạy lại DML. Trường hợp thứ nhất đối soát qua session mới, trường hợp thứ hai xác nhận đã ghi |
| AT08 | Oracle gián đoạn giữa lúc đăng nhập, xem trang riêng tư và logout | Không phát cookie mới, không dùng dữ liệu cũ, không tăng sai mật khẩu. Logout báo rõ trạng thái chưa xác nhận |
| AT09 | Operator đổi ca, người sau dùng Back và thử cookie trước | Không xem được dữ liệu cũ, mọi thao tác mới gắn đúng actor |
| AT10 | Mở nhiều trang song song, xuất file lớn rồi ngắt client | Không rò connection hoặc cursor. Busy trở lại mức nền sau tải, không xuất hiện lỗi sở hữu thread |
| AT11 | Tài khoản ở CHANGE_ONLY truy cập URL quản trị và API | Chỉ đổi mật khẩu và logout được phép. Sau đổi, phiên cũ mất hiệu lực |
| AT12 | Chạy nhiều lần thay đổi dữ liệu và kiểm tra mọi lớp log | Đối chiếu được request, actor, action, scope, trước/sau. Không có hash, cookie, mã reset, password, bind hoặc DSN |

**Nghiệm thu tải.** Trước khi đo cần chốt số request/giây theo ca, tỷ lệ login, tìm kiếm, cập nhật, export, thời gian đo, ngưỡng p95 và mức trần session Oracle với DBA. Chạy ở tải được duyệt rồi thử quá tải có kiểm soát trên môi trường thử. Ghi số liệu theo từng worker, so trước và sau tải. Chưa có ngưỡng hoặc số liệu thì chưa kết luận đạt hiệu năng.

**Bằng chứng cho từng TASK.** Ghi phiên bản ứng dụng, Helper, Oracle, môi trường, dữ liệu mẫu, bước thực hiện, kết quả mong đợi và thực tế, mã request an toàn, trạng thái đạt/trượt/chưa chạy, người kiểm tra và lỗi còn mở. Chỉ phát hành sau khi hoàn tất các ca bắt buộc, có bản phục hồi đã thử và chủ hệ thống duyệt những ngoại lệ còn lại.

### 5.4. Quyết định còn mở cho TASK-00

| Cần xác nhận | Tác động nếu chưa chốt |
|---|---|
| Oracle version, Thin/Thick, OS máy chủ, charset và schema có sẵn | Chưa chốt driver, cú pháp DDL và triển khai worker |
| Nguồn mã NV, quy tắc trùng username, dữ liệu HR và cấu trúc line thực tế | Có thể phải điều chỉnh LOGIN_ID và cây SCOPE trước seed |
| Kênh xác minh kích hoạt/reset, MFA quản trị và quy trình khẩn cấp | Chưa bật tự phục hồi hoặc cấp quyền quản trị thực tế |
| Múi giờ, ca làm, quy tắc máy chung, số phiên và thời hạn bảo quản log | Chưa phê duyệt policy vận hành |
| Tải giờ đổi ca, ngân sách connection và thời gian phục hồi | Chưa chốt pool, timeout và tiêu chí hiệu năng |

**Phạm vi bàn giao của tài liệu này** kết thúc ở thiết kế. Chưa có DDL, mã Python, cấu hình chạy, môi trường kiểm thử hoặc kết quả benchmark.
