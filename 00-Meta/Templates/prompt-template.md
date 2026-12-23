---
title: "<% tp.file.title %>"
type: prompt
project: ""
created: <% tp.date.now("YYYY-MM-DD") %>
tags: [prompt]
---

%%
CÁCH DÙNG (ẩn khi đọc) — xem [[Effective-Prompting-for-Developers]]
- Điền các mục bên dưới, rồi copy nguyên khối "Prompt" dán vào công cụ AI.
- Bắt buộc: Bối cảnh, Mục tiêu, Xong khi. Các mục còn lại: điền khi task lớn hơn vài dòng.
- Mục tiêu + Xong khi: copy từ Task Brief nếu có ([[task-brief-template]]).
- Prompt hiệu quả → chép vào [[AI-Prompt-Library]].
%%

# 💬 Prompt — <% tp.file.title %>

## Prompt

```text
BỐI CẢNH
- Stack: <% tp.file.cursor() %>
- Kiến trúc / quy ước:
- Code liên quan (dán bên dưới):

MỤC TIÊU
- 

XONG KHI
- Given … When … Then …
- 

RÀNG BUỘC
- Không thêm package khi chưa hỏi.
- Không sửa file ngoài phạm vi.
- 

MẪU ĐỂ LÀM THEO
- Làm giống:

ĐẦU RA
- Chưa code. Đưa kế hoạch các bước nhỏ + danh sách file sẽ tạo/sửa.
- Có gì chưa rõ thì hỏi tôi tối đa 3 câu trước.
- Chỗ nào không chắc (API, version) thì ghi rõ là không chắc.

--- CODE LIÊN QUAN ---

```

## Kết quả & rút kinh nghiệm
- **AI hỏi lại những gì?** (→ lần sau đưa sẵn vào prompt)
- **Lần đầu có đúng ý không?** Nếu không, thiếu phần nào trong 6 phần?
- **Câu nào hiệu quả, đáng lưu vào thư viện?**
