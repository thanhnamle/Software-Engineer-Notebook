---
title: "DSM - Daily Scrum Meetings"
type: work-log
tags: [work, dsm]
updated: 2026-12-23
---

# DSM - Daily Scrum Meetings

## Tháng 12/2026

### Daily 1

#### Thứ 2 · 30/11/2026

- Hoàn thành Calculation Console App (5h)
- Demo Console app (0.5h)
- Cài đặt các phần mềm cần thiết (1h)

#### Thứ 3 · 01/12/2026

- Build thử project Core -> Application -> Infrastructure -> WebAPI (2h)
- Đọc qua Codespace (1h)
- Tách nhánh riêng để thử implement CRUD cho Web API (5h)

### Daily 2

#### Thứ 3 · 01/12/2026

- Đọc qua Codebase PIO (2h)
- Build thành công project Core -> Application -> Infrastructure -> WebAPI (1h)
- Implement new CRUD (Core and Application) to Web API (4h)

#### Thứ 4 · 02/12/2026

- Hoàn thành new CRUD (Infrastructure and WebAPI) (4h)
- Build thử new CRUD (0.5h)
- Review Code (1h)

### Daily 3

#### Thứ 4 · 02/12/2026

- Hỗ trợ check log Voucher Mồ Côi (1h)
- Đã làm xong CRUD cho Core và Application (5h)

#### Thứ 2 · 07/12/2026

- Kết nối thử đến DB và tìm hiểu hệ thống (2h)
- Hoàn thành CRUD cho Infrastructure và WebAPI (5h)

### Daily 4

#### Thứ 2 · 07/12/2026

- Tìm hiểu luồng hệ thống (4h)
- Hoàn thành CRUD mới phần Infrastructure của PIO (3h)
- Trình bày luồng hệ thống PIO (1h)

#### Thứ 3 · 08/12/2026

- Hoàn thành nhánh new CRUD phần WebAPI của PIO (2h)
- Giải thích logic truy xuất dữ Product của Merchant PIO (1h)
- Tìm hiểu tiếp các luồng hệ thống và các cột tương ứng trong DB (4h)

### Daily 5

#### Thứ 3 · 08/12/2026

- Hoàn thành nhánh new CRUD phần WebAPI của PIO (2h)
- Giải thích logic truy xuất dữ Product của Merchant PIO (1h)
- Tìm hiểu tiếp các luồng hệ thống và các cột tương ứng trong DB (4h)

#### Thứ 4 · 09/12/2026

- Migration .NET 8 lên .NET 10 (4h)
- Check logic logging middleware bên EB (2h)
- Kiểm tra lại sau khi migration và enhance logging (2h)

### Daily 6

#### Thứ 4 · 09/12/2026

- Hoàn thành Migration .NET 9 lên .NET 10 (4h)
- Hỗ trợ check log Voucher mồ côi (1h) (Thứ 5 10/12)
- Đọc hiểu logic logging middleware bên EB (2h)

#### Thứ 2 · 14/12/2026

- Tiếp tục đọc hiểu logic logging middleware bên EB (3h)
- Enhance logging PIO sau khi migration xong (4h)
- Tạo nhánh và push migration và enhance logging của PIO (1h)

### Daily 7

#### Thứ 2 · 14/12/2026

- Review và commit local phần migration .NET 10 lên nhánh `chore/tech-upgrade-dotnet-10` (4 repo), tách lưu bộ Unit Tests .NET 10 và checkout nhánh `feature/enhance-logging` từ `origin/develop` (2h)
- Đọc hiểu logic logging middleware và cơ chế masking bên EB (3h)
- Rà soát hiện trạng logging hiện tại của PIO, kiểm chứng các lỗ hổng và lên phương án thiết kế Enhance Logging cho PIO (3h)

#### Thứ 3 · 15/12/2026

- Hoàn thiện implement, kiểm thử và commit/push Enhance Logging cho PIO (API, Gateway, OpenIdDict) (4h)
- Tìm hiểu quy trình giao build (1h)
- Test lại phần migration .NET 10 và push nhánh `chore/tech-upgrade-dotnet-10` (3h)

### Daily 8

#### Thứ 3 · 15/12/2026

**PIO**

- Hoàn thiện implement, kiểm thử và commit/push Enhance Logging cho PIO (API, Gateway, OpenIdDict) (4h)
- Tìm hiểu quy trình giao build (1h)
- Giao build nhánh enhance-logging cho QC (2h)

**Voucher mồ côi**

- Hỗ trợ check log voucher mồ côi (1h)

#### Thứ 4 · 16/12/2026

- Fix bug Gateway từ QC của nhánh enhance-logging (2h)
- Test lại migration .NET 8 lên .NET 10 của PIO (3h)
- Kiểm tra unit test từ .NET 8 lên .NET 10 (2h)

### Daily 9

#### Thứ 4 · 16/12/2026

**PIO**

- Kiểm tra, test E2E và khoanh vùng lỗi gateway.error trên SBB của nhánh `feature/enhance-logging` (2h)
- Rebase nhánh `chore/tech-upgrade-dotnet-10` (4 repo) lên `origin/develop`, rebuild Lib DLL và xử lý tương thích .NET 10 (Swagger 10, OpenIddict 7, EF migration) (4h)
- Đồng bộ và chạy kiểm thử Unit Tests đối chiếu .NET 8 và .NET 10 (2h)

#### Thứ 5 · 17/12/2026

**PIO**

- Hỗ trợ QC kiểm tra log và đối chiếu luồng đơn hàng nhánh `feature/enhance-logging` trên SBB (2h)

#### Thứ 2 · 21/12/2026

**PIO**

- Hoàn thiện migration .NET 8 lên .NET 10 (smoke test 3 host, rà soát script `UpgradeOpenIddictV7.sql` và push nhánh `chore/tech-upgrade-dotnet-10` trên 4 repo) (3h)
- Rà soát lại Unit Tests, các dependency và warning sau khi nâng cấp lên .NET 10 (3h)
- Hỗ trợ QC kiểm tra cơ chế tự xóa file log (Serilog retention) của nhánh `feature/enhance-logging` (1h)
- Đóng gói build (kèm Release Notes) nhánh `chore/tech-upgrade-dotnet-10` cho QC (1h)

### Daily 10

#### Thứ 2 · 21/12/2026

**PIO**

- Hoàn thiện migration .NET 8 lên .NET 10 (smoke test 3 host, rà soát script `UpgradeOpenIddictV7.sql` và push nhánh `chore/tech-upgrade-dotnet-10` trên 4 repo) (3h)
- Rà soát lại Unit Tests, các dependency và warning sau khi nâng cấp lên .NET 10 (3h)
- Hỗ trợ QC kiểm tra cơ chế tự xóa file log (Serilog retention) của nhánh `feature/enhance-logging` (1h)
- Soạn Release Notes cho bản migration .NET 10 (1h)

#### Thứ 3 · 22/12/2026

**PIO**

- Merge `origin/develop` (đã gồm `feature/enhance-logging`) và bộ Unit Tests vào nhánh `chore/tech-upgrade-dotnet-10`, xử lý conflict, cập nhật lại unit test và kiểm tra build/test (3h)
- Rà soát và xử lý các issue/ghi chú từ QC để cải tiến (4h)
- Đóng gói build nhánh `chore/tech-upgrade-dotnet-10` (kèm cập nhật Release Notes) bàn giao cho QC (1h)

### Daily 11

#### Thứ 3 · 22/12/2026

**PIO**

- Merge `origin/develop` (đã gồm `feature/enhance-logging`) và bộ Unit Tests vào nhánh `chore/tech-upgrade-dotnet-10`, xử lý conflict, cập nhật lại unit test và kiểm tra build/test (3h)
- Rà soát và xử lý các issue/ghi chú từ QC để cải tiến (4h)

#### Thứ 4 · 23/12/2026

**PIO**

- Tiếp tục sửa phần còn lại của issue (2h)

**CodeManagement**

- Đọc qua codebase và lên hướng để upgrade lên .net 10 (3h)
- Viết Unit Test cho CodeManagement (2h)

**Waopoint**

- Đọc qua codebase (1h)

Daily 