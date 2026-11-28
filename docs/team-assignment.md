# Phân công công việc — Team Starbucks

## 1. Thành viên

| Thành viên | Vai trò | Luồng end-to-end sở hữu |
|---|---|---|
| Trần Thị Mai | Nhóm trưởng | Làm bài nhận thức → chấm → xem điểm |
| Lê Châu An | Thành viên | Dựng tình huống → mô phỏng → phân tích |

## 2. Màn hình phụ trách

Danh sách đầy đủ (mục tiêu, CRUD/trạng thái): xem [screen-list.md](screen-list.md).

| Trần Thị Mai (12 màn) | Lê Châu An (12 màn) |
|---|---|
| `index.html` | `visitor-attack-preview.html` |
| `visitor-topic-feedback.html` | `student-attack-sim.html` |
| `student-dashboard.html` | `student-crypto-auth.html` |
| `student-security-awareness.html` | `teacher-attack-scenario-build.html` |
| `student-defense-guide.html` | `teacher-exercise-build.html` |
| `teacher-dashboard.html` | `teacher-class-analysis.html` |
| `teacher-grading.html` | `admin-scenario-config.html` |
| `admin-dashboard.html` | `forgot-password.html` |
| `admin-user-management.html` | `profile.html` |
| `login.html` | `settings.html` |
| `register.html` | `403.html` |
| `notifications.html` | `404.html` |

## 3. Quy ước làm việc

- `main` ổn định; `dev` tích hợp; mỗi màn một nhánh `feature/<ten-man>` → PR → review chéo → merge `dev`.
- Commit message: `feat: ...`, `fix: ...`, `docs: ...`.
- Quản lý việc trên Trello/Notion; mỗi thẻ ghi rõ màn hình, người phụ trách, hạn.
- Video OBS giảng giải cho từng luồng end-to-end.

## 4. Mốc 1 — hạn 23:59 06/12/2026

| Công việc | Người phụ trách | Hạn |
|---|---|---|
| Chốt đề tài trên LMS | Trần Thị Mai | 06/12/2026 |
| Repo GitHub (`main` + `dev`) và cập nhật link lên LMS | Trần Thị Mai | 06/12/2026 |
| Bảng kiểm kê + đề xuất (README, proposal, team-assignment, screen-list) | Trần Thị Mai | 06/12/2026 |
| Thiết kế Figma/Canva 16 màn bắt buộc + 8 màn dùng chung | Cả hai (Mai: Khách trừ attack-preview, SV dashboard/awareness/defense, GV dashboard/grading, Admin dashboard/user-mgmt; An: attack-preview, sim, crypto, build ×2, class-analysis, admin-config + shared) | 06/12/2026 |
| Cập nhật `design/figma-link.txt` | Lê Châu An | 06/12/2026 |
| Tạo thẻ công việc trên Bảng công việc LMS | Trần Thị Mai | 06/12/2026 |
