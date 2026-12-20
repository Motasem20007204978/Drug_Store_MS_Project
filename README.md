<div dir="rtl">

# واجهة برمجية لإدارة صيدلية

[English below](#drug-store-management-system-api)

واجهة REST لإدارة مخزون الأدوية وطلبات العملاء واعتماد المدير، مع إشعارات فورية. مبنية بـ Django REST Framework وتعمل كحزمة Docker Compose فيها عمّال خلفية ومراقبة. وفي المستودع نفسه واجهة أمامية (قوالب Django مع PyScript) وتصاميم الواجهة في `docs/ui-design/` ومخططات التصميم (حالات الاستخدام، الفئات، قاعدة البيانات، التسلسل) في `docs/diagrams/`.

## الميزات

- **الأدوار:** مدير (staff) وعملاء. المدير ينشئ حساب العميل، وتُرسل كلمة مرور عشوائية إلى بريده.
- **الأدوية:** إضافة وتعديل وحذف ناعم (لا يُحذف من الطلبات القديمة)، واستيراد من ملف CSV، واختيار الحقول المطلوبة بـ `?fields=`.
- **الطلبات:** العميل يطلب عدة أدوية، وتُفحص الكمية مقابل المخزون، ويُنقص المخزون عند الحفظ. المدير يعتمد الطلب فيصبح `completed` ولا يُعدَّل، ويصدّر الطلبات المكتملة CSV.
- **الإشعارات:** طلب جديد يُشعر المدير، والاعتماد يُشعر العميل، عبر WebSocket، ومهمة مجدولة تنظّف المقروءة.
- **المصادقة:** Token بالبريد، وتغيير كلمة المرور، ونسيتها بالرابط المرسل.
- **الواجهة الأمامية:** صفحات الدخول والطلبات والأدوية والعملاء داخل `src/templates` و`src/static/ps`، تستدعي الـ API من المتصفح (التفاصيل في قسم Frontend أدناه).

## التشغيل

```bash
cp .env_example .env     # عبّئ القيم
docker compose up --build
docker compose exec web python manage.py createsuperuser
```

التوثيق التفاعلي: `http://localhost:5000/api/swagger-ui/`

## ملاحظات قبل الإنتاج

`DEBUG=True` وقاعدة SQLite في `settings.py`، وملفات الاختبارات فارغة، والواجهة الأمامية تستدعي `http://localhost:8000` بشكل ثابت بينما Compose يشغّل التطبيق على 5000. التفاصيل بالإنجليزية أدناه.

</div>

---

# Drug Store Management System API

![Python](https://img.shields.io/badge/python-3.10-blue) ![Django](https://img.shields.io/badge/django-4.1.3-092E20) ![DRF](https://img.shields.io/badge/DRF-3.13.1-red) ![Docker](https://img.shields.io/badge/docker-compose-2496ED)

REST API for managing a drug store: drug inventory, customer orders, staff approval and real-time notifications. Built with Django REST Framework and shipped as a Docker Compose stack with background workers and monitoring. The same project also contains a browser frontend (Django templates with PyScript) and the UI design it follows; see [Frontend](#frontend), [UI design](#ui-design) and [Design diagrams](#design-diagrams).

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

| Layer | Technology and version |
|---|---|
| Language and runtime | Python 3.10 (`python:3.10-alpine` image) |
| Web | Django 4.1.3, Django REST Framework 3.13.1, Channels 4.0.0, drf-spectacular 0.24.2 |
| Background jobs | Celery 5.2.7 with Celery Beat and Flower, Redis 4.3.4 client |
| Serving | Gunicorn with Uvicorn workers (uvicorn 0.20.0), Nginx |
| Monitoring | django-prometheus 2.2.0, Prometheus |
| Database | SQLite (see Notes before production) |
| Infrastructure | Docker and Docker Compose, Redis (`redis:alpine`) |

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

## Frontend

The frontend lives in the same Django project. Two small apps (`src/frontend/authentication` and `src/frontend/users`) only render templates; the logic runs in the browser as [PyScript](https://pyscript.net) (Python through Pyodide) and calls the REST API with `requests`.

| Page | Path | Notes |
|---|---|---|
| Landing | `/` | Public |
| Login | `/auth/login` | Calls `POST /api/auth/login`; the response is kept in `localStorage` as `auth_data` |
| Forgot / set password | `/auth/password/reset`, `/auth/password/set` | The set page reads `uuid` and `token` from the emailed link |
| Profile | `/profile` | Update own profile |
| Current orders | `/orders/current` | Customers see their pending orders and can delete one; staff see all pending orders and approve them |
| Archived orders | `/orders/archived` | Completed orders; staff can download them as CSV |
| New order | `/orders/create` | Customers only: pick a drug, add a quantity, save |
| Users | `/users` | Staff only: list, add a customer, delete, CSV upload |
| Drugs | `/drugs` | Staff only: list, edit in place, delete, CSV upload |

The navbar hides the staff or customer links according to `is_staff` in `auth_data`, and opens the notifications WebSocket with the saved token. Templates are in `src/templates`, styles and PyScript files in `src/static/css` and `src/static/ps`.

## UI design

These are the design mockups the frontend follows (sample data and Lorem Ipsum, not screenshots of the running system). The design is for the Gaza Central Company drug store.

**Public**

| Landing | Login |
|---|---|
| ![Landing](docs/ui-design/landing.jpg) | ![Login](docs/ui-design/login.jpg) |
| **Forgot password** | **Reset password** |
| ![Forgot password](docs/ui-design/forgot-password.jpg) | ![Reset password](docs/ui-design/reset-password.jpg) |

**Pharmacy (customer)**

| New order | Drug picker |
|---|---|
| ![New order](docs/ui-design/pharmacy-new-order.jpg) | ![Drug picker](docs/ui-design/pharmacy-drug-picker.jpg) |
| **Order lines with total** | **Unavailable drug** |
| ![Order lines](docs/ui-design/pharmacy-order-lines.jpg) | ![Unavailable drug](docs/ui-design/pharmacy-unavailable-drug.jpg) |
| **Confirm save** | **Delete a line** |
| ![Confirm save](docs/ui-design/pharmacy-confirm-save.jpg) | ![Delete a line](docs/ui-design/pharmacy-delete-line.jpg) |
| **Current orders** | **Archived orders** |
| ![Current orders](docs/ui-design/pharmacy-current-orders.jpg) | ![Archived orders](docs/ui-design/pharmacy-archived-orders.jpg) |
| **Notifications** | |
| ![Notifications](docs/ui-design/pharmacy-notifications.jpg) | |

**Admin (staff)**

| Orders to process | Notifications |
|---|---|
| ![Orders](docs/ui-design/admin-orders.jpg) | ![Notifications](docs/ui-design/admin-notifications.jpg) |
| **Filter by date** | **Filter by total price** |
| ![Date filter](docs/ui-design/admin-filter-date.jpg) | ![Price filter](docs/ui-design/admin-filter-price.jpg) |
| **Archived orders and export** | **Customers** |
| ![Archived orders](docs/ui-design/admin-archived-orders.jpg) | ![Customers](docs/ui-design/admin-customers.jpg) |
| **Drugs** | **Edit a drug** |
| ![Drugs](docs/ui-design/admin-drugs.jpg) | ![Edit a drug](docs/ui-design/admin-drugs-edit.jpg) |

## Design diagrams

The UML and data diagrams made when the system was designed (Visual Paradigm and dbdiagram.io). They describe the intended design, so check the code when they differ. For example, the ER diagram names the drug fields `drug_name` and the user picture `picture`, while the models use `name` and `profile_pic`, and the code adds a soft-delete flag `is_active` to drugs.

| Use case | Class |
|---|---|
| ![Use case](docs/diagrams/use-case.png) | ![Class](docs/diagrams/class.png) |
| **Entity relationship** | **Components** |
| ![ER](docs/diagrams/er.png) | ![Components](docs/diagrams/component.png) |

<details>
<summary>Activity, state and sequence diagrams</summary>

**Overall activity**

![Overall activity](docs/diagrams/activity-overview.png)

**Login and reset password**

![Login and reset password](docs/diagrams/activity-login-reset-password.png)

**Create and modify an order**

![Create and modify an order](docs/diagrams/activity-create-modify-order.png)

**Admin state**

![Admin state](docs/diagrams/state-admin.png)

**Pharmacy state**

![Pharmacy state](docs/diagrams/state-pharmacy.png)

**Admin sequence**

![Admin sequence](docs/diagrams/sequence-admin.png)

**Pharmacy sequence**

![Pharmacy sequence](docs/diagrams/sequence-pharmacy.png)

</details>

## Project layout

```
src/
├── drug_store/            settings, ASGI/WSGI, Celery app and beat schedule, routing
├── frontend/              render-only apps: authentication (landing, login, password), users (profile, orders, users, drugs)
├── templates/             Django templates (base, auth, user pages)
├── static/                css, icons, images and the PyScript files (`static/ps`)
└── api/
    ├── auth_app/          token model, login, password flows, WebSocket auth middleware
    ├── users_app/         user management, CSV import, email tasks
    ├── drugs_app/         drug model (soft delete), CRUD, CSV import
    ├── orders_app/        orders and ordered drugs, stock signals, CSV export
    └── notifications_app/ model, signals, Celery tasks, WebSocket consumer
nginx/                     reverse proxy and static/media serving
monitor.yml                Prometheus scrape config
docker-compose.yml         web, redis, celery, celery-beat, flower, nginx, prometheus
docs/ui-design/            design mockups used in this README
docs/diagrams/             UML and ER diagrams used in this README
```

## Tests

The `tests.py` file in each app is an empty stub, so there are no automated tests yet. Once tests are added, run them with:

```bash
docker compose exec web python manage.py test
```

For now, check behaviour by hand in Swagger UI.

## Notes before production

- `DEBUG = True` and `ALLOWED_HOSTS = ["*"]` are set in `settings.py`; the database is SQLite. Move all three to environment-driven settings and PostgreSQL first.
- The `tests.py` files in each app are empty stubs. Order stock rules and permissions are the first things worth covering.
- The Prometheus job `api` scrapes `/api/prometheus/metrics`, while the app exposes `/prometheus/metrics`; align one of them.
- The frontend scripts and templates call `http://localhost:8000` (hard-coded in `src/static/ps/*.py` and several templates), but Compose serves the app on port 5000. Read the host from one setting before deploying anywhere else.
- `src/static/ps/auth.py`, `orders.py` and `users.py` send a fixed `X-CSRFTOKEN` header; drop it or fetch a real token.
- `base.html` loads `pyscript.js` from the `latest` channel on a CDN and the Bootstrap script URL begins with `tps://`, which cannot load. Pin the PyScript version and fix the URL.

## License

No license file is included yet, so all rights are reserved by default. Add a `LICENSE` file (for example MIT) if you want others to reuse the code.
