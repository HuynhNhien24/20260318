# NNPTUD C4 API

## 1. Cách chạy project

### Yêu cầu
- Node.js
- MongoDB local đang chạy tại `mongodb://localhost:27017/NNPTUD-C4`

### Cài thư viện
```bash
npm install
```

### Chạy server
```bash
npm start
```

Nếu `nodemon` bị lỗi quyền chạy trong terminal hiện tại, chạy trực tiếp:

```bash
node .\bin\www
```

Server mặc định chạy tại:

```text
http://localhost:3000
```

Ghi chú:
- Mình đã chạy thử và xác nhận server phản hồi `200` ở `/`.
- Các API như `/api/v1/roles`, `/api/v1/users`, `/api/v1/products` cần MongoDB local hoạt động, nếu không request sẽ bị treo hoặc timeout.

## 2. Import collection vào Postman

Project đã có sẵn 2 file collection:
- `inventory.postman_collection.json`
- `NNPTUD_Buoi5.postman_collection.json`

Cách import:
1. Mở Postman.
2. Chọn `Import`.
3. Chọn 1 trong 2 file JSON trên.
4. Đặt `base URL` là `http://localhost:3000` nếu cần sửa lại request.

## 3. Thứ tự test Postman nên dùng

Nên test theo thứ tự này để tránh thiếu dữ liệu tham chiếu:

1. Tạo role
2. Tạo user với `role`
3. Login để lấy `token`
4. Tạo category
5. Tạo product với `category`
6. Kiểm tra inventory tự tạo
7. Add stock
8. Reserve
9. Sold

## 4. Bộ request Postman mẫu

### 4.1 Role

#### Tạo role
`POST /api/v1/roles`

```json
{
  "name": "admin",
  "description": "Administrator"
}
```

#### Lấy danh sách role
`GET /api/v1/roles`

## 4.2 User

#### Tạo user
`POST /api/v1/users`

```json
{
  "username": "admin01",
  "password": "123456",
  "email": "admin01@example.com",
  "fullName": "Admin 01",
  "role": "<roleId>"
}
```

#### Đăng nhập
`POST /api/v1/users/login`

```json
{
  "username": "admin01",
  "password": "123456"
}
```

Response trả về có `token`.

#### Lấy thông tin user đang đăng nhập
`GET /api/v1/users/me`

Header:

```text
Authorization: Bearer <token>
```

#### Đổi mật khẩu
`POST /api/v1/users/changepassword`

Header:

```text
Authorization: Bearer <token>
```

Body:

```json
{
  "oldpassword": "123456",
  "newpassword": "1234567"
}
```

## 4.3 Category

#### Tạo category
`POST /api/v1/categories`

```json
{
  "name": "Laptop",
  "image": "https://example.com/laptop.jpg"
}
```

#### Lấy danh sách category
`GET /api/v1/categories`

## 4.4 Product

#### Tạo product
`POST /api/v1/products`

```json
{
  "title": "MacBook Pro M3",
  "price": 50000,
  "description": "Laptop demo",
  "images": [
    "https://example.com/macbook.jpg"
  ],
  "category": "<categoryId>"
}
```

Lưu ý:
- Khi tạo product thành công, hệ thống tự tạo một bản ghi inventory cho product đó.

#### Lấy danh sách product
`GET /api/v1/products`

#### Lọc product theo giá
`GET /api/v1/products?min=1000&max=100000`

## 4.5 Inventory

#### Lấy tất cả inventory
`GET /api/v1/inventories`

#### Thêm hàng vào kho
`POST /api/v1/inventories/add_stock`

```json
{
  "product": "<productId>",
  "quantity": 10
}
```

#### Xuất bớt hàng trong kho
`POST /api/v1/inventories/remove_stock`

```json
{
  "product": "<productId>",
  "quantity": 2
}
```

#### Giữ hàng
`POST /api/v1/inventories/reserve`

```json
{
  "product": "<productId>",
  "quantity": 3
}
```

#### Xác nhận bán
`POST /api/v1/inventories/sold`

```json
{
  "product": "<productId>",
  "quantity": 1
}
```

## 5. Kết quả mong đợi khi test inventory

Ví dụ luồng test:
1. `add_stock` với `10`
2. `reserve` với `3`
3. `sold` với `1`

Kết quả inventory dự kiến:
- `stock = 7`
- `reserved = 2`
- `soldCount = 1`

## 6. Lỗi thường gặp

### Request bị treo hoặc timeout
Nguyên nhân thường là MongoDB chưa chạy.

### `401 Unauthorized`
Thiếu token hoặc token không hợp lệ khi gọi:
- `GET /api/v1/users/me`
- `POST /api/v1/users/changepassword`

### `ROLE_NOT_FOUND` hoặc `ROLE_ID_INVALID`
`role` truyền vào khi tạo user không hợp lệ.

### `insufficient stock`
Số lượng xuất kho hoặc reserve lớn hơn số lượng hiện có.
