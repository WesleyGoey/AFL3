<div align="center">

# 🍜 AFL3: Food Order API

**A REST API for a food ordering scenario: restaurants, customers, and orders with an estimated delivery time.**

![TypeScript](https://img.shields.io/badge/typescript-%23007ACC.svg?style=flat&logo=typescript&logoColor=white)
![NodeJS](https://img.shields.io/badge/node.js-6DA55F?style=flat&logo=node.js&logoColor=white)
![Express.js](https://img.shields.io/badge/express.js-%23000000.svg?style=flat&logo=express&logoColor=white)
![Prisma](https://img.shields.io/badge/Prisma-3982CE?style=flat&logo=Prisma&logoColor=white)
![Postgres](https://img.shields.io/badge/postgres-%23316192.svg?style=flat&logo=postgresql&logoColor=white)

</div>

> AFL 3 assignment at **Universitas Ciputra Surabaya** · Nov – Dec 2025

## Features

- CRUD for **customers** (unique phone number) and **restaurants** (with open or closed status)
- List only open or closed restaurants with `?isOpen=true|false`
- Create **orders** with an item count; the estimated time is `itemCount × 10 + 10` minutes
- List all orders, or the orders of one customer or one restaurant
- Request validation with Zod and one error middleware for all responses

## Tech Stack

| | |
| --- | --- |
| Runtime | Node.js, TypeScript |
| Framework | Express |
| Database | PostgreSQL with Prisma ORM |
| Validation | Zod |

Code is organized as route → controller → service → Prisma, with models and validations in their own folders.

## Getting Started

Requires Node.js and PostgreSQL.

```bash
git clone https://github.com/WesleyGoey/AFL3.git
cd AFL3
npm install
```

Create a `.env` file:

```env
DATABASE_URL="postgresql://USER:PASSWORD@localhost:5432/afl3"
PORT=3000
```

Then create the tables, add sample data, and start the server:

```bash
npx prisma migrate dev
npx ts-node prisma/seed.ts
npm run dev
```

## API Endpoints

Base URL: `http://localhost:3000/api`

| Method | Endpoint | Description |
| --- | --- | --- |
| `GET` `POST` | `/customers` | List or create customers |
| `GET` `PATCH` `DELETE` | `/customers/:id` | Get, update, or delete a customer |
| `GET` `POST` | `/restaurants` | List or create restaurants |
| `GET` | `/restaurants/open?isOpen=true` | Restaurants by open status |
| `GET` `PATCH` `DELETE` | `/restaurants/:id` | Get, update, or delete a restaurant |
| `GET` `POST` | `/orders` | List orders or create one |
| `GET` | `/orders/customer/:customerId` | Orders of a customer |
| `GET` | `/orders/restaurant/:restaurantId` | Orders of a restaurant |
