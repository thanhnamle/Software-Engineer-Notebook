---
title: "<% tp.file.title %>"
type: ai-review
status: reading
project: ""
task: ""
created: <% tp.date.now("YYYY-MM-DD") %>
tags: [ai-review]
---

%%
CÁCH DÙNG (ẩn khi đọc) — xem [[Understanding-AI-Generated-Code]]
- Tạo mỗi khi AI vừa code xong một lát/bước, TRƯỚC khi commit.
- status: reading | understood | merged
- Thứ tự: 1 → 2 → 3 → 4 → 5. Chỉ hỏi AI về file 🟡/🔴. Prompt mẫu: [[AI-Prompt-Library]].
- Lấy danh sách file: git diff --stat
%%

# 🔍 Review thay đổi của AI — <% tp.file.title %>

> [!abstract] Yêu cầu đã giao cho AI
> <% tp.file.cursor() %>

## 1. 🗺️ Bản đồ thay đổi
%% 🟢 hiểu rõ · 🟡 hiểu lơ mơ · 🔴 không hiểu. Thứ tự đọc: test → điểm vào → domain → handler → hạ tầng → migration → DI/config %%
| Thứ tự đọc | File | Tầng | Vai trò (1 câu, lời của mình) | Mức hiểu |
| --- | --- | --- | --- | --- |
| 1 |  | Test |  |  |
| 2 |  |  |  |  |
| 3 |  |  |  |  |

## 2. 🔀 Luồng chính với một input cụ thể
**Input:** 

1. 
2. 
3. 

## 3. ❓ Câu hỏi cho các file 🟡 / 🔴
| File / dòng | Câu hỏi | Trả lời (tóm tắt bằng lời của mình) |
| --- | --- | --- |
|  |  |  |

## 4. ✅ Kiểm chứng
- [ ] Build + test xanh
- [ ] Đã chạy/debug luồng chính với input thật
- [ ] Thử phá 1 dòng → test đỏ (dòng đã thử: …)
- [ ] `git diff --stat` không có file ngoài phạm vi
- [ ] Không có package mới ngoài ý muốn (kiểm tra `.csproj`, license)
- [ ] Không có: nuốt exception, `.Result`/`.Wait()`, thiếu `CancellationToken`, nối chuỗi SQL, log dữ liệu nhạy cảm
- [ ] Không over-engineering (abstraction chỉ có 1 implementation, không có lý do)

## 5. 🗣️ Teach-back — tự giải thích lại (5–7 dòng, không nhìn code)
%% Viết xong → nhờ AI chỉ chỗ sai, KHÔNG nhờ viết lại hộ. %%


## 6. 🧠 Khái niệm / cú pháp mới
| Khái niệm | Hiểu ngắn gọn | Tương đương Java/Spring | Note trong vault |
| --- | --- | --- | --- |
|  |  |  |  |

## 7. 🚦 Kết luận
- [ ] Không còn file 🔴
- [ ] Tự viết được mô tả PR / commit message
- **Quyết định:** merge / sửa thêm / bỏ
