---
title: "Understanding AI-Generated Code"
aliases: [Đọc hiểu code AI viết, Review code AI, AI giải thích quá cao siêu, Comprehension debt]
type: howto
status: draft
tags: [mindset, ai-assisted-coding, code-review, learning]
topics: ["Mindset", "Working Method", "AI-assisted Development"]
java_equivalent: "Không phụ thuộc ngôn ngữ — giống review PR của đồng nghiệp; phần riêng: bảng 'cú pháp .NET AI hay dùng ↔ tương đương Java'"
related: ["[[AI-Prompt-Library]]", "[[ai-change-review-template]]", "[[Understanding-an-Unfamiliar-Codebase]]", "[[Task-Clarity-and-Next-Steps]]", "[[Java-to-DotNet-Mental-Map]]", "[[Architecture-Design-MOC]]"]
created: 2026-12-15
updated: 2026-12-15
sources:
  - "Richard Feynman — kỹ thuật 'giải thích lại bằng lời đơn giản' (Feynman technique)"
  - "Peter Naur — Programming as Theory Building (1985)"
---

# Understanding AI-Generated Code — Đọc và hiểu code AI viết cho mình

> [!summary] TL;DR
> - Vấn đề không nằm ở việc AI giải thích dở, mà là **AI làm một bước quá lớn** và **giải thích không nhắm đúng người nghe**. Sửa cả hai: **chia nhỏ trước khi code**, và **nói rõ trình độ + cách giải thích mình cần**.
> - **Đọc theo luồng, không đọc theo danh sách file:** diff stat → **test** → **điểm vào** → luồng nghiệp vụ → hạ tầng → cấu hình. Đánh dấu mỗi file 🟢/🟡/🔴 và **chỉ hỏi về 🟡🔴**.
> - Áp dụng cho **mọi công cụ AI** (ChatGPT, Gemini, Copilot, Claude, Cursor…) — đây là kỹ năng làm việc, không phụ thuộc tool.
> - Khi giải thích "cao siêu": yêu cầu **ví dụ chạy với giá trị cụ thể**, **so sánh với Spring**, **3 mức zoom**, và **định nghĩa mọi thuật ngữ mới**. Prompt có sẵn ở [[AI-Prompt-Library]].
> - **Quy tắc vàng:** không merge code mà mình **không tự giải thích lại được** bằng lời của mình (teach-back).

---

## 1. Problem — Vấn đề cần giải quyết

### 1.1 Bối cảnh

Bạn viết requirement, AI sinh ra 14 file, 600 dòng. Code chạy. Nhưng:
- Không biết nên mở file nào trước.
- Hỏi "giải thích giúp" → nhận về một đoạn đầy *"leverages the mediator pattern to decouple cross-cutting concerns via pipeline behaviors"*.
- Một tuần sau có bug ở phần đó → không biết sửa từ đâu.

### 1.2 Vì sao xảy ra

| Nguyên nhân | Biểu hiện |
| --- | --- |
| **Bước quá lớn** | Một prompt → cả feature, nhiều tầng, nhiều khái niệm mới cùng lúc |
| **AI không biết bạn là ai** | Giải thích cho "người đọc trung bình", không cho dev Java đang học .NET |
| **Giải thích *cái gì* thay vì *vì sao* và *chạy thế nào*** | Kể tên pattern thay vì đi qua code với dữ liệu thật |
| **Thuật ngữ chồng thuật ngữ** | Định nghĩa A bằng B, B bằng C — không có gì neo vào thứ bạn đã biết |
| **Đọc thụ động** | Đọc lời giải thích ≠ hiểu; không chạy, không thử phá, không tự giải thích lại |

### 1.3 Rủi ro nếu bỏ qua — "comprehension debt"

Code mình không hiểu là **nợ**: mỗi lần sửa, debug, review hay phỏng vấn đều phải trả lãi. Nó còn nguy hiểm hơn nợ kỹ thuật vì bạn **không biết** nó sai chỗ nào: AI có thể dùng API không tồn tại, bỏ sót edge case, thêm phức tạp không cần thiết, hoặc sửa cả những file bạn không yêu cầu.

### 1.4 Ý tưởng cốt lõi

> [!important] Hiểu = tự dựng lại được "lý thuyết" của thay đổi (Peter Naur)
> Bạn hiểu một thay đổi khi trả lời được: **nó làm gì · dữ liệu chạy qua đâu · vì sao viết thế này mà không thế khác · sửa X thì đụng đâu**. Mọi kỹ thuật dưới đây đều nhằm giúp bạn tự trả lời 4 câu đó, chứ không phải đọc thêm lời giải thích.

---

## 2. Mental Model & Diagram

### 2.1 Ba giai đoạn: trước — trong — sau khi AI code

```mermaid
flowchart LR
    subgraph B["① TRƯỚC — phòng bệnh"]
        direction TB
        B1["Task Brief rõ<br/>+ tiêu chí Xong khi"]
        B2["Yêu cầu AI lập kế hoạch<br/>và liệt kê file sẽ sửa"]
        B3["Chia lát nhỏ:<br/>1 lát = 1 lần code"]
        B4["Khai báo trình độ<br/>và cách giải thích mong muốn"]
        B1 --> B2 --> B3
        B4 -.-> B2
    end
    subgraph D["② ĐỌC — theo luồng"]
        direction TB
        D1["Diff stat + tóm tắt"] --> D2["Test"] --> D3["Điểm vào"] --> D4["Logic nghiệp vụ"] --> D5["Hạ tầng, cấu hình"]
    end
    subgraph A["③ SỞ HỮU — kiểm chứng"]
        direction TB
        A1["Chạy + debug<br/>với input thật"] --> A2["Thử phá<br/>1 dòng xem test đỏ"] --> A3["Tự giải thích lại<br/>(teach-back)"] --> A4["Ghi khái niệm mới<br/>vào vault"]
    end
    B --> D --> A
```

### 2.2 Ba mức zoom của một lời giải thích

```mermaid
flowchart TB
    Z1["🔭 Mức 1 — 1 câu<br/>Thay đổi này làm gì cho người dùng?"]
    Z2["🗺️ Mức 2 — 1 đoạn + 1 sơ đồ<br/>Request đi qua những file nào, theo thứ tự nào?"]
    Z3["🔬 Mức 3 — từng dòng với giá trị thật<br/>Input X thì biến nào mang giá trị gì ở dòng nào?"]
    Z1 -->|"còn mơ hồ"| Z2 -->|"còn mơ hồ"| Z3
```

Lời giải thích "cao siêu" thường là **mức 2 viết bằng thuật ngữ** mà thiếu **mức 1** (để có neo) và **mức 3** (để thấy cụ thể). Hãy luôn yêu cầu đủ 3 mức, theo thứ tự.

> [!info] Analogy — Nhận bàn giao từ đồng nghiệp
> Coi AI như một đồng nghiệp rất nhanh nhưng **mới vào team, hay tự tin quá mức**. Bạn sẽ không merge PR 600 dòng của người mới mà không review. Bạn sẽ bảo họ: "chia PR nhỏ lại, viết mô tả, chỉ cho anh luồng chính, demo cho anh xem".

---

## 3. Implementation — Cách làm cụ thể

### 3.1 TRƯỚC khi AI code — để không phải "giải mã" sau này

**a) Bắt đầu từ Task Brief.** Đưa cho AI phần *Mục tiêu*, *Xong khi*, *Không làm* trong [[task-brief-template]] thay vì một câu mơ hồ. Requirement càng rõ, code càng ít "sáng tạo" ngoài ý muốn.

**b) Kế hoạch trước, code sau.** Yêu cầu AI trả về **kế hoạch + danh sách file sẽ tạo/sửa + khái niệm mới sẽ dùng**, bạn duyệt rồi mới cho code. Một số công cụ có sẵn chế độ "lập kế hoạch" (plan/ask mode); không có thì chỉ cần nói rõ *"chưa code"* trong prompt.

```text
Chưa code vội. Hãy đưa kế hoạch:
1. Các bước (mỗi bước có thể chạy/test được)
2. File sẽ tạo/sửa ở mỗi bước, và mỗi file thuộc tầng nào
3. Khái niệm/pattern/thư viện mới mà tôi có thể chưa biết — mỗi cái 1 câu giải thích
Tôi duyệt xong mới bắt đầu.
```

**c) Một lát mỗi lần.** Cho AI code **một lát dọc** (xem [[Task-Clarity-and-Next-Steps#3.4 Chia task thành lát dọc]]), bạn đọc hiểu xong, **commit**, rồi mới sang lát sau. 150 dòng đọc trong 15 phút tốt hơn 600 dòng không bao giờ đọc hết.

**d) Khai báo người nghe một lần, dùng mãi.** AI không biết bạn là ai, nên hãy nói cho nó biết — một lần, ở **đầu mỗi cuộc trò chuyện**, hoặc lưu vào chỗ "chỉ dẫn cố định" nếu công cụ có hỗ trợ. Một khối chỉ dẫn tốt có 4 phần:

| Phần | Nói gì | Ví dụ |
| --- | --- | --- |
| **Tôi là ai** | Nền tảng + thứ đang học | "Backend dev Java/Spring nhiều năm, đang học C#/.NET. Không cần giải thích OOP cơ bản." |
| **Nhịp làm việc** | Kích thước mỗi bước | "Mỗi lần chỉ làm một bước nhỏ chạy được, rồi dừng để tôi đọc." |
| **Khuôn giải thích** | Thứ tự và hình thức | "1 câu tóm tắt → bảng file → luồng chạy với input cụ thể → thuật ngữ mới kèm tương đương Java." |
| **Giới hạn** | Những gì không được làm | "Không sửa ngoài phạm vi, không thêm thư viện khi chưa hỏi." |

Bản đầy đủ để copy: [[AI-Prompt-Library#0. Khối chỉ dẫn mở đầu — dán một lần cho mỗi cuộc trò chuyện]].

> [!tip] Lưu chỉ dẫn ở đâu để khỏi dán lại
> Nhiều công cụ có chỗ lưu chỉ dẫn dùng chung cho mọi cuộc trò chuyện hoặc cho một project — thường tên là *custom instructions*, *project instructions*, *rules* hoặc một file chỉ dẫn đặt trong repo. Tên và vị trí khác nhau theo từng tool và hay thay đổi, nên tra docs của tool bạn đang dùng. Nếu không có, chỉ cần dán khối chỉ dẫn ở tin nhắn đầu tiên.

> [!tip] Chế độ "học"
> Khi đang học chủ đề mới, yêu cầu AI **chỉ viết khung** (chữ ký hàm, TODO) để bạn tự viết phần thân, rồi nhờ nó review. Một số công cụ có sẵn chế độ học/giải thích như vậy.

### 3.2 SAU khi AI code — đọc theo thứ tự này

**Bước 1 — Bản đồ thay đổi (5 phút)**

```bash
git status
git diff --stat            # file nào thay đổi, bao nhiêu dòng
git diff --stat HEAD~1     # nếu AI đã commit
```

Lập bảng (template [[ai-change-review-template]] có sẵn):

| File | Tầng | Vai trò (1 câu) | Mức hiểu |
| --- | --- | --- | --- |
| `ApplyCouponCommand.cs` | Application | Dữ liệu request đầu vào | 🟢 |
| `ApplyCouponCommandHandler.cs` | Application | Điều phối: lấy order, gọi domain, lưu | 🟡 |
| `Order.cs` | Domain | Thêm `ApplyCoupon` + quy tắc | 🟡 |
| `CouponConfiguration.cs` | Infrastructure | Map bảng Coupons | 🔴 |
| `20261215_AddCoupon.cs` | Migration | Thêm bảng, cột | 🟢 |

**Bước 2 — Đọc test trước.** Test cho biết code *được kỳ vọng* làm gì, bằng ngôn ngữ ví dụ cụ thể. Không có test → đó là câu hỏi đầu tiên dành cho AI.

**Bước 3 — Đọc từ điểm vào và đi theo luồng.** Mở endpoint/controller → handler → domain → repository/DbContext. Đây chính là quy trình trong [[Understanding-an-Unfamiliar-Codebase#3.4 Debug một request từ đầu tới cuối — bước quan trọng nhất]], áp dụng cho một thay đổi nhỏ.

**Bước 4 — Thứ tự ưu tiên đọc theo loại file:**

| Ưu tiên | Loại file | Đọc thế nào |
| --- | --- | --- |
| 1 | Test | Đọc kỹ — đây là đặc tả |
| 2 | Endpoint / Controller | Đọc kỹ — input/output của tính năng |
| 3 | Domain (entity, value object) | **Đọc kỹ nhất** — nơi chứa quy tắc nghiệp vụ |
| 4 | Handler / Application service | Đọc kỹ — thứ tự các bước |
| 5 | Infrastructure (EF config, repository) | Đọc lướt, hỏi khi 🔴 |
| 6 | Migration | Kiểm tra cột/kiểu/index có đúng ý không |
| 7 | DI registration, DTO, mapping | Lướt — chỉ kiểm tra có đăng ký đủ |
| 8 | File cấu hình, `.csproj` | Kiểm tra package mới AI tự thêm |

**Bước 5 — Chạy và quan sát.** Đặt breakpoint ở endpoint, gọi API với một input cụ thể, step qua từng dòng. Thấy giá trị thật thay đổi giúp hiểu nhanh hơn đọc 10 lời giải thích.

**Bước 6 — Chỉ hỏi về 🟡 và 🔴.** Hỏi **từng file, từng hàm** — không hỏi "giải thích toàn bộ". Prompt mẫu ở [[AI-Prompt-Library#2. Khi lời giải thích quá cao siêu]].

### 3.3 Khi lời giải thích "quá cao siêu" — 8 cách kéo nó xuống mặt đất

| # | Kỹ thuật | Câu yêu cầu ngắn |
| --- | --- | --- |
| 1 | **Khai báo người nghe** | "Giải thích cho dev Java/Spring mới học C#, không dùng thuật ngữ chưa định nghĩa." |
| 2 | **Ví dụ với giá trị thật** | "Đi qua code với input `{orderId: 1, code: 'SALE10'}`, mỗi bước ghi giá trị biến." |
| 3 | **So sánh với Spring** | "Đoạn này nếu viết bằng Spring Boot thì trông thế nào?" |
| 4 | **3 mức zoom** | "Giải thích 1 câu, rồi 1 đoạn kèm sơ đồ, rồi từng dòng." |
| 5 | **Hỏi *vì sao* thay vì *cái gì*** | "Nếu xoá dòng 42 thì chuyện gì xảy ra? Vì sao không làm cách đơn giản hơn?" |
| 6 | **Phiên bản tối giản** | "Viết lại phiên bản đơn giản nhất không dùng pattern, rồi chỉ ra pattern thêm được gì." |
| 7 | **Bảng thuật ngữ** | "Liệt kê mọi thuật ngữ bạn vừa dùng, mỗi cái 1 câu đời thường." |
| 8 | **Chú thích từng dòng** | "Trả lại đúng hàm này, thêm comment tiếng Việt ở mỗi dòng: dòng này làm gì, vì sao." |

**Ví dụ — trước và sau:**

> [!failure] ❌ Câu hỏi mơ hồ → câu trả lời "cao siêu"
> **Hỏi:** "Giải thích code này."
> **Trả lời:** "Handler tận dụng pipeline behavior của MediatR để tách biệt các cross-cutting concern, trong khi aggregate root đảm bảo tính nhất quán của invariant trong consistency boundary…"

> [!success] ✅ Câu hỏi có người nghe + ví dụ cụ thể → câu trả lời hiểu được
> **Hỏi:** "Tôi quen Spring, mới học .NET. Đi qua `ApplyCouponCommandHandler` với input `orderId = 1, code = "SALE10"`, đơn đang 1.000.000đ. Mỗi dòng chạy cho biết giá trị biến. Chỗ nào giống Spring thì so sánh."
> **Trả lời (rút gọn):**
> 1. Controller nhận JSON → tạo `ApplyCouponCommand(1, "SALE10")` — giống `@RequestBody` map vào DTO.
> 2. `sender.Send(...)` → trước khi tới handler, `ValidationBehavior` kiểm tra code không rỗng — giống `@Valid` chạy trước method.
> 3. Handler: `order` = đơn số 1, `Status = Draft`, `Total = 1.000.000`.
> 4. `coupon` = SALE10, giảm 10%, hạn 31/12.
> 5. `order.ApplyCoupon(coupon, today)` → kiểm hạn OK → `Total = 900.000`.
> 6. `UnitOfWorkBehavior` gọi `SaveChanges` → `UPDATE Orders SET Total = 900000…` — giống `@Transactional` commit ở cuối method.

### 3.4 Sở hữu code — biến "AI viết" thành "mình hiểu"

| Kỹ thuật | Cách làm | Vì sao hiệu quả |
| --- | --- | --- |
| **Teach-back (Feynman)** | Tự viết 5–7 dòng giải thích thay đổi bằng lời của mình → nhờ AI **chỉ ra chỗ sai**, không viết lại hộ | Lỗ hổng hiểu biết lộ ra khi phải tự diễn đạt |
| **AI hỏi ngược bạn** | "Hỏi tôi 5 câu về thay đổi này, từ dễ tới khó, chờ tôi trả lời rồi chấm" | Chuyển từ đọc thụ động sang nhớ chủ động |
| **Thử phá có chủ đích** | Đổi `>` thành `>=`, xoá một dòng validate → chạy test | Test có đỏ không? Không đỏ = thiếu test, và bạn hiểu dòng đó bảo vệ gì |
| **Tự viết lại một phần nhỏ** | Xoá thân một hàm ngắn, tự viết lại, so với bản AI | Cách nhanh nhất để thật sự nhớ cú pháp mới |
| **Tự viết mô tả PR / commit message** | Không nhờ AI viết | Viết được = hiểu được |
| **Ghi vào vault** | Khái niệm mới (ví dụ `IPipelineBehavior`) → note bằng [[note-template]] | Lần sau gặp lại, đọc note của chính mình |

> [!important] Quy tắc trước khi merge
> - [ ] Mình giải thích được **từng file** trong diff làm gì (không còn 🔴).
> - [ ] Mình đã **chạy** và thấy luồng chính hoạt động với input thật.
> - [ ] Test đỏ khi mình cố tình làm sai.
> - [ ] Không có file/package nào thay đổi ngoài phạm vi yêu cầu.
> - [ ] Mình tự viết được mô tả PR.

### 3.5 Checklist review nhanh code AI (lỗi AI hay mắc)

| Kiểm tra | Dấu hiệu |
| --- | --- |
| **API không tồn tại / sai version** | Method lạ, build lỗi, hoặc chỉ có trong version khác của thư viện |
| **Sửa ngoài phạm vi** | File không liên quan trong `git diff --stat`, đổi format hàng loạt |
| **Thêm package không hỏi** | Dòng `PackageReference` mới trong `.csproj` — kiểm tra license (ví dụ MediatR 13+, MassTransit v9) |
| **Over-engineering** | Interface + factory + strategy cho thứ chỉ có một cách làm → xem [[Core-Design-Principles#YAGNI]] |
| **Nuốt exception** | `catch (Exception) { }` hoặc log rồi bỏ qua |
| **Thiếu `CancellationToken` / dùng `.Result`** | Gọi async nhưng chặn luồng |
| **Bảo mật** | Nối chuỗi SQL, log dữ liệu nhạy cảm, bỏ `[Authorize]` |
| **Test "giả"** | Test chỉ kiểm tra mock được gọi, không kiểm tra kết quả; hoặc test luôn xanh |
| **Comment/tên sai sự thật** | Comment mô tả khác với code thực tế làm |

---

## 4. Comparison — Cú pháp .NET mà AI hay dùng ↔ Java/Spring

Phần lớn cảm giác "cao siêu" khi đọc code .NET của AI đến từ **cú pháp gọn** mà bên Java viết dài hơn. Tra bảng này trước khi hỏi:

| Thấy trong code AI | Nghĩa là | ☕ Tương đương Java/Spring |
| --- | --- | --- |
| `public sealed class Handler(IApplicationDbContext db)` | **Primary constructor**: tham số constructor dùng thẳng trong class | Constructor injection + field `private final` (Lombok `@RequiredArgsConstructor`) |
| `public sealed record OrderDto(Guid Id, decimal Total);` | Class bất biến, tự có equals/hashCode/toString | `record OrderDto(UUID id, BigDecimal total)` |
| `public string Name { get; init; }` | Property chỉ gán được lúc khởi tạo | Field `final` + constructor / builder |
| `required string Code` | Bắt buộc gán khi khởi tạo object | Tham số constructor bắt buộc / `@NonNull` |
| `string?` | Có thể null (compiler cảnh báo) | `@Nullable` / `Optional<String>` |
| `x?.Name ?? "N/A"` | Null-conditional + giá trị mặc định | `Optional.ofNullable(x).map(X::getName).orElse("N/A")` |
| `await db.Orders.FirstOrDefaultAsync(o => o.Id == id, ct)` | Truy vấn async, có thể huỷ | `repository.findById(id)` (đồng bộ) / `CompletableFuture` |
| `.Where(...).Select(...).ToListAsync()` | LINQ → được dịch sang SQL | Stream API / Spring Data JPA query |
| `services.AddScoped<IFoo, Foo>()` | Đăng ký DI, sống theo request | `@Service` + `@RequestScope` / bean mặc định singleton |
| `builder.Services.AddApplication()` | Extension method gom đăng ký DI | `@Configuration` class + `@Import` |
| `IOptions<SmtpSettings>` | Cấu hình strongly-typed | `@ConfigurationProperties` |
| `app.MapPost("/orders", async (Cmd c, ISender s) => ...)` | Minimal API: endpoint bằng lambda | `@PostMapping` trong `@RestController` |
| `[ApiController]`, `[HttpGet("{id}")]` | Attribute | Annotation `@RestController`, `@GetMapping` |
| `IRequestHandler<TReq, TRes>` | Handler của MediatR | Không có sẵn — giống `@Service` một method |
| `IPipelineBehavior<,>` | Bọc quanh mọi handler | AOP `@Around` |
| `o switch { ... => ... }` | Switch expression / pattern matching | `switch` expression (Java 17+) |
| `using var x = ...;` | Tự `Dispose` khi ra khỏi scope | try-with-resources |
| `default!` | "Tin tôi, sẽ không null" (chặn cảnh báo) | Không có — thường cho ORM gán sau |

> [!warning] Bẫy khi chuyển từ Java sang .NET
> - Thấy cú pháp lạ, **đừng nghĩ đó là thứ cao siêu** — đa số chỉ là cách viết gọn của thứ bạn đã biết. Tra bảng trên hoặc [[Java-to-DotNet-Mental-Map]] trước.
> - AI hay viết code "đúng mốt" (primary constructor, collection expression `[]`, file-scoped namespace). Hỏi thẳng: *"Viết lại theo cách truyền thống để tôi so sánh."*

---

## 5. Trade-offs & Best Practices

### ✅ Ưu điểm
- Vẫn tận dụng tốc độ của AI mà không tích luỹ code mình không hiểu.
- Học .NET nhanh hơn: mỗi lát AI viết là một bài học có ngữ cảnh thật.
- Bắt được lỗi AI hay mắc trước khi merge.

### ❌ Nhược điểm / Chi phí
- Chậm hơn "để AI làm hết": thêm khoảng 30–50% thời gian cho đọc, chạy, teach-back.
- Cần kỷ luật để không bỏ qua khi đang gấp.

### 🎯 Khi nào dùng — khi nào rút gọn

| Đọc kỹ đầy đủ khi | Rút gọn khi |
| --- | --- |
| Logic nghiệp vụ, bảo mật, dữ liệu, tiền | Boilerplate lặp lại đã hiểu (DTO, mapping, đăng ký DI) |
| Khái niệm/thư viện bạn chưa biết | Script một lần, prototype sẽ bỏ đi |
| Code sẽ chạy production, người khác sẽ bảo trì | Thay đổi bạn đã làm tay nhiều lần |

### 📋 Best practices
- [ ] Kế hoạch + danh sách file trước, code sau.
- [ ] Một lát nhỏ mỗi lần, commit sau mỗi lát đã hiểu.
- [ ] Mở đầu mỗi cuộc trò chuyện bằng khối chỉ dẫn "tôi là ai + khuôn giải thích".
- [ ] Đọc theo thứ tự: diff stat → test → điểm vào → domain → hạ tầng.
- [ ] Hỏi từng file/hàm với input cụ thể, không hỏi "giải thích tất cả".
- [ ] Teach-back trước khi merge.
- [ ] Khái niệm mới → note trong vault.

### 🐞 Lỗi thường gặp

| Lỗi | Hậu quả | Cách sửa |
| --- | --- | --- |
| Một prompt cho cả feature | 600 dòng không đọc nổi | Kế hoạch + từng lát |
| Hỏi "giải thích code này" | Câu trả lời chung chung, cao siêu | Khai báo người nghe + input cụ thể |
| Đọc file theo thứ tự alphabet | Không thấy luồng | Đọc từ test và điểm vào |
| Tin lời giải thích mà không chạy | Hiểu sai, AI có thể giải thích sai | Debug với input thật |
| Để AI viết luôn mô tả PR | Không phát hiện mình chưa hiểu | Tự viết |
| Nhờ AI sửa bug trong code mình không hiểu | Vòng lặp sửa–vỡ–sửa | Hiểu trước (🟡🔴 → 🟢), sửa sau |

---

## 6. Self-check — Câu hỏi tự kiểm tra

> [!question]- Vì sao lời giải thích của AI thường "cao siêu" và cách sửa gốc rễ là gì?
> Vì AI không biết người nghe là ai và thường kể tên khái niệm thay vì đi qua code với dữ liệu cụ thể; thêm vào đó thay đổi quá lớn. Sửa gốc: chia nhỏ thay đổi, khai báo trình độ và khuôn giải thích ngay từ đầu cuộc trò chuyện, và yêu cầu ví dụ với giá trị thật + so sánh với Spring.

> [!question]- Thứ tự đọc một thay đổi AI vừa làm?
> Diff stat (bản đồ file) → test → điểm vào → domain → handler → hạ tầng → migration → DI/cấu hình; sau đó chạy debug với input thật.

> [!question]- 3 mức zoom của một lời giải thích là gì?
> 1 câu (làm gì cho người dùng) → 1 đoạn + sơ đồ (đi qua những file nào) → từng dòng với giá trị thật.

> [!question]- Teach-back là gì và vì sao không nhờ AI viết lại hộ?
> Tự giải thích thay đổi bằng lời của mình rồi nhờ AI chỉ chỗ sai. Nếu AI viết hộ, bạn lại đọc thụ động và không lộ ra lỗ hổng hiểu biết.

> [!question]- (Phỏng vấn) "Bạn dùng AI coding assistant thế nào mà vẫn đảm bảo chất lượng?"
> Đưa requirement rõ (mục tiêu, tiêu chí hoàn thành), yêu cầu kế hoạch trước, làm từng bước nhỏ; review mỗi thay đổi như PR của đồng nghiệp (diff, test, luồng chính, bảo mật, phạm vi), chạy và thử phá để kiểm chứng test; chỉ merge khi tự giải thích được, và tự viết mô tả PR.

---

## 7. Liên kết & Tham khảo
- **Bản đồ:** [[Architecture-Design-MOC]] · [[Home]]
- **Công cụ đi kèm:** [[Effective-Prompting-for-Developers]] · [[AI-Prompt-Library]] · [[ai-change-review-template]] · [[task-brief-template]]
- **Note liên quan:** [[Task-Clarity-and-Next-Steps]] · [[Understanding-an-Unfamiliar-Codebase]] · [[Java-to-DotNet-Mental-Map]] · [[Code-Smells-and-Refactoring]]
- **Nguồn:** Feynman technique · *Programming as Theory Building* (Naur)
