# 📦 Orders Service

Microservice responsible for managing orders in the e-commerce platform.

---

## 🚀 Tech Stack

* NestJS
* Prisma ORM
* PostgreSQL
* Docker

---

## 📁 Structure

```
src/
├── prisma/
│   ├── prisma.module.ts
│   └── prisma.service.ts
│
├── orders/
│   ├── dto/
│   │   └── create-order.dto.ts
│   ├── orders.controller.ts
│   ├── orders.service.ts
│   └── orders.module.ts
│
├── app.module.ts
└── main.ts
```

---

## ⚙️ Environment Variables

```
DATABASE_URL=postgresql://postgres:postgres@db:5432/orders_db
PORT=3000
```

---

## ▶️ Run Locally

```
npm install
npx prisma generate
npx prisma migrate dev
npm run start:dev
```

---

## 🐳 Run with Docker

From root project:

```
docker-compose up --build
```

---

## 📡 API Endpoints

### Get all orders

```
GET /orders
```

**Response:**

```json
[
  {
    "id": 1,
    "productId": 10,
    "quantity": 2,
    "createdAt": "2026-03-18T00:00:00.000Z",
    "updatedAt": "2026-03-18T00:00:00.000Z"
  }
]
```

---

### Create order

```
POST /orders
```

**Body:**

```json
{
  "productId": 10,
  "quantity": 2
}
```

**Response:**

```json
{
  "id": 1,
  "productId": 10,
  "quantity": 2,
  "createdAt": "2026-03-18T00:00:00.000Z",
  "updatedAt": "2026-03-18T00:00:00.000Z"
}
```

---

## 🧠 Data Model

```
model Order {
  id        Int      @id @default(autoincrement())
  productId Int
  quantity  Int
  createdAt DateTime @default(now())
  updatedAt DateTime @updatedAt
}
```

---

## 🧠 Responsibilities

* Create orders
* Retrieve orders
* Store order data in PostgreSQL

---

## ⚠️ Notes

* No validation layer implemented (DTO is basic)
* No relationship validation with products-service
* No business rules (e.g., stock validation)

---

## 📌 Future Improvements

* Validate product existence (integration with products-service)
* Add order status (PENDING, COMPLETED, CANCELLED)
* Add input validation (class-validator)
* Add pagination for orders list
* Add error handling and logging
* Add Swagger documentation

---
