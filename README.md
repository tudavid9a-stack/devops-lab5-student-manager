# Student Manager

[![Lab 5 Student Manager Verification](https://github.com/tudavid9a-stack/devops-lab5-student-manager/actions/workflows/lab5-verify.yml/badge.svg)](https://github.com/tudavid9a-stack/devops-lab5-student-manager/actions/workflows/lab5-verify.yml)

Ứng dụng quản lý sinh viên — DevOps Lab 5

**Version 1.0.0** — Phát triển bởi Nhóm A & Nhóm B

## Thông tin Sinh viên
- **Họ và tên:** Lê Anh Tú
- **Lớp:** KTPM K22B
- **MSSV:** DTC235180185
- **GitHub:** https://github.com/tudavid9a-stack

## Tính năng
- Quản lý thông tin sinh viên (`Student` Model trong `src/student.py`)
- Thêm sinh viên mới kèm kiểm tra trùng mã (`add_student()` trong `src/main.py`)
- Tìm kiếm sinh viên theo tên hoặc mã không phân biệt hoa/thường (`search_student()` trong `src/main.py`)

## Quy trình Git Flow đã thực hiện
1. Khởi tạo nhánh `main` (`README.md`, `.gitignore`, `src/student.py`, `src/main.py`).
2. Tạo nhánh `develop` từ `main`.
3. Tạo 2 nhánh tính năng `feature/add-student` và `feature/search-student` từ `develop`.
4. Tạo, review và merge **Pull Request #1** (`feature/add-student` → `develop`) và **Pull Request #2** (`feature/search-student` → `develop`) trên GitHub.
5. Mô phỏng và giải quyết **Merge Conflict** trên `README.md` giữa `feature/update-readme-a` và `feature/update-readme-b`.
6. Merge `develop` vào `main` và hoàn thiện tài liệu dự án.

## Cài đặt & Chạy

```bash
git clone https://github.com/tudavid9a-stack/devops-lab5-student-manager.git
cd devops-lab5-student-manager
python src/main.py
```

## Công nghệ
- Python 3.x
- Git & GitHub (Git Flow, Pull Request, Code Review)
- GitHub Actions

## Tác giả
- **Lê Anh Tú (DTC235180185)** — KTPM K22B — DevOps Course, Bài 5
