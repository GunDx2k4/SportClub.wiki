# Lean PRD (Product Requirements Document)
**Sản phẩm:** Nền tảng Đặt Sân & Giao lưu Thể thao (Mobile-First SaaS)
**Ngày tạo:** 2026-08-15 | **Phiên bản:** MVP 1.0

---

## 1. Tầm nhìn Sản phẩm (Product Vision)
Biến hệ thống từ một "Công cụ đặt lịch khô khan" thành một **Hệ sinh thái số hóa toàn diện** cho ngành thể thao phong trào. Giải quyết 3 bài toán lõi:
- **Khách hàng:** Tìm sân siêu tốc, thanh toán minh bạch, dễ dàng tìm kiếm đối thủ cọ xát.
- **Chủ sân:** Giải phóng sức lao động, chống thất thoát doanh thu (tiền sân, tiền nước), và tự động hóa vận hành phần cứng (IoT).
- **Mục tiêu MVP (3 tháng):** Ra mắt luồng Đặt sân - Thanh toán (SePay) và Quản lý Lịch biểu.

## 2. Đối tượng Người dùng (User Personas)
1. **Khách hàng (Customer):** Nam/Nữ 16-40 tuổi. Hay chơi thể thao. Nỗi đau lớn nhất là tìm sân rất khó, không biết sân nào và giờ nào còn trống lịch, ghét việc phải gọi điện hoặc nhắn tin hỏi từng sân.
2. **Chủ sân (Owner):** 30-55 tuổi. Đang quản lý hoàn toàn bằng tay, chưa có hệ thống quản lý tập trung. Mong muốn tối ưu hóa việc quản lý lịch trống, tránh trùng lịch (double-booking) và theo dõi doanh thu một cách tự động thay vì phụ thuộc vào Lễ tân.
3. **Lễ tân (Staff):** 18-25 tuổi. Cần thao tác cực nhanh trên điện thoại để xếp lịch và bán nước lúc đông khách.
4. **Admin Hệ thống (Super Admin):** Ban quản trị nền tảng SaaS. Quản lý việc phê duyệt Cụm sân mới, thiết lập dữ liệu gốc (Master Data) và giám sát doanh thu tổng toàn hệ thống.

---

## 3. Sơ đồ Luồng Người Dùng (User Flows)

### 3.1 Luồng Đặt Sân (Booking Flow - Customer & Staff)
*Luồng thao tác cốt lõi: Khách tự đặt qua App (Online) hoặc Lễ tân tạo đơn trực tiếp tại quầy (Offline).*

```mermaid
flowchart TD
    %% --- LUỒNG ONLINE (App Khách hàng) ---
    StartApp([Khách Mở App]) --> Search[Tìm sân trống]
    Search --> ClickBook[Bấm Đặt Sân]
    ClickBook --> Lock[Khóa sân 5 Phút]
    Lock --> ShowQR[Hiển thị Mã VietQR]
    ShowQR --> PayOnline{Khách quét mã?}
    PayOnline -->|Ting Ting| Webhook[Nhận Webhook SePay]
    PayOnline -->|Quá hạn| Timeout[Hủy đơn]
    Webhook --> Confirm[Chốt đơn & Đổi màu Lịch]

    %% --- LUỒNG OFFLINE (Walk-in / Gọi điện) ---
    StartWalkin([Khách đến tận nơi / Gọi điện]) --> AskStaff[Báo Lễ tân]
    AskStaff --> StaffBook[Lễ tân tạo Đơn Offline trên App/Web]
    StaffBook --> PayOffline[Khách đưa Tiền mặt hoặc tự Chuyển khoản]
    PayOffline --> StaffConfirm[Lễ tân xác nhận 'Đã thu tiền']
    StaffConfirm --> Confirm

    Confirm --> Zalo[Gửi Zalo ZNS Xác nhận]
    Zalo --> End([Giao sân cho Khách])
```

### 3.2 Luồng Quản lý & Vận hành (Owner/Staff Flow)
*Luồng thao tác quản trị nền tảng dành cho Chủ sân và Lễ tân (Quản lý Sân, Bảng giá, Lịch biểu, Bán hàng POS).*

```mermaid
flowchart TD
    StartOwner(["Chủ sân / Lễ tân Mở App"]) --> Menu{"Chọn nghiệp vụ"}
    
    %% 1. Thiết lập hệ thống (Chủ sân)
    Menu --> Setup["Cấu hình Sân Bãi"]
    Setup --> AddType["Thêm Môn thể thao và Loại sân"]
    AddType --> SetPrice["Thiết lập Bảng giá (Giờ vàng, Cuối tuần)"]
    
    %% 2. Quản lý Lịch (Lễ tân/Chủ)
    Menu --> Calendar["Lịch biểu (Calendar View)"]
    Calendar --> ManageBook["Click vào Đơn Đặt Sân"]
    ManageBook --> DragDrop["Kéo thả Đổi sân"]
    ManageBook --> Cancel["Hủy đơn và Xử lý Hoàn cọc"]
    
    %% 3. POS Bán hàng
    Menu --> POS["POS Bán hàng (Tại quầy)"]
    POS --> AddService["Chọn Mặt hàng (Nước, Bóng)"]
    AddService --> CheckMerge{"Ghi nợ vào Sân?"}
    CheckMerge -->|Ghi nợ| MergeBill["Cộng dồn vào Bill Đặt Sân"]
    CheckMerge -->|Mua lẻ| PayNow["Thu tiền ngay (Tiền mặt/QR)"]
    MergeBill --> Checkout["Thanh toán Tổng lúc ra về"]
    PayNow --> Checkout
    
    %% 4. Báo cáo
    Menu --> Dashboard["Báo cáo Tổng quan"]
    Dashboard --> Report["Phân tích Tỷ lệ lấp đầy và Doanh thu"]
```

### 3.3 Luồng Admin Hệ thống (Super Admin Flow)
*Luồng thao tác dành cho Quản trị viên nền tảng SaaS.*

```mermaid
flowchart TD
    StartAdmin(["Super Admin Đăng nhập"]) --> Menu{"Bảng điều khiển (Admin Panel)"}
    
    %% Quản lý Đối tác
    Menu --> ManageVenues["Quản lý Đối tác (Chủ sân)"]
    ManageVenues --> ReviewVenue["Xem hồ sơ Cụm sân đăng ký mới"]
    ReviewVenue --> Approve{"Duyệt đối tác?"}
    Approve -->|Duyệt| ActiveVenue["Cụm sân được hiển thị trên App"]
    Approve -->|Từ chối| RejectVenue["Yêu cầu chỉnh sửa thông tin"]
    
    %% Quản lý Dữ liệu
    Menu --> MasterData["Quản lý Master Data"]
    MasterData --> ManageSports["Thêm/Sửa Danh mục Môn thể thao"]
    
    %% Báo cáo Toàn sàn
    Menu --> SystemReport["Báo cáo Doanh thu Nền tảng"]
    SystemReport --> Revenue["Thống kê Tổng Giao dịch và Hoa hồng"]
    
    %% Quản lý Users
    Menu --> ManageUsers["Quản lý Người dùng"]
    ManageUsers --> BanUser["Khóa tài khoản (Khách bom sân nhiều lần)"]
```

---

## 4. Danh sách Tính năng Cốt lõi (Key Features MVP)
*Rút gọn từ các tài liệu FRD (001-007)*

- **App Khách hàng (User App):**
  - Xem sân trống theo thời gian thực dựa vào GPS.
  - Đặt sân 1-Chạm, nhận mã QR chuyển khoản tự động.
  - Bảng tin (Feed) Ghép kèo: Đăng bài tìm đối thủ, chat 1-1 chốt kèo.
- **App Quản lý (Owner App):**
  - Lịch biểu trực quan: Đổi sân bằng cách Kéo/Thả (Drag & Drop) ngay trên Mobile.
  - POS Mini: Bán nước, bán áo Bib gộp thẳng vào bill đặt sân để tính tổng tiền.
  - Báo cáo Doanh thu tổng quan.
- **Hệ thống ngầm (System):**
  - Tích hợp SePay tự động nhận diện tiền vào tài khoản để chốt Booking.
  - Tích hợp IoT bật/tắt đèn sân bóng chính xác theo giờ đã đặt.

---

## 5. Sơ đồ Thực thể Liên kết (ERD - Entity Relationship Diagram)
*Cấu trúc Cơ sở dữ liệu (Database Schema) sơ bộ để team Dev chuẩn bị thiết kế hệ thống.*

```mermaid
erDiagram
    %% Bounded Context: Identity & Access
    USERS {
        int id PK
        string phone "Unique (Login ID)"
        string password_hash
        string role "CUSTOMER, OWNER, STAFF, SUPER_ADMIN"
    }

    %% Bounded Context: Domain Profile
    MEMBERS {
        int id PK
        int user_id FK "Trỏ tới Identity USERS"
        int venue_id FK "Nullable: Chỉ dành cho Lễ tân (STAFF) để biết làm ở sân nào"
        string full_name
        string avatar_url
    }
    
    %% Bảng Danh mục Môn thể thao (Master Data)
    SPORT_TYPES {
        int id PK
        string name "Bóng đá, Cầu lông, Tennis"
        string icon_url
    }

    %% Bảng Cụm Sân (Một cơ sở lớn có nhiều sân nhỏ)
    VENUES {
        int id PK
        int owner_id FK "Trỏ tới MEMBERS (Owner Profile)"
        string name
        string address
        float lat "Vĩ độ GPS"
        float lng "Kinh độ GPS"
        string phone "Hotline liên hệ"
        string open_time "Giờ mở cửa (VD: 06:00)"
        string close_time "Giờ đóng cửa (VD: 23:00)"
        int deposit_percentage "Tỷ lệ cọc bắt buộc (%)"
        string status "PENDING, APPROVED, SUSPENDED"
        string cover_image_url "Ảnh bìa hiển thị"
        string description "Mô tả chung và tiện ích"
    }

    
    %% Bảng Phân loại Sân (Ví dụ: Sân 5 cỏ nhân tạo, Sân Pickleball)
    COURT_TYPES {
        int id PK
        int venue_id FK
        int sport_type_id FK "Môn thể thao"
        string name "Tên loại sân (VD: Sân 5 người)"
        string description "Mô tả"
    }

    %% Bảng Sân nhỏ bên trong (Ví dụ: Sân 1, Sân 2)
    COURTS {
        int id PK
        int venue_id FK
        int court_type_id FK "Thuộc loại sân nào"
        string name "Tên sân (Ví dụ: Sân 1)"
        string image_url "Ảnh chụp riêng của sân này"
        string status "ACTIVE, MAINTENANCE (Bảo trì)"
        string iot_device_id "Mã thiết bị Relay tắt mở đèn"
    }

    %% Bảng Quy tắc Giá linh hoạt theo khung giờ (Peak/Non-peak)
    COURT_PRICING {
        int id PK
        int court_type_id FK "Áp dụng giá theo Loại sân"
        string day_of_week "Thứ trong tuần (1-7) hoặc ALL"
        string start_time "Giờ bắt đầu (VD: 17:00)"
        string end_time "Giờ kết thúc (VD: 20:00)"
        float price_per_hour "Mức giá áp dụng"
    }

    %% Bảng Đơn đặt sân (Trái tim hệ thống)
    BOOKINGS {
        int id PK
        int venue_id FK "Lưu sẵn để query theo Cụm sân cho nhanh (Denormalized)"
        int customer_id FK "Nullable: Trống nếu khách vãng lai (Offline)"
        int court_id FK
        string booking_type "ONLINE, OFFLINE (Walk-in)"
        string customer_name "Tên khách vãng lai (Nếu có)"
        string customer_phone "SĐT khách vãng lai (Nếu có)"
        datetime start_time
        datetime end_time
        float total_amount "Tổng tiền cuối cùng"
        float deposit_amount "Tiền cọc yêu cầu"
        string status "PENDING, CONFIRMED, COMPLETED, CANCELLED"
    }

    %% Bảng Lịch sử Giao dịch (Thiết kế Đa hình - Polymorphic)
    TRANSACTIONS {
        int id PK
        int venue_id FK "Lưu sẵn để tính Doanh thu sân siêu tốc (Denormalized)"
        string reference_type "BOOKING hoặc ORDER"
        int reference_id "Lưu booking_id hoặc order_id"
        string payment_method "TRANSFER, CASH (Tiền mặt)"
        string sepay_reference "Nullable: Mã tham chiếu ngân hàng"
        float amount_paid "Số tiền thực nhận"
        datetime paid_at
    }

    %% Bảng Dịch vụ/Hàng hóa (Nước, Bóng)
    SERVICES {
        int id PK
        int venue_id FK
        string name "Nước Revive, Áo Bib"
        float price
        int stock_quantity "Tồn kho"
    }

    %% Bảng Đơn Hàng POS Bán lẻ (Bán Nước, Áo Bib)
    ORDERS {
        int id PK
        int venue_id FK
        int booking_id FK "Nullable: Ghi nợ vào Sân nếu có"
        float total_amount "Tổng tiền POS"
        string payment_status "PAID, UNPAID"
        datetime created_at
    }

    %% Bảng Chi tiết mặt hàng bán ra
    ORDER_ITEMS {
        int id PK
        int order_id FK
        int service_id FK
        int quantity "Số lượng mua"
        float price "Giá bán lúc xuất hóa đơn"
        float subtotal "Thành tiền"
    }

    %% Bảng Bài đăng tìm đối thủ (Mạng xã hội)
    MATCH_REQUESTS {
        int id PK
        int venue_id FK "Lọc bài đăng theo Cụm sân"
        int customer_id FK "Trỏ tới MEMBERS"
        int sport_type_id FK "Môn thể thao giao lưu"
        int booking_id FK "Nullable (Trống nếu chưa có sân)"
        string level "Yếu, Trung Bình, Khá"
        string share_type "50-50, Bao sân"
        datetime match_time
        string status "ACTIVE, CLOSED, EXPIRED"
    }

    %% QUAN HỆ GIỮA CÁC BẢNG (RELATIONSHIPS)
    USERS ||--o| MEMBERS : "Profile"
    MEMBERS ||--o{ VENUES : "Owner"
    VENUES ||--o{ MEMBERS : "Staff"
    
    SPORT_TYPES ||--o{ COURT_TYPES : "Phân loại"
    VENUES ||--o{ COURT_TYPES : "Có các loại sân"
    COURT_TYPES ||--o{ COURTS : "Sân vật lý"
    COURT_TYPES ||--o{ COURT_PRICING : "Bảng giá"
    
    MEMBERS ||--o{ BOOKINGS : "Đặt sân"
    COURTS ||--o{ BOOKINGS : "Ca đặt"
    VENUES ||--o{ BOOKINGS : "Lọc Đơn"
    
    VENUES ||--o{ SERVICES : "Dịch vụ"
    VENUES ||--o{ ORDERS : "Hóa đơn POS"
    BOOKINGS ||--o{ ORDERS : "Khách ghi nợ"
    ORDERS ||--o{ ORDER_ITEMS : "Chi tiết HĐ"
    SERVICES ||--o{ ORDER_ITEMS : "Mặt hàng"
    
    MEMBERS ||--o{ MATCH_REQUESTS : "Đăng kèo"
    SPORT_TYPES ||--o{ MATCH_REQUESTS : "Môn"
    BOOKINGS |o--o| MATCH_REQUESTS : "Gắn với sân"
    VENUES ||--o{ MATCH_REQUESTS : "Tại Cụm sân"
    
    BOOKINGS ||--o{ TRANSACTIONS : "Thanh toán"
    ORDERS ||--o{ TRANSACTIONS : "Thanh toán"
    VENUES ||--o{ TRANSACTIONS : "Lọc Doanh thu"
```

### Giải thích logic Database cốt lõi:
1. **Mô hình Đa bộ môn (Multi-Sports Hierarchy):** Cấu trúc `SPORT_TYPES` -> `COURT_TYPES` -> `COURTS` hỗ trợ hoàn hảo việc 1 Cụm sân kinh doanh nhiều môn, mỗi môn có nhiều loại sân với mức giá khác nhau. 
   - *Ví dụ:* Cụm sân A (`VENUES`) kinh doanh 2 môn (`SPORT_TYPES`): Bóng đá & Cầu lông.
   - Với môn Bóng đá, Chủ sân tạo 2 Loại sân (`COURT_TYPES`): "Sân 5 người" (Giá 300k/h) và "Sân 7 người" (Giá 500k/h).
   - Trong Loại "Sân 5 người" sẽ chứa 3 sân vật lý (`COURTS`): Sân 1, Sân 2, Sân 3. Cả 3 sân này tự động dùng chung bảng giá 300k/h.
2. **Thiết kế Multi-tenant:** Bảng `VENUES` (Cụm sân / Cơ sở) liên kết với `owner_id`. Một hệ thống SaaS cho phép nhiều Chủ sân khác nhau đăng ký và tự quản lý dữ liệu của cụm sân mình (Courts, Services, Bookings) mà không dính líu đến chủ khác.
3. **Quản lý Đụng độ (Concurrency):** Bảng `BOOKINGS` sẽ là nơi xảy ra tranh chấp. Dev cần đặt Index cho cặp `(court_id, start_time, end_time)` và dùng Row-level Lock khi update để chặn 2 người đặt trùng 1 sân.
4. **Mở rộng (Scalability):** Bảng `TRANSACTIONS` tách biệt với `BOOKINGS` giúp lưu trữ được nhiều lần chuyển khoản cho 1 đơn (Ví dụ: Cọc lần 1 bằng mã QR, ra sân thanh toán phần còn lại bằng tiền mặt).
5. **Multi-tenant Data Isolation (Denormalization):** Các bảng giao dịch cốt lõi (`BOOKINGS`, `TRANSACTIONS`, `ORDERS`, `COURTS`) đều gắn trực tiếp `venue_id`. Điều này giúp các câu lệnh Query thống kê (như `Tính tổng doanh thu`) chỉ cần `WHERE venue_id = X`, bỏ qua hoàn toàn các lệnh `JOIN` cồng kềnh.
6. **Audit Fields:** Toàn bộ các bảng trong thực tế khi Code sẽ được tự động gắn thêm các trường: `created_at`, `updated_at`, `deleted_at` (Soft Delete) dù không vẽ trên sơ đồ để tránh rối.
