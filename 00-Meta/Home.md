---
title: "Home"
type: moc
status: evergreen
tags: [moc, dashboard]
created: 2026-11-13
updated: 2026-11-13
---

# 🏠 Engineering Handbook — Home

> [!abstract] Trọng tâm hiện tại
> **C# · ASP.NET Core · Clean Architecture · CQRS + MediatR · EF Core**
> Lộ trình: [[Roadmap-DotNet]] · Bảng tiến độ: [[Learning-Board]] · Bản đồ Java→.NET: [[Java-to-DotNet-Mental-Map]]

## 📍 Đang làm gì — bước tiếp theo

```dataview
TABLE WITHOUT ID file.link AS "Task", status AS "Trạng thái", next_step AS "➡️ Bước tiếp theo", blocked_by AS "Bị chặn bởi", project AS "Project"
FROM "05-Projects-POCs" OR "06-Work"
WHERE type = "task-brief" AND status != "done"
SORT choice(status = "blocked", 0, choice(status = "doing", 1, 2)) ASC, updated DESC
```

> [!tip]- Bị lạc? Làm theo thứ tự này
> 1. **Không rõ "xong là gì"** → mở task brief, điền mục *Xong khi* (hoặc tạo mới bằng [[task-brief-template]]).
> 2. **Không biết làm gì tiếp** → chọn bước nhỏ nhất có phản hồi thật, ghi vào `next_step`.
> 3. **Không hiểu project** → mở Project Map, trace 1 request ([[project-map-template]]).
> 4. **Kẹt quá 30 phút** → viết 3 dòng *đang làm gì / đã thử gì / giả thuyết* → hỏi.
> 5. **AI code xong mà không hiểu** → `git diff --stat`, đọc test → điểm vào, chỉ hỏi file 🟡🔴 ([[ai-change-review-template]] · [[AI-Prompt-Library]]).
> 📖 Chi tiết: [[Task-Clarity-and-Next-Steps]] · [[Understanding-an-Unfamiliar-Codebase]]

```dataview
TABLE WITHOUT ID file.link AS "🗺️ Project Map", project AS "Project", updated AS "Cập nhật"
FROM "05-Projects-POCs" OR "06-Work"
WHERE type = "project-map"
```

## 🧭 Điểm vào nhanh
| Khu vực | Note gốc |
| --- | --- |
| 🟣 .NET / C# | [[Java-to-DotNet-Mental-Map]] |
| 🏛️ Kiến trúc & Design | **[[Architecture-Design-MOC]]** (lộ trình đọc + bảng tra "vấn đề → pattern") |
| 🧠 Tư duy thiết kế | [[Design-Thinking-Process]] · [[Code-Smells-and-Refactoring]] |
| 🧭 Cách làm việc | [[Task-Clarity-and-Next-Steps]] · [[Understanding-an-Unfamiliar-Codebase]] · [[Understanding-AI-Generated-Code]] · [[Effective-Prompting-for-Developers]] · 🧰 [[AI-Prompt-Library]] |
| 📐 Nguyên tắc | [[Coupling-and-Cohesion]] · [[SOLID-Principles]] · [[Core-Design-Principles]] |
| 🧩 Patterns | [[Behavioral-Patterns]] · [[Structural-Patterns]] · [[Creational-Patterns]] · [[DDD-Tactical-Patterns]] |
| 🏗️ Kiến trúc | [[Clean-Architecture-in-DotNet]] · [[CQRS-and-MediatR-Pattern]] · [[Monolithic-Architecture]] · [[Modular-Monolith]] · [[Microservices-Architecture]] · [[Architecture-Styles-Comparison]] |
| 🧪 Thực hành | [[POC-01-Ordering-Clean-Architecture]] |

---

## 🕒 Cập nhật gần đây

```dataview
TABLE WITHOUT ID file.link AS "Note", type AS "Loại", status AS "Trạng thái", updated AS "Cập nhật"
FROM "01-Languages-Runtimes" OR "02-Architecture-Design" OR "03-Data-Storage" OR "04-DevOps-Infra" OR "05-Projects-POCs"
SORT file.mtime DESC
LIMIT 10
```

## ✍️ Đang viết dở (draft / review)

```dataview
TABLE WITHOUT ID file.link AS "Note", status AS "Trạng thái", topics AS "Chủ đề"
FROM "01-Languages-Runtimes" OR "02-Architecture-Design" OR "03-Data-Storage" OR "04-DevOps-Infra" OR "05-Projects-POCs"
WHERE status = "draft" OR status = "review"
SORT updated ASC
```

## 🌱 Stub notes — viết khi cần (Just-In-Time)

```dataview
LIST
FROM "01-Languages-Runtimes" OR "02-Architecture-Design" OR "03-Data-Storage" OR "04-DevOps-Infra" OR "05-Projects-POCs"
WHERE status = "stub"
SORT file.name ASC
```

## ☕→🟣 Bảng ánh xạ Java ↔ .NET (tự sinh từ frontmatter `java_equivalent`)

```dataview
TABLE WITHOUT ID file.link AS "Khái niệm .NET", java_equivalent AS "Tương đương Java / Spring"
FROM "01-Languages-Runtimes" OR "02-Architecture-Design" OR "03-Data-Storage"
WHERE java_equivalent AND java_equivalent != ""
SORT file.name ASC
```

## 📊 Thống kê theo loại

```dataview
TABLE WITHOUT ID type AS "Loại", length(rows) AS "Số note"
FROM "01-Languages-Runtimes" OR "02-Architecture-Design" OR "03-Data-Storage" OR "04-DevOps-Infra" OR "05-Projects-POCs"
GROUP BY type
SORT length(rows) DESC
```

## 🕳️ Note được nhắc tới nhưng chưa tạo

> [!tip] Wikilink tới note chưa tồn tại = "danh sách việc cần viết" tự nhiên.
> Xem trong **Graph View** (bật *Existing files only* = off) hoặc dùng plugin core **Outgoing links → Unlinked**.
> Chỉ tạo note khi thật sự cần — dùng template [[stub-template]] hoặc [[note-template]].
