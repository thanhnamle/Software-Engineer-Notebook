---
title: "Effective Prompting for Developers"
aliases: [Viết prompt hiệu quả, Prompting cho lập trình viên, Làm việc hiệu quả với AI, Prompt engineering]
type: howto
status: draft
tags: [mindset, ai-assisted-coding, prompting, working-method]
topics: ["Mindset", "Working Method", "AI-assisted Development"]
java_equivalent: "Không phụ thuộc ngôn ngữ — giống viết ticket/requirement tốt cho đồng nghiệp"
related: ["[[prompt-template]]", "[[AI-Prompt-Library]]", "[[Understanding-AI-Generated-Code]]", "[[Task-Clarity-and-Next-Steps]]", "[[Architecture-Design-MOC]]"]
created: 2026-12-15
updated: 2026-12-15
sources:
  - "Hướng dẫn prompt engineering chính thức của các nhà cung cấp mô hình (Anthropic, OpenAI, Google) — các nguyên tắc chung: rõ ràng, có ngữ cảnh, có ví dụ, chia nhỏ, cho mô hình cách tự kiểm tra"
  - "Kinh nghiệm thực hành: test-first với AI, mỗi chủ đề một cuộc trò chuyện"
---

# Effective Prompting for Developers — Làm việc với AI hiệu quả hơn

> [!summary] TL;DR
> - AI không đọc được suy nghĩ của bạn: **phần nào bạn không nói, AI sẽ đoán** — và lỗi thường nằm ở chỗ nó đoán.
> - Prompt tốt có **6 phần**: Bối cảnh · Mục tiêu · Xong khi · Ràng buộc · Ví dụ/mẫu · Định dạng đầu ra. Template: [[prompt-template]].
> - **10 thói quen** quan trọng nhất: dán code/lỗi thật, chỉ mẫu có sẵn, để AI hỏi lại, xin nhiều phương án, cho AI cách tự kiểm tra bằng test, debug "tìm nguyên nhân trước", mỗi chủ đề một cuộc trò chuyện, sửa prompt thay vì cãi, nhờ AI tự phản biện, yêu cầu nói rõ chỗ không chắc.
> - Tốn thêm 1–2 phút viết prompt, tiết kiệm 30 phút sửa qua sửa lại.

---

## 1. Problem — Vấn đề cần giải quyết

### 1.1 Bối cảnh

Bạn gõ "viết API áp mã giảm giá". AI trả về code chạy được, nhưng: đặt logic sai tầng, thêm một thư viện lạ, không xử lý mã hết hạn, đặt tên khác hẳn phần còn lại của project. Bạn nói "không phải, sửa lại", rồi lại "vẫn chưa đúng"… 40 phút sau vẫn chưa xong.

### 1.2 Vì sao xảy ra

| Nguyên nhân | Biểu hiện |
| --- | --- |
| **Thiếu ngữ cảnh** | AI không biết stack, kiến trúc, quy ước của project → chọn đại một kiểu "phổ biến" |
| **Mục tiêu mơ hồ** | Làm đúng chữ nhưng sai ý |
| **Không có tiêu chí "xong"** | Không xử lý edge case vì không ai nói tới |
| **Không có ràng buộc** | Tự thêm package, sửa file ngoài phạm vi |
| **Bước quá lớn** | Một prompt cho cả feature → khó kiểm soát, khó đọc |
| **Sửa bằng cách cãi** | Cuộc trò chuyện dài, lẫn ngữ cảnh cũ, AI càng sửa càng rối |

### 1.3 Ý tưởng cốt lõi

> [!important] Viết prompt = giao việc cho một đồng nghiệp rất giỏi nhưng vừa mới vào team
> Người đó code nhanh, biết nhiều, nhưng **không biết gì về project của bạn** và **không hỏi lại** trừ khi bạn cho phép. Bạn sẽ giao việc cho họ thế nào? Đó chính là prompt tốt: đủ bối cảnh, rõ đích đến, có ranh giới, có mẫu để làm theo.

---

## 2. Mental Model & Diagram

### 2.1 Sáu phần của một prompt

```mermaid
flowchart LR
    C["① Bối cảnh<br/>stack, kiến trúc,<br/>code liên quan"] --> G["② Mục tiêu<br/>kết quả cho ai"]
    G --> D["③ Xong khi<br/>tiêu chí kiểm tra được"]
    D --> R["④ Ràng buộc<br/>không được làm gì"]
    R --> E["⑤ Ví dụ / mẫu<br/>code có sẵn để làm theo"]
    E --> O["⑥ Đầu ra<br/>kế hoạch, code, bảng, test"]

    classDef must fill:#bbf7d0,stroke:#15803d,color:#111
    classDef opt fill:#e5e7eb,stroke:#4b5563,color:#111
    class C,G,D must
    class R,E,O opt
```

Màu xanh là **bắt buộc** cho mọi prompt có code. Màu xám là phần nên có khi task lớn hơn vài dòng.

### 2.2 Vòng làm việc với AI

```mermaid
flowchart TB
    P["Viết prompt 6 phần"] --> Q["AI hỏi lại<br/>tối đa 3 câu"]
    Q --> PL["AI đưa kế hoạch<br/>hoặc 2-3 phương án"]
    PL --> OK{"Duyệt?"}
    OK -->|"chưa"| FIX["Sửa prompt gốc<br/>(không cãi)"]
    FIX --> P
    OK -->|"rồi"| T["Viết test trước"]
    T --> CODE["Code 1 bước nhỏ"]
    CODE --> REV["AI tự review<br/>rồi mình đọc hiểu"]
    REV --> NEXT{"Còn bước?"}
    NEXT -->|"còn"| CODE
    NEXT -->|"xong"| DONE["Commit"]
```

> [!info] Analogy — Gọi món ở nhà hàng
> "Cho tôi món gì ngon" → đầu bếp chọn theo ý họ. "Phở bò tái, ít bánh, không hành, mang về" → đúng thứ bạn muốn. AI cũng vậy: càng cụ thể về **kết quả** và **ràng buộc**, càng ít bất ngờ.

---

## 3. Implementation — Cách làm cụ thể

### 3.1 Công thức 6 phần

| Phần | Trả lời câu hỏi | Ví dụ |
| --- | --- | --- |
| **1. Bối cảnh** | Đang ở đâu, dùng gì? | "Project .NET 10, Clean Architecture + MediatR, EF Core, SQL Server." |
| **2. Mục tiêu** | Muốn đạt kết quả gì, cho ai? | "Khách áp mã giảm giá vào đơn hàng nháp." |
| **3. Xong khi** | Làm sao biết là đúng? | "Đơn 1.000.000đ áp SALE10 còn 900.000đ; mã hết hạn → 400." |
| **4. Ràng buộc** | Cái gì không được làm? | "Không thêm package, không sửa bảng Orders." |
| **5. Ví dụ / mẫu** | Đã có code tương tự chưa? | "Làm theo cách `CreateOrderHandler` đang làm (dán bên dưới)." |
| **6. Định dạng đầu ra** | Muốn nhận về cái gì? | "Chưa code; đưa kế hoạch và danh sách file trước." |

Phần **Mục tiêu** và **Xong khi** lấy thẳng từ Task Brief — xem [[Task-Clarity-and-Next-Steps]].

### 3.2 Ví dụ trước và sau

> [!failure] ❌ Prompt yếu
> "Viết API áp mã giảm giá cho đơn hàng."

> [!success] ✅ Prompt tốt
> **Bối cảnh:** .NET 10, Clean Architecture + MediatR, EF Core. Đã có `CreateOrderCommand` và handler (dán bên dưới) — làm theo đúng cách đó.
> **Mục tiêu:** khách áp mã giảm giá vào đơn đang ở trạng thái Draft.
> **Xong khi:**
> - Đơn 1.000.000đ áp SALE10 (giảm 10%) → còn 900.000đ.
> - Mã hết hạn → 400 kèm thông báo lỗi.
> - Đơn đã thanh toán → không cho áp.
>
> **Ràng buộc:** không thêm package; quy tắc nghiệp vụ đặt trong `Order`, không trong handler.
> **Đầu ra:** chưa code. Đưa kế hoạch và danh sách file trước; có gì chưa rõ thì hỏi tôi tối đa 3 câu.

Bản thứ hai mất thêm khoảng 1 phút gõ.

### 3.3 Mười thói quen

| # | Thói quen | Câu dùng ngay | Vì sao hiệu quả |
| --- | --- | --- | --- |
| 1 | **Đưa code/lỗi thật, không mô tả lại** | "Đây là file `X.cs` và stack trace đầy đủ: …" | Mô tả lại luôn mất thông tin quan trọng |
| 2 | **Chỉ mẫu có sẵn** | "Viết giống `CreateOrderHandler`." | Code mới nhất quán với project |
| 3 | **Để AI hỏi lại** | "Chưa rõ chỗ nào thì hỏi tôi tối đa 3 câu trước khi làm." | Lộ ra chỗ requirement còn mơ hồ |
| 4 | **Xin nhiều phương án** | "Đưa 2–3 cách, ưu nhược điểm từng cách, khuyến nghị một." | Quyết định tốt hơn + học tư duy thiết kế |
| 5 | **Cho AI cách tự kiểm tra** | "Viết test trước, chạy cho đỏ, rồi mới code cho xanh." | AI tự sửa lỗi của nó dựa trên test |
| 6 | **Debug: tìm nguyên nhân trước** | "Đừng sửa vội. Đưa 3 giả thuyết và cách kiểm chứng từng cái." | Tránh vá triệu chứng |
| 7 | **Mỗi chủ đề một cuộc trò chuyện** | (Mở chat mới + dán tóm tắt: mục tiêu · đã làm · đang kẹt) | Ngữ cảnh cũ không làm nhiễu |
| 8 | **Sửa prompt, đừng cãi** | (Quay lại sửa prompt gốc cho rõ hơn) | Sai 2 lần = prompt thiếu thông tin |
| 9 | **Nhờ AI tự phản biện** | "Review lời giải vừa rồi như senior khó tính: bug, edge case, chỗ quá phức tạp." | Bắt được lỗi thật trước khi bạn đọc |
| 10 | **Yêu cầu nói rõ chỗ không chắc** | "Không chắc API/version nào thì ghi rõ là không chắc." | AI hay tự tin cả khi đang đoán |

### 3.4 Prompt cho từng loại việc

**Debug** — đưa đủ 4 thứ:

```text
Đang làm: <mục tiêu>
Mong đợi: <kết quả đúng>
Thực tế: <lỗi nguyên văn / hành vi sai> (stack trace bên dưới)
Đã thử: <1, 2, 3>
Đừng sửa ngay. Đưa 3 giả thuyết xếp theo khả năng, kèm cách kiểm chứng nhanh nhất cho từng cái.
```

**Thiết kế / chọn hướng:**

```text
Bối cảnh: <hệ thống, quy mô, ràng buộc>.
Vấn đề: <mô tả>.
Đưa 2–3 phương án. Mỗi phương án: cách làm, ưu, nhược, khi nào KHÔNG nên dùng.
Khuyến nghị một phương án cho bối cảnh của tôi và giải thích vì sao.
```

**Refactor:**

```text
Refactor <file/hàm> để <mục tiêu: dễ test, bỏ trùng lặp…>.
Không đổi hành vi bên ngoài. Trước khi đổi, viết characterization test ghi lại hành vi hiện tại.
Làm từng bước nhỏ, mỗi bước test vẫn xanh.
```

**Viết test:**

```text
Viết unit test cho <hàm>. Liệt kê trước các case: happy path, biên, lỗi.
Mỗi test kiểm tra KẾT QUẢ, không chỉ kiểm tra mock được gọi. Đặt tên test theo hành vi.
```

**Học khái niệm mới:**

```text
Tôi biết <thứ tương tự, ví dụ Spring @Transactional>. Giải thích <khái niệm mới> bằng cách so sánh với nó.
Sau đó cho một ví dụ nhỏ nhất chạy được, rồi hỏi tôi 3 câu để kiểm tra.
```

Thêm prompt theo tình huống: [[AI-Prompt-Library]].

### 3.5 Khi cuộc trò chuyện bắt đầu "đi lòng vòng"

Dấu hiệu: AI sửa A làm vỡ B, rồi sửa B làm vỡ lại A; lặp lại lời giải đã bị loại; quên ràng buộc bạn nói từ đầu.

Cách xử lý:
1. **Dừng.** Đừng gửi thêm "vẫn sai".
2. Nhờ AI tóm tắt: *"Tóm tắt: mục tiêu, những gì đã thử, vì sao chưa được, hiện đang ở đâu."*
3. **Mở cuộc trò chuyện mới**, dán bản tóm tắt + prompt 6 phần đã sửa cho rõ hơn.
4. Nếu vẫn kẹt → tự đọc code và debug theo [[Understanding-an-Unfamiliar-Codebase]], rồi quay lại với giả thuyết cụ thể.

---

## 4. Comparison — Prompt tốt giống những thứ bạn đã biết

| Prompt | Tương tự trong công việc | Điểm chung |
| --- | --- | --- |
| Bối cảnh + Mục tiêu | User story / ticket Jira | Ai, cần gì, vì sao |
| Xong khi | Acceptance Criteria, Definition of Done | Kiểm tra được |
| Ràng buộc | Phạm vi PR, coding convention | Ranh giới rõ |
| Ví dụ / mẫu | "Làm giống module X" khi giao việc cho người mới | Nhất quán |
| Test trước | TDD | Có cách tự kiểm tra |
| Xin nhiều phương án | Design review, ADR | Quyết định có lý do |

> [!tip] Ai viết ticket tốt thì viết prompt tốt
> Kỹ năng viết prompt chính là kỹ năng **diễn đạt yêu cầu rõ ràng** — rất có giá trị cả khi làm việc với người. Luyện cái này là luyện luôn khả năng viết ticket, mô tả PR và hỏi đồng nghiệp.

---

## 5. Trade-offs & Best Practices

### ✅ Ưu điểm
- Ít vòng sửa qua sửa lại; code nhất quán với project.
- Dễ đọc hiểu kết quả vì chính bạn đã định ra khuôn.
- Luyện kỹ năng viết requirement.

### ❌ Nhược điểm / Chi phí
- Tốn 1–3 phút viết prompt cho mỗi việc.
- Prompt quá dài, nhồi nhét thông tin không liên quan cũng làm AI phân tán.

### 🎯 Khi nào dùng đầy đủ — khi nào rút gọn

| Dùng đủ 6 phần khi | Rút gọn khi |
| --- | --- |
| Tính năng mới, thay đổi nhiều file | Câu hỏi cú pháp nhanh ("C# có gì giống Optional?") |
| Logic nghiệp vụ, bảo mật, dữ liệu | Đổi tên, format, việc một dòng |
| Debug lỗi khó | Hỏi định nghĩa một khái niệm |

### 📋 Best practices
- [ ] Mục tiêu + Xong khi luôn có trong prompt có code.
- [ ] Dán code và lỗi thật, không mô tả lại.
- [ ] Chỉ một mẫu có sẵn để làm theo.
- [ ] Cho phép AI hỏi lại.
- [ ] Kế hoạch trước, code sau, từng bước nhỏ.
- [ ] Sai 2 lần → sửa prompt gốc hoặc mở cuộc trò chuyện mới.
- [ ] Prompt hiệu quả → lưu vào [[AI-Prompt-Library]].

### 🐞 Lỗi thường gặp

| Lỗi | Hậu quả | Cách sửa |
| --- | --- | --- |
| Prompt một câu cho việc lớn | Kết quả chung chung, sai ý | Công thức 6 phần |
| "Nó bị lỗi, sửa giúp" | AI đoán nguyên nhân | Đưa 4 thứ: làm gì, mong đợi, thực tế, đã thử |
| Cãi qua cãi lại trong một chat dài | Càng sửa càng rối | Tóm tắt + chat mới |
| Nhồi cả repo vào prompt | AI mất trọng tâm | Chỉ đưa file liên quan |
| Nhận lời giải đầu tiên | Bỏ lỡ cách tốt hơn | Xin 2–3 phương án |
| Tin hoàn toàn | API không tồn tại, bug ẩn | Test + tự đọc hiểu ([[Understanding-AI-Generated-Code]]) |

---

## 6. Self-check — Câu hỏi tự kiểm tra

> [!question]- 6 phần của một prompt tốt là gì? Phần nào bắt buộc?
> Bối cảnh, Mục tiêu, Xong khi, Ràng buộc, Ví dụ/mẫu, Định dạng đầu ra. Ba phần đầu là bắt buộc với mọi prompt có code.

> [!question]- Khi debug với AI cần đưa những gì?
> Đang làm gì, mong đợi gì, thực tế ra gì (lỗi nguyên văn), đã thử gì — và yêu cầu tìm nguyên nhân trước khi sửa.

> [!question]- AI sửa sai 2 lần liên tiếp thì nên làm gì?
> Dừng lại, không cãi tiếp. Sửa prompt gốc cho rõ hơn, hoặc nhờ AI tóm tắt rồi mở cuộc trò chuyện mới với prompt đã sửa.

> [!question]- Vì sao "viết test trước" giúp làm việc với AI hiệu quả hơn?
> Test là tiêu chí "xong" mà AI tự kiểm tra được: nó có thể chạy, thấy đỏ và tự sửa. Bạn cũng có bằng chứng code đúng thay vì chỉ tin lời giải thích.

> [!question]- (Phỏng vấn) "Bạn dùng AI trong công việc thế nào cho hiệu quả?"
> Viết yêu cầu rõ (bối cảnh, mục tiêu, tiêu chí hoàn thành, ràng buộc, mẫu có sẵn); yêu cầu kế hoạch hoặc vài phương án trước; làm từng bước nhỏ với test trước; nhờ AI tự review rồi tự đọc hiểu trước khi merge; khi kẹt thì đổi cách hỏi thay vì lặp lại.

---

## 7. Liên kết & Tham khảo
- **Bản đồ:** [[Architecture-Design-MOC]] · [[Home]]
- **Công cụ:** [[prompt-template]] · [[AI-Prompt-Library]] · [[ai-change-review-template]]
- **Note liên quan:** [[Understanding-AI-Generated-Code]] · [[Task-Clarity-and-Next-Steps]] · [[Understanding-an-Unfamiliar-Codebase]]
