---
title: "<% tp.file.title %>"
type: project-map
status: draft
project: "<% tp.file.title %>"
repo: ""
stack: []
created: <% tp.date.now("YYYY-MM-DD") %>
updated: <% tp.date.now("YYYY-MM-DD") %>
tags: [project-map]
---

%%
CÁCH DÙNG (ẩn khi đọc) — xem [[Understanding-an-Unfamiliar-Codebase]]
- Một Project Map cho mỗi project. Không cần điền hết ngay: điền dần mỗi lần khám phá thêm.
- Thứ tự nên điền: 0 → 1 → 4 → 5 → 2/3 → phần còn lại.
- Mỗi lần sửa: cập nhật trường `updated`.
- Có thể nhờ Claude Code điền bản nháp, sau đó KIỂM CHỨNG bằng code/debugger.
%%

# 🗺️ Project Map — <% tp.file.title %>

## 0. Một câu tóm tắt
> Hệ thống này **làm gì**, **cho ai**, **giá trị chính** là gì?

<% tp.file.cursor() %>

## 1. 🏃 Chạy local
| Bước | Lệnh / ghi chú |
| --- | --- |
| Yêu cầu | .NET SDK ?, Docker, … |
| Hạ tầng | `docker compose up -d` |
| Secrets | `dotnet user-secrets set ...` |
| DB | `dotnet ef database update --project ... --startup-project ...` |
| Chạy | `dotnet run --project ...` → URL: |
| Test | `dotnet test` |

> [!warning] Những chỗ đã vấp
> - 

## 2. 🌍 C4 Level 1 — System Context
```mermaid
flowchart LR
    U(["👤 Người dùng"]) -->|"dùng"| SYS["🧩 Hệ thống"]
    SYS -->|"gọi"| EXT["🌐 Hệ thống bên ngoài"]
```

## 3. 📦 C4 Level 2 — Containers
```mermaid
flowchart LR
    CLIENT["🖥️ Client"] -->|"HTTPS"| API["⚙️ API"]
    API --> DB[("🗄️ Database")]
    API --> MQ[["📨 Queue"]]
    W["🔁 Worker"] --> MQ
```

## 4. 🚪 Điểm vào (Entry points)
| Loại | Tên / route | File | Ghi chú |
| --- | --- | --- | --- |
| HTTP |  |  |  |
| Background job |  |  |  |
| Consumer |  |  |  |

## 5. 🔀 Luồng chính (Key flows)
### Luồng 1: 
```mermaid
sequenceDiagram
    autonumber
    actor C as Client
    participant A as API
    participant H as Handler
    participant D as DB
    C->>A: request
    A->>H: ...
    H->>D: ...
    A-->>C: response
```

## 6. 🗄️ Dữ liệu
| Bảng / store | Chứa gì | Ai ghi | Ai đọc |
| --- | --- | --- | --- |
|  |  |  |  |

- **Trạng thái ngoài DB** (cache, file, queue, session): 

## 7. 📂 Cấu trúc code — "muốn sửa X thì vào đâu"
| Muốn sửa… | Vào đâu | Kiểm tra bằng |
| --- | --- | --- |
|  |  |  |

## 8. ⚙️ Cấu hình & môi trường
| Key | Ý nghĩa | Dev | Prod |
| --- | --- | --- | --- |
|  |  |  |  |

## 9. 🚀 Build, test, deploy
- **CI:** 
- **Môi trường:** dev → staging → prod
- **Deploy bằng:** 

## 10. 🧭 Quy ước & bẫy (tribal knowledge)
- 

## 11. 👥 Ai biết gì
| Khu vực | Người nắm rõ |
| --- | --- |
|  |  |

## 12. ❓ Câu hỏi chưa trả lời
- [ ] 

## 13. 📓 Nhật ký khám phá
- **<% tp.date.now("YYYY-MM-DD") %>** — 

## 14. 📌 Task đang làm trong project này
```dataview
TABLE WITHOUT ID file.link AS "Task", status AS "Trạng thái", next_step AS "Bước tiếp theo"
WHERE type = "task-brief" AND project = this.project AND status != "done"
SORT updated DESC
```
