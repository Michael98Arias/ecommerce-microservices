# 📦 Products Service

Microservice responsible for managing product catalog operations in the e-commerce platform.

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
├── products/
│   ├── dto/
│   │   └── create-product.dto.ts
│   ├── products.controller.ts
│   ├── products.service.ts
│   └── products.module.ts
│
├── app.module.ts
└── main.ts
```

---

## ⚙️ Environment Variables

```
DATABASE_URL=postgresql://postgres:postgres@db:5432/products_db
PORT=3000
```

---

## ▶️ Run Locally

```bash
npm install
npx prisma generate
npx prisma migrate dev
npm run start:dev
```

---

## 🐳 Run with Docker

Handled from root project:

```bash
docker-compose up --build
```

---

## 📡 API Endpoints

### Get all products

```
GET /products
```

---

### Create product

```
POST /products
```

Body:

```json
{
  "name": "Product name",
  "description": "Product description",
  "price": 100,
  "stock": 10
}
```

---

## 🧠 Responsibilities

* Manage product catalog
* Handle product creation
* Provide product listing

---

## ⚠️ Notes

* Stateless service
* No authentication layer
* Designed for microservices architecture

---

## 📌 Future Improvements

* Add validation pipes
* Add pagination
* Add caching (Redis)
* Add Swagger documentation

---
