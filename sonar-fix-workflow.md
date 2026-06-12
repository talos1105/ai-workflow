# Sonar Fix Automation Workflow

## Tổng quan

Quy trình tự động hóa fix SonarQube issues với Claude Code + IntelliJ IDEA, có review thủ công trước khi apply.

---

## Input yêu cầu (mỗi session)

| Input | Mô tả |
|-------|-------|
| Report file | xlsx hoặc csv export từ SonarQube server |
| Package path | Đường dẫn package cần fix trong repo |
| History file | Đường dẫn file `.md` lưu log (do bạn cung cấp) |

---

## Các bước thực hiện

### Bước 1 — Đọc hiểu package

- Đọc toàn bộ file trong package được chỉ định
- Hiểu context: patterns, dependencies, naming conventions, interfaces
- Parse report file, lọc ra issues thuộc package này
- Hỏi tôi fix issue nào trước
- tôi quyết định issue
- bạn scan toàn bộ package theo issue tôi yêu cầu 
- bạn list các package vi phạm issue 
- tôi quyết định fix package nào
- bạn thực hiện các step tiếp theo
- Chia Agent ra để cải thiện tốc độ  

### Bước 2 — Impact Assessment (Summary)

Trình bày tổng quan trước khi fix:

```
=== SONAR FIX SESSION — <package> ===
Ngày     : YYYY-MM-DD
Issues   : X tổng | Y file
Rules    : S106 (n), S1192 (n), S2093 (n), ...
Risk     : Low / Medium / High

→ Proceed? (y/n)
```

Bạn quyết định có tiếp tục không.

### Bước 3 — Fix từng issue

Với mỗi issue, viết ngắn gọn theo văn phong tự nhiên (không cần format dạng label `[Rule]/[File]/[Risk]` như báo cáo), kiểu:

> Issue java:S106 ở MyService.java dòng 42 — đang dùng System.out thay vì logger. Risk thấp, chỉ thay mechanical, logger đã inject sẵn nên không ảnh hưởng logic.

Sau đó luôn kèm diff before/after:
```diff
- System.out.println("Processing: " + id);
+ log.info("Processing: {}", id);
```

Chờ quyết định:
- `approve` → apply vào file, ghi history (kèm before/after), chạy issue tiếp theo
- `reject` → ghi "rejected" vào history (vẫn kèm before/after — after để trống hoặc note "không áp dụng"), chạy issue tiếp theo
- Issue phức tạp (business logic, high cognitive complexity) → hỏi bạn trước khi đề xuất fix

> **Auto-apply rule:** Nếu trong session bạn đã approve một cách fix cho rule X (ví dụ `S106`), các issue cùng rule X tiếp theo sẽ được **tự động apply mà không hỏi lại** — chỉ thông báo ngắn:
> ```
> [AUTO] java:S106 — MyOtherService.java:78 → applied (same pattern as approved)
> ```
> Nếu muốn dừng auto-apply cho một rule, nói `stop auto <rule>`.

### Bước 4 — Apply & Continue

- Sau khi approve: chỉnh sửa file trực tiếp, **không commit**
- Thêm command note "Fix SonarQube ticket RM#103570" trên mỗi issue
- Bạn review lại trong IntelliJ IDEA và tự commit khi sẵn sàng
- Chạy tiếp issue tiếp theo trong package

### Bước 5 — Ghi History

Sau mỗi issue (approved hoặc rejected), ghi vào history file:

```markdown
## YYYY-MM-DD

### ✅ APPROVED — java:S106
- **File:** src/.../MyService.java : line 42
- **Rule:** Use a logger instead of System.out.println
- **Impact:** Low — thay thế mechanical, không ảnh hưởng logic
- **Lý do fix:** Logger đã inject sẵn, pattern nhất quán với codebase
- **Before:** `System.out.println("Processing: " + id);`
- **After:** `log.info("Processing: {}", id);`
- **Summary** Summary số lượng đã fix/total

### ❌ REJECTED — java:S1192
- **File:** src/.../Constants.java : line 15
- **Rule:** String literals should not be duplicated
- **Before:** `String name = "default-config";` (xuất hiện nhiều chỗ)
- **After:** _(không apply — reject)_
- **Lý do reject:** Bỏ qua
```

> Lưu ý: issue nào cũng phải có Before/After trong history, kể cả khi reject — After ghi "không apply" để biết đề xuất là gì.

---

## Phân loại issue theo cách xử lý

| Loại | Ví dụ rule | Cách xử lý |
|------|-----------|------------|
| Auto-fixable | S106, S1192, S2093, S1135, unused imports | Đề xuất fix ngay |
| Cần hỏi trước | S3776 (cognitive complexity), business logic | Hỏi bạn trước khi fix |
| Bỏ qua | Issue không rõ context | Ghi "skipped - manual fix needed" |

---

## Commit strategy

- Claude **không commit** sau khi fix
- Bạn review diff trong IntelliJ IDEA
- Bạn tự commit khi đã hài lòng với toàn bộ thay đổi

---

## Cấu trúc History file

```
<path do bạn cung cấp>/sonar-fix-log.md
```

Nội dung phân chia theo ngày, mỗi entry gồm:
- Ngày fix
- Rule + file + line
- Status: ✅ APPROVED / ❌ REJECTED / ⏭ SKIPPED
- Code before/after (snippet)
- Lý do fix / impact assessment tóm tắt
---


## Khởi động một session

Khi muốn bắt đầu fix, cung cấp:

```
1. Đọc lại file fix sonar workflow
2. File report: <đường dẫn xlsx/csv>
3. Package:     <đường dẫn package trong repo, ví dụ: src/main/java/com/example/service>
4. Repo root:   <đường dẫn local repo>
5. History file: <đường dẫn file md để ghi log>
```
