# Release Notes – Clinic Appointment System (An Tâm)

**Phiên bản:** 1.0.0  
**Môn học:** Công nghệ phần mềm – Lớp CNPM 23SPT  
**Giảng viên:** Vũ Thị Trà  
**Nhóm:** 08  
**Mã nguồn:** https://github.com/quanlee1352005/clinic_appointment

## 1. Thông tin nhóm

| STT | Họ và tên | MSSV | Công việc đảm nhận | % đóng góp |
|-----|-----------|------|--------------------|------------|
| 1 | Lê Anh Quân | 3120223155 | Phân tích yêu cầu và viết User Story; thiết kế CSDL và DB scripts; lập trình giao diện (React) và API (Node.js, Express); kiểm thử; viết tài liệu | 100% |

## 2. Nội dung bản phát hành

**Bệnh nhân**
- Xem dịch vụ và bác sĩ; đăng ký, đăng nhập, đăng xuất.
- Đặt, xem và hủy lịch hẹn; xem lý do khi lịch bị từ chối hoặc hủy.
- Tư vấn trực tuyến với nhân viên phòng khám.

**Nhân viên phòng khám**
- Đăng nhập bằng tài khoản riêng; xem tổng quan công việc.
- Xác nhận, từ chối, hủy, đánh dấu hoàn thành hoặc không đến.
- Quản lý ca làm và ngày nghỉ của bác sĩ; trả lời và kết thúc tư vấn.

**Chưa có:** tạo tài khoản nhân viên qua giao diện, thông báo email/SMS, đổi/dời lịch, đặt lại mật khẩu, quản lý danh mục dịch vụ/bác sĩ qua giao diện.

## 3. Cách chạy Source Code

### 3.1. Yêu cầu môi trường
- Node.js 20 trở lên và npm
- MySQL 8.0.16 trở lên (hoặc MariaDB 10.5+)
- Git

### 3.2. Tải mã nguồn

```bash
git clone https://github.com/quanlee1352005/clinic_appointment.git
cd clinic_appointment
npm install
```

### 3.3. Tạo cơ sở dữ liệu
Chạy toàn bộ file `clinic_appointment.sql` trong phpMyAdmin (hoặc công cụ MySQL khác).

### 3.4. Cấu hình
Sao chép `.env.example` thành `.env` và sửa theo MySQL trên máy:

```env
PORT=3001
DB_HOST=127.0.0.1
DB_PORT=3306
DB_USER=root
DB_PASSWORD=
DB_NAME=clinic_appointment
```

### 3.5. Tạo tài khoản nhân viên và chạy

```bash
npm run create-staff -- nhanvien@antam.vn "Lễ tân An Tâm" "MatKhau-It-Nhat-10-Ky-Tu"
npm run dev
```

| Thành phần | Địa chỉ |
|------------|---------|
| Bệnh nhân | http://localhost:5173 |
| Nhân viên | http://localhost:5173/#staff |
| Kiểm tra API | http://localhost:3001/api/health |

## 4. Unit Test

- **Công cụ:** Vitest
- **File test:** `tests/hashToken.test.js`
- **Chức năng:** hàm `hashToken()` trong `server/auth.js`

```bash
npm test
```

**Kết quả mong đợi:** 1 file test đạt, 14/14 test đạt (11 test case TC01–TC11). Không cần MySQL hay file `.env`.
