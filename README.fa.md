<div dir="rtl">

# 🗂️ شبیه‌ساز Trello با Django

یک سیستم ماژولار مدیریت وظایف شبیه به Trello که با **Django + Django REST Framework** ساخته شده است.
این پروژه از **ورک‌اسپیس‌ها، بردها، تسک‌ها، لیبل‌ها، احراز هویت JWT، گزارش‌ها، PostgreSQL، Docker و مستندات Swagger** پشتیبانی می‌کند.

---

## 🚀 قابلیت‌ها

- 🔑 **احراز هویت** با JWT (ثبت‌نام، ورود، تمدید توکن)
- 👥 **ورک‌اسپیس‌ها** همراه با نقش اعضا (Owner، Admin، Member)
- 📌 **بردها** داخل هر ورک‌اسپیس
- ✅ **تسک‌ها** با وضعیت (To Do، Doing، Done، Suspend)
- 🏷️ **لیبل‌ها** برای دسته‌بندی تسک‌ها (Bug Fix، R&D، Feature و ...)
- 📊 **گزارش‌ها** (تسک‌ها بر اساس وضعیت و لیبل)
- 📝 **مستندات Swagger API** با drf-spectacular
- 🐘 **PostgreSQL** به عنوان پایگاه داده
- 🐳 **داکرایز شده** برای استقرار آسان
- 🧪 **تست‌ها** با pytest

---

## 🛠️ نصب (به‌صورت محلی)

۱. کلون کردن مخزن:

```bash
git clone https://github.com/MiladArmani/Trello.git
cd Trello
```

۲. ساخت محیط Conda و نصب وابستگی‌ها:

```bash
conda create -n trello-clone python=3.11 -y
conda activate trello-clone
pip install -r requirements.txt
```

۳. تنظیم متغیرهای محیطی پایگاه داده (همین مقادیر در فایل `POSTGRES.txt` هم هست):

```env
POSTGRES_DB=trello_db
POSTGRES_USER=trello_user
POSTGRES_PASSWORD=trello_pass
POSTGRES_HOST=localhost
POSTGRES_PORT=5432
```

تنظیمات پروژه این مقادیر را با `os.getenv` می‌خواند؛ بنابراین قبل از اجرای پروژه باید آن‌ها را در ترمینال تنظیم (export) کنید.

اگر `POSTGRES_HOST` تنظیم شده باشد پروژه از PostgreSQL استفاده می‌کند؛ در غیر این صورت به SQLite (فایل `db.sqlite3`) برمی‌گردد که به هیچ تنظیم اضافه‌ای نیاز ندارد.

۴. اجرای مایگریشن‌ها:

```bash
python manage.py makemigrations
python manage.py migrate
```

۵. ساخت سوپریوزر:

```bash
python manage.py createsuperuser
```

۶. اجرای سرور:

```bash
python manage.py runserver
```

---

## 🐳 اجرا با Docker

۱. ساخت و راه‌اندازی کانتینرها:

```bash
docker-compose build
docker-compose up
```

۲. آدرس‌های دسترسی:

- پنل ادمین ← http://localhost:8000/admin/
- مستندات Swagger ← http://localhost:8000/api/docs/swagger/
- مستندات Redoc ← http://localhost:8000/api/docs/redoc/

---

## 🔐 احراز هویت

- ثبت‌نام: `POST /api/accounts/register/`
- ورود: `POST /api/accounts/login/`
- تمدید توکن: `POST /api/accounts/refresh/`

تمام endpointهای محافظت‌شده به هدر زیر نیاز دارند:

```
Authorization: Bearer <access_token>
```

---

## 🔗 Endpointهای API

| منبع | آدرس | توضیح |
|---|---|---|
| ورک‌اسپیس‌ها | `/api/workspaces/` | لیست / ساخت ورک‌اسپیس |
| ورک‌اسپیس | `/api/workspaces/{id}/` | مشاهده / ویرایش / حذف ورک‌اسپیس |
| دعوت | `/api/workspaces/{id}/invite/` | دعوت عضو به ورک‌اسپیس |
| بردها | `/api/boards/{workspace_id}/` | لیست / ساخت بردهای یک ورک‌اسپیس |
| برد | `/api/boards/{workspace_id}/{board_id}/` | مشاهده / ویرایش / حذف برد |
| تسک‌ها | `/api/boards/{workspace_id}/{board_id}/tasks/` | لیست / ساخت تسک‌های یک برد |
| تسک | `/api/boards/{workspace_id}/{board_id}/tasks/{id}/` | مشاهده / ویرایش / حذف تسک |
| لیبل‌ها | `/api/boards/{workspace_id}/{board_id}/labels/` | لیست / ساخت لیبل‌های یک برد |
| لیبل | `/api/boards/{workspace_id}/{board_id}/labels/{id}/` | مشاهده / ویرایش / حذف لیبل |
| گزارش‌ها | `/api/boards/{workspace_id}/{board_id}/reports/` | تسک‌ها بر اساس وضعیت و لیبل |

---

## 📊 گزارش‌ها

- گزارش برد: `GET /api/boards/{workspace_id}/{board_id}/reports/`

تسک‌ها را بر اساس وضعیت و لیبل گروه‌بندی کرده و برمی‌گرداند.

---

## 🧪 اجرای تست‌ها

برای اجرای تمام تست‌ها:

```bash
pytest -v
```

---

## 📁 ساختار پروژه

```
Trello/
│── Trello/          # تنظیمات پروژه (settings.py، urls.py، wsgi.py)
│── accounts/        # کاربران و احراز هویت
│── workspaces/      # ورک‌اسپیس‌ها و اعضا
│── boards/          # بردهای داخل ورک‌اسپیس‌ها
│── tasks/           # تسک‌ها و لیبل‌ها
│── labels/          # مسیرهای لیبل
│── tests/           # تست‌های pytest
│── logs/            # لاگ‌های برنامه
│── ERD.txt          # توضیح نمودار موجودیت-رابطه
│── Dockerfile
│── docker-compose.yml
│── requirements.txt
│── manage.py
```

---

## 📖 مستندات API

- Swagger UI ← `/api/docs/swagger/`
- Redoc UI ← `/api/docs/redoc/`

---

## 🧰 تکنولوژی‌های استفاده‌شده

- **بک‌اند:** Django، DRF
- **پایگاه داده:** PostgreSQL
- **احراز هویت:** JWT (SimpleJWT)
- **مستندات:** drf-spectacular
- **کانتینرسازی:** Docker و Docker Compose
- **تست:** Pytest
- **مدیریت محیط:** Conda

---

</div>
