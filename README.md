# BÁO CÁO SỰ CỐ KHUÔN VIÊN TRƯỜNG

<h2 align="center">
    <a href="https://dainam.edu.vn/vi/khoa-cong-nghe-thong-tin">
        🎓 Faculty of Information Technology – DaiNam University
    </a>
</h2>

<div align="center">

**HỆ THỐNG BÁO CÁO VÀ GIÁM SÁT SỰ CỐ CƠ SỞ VẬT CHẤT**

[![React Native](https://img.shields.io/badge/React%20Native-0.76.5-blue?style=for-the-badge)](https://reactnative.dev/)
[![Node.js](https://img.shields.io/badge/Node.js-Backend-green?style=for-the-badge)](https://nodejs.org/)
[![MySQL](https://img.shields.io/badge/MySQL-Database-orange?style=for-the-badge)](https://www.mysql.com/)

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
![Login](docs/images/login.png)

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

**Khoa Công nghệ Thông tin – Trường Đại học Đại Nam**

**Đề tài:** Báo cáo sự cố khuôn viên trường

© 2026 – Hệ thống báo cáo sự cố khuôn viên trường

