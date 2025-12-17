# 🛍️ Vintage Clothing Platform

Платформа для продажу вінтажного одягу - курсова робота.

## 📋 Опис

Backend частина вебдодатку для продажу вінтажного одягу.

## 🛠️ Технології

- Node.js
- Express.js
- PostgreSQL
- Prisma ORM

## 📦 Встановлення

```bash
# Клонувати репозиторій
git clone https://github.com/ВАШ_USERNAME/vintage-clothing-platform.git
cd vintage-clothing-platform

# Встановити залежності
npm install

# Створити .env файл
cp .env.example .env
# Відредагувати .env - вказати свій пароль PostgreSQL

# Міграція бази даних
npx prisma migrate dev

# Заповнити тестовими даними
npm run db:seed

# Запустити сервер
npm run dev