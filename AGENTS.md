# AGENTS.md — Python_Django_MES

Hướng dẫn cho agent làm việc trong toàn bộ dự án. Trả lời bằng tiếng Việt theo mặc định. Giữ nguyên tên API, mã lỗi, mã TASK và định danh kỹ thuật khi trích dẫn.

## 1. Xác định phạm vi trước khi làm

1. Đọc [đề xuất MES](MES_PROPOSAL.md) để xác định giai đoạn, [thiết kế B2 và roadmap](README.md#qa) để tìm TASK, phụ thuộc và ca nghiệm thu, rồi đối chiếu [phiếu quyết định](TASK-00.md) với yêu cầu hiện tại.
2. Kiểm tra mã nguồn, cấu hình và test hiện có trước khi kết luận. Tại mốc tài liệu 0.1, dự án đang ở TASK-00 và mới có thiết kế. Khi dự án thay đổi, dùng bằng chứng của phiên bản đang làm việc.
3. Phân biệt quyết định đã duyệt, đề xuất và dữ kiện còn thiếu. F1–F8 là thông tin cần xác minh, D01–D22 là các quyết định, Q01–Q08 là phiếu lấy ý kiến. Ví dụ và lựa chọn mặc định trong tài liệu không phải phê duyệt.
4. Khi được yêu cầu review hoặc đề xuất, chỉ đọc và báo cáo. Khi được yêu cầu sửa, giới hạn thay đổi trong phạm vi được giao. Nếu một quyết định còn mở ảnh hưởng trực tiếp đến kết quả, nêu rõ điểm cần chốt và tiếp tục phần độc lập.
5. Phase 1 tập trung vào danh tính, quyền, phạm vi, menu, phiên, nhật ký và giám sát Oracle. Ví dụ về SN, FCT, giới hạn đo và rework dùng để kiểm tra thiết kế. Chỉ phát triển nghiệp vụ sản xuất hoặc API trạm khi được giao.

## 2. Giữ ranh giới kiến trúc B2

- Django xử lý HTTP, URL, template, form, CSRF, kiểm tra và băm mật khẩu. MES quản lý danh tính, phiên Web, phân quyền và audit.
- Theo B2, ứng dụng, tác vụ nền, health check và công cụ nâng cấp truy cập Oracle qua `Python_OracleDbHelper`. Không tự thêm Django ORM, Django Admin, Django database session, migrations mặc định, kết nối driver trực tiếp hoặc SQLite dự phòng. Kiểm tra cả middleware, trang lỗi, template và thư viện ngoài.
- Middleware tạo ngữ cảnh theo request. View/Form kiểm tra đầu vào. Service kiểm tra quyền trên đối tượng thật, quyết định giao dịch và audit. Repository nhận `session` hoặc `tx` từ Service, dùng SQL có bind và trả dữ liệu tối thiểu. Chỉ chọn tên cột, thứ tự sắp xếp và routine từ danh sách cho phép.
- Provider quản lý Helper theo process sau khi tạo worker. Không mở pool khi import hoặc trước fork. Phiên Web không giữ kết nối Oracle. Đóng cursor, stream và lease trong phạm vi sở hữu. Không chuyển handle giữa thread hoặc task.
- Đối chiếu [hợp đồng Service và Repository](README.md#contract) với API của bản Helper thực sự cài đặt. Mọi thay đổi phiên bản phải có bằng chứng tương thích với Python, driver, Oracle và hệ điều hành mục tiêu.

## 3. Bảo toàn dữ liệu và khả năng đối soát

- Dùng cùng `tx` trên một alias MES cho kiểm tra khi ghi, thay đổi nghiệp vụ, `OPERATION` và audit thành công. Repository không mở transaction lồng hoặc tự commit. Nếu audit bắt buộc thất bại, rollback toàn bộ. Ghi sự kiện từ chối riêng sau khi giao dịch chính kết thúc.
- Khi sửa quyền, khóa `AUTHZ_VERSION` trước, rồi các `USER` theo ID tăng dần và các bản ghi liên quan theo thứ tự ở mục 4.4 của README. Kiểm tra lại actor, phiên, quyền, khoảng thời gian và `ROW_VERSION` trước khi ghi. Không giữ khóa trong lúc chờ xác nhận từ người dùng.
- Mỗi HTTP request có `REQUEST_ID` riêng. Giữ `OPERATION_ID` ổn định cho cùng một ý định ghi. Đối chiếu actor, hành động, đích, nội dung nghiệp vụ và kết quả. Cùng mã nhưng khác nội dung phải được xử lý như xung đột. Không dùng bí mật làm dữ liệu đối chiếu.
- Với `CommitOutcomeUnknownError`, tra cứu bằng session mới. Chưa thấy bản ghi ngay không đủ để kết luận rollback. Với `PostCommitCleanupError`, commit đã được xác nhận. Cả hai trường hợp đều không tự phát lại DML. Khi chưa xác nhận commit đăng nhập, không phát cookie.
- Tách tài khoản runtime khỏi owner và deploy. Runtime không có DDL. Kiểm tra checksum, trạng thái và metadata trước khi tiếp tục một lần nâng cấp bị gián đoạn. Không giả định Oracle DDL có thể rollback cùng DML.

## 4. Phân quyền và trạm dùng chung

- Mặc định từ chối. Lấy actor từ phiên và phạm vi thật từ Oracle. Một dòng phân công phải đồng thời thỏa Role, Permission, Scope, trạng thái tổ tiên và khoảng `[VALID_FROM, VALID_TO)` theo giờ Oracle. Không ghép quyền của line này với phạm vi của line khác.
- Kiểm tra ở máy chủ cho URL trực tiếp, HTML, HTMX và API. Danh sách, số lượng, tổng, chi tiết và export phải dùng cùng điều kiện phạm vi. Không cache quyền xuyên request trong Phase 1. Khi ghi hàng loạt, từ chối cả thao tác nếu có đối tượng vượt quyền.
- Chặn tự nâng quyền và bảo vệ quản trị viên GLOBAL cuối cùng. Kiểm tra quyền nhạy cảm tại lúc có hiệu lực, kể cả phiên mở từ trước. Áp dụng xác thực lại và MFA theo chính sách đã duyệt.
- Dùng CSRF cho thao tác thay đổi trạng thái, xoay CSRF sau đăng nhập, giữ cookie phiên `Secure`, `HttpOnly` và `SameSite=Lax`. Chỉ lưu hash token. Hạn chế phiên `CHANGE_ONLY` ở đổi mật khẩu và logout.
- Khi bàn giao trạm, thu hồi phiên trên server và dọn dữ liệu riêng tư. Dùng `Cache-Control: no-store` và nếu dùng HTMX, đặt `hx-history="false"` cho trang nhạy cảm. Kiểm thử Back, nhiều tab và đăng nhập người kế tiếp.
- Khi Oracle gián đoạn, từ chối thao tác cần xác thực và trả 503. Không tăng bộ đếm sai mật khẩu vì lỗi DB. Phân biệt xóa cookie tại máy với xác nhận thu hồi phiên trên server.
- Không ghi mật khẩu, hash mật khẩu, cookie, mã kích hoạt/reset, token, DSN, wallet, bind values hoặc dữ liệu nhân viên thật vào log, fixture hay báo cáo. Chỉ đưa trường được phép vào audit.

## 5. Các điểm review cần giải quyết theo TASK

Các mã MES dưới đây dùng để theo dõi góp ý. Chúng không thay thế roadmap hoặc tự phê duyệt lựa chọn còn mở.

| Khi làm                                        | Việc cần xác minh hoặc chốt                                                                                                                                                                                                                                                                                                   |
| ---------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| TASK-00, 03–04 · MES-001, MES-002              | Helper 0.2.0 và 0.2.1 chặn `CREATE` và `ALTER` qua `tx.execute()`. Chốt API deploy riêng hoặc xin duyệt ngoại lệ B2 để DBA chạy DDL. Không mở DDL cho Web. Sửa khóa duy nhất của `USER_ROLE` vì Oracle không cho dùng trực tiếp `TIMESTAMP WITH TIME ZONE` trong khóa này. Kiểm tra mốc UTC, giao nhau và hai khoảng liền kề. |
| TASK-00, 02, 19–20 · MES-007, MES-009, MES-010 | Helper 0.2.1 là ứng viên, cần kiểm chứng trước khi thay bản tham chiếu 0.2.0. Sau khi `open()` thất bại và Helper đã đóng, tạo instance mới với số lần thử và thời gian chờ giới hạn. Tách liveness khỏi readiness. Đo worker, thread, pool và tải đổi ca trên môi trường thử.                                                |
| TASK-04, 08, 13–15 · MES-003, MES-004          | Chốt cách nhận biết gửi trùng, từ chối và kết quả đã commit. Dùng dữ liệu giả trên schema thử nghiệm trống để kiểm tra cách cấp Role sản xuất đầu tiên. Cân nhắc D10C khi người phân công không kiêm quyền vận hành.                                                                                                          |
| TASK-06–11, 17, 20 · MES-005, MES-006, MES-008 | Nếu chọn D16A, cần định danh trạm tin cậy và kiểm soát đăng nhập đồng thời theo trạm. Thử hai worker đăng nhập cùng trạm, quyền nhạy cảm bắt đầu giữa phiên và đổi Operator khi tab cũ vẫn mở.                                                                                                                                |

## 6. Kiểm thử và bàn giao

- Chọn `TCxx` tương ứng với TASK và các ca `AT01–AT12` liên quan trong [kế hoạch nghiệm thu](README.md#qa). Với lỗi đã xác định, bổ sung test tái hiện trước khi sửa nếu có thể.
- Ưu tiên unit test ngoại tuyến với Repository giả, đồng hồ xác định và dữ liệu tổng hợp. Ưu tiên lệnh kiểm thử của dự án và bổ sung kiểm tra an toàn phù hợp với phạm vi được giao. Nếu dự án mới có tài liệu, kiểm tra tính nhất quán của schema, luồng, mã TASK và liên kết. Ghi rõ phần chưa thể chạy.
- Chỉ dùng Oracle thử nghiệm đã được phép. Với thay đổi giao dịch, gây lỗi ở bước ghi thứ hai hoặc audit và dùng kết nối độc lập xác nhận bước đầu đã rollback. Với thay đổi đồng thời, chạy ít nhất hai luồng xử lý độc lập. Ghi riêng kết quả mô phỏng và kết quả đo trên môi trường thật.
- Không tự thay đổi dữ liệu nhà máy, triển khai, commit, push hoặc gửi thông tin ra ngoài khi chưa được giao. Giữ nguyên thay đổi của người khác.
- Khi bàn giao, nêu kết luận, TASK hoặc mã góp ý, file và dòng liên quan, thay đổi thực tế, lệnh đã chạy, kết quả, phần chưa xác minh và rủi ro còn lại. Phân biệt rõ đạt, lỗi, bỏ qua và chưa chạy.
  TASK-00 Chốt phạm vi User Management
  ↓
  TASK-01 Khởi tạo Django
  ↓
  TASK-13A Giao diện quản lý User
  │
  ├── Database & OracleDbHelper
  ├── Authentication & Session
  ├── Authorization & Audit
  │
  ↓
  TASK-13B → TASK-13H
  ↓
  Nghiệm thu User Management
  ↓
  Phát triển các module quản trị còn lại
