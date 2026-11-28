# Bảng kiểm kê màn hình — SecureLearn (BTl-24)

Theo **Hướng dẫn đề tài BTl-24**: bảng kiểm kê màn hình là **bắt buộc trước khi viết mã**. Nguyên tắc phạm vi: **độ đầy đủ của nghiệp vụ > số lượng giao diện**; "3 giao diện/vai trò" chỉ là ngưỡng tối thiểu.

| Nhóm | Số màn |
|---|---|
| Khách | 3 |
| Sinh viên | 5 |
| Giảng viên | 5 |
| Quản trị viên | 3 |
| Màn hình dùng chung (bổ sung) | 8 |
| **Tổng tệp HTML** | **24** |

## 1. Bảng kiểm kê bắt buộc (16 màn)

| # | Vai trò | Mục tiêu | Nhiệm vụ | Màn hình | Tệp | CRUD / Trạng thái | Người phụ trách |
|---|---|---|---|---|---|---|---|
| 1 | Khách | Giới thiệu & xem thử | Xem khóa học, mô phỏng tấn công mẫu, góp ý | Trang chủ | `index.html` | R | Trần Thị Mai |
| 2 | Khách | Giới thiệu & xem thử | Xem minh họa một cuộc tấn công phishing/brute-force | Xem mô phỏng mẫu | `visitor-attack-preview.html` | R | Lê Châu An |
| 3 | Khách | Giới thiệu & xem thử | Đề xuất chủ đề bảo mật cần bổ sung | Góp ý chủ đề | `visitor-topic-feedback.html` | C/R | Trần Thị Mai |
| 4 | Sinh viên | Theo dõi tiến độ | Xem điểm, mức hoàn thành | Bảng điều khiển SV | `student-dashboard.html` | R | Trần Thị Mai |
| 5 | Sinh viên | Hiểu tấn công/phòng thủ | Xem mô phỏng từng bước, chọn dữ liệu đầu vào | Attack Simulation | `student-attack-sim.html` | C/R | Lê Châu An |
| 6 | Sinh viên | Tăng nhận thức bảo mật | Nhận diện email/liên kết lừa đảo | Security Awareness | `student-security-awareness.html` | C/R/U — Nộp | Trần Thị Mai |
| 7 | Sinh viên | Hiểu mã hóa/xác thực | Thử mã hóa, xem ma trận xác thực | Crypto & Auth Lab | `student-crypto-auth.html` | C/R/U — Lưu | Lê Châu An |
| 8 | Sinh viên | Phòng thủ & ôn tập | Checklist phòng thủ, flashcard thuật ngữ | Phòng thủ & checklist | `student-defense-guide.html` | R | Trần Thị Mai |
| 9 | Giảng viên | Tổng quan lớp | Tổng quan lớp, chương, mức hoàn thành | Bảng điều khiển GV | `teacher-dashboard.html` | R | Trần Thị Mai |
| 10 | Giảng viên | Dựng học liệu | Dựng kịch bản tấn công/phòng thủ từng bước | Xây tình huống mô phỏng | `teacher-attack-scenario-build.html` | C/R/U | Lê Châu An |
| 11 | Giảng viên | Dựng học liệu | Tạo bài tập nhận thức kèm đáp án giải thích | Xây bài tập | `teacher-exercise-build.html` | C/R/U/D — Vô hiệu hóa | Lê Châu An |
| 12 | Giảng viên | Chấm & phản hồi | Duyệt bài nộp, chấm điểm, nhận xét | Chấm bài | `teacher-grading.html` | R/U — Đang chờ/Đạt/Chưa đạt | Trần Thị Mai |
| 13 | Giảng viên | Phân tích lớp | Báo cáo năng lực bảo mật theo chương/tình huống | Phân tích lớp | `teacher-class-analysis.html` | R | Lê Châu An |
| 14 | Quản trị viên | Quản lý & cấu hình | Quản trị tổng quan hệ thống | Bảng điều khiển Admin | `admin-dashboard.html` | R | Trần Thị Mai |
| 15 | Quản trị viên | Quản lý & cấu hình | Quản lý tài khoản SV/GV, phân quyền | Quản lý người dùng | `admin-user-management.html` | C/R/U/D — Vô hiệu hóa | Trần Thị Mai |
| 16 | Quản trị viên | Quản lý & cấu hình | Cấu hình bộ tình huống mẫu, chương trình học, quyền | Cấu hình tình huống | `admin-scenario-config.html` | C/R/U | Lê Châu An |

## 2. Màn hình dùng chung (8 màn bổ sung)

| # | Nhóm | Màn hình | Tệp | CRUD / Trạng thái | Người phụ trách |
|---|---|---|---|---|---|
| 17 | Xác thực | Đăng nhập | `login.html` | C/R — Lỗi đăng nhập | Trần Thị Mai |
| 18 | Xác thực | Đăng ký | `register.html` | C — Kiểm tra hợp lệ | Trần Thị Mai |
| 19 | Xác thực | Quên mật khẩu | `forgot-password.html` | C/U — Thành công/Lỗi | Lê Châu An |
| 20 | Tài khoản | Hồ sơ cá nhân | `profile.html` | R/U | Lê Châu An |
| 21 | Tài khoản | Cài đặt | `settings.html` | R/U | Lê Châu An |
| 22 | Thông báo | Thông báo | `notifications.html` | R/U — Đánh dấu đã đọc | Trần Thị Mai |
| 23 | Lỗi | 403 Forbidden | `403.html` | R | Lê Châu An |
| 24 | Lỗi | 404 Not Found | `404.html` | R | Lê Châu An |

## 3. Bao phủ trạng thái bắt buộc

Mỗi màn hình phải có các trạng thái phù hợp: **Đang tải · Rỗng · Thành công · Lỗi · Vô hiệu hóa · Đang chờ · Bị từ chối · Hoàn thành · Đã hủy/Lưu trữ**. Khi hoàn thành mỗi màn, ghi rõ các trạng thái đã triển khai vào README.

## 4. Định nghĩa hoàn thành mỗi màn hình

- [ ] Bản mô phỏng Figma/Canva
- [ ] HTML ngữ nghĩa
- [ ] CSS hoàn chỉnh + Responsive
- [ ] Tương tác JavaScript
- [ ] Kiểm tra hợp lệ biểu mẫu
- [ ] Dữ liệu mock API / JSON
- [ ] Trạng thái rỗng + tải/lỗi khi hợp lý
- [ ] Khả năng tiếp cận cơ bản
- [ ] PR đã review, merge `dev`
- [ ] Video OBS giảng giải + chứng minh "làm lại được"
- [ ] README / bảng kiểm kê cập nhật

## 5. Điểm nhấn sáng tạo (mục 11 — tối thiểu 3 cách truyền đạt)

| # | Cách truyền đạt | Màn hình |
|---|---|---|
| 1 | Mô phỏng tấn công/phòng thủ từng bước (mũi tên, tiến/lùi, phòng thủ tương ứng) | `student-attack-sim.html` |
| 2 | Bài nhận thức bảo mật dạng tình huống (trắc nghiệm + giải thích) | `student-security-awareness.html` |
| 3 | Phòng thí nghiệm mã hóa & xác thực tương tác | `student-crypto-auth.html` |
| 4 | Flashcard + đố nhanh thuật ngữ bảo mật | `student-defense-guide.html` |

## 6. Luồng end-to-end theo từng sinh viên (bắt buộc)

| Sinh viên | Luồng sở hữu | Các màn đi qua |
|---|---|---|
| Trần Thị Mai | Làm bài nhận thức → chấm → xem điểm | `login` → `student-dashboard` → `student-security-awareness` → `teacher-grading` → `student-dashboard` |
| Lê Châu An | Dựng tình huống → mô phỏng → phân tích | `login` → `teacher-attack-scenario-build` → `student-attack-sim` → `teacher-class-analysis` |

## 7. Ghi chú

- Tên tệp giữ nguyên đúng theo hướng dẫn đề tài, không tự đổi.
- Với dữ liệu nghiệp vụ, thao tác Xóa thay bằng Hủy / Lưu trữ / Vô hiệu hóa / Đóng khi phù hợp.
- Cột **Người phụ trách** khớp với [team-assignment.md](team-assignment.md).
