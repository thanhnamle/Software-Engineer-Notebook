---
title: "Task Clarity and Next Steps"
aliases: [Rõ mục tiêu và bước tiếp theo, Getting Unstuck, Bị lạc khi làm task, Task Brief]
type: howto
status: draft
tags: [mindset, productivity, workflow, task-breakdown]
topics: ["Mindset", "Working Method"]
java_equivalent: "Không phụ thuộc ngôn ngữ — cùng kỹ thuật với Definition of Done / Acceptance Criteria trong Scrum, Tracer Bullet (Pragmatic Programmer), Mikado Method"
related: ["[[Understanding-an-Unfamiliar-Codebase]]", "[[Design-Thinking-Process]]", "[[Code-Smells-and-Refactoring]]", "[[task-brief-template]]", "[[Architecture-Design-MOC]]"]
created: 2026-12-14
updated: 2026-12-14
sources:
  - "Andrew Hunt & David Thomas — The Pragmatic Programmer (20th Anniversary Ed.), mục Tracer Bullets"
  - "Alistair Cockburn — Walking Skeleton (Crystal Clear)"
  - "Ola Ellnestam & Daniel Brolund — The Mikado Method (Manning, 2014)"
  - "Ernest Hemingway — Monologue to the Maestro (Esquire, 1935): dừng viết khi còn biết đoạn tiếp theo"
  - "Colin Bryar & Bill Carr — Working Backwards (2021): PR/FAQ của Amazon"
  - https://en.wikipedia.org/wiki/INVEST_(mnemonic)
  - https://en.wikipedia.org/wiki/Rubber_duck_debugging
---

# Task Clarity & Next Steps — Khi không biết mục tiêu và bước tiếp theo

> [!summary] TL;DR
> - Cảm giác **"bị lạc"** thường là 3 vấn đề khác nhau: **(1) không rõ target**, **(2) không biết bước tiếp**, **(3) không hiểu hệ thống**. Chẩn đoán đúng loại thì mới chọn đúng công cụ.
> - **Target:** viết **Task Brief** 5 dòng và **kịch bản demo** *trước khi* code. Dòng nào không điền được là câu hỏi cần đi hỏi.
> - **Bước tiếp:** chọn **bước nhỏ nhất cho phản hồi thật** (test đỏ, endpoint hard-code, log in ra). Nối **walking skeleton** xuyên tầng trước, làm đầy sau. Thay đổi lớn → **Mikado**.
> - **Không mất ngữ cảnh:** luôn ghi `next_step` trước khi rời máy, và giới hạn làm 1–2 việc cùng lúc. Loại (3) xem [[Understanding-an-Unfamiliar-Codebase]].

---

## 1. Problem — Vấn đề cần giải quyết

### 1.1 Ba kiểu "bị lạc" — chẩn đoán trước khi chữa

| Triệu chứng | Kiểu lạc | Câu hỏi gốc | Công cụ |
| --- | --- | --- | --- |
| Code mãi không biết khi nào dừng; làm xong bị nói "không phải ý tôi" | **(1) Không rõ target** | "Xong là như thế nào?" | Task Brief · Acceptance Criteria · Working Backwards (mục 3.1–3.3) |
| Mở IDE rồi ngồi nhìn; nhảy qua 15 file mà không sửa dòng nào | **(2) Không biết bước tiếp** | "Việc nhỏ nhất làm ngay được là gì?" | Vertical slice · Walking Skeleton · Mikado · Spike (mục 3.4–3.7) |
| Sửa 1 chỗ nhưng không chắc ảnh hưởng tới đâu; không biết request đi qua đâu | **(3) Không hiểu hệ thống** | "Dữ liệu chảy như thế nào?" | [[Understanding-an-Unfamiliar-Codebase]] |
| Sáng hôm sau quên hôm qua làm tới đâu | **(2b) Mất ngữ cảnh** | "Mình đang ở đâu?" | `next_step` · nhật ký · park downhill (mục 3.9) |
| Kẹt cả buổi một lỗi | **(2c) Kẹt kỹ thuật** | "Mình đã thử gì, giả thuyết là gì?" | Giao thức gỡ kẹt 30 phút (mục 3.8) |

### 1.2 Vì sao nó xảy ra

- **Ticket mơ hồ:** "Làm chức năng giảm giá" — chưa ai nói giảm theo % hay số tiền, áp cho ai, kết hợp được không.
- **Task quá to:** "Tích hợp thanh toán" không phải một bước, là 20 bước. Não không biết bắt đầu từ đâu nên tê liệt.
- **Không có vòng phản hồi:** code 2 ngày chưa chạy lần nào → không biết mình đúng hay sai → càng làm càng mất phương hướng.
- **Context switching:** bị kéo sang bug khác, họp, review → quay lại mất 20–30 phút "khởi động".
- **Sợ làm sai:** chờ hiểu 100% mới dám làm → không bao giờ bắt đầu.

### 1.3 Ý tưởng cốt lõi

> [!important] Sự rõ ràng đến từ **hành động nhỏ + phản hồi**, không đến từ suy nghĩ thêm.
> Khi lạc: (1) **viết xuống** mình biết gì / chưa biết gì → (2) chọn **một bước nhỏ** cho mình thông tin mới → (3) **làm**, nhìn kết quả → (4) **cập nhật bản đồ**. Lặp lại.

---

## 2. Mental Model & Diagram

### 2.1 Vòng lặp thoát "sương mù"

```mermaid
flowchart LR
    F(["😵 Bị lạc"]) --> D{"Lạc kiểu gì?"}
    D -->|"Không rõ xong là gì"| T["Viết Task Brief<br/>+ kịch bản demo"]
    D -->|"Không biết làm gì tiếp"| S["Chọn bước nhỏ nhất<br/>có phản hồi thật"]
    D -->|"Không hiểu hệ thống"| M["Dựng Project Map<br/>trace 1 request"]
    T --> Q{"Còn dòng nào<br/>không điền được?"}
    Q -->|"Có"| ASK["Hỏi người giao task<br/>(kèm giả định của mình)"]
    Q -->|"Không"| S
    ASK --> S
    M --> S
    S --> A["Làm 15–60 phút"]
    A --> FB["Nhìn phản hồi:<br/>test, log, response, review"]
    FB --> U["Ghi next_step<br/>cập nhật brief/map"]
    U --> D
```

### 2.2 Chia việc: lát dọc (vertical) vs lát ngang (horizontal)

```mermaid
flowchart TB
    subgraph H["❌ Chia ngang theo tầng — 5 ngày mới chạy được lần đầu"]
        direction LR
        H1["Ngày 1-2<br/>Toàn bộ Domain"] --> H2["Ngày 3<br/>Toàn bộ DB + migration"] --> H3["Ngày 4<br/>Toàn bộ API"] --> H4["Ngày 5<br/>Ghép lại... vỡ"]
    end
    subgraph V["✅ Chia dọc theo lát mỏng — chạy được từ giờ thứ 2"]
        direction LR
        V1["Lát 1: coupon % cố định<br/>API → Handler → DB"] --> V2["Lát 2: hạn dùng"] --> V3["Lát 3: giới hạn lượt"] --> V4["Lát 4: đơn tối thiểu"]
    end
```

Mỗi lát dọc **chạy được, demo được, merge được**. Bạn luôn có một phiên bản hoạt động, và bước tiếp theo luôn rõ: "lát kế tiếp".

> [!info] Analogy — Đi đường trong sương mù
> Bạn không cần thấy cả con đường, chỉ cần thấy **10 mét phía trước** và biết **hướng đích**. Task Brief là la bàn (hướng đích). Bước nhỏ + phản hồi là đèn pha (10 mét). Project Map là bản đồ (để không đi vòng).

---

## 3. Implementation — Bộ công cụ

### 3.1 Task Brief — 5 dòng trước khi code

Dùng template [[task-brief-template]]. Bản tối thiểu:

```text
🎯 Mục tiêu:   Ai được lợi gì? (outcome, KHÔNG phải "thêm API X")
❓ Vì sao:     Vấn đề nghiệp vụ nào đang xảy ra?
✅ Xong khi:   2–4 tiêu chí kiểm tra được
🚫 Không làm:  Phạm vi bị loại khỏi lần này
⚠️ Chưa chắc:  Câu hỏi cần hỏi / giả định đang dùng
```

**Ví dụ thật — ticket "Thêm mã giảm giá":**

| Dòng | ❌ Mơ hồ | ✅ Rõ |
| --- | --- | --- |
| Mục tiêu | Thêm API coupon | Khách nhập mã khi checkout và thấy tổng tiền giảm đúng, để chiến dịch Black Friday chạy được |
| Vì sao | Sếp bảo | Marketing đang phải giảm giá thủ công qua CSKH, sai và chậm |
| Xong khi | Chạy được | (1) Mã `SALE10` giảm 10% đơn Draft. (2) Mã hết hạn → 422 kèm thông báo. (3) Mỗi đơn tối đa 1 mã. (4) Tổng tiền lưu DB đúng sau khi giảm |
| Không làm | — | Không làm UI quản lý mã (seed bằng SQL). Không cộng dồn nhiều mã. Không giảm phí ship |
| Chưa chắc | — | Giảm trước hay sau VAT? → *giả định: trước VAT, đã hỏi PO* |

> [!tip] Outcome vs Output
> **Output** = thứ bạn làm ra (API, bảng, màn hình). **Outcome** = thay đổi mà ai đó nhận được (khách được giảm giá đúng). Viết mục tiêu bằng outcome thì bạn mới biết khi nào *đủ*, và có quyền chọn giải pháp đơn giản hơn.

**Câu hỏi làm rõ nên hỏi người giao task** (hỏi kèm giả định của mình để họ chỉ cần trả lời Có/Không):
- "Mình hiểu mục tiêu là X để giải quyết Y — đúng không?"
- "Trường hợp Z (edge case) thì nên xử lý thế nào? Mình đang định làm A."
- "Cái gì *không* cần làm trong lần này?"
- "Khi nào cần xong? Có phần nào cần trước không?"
- "Ai sẽ dùng/kiểm tra? Mình demo cho ai?"

### 3.2 Acceptance Criteria dạng Given / When / Then

Biến "Xong khi" thành tiêu chí **kiểm tra được** — và gần như dịch thẳng ra test:

```text
Given đơn hàng Draft tổng 1.000.000đ và mã SALE10 (giảm 10%, còn hạn)
When  khách áp mã SALE10
Then  tổng đơn là 900.000đ và đơn ghi nhận mã SALE10

Given mã SALE10 đã hết hạn hôm qua
When  khách áp mã
Then  trả 422 với lỗi "Coupon.Expired" và tổng đơn không đổi
```

```csharp
// Tiêu chí ở trên → test đầu tiên (đỏ) — chính là "bước tiếp theo" rõ ràng nhất
[Fact]
public void ApplyCoupon_reduces_total_by_percentage()
{
    var order = OrderBuilder.Draft().WithItem("SKU-1", 1, 1_000_000m).Build();
    var coupon = Coupon.Percentage("SALE10", 10, validUntil: Today.AddDays(1));

    order.ApplyCoupon(coupon, Today);

    Assert.Equal(900_000m, order.Total);
}
```

### 3.3 Working Backwards — viết đích đến trước

Trước khi code, viết **mô tả PR** hoặc **kịch bản demo** như thể đã làm xong:

```markdown
## PR: Áp mã giảm giá cho đơn hàng
- Thêm `POST /api/orders/{id}/coupon` nhận `{ "code": "SALE10" }`
- `Order.ApplyCoupon()` kiểm tra hạn dùng, trạng thái Draft, 1 mã/đơn
- Lỗi trả ProblemDetails 422: Coupon.Expired, Coupon.NotFound, Order.CouponAlreadyApplied
- Migration: thêm cột `CouponCode`, `DiscountAmount` vào Orders
### Demo
1. Tạo đơn 1.000.000đ → 2. Áp SALE10 → tổng 900.000đ → 3. Áp lại → 422
```

Viết được đoạn này = bạn đã có **target** và gần như có **kế hoạch**. Viết không được = bạn chưa hiểu task (quay lại 3.1). Đây là tinh thần PR/FAQ "Working Backwards" của Amazon, thu nhỏ cho một task.

### 3.4 Chia task thành lát dọc

Nguyên tắc: mỗi lát **xuyên đủ tầng**, **chạy được**, **nhỏ (≤ 1 ngày)**. Kiểm nhanh bằng **INVEST**: Independent, Negotiable, Valuable, Estimable, Small, Testable.

| Lát | Nội dung | Demo được gì |
| --- | --- | --- |
| 0 | Walking skeleton: endpoint `POST /coupon` → handler → trả 200, chưa logic | Gọi được API, request đi hết các tầng |
| 1 | Coupon % cố định, không điều kiện, lưu DB | Áp `SALE10` → tổng giảm |
| 2 | Kiểm hạn dùng + trạng thái Draft | Mã hết hạn → 422 |
| 3 | 1 mã / đơn | Áp lần 2 → 422 |
| 4 | Coupon số tiền cố định | `GIAM50K` → giảm 50.000đ |

> [!tip] Mẹo nhận ra task quá to
> Nếu không ước lượng được trong khoảng "vài giờ đến 1 ngày", hoặc phần "Xong khi" dài hơn 5 dòng → **chia tiếp**.

### 3.5 Walking Skeleton / Tracer Bullet

Một **đường mỏng chạy thật xuyên mọi tầng**, chưa có logic. Mục đích: xác nhận kiến trúc và wiring (DI, routing, DB, serialization) hoạt động — trước khi đầu tư vào logic.

```csharp
// Lát 0 — chưa có nghiệp vụ, nhưng request đi hết đường ống thật
public sealed record ApplyCouponCommand(Guid OrderId, string Code) : ICommand<Guid>;

public sealed class ApplyCouponCommandHandler(IApplicationDbContext db)
    : IRequestHandler<ApplyCouponCommand, Guid>
{
    public async Task<Guid> Handle(ApplyCouponCommand request, CancellationToken ct)
    {
        // TODO lát 1: gọi order.ApplyCoupon(...)
        var exists = await db.Orders.AnyAsync(o => o.Id == request.OrderId, ct); // chạm DB thật
        return exists ? request.OrderId : throw new NotFoundException("Order", request.OrderId);
    }
}
```

Sau khi skeleton chạy, **bước tiếp theo luôn hiển nhiên**: thay TODO bằng logic của lát kế tiếp. Không còn cảnh "không biết bắt đầu từ đâu".

> [!info] Tracer bullet ≠ prototype
> *Prototype* làm để học rồi **vứt đi**. *Tracer bullet* là code **giữ lại** và làm đầy dần (theo *The Pragmatic Programmer*).

### 3.6 Mikado Method — cho thay đổi lớn, đan xen

Dùng khi: "đổi cái này thì vỡ 30 chỗ, sửa 30 chỗ lại vỡ chỗ khác". Quy trình:

1. Ghi **mục tiêu** ở gốc.
2. **Thử làm trực tiếp** (thô bạo cũng được).
3. Nhìn cái gì vỡ → mỗi chỗ vỡ thành một **điều kiện tiên quyết** (node con).
4. **Revert** toàn bộ (`git restore .`) — quan trọng!
5. Chọn một **lá** (node không có con), làm nó, commit. Lặp lại cho tới khi gốc làm được.

```mermaid
flowchart TB
    G["🎯 Bỏ MediatR, gọi handler trực tiếp<br/>(do MediatR 13 cần license)"]
    G --> A["Controller inject handler<br/>thay vì ISender"]
    G --> B["Thay Pipeline Behaviors<br/>bằng Decorator (Scrutor)"]
    G --> C["Thay INotification<br/>bằng IDomainEventDispatcher"]
    B --> B1["Tạo interface ICommandHandler<br/>của riêng mình"]
    B --> B2["Viết ValidationDecorator<br/>+ UnitOfWorkDecorator"]
    A --> B1
    C --> C1["Viết dispatcher<br/>dùng IEnumerable handler"]

    classDef leaf fill:#bbf7d0,stroke:#15803d,color:#111
    class B1,B2,C1 leaf
```

Màu xanh = lá, làm được ngay, mỗi lá một commit xanh. Cây Mikado chính là **danh sách "bước tiếp theo" tự sinh ra** — không bao giờ lạc.

### 3.7 Spike có giới hạn thời gian

Khi **không biết cách làm** (thư viện mới, API lạ), đừng vừa học vừa code thật. Làm spike:

```text
🔬 Spike: Dùng Ardalis.Specification với EF Core 10 được không?
⏱️ Timebox: 90 phút
❓ Câu hỏi cần trả lời: (1) compile với EF 10? (2) paging + include? (3) license?
📦 Output: 1 đoạn ghi chú + đoạn code mẫu, code spike KHÔNG merge
```

Hết giờ mà chưa có đáp án → đó cũng là một đáp án ("phức tạp hơn dự tính") → mang đi hỏi hoặc chọn hướng khác.

### 3.8 Giao thức gỡ kẹt 30 phút

```mermaid
flowchart LR
    K["Kẹt"] --> W["Viết ra 3 dòng:<br/>1 Đang cố làm gì<br/>2 Đã thử gì, kết quả<br/>3 Giả thuyết nguyên nhân"]
    W --> R{"Tự thấy ra<br/>khi viết?"}
    R -->|"Có (khoảng 50%)"| DONE["Tiếp tục"]
    R -->|"Không"| MIN["Thu nhỏ: tái hiện lỗi<br/>bằng ví dụ nhỏ nhất"]
    MIN --> T{"Quá 30 phút?"}
    T -->|"Chưa"| W
    T -->|"Rồi"| ASK["Hỏi người khác / AI<br/>gửi kèm 3 dòng ở trên"]
```

**Mẫu câu hỏi tốt** (người nhận trả lời được trong 2 phút):

```text
Mình đang: áp coupon, gọi SaveChanges thì lỗi DbUpdateConcurrencyException.
Đã thử: (1) xem SQL log → EF chạy UPDATE OrderItems thay vì INSERT; (2) Id sinh bằng Guid.CreateVersion7().
Giả thuyết: EF tưởng item mới là item cũ vì Id đã có giá trị.
Câu hỏi: có phải cần ValueGeneratedNever() không?
```

> [!tip] Rubber duck debugging
> Giải thích vấn đề **từng dòng** cho một vật vô tri (hoặc viết ra) buộc bạn diễn đạt các giả định ngầm — thường lỗi nằm ngay ở giả định đó.

### 3.9 Không mất ngữ cảnh

| Kỹ thuật | Cách làm |
| --- | --- |
| **Park downhill** | Kết thúc phiên làm việc **khi còn biết rõ bước kế tiếp** (Hemingway dừng viết khi còn biết đoạn sau). Tệ nhất là dừng đúng lúc vừa giải xong một việc khó. |
| **`next_step` luôn có giá trị** | Trước khi rời máy, ghi 1 dòng vào trường `next_step` của Task Brief → hiện trên [[Home]]. |
| **Test đỏ để lại** | Để sẵn một test fail mô tả việc tiếp theo — sáng mai chạy test là biết làm gì. |
| **Nhật ký 3 dòng/ngày** | `Làm được gì · Kẹt ở đâu · Bước tiếp theo` trong mục Nhật ký của brief. |
| **WIP limit 1–2** | Không làm quá 2 task cùng lúc. Bị kéo sang việc khác → ghi `next_step` trước khi chuyển. |
| **Commit nhỏ, message rõ** | `git log` chính là nhật ký tự động: "lát 1: coupon % lưu DB". |

### 3.10 Zoom out hằng tuần (15 phút)

Thứ Sáu, mở [[Home]] và [[Learning-Board]], tự hỏi:
1. Việc mình đang làm có phải việc **quan trọng nhất** không?
2. Task nào đang `blocked` — cần ai gỡ?
3. Tuần sau **1 việc** nhất định phải xong là gì?
4. Học được gì → note nào cần tạo/cập nhật?

---

## 4. Comparison — Đối chiếu với cách làm quen thuộc

| Khái niệm quen (Scrum/Jira, Java team) | Trong vault này | Ghi chú |
| --- | --- | --- |
| User Story / Ticket Jira | [[task-brief-template]] | Brief là *bản hiểu của bạn* về ticket, không thay ticket |
| Acceptance Criteria | Mục "✅ Xong khi" + Given/When/Then | Dịch thẳng ra test xUnit (như JUnit + AssertJ) |
| Definition of Done của team | Checklist cuối brief | Build xanh, test, migration, review, docs |
| Spike story | Mục 3.7 | Timebox, output là kiến thức |
| Standup "hôm qua/hôm nay/blocker" | Nhật ký 3 dòng | Tự standup với chính mình |
| Sprint review | Zoom out thứ Sáu | |

> [!warning] Bẫy khi chuyển từ Java sang .NET
> - Đang học stack mới nên **"unknown unknowns" nhiều hơn bình thường** → ước lượng gấp 1.5–2 lần, và dùng **spike** thường xuyên hơn so với khi làm Spring.
> - Đừng cố viết theo "cách Spring" rồi vật lộn với framework: khi thấy mình chống lại .NET (ví dụ tìm component scan, tìm AOP proxy) → dừng, tra [[Java-to-DotNet-Mental-Map]].
> - Lỗi DI kiểu `Unable to resolve service` không phải "bug khó" — gần như luôn là quên đăng ký. Áp giao thức 30 phút trước khi tự nghi ngờ bản thân.

---

## 5. Trade-offs & Best Practices

### ✅ Ưu điểm
- Giảm làm lại (rework) vì hiểu sai yêu cầu.
- Luôn có một phiên bản chạy được → bị cắt ngang vẫn có giá trị.
- Quay lại task sau 3 ngày vẫn vào việc trong 5 phút.
- Câu hỏi gửi người khác ngắn, rõ → được trả lời nhanh, và bạn trông chuyên nghiệp.

### ❌ Nhược điểm / Chi phí
- Tốn 10–20 phút đầu mỗi task để viết brief.
- Dễ biến thành **analysis paralysis** nếu cố viết brief "hoàn hảo".

### 🎯 Khi nào dùng — khi nào KHÔNG dùng

| Dùng đầy đủ khi | Dùng bản rút gọn / bỏ qua khi |
| --- | --- |
| Task > nửa ngày, có nghiệp vụ, nhiều bên liên quan | Sửa typo, bump version, task < 1 giờ |
| Ticket mơ hồ, 1 dòng | Ticket đã có AC rõ ràng (chỉ cần copy vào) |
| Codebase lạ / stack mới | Việc lặp lại đã làm nhiều lần |

### 📋 Best practices
- [ ] Không bắt đầu code khi mục "Xong khi" còn trống.
- [ ] Hỏi kèm giả định của mình, không hỏi câu mở "làm thế nào ạ?".
- [ ] Lát đầu tiên luôn là walking skeleton chạy được.
- [ ] Mỗi phiên làm việc kết thúc bằng một dòng `next_step`.
- [ ] Kẹt 30 phút → viết 3 dòng → hỏi.
- [ ] Thay đổi lớn → vẽ cây Mikado trước khi sửa.

### 🐞 Lỗi thường gặp

| Lỗi | Hậu quả | Cách sửa |
| --- | --- | --- |
| Code ngay khi nhận ticket | Làm sai ý, làm lại | Brief 5 dòng trước |
| Chia task theo tầng (Domain → DB → API) | Ngày 5 mới chạy lần đầu, ghép lại vỡ | Chia lát dọc |
| Ôm kẹt cả ngày vì ngại hỏi | Mất thời gian, stress | Quy tắc 30 phút |
| Hỏi "nó không chạy, giúp với" | Người khác phải hỏi ngược 5 câu | Mẫu câu hỏi 3 dòng |
| Làm 4 task song song | Cái nào cũng dở, mất ngữ cảnh | WIP limit 1–2 |
| Spike không timebox | Spike biến thành 3 ngày nghiên cứu | Đặt giờ và câu hỏi cụ thể |
| Sửa Mikado không revert | Codebase ở trạng thái vỡ nhiều ngày | Revert, làm từ lá |

---

## 6. Self-check — Câu hỏi tự kiểm tra

> [!question]- Ba kiểu "bị lạc" là gì và mỗi kiểu dùng công cụ nào?
> (1) Không rõ target → Task Brief, Acceptance Criteria, Working Backwards. (2) Không biết bước tiếp → lát dọc, walking skeleton, Mikado, spike; kèm chống mất ngữ cảnh bằng `next_step`. (3) Không hiểu hệ thống → Project Map, trace một request ([[Understanding-an-Unfamiliar-Codebase]]).

> [!question]- Outcome khác output thế nào? Vì sao mục tiêu nên viết bằng outcome?
> Output là thứ làm ra (API, bảng); outcome là thay đổi người dùng nhận được. Viết bằng outcome cho biết khi nào *đủ*, cho phép chọn giải pháp đơn giản hơn và tránh làm thừa.

> [!question]- Walking skeleton khác prototype ở đâu?
> Walking skeleton (tracer bullet) là code thật, giữ lại, xuyên mọi tầng, rồi được làm đầy dần. Prototype làm để học và vứt đi.

> [!question]- Trong Mikado Method, vì sao phải revert sau mỗi lần thử?
> Để codebase luôn ở trạng thái xanh. Lần thử chỉ để *khám phá* điều kiện tiên quyết; thay đổi thật được làm từ lá lên gốc, mỗi bước một commit xanh.

> [!question]- (Phỏng vấn) "Bạn làm gì khi nhận một yêu cầu mơ hồ?"
> Viết lại hiểu biết của mình thành mục tiêu + tiêu chí hoàn thành có thể kiểm tra; liệt kê giả định và câu hỏi; xác nhận với người yêu cầu (kèm giả định để họ trả lời nhanh); chia thành lát dọc nhỏ và demo lát đầu sớm để lấy phản hồi.

---

## 7. Liên kết & Tham khảo
- **Bản đồ:** [[Architecture-Design-MOC]] · [[Home]]
- **Template:** [[task-brief-template]] · [[project-map-template]]
- **Note liên quan:** [[Understanding-an-Unfamiliar-Codebase]] · [[Design-Thinking-Process]] · [[Code-Smells-and-Refactoring]] · [[Vertical-Slice-Architecture]]
- **Nguồn:** *The Pragmatic Programmer* (Tracer Bullets) · Alistair Cockburn (Walking Skeleton) · *The Mikado Method* (Ellnestam & Brolund) · *Working Backwards* (Bryar & Carr) · INVEST (Bill Wake)
