# [Phân tích & Sáng tạo] Thiết kế REST API cho Hệ thống Đặt Vé Xe

## Phần 1 – Thiết kế API Spec

| HTTP Method | Endpoint URL | Mô tả | Request Body / Param | Response |
|---|---|---|---|---|
| GET | `/api/v1/trips` | Lấy danh sách tất cả chuyến xe | Không có | Danh sách chuyến xe |
| GET | `/api/v1/trips/{tripId}` | Lấy chi tiết một chuyến xe theo ID | `tripId` | Thông tin chuyến xe |
| GET | `/api/v1/trips/search?from=HaNoi&to=TPHCM` | Tìm chuyến xe theo tuyến đường | `from`, `to` | Danh sách chuyến phù hợp |
| POST | `/api/v1/trips/{tripId}/tickets` | Đặt vé mới cho chuyến xe | Thông tin hành khách + số ghế | Vé đã đặt |
| DELETE | `/api/v1/tickets/{ticketId}` | Hủy vé đã đặt | `ticketId` | Thông báo hủy vé thành công |
| PUT | `/api/v1/tickets/{ticketId}` | Cập nhật thông tin hành khách | Họ tên, số điện thoại | Vé sau khi cập nhật |

Ví dụ request body đặt vé:

```json
{
  "passengerName": "Phan Trung Kiên",
  "phone": "0901234567",
  "seatNumber": "A01"
}
```

Ví dụ response:

```json
{
  "ticketId": "T001",
  "tripId": "TR001",
  "passengerName": "Phan Trung Kiên",
  "phone": "0901234567",
  "seatNumber": "A01",
  "status": "BOOKED"
}
```

---

## Phần 2 – Giải thích quyết định thiết kế

### 1. GET `/api/v1/trips`

Dùng `GET` vì chỉ lấy dữ liệu, không thay đổi dữ liệu trong hệ thống.

---

### 2. GET `/api/v1/trips/{tripId}`

Dùng `GET` + `PathVariable` vì cần truy cập một chuyến xe cụ thể theo ID.

Ví dụ:

```http
GET /api/v1/trips/TR001
```

---

### 3. GET `/api/v1/trips/search?from=&to=`

Dùng `GET` + `RequestParam` vì đây là thao tác tìm kiếm/lọc dữ liệu.

Ví dụ:

```http
GET /api/v1/trips/search?from=HaNoi&to=TPHCM
```

---

### 4. POST `/api/v1/trips/{tripId}/tickets`

Dùng `POST` vì đang tạo mới vé.

Server sẽ sinh `ticketId`.

Ví dụ:

```http
POST /api/v1/trips/TR001/tickets
```

---

### 5. DELETE `/api/v1/tickets/{ticketId}`

Dùng `DELETE` vì xóa tài nguyên đã tồn tại.

Ví dụ:

```http
DELETE /api/v1/tickets/T001
```

---

### 6. PUT `/api/v1/tickets/{ticketId}`

Dùng `PUT` vì cập nhật toàn bộ thông tin hành khách trên vé.

Ví dụ:

```http
PUT /api/v1/tickets/T001
```

---

## Endpoint phân vân

Phần dễ phân vân nhất là đặt vé mới:

Có thể nghĩ tới:

```http
POST /api/v1/tickets
```

hoặc

```http
POST /api/v1/trips/{tripId}/tickets
```

Chọn:

```http
POST /api/v1/trips/{tripId}/tickets
```

vì vé luôn thuộc về một chuyến xe cụ thể.

Thiết kế này RESTful hơn, dễ hiểu hơn và đúng quan hệ:

Trip → Ticket.