---
title: "AI Prompt Library"
aliases: [Thư viện prompt, Prompt giải thích code, Prompt cho AI coding assistant]
type: reference
status: draft
tags: [ai-assisted-coding, prompts, toolkit]
related: ["[[Effective-Prompting-for-Developers]]", "[[prompt-template]]", "[[Understanding-AI-Generated-Code]]", "[[ai-change-review-template]]", "[[Understanding-an-Unfamiliar-Codebase]]", "[[Task-Clarity-and-Next-Steps]]"]
created: 2026-12-15
updated: 2026-12-15
---

# 🧰 AI Prompt Library — câu lệnh copy-dùng ngay

> [!info] Cách dùng
> - Thay phần trong `<...>` bằng nội dung của bạn.
> - Mỗi prompt nhắm vào **một file / một hàm / một luồng**, không bao giờ "giải thích tất cả".
> - Lý do vì sao các prompt này hiệu quả: [[Understanding-AI-Generated-Code]] · [[Effective-Prompting-for-Developers]].
> - Cần prompt đầy đủ cho một việc lớn → dùng [[prompt-template]] (công thức 6 phần).
> - Thêm prompt của riêng bạn vào cuối mỗi mục khi thấy hiệu quả.

---

## 0. Khối chỉ dẫn mở đầu — dán một lần cho mỗi cuộc trò chuyện

Dùng được với mọi công cụ AI. Dán vào tin nhắn đầu tiên, hoặc lưu vào phần chỉ dẫn cố định nếu công cụ có (custom instructions / project instructions / rules). Sửa dòng đầu cho đúng với bạn.

```text
Cách làm việc với tôi:
- Tôi là backend dev Java/Spring Boot nhiều năm, đang học C#/.NET. Không cần giải thích OOP cơ bản.
- Mỗi lần chỉ làm MỘT bước nhỏ chạy được, rồi dừng lại để tôi đọc.
- Trước khi code: liệt kê file sẽ tạo/sửa và lý do.
- Sau khi code, tóm tắt theo đúng thứ tự:
  1. Một câu: thay đổi này làm gì.
  2. Bảng: file → tầng → vai trò.
  3. Luồng chạy với MỘT ví dụ input cụ thể (giá trị thật), từ endpoint tới DB.
  4. Thuật ngữ/cú pháp .NET mới: định nghĩa 1 câu + tương đương bên Java/Spring.
  5. Giả định đã đưa ra và chỗ chưa chắc chắn.
- Giải thích bằng tiếng Việt đơn giản. Thuật ngữ tiếng Anh giữ nguyên nhưng định nghĩa lần đầu xuất hiện.
- Không sửa file ngoài phạm vi đã nêu. Không thêm package mới khi chưa hỏi.
```

---

## 1. Trước khi code

**Lập kế hoạch, chưa code**
```text
Đây là yêu cầu: <dán Mục tiêu + Xong khi + Không làm từ task brief>.
Chưa code. Hãy đưa:
1. Các bước nhỏ, mỗi bước chạy/test được
2. File sẽ tạo/sửa ở mỗi bước, thuộc tầng nào
3. Khái niệm/pattern/thư viện mới tôi có thể chưa biết, mỗi cái 1 câu
4. Câu hỏi bạn cần tôi trả lời trước khi làm
```

**Chỉ làm một bước**
```text
Làm bước <n> thôi, rồi dừng. Viết kèm test cho bước này.
Không đụng file nào ngoài danh sách đã thống nhất.
```

**Hỏi ngược trước khi làm**
```text
Trước khi làm, hãy hỏi tôi tối đa 5 câu để làm rõ yêu cầu — những chỗ bạn đang phải đoán.
```

---

## 2. Khi lời giải thích quá cao siêu

**Hạ mức — khai báo người nghe**
```text
Giải thích lại cho một dev Java/Spring đang học C#.
Không dùng thuật ngữ nào chưa định nghĩa. Mỗi thuật ngữ mới: 1 câu đời thường + tương đương bên Spring.
```

**Đi qua code với dữ liệu thật** ⭐ (hiệu quả nhất)
```text
Đi qua <tên hàm/file> với input cụ thể: <ví dụ: orderId = 1, code = "SALE10", đơn đang 1.000.000đ>.
Đánh số từng bước. Mỗi bước: dòng nào chạy, biến nào mang giá trị gì, gọi sang file nào.
```

**3 mức zoom**
```text
Giải thích <X> theo 3 mức, dừng sau mỗi mức để tôi hỏi:
1) một câu, 2) một đoạn + sơ đồ Mermaid luồng gọi, 3) từng dòng với giá trị thật.
```

**So sánh với Spring**
```text
Nếu viết chức năng này bằng Spring Boot thì code trông thế nào?
Đặt 2 phiên bản cạnh nhau, chỉ ra từng chỗ tương ứng.
```

**Chú thích từng dòng**
```text
Trả lại đúng hàm <tên>, không đổi logic, thêm comment tiếng Việt ở mỗi dòng: làm gì và vì sao.
```

**Phiên bản tối giản**
```text
Viết phiên bản đơn giản nhất làm cùng việc, không dùng pattern/abstraction nào.
Rồi giải thích từng abstraction trong bản hiện tại mang lại gì — và cái nào có thể bỏ.
```

**Bảng thuật ngữ**
```text
Liệt kê mọi thuật ngữ và cú pháp C# trong câu trả lời vừa rồi.
Bảng 3 cột: thuật ngữ | nghĩa đời thường | tương đương Java/Spring.
```

**Hỏi "vì sao", không hỏi "cái gì"**
```text
Vì sao dòng <n> cần thiết? Nếu xoá nó thì chuyện gì xảy ra, với input nào?
Có cách nào đơn giản hơn không, và vì sao bạn không chọn?
```

---

## 3. Sau khi AI code — đọc hiểu thay đổi

**Bản đồ thay đổi**
```text
Tóm tắt thay đổi vừa làm bằng một bảng: file | tầng | vai trò 1 câu | mức độ quan trọng.
Rồi gợi ý thứ tự tôi nên đọc, bắt đầu từ test và điểm vào.
```

**Sơ đồ luồng**
```text
Vẽ sequence diagram Mermaid cho luồng <POST /api/...> sau thay đổi này, ghi tên file ở mỗi bước.
```

**Giả định và rủi ro**
```text
Liệt kê mọi giả định bạn đã đưa ra khi viết code này, và những chỗ bạn không chắc chắn
(API, version thư viện, edge case). Chỗ nào nên có thêm test?
```

**Kiểm tra phạm vi**
```text
Bạn đã sửa file nào ngoài phạm vi đã thống nhất? Đã thêm package nào? Vì sao?
```

**Tự review**
```text
Review thay đổi vừa rồi như một senior khó tính: bug tiềm ẩn, edge case, bảo mật,
xử lý lỗi, async/CancellationToken, over-engineering. Chỉ liệt kê vấn đề thật, kèm dòng.
```

---

## 4. Kiểm tra hiểu biết của chính mình

**Teach-back** ⭐
```text
Đây là cách tôi hiểu thay đổi này: <5–7 dòng của bạn>.
Chỉ ra chỗ tôi hiểu sai hoặc thiếu. KHÔNG viết lại hộ tôi, chỉ chỉ ra và gợi ý.
```

**Đố tôi**
```text
Hỏi tôi 5 câu về thay đổi này, từ dễ tới khó. Hỏi từng câu một, chờ tôi trả lời rồi chấm và giải thích.
```

**Thử phá**
```text
Gợi ý 3 thay đổi nhỏ tôi có thể tự làm để phá code này (mỗi cái 1 dòng),
và test nào lẽ ra phải đỏ. Đừng nói kết quả — để tôi tự chạy.
```

**Để tôi tự viết** (chế độ học)
```text
Viết khung (chữ ký hàm, TODO) cho phần <X>, để tôi tự viết thân hàm.
Sau khi tôi viết xong, review như mentor.
```

---

## 5. Hiểu một codebase lạ

Xem thêm mục 3.10 trong [[Understanding-an-Unfamiliar-Codebase]].

```text
- Liệt kê các điểm vào của app (controller, minimal API, background job, consumer) kèm file:dòng.
- Trace luồng <POST /api/orders> từ controller tới DB, vẽ sequence diagram Mermaid.
- Vẽ sơ đồ C4 Context và Container dạng Mermaid flowchart cho repo này.
- Muốn <thêm trường X vào Order> thì phải sửa những file nào, theo thứ tự nào?
```

---

## 6. Khi bị kẹt

```text
Tôi đang làm: <mục tiêu>. Đã thử: <1, 2, 3>. Kết quả: <lỗi/hành vi>. Giả thuyết của tôi: <...>.
Đừng sửa ngay. Hãy giúp tôi tìm nguyên nhân: đưa 3 giả thuyết xếp theo khả năng,
và với mỗi cái, cách kiểm chứng nhanh nhất.
```

---

## ✍️ Prompt của riêng tôi
- 
