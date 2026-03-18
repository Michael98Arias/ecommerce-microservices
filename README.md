# 🛒 E-commerce Microservices Platform

Backend microservices platform for an e-commerce system built with **NestJS, Prisma, PostgreSQL, Docker, and Nginx as API Gateway**.

The project centralizes access through a gateway while keeping each domain isolated in its own microservice. This enables better scalability, maintainability, and independent deployments.

---

## 🚀 Architecture

### High-level flow

```text
Client
  ↓
Nginx API Gateway
  ├── /products → products-service
  └── /orders   → orders-service
```

### Core Services

* products-service
* orders-service
* postgres
* nginx

Nginx acts as a **reverse proxy**, routing incoming requests to the appropriate microservice based on the path.

---

## 🧰 Tech Stack

* Node.js
* NestJS
* Prisma ORM
* PostgreSQL
* Docker
* Docker Compose
* Nginx
* Swagger / OpenAPI

---

## ⚙️ Requirements

Before running the project, make sure you have:

* Docker
* Docker Compose (or Docker Desktop with Compose)

---

## 📁 Project Structure

```bash
.
├── api-gateway/
├── products-service/
├── orders-service/
├── docker-compose.yml
├── nginx.conf
└── README.md
```

### Microservice structure

```bash
src/
  main.ts
  app.module.ts
  prisma/
    prisma.module.ts
    prisma.service.ts
  <resource>/
    dto/
    *.controller.ts
    *.service.ts
    *.module.ts

prisma/
  schema.prisma
```

---

## ▶️ Getting Started (Docker)

Run the entire platform with a single command:

```bash
docker compose up --build
```

Alternative (legacy):

```bash
docker-compose up --build
```

### Run in background

```bash
docker compose up --build -d
```

### Stop containers

```bash
docker compose down
```

### Stop and remove volumes

```bash
docker compose down -v
```

---

## 🌐 Service Access

| Service          | URL                   |
| ---------------- | --------------------- |
| API Gateway      | http://localhost:3000 |
| Products Service | http://localhost:3001 |
| Orders Service   | http://localhost:3002 |

### Through Gateway

* http://localhost:3000/products
* http://localhost:3000/orders

---

## 📘 Swagger Documentation

Each service exposes Swagger docs at:

* http://localhost:3001/docs
* http://localhost:3002/docs

---

## 📦 API Endpoints

### Products

* `GET /products`
* `POST /products`

**Example body:**

```json
{
  "name": "Laptop Gamer",
  "description": "16GB RAM, 1TB SSD",
  "price": 4500,
  "stock": 5
}
```

---

### Orders

* `GET /orders`
* `POST /orders`

**Example body:**

```json
{
  "productId": 1,
  "quantity": 2
}
```

---

## 🗄️ Database & Prisma

The platform uses **PostgreSQL with Prisma ORM**.

Prisma generates a typed client from `schema.prisma`, and each service connects using `DATABASE_URL`.

### Development workflow

```bash
npx prisma generate
npx prisma db push
```

For production environments, migrations are recommended.

---

## 🔐 Environment Variables

### General example

```env
DATABASE_URL=postgresql://admin:secret123@postgres:5432/ecommerce?schema=public
PORT=3000
```

### Orders Service example

```env
DATABASE_URL=postgresql://admin:secret123@postgres:5432/ecommerce?schema=public
PORT=3003
PRODUCTS_SERVICE_URL=http://products-service:3000
```

Inside Docker, the database host is typically the service name (e.g., `postgres`).

---

## 🧪 Local Development (Without Docker)

### Products Service

```bash
cd products-service
npm install
npx prisma generate
npx prisma db push
npm run start:dev
```

---

### Orders Service

```bash
cd orders-service
npm install
npx prisma generate
npx prisma db push
npm run start:dev
```

---

## 🐳 Docker Containers

The system includes:

* nginx (API Gateway)
* products-service
* orders-service
* postgres

All containers communicate within the internal Docker network defined by Compose.

---

## 🧠 Design Decisions

* Domain-driven separation via microservices
* Modular architecture with NestJS
* Prisma for type-safe database access
* Nginx as lightweight API Gateway
* Docker Compose for reproducible environments

---

## 📌 Future Improvements

* Authentication (JWT / OAuth)
* Inter-service communication (HTTP / events)
* Message broker (Kafka / RabbitMQ)
* Caching layer (Redis)
* Observability (logs, metrics, tracing)
* CI/CD pipeline

---

## 📄 License

MIT
