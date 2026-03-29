# Next SaaS Starter

> SaaS boilerplate with auth, billing (Stripe), teams, and dashboard

## ✨ Features
- User authentication with JWT
- CRUD operations for main resources
- RESTful API with proper status codes
- Database migrations and seed data
- Docker containerization

## 🧰 Tech Stack
Next.js, TypeScript, GraphQL, PostgreSQL, Apollo

## 🏗️ Architecture
Backend service with Next.js, frontend user interface, and database persistence

## 🚀 Quick Start

### Prerequisites
- Docker & Docker Compose
- SQLite / PostgreSQL

### Setup

```bash
# Clone the repository
git clone https://github.com/elitsuri/next-saas-starter
cd next-saas-starter

# Copy environment variables
cp .env.example .env
```

### Run

```bash
docker compose up --build
```
