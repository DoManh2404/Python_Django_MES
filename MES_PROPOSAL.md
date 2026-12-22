# Đề xuất xây dựng hệ thống MES Web bằng Django

**Python_Django_MES · Ý tưởng sản phẩm và lộ trình phát triển**

Khi một sản phẩm không đạt tại trạm FCT, tổ trưởng cần biết sản phẩm đã qua những công đoạn nào, ai thao tác, máy nào đo và lần kiểm tra nào phát hiện lỗi. Kỹ sư cần biết phiên bản giới hạn đo đang áp dụng. Bộ phận chất lượng cần theo dõi quyết định sửa chữa và kết quả kiểm tra lại.

Đề xuất xây dựng một ứng dụng Web nội bộ để các bộ phận cùng tra cứu những thông tin đó theo mã sản phẩm. Bước đầu tiên là **quản lý người dùng và phân quyền theo phạm vi sản xuất**. Nhờ vậy, khi bổ sung từng nghiệp vụ, hệ thống đã có cách xác định người thao tác, kiểm tra thẩm quyền và lưu lịch sử.

> Tài liệu này mô tả ý tưởng, chưa phải danh sách chức năng đã triển khai. Xem [thiết kế chi tiết Phase 1](README.md) và [các lựa chọn còn mở trong TASK-00](TASK-00.md).

## 1. Ai sẽ sử dụng MES?

| Người dùng | Việc cần làm trên Web | Phạm vi minh họa |
|---|---|---|
| Operator | Đăng nhập tại trạm, quét mã, xem hướng dẫn và kết quả | Trạm được phân công |
| Line Leader | Theo dõi tiến độ, xử lý bất thường, bàn giao ca | Một hoặc nhiều dây chuyền |
| Test Engineer | Tra cứu kết quả đo, quản lý phiên bản giới hạn kiểm tra | Trạm test được giao |
| Quality Engineer | Xem lỗi, quyết định xử lý, kiểm tra lịch sử sửa chữa | Công đoạn hoặc nhà máy phụ trách |
| Factory Manager | Theo dõi sản lượng, tỷ lệ đạt và điểm nghẽn | Nhà máy được giao |
| System Admin | Quản lý tài khoản, vai trò, phiên và nhật ký | Theo thẩm quyền quản trị |

Các vai trò trong bảng là ví dụ để thảo luận. Quyền quản lý tài khoản không tự cấp quyền thay đổi thông số sản xuất.

## 2. Một sản phẩm đi qua hệ thống như thế nào?

Giả sử lệnh sản xuất WO-001 có một sản phẩm mang số serial SN-001. Đây là tình huống minh họa cho các giai đoạn sau.

| Bước | Hoạt động | Thông tin cần truy xuất lại |
|---|---|---|
| 1. Phát hành lệnh | Quản lý chọn model, số lượng, line và quy trình | Lệnh, phiên bản quy trình, người phát hành |
| 2. Nhận tại trạm | Operator đăng nhập, quét serial. MES kiểm tra đúng công đoạn và quyền tại trạm | Người thực hiện, thời điểm, trạm, công đoạn |
| 3. Kiểm tra FCT | Máy test gửi kết quả. Một phép đo vượt giới hạn, sản phẩm bị giữ lại | Mã lần đo, thiết bị, giá trị, đơn vị, phiên bản giới hạn |
| 4. Xử lý lỗi | Quality xác nhận hướng xử lý. Kỹ thuật viên ghi nguyên nhân và thao tác sửa | Người quyết định, lỗi, lý do, lịch sử sửa |
| 5. Kiểm tra lại | Trạm tạo lần đo mới, liên kết với lần lỗi trước. Khi đủ điều kiện, MES cho qua công đoạn | Cả hai lần đo và căn cứ cho phép đi tiếp |
| 6. Đóng gói | Trạm xác minh đủ các công đoạn bắt buộc, liên kết serial với thùng | Mã thùng, serial, người đóng gói và thời điểm |

Khi tìm SN-001, người có quyền sẽ thấy toàn bộ dòng thời gian trong phạm vi được phép. Báo cáo phải phân biệt sản phẩm đạt ngay lần đầu với sản phẩm đạt sau sửa chữa. Giữ nguyên lần đo lỗi giúp bộ phận chất lượng phân tích đúng nguyên nhân.

## 3. Bản đầu tiên sẽ làm được gì?

### 3.1. Các màn hình trọng tâm

| Màn hình | Trải nghiệm đề xuất |
|---|---|
| Đăng nhập và tài khoản | Đăng nhập nội bộ, đổi mật khẩu, xem hồ sơ và đăng xuất khi bàn giao máy |
| User Management | Tìm theo mã hoặc tên, lọc theo trạng thái và vai trò, tạo, mở khóa, vô hiệu hóa |
| Role Management | Chọn vai trò bên trái, chỉnh ma trận quyền bên phải, xem thay đổi và người bị ảnh hưởng trước khi lưu |
| Phân công | Chọn người, vai trò, nhánh sản xuất, thời hạn và lý do. Có thể thu hồi trước hạn |
| Quyền hiệu lực | Chọn một người và một hành động để giải thích họ được phép làm gì, tại đâu và nhờ vai trò nào |
| Menu và tổ chức | Quản lý cây phạm vi tối thiểu, sắp xếp menu và ẩn nhóm không có chức năng được phép |
| Phiên và nhật ký | Xem phiên hoạt động, thu hồi phiên, tra cứu ai đã thay đổi quyền và thay đổi lúc nào |
| Giám sát Oracle | Xem tình trạng kết nối, độ trễ và mức sử dụng pool theo worker |

### 3.2. Ví dụ cần kiểm chứng trước khi mở rộng

NV01 là Engineer ở L01, Viewer ở L02 và được giao thay ca Line Leader tại L03 từ 08 giờ đến 16 giờ. Ma trận dưới đây là dữ liệu mô phỏng cho buổi duyệt thiết kế.

| Hành động lúc 10 giờ | L01 | L02 | L03 | L04 |
|---|---|---|---|---|
| Xem kết quả test | Có | Có | Có | Không |
| Sửa giới hạn đo | Có | Không | Không | Không |
| Duyệt làm lại theo quyền thay ca | Không | Không | Có | Không |

Đúng 16 giờ, quyền thay ca tại L03 hết hiệu lực. Một tab mở từ 15 giờ 59 phút cũng phải bị từ chối khi gửi yêu cầu mới. Quyền Engineer ở L01 không lan sang L02. Hệ thống áp dụng cùng điều kiện cho danh sách, số tổng, chi tiết và file xuất.

Ba lớp kiểm soát gồm menu người dùng nhìn thấy, hành động được thực hiện và phạm vi dữ liệu được tác động. Máy chủ kiểm tra lại quyền trên đối tượng thật ở mỗi yêu cầu. Phase 1 dùng tình huống trên để thử phân quyền, chưa xây chức năng sửa giới hạn đo hoặc duyệt làm lại.

### 3.3. Định hướng giao diện

Ưu tiên máy tính tại xưởng, bảng dễ đọc và thao tác bằng bàn phím. Thanh trên hiển thị nhà máy, người đăng nhập và nút đổi người. Thanh bên nhóm các chức năng theo nghiệp vụ. Khu vực chính đặt bộ lọc và thao tác thường dùng phía trên bảng. Mỗi trạng thái có chữ kèm màu.

Màn hình văn phòng ưu tiên tìm kiếm và so sánh nhiều dòng. Màn hình tại trạm ở giai đoạn sau ưu tiên ô quét mã, kết quả lớn, lý do bị chặn và bước tiếp theo. Đề xuất tiếng Việt và tiếng Anh, dự phòng thêm ngôn ngữ theo nhà máy.

## 4. Kiến trúc đề xuất và quyết định B2

Ý tưởng ban đầu cân nhắc hai hướng. Phương án A dùng Django ORM cho tài khoản và Helper cho sản xuất. Phương án B dùng Helper cho mọi truy cập Oracle. **Dự án đã chọn B2**, trong đó MES tự quản lý danh tính, phiên Web và quyền. Django đảm nhiệm giao diện Web, xử lý yêu cầu, biểu mẫu, CSRF và các công cụ băm, kiểm tra mật khẩu.

```mermaid
flowchart TD
    Browser[Trình duyệt tại văn phòng và nhà máy] --> Web[Django Web]
    Web --> Services[Dịch vụ MES và kiểm tra quyền]
    Services --> Repos[Repository theo nghiệp vụ]
    Repos --> Helper[Python_OracleDbHelper]
    Helper --> DB[(Oracle Database)]
    Station[PC Test trong tương lai] -.-> API[API tiếp nhận kết quả]
    API -.-> Services
```

Đề xuất triển khai một ứng dụng Django chia theo module. Mỗi module sử dụng chung cơ chế xác thực, phân quyền và nhật ký. Các thành phần giao diện dự kiến gồm Django Templates, Bootstrap và HTMX. Cần chốt hệ điều hành, phiên bản Oracle và cấu hình triển khai trong TASK-00.

### Vai trò của Python_OracleDbHelper

| Khả năng | Ứng dụng trong MES |
|---|---|
| Pool và session đọc | Tra cứu hồ sơ, quyền, danh mục. Trả kết nối sau truy vấn, không giữ suốt ca làm việc |
| Transaction | Tạo User, gán Role và ghi audit trong cùng giao dịch. Nếu một bước lỗi, hủy cả thay đổi |
| Bind và batch | Truy vấn theo bộ lọc, nhập dữ liệu hàng loạt khi có chức năng import |
| Procedure và REF CURSOR | Tích hợp nghiệp vụ Oracle hiện hữu khi đã kiểm tra quyền và ranh giới commit |
| Streaming | Xuất báo cáo lớn theo phạm vi được phép |
| Health check và pool stats | Phân biệt sự cố kết nối với tình trạng chờ pool |

[Python_OracleDbHelper](https://github.com/DoManh2404/Python_OracleDbHelper) tiếp tục là thư viện dùng chung độc lập. Quy tắc phân quyền và xử lý sản xuất thuộc ứng dụng MES. Việc có thể kết nối nhiều database không bảo đảm một giao dịch có thể rollback trên nhiều hệ thống.

## 5. Lộ trình sản phẩm dự kiến

| Giai đoạn | Module | Kết quả cần trình diễn |
|---|---|---|
| 1 | System Management | Tạo User, cấp quyền theo line, thu hồi phiên và truy nguyên thay đổi |
| 2 | Master Data | Quản lý Factory, Workshop, Line, Station, Model và dữ liệu nền cho quy trình |
| 3 | Production Planning, Production Control | Phát hành Work Order, nhận và chuyển công đoạn, chặn sai quy trình |
| 4 | Test Management, Quality Management | Nhận kết quả đo, xử lý NG, sửa chữa, kiểm tra lại và quản lý phiên bản giới hạn |
| 5 | Traceability, Material Management | Tra cứu theo serial, đối chiếu lô vật tư, BOM và lịch sử công đoạn |
| 6 | Equipment Management, Dashboard, Report Center | Quản lý thiết bị, theo dõi sản lượng, tỷ lệ đạt, sản lượng theo giờ và xuất báo cáo |
| Xuyên suốt | System Monitoring | Giám sát Oracle, theo dõi lỗi và đối soát giao dịch chưa rõ kết quả |

Đây là thứ tự phát triển đề xuất. Cần ghi nhận mã sự kiện, serial, trạm, thời điểm và người thực hiện ngay khi phát sinh giao dịch ở giai đoạn 3 để có dữ liệu truy xuất ở giai đoạn 5. Các giai đoạn trên là lộ trình sản phẩm. Riêng giai đoạn 1 có [22 TASK triển khai và nghiệm thu](README.md#qa).

## 6. Khi nào có thể chuyển từ quản trị sang sản xuất?

Buổi nghiệm thu Phase 1 nên trình diễn được năm tình huống sau bằng dữ liệu thử.

1. Admin tạo tài khoản kèm phân công. Nếu ghi nhật ký thất bại thì không còn tài khoản tạo dở.
2. NV01 thấy đúng dữ liệu từng line như ma trận mẫu, kể cả khi truy cập trực tiếp hoặc xuất báo cáo.
3. Quyền thay ca tự hết hạn. Thu hồi quyền có hiệu lực ở yêu cầu tiếp theo trên cả tab cũ.
4. Operator bàn giao máy. Người sau không xem được dữ liệu riêng của người trước và hành động được ghi đúng danh tính.
5. Khi Oracle gián đoạn, ứng dụng ngăn thao tác cần xác thực và cung cấp mã đối soát nếu chưa rõ kết quả ghi.

Trước khi chốt thiết kế, cần xác nhận nguồn nhân viên, cấu trúc nhà máy, cơ chế ủy quyền, hạ tầng Oracle và tải giờ đổi ca. Dùng [phiếu lựa chọn TASK-00](TASK-00.md) để ghi các quyết định. Các ví dụ trong đề xuất không thay thế dữ liệu thực tế của nhà máy.
