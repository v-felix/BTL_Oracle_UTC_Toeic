
# Phân tích cơ sở dữ liệu Oracle - UTC TOEIC

## 1. Kiến trúc hệ thống

- Frontend: React 19 và Vite.
- Backend: ASP.NET Core 10.
- Database: Oracle Database 19c.
- Kết nối cơ sở dữ liệu: ODP.NET Core.

## 2. Phân nhóm các bảng dữ liệu

Hệ thống gồm 14 bảng:

- TOEIC_USERS, TOEIC_ROLES: Quản lý người dùng và vai trò.
- TOEIC_GROUPS, TOEIC_QUESTIONS, TOEIC_CHOICES: Quản lý ngân hàng câu hỏi.
- TOEIC_EXAMS, TOEIC_EXAM_ITEMS: Quản lý đề thi.
- TOEIC_ATTEMPTS, TOEIC_ANSWERS: Quản lý lượt thi và câu trả lời.
- TOEIC_LESSONS, TOEIC_VOCABULARY, TOEIC_SAVED_WORDS: Quản lý học liệu.
- TOEIC_AUDIT: Lưu nhật ký hệ thống.
- TOEIC_SCORE_SCALE: Quản lý thang điểm.

## 3. Xử lý nghiệp vụ bằng PL/SQL

Package PKG_TOEIC gồm:

- START_ATTEMPT: Khởi tạo lượt thi.
- SUBMIT_ATTEMPT: Nộp bài và chấm điểm.
- SCALED_SCORE: Quy đổi điểm TOEIC.

## 4. Các View và Trigger

View:
- VW_TOEIC_EXAM_SUMMARY
- VW_TOEIC_USER_PROGRESS

Trigger:
- TRG_TOEIC_EXAM_AUDIT
- TRG_TOEIC_QUESTION_AUDIT

## 5. Nội dung cần kiểm chứng

- Tính toàn vẹn của khóa chính và khóa ngoại.
- Các ràng buộc dữ liệu.
- Kết quả thực hiện 20 truy vấn SQL.
- Phân quyền người dùng Oracle.
- Quy trình tạo lượt thi và chấm điểm.
- Sao lưu và phục hồi cơ sở dữ liệu.

## 6. Tài liệu đối chiếu

- database/01_schema.sql
- database/02_packages.sql
- database/10_queries.sql
- docs/oracle-administration.md
- docs/rubric.md
