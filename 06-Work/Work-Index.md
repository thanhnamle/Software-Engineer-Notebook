---
title: "Work Index"
type: moc
status: evergreen
tags: [moc, work]
created: 2026-12-14
updated: 2026-12-14
---

# 💼 Work — Task briefs & Project maps cho công việc thật

> [!info] Thư mục này dùng để làm gì
> - `05-Projects-POCs/` → dự án **học tập** (POC).
> - `06-Work/` → dự án **công việc thật**: mỗi project một thư mục con, chứa 1 **Project Map** + các **Task Brief**.
> - Các task đang dở và `next_step` của chúng tự hiện trên [[Home]].

> [!warning] Bảo mật — đọc trước khi ghi
> Vault đang được đẩy lên GitHub. **Không ghi** vào đây: mã nguồn công ty, connection string, secret, tên khách hàng, dữ liệu nội bộ.
> Nếu cần ghi chi tiết nhạy cảm: để repo GitHub ở chế độ **private**, hoặc thêm `06-Work/` vào `.gitignore`.

## Cấu trúc gợi ý

```text
06-Work/
├── Work-Index.md
└── <Ten-Project>/
    ├── Project-Map-<Ten-Project>.md      ← tạo bằng project-map-template
    └── Tasks/
        ├── 2026-12-15-ap-ma-giam-gia.md  ← tạo bằng task-brief-template
        └── ...
```

## Quy trình mỗi khi nhận task

1. Tạo Task Brief bằng [[task-brief-template]], điền `project` trùng với Project Map.
2. Điền **Mục tiêu** và **Xong khi** trước khi code — không điền được thì đi hỏi.
3. Lát 0 = walking skeleton. Mỗi phiên làm việc kết thúc bằng một dòng `next_step`.
4. Xong task → `status: done`, chép phần "Học được gì" thành note trong vault nếu đáng giữ.

📖 [[Task-Clarity-and-Next-Steps]] · [[Understanding-an-Unfamiliar-Codebase]]

## Tất cả project

```dataview
TABLE WITHOUT ID file.link AS "Project Map", stack AS "Stack", updated AS "Cập nhật"
FROM "06-Work"
WHERE type = "project-map"
SORT updated DESC
```

## Task theo trạng thái

```dataview
TABLE WITHOUT ID file.link AS "Task", project AS "Project", status AS "Trạng thái", next_step AS "Bước tiếp theo"
FROM "06-Work"
WHERE type = "task-brief"
SORT status ASC, updated DESC
```
