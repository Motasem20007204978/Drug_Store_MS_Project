<div dir="rtl">

# واجهة برمجية لإدارة صيدلية

[English below](#drug-store-management-system-api)

واجهة REST لإدارة مخزون الأدوية وطلبات العملاء واعتماد المدير، مع إشعارات فورية. مبنية بـ Django REST Framework وتعمل كحزمة Docker Compose فيها عمّال خلفية ومراقبة.

## الميزات

- **الأدوار:** مدير (staff) وعملاء. المدير ينشئ حساب العميل، وتُرسل كلمة مرور عشوائية إلى بريده.
- **الأدوية:** إضافة وتعديل وحذف ناعم (لا يُحذف من الطلبات القديمة)، واستيراد من ملف CSV، واختيار الحقول المطلوبة بـ `?fields=`.
- **الطلبات:** العميل يطلب عدة أدوية، وتُفحص الكمية مقابل المخزون، ويُنقص المخزون عند الحفظ. المدير يعتمد الطلب فيصبح `completed` ولا يُعدَّل، ويصدّر الطلبات المكتملة CSV.
- **الإشعارات:** طلب جديد يُشعر المدير، والاعتماد يُشعر العميل، عبر WebSocket، ومهمة مجدولة تنظّف المقروءة.
- **المصادقة:** Token بالبريد، وتغيير كلمة المرور، ونسيتها بالرابط المرسل.

## التشغيل

```bash
cp .env_example .env     # عبّئ القيم
docker compose up --build
docker compose exec web python manage.py createsuperuser
```

التوثيق التفاعلي: `http://localhost:5000/api/swagger-ui/`

## ملاحظات قبل الإنتاج

`DEBUG=True` وقاعدة SQLite في `settings.py`، وملفات الاختبارات فارغة. التفاصيل بالإنجليزية أدناه.

</div>

---

# Drug Store Management System API

REST API for managing a drug store: drug inventory, customer orders, staff approval and real-time notifications. Built with Django REST Framework and shipped as a Docker Compose stack with background workers and monitoring.

## What it does

| Area | Behaviour |
|---|---|
| **Roles** | *Staff* (the store admin) and *customers* (pharmacies or clients placing orders). Staff create customer accounts; a random password is generated and emailed to the customer by a Celery task. |
| **Drugs** | Staff add, edit and remove drugs; everyone signed in can list them. Deleting is a soft delete (`is_active=0`), so order history keeps its references. Bulk import from CSV. Clients choose the returned fields with `?fields=name,quantity`. |
| **Orders** | A customer creates an order with several drugs. Each line is validated against stock (quantity ≥ 1 and ≤ available), and a drug can appear once per order. Stock is reduced on commit and restored if a line is deleted. Staff mark an order `completed`; completed orders cannot be changed. Staff export completed orders as CSV. |
| **Notifications** | A new order notifies the staff user; an approval notifies the customer. Notifications are stored and pushed live over a WebSocket. Read notifications are cleared by a scheduled Celery Beat task. |
| **Auth** | Token authentication (login by email), password change, forgot/reset password by emailed link, logout. The WebSocket takes the same token in the query string. |

## Architecture

```mermaid
flowchart LR
    C[Client] -->|HTTP| N[Nginx]
    C -->|WebSocket| N
    N --> W["Gunicorn + Uvicorn worker<br/>Django · DRF · Channels"]
    W --> DB[(SQLite)]
    W <--> R[(Redis)]
    R --- CE[Celery worker]
    R --- CB[Celery Beat]
    CE --> DB
    F[Flower] --> R
    P[Prometheus] --> N
    P --> W
    P --> F
```

Redis has three jobs here: the cache backend (default timeout 60 s), the Celery broker and result backend, and the Channels layer for WebSocket groups.

## Stack

Django 4.1, Django REST Framework, Channels, Celery with Celery Beat and Flower, Redis, Gunicorn with Uvicorn workers, Nginx, django-prometheus and Prometheus, drf-spectacular (Swagger UI and ReDoc), Docker and Docker Compose.

## Quick start

Requirements: Docker and Docker Compose.

```bash
git clone https://github.com/Motasem20007204978/Drug_Store_MS_Project.git
cd Drug_Store_MS_Project
cp .env_example .env      # fill in the values below
docker compose up --build
```

`.env` values:

| Variable | Purpose |
|---|---|
| `SECRET_KEY` | Django secret key (also encrypts the Channels layer) |
| `REDIS_URL` | e.g. `redis://localhost:6379/0` (the services use host networking) |
| `EMAIL_ID`, `EMAIL_PW` | SMTP account that sends passwords and reset links |
| `FLOWER_OAUTH2_KEY`, `FLOWER_OAUTH2_SECRET`, `FLOWER_OAUTH2_REDIRECT_URI` | Google OAuth login for Flower |

Create the first staff user:

```bash
docker compose exec web python manage.py createsuperuser
```

| Service | URL |
|---|---|
| API through Nginx | http://localhost:5050 |
| API direct | http://localhost:5000 |
| Swagger UI | http://localhost:5000/api/swagger-ui/ |
| ReDoc | http://localhost:5000/api/redoc/ |
| OpenAPI schema | http://localhost:5000/api/schema |
| Flower | http://localhost:5555/flower |
| Prometheus | http://localhost:9090 |

## API overview

Every endpoint needs `Authorization: Token <key>` except login and the password reset flow. The full request and response shapes are in Swagger UI.

| Method and path | Who | Description |
|---|---|---|
| `POST /api/auth/login` | anyone | Log in with email and password, returns the token |
| `POST /api/auth/logout` | user | Delete the token |
| `POST /api/auth/password/change` | user | Change password |
| `POST /api/auth/password/forgot` | anyone | Email a reset link |
| `POST /api/auth/password/<uuid>/<token>/reset` | anyone | Set a new password |
| `GET, POST /api/users/` | staff | List users, create a customer |
| `POST /api/users/upload` | staff | Bulk create users from CSV |
| `GET, DELETE /api/users/<username>` | owner or staff | Read or delete a profile |
| `PATCH /api/users/<username>` | owner only | Update own profile |
| `GET, POST /api/drugs/` | all read, staff write | List (with `?fields=`) and add drugs |
| `POST /api/drugs/upload` | staff | Bulk import drugs from CSV |
| `GET, PATCH, DELETE /api/drugs/<id>` | all read, staff write | Drug details |
| `GET, POST /api/orders/` | user | List (`?username=`, `?status=`) and create orders; staff cannot create |
| `GET, PATCH, DELETE /api/orders/<id>` | order owner | Own pending orders |
| `PATCH /api/orders/<id>/status` | staff | Set `{"status": "completed"}` |
| `GET /api/orders/extract` | staff | Download completed orders as CSV |
| `GET /api/notifications/<username>` | user | List notifications |
| `PATCH /api/notifications/<username>/<id>` | user | Mark as read |
| `WS /api/notifs/me?token=<key>` | user | Live notifications |

## Project layout

```
src/
├── drug_store/            settings, ASGI/WSGI, Celery app and beat schedule, routing
└── api/
    ├── auth_app/          token model, login, password flows, WebSocket auth middleware
    ├── users_app/         user management, CSV import, email tasks
    ├── drugs_app/         drug model (soft delete), CRUD, CSV import
    ├── orders_app/        orders and ordered drugs, stock signals, CSV export
    └── notifications_app/ model, signals, Celery tasks, WebSocket consumer
nginx/                     reverse proxy and static/media serving
monitor.yml                Prometheus scrape config
docker-compose.yml         web, redis, celery, celery-beat, flower, nginx, prometheus
```

## Notes before production

- `DEBUG = True` and `ALLOWED_HOSTS = ["*"]` are set in `settings.py`; the database is SQLite. Move all three to environment-driven settings and PostgreSQL first.
- The `tests.py` files in each app are empty stubs. Order stock rules and permissions are the first things worth covering.
- The Prometheus job `api` scrapes `/api/prometheus/metrics`, while the app exposes `/prometheus/metrics`; align one of them.
