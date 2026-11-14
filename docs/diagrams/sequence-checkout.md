# Sơ đồ tuần tự: Đặt và thanh toán đơn hàng (Task 2.2)

| | |
|---|---|
| **Use-case** | UC-06 Đặt đơn hàng, UC-07 Thanh toán Ví/Thẻ mô phỏng (xem [`use-case-checkout.md`](../requirements/use-case-checkout.md)) |
| **Nguồn PlantUML** | [`sequence-checkout.puml`](./sequence-checkout.puml) |
| **Bản kết xuất** | [`sequence-checkout.svg`](./sequence-checkout.svg) |
| **Yêu cầu liên quan** | FR-12, FR-13, FR-15 đến FR-23; NFR-02, NFR-03, NFR-05, NFR-15 |

Tài liệu này giải thích sơ đồ `sequence-checkout`: ai tham gia, thứ tự các thông điệp, các nhánh rẽ và mã nguồn tương ứng. Số bước `#n` là số `autonumber` hiển thị trên sơ đồ SVG.

![Sơ đồ tuần tự Đặt và thanh toán đơn hàng](./sequence-checkout.svg)

## 1. Các lifeline

| Lifeline | Vai trò | Mã nguồn |
|---|---|---|
| **Customer** | Người đặt hàng trên web | (người dùng) |
| **Next.js UI** | Giao diện, sinh khóa idempotency, gọi API | `apps/web/src/lib/checkout-flow.ts`, `apps/web/src/lib/api/client.ts` |
| **NestJS API** | Xác thực, kiểm tra dữ liệu, tính giá, nghiệp vụ đơn và thanh toán | `apps/api/src/orders/`, `apps/api/src/payments/`, `apps/api/src/inventory/` |
| **PostgreSQL** | Lưu đơn, thanh toán, tồn kho | `apps/api/prisma/schema.prisma` |
| **Payment Service** | `MockPaymentService`, thành phần mô phỏng nằm trong NestJS, không phải cổng thanh toán bên ngoài | `apps/api/src/payments/mock-payment.service.ts` |

## 2. Tóm tắt luồng

**Giai đoạn 1: tạo đơn** (`POST /api/orders`): xác thực JWT, kiểm tra dữ liệu, kiểm tra khóa idempotency, trong một transaction tính lại giá ở server, kiểm tra nguyên liệu khả dụng (chưa giữ kho) rồi tạo đơn `PENDING`.

**Giai đoạn 2: thanh toán** (`POST /api/payments`) gồm ba pha để không giữ khóa cơ sở dữ liệu trong lúc gọi dịch vụ thanh toán:

| Pha | Việc làm | Transaction |
|---|---|---|
| A. Giành quyền thanh toán | Khóa dòng đơn bằng `SELECT ... FOR UPDATE`, kiểm tra quyền sở hữu và trạng thái, tạo `Payment = PROCESSING`, commit | Transaction 1 |
| B. Gọi dịch vụ thanh toán | `MockPaymentService.charge()`; lỗi hoặc không phản hồi được coi là thất bại | Ngoài transaction |
| C. Chốt kết quả | Khóa lại đơn; nếu thành công thì kiểm tra tồn kho lần 2 và giữ chỗ nguyên liệu; ghi `Payment` và `Order`, commit | Transaction 2 |

## 3. Chi tiết từng bước

### 3.1. Giai đoạn 1: tạo đơn (UC-06)

| Bước | Thông điệp | Mô tả |
|---|---|---|
| #1 | Customer → UI | Chọn `WALLET` hoặc `CARD`, bấm "Đặt đơn & Thanh toán" |
| #2 | UI → UI | Khóa nút (chống double-click), sinh `orderIdempotencyKey` (UUIDv4) |
| #3 | UI → API | `POST /api/orders` kèm `Authorization: Bearer <JWT>`, `Idempotency-Key`, body `{ items: [{ productId, size, quantity, toppingIds, note }] }` |
| #4 | API → API | `JwtAuthGuard` kiểm tra JWT; `ValidationPipe` kiểm tra `CreateOrderDto` |
| #5, #6 | API → UI → Customer | **Nhánh JWT sai hoặc hết hạn:** `401`; UI xóa phiên, giữ giỏ hàng, chuyển tới `/login` |
| #7, #8 | API ⇄ DB | Tìm đơn theo `(userId, creationKey)` |
| #9 | API → UI | **Trùng khóa, cùng nội dung:** `201` trả lại đơn `PENDING` đã tạo trước đó |
| #10, #11 | API → UI → Customer | **Trùng khóa, khác nội dung:** `409 ORDER_IDEMPOTENCY_KEY_REUSED`, UI báo xung đột |
| #12 | API → DB | `BEGIN TRANSACTION` (RepeatableRead, có thử lại) |
| #13, #14 | API ⇄ DB | Đọc `Product`, `Topping`, `ProductRecipe`, `Ingredient` |
| #15 | API → API | `PricingService.calculate()`: bỏ qua giá do client gửi, tự tính `unitPrice`, `subtotal`, `total` |
| #16 | API → API | `InventoryService.assertAvailable()`: kiểm tra nguyên liệu khả dụng lần 1, **chưa giữ kho** |
| #17 đến #19 | API → DB, UI, Customer | **Nhánh món ngừng bán hoặc thiếu nguyên liệu:** `ROLLBACK`; `409 INSUFFICIENT_INGREDIENTS` (hoặc `404` khi món không còn bán); UI giữ nguyên giỏ |
| #20, #21 | API ⇄ DB | Tạo `Order = PENDING` và `OrderItem` (kèm snapshot) |
| #22 | API → DB | `COMMIT TRANSACTION` |
| #23 | API → UI | `201 Created { id, code, status: "PENDING", total }` |

### 3.2. Giai đoạn 2: thanh toán (UC-07)

| Bước | Thông điệp | Mô tả |
|---|---|---|
| #24 | UI → UI | Sinh `paymentIdempotencyKey` (UUIDv4); lưu khóa và nội dung request vào `sessionStorage` để thử lại an toàn |
| #25 | UI → API | `POST /api/payments` kèm JWT, `Idempotency-Key`, body `{ orderId, method: "WALLET" \| "CARD", mockResult }` |
| #26, #27 | API ⇄ DB | Tìm `Payment` theo `idempotencyKey` |
| #28, #29 | API → UI → Customer | **Gửi lại cùng yêu cầu:** trả lại kết quả đã ghi nhận (`201` hoặc `402`) kèm header `Idempotent-Replayed: true`; không trừ tiền hay kho lần nữa |
| #30, #31 | API → UI → Customer | **Dùng lại khóa cho nội dung khác:** `409 IDEMPOTENCY_KEY_REUSED` |
| #32 | API → DB | **Pha A:** `BEGIN TRANSACTION` (claim) |
| #33, #34 | API ⇄ DB | `SELECT id FROM "Order" WHERE id = :orderId FOR UPDATE` (`lockOrder`) |
| #35 | API → API | Kiểm tra `order.userId == userId` và trạng thái `PENDING` hoặc `PAYMENT_FAILED` |
| #36 đến #38 | API → DB, UI, Customer | **Nhánh đơn đã có `Payment = PROCESSING`:** `ROLLBACK`; `409 PAYMENT_IN_PROGRESS`; UI báo thử lại sau |
| #39, #40 | API ⇄ DB | Tạo `Payment` với `status = PROCESSING`, `amount = order.total` |
| #41 | API → DB | `COMMIT TRANSACTION` (kết thúc Pha A) |
| #42 | API → Payment Service | **Pha B:** `charge({ amount, method, mockResult })` |
| #43 | Payment Service → API | Dịch vụ phản hồi: `ChargeResult { success, providerRef \| failureReason }` |
| #44, #45 | Payment Service → API, API | **Dịch vụ lỗi hoặc không phản hồi:** coi là `success = false`, `failureReason = "Cổng thanh toán không phản hồi"`; vì là mô phỏng nên không có tiền thật cần hoàn |
| #46 | API → DB | **Pha C:** `BEGIN TRANSACTION` (finalize) |
| #47 | API → DB | Khóa lại dòng đơn bằng `FOR UPDATE` |
| #48 | API → DB | **Nhánh thanh toán thành công:** `InventoryService.hold(orderId)`: kiểm tra tồn kho lần 2, dùng khóa lạc quan theo `version` |
| #49 | DB → API | Tạo `InventoryReservation = HELD` và `InventoryMovement = HOLD` |
| #50, #51 | API → DB | `Payment = SUCCESS` (kèm `providerRef`), `Order = PAID` |
| #52 | API → DB | `COMMIT TRANSACTION` |
| #53 | API → UI | `201 Created { payment: SUCCESS, order: PAID }` |
| #54, #55 | UI, Customer | Xóa giỏ hàng, dọn session checkout, hiển thị màn hình xác nhận (#id, `PAID`, tổng tiền) |
| #56 đến #60 | API → DB, UI, Customer | **Nhánh hết nguyên liệu lúc thanh toán** (đặt đồng thời vượt tồn): `Payment = FAILED` (`INSUFFICIENT_INGREDIENTS`), `Order = PAYMENT_FAILED`, `COMMIT`; `402 PAYMENT_FAILED`; UI báo không đủ nguyên liệu |
| #61 đến #65 | API → DB, UI, Customer | **Nhánh thanh toán thất bại** (`mockResult = FAILED` hoặc dịch vụ lỗi): `Payment = FAILED`, `Order = PAYMENT_FAILED`, `COMMIT`; `402 PAYMENT_FAILED`; UI hiện nút "Thử lại thanh toán" |

## 4. Hợp đồng API thể hiện trên sơ đồ

| API | Yêu cầu | Phản hồi thành công |
|---|---|---|
| `POST /api/orders` | Header `Authorization` (JWT), `Idempotency-Key`; body `{ items[] }` | `201 { id, code, status: "PENDING", total }` |
| `POST /api/payments` | Header `Authorization`, `Idempotency-Key`; body `{ orderId, method, mockResult? }` | `201 { payment: SUCCESS, order: PAID }` |

### Mã lỗi xuất hiện trên sơ đồ

| HTTP | Mã | Bước | Ý nghĩa |
|---|---|---|---|
| 401 | `UNAUTHORIZED` | #5 | JWT thiếu, sai hoặc hết hạn |
| 409 | `ORDER_IDEMPOTENCY_KEY_REUSED` | #10 | Dùng lại khóa tạo đơn cho nội dung khác |
| 409 (hoặc 404) | `INSUFFICIENT_INGREDIENTS` | #18 | Thiếu nguyên liệu khi tạo đơn (404 khi món không còn bán) |
| 409 | `IDEMPOTENCY_KEY_REUSED` | #30 | Dùng lại khóa thanh toán cho nội dung khác |
| 409 | `PAYMENT_IN_PROGRESS` | #37 | Đơn đang có giao dịch `PROCESSING` |
| 402 | `PAYMENT_FAILED` | #59, #64 | Thanh toán thất bại (kể cả thiếu nguyên liệu lúc thanh toán, lỗi dịch vụ mô phỏng) |

Hai điểm cần phân biệt: thiếu nguyên liệu khi **tạo đơn** trả `409`, còn khi **thanh toán** trả `402 PAYMENT_FAILED` (với `failureReason = INSUFFICIENT_INGREDIENTS`), vì lúc đó đã có giao dịch được ghi nhận.

Về `Idempotency-Key`: client Next.js luôn sinh UUIDv4. Phía backend chỉ kiểm tra độ dài; tạo đơn cho phép bỏ header (khi đó không có bảo vệ chống trùng), còn thanh toán bắt buộc có khóa (header hoặc body), nếu thiếu trả `400 IDEMPOTENCY_KEY_REQUIRED`. `mockResult` chỉ nhận `SUCCESS` hoặc `FAILED` và chỉ hợp lệ khi chế độ mô phỏng được bật; ở môi trường production, `WALLET`/`CARD` chỉ hoạt động khi `PAYMENT_MOCK_ENABLED=true`.

## 5. Đối chiếu yêu cầu Task 2.2 của đề bài

| Yêu cầu của đề | Bằng chứng |
|---|---|
| Lifeline Customer → Next.js UI → NestJS API → Database → Payment Service | Đủ 5 lifeline (mục 1) |
| Request/response và thứ tự gọi API | #3, #23 (đơn); #25, #53 (thanh toán) |
| Kiểm tra JWT và validate dữ liệu | #4; nhánh 401 ở #5, #6 |
| Transaction khi tạo đơn | #12 đến #22, có `ROLLBACK` ở #17 |
| Transaction khi cập nhật tồn kho | Giữ chỗ nguyên liệu ở #46 đến #52 (`hold` ở #48, #49) |
| Nhánh `alt` thanh toán thành công/thất bại | Thành công #48 đến #55; thiếu nguyên liệu #56 đến #60; thất bại #61 đến #65 |
| Idempotency khi client gửi lại | Tạo đơn #7 đến #11; thanh toán #26 đến #31; đơn đang xử lý #36 đến #38 |
| Thông báo kết quả cuối cùng cho người dùng | #23, #55, #60, #65 (và #11, #19, #29, #31, #38) |
| Lưu cả tệp nguồn và ảnh kết xuất | `sequence-checkout.puml` và `sequence-checkout.svg` |

## 6. Truy vết

| Mã | Nội dung | Bước chính |
|---|---|---|
| FR-12, FR-13 | Đăng nhập (JWT), phân quyền | #4 đến #6 |
| FR-15, FR-16 | Tạo đơn `PENDING`, tính giá ở server | #12 đến #23 |
| FR-17, FR-22 | Kiểm tra nguyên liệu, giữ chỗ nhất quán | #16, #48, #49 |
| FR-18 | Chống tạo đơn trùng | #7 đến #11 |
| FR-19, FR-20 | Phương thức và kết quả thanh toán | #25, #42 đến #65 |
| FR-21 | Chống thanh toán lặp | #26 đến #31, #36 đến #38 |
| FR-23 | Xác nhận sau khi đặt và thanh toán | #53 đến #55 |
| NFR-05 | Toàn vẹn giao dịch, không đơn trùng, không tồn kho âm | #12 đến #22, #32 đến #52 |
| NFR-15 | Xử lý ngắt mạng an toàn, không báo nhầm đơn `PAID` | #24, #28 |

## 7. Giới hạn đã biết
- Sơ đồ là thiết kế đối chiếu với mã nguồn hiện tại, chưa phải bằng chứng đã kiểm thử từng nhánh.
- Nếu API dừng giữa Pha A và Pha C, `Payment` có thể kẹt ở `PROCESSING` và chưa có cơ chế tự phục hồi. Xem mục 10.4 của [`use-case-checkout.md`](../requirements/use-case-checkout.md).
- Mã kế thừa từ A1 (VNPAY, điểm thưởng, khuyến mãi) vẫn còn trong repository nhưng không thuộc luồng nghiệm thu của sơ đồ này.

## 8. Kết xuất lại sơ đồ
PlantUML đặt tên tệp đầu ra theo tên sau `@startuml`, nên sau khi sinh phải đổi tên cho khớp liên kết:

```bash
java -jar plantuml.jar -tsvg -charset UTF-8 docs/diagrams/sequence-checkout.puml
mv docs/diagrams/BrewLite_A2_Sequence_Checkout.svg docs/diagrams/sequence-checkout.svg
```
