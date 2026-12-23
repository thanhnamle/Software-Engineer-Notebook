---
title: "<% tp.file.title %>"
type: task-brief
status: doing
project: ""
ticket: ""
next_step: ""
blocked_by: ""
started: <% tp.date.now("YYYY-MM-DD") %>
updated: <% tp.date.now("YYYY-MM-DD") %>
tags: [task]
---

%%
CÁCH DÙNG (ẩn khi đọc) — xem [[Task-Clarity-and-Next-Steps]]
- status     : todo | doing | blocked | done
- next_step  : LUÔN có 1 câu cụ thể trước khi rời máy → hiện trên Home ("Đang làm gì")
- blocked_by : ai/cái gì đang chặn (để trống nếu không bị chặn)
- Không bắt đầu code khi mục 3 "Xong khi" còn trống.
- Task < 1 giờ: chỉ cần điền mục 1, 3 và next_step.
%%

# <% tp.file.title %>

> [!abstract] 📍 Đang ở đâu — đọc cái này đầu tiên khi quay lại
> **Bước tiếp theo:** `= this.next_step`
> **Trạng thái:** `= this.status` · **Bị chặn bởi:** `= this.blocked_by`

---

## 1. 🎯 Mục tiêu (outcome)
%% Ai được lợi gì? Viết bằng kết quả người dùng nhận được, không phải "thêm API X". %%
<% tp.file.cursor() %>

## 2. ❓ Vì sao
%% Vấn đề nghiệp vụ nào đang xảy ra? Nếu không làm thì sao? %%

## 3. ✅ Xong khi (Acceptance Criteria)
%% 2–4 tiêu chí kiểm tra được. Dạng Given / When / Then → dịch thẳng ra test. %%
- [ ] Given … When … Then …
- [ ] 

## 4. 🚫 Không làm (out of scope)
- 

## 5. ⚠️ Câu hỏi mở & giả định
| Câu hỏi | Giả định đang dùng | Hỏi ai | Trả lời |
| --- | --- | --- | --- |
|  |  |  |  |

## 6. 🎬 Demo / mô tả PR (viết trước khi code)
```markdown
## PR: 
- 
### Demo
1. 
```

## 7. 🗺️ Kế hoạch — lát dọc
%% Lát 0 luôn là walking skeleton chạy xuyên các tầng. Mỗi lát ≤ 1 ngày, demo được. %%
- [ ] Lát 0 — Walking skeleton: 
- [ ] Lát 1 — 
- [ ] Lát 2 — 

## 8. 📓 Nhật ký
%% Mỗi phiên 3 dòng. Dòng "Next" phải khớp với next_step ở frontmatter. %%
- **<% tp.date.now("YYYY-MM-DD") %>** — Làm: … · Kẹt: … · Next: …

## 9. ✔️ Definition of Done
- [ ] Tất cả tiêu chí mục 3 đạt, có test
- [ ] Build + test xanh trên CI
- [ ] Migration (nếu có) đã kiểm tra
- [ ] Đã review / tự review diff (code AI viết: dùng [[ai-change-review-template]], không còn file 🔴)
- [ ] Đã cập nhật Project Map / README nếu phát hiện điều mới

## 10. 🧠 Học được gì
%% Kiến thức mới → note nào cần tạo/cập nhật trong vault? %%
- 
