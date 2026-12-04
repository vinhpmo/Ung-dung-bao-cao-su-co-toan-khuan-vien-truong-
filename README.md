# BÁO CÁO SỰ CỐ KHUÔN VIÊN TRƯỜNG

<h2 align="center">
    <a href="https://dainam.edu.vn/vi/khoa-cong-nghe-thong-tin">
        🎓 Faculty of Information Technology (DaiNam University)
    </a>
</h2>

<h2 align="center">
    ỨNG DỤNG TRA CỨU THỜI TIẾT ONLINE 
</h2>

<div align="center">
    <p align="center">
        <img src="docs/aiotlab_logo.png" alt="AIoTLab Logo" width="170"/>
        <img src="docs/fitdnu_logo.png" alt="FIT Logo" width="180"/>
        <img src="docs/dnu_logo.png" alt="DaiNam University Logo" width="200"/>
    </p>

[![AIoTLab](https://img.shields.io/badge/AIoTLab-green?style=for-the-badge)](https://www.facebook.com/DNUAIoTLab)
[![Faculty of Information Technology](https://img.shields.io/badge/Faculty%20of%20Information%20Technology-blue?style=for-the-badge)](https://dainam.edu.vn/vi/khoa-cong-nghe-thong-tin)
[![DaiNam University](https://img.shields.io/badge/DaiNam%20University-orange?style=for-the-badge)](https://dainam.edu.vn)

</div>

## 1. Giới thiệu hệ thống

**Báo cáo sự cố khuôn viên trường** là hệ thống hỗ trợ ghi nhận, quản lý và theo dõi các sự cố về cơ sở vật chất trong khuôn viên trường Đại học Đại Nam.

**Các chức năng chính:**
- Đăng nhập, đăng ký và phân quyền người dùng.
- Gửi báo cáo sự cố kèm hình ảnh và vị trí.
- Tiếp nhận, phân công và theo dõi tiến độ xử lý sự cố.
- Hiển thị vị trí sự cố trên bản đồ.
- Thống kê tình trạng sự cố qua Dashboard.
- Đăng ký và quản lý yêu cầu đặt phòng.
- Thông báo và nhắn tin giữa người dùng và kỹ thuật viên.

## 🔧 2. Công nghệ & Ngôn ngữ sử dụng

- React Native 0.76.5
- Expo 52
- Node.js
- Express.js 4
- MySQL
- Leaflet.js / React Leaflet
- JWT / bcryptjs
- Nodemailer

## 🚀 3. Một số hình ảnh

### Giao diện đăng nhập
![Client Interface](docs/dang nhap.png)

### Giao diện đăng ký
![Register](docs/images/register.png)

### Dashboard thống kê sự cố
![Dashboard](docs/images/dashboard.png)

### Giao diện tạo báo cáo sự cố
![Incident Report](docs/images/incident-report.png)

### Bản đồ hiển thị vị trí sự cố
![Map](docs/images/map.png)

### Giao diện thông báo và nhắn tin
![Notification](docs/images/notification-chat.png)

### Giao diện đăng ký đặt phòng
![Room Booking](docs/images/room-booking.png)

## 📝 4. Các bước cài đặt

### 1) Clone project
```bash
git clone <repository-url>
cd <project-folder>
```

### 2) Cài đặt Database

- Cài đặt và khởi động MySQL.
- Tạo cơ sở dữ liệu theo file `database/schema.sql`.

**Lưu ý:** File `schema.sql` có thể xóa và tạo lại các bảng cũ. Hãy sao lưu dữ liệu trước khi chạy.

### 3) Chạy Backend
```bash
cd backend
copy .env.example .env
npm install
npm run dev
```

### 4) Chạy Frontend

Mở terminal mới:
```bash
cd frontend
npm install
npx expo start --web
```

Truy cập địa chỉ được Expo cung cấp để sử dụng hệ thống.

## 📞 5. Liên hệ

Nếu có thắc mắc hoặc cần hỗ trợ, vui lòng liên hệ:
```bash
📍 Địa chỉ: Hà Đông, Hà Nội

📧 Email: vinhvh010204@gmail.com

📞 Điện thoại: 0876227692
