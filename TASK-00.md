# TASK-00 — Phiếu quyết định kiến trúc MES System Management

**Trạng thái đang phân tích, chờ chủ dự án lựa chọn.** Bản 0.1, đọc cùng [hướng dẫn B2](README.md). Chưa triển khai, chưa chạy TC00, chưa kiểm chứng trên Oracle nhà máy.

**Đã quyết định** — B2, Django xử lý Web, MES tự quản lý xác thực, phiên và phân quyền. Tất cả truy cập dữ liệu Oracle của dự án đi qua Python_OracleDbHelper. Không mở lại các lựa chọn này.

**Cách trả lời nhanh** — Có thể chọn “Dùng bộ đề xuất, riêng D03B, D08B, D17C”, sau đó điền những dữ kiện F đã biết. Chữ A luôn là phương án khuyến nghị ban đầu, có điều kiện ghi ở từng dòng. Có thể chốt từng nhóm. Mục chưa có dữ kiện giữ trạng thái mở. Không gửi mật khẩu, DSN, IP nội bộ, khóa, wallet hoặc dữ liệu nhân viên thật.

## 1. Dữ kiện cần xác minh trước khi quyết định

| Mã | Câu hỏi cho nhà máy | Ai biết rõ | Quyết định chịu ảnh hưởng |
|---|---|---|---|
| F1 | Oracle nhà máy phiên bản nào, charset gì, kết nối bằng service name, SID hay TNS? DBA có bắt buộc NNE, checksum, TCPS hoặc mTLS không? | DBA | D01–D02, D05 |
| F2 | Có schema User, nhân viên, Role hoặc package cũ phải dùng chung không? Có được cấp schema riêng và môi trường thử tương đương không? | DBA và chủ MES | D04–D07 |
| F3 | Máy chủ chạy Linux hay Windows, có proxy HTTPS, AD/MFA và kho gói nội bộ không? Có hạn chế Internet không? | IT hạ tầng | D03, D06, D13–D14 |
| F4 | Mã NV duy nhất toàn công ty hay theo nhà máy? Có tái cấp khi nghỉ việc? Có tài khoản ngoài HR và người làm nhiều nhà máy không? | HR và vận hành | D07–D09 |
| F5 | Cho một đường dẫn thật đã ẩn danh từ nhà máy đến trạm. Có line không qua xưởng, trạm dùng chung, trạm di chuyển, hay quyền theo model? Ai được cấp quyền thay ca? | Sản xuất | D09–D12 |
| F6 | Nhà máy ở múi giờ nào, ca bao nhiêu tiếng, một người dùng mấy thiết bị? Có trạm chung và kênh xác minh danh tính khi quên mật khẩu không? | Quản lý ca và IT | D13–D17 |
| F7 | Bao nhiêu người đăng nhập trong bao nhiêu phút đổi ca, số trạm đang mở, chu kỳ refresh, tần suất export? DBA cấp tối đa bao nhiêu kết nối cho cả cụm? | Vận hành và DBA | D19–D20 |
| F8 | Thời gian giữ log theo loại, mức gián đoạn tối đa, mức mất dữ liệu cho phép và quy trình khi Oracle dừng? | Chủ hệ thống và IT | D18, D21–D22 |

## 2. Hạ tầng và Oracle

**Bằng chứng hiện có.** [Helper 0.2.0](https://github.com/DoManh2404/Python_OracleDbHelper/blob/69afa20d8a0b29198c22260b52c7d63b5b19e644/pyproject.toml) yêu cầu Python từ 3.12 và oracledb từ 3.0. README của MES tham chiếu 8987302. Lần rà này thấy 69afa20, không có thay đổi trong thư mục src giữa hai mốc. [Hồ sơ phát hành](https://github.com/DoManh2404/Python_OracleDbHelper/blob/69afa20d8a0b29198c22260b52c7d63b5b19e644/docs/RELEASE.md) ghi nhận macOS ARM64, Python 3.13.18, driver 26.2.0 Thin, Oracle Free Lite 23.26.3.0.0. Đây chỉ là bằng chứng cho môi trường local của Helper. Không suy ra phiên bản hay khả năng tương thích tại nhà máy.

| Mã | A · Đề xuất và lý do | Lựa chọn khác và chi phí | Điều kiện chốt |
|---|---|---|---|
| D01 · Oracle và driver | Thin nếu Oracle từ 12.1, phương thức xác thực và mã hóa tương thích. Dễ đóng gói, không cần cài Client. Lấy phiên bản Oracle thấp nhất đang vận hành làm mốc SQL | B · Thick nếu có Oracle cũ hoặc NNE/checksum bắt buộc. Phải khớp bộ ba DB, Client, driver và kiến trúc hệ điều hành. C · Nâng DB hoặc tách DB MES nếu không có tổ hợp được hỗ trợ | F1. Nếu 11g, hỏi rõ 11.2 và bản vá. Không mặc định cứ Thick là đủ. Chọn một mode cho mỗi process |
| D02 · Bảo vệ kết nối | HTTPS phía Web và TCPS tới Oracle, kiểm tra danh tính máy chủ, bí mật do môi trường triển khai cấp. Dùng cấu hình host + service nếu DBA hỗ trợ | B · TCPS kèm chứng thư client khi cần mTLS. C · NNE với Thick khi hạ tầng bắt buộc. TNS/DSN có thể dùng với cấu hình mạng do DBA quản lý | F1. Kiểm tra chứng thư, gia hạn, cấu hình trust và thử tình huống sai tên máy chủ trên UAT. Không tự hạ xuống kết nối rõ |
| D03 · Máy chủ | Linux, Nginx, Gunicorn WSGI đồng bộ. Một Helper mỗi process sau khi tạo worker. Đóng pool lúc dừng. Phù hợp thư viện đồng bộ | B · Windows Server, IIS làm reverse proxy và Waitress chạy dưới tài khoản dịch vụ. Phù hợp đội IT Windows, cần quy trình restart và giám sát service | F3. Chọn một đích production trước. Máy Mac có thể tiếp tục dùng để phát triển |
| D04 · Schema | Schema riêng trên DB được duyệt, một alias MES cho identity, role, session, audit. Tách owner, deploy và runtime. Cập nhật và audit cùng transaction | B · Tích hợp schema hiện có qua view/package được cấp quyền. Cần rà trigger, độ dài cột, khóa, commit nội bộ. C · PDB riêng nếu cần cô lập tài nguyên, tăng công vận hành | F2. Nếu có HR khác DB, chỉ đồng bộ bản sao tối thiểu. Không hứa rollback xuyên alias |
| D05 · Dữ liệu và triển khai | SQL có bind trong Repository, chặn routine mặc định bằng danh sách cho phép rỗng. Version hóa thay đổi DB qua Helper, runtime không có DDL. Ưu tiên AL32UTF8 khi tạo mới | B · DBA yêu cầu package cho lệnh ghi. Duyệt từng routine, cấp EXECUTE tối thiểu, thống nhất lỗi và ranh giới commit. DB hiện hữu giữ charset nếu kiểm tra Unicode đạt | F1–F2. Kiểm tra dấu tiếng Việt, giới hạn byte, kiểu thời gian và DDL commit ngầm. Không tự đổi charset DB đang chạy |
| D06 · Bộ phiên bản | Python 3.13, Django 5.2 LTS bản vá được duyệt, Helper 0.2.0 dạng wheel. Khóa driver và dependency sau thử đúng OS, giữ bộ cài offline và checksum | B · Python 3.12 nếu nền tảng nội bộ đã chuẩn hóa. Cần chạy lại kiểm thử đóng gói. Không dùng nhánh Git đang phát triển làm dependency production | F3. Django 5.2 có hỗ trợ mở rộng tới tháng 4/2028. Lên lịch nâng trước hạn. Phiên bản driver local chỉ là ứng viên |

Nguồn kiểm tra: [ma trận tương thích Oracle](https://python-oracledb.readthedocs.io/en/latest/user_guide/installation.html), [khác biệt Thin và Thick](https://python-oracledb.readthedocs.io/en/latest/user_guide/appendix_b.html), [kiểm soát của Helper](https://github.com/DoManh2404/Python_OracleDbHelper/blob/69afa20d8a0b29198c22260b52c7d63b5b19e644/docs/SECURITY_REVIEW.md), [vòng đời Django](https://www.djangoproject.com/download/). Giới hạn Oracle của backend ORM Django không quyết định D01 vì B2 không sử dụng backend đó.

## 3. Danh tính và quyền quản trị

| Mã | A · Đề xuất và lý do | Lựa chọn khác và chi phí | Điều kiện chốt |
|---|---|---|---|
| D07 · Nguồn nhân viên | MES tạo thủ công ở MVP nếu chưa có nguồn bắt buộc. USER_ID nội bộ bất biến. Khi có HR, HR giữ họ tên, mã và tình trạng làm việc, MES giữ quyền và phiên | B · Đồng bộ HR ngay từ đầu nếu HR là nguồn bắt buộc. Cần khóa nguồn bất biến, SLA vô hiệu hóa khi nghỉ việc, đối soát lỗi. C · Dùng User cũ khi đã có hệ thống chủ, cần ánh xạ ID và kế hoạch chuyển mật khẩu | F2, F4. Không nhập hash không rõ định dạng. Bản ghi biến mất do lỗi đồng bộ không được coi là quyết định thôi việc |
| D08 · Tên đăng nhập | Username bắt buộc, mã NV có thể đăng nhập nếu duy nhất toàn cục và không tái cấp. Dùng một không gian khóa chuẩn hóa. Nếu hai tên trùng cho cùng người, giữ một khóa và tách thuộc tính mã NV | B · Chỉ username đăng nhập, mã NV là thuộc tính theo nhà máy. C · Nhà máy + mã NV, thêm bước chọn nhà máy trước đăng nhập và khóa ghép | F4. Khi chưa xác minh tính duy nhất, chọn B. Nếu dùng B/C, cần thay LOGIN_ID và bổ sung ánh xạ việc làm thay vì ép một mã toàn công ty |
| D09 · Cây phạm vi | GLOBAL → FACTORY → WORKSHOP → LINE → STATION khi mỗi nút có đúng một cha. Một tài khoản có nhiều dòng gán ở nhiều nhà máy | B · Cho phép bỏ WORKSHOP nếu line trực thuộc factory. C · Tách định danh thiết bị khỏi vị trí nếu máy luân chuyển. Lưu vị trí theo thời gian để lịch sử không đổi khi máy di chuyển | F5. Nếu cần giới hạn theo model hoặc sản phẩm, thêm điều kiện độc lập trong cùng dòng cấp quyền, không tạo cây tổ hợp tùy tiện |
| D10 · Ủy quyền | GLOBAL quản lý danh tính và Role dùng chung. Quản trị địa phương chỉ cấp quyền mình có và trong thời gian mình có cho người đã thuộc phạm vi. Không tự cấp | B · Chỉ GLOBAL cấp Role và vẫn phải sở hữu quyền tương ứng, dễ kiểm soát nhưng dễ chậm đổi ca. C · Danh mục Role được phép cấp theo chức trách, cho phép HR phân công mà không sở hữu quyền vận hành. Cần bảng ủy quyền và audit riêng | F5. Nếu chọn A, quản trị không có quyền sản xuất không được tự cấp Engineer. Gán ban đầu qua quy trình quản trị bảo vệ |
| D11 · Quyền nhạy cảm | Hai người khác nhau đề nghị và duyệt Role quản trị bảo vệ. MVP dùng phiếu đã duyệt bên ngoài, lưu mã phiếu và actor trong audit. Chặn tự nâng quyền, giữ ít nhất hai quản trị vận hành | B · Workflow trong MES nếu cần cưỡng chế hai bước bằng hệ thống. Thêm bảng yêu cầu, trạng thái, người duyệt, hạn, giao diện và kiểm tra lại quyền trước khi áp dụng | Xác nhận người duyệt. A không tự xác minh độc lập phiếu bên ngoài. Bootstrap quản trị đầu tiên là ngoại lệ một lần có ghi nhận |
| D12 · Cấp thay ca | Quyền có giờ bắt đầu và kết thúc cụ thể, hết hiệu lực đúng mốc cuối. Thu hồi sớm có lý do. Giữ kiểm soát trực tiếp, không phụ thuộc lịch HR | B · Tự sinh quyền từ lịch ca. Hữu ích nếu thay ca liên tục nhưng phải xử lý ca đêm, đổi ca và đồng bộ trễ | F5–F6. Với ca 22 giờ đến 06 giờ, mốc kết thúc thuộc ngày hôm sau tại nhà máy. Kiểm thử trước, đúng và sau mốc cuối |

**Điểm cần sửa trong thiết kế sau khi duyệt.** README yêu cầu người cấp sở hữu mọi quyền sẽ cấp và cấm tự sửa Role. Nếu không có phân công khởi tạo hợp lệ, hai điều kiện này có thể khiến hệ thống không cấp được Role sản xuất đầu tiên. Đề xuất bootstrap có biên bản cho tập Role ban đầu, đóng đường bootstrap sau khi xác minh A1 và A2. Khi cần cấp thường xuyên mà không muốn quản trị viên có quyền sản xuất, ưu tiên D10C.

## 4. Bảo mật, phiên và nhật ký

| Mã | A · Đề xuất và lý do | Lựa chọn khác và chi phí | Điều kiện chốt |
|---|---|---|---|
| D13 · Xác thực | Tài khoản nội bộ với Django password hashers và kiểm tra mật khẩu độc lập. Nếu mật khẩu là yếu tố duy nhất, đề xuất tối thiểu 15 ký tự, hỗ trợ ít nhất 64, chặn mật khẩu phổ biến, giới hạn thử sai | B · Tích hợp nhà cung cấp danh tính của công ty ngay từ đầu. MES vẫn quản lý phiên và quyền. Phải xử lý liên kết danh tính, thu hồi và mất kết nối IdP | F3. Thử 5 lần sai liên tiếp khóa tạm 15 phút kèm giới hạn theo nguồn. Đánh giá nguy cơ khóa hàng loạt ở IP dùng chung, không coi ngưỡng này là chuẩn bắt buộc |
| D14 · Quản trị đặc quyền | Yêu cầu MFA cho quản trị trước production qua cổng xác thực doanh nghiệp nếu sẵn có. Chặn truy cập vòng qua proxy và ràng buộc danh tính MFA với đúng tài khoản MES | B · Bổ sung MFA trong MES nếu không có cổng tin cậy. Cần quản lý đăng ký, mất thiết bị và phục hồi. C · Chỉ mật khẩu trong lab cô lập dùng dữ liệu giả | F3. Đây là đề nghị nâng phạm vi so với README đang hoãn MFA. Không coi hai tài khoản dùng chung một mật khẩu là dự phòng |
| D15 · Kích hoạt và reset | Helpdesk xác minh nhân viên theo quy trình nội bộ, giao mã một lần qua kênh đã xác minh, hạn thử 15 phút. Thu hồi mã cũ, phiên cũ và ghi log sau reset | B · Tự phục hồi qua email công ty đã xác minh, cần quản lý mail và xử lý lỗi gửi. C · Giao toàn bộ phục hồi cho IdP nếu chọn D13B | F6. Chưa có kênh tin cậy thì tắt tự phục hồi. Tài khoản khẩn cấp do hai người kiểm soát, dùng có cảnh báo, thu hồi phiên và rà log sau sự cố |
| D16 · Số phiên và máy dùng chung | Tối đa một phiên Operator trên trạm dùng chung và một phiên Operator mỗi người. Chuyển người phải logout server, xóa dữ liệu trang rồi đăng nhập mới. Văn phòng tối đa hai phiên mỗi người | B · Một phiên duy nhất cho mọi User, đơn giản nhưng gián đoạn đa thiết bị. C · Theo chính sách từng nhóm khi cần nhiều máy | F6. Để giới hạn theo trạm cần định danh thiết bị tin cậy, không chỉ IP hoặc User-Agent. Nếu chưa có, chỉ bảo đảm giới hạn theo người, áp dụng đăng xuất khi bàn giao |
| D17 · Thời hạn | UTC khi lưu, múi giờ nhà máy khi hiển thị. Idle Admin 30 phút, văn phòng 60 phút, thử Operator 15 phút. Hạn tuyệt đối 8 giờ. Nhịp ghi hoạt động 60 giây, polling không gia hạn | B · Hạn 12 giờ theo ca dài, giữ giới hạn idle. C · Kết thúc theo ca thực tế với trần 12 giờ, cần lịch ca đáng tin cậy | F6. Asia/Ho_Chi_Minh chỉ dùng nếu cơ sở ở Việt Nam. Cảnh báo trước hết hạn, không cắt ngang thao tác ghi đã commit. Không để trạm tự đăng nhập lại |
| D18 · Lưu nhật ký | Mốc dự trù dung lượng, login 90 ngày, audit thay đổi 365 ngày, technical log 30 ngày, dọn phiên hết hạn sau 7 ngày. Tách quyền xem và xuất | B · Lưu trực tuyến ngắn và chuyển kho lưu trữ có kiểm soát nếu khách hàng yêu cầu nhiều năm. C · Theo chính sách doanh nghiệp sẵn có | F8. Đây là giả định tính dung lượng, chưa cho phép xóa tự động. Xác định ngoại lệ điều tra, phục hồi, dữ liệu cá nhân và quan hệ OPERATION với AUDIT_LOG trước khi xóa |

Nguồn tham khảo cho chính sách: [NIST SP 800-63B](https://pages.nist.gov/800-63-4/sp800-63b.html), [OWASP Session Management](https://cheatsheetseries.owasp.org/cheatsheets/Session_Management_Cheat_Sheet.html) và [OWASP Logging](https://cheatsheetseries.owasp.org/cheatsheets/Logging_Cheat_Sheet.html). Thời lượng ca, idle, ngưỡng khóa và số ngày lưu ở trên là đề xuất để thử nghiệm của dự án.

## 5. Tải, khả năng phục hồi và vận hành

| Mã | A · Đề xuất và lý do | Lựa chọn khác và chi phí | Điều kiện chốt |
|---|---|---|---|
| D19 · Pool | Bắt đầu thử 4 process, mỗi process một pool min 1, max 4. Tổng 4–16 kết nối Web một máy, một alias. Dùng lại mặc định min/max Helper để lấy số liệu nền | B · 4 process, min 2, max 8 như ví dụ README, tổng 8–32. Chỉ tăng khi có thời gian chờ pool rõ rệt, đủ request đồng thời và DB còn dư tải | F7. Chọn số thread phù hợp, không lấy số phiên Web làm số kết nối. Tính cả worker cũ và mới khi triển khai song song, máy dự phòng, batch và alias khác |
| D20 · Tải và timeout | Đo mức đỉnh đổi ca và thử 1,5 lần đỉnh trên UAT. Mục tiêu thử p95 phía server dưới 1 giây cho danh sách 25 dòng, dưới 2 giây cho login thành công, lỗi nội bộ dưới 0,5% ở tải mục tiêu | B · Dùng SLO nhà máy nếu có. Tách SLA export khỏi giao dịch ngắn. Đo thời gian hash, acquire, SQL và toàn request trước khi chỉnh timeout | F7. Thử giới hạn chờ pool 500 ms cho request ngắn, không coi là giới hạn tổng. Mặc định Helper acquire 5000 ms, connect 10 giây, call 30000 ms. Phải tính cả retry trước SQL, từng lượt gọi và timeout proxy |
| D21 · Mất Oracle | Từ chối thao tác bảo vệ, báo 503 và chuyển sang quy trình dự phòng do nhà máy duyệt. Không cấp quyền offline, không lưu lệnh ghi chờ tự phát lại | B · Oracle HA và nhiều máy Web nếu không thể chờ phục hồi thủ công. Vẫn cần đối soát giao dịch chưa rõ commit, diễn tập failover và chi phí DBA | F8. Nếu nghiệp vụ yêu cầu tiếp tục sản xuất khi mất mạng, mở thiết kế riêng cho trạm offline, không đưa vào B2 bằng cache quyền |
| D22 · Phục hồi | Với pilot, đề xuất thử RTO 4 giờ và RPO 15 phút nếu backup và redo đáp ứng. Sau phục hồi chặn truy cập đến khi vô hiệu hóa phiên cũ và đối soát quyền đã thu hồi trong khoảng mất dữ liệu | B · RTO 30 phút và RPO gần 0 cho dây chuyền phụ thuộc MES, cần HA, giám sát độ trễ và đo diễn tập. C · Theo SLA đã duyệt | F8. RTO là thời gian tối đa để phục hồi dịch vụ, RPO là khoảng dữ liệu có thể mất. Không cam kết khi chưa đo. Nếu không chấp nhận mất audit thì không chọn A |

**Ví dụ tính thử, không phải tải thực.** 300 người vào trong 5 phút tương đương trung bình 1 lần đăng nhập/giây. 120 trạm tự làm mới mỗi 15 giây tương đương 8 request/giây. Nếu trạm đồng loạt refresh thì đỉnh có thể cao hơn nhiều. Cần đo theo giây và cả giờ đổi ca. D19A khi thay thế toàn bộ worker song song có thể cần 32 connection chỉ riêng Web. Nếu DBA chỉ cấp 24, giảm số worker thay đồng thời hoặc hạ max sau đo. Không tăng pool để chữa SQL chậm.

## 6. Rà soát TC00 ở mức thiết kế

| Đường truy cập | Điểm kiểm soát B2 | Bằng chứng cần có khi triển khai |
|---|---|---|
| Khởi động và dừng | Provider mở sau khi tạo worker, không mở lúc import | Thống kê pool từng process và số connection sau restart |
| Login, đổi mật khẩu, reset | Service qua Repository dùng Helper, Django chỉ hash và validate | Không có bảng auth mặc định, DB lỗi không làm tăng số lần nhập sai |
| Middleware, session, CSRF | Phiên MES trong Oracle, CSRF cookie không dùng session DB Django | Thu hồi ở worker thứ nhất có hiệu lực trên worker thứ hai |
| Menu, template, permission | Dữ liệu từ Context, không truy vấn ngầm trong template | Số truy vấn không tăng theo số nút, URL trực tiếp vẫn bị kiểm quyền |
| Ghi User, Role, Scope, Audit | Một transaction MES dùng chung, không mở giao dịch lồng cho audit thành công | Lỗi audit rollback toàn bộ, commit không rõ được đối soát qua session mới |
| 403, 404, 500, 503 và logging | Trang lỗi tối giản không phụ thuộc DB, log kỹ thuật không gọi lại DB khi DB lỗi | Thử khi Oracle dừng, không vòng lặp lỗi hoặc lộ bí mật |
| Export, batch, dọn phiên | Cùng Helper, cùng giới hạn scope, tự đóng cursor và pool đúng vòng đời | Hủy export không rò kết nối, chỉ chạy retention đã duyệt |
| Readiness, liveness | Readiness kiểm tra Helper và schema cần thiết, liveness chỉ kiểm tra process | DB dừng không gây vòng lặp restart toàn cụm |
| Nâng cấp, seed và bootstrap | Công cụ dùng Helper với tài khoản deploy, không dùng Django migrations | Runtime không có DDL, bootstrap một lần, kiểm tra checksum |
| Kiểm thử, thư viện ngoài | Unit test dùng giả lập, integration qua Helper trên Oracle thử được phép | Kiểm tra dependency và đường gọi thực tế, không ORM, SQLite hay kết nối driver trực tiếp |

**Kết luận TC00 hiện tại.** Đã rà các đường dự kiến trong thiết kế. Repo chưa có ứng dụng, nên chưa có bằng chứng runtime. TASK-00 hoàn tất phần thiết kế khi chủ dự án duyệt lựa chọn, ghi rõ đích DB/driver/OS hoặc giới hạn phạm vi chỉ local, và xác định người chịu trách nhiệm cho dữ kiện còn thiếu. Kiểm chứng runtime thực hiện ở TASK-01 đến TASK-21 tương ứng. Việc phê duyệt thiết kế không tự cho phép triển khai.

## 7. Phiếu phản hồi

| Nhóm | Lựa chọn của chủ dự án | Điểm cần ghi lại |
|---|---|---|
| D01–D06 | Chờ chọn | F1–F3, môi trường local và production có thể khác nhau |
| D07–D12 | Chờ chọn | F4–F5, ai có thể cấp Role sản xuất đầu tiên |
| D13–D18 | Chờ chọn | F3, F6, F8, MFA có đưa vào Phase 1 hay không |
| D19–D22 | Chờ chọn | F7–F8, phân biệt mục tiêu pilot và cam kết production |

**Nếu muốn chốt nhanh cho local** — D01A, D03A chỉ là đích server dự kiến, D04A–D07A, D08B khi chưa rõ mã NV, D09A, D10B để giới hạn người phân công ở pilot, D11A–D13A, D14C chỉ cho lab, D15A–D22A dưới dạng giả định thử. D02A áp dụng cho kết nối nhà máy sau xác minh. Không suy ra Oracle Free local đã bật TCPS. Nếu chọn D10B, thay ca kiểm thử của D1 trong README bằng tình huống mọi phân công địa phương bị từ chối.

**Đề xuất khi mở rộng ra nhà máy** — Nếu IT không kiêm nghiệp vụ sản xuất, chuyển D10 sang C và thiết kế danh mục Role được ủy quyền trước TASK-04. D14 phải quay lại A hoặc B nếu duyệt yêu cầu MFA. Chỉ triển khai theo F1–F8 được xác nhận, không bê nguyên cấu hình local sang production.

## 8. Phiếu lựa chọn nhanh cho chủ dự án

Các mã Q dưới đây dùng cho vòng phản hồi đầu tiên. Chúng độc lập với mã quyết định D. Bảng giữ cả các phương án đang cân nhắc. Chưa có câu trả lời nào được phê duyệt.

| Mã | Câu hỏi | Lựa chọn | Liên quan |
|---|---|---|---|
| Q01 | Oracle nhà máy phiên bản nào? | 11g, 12c, 19c, 21c, 23ai, khác hoặc chưa rõ | D01–D02 |
| Q02 | Dữ liệu tài khoản đến từ đâu? | A. Tạo mới trong MES · B. Bảng có sẵn · C. Đồng bộ HR | D04, D07 |
| Q03 | Server triển khai chính? | A. Linux · B. Windows Server · C. Cả hai | D03, D06 |
| Q04 | Nhân viên dùng gì để đăng nhập? | A. Username · B. Mã nhân viên · C. Cả hai | D08 |
| Q05 | Cấu trúc sản xuất nào phù hợp? | A. Factory → Workshop → Line → Station · B. Factory → Line → Station · C. Linh hoạt theo nhà máy | D09 |
| Q06 | Ai được phân công Role? | A. Người có quyền cấp và sở hữu quyền tương ứng · B. Chỉ GLOBAL Admin có thẩm quyền · C. Người được ủy quyền cấp từng Role | D10–D12 |
| Q07 | Tích hợp Active Directory ngay? | A. Chưa cần · B. Có · C. Local và AD song song | D13–D15 |
| Q08 | Quy mô tài khoản dự kiến? | A. Dưới 100 · B. 100–500 · C. 501–2.000 · D. Trên 2.000 | D19–D20 |

### Khuyến nghị theo bối cảnh

- **Phát triển local** dùng môi trường Oracle Free đã có bằng chứng từ Helper. Nếu chưa có ràng buộc kế thừa, chọn Q02A và Q07A. Q03A là đích triển khai ưu tiên khi đội vận hành có kinh nghiệm Linux. Nếu chọn Q03C, kiểm thử cài đặt và vòng đời pool trên cả hai nền tảng.
- **Định danh** ưu tiên Q04C khi mã nhân viên duy nhất, không tái sử dụng. Nếu chưa rõ, chọn Q04A. Q04B cần quy trình cho tài khoản quản trị và người không có mã HR.
- **Sản xuất** chọn Q05A khi cấu trúc đồng nhất. Dùng Q05C khi có nhiều kiểu dây chuyền. Nếu thiết bị chuyển line, lưu lịch sử vị trí độc lập với định danh máy.
- **Quản trị lâu dài** ưu tiên Q06C khi IT không kiêm vận hành. Đề xuất bổ sung MES_SYS_ROLE_DELEGATION để ánh xạ vai trò người cấp, vai trò được cấp, phạm vi, thời hạn và người phê duyệt. Đây là thay đổi dự kiến ngoài 18 bảng cơ sở. Không cho phép tự cấp hoặc ủy quyền vượt phạm vi.
- **Phiên** thử tối đa hai phiên cho Admin và nhân viên văn phòng, một phiên cho Operator. Chỉ xác nhận hạn theo thiết bị khi trạm có định danh đáng tin cậy. Cần bổ sung cấu hình cho giới hạn số phiên và idle riêng của Operator nếu duyệt D16–D17.
- **Quy mô** Q08 phải dựa trên số liệu nhà máy. Thu thêm số người đồng thời, đỉnh đổi ca và tần suất tải trang trước khi chọn pool.

### Ví dụ phân công độc lập với quyền thao tác

| Vai trò | Cấp Operator | Cấp Engineer | Cấp Manager | Sửa Test Limit |
|---|---|---|---|---|
| System Admin | Có | Có | Có | Không |
| Factory Admin | Có | Có | Không | Không |
| Line Leader | Có | Không | Không | Không |
| Test Engineer | Không | Không | Không | Có |

Ma trận minh họa chỉ có hiệu lực trong phạm vi được ủy quyền. Khi dùng song song Local và AD, liên kết bằng ID bất biến đã xác minh, tránh tạo hai tài khoản cho cùng một người và không cho phép Local vượt qua trạng thái khóa của danh tính doanh nghiệp.

**Mẫu phản hồi minh họa** — Q01 19c, Q02 A, Q03 B, Q04 C, Q05 C, Q06 C, Q07 A, Q08 B. Các phương án khác theo đề xuất nếu đủ dữ kiện. Đây chỉ là ví dụ, không phải cấu hình nhà máy hay quyết định đã chốt. Trao đổi thông tin hạ tầng thực tế qua kênh riêng.
