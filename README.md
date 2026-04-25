# CreditBank Backend

Бэкенд на Django REST Framework для приложения CreditBank.

## Технологический стек

* Python 3.11
* Django 4.2
* Django REST Framework
* JWT-аутентификация (djangorestframework-simplejwt)
* OpenAPI/Swagger (drf-spectacular)
* PostgreSQL / SQLite

## Быстрый старт

### Локальная разработка (SQLite)

```bash
pip install -r requirements.txt
cp .env.example .env
python manage.py migrate
python manage.py createsuperuser
python manage.py runserver
```

### Docker

```bash
cp .env.example .env
docker-compose up --build
```

## API-документация

* Swagger UI: http://localhost:8000/api/docs/
* OpenAPI схема: http://localhost:8000/api/schema/

## Эндпоинты

### Аутентификация (Auth)

* `POST /api/auth/login` — Вход по email/паролю
* `POST /api/auth/register` — Регистрация нового пользователя
* `POST /api/auth/logout` — Выход (очищает refresh-cookie)
* `POST /api/auth/refresh` — Обновление access-токена
* `GET /api/auth/me` — Информация о текущем пользователе

### Профиль (Profile)

* `GET /api/profile` — Получить профиль
* `PATCH /api/profile` — Обновить профиль

### Кредиты (Loans)

* `GET /api/loans` — Список кредитов
* `POST /api/loans` — Создать заявку на кредит
* `GET /api/loans/{id}` — Получить детали кредита
* `PATCH /api/loans/{id}` — Обновить кредит
* `GET /api/loans/{id}/schedule` — График платежей

### Платежи (Payments)

* `GET /api/payments` — Список платежей
* `POST /api/payments` — Создать платеж
* `GET /api/payments/{id}` — Получить детали платежа

### Дашборд (Dashboard)

* `GET /api/dashboard` — Сводная статистика

### Скоринг (Scoring)

* `POST /api/scoring/predict` — Прогноз кредитного скоринга

### Пакетная обработка (Batch)

* `POST /api/batch/run` — Пакетный скоринг

## Роли пользователей

* `client` — Может управлять своими кредитами и платежами
* `moderator` — Может просматривать и управлять всеми кредитами
* `admin_it` — IT-администратор
* `admin_bank` — Администратор банка
