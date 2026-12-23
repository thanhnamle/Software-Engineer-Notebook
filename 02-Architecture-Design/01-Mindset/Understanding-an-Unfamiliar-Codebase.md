---
title: "Understanding an Unfamiliar Codebase"
aliases: [Đọc hiểu codebase lạ, Codebase Onboarding, Project Map, Hiểu project hoạt động thế nào]
type: howto
status: draft
tags: [mindset, onboarding, code-reading, c4-model, dotnet]
topics: ["Mindset", "Working Method", "Architecture Documentation"]
java_equivalent: "Cùng quy trình; khác chỗ tìm: @SpringBootApplication/application.yml/@RestController/@KafkaListener ↔ Program.cs/appsettings.json/Map*/[ApiController]/IConsumer/BackgroundService"
related: ["[[Task-Clarity-and-Next-Steps]]", "[[project-map-template]]", "[[Clean-Architecture-in-DotNet]]", "[[Code-Smells-and-Refactoring]]", "[[Architecture-Design-MOC]]"]
created: 2026-12-14
updated: 2026-12-14
sources:
  - https://c4model.com
  - "Simon Brown — The C4 model for visualising software architecture"
  - "Adam Tornhill — Your Code as a Crime Scene (hotspot analysis bằng git log)"
  - "Peter Naur — Programming as Theory Building (1985)"
  - "G. K. Chesterton — 'Chesterton's fence' (The Thing, 1929)"
  - https://learn.microsoft.com/ef/core/logging-events-diagnostics/simple-logging
---

# Understanding an Unfamiliar Codebase — Hiểu project đang hoạt động thế nào

> [!summary] TL;DR
> - Mục tiêu **không phải hiểu hết** codebase, mà là **đủ hiểu để thay đổi an toàn** phần mình đang làm + nắm toàn cảnh ở mức "hệ thống gồm những khối nào".
> - Đi **từ ngoài vào trong**: README/config → chạy được local → tìm **điểm vào** → **debug một request từ đầu đến cuối** → dữ liệu → test → lịch sử git.
> - Kết quả được ghi lại thành **Project Map** ([[project-map-template]]) với sơ đồ **C4 Context + Container** — bản đồ sống, cập nhật mỗi lần khám phá thêm.
> - Đừng sửa thứ mình chưa hiểu vì sao nó tồn tại (**Chesterton's fence**) — tra `git blame` trước.

---

## 1. Problem — Vấn đề cần giải quyết

### 1.1 Bối cảnh

Bạn vào dự án mới (hoặc mở lại POC sau 2 tháng). 40 project trong solution, 2.000 file. Đọc từ `A` tới `Z` thì sau 3 ngày vẫn chưa sửa được dòng nào, và quên hết những gì đã đọc.

### 1.2 Pain points

| Triệu chứng | Nguyên nhân gốc |
| --- | --- |
| Đọc code từ trên xuống, càng đọc càng rối | Không có câu hỏi định hướng → không biết cái gì quan trọng |
| Sửa 1 chỗ, vỡ chỗ khác không ngờ tới | Không biết luồng dữ liệu và ai phụ thuộc vào ai |
| F12 trong IDE không nhảy tới chỗ chạy thật | DI, MediatR, middleware, reflection che luồng gọi |
| Không chạy được app local | Bỏ qua bước setup, thiếu secret/DB/queue |
| "Code này vô lý" → xoá → production lỗi | Không biết lý do lịch sử của code |
| Hiểu rồi lại quên | Không ghi lại bản đồ |

### 1.3 Ý tưởng cốt lõi

> [!important] Chương trình là một "lý thuyết" trong đầu người viết (Peter Naur, 1985)
> Code chỉ là cái bóng của lý thuyết đó. Việc của bạn là **tái dựng lý thuyết**: hệ thống làm gì cho ai, dữ liệu chảy thế nào, vì sao được thiết kế như vậy. Cách nhanh nhất là **đặt câu hỏi cụ thể → quan sát hệ thống chạy thật → ghi lại thành bản đồ**.

Ba câu hỏi phải trả lời được:
1. **Hệ thống làm gì, cho ai, nói chuyện với ai?** (Context)
2. **Một request/message đi qua những đâu, dữ liệu nằm ở đâu?** (Flow & Data)
3. **Muốn sửa X thì vào đâu, sửa xong kiểm tra bằng gì?** (Change map)

---

## 2. Mental Model & Diagram

### 2.1 Zoom theo tầng — mô hình C4

```mermaid
flowchart TB
    L1["🌍 Level 1 — System Context<br/>Hệ thống + người dùng + hệ thống bên ngoài"]
    L2["📦 Level 2 — Container<br/>Các khối chạy độc lập: API, worker, DB, queue, SPA"]
    L3["🧩 Level 3 — Component<br/>Bên trong 1 container: module, layer, handler chính"]
    L4["📄 Level 4 — Code<br/>Class, method — chỉ khi thật cần"]
    L1 -->|"zoom in"| L2 -->|"zoom in"| L3 -->|"zoom in"| L4

    classDef must fill:#bbf7d0,stroke:#15803d,color:#111
    classDef opt fill:#e5e7eb,stroke:#4b5563,color:#111
    class L1,L2 must
    class L3,L4 opt
```

Màu xanh = **luôn vẽ** cho mọi project. Level 3 chỉ vẽ cho phần bạn đang làm. Level 4 thì IDE đã cho bạn rồi.

### 2.2 Quy trình "từ ngoài vào trong"

```mermaid
flowchart LR
    G["0 · Đặt câu hỏi<br/>từ task cụ thể"] --> R["1 · Trinh sát 30'<br/>README, config, CI"]
    R --> RUN["2 · Chạy được local"]
    RUN --> E["3 · Tìm điểm vào"]
    E --> T["4 · Debug 1 request<br/>từ đầu tới cuối"]
    T --> D["5 · Dữ liệu<br/>DB, migration"]
    D --> TS["6 · Đọc test"]
    TS --> H["7 · Lịch sử git<br/>blame, PR, ADR"]
    H --> MAP["8 · Vẽ C4 +<br/>ghi Project Map"]
    MAP --> CH["9 · Một thay đổi nhỏ<br/>an toàn đầu tiên"]
```

> [!info] Analogy — Đến thành phố lạ
> Bạn không đọc danh bạ từng con phố. Bạn xem bản đồ tổng (Context), tìm ga tàu và trục đường chính (điểm vào, luồng chính), đi thử một tuyến (trace request), rồi mới tìm hiểu khu mình sống (component mình sửa).

---

## 3. Implementation — Từng bước

### 3.0 Đọc có mục đích

Luôn bắt đầu bằng một câu hỏi gắn với task: *"Khi khách áp coupon, tổng tiền được tính ở đâu và lưu vào bảng nào?"*. Câu hỏi quyết định đọc gì, **bỏ qua** gì.

### 3.1 Trinh sát 30 phút — đọc những file "kể chuyện"

| File / thư mục | Cho biết gì |
| --- | --- |
| `README.md`, `docs/`, `docs/adr/` | Mục đích, cách chạy, quyết định kiến trúc đã ghi |
| `*.sln` / `*.slnx`, `Directory.Build.props`, `Directory.Packages.props` | Các project, target framework, package dùng chung |
| `src/*/Program.cs` | Composition root: middleware, DI, endpoint được ráp thế nào |
| `appsettings.json`, `appsettings.Development.json`, `Properties/launchSettings.json` | Connection string, URL, feature flag, profile chạy |
| `docker-compose.yml`, `Dockerfile` | Phụ thuộc hạ tầng: SQL Server, Redis, RabbitMQ… |
| `Jenkinsfile`, `.github/workflows/`, `azure-pipelines.yml` | Build, test, deploy thế nào; môi trường nào |
| `**/Migrations/` | Lịch sử schema DB |
| `tests/` | Hành vi được mong đợi |

Lệnh nhanh:

```bash
dotnet sln list                                   # các project trong solution
git log --oneline -20                             # gần đây team làm gì
git shortlog -sn --no-merges | head               # ai viết nhiều nhất → hỏi ai
```

**Hotspot** — file thay đổi nhiều nhất trong 12 tháng (theo Adam Tornhill): đây thường là trái tim nghiệp vụ *và* nơi nhiều bug nhất.

```bash
git log --since="12 months ago" --format=format: --name-only | grep -v '^$' | sort | uniq -c | sort -rn | head -20
```

### 3.2 Chạy được ở máy mình — trước khi sửa bất cứ thứ gì

- [ ] `docker compose up -d` các phụ thuộc
- [ ] `dotnet build` xanh, `dotnet test` xanh (nếu đỏ sẵn → ghi lại, đó không phải lỗi của bạn)
- [ ] App lên, mở OpenAPI/Scalar, gọi thử 1 endpoint
- [ ] Ghi mọi bước "vấp" vào mục **Chạy local** của Project Map — người sau (và chính bạn 3 tháng sau) sẽ cảm ơn

Bật quan sát để thấy hệ thống "nói":

```json
// appsettings.Development.json — thấy SQL thật EF Core sinh ra
{
  "Logging": {
    "LogLevel": {
      "Default": "Information",
      "Microsoft.EntityFrameworkCore.Database.Command": "Information"
    }
  }
}
```

### 3.3 Tìm điểm vào — "thế giới gọi vào app ở đâu?"

Một backend .NET thường có các loại điểm vào sau:

| Loại điểm vào | Dấu hiệu nhận biết |
| --- | --- |
| HTTP Controller | `[ApiController]`, `[HttpGet]`, `[HttpPost]`… |
| Minimal API | `app.MapGet(...)`, `app.MapPost(...)`, `MapGroup(...)` |
| Background job | `: BackgroundService`, `IHostedService`, Hangfire `RecurringJob.AddOrUpdate` |
| Message consumer | `IConsumer<T>` (MassTransit), `INotificationHandler<T>` |
| gRPC | `app.MapGrpcService<T>()` |
| Use case (MediatR) | `IRequestHandler<TRequest, TResponse>` |
| Middleware tự viết | `app.Use...` trong `Program.cs` |

Tìm nhanh bằng `rg` (ripgrep) hoặc Find in Files của IDE:

```bash
rg -n "\[ApiController\]|\[Http(Get|Post|Put|Delete|Patch)"      # controller
rg -n "\.Map(Get|Post|Put|Delete|Patch|Group)\("                  # minimal API
rg -n ": BackgroundService|IHostedService|RecurringJob\.AddOrUpdate"  # background job
rg -n "IConsumer<|INotificationHandler<|MapGrpcService<"          # consumer, gRPC
rg -n "IRequestHandler<"                                          # use case MediatR
```

Ghi kết quả vào bảng **Điểm vào** của Project Map.

### 3.4 Debug một request từ đầu tới cuối — bước quan trọng nhất

Chọn **một luồng nghiệp vụ chính** (ví dụ `POST /api/orders`), đặt breakpoint ở điểm vào, rồi **Step Into** từng lớp.

> [!tip] Khi F12 không nhảy tới code chạy thật
> - `sender.Send(command)` → tìm handler bằng `rg "IRequestHandler<CreateOrderCommand"`.
> - Interface có nhiều implementation → xem đăng ký DI: `rg "AddScoped<IPaymentGateway"`.
> - Middleware/filter/behavior chạy "vô hình" → đọc thứ tự trong `Program.cs` và `AddMediatR(cfg => ...)`.
> - Đặt breakpoint ở **cả** controller và handler, chạy, xem **Call Stack** — nó cho thấy đường đi thật.

Kết quả nên vẽ thành sequence diagram (copy vào Project Map):

```mermaid
sequenceDiagram
    autonumber
    actor C as Client
    participant MW as Middleware<br/>(auth, exception)
    participant API as OrdersController
    participant BH as MediatR behaviors<br/>(log, validate, UoW)
    participant H as CreateOrderHandler
    participant DB as SQL Server
    participant Q as Outbox / Queue

    C->>MW: POST /api/orders
    MW->>API: đã xác thực
    API->>BH: Send(CreateOrderCommand)
    BH->>H: request hợp lệ
    H->>H: Order.Create, AddItem (Domain rules)
    BH->>DB: SaveChanges (INSERT Orders, OrderItems, OutboxMessages)
    DB-->>BH: OK
    Q-->>Q: worker đọc Outbox, publish OrderCreated
    API-->>C: 201 Created
```

### 3.5 Dữ liệu — trạng thái nằm ở đâu

- **Bảng chính & quan hệ:** đọc `DbContext` + `IEntityTypeConfiguration<>`, hoặc xem DB trực tiếp (SSMS / Azure Data Studio / DBeaver). Extension *EF Core Power Tools* (Visual Studio) có thể vẽ sơ đồ model từ `DbContext`.
- **Ai ghi bảng nào?** Với mỗi bảng chính, tìm nơi `Add`/`Update`/`ExecuteUpdate` — ghi vào Project Map.
- **Trạng thái ngoài DB:** cache (Redis), file (blob), queue, session — rất hay bị quên.
- `dotnet ef migrations list --project <Infrastructure> --startup-project <Api>` cho biết lịch sử schema.

### 3.6 Đọc test như tài liệu

- Tên test thường là **đặc tả nghiệp vụ** sống: `Submit_empty_order_throws`.
- Integration test (`WebApplicationFactory`) cho thấy cách app được cấu hình để chạy.
- Không có test cho phần bạn sắp sửa → viết **characterization test** (ghi lại hành vi hiện tại) trước khi sửa — xem [[Code-Smells-and-Refactoring]].

### 3.7 Lịch sử — "vì sao code lại thế này?"

```bash
git log --follow -p -- src/Ordering.Domain/Orders/Order.cs   # lịch sử 1 file, có diff
git blame -w -C src/Ordering.Domain/Orders/Order.cs           # ai sửa dòng nào, bỏ qua whitespace và code di chuyển
git log -S "ValueGeneratedNever" --oneline                    # commit nào thêm/xoá đoạn này
```

Từ commit → tìm **PR / ticket** tương ứng → thường có lý do đầy đủ. Đọc `docs/adr/` nếu team có ghi ADR.

> [!warning] Chesterton's fence
> Thấy một hàng rào giữa đường mà không biết để làm gì → **đừng dỡ** cho tới khi biết vì sao nó được dựng. Đoạn code "vô lý" thường đang chặn một bug production cũ.

### 3.8 Vẽ C4 Context + Container

Ví dụ cho POC Ordering (dùng `flowchart` vì cú pháp `C4Context` của Mermaid vẫn đang thử nghiệm và có thể không hiển thị trong Obsidian):

```mermaid
flowchart TB
    subgraph CTX["Level 1 — System Context"]
        direction LR
        U(["👤 Khách hàng"]) -->|"đặt hàng qua web"| SYS["🛒 Ordering System"]
        ADM(["👤 Nhân viên CSKH"]) -->|"xem và huỷ đơn"| SYS
        SYS -->|"thu tiền"| PAY["💳 Payment Gateway<br/>(bên ngoài)"]
        SYS -->|"gửi email"| MAIL["📧 SMTP / SendGrid<br/>(bên ngoài)"]
    end
```

```mermaid
flowchart LR
    subgraph SYS2["Level 2 — Containers của Ordering System"]
        direction LR
        SPA["🖥️ Web SPA<br/>(React)"] -->|"HTTPS JSON"| API["⚙️ Ordering.Api<br/>(ASP.NET Core)"]
        API -->|"EF Core"| DB[("🗄️ SQL Server")]
        API -->|"ghi Outbox"| DB
        W["🔁 Outbox Worker<br/>(BackgroundService)"] -->|"đọc Outbox"| DB
        W -->|"publish"| MQ[["📨 RabbitMQ"]]
        API -->|"cache"| R[("⚡ Redis")]
    end
    API -->|"REST"| PAY2["💳 Payment Gateway"]
```

Chỉ cần 2 sơ đồ này + 1 sequence diagram của luồng chính là bạn đã hiểu hệ thống tốt hơn phần lớn người mới.

### 3.9 Thay đổi nhỏ an toàn đầu tiên

Học nhanh nhất là **thay đổi một thứ nhỏ và nhìn kết quả**:
- Thêm một dòng log có ý nghĩa ở luồng vừa trace.
- Viết một characterization test cho hàm bạn sắp sửa.
- Sửa một warning, một chỗ đặt tên sai.
- Cập nhật README phần "Chạy local" với những gì bạn vừa vấp.

Thay đổi đầu tiên đi qua build → test → review → deploy cũng dạy bạn **quy trình** của team.

### 3.10 Dùng AI assistant (Claude Code) để tăng tốc — có kiểm chứng

Mở project trong Claude Code và hỏi theo đúng các bước ở trên:

```text
- "Liệt kê các điểm vào của app (controller, minimal API, background job, consumer) kèm file:dòng."
- "Trace luồng POST /api/orders từ controller tới DB, vẽ sequence diagram Mermaid."
- "Vẽ sơ đồ C4 Context và Container dạng Mermaid flowchart cho repo này."
- "Bảng nào được ghi bởi handler nào? Cache Redis dùng ở đâu?"
- "Muốn thêm trường DiscountAmount vào Order thì phải sửa những file nào?"
- "Điền project-map-template cho repo này."
```

> [!warning] Luôn kiểm chứng
> Coi câu trả lời là **giả thuyết**: mở đúng file:dòng được chỉ ra, hoặc đặt breakpoint xác nhận. Bản đồ sai còn tệ hơn không có bản đồ.

### 3.11 Ghi lại — Project Map sống

Tạo **một Project Map cho mỗi project** bằng [[project-map-template]], đặt trong thư mục project (ví dụ `05-Projects-POCs/`). Mỗi lần khám phá thêm (tìm ra một luồng, một bẫy, một quy ước) → thêm 1–2 dòng. Sau vài tuần, đây là tài liệu onboarding tốt nhất của dự án.

---

## 4. Comparison — Đối chiếu Java / Spring Boot: "tìm ở đâu?"

| Cần tìm | ☕ Spring Boot | 🟣 ASP.NET Core |
| --- | --- | --- |
| Điểm khởi động | class có `@SpringBootApplication` + `main` | `Program.cs` (top-level statements) |
| Cấu hình | `application.yml` + `application-{profile}.yml` | `appsettings.json` + `appsettings.{Environment}.json` |
| Profile / môi trường | `spring.profiles.active` | `ASPNETCORE_ENVIRONMENT`, `launchSettings.json` |
| Wiring DI | Component scan + `@Configuration`/`@Bean` (phân tán) | `builder.Services.AddXxx()` trong `Program.cs` và các `DependencyInjection.cs` (tập trung) |
| HTTP endpoints | `@RestController`, `@GetMapping` | `[ApiController]`, `[HttpGet]`, `app.MapGet` |
| Filter / interceptor | `Filter`, `HandlerInterceptor`, `@ControllerAdvice` | Middleware (`app.Use…`), MVC filters, `IExceptionHandler` |
| Cross-cutting ngầm | AOP: `@Transactional`, `@Cacheable`, `@Async` | MediatR behaviors, decorators (Scrutor), endpoint filters |
| Background job | `@Scheduled`, Quartz | `BackgroundService`, Hangfire, Quartz.NET |
| Message consumer | `@KafkaListener`, `@RabbitListener` | `IConsumer<T>` (MassTransit), handler của Wolverine |
| Schema DB | Flyway/Liquibase `db/migration` | `Migrations/` của EF Core |
| Build | `pom.xml` / `build.gradle` | `.csproj`, `Directory.Build.props` |
| Health/metrics | Actuator `/actuator/health` | `MapHealthChecks("/health")`, OpenTelemetry |

> [!warning] Bẫy khi chuyển từ Java sang .NET
> - **Đừng tìm component scan.** Nếu một service "tự nhiên có mặt", nó được đăng ký ở đâu đó trong `AddXxx()` — tìm theo tên interface.
> - **Không có AOP ngầm theo annotation.** Hành vi cross-cutting nằm ở middleware, behavior hoặc decorator — xem thứ tự đăng ký trong `Program.cs`.
> - **Một repo .NET thường có nhiều `.csproj`** — `Program.cs` có thể nằm ở nhiều project (API, Worker). Mỗi `Program.cs` là một container riêng trong C4.

---

## 5. Trade-offs & Best Practices

### ✅ Ưu điểm
- Vào việc nhanh hơn: thay đổi đầu tiên sau 1–2 ngày thay vì 1–2 tuần.
- Ít gây lỗi do hiểu sai luồng.
- Project Map trở thành tài liệu chung cho cả team.

### ❌ Nhược điểm / Chi phí
- Tốn 2–4 giờ ban đầu cho trinh sát + chạy local + trace.
- Bản đồ cũ đi nếu không cập nhật → ghi ngày `updated` và sửa dần.

### 🎯 Khi nào dùng — khi nào KHÔNG dùng

| Dùng đầy đủ khi | Rút gọn khi |
| --- | --- |
| Vào dự án mới, nhận module lạ | Sửa nhỏ trong phần đã quen |
| Quay lại project sau thời gian dài | Repo rất nhỏ (1 project, vài file) |
| Chuẩn bị refactor lớn | Bug đã có stack trace chỉ rõ chỗ lỗi |

### 📋 Best practices
- [ ] Đọc với một câu hỏi cụ thể, không đọc tràn lan.
- [ ] Chạy được local trước khi sửa.
- [ ] Trace ít nhất 1 luồng chính bằng debugger.
- [ ] Vẽ C4 Context + Container, lưu trong Project Map.
- [ ] `git blame` trước khi xoá code "vô lý".
- [ ] Ghi mọi chỗ vấp vào Project Map / README.
- [ ] Kiểm chứng mọi câu trả lời của AI bằng code hoặc debugger.

### 🐞 Lỗi thường gặp

| Lỗi | Hậu quả | Cách sửa |
| --- | --- | --- |
| Đọc từng file từ trên xuống | Quá tải, không nhớ gì | Đọc theo câu hỏi, theo luồng |
| Bỏ qua chạy local | Không kiểm chứng được giả thuyết | Bước 2 là bắt buộc |
| Tin tài liệu cũ hoàn toàn | Hiểu sai hệ thống hiện tại | Đối chiếu với code và debugger |
| Refactor ngay khi chưa hiểu | Vỡ hành vi mà không biết | Characterization test + Chesterton's fence |
| Hiểu xong không ghi lại | Lần sau mất thời gian lại từ đầu | Project Map |
| Chỉ đọc code, không hỏi người | Mất nhiều ngày cho câu hỏi 5 phút | `git shortlog` tìm người biết, hỏi kèm giả thuyết |

---

## 6. Self-check — Câu hỏi tự kiểm tra

> [!question]- Ba câu hỏi cần trả lời được khi hiểu một codebase?
> (1) Hệ thống làm gì, cho ai, nói chuyện với hệ thống nào (Context). (2) Một request đi qua đâu, dữ liệu nằm ở đâu (Flow & Data). (3) Muốn sửa X thì vào đâu và kiểm tra bằng gì (Change map).

> [!question]- Vì sao "debug một request từ đầu tới cuối" hiệu quả hơn đọc code tĩnh trong .NET?
> Vì DI, middleware, MediatR behaviors và decorator làm luồng gọi thật bị ẩn khỏi điều hướng tĩnh (F12). Debugger + Call Stack cho thấy đường đi thật, kể cả phần chạy "vô hình".

> [!question]- C4 gồm mấy mức, mức nào nên luôn vẽ?
> 4 mức: Context, Container, Component, Code. Luôn vẽ Context và Container; Component chỉ cho phần đang làm; Code thì IDE đã có.

> [!question]- Hotspot analysis là gì và vì sao hữu ích?
> Đếm số lần mỗi file thay đổi trong git (thường kết hợp với độ phức tạp). File thay đổi nhiều thường là lõi nghiệp vụ và nơi tập trung bug — nên ưu tiên hiểu trước.

> [!question]- (Phỏng vấn) "Tuần đầu ở dự án mới bạn làm gì?"
> Chạy được hệ thống local; đọc README/config/CI; tìm điểm vào; trace 1–2 luồng chính bằng debugger; vẽ sơ đồ Context/Container; đọc test và lịch sử của phần sẽ làm; hỏi người nắm rõ kèm giả thuyết của mình; làm một thay đổi nhỏ đi hết quy trình build–review–deploy; ghi lại tất cả thành tài liệu onboarding.

---

## 7. Liên kết & Tham khảo
- **Bản đồ:** [[Architecture-Design-MOC]] · [[Home]]
- **Template:** [[project-map-template]] · [[task-brief-template]] · [[ai-change-review-template]]
- **Khi dùng AI:** [[Understanding-AI-Generated-Code]] · [[AI-Prompt-Library]]
- **Note liên quan:** [[Task-Clarity-and-Next-Steps]] · [[Clean-Architecture-in-DotNet]] · [[Code-Smells-and-Refactoring]] · [[Java-to-DotNet-Mental-Map]]
- **Nguồn:** c4model.com (Simon Brown) · *Your Code as a Crime Scene* (Adam Tornhill) · *Programming as Theory Building* (Peter Naur, 1985) · EF Core docs — Simple Logging
