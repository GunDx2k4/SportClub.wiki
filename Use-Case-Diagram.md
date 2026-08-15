# Sơ đồ Use Case Tổng thể (Use Case Diagram)
**Dự án:** Hệ thống Quản lý Sân chơi Thể thao (Mobile-First SaaS)
**Ngày cập nhật:** 2026-08-15 | **Phiên bản:** MVP 1.0

---

## 1. Các Tác nhân (Actors)
Hệ thống có sự tham gia của 6 tác nhân chính (Bao gồm con người và hệ thống bên thứ 3):

1. **Khách hàng (Customer):** Người dùng App để tìm sân, đặt sân và đăng bài tìm đối thủ giao lưu.
2. **Lễ tân (Staff):** Nhân viên trực tiếp tại Cụm sân, thao tác xếp lịch và bán nước/bóng tại quầy.
3. **Chủ sân (Owner):** Chủ sở hữu Cụm sân, có toàn quyền thiết lập cấu hình giá, xem báo cáo doanh thu và can thiệp điều khiển thiết bị của Cụm sân mình.
4. **Admin Hệ thống (Super Admin):** Ban quản trị nền tảng SaaS, người duyệt hồ sơ đăng ký Cụm sân mới và quản lý Master Data toàn sàn.
5. **Hệ thống SePay:** Cổng trung gian cung cấp dịch vụ ngân hàng tự động (Webhook) để chốt đơn thanh toán QR.
6. **Thiết bị IoT (Smart Relay):** Hệ thống phần cứng (đèn sân, cửa từ) nhận lệnh bật tắt tự động.

---

## 2. Sơ đồ Use Case (Mermaid)

Sơ đồ dưới đây thể hiện bức tranh toàn cảnh (Big Picture) về những tính năng cốt lõi được định nghĩa trong Lean PRD.

```mermaid
flowchart LR
    %% Định nghĩa Actors (Hình tròn)
    Customer((🧑 Khách hàng))
    Owner((👨‍💼 Chủ sân))
    Staff((👱‍♂️ Lễ tân))
    Admin((👑 Super Admin))
    SePay((🏦 Hệ thống SePay))
    IoT((💡 Thiết bị IoT))

    %% System Boundary (Phạm vi hệ thống)
    subgraph System[Hệ thống SaaS Thể thao]
        
        %% Nhóm Use Case Khách hàng
        UC1([UC-01: Tìm kiếm sân trống])
        UC2([UC-02: Đặt sân Online & Offline])
        UC3([UC-03: Đăng bài / Bắt kèo giao lưu])
        
        %% Nhóm Use Case Thanh toán
        UC4([UC-04: Thanh toán mã VietQR])
        UC5([UC-05: Xử lý Webhook SePay])
        
        %% Nhóm Use Case Quản lý Cụm sân
        UC6([UC-06: Quản lý Lịch biểu Drag & Drop])
        UC7([UC-07: POS Bán hàng - Bán lẻ/Ghi nợ])
        UC8([UC-08: Quản lý Bảng giá & Thiết lập sân])
        UC9([UC-09: Xem báo cáo doanh thu Cụm sân])
        
        %% Nhóm Use Case Phần cứng
        UC10([UC-10: Điều khiển Đèn tự động])
        
        %% Nhóm Use Case Admin Nền tảng
        UC11([UC-11: Duyệt hồ sơ Cụm sân mới])
        UC12([UC-12: Quản lý Master Data - Môn thể thao])
        UC13([UC-13: Thống kê Doanh thu Toàn sàn])
    end

    %% Mối quan hệ của Khách hàng
    Customer ---> UC1
    Customer ---> UC2
    Customer ---> UC4
    Customer ---> UC3
    
    %% Include: Đặt sân hoặc Mua lẻ đều có thể dẫn tới Thanh toán QR
    UC2 -.->|<< include >>| UC4
    UC7 -.->|<< include >>| UC4

    %% Mối quan hệ của Lễ tân (Giới hạn tại 1 Cụm sân)
    Staff ---> UC6
    Staff ---> UC7
    Staff ---> UC2

    %% Mối quan hệ của Chủ sân (Toàn quyền 1 Cụm sân)
    Owner ---> UC6
    Owner ---> UC7
    Owner ---> UC8
    Owner ---> UC9
    Owner ---> UC10

    %% Mối quan hệ của Super Admin (Toàn quyền hệ thống)
    Admin ---> UC11
    Admin ---> UC12
    Admin ---> UC13

    %% Mối quan hệ của Hệ thống bên thứ 3
    UC4 --->|Yêu cầu giao dịch| SePay
    SePay --->|Gửi Webhook ting ting| UC5
    
    %% Tác động dây chuyền trong hệ thống
    UC5 -.->|Tự động Xác nhận Đơn| UC2
    UC2 -.->|Kích hoạt hẹn giờ| UC10
    
    %% Điều khiển phần cứng
    UC10 --->|Gửi lệnh Bật/Tắt| IoT
```

---

## 3. Danh sách Use Case cốt lõi

| Mã UC | Tên Use Case | Tác nhân chính | Mô tả (Cập nhật theo Lean PRD) |
|---|---|---|---|
| **UC-01** | Tìm kiếm sân trống | Khách hàng | Khách xem bản đồ/danh sách Cụm sân, lọc sân trống theo thời gian thực (GPS). |
| **UC-02** | Đặt sân (Online/Offline) | Khách hàng, Lễ tân | Khách tự đặt trên App (Online) hoặc Lễ tân tạo đơn cho khách vãng lai (Offline). Lock sân tạm thời 5 phút. |
| **UC-03** | Đăng bài / Bắt kèo | Khách hàng | Khách tạo Request tìm đối thủ tại một `venue_id` cụ thể, kèm theo trạng thái Đã có sân/Chưa có sân. |
| **UC-04** | Thanh toán mã VietQR | Khách hàng | Sinh mã QR động chứa `amount` và cú pháp chuyển khoản tương ứng với Đơn sân hoặc Đơn POS. |
| **UC-05** | Xử lý Webhook SePay | Hệ thống (SePay) | Bắt tín hiệu tiền vào tài khoản để cập nhật `TRANSACTIONS` đa hình (Polymorphic) và chốt đơn tự động. |
| **UC-06** | Quản lý Lịch biểu | Chủ sân, Lễ tân | Giao diện Calendar trên Mobile. Lễ tân kéo/thả để đổi sân, xử lý hủy đơn và hoàn cọc. |
| **UC-07** | POS Bán hàng | Chủ sân, Lễ tân | Bán nước/bóng. Có 2 luồng: Bán đứt (Tạo Hóa đơn `ORDERS` lẻ) hoặc Ghi nợ (Gắn `booking_id` để khách thanh toán gộp cuối giờ). |
| **UC-08** | Cấu hình Sân & Bảng giá | Chủ sân | Tạo loại sân, sân vật lý, thiết lập quy tắc giá linh hoạt (Khung giờ vàng, Cuối tuần). |
| **UC-09** | Báo cáo Doanh thu (Owner) | Chủ sân | Chủ sân xem thống kê tỷ lệ lấp đầy và doanh thu của riêng cụm sân mình (Multi-tenant). |
| **UC-10** | Điều khiển Đèn tự động | Hệ thống, Chủ sân | Tự động Bật/Tắt điện sân dựa theo ca đã đặt. Bắn tín hiệu xuống Relay IoT. |
| **UC-11** | Duyệt Cụm sân mới | Super Admin | Cập nhật `status` của `VENUES` (Pending -> Approved) để Cụm sân được hiển thị lên App Khách hàng. |
| **UC-12** | Quản lý Master Data | Super Admin | Quản lý danh mục `SPORT_TYPES` chung cho toàn hệ thống (Bóng đá, Cầu lông, Pickleball,...). |
| **UC-13** | Doanh thu Toàn sàn | Super Admin | Thống kê số lượng Booking, tổng luân chuyển tiền tệ toàn nền tảng để tính phí SaaS/Hoa hồng. |
