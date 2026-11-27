# Đề xuất dự án — SecureLearn

## 1. Thông tin chung

- **Tên đề tài:** SecureLearn — Nền tảng học trực tuyến an toàn
- **Môn học:** CSE122
- **Nhóm:** Team Starbucks (`teamstarbuckss`)
- **Thành viên:** Trần Thị Mai (nhóm trưởng), Lê Châu An

## 2. Đặt vấn đề

Học trực tuyến ngày càng phổ biến, kéo theo yêu cầu bảo vệ dữ liệu người dùng, học liệu và kết quả học tập. Nhiều hệ thống LMS hiện có chưa chú trọng phân quyền chặt chẽ và bảo mật tài khoản. SecureLearn hướng tới một nền tảng học tập đơn giản nhưng an toàn: phân quyền rõ ràng theo vai trò, kiểm soát truy cập học liệu và ghi nhật ký hoạt động.

## 3. Đối tượng người dùng

| Vai trò | Mô tả |
|---|---|
| Khách | Người chưa đăng nhập: xem thông tin, tìm hiểu khóa học, đăng ký/đăng nhập |
| SV | Học viên: học bài giảng, làm bài tập, kiểm tra, xem điểm |
| GV | Giảng viên: quản lý khóa học, học liệu, bài tập, chấm điểm |
| Admin | Quản trị viên: quản lý người dùng, phân quyền, cấu hình hệ thống |

## 4. Phạm vi dự án

### Trong phạm vi

- Đăng ký / đăng nhập, quản lý hồ sơ và mật khẩu.
- Xem khóa học, bài giảng, học liệu theo quyền.
- Nộp bài tập, làm bài kiểm tra, xem kết quả.
- GV tạo khóa học, bài giảng, bài tập và chấm điểm.
- Admin quản lý người dùng, phân quyền và theo dõi nhật ký hoạt động.

### Ngoài phạm vi (dự kiến)

- Thanh toán trực tuyến.
- Ứng dụng di động native.
- Lớp học trực tuyến (video call).

## 5. Chức năng chính theo vai trò

- **Khách:** trang chủ, danh sách & chi tiết khóa học, đăng ký, đăng nhập, quên mật khẩu.
- **SV:** dashboard, khóa học của tôi, xem bài giảng, bài tập & nộp bài, bài kiểm tra, bảng điểm, hồ sơ cá nhân.
- **GV:** dashboard, quản lý khóa học, quản lý học liệu, bài tập & chấm điểm, bài kiểm tra, danh sách sinh viên.
- **Admin:** dashboard, quản lý người dùng, phân quyền, duyệt khóa học, nhật ký hoạt động, cấu hình hệ thống.

Chi tiết từng màn hình xem tại [screen-list.md](screen-list.md).

## 6. Công nghệ dự kiến

> Cập nhật sau khi nhóm chốt phương án kỹ thuật.

- Frontend: đang cân nhắc
- Backend: đang cân nhắc
- Cơ sở dữ liệu: đang cân nhắc

## 7. Tiêu chí thành công

- Đủ 4 vai trò hoạt động đúng phân quyền.
- Luồng chính (đăng nhập → học → nộp bài → chấm điểm) chạy được xuyên suốt.
- Giao diện nhất quán với thiết kế Figma/Canva.
- Tài liệu đầy đủ và cập nhật theo từng mốc.
