# django_settings_configurations
# ⚙️ Django Settings & Pagination Architecture Guide

A complete reference for configuring modular, Zero-Trust Django settings (`python-decouple`, PostgreSQL, Redis, Cookie JWT, Channels, Celery, and Offset/Cursor Pagination) across **Development** and **Production**.

---

## 📁 Folder Layout

```text
backend/
├── apps/
│   └── core/
│       └── pagination.py        # OffsetBasedPagination & CursorBasedPagination
└── backend/
    └── settings/
        ├── __init__.py          # Auto-switches dev.py / prod.py using APP_ENV
        ├── base.py              # Shared core settings (DB, Redis, DRF, JWT, Celery)
        ├── dev.py               # Local HTTP development settings
        └── prod.py              # Production HTTPS & security lockdown
```

> **Note:** Delete the default `backend/backend/settings.py` file after creating the `settings/` package.

---

## 1. `backend/settings/__init__.py` (Environment Auto-Switcher)

Automatically loads `.env` from the project root locally, or reads container environment variables in Docker/Render.

```python
from pathlib import Path
from decouple import AutoConfig

BASE_DIR = Path(__file__).resolve().parent.parent.parent
config = AutoConfig(search_path=BASE_DIR.parent)

APP_ENV = config('APP_ENV', default='development').lower()

if APP_ENV == 'production':
    from .prod import *  # noqa: F403, F401
else:
    from .dev import *  # noqa: F403, F401
```

---

## 2. `apps/core/pagination.py` (Offset & Cursor Pagination)

```python
from rest_framework.pagination import CursorPagination, PageNumberPagination


class OffsetBasedPagination(PageNumberPagination):
    """
    টেবিল ও ড্যাশবোর্ডের জন্য সেরা:
    - পেজ নম্বর (1, 2, 3...) ও মোট সংখ্যা (count) দেয়।
    - ?page=2&page_size=50 দিয়ে ডায়নামিক পেজ সাইজ সাপোর্ট করে (সর্বোচ্চ ১০০)।
    """
    page_size = 20
    page_size_query_param = 'page_size'
    max_page_size = 100


class CursorBasedPagination(CursorPagination):
    """
    বড় ফিড, অডিট লগ বা ইনফিনিট স্ক্রলের জন্য সেরা:
    - লক্ষ লক্ষ রো থাকলেও COUNT(*) ছাড়াই সুপার-ফাস্ট পারফরম্যান্স দেয়।
    - ?cursor=... টোকেন দিয়ে Next / Previous নেভিগেশন করে।
    """
    page_size = 20
    page_size_query_param = 'page_size'
    max_page_size = 100
    ordering = '-created_at'
```

### 📌 When to Use Which & How to Apply in Views

| Pagination Class | Best For | Response Format |
| :--- | :--- | :--- |
| **`OffsetBasedPagination`** | Admin tables (Bookings, Employees, Folios, Invoices) | `{ "count": 45, "next": "...", "previous": "...", "results": [...] }` |
| **`CursorBasedPagination`** | High-volume feeds (Concierge Requests, Audit Logs, Stock Movements) | `{ "next": "...?cursor=...", "previous": "...?cursor=...", "results": [...] }` |

**In `GenericAPIView` / `ListAPIView` / `ModelViewSet`:**
```python
from apps.core.pagination import CursorBasedPagination, OffsetBasedPagination

class BookingListView(ListAPIView):
    pagination_class = OffsetBasedPagination  # অথবা settings.py-এর ডিফল্ট

class AuditLogListView(ListAPIView):
    class AuditCursorPagination(CursorBasedPagination):
        ordering = '-timestamp'  # যদি মডেলে created_at না থেকে timestamp বা id থাকে
    pagination_class = AuditCursorPagination
```

**In custom `APIView`:**
```python
paginator = OffsetBasedPagination()  # অথবা CursorBasedPagination সাবক্লাস
page = paginator.paginate_queryset(queryset, request, view=self)
if page is not None:
    serializer = MySerializer(page, many=True)
    return paginator.get_paginated_response(serializer.data)
return Response(MySerializer(queryset, many=True).data)
```

---

## 3. `backend/settings/base.py` (Complete Core Configuration)

```python
from datetime import timedelta
from pathlib import Path
from decouple import AutoConfig

# Points to backend/ (where manage.py lives)
BASE_DIR = Path(__file__).resolve().parent.parent.parent
config = AutoConfig(search_path=BASE_DIR.parent)

# Security Keys
SECRET_KEY = config('DJANGO_SECRET_KEY', default='unsafe-dev-only-change-in-env')
FIELD_ENCRYPTION_KEY = config('FIELD_ENCRYPTION_KEY', default='')
ADMIN_URL = config('DJANGO_ADMIN_URL', default='secure-hotel-portal/')

# Custom User Model (Set before first migration)
AUTH_USER_MODEL = 'accounts_hr.User'

# Application Definition
DJANGO_APPS = [
    'django.contrib.admin',
    'django.contrib.auth',
    'django.contrib.contenttypes',
    'django.contrib.sessions',
    'django.contrib.messages',
    'django.contrib.staticfiles',
    'django.contrib.postgres',  # Required for ExclusionConstraint & BtreeGistExtension
]

THIRD_PARTY_APPS = [
    'rest_framework',
    'rest_framework_simplejwt',
    'rest_framework_simplejwt.token_blacklist',
    'corsheaders',
    'channels',
]

LOCAL_APPS = [
    'apps.core',
    'apps.accounts_hr',
    'apps.pms_rooms',
    'apps.bookings',
    'apps.pos_finance',
    'apps.operations',
]

INSTALLED_APPS = DJANGO_APPS + THIRD_PARTY_APPS + LOCAL_APPS

MIDDLEWARE = [
    'django.middleware.security.SecurityMiddleware',
    'corsheaders.middleware.CorsMiddleware',
    'django.contrib.sessions.middleware.SessionMiddleware',
    'django.middleware.common.CommonMiddleware',
    'django.middleware.csrf.CsrfViewMiddleware',
    'django.contrib.auth.middleware.AuthenticationMiddleware',
    'django.contrib.messages.middleware.MessageMiddleware',
    'django.middleware.clickjacking.XFrameOptionsMiddleware',
    'apps.core.middleware.RealIPMiddleware',  # Extracts real client IP behind Nginx
]

ROOT_URLCONF = 'backend.urls'

TEMPLATES = [
    {
        'BACKEND': 'django.template.backends.django.DjangoTemplates',
        'DIRS': [BASE_DIR / 'templates'],
        'APP_DIRS': True,
        'OPTIONS': {
            'context_processors': [
                'django.template.context_processors.debug',
                'django.template.context_processors.request',
                'django.contrib.auth.context_processors.auth',
                'django.contrib.messages.context_processors.messages',
            ],
        },
    },
]

WSGI_APPLICATION = 'backend.wsgi.application'
ASGI_APPLICATION = 'backend.asgi.application'

# PostgreSQL Database
DATABASES = {
    'default': {
        'ENGINE': 'django.db.backends.postgresql',
        'NAME': config('POSTGRES_DB', default='hotel_pms'),
        'USER': config('POSTGRES_USER', default='hotel_admin'),
        'PASSWORD': config('POSTGRES_PASSWORD', default=''),
        'HOST': config('POSTGRES_HOST', default='postgres'),
        'PORT': config('POSTGRES_PORT', default=5432, cast=int),
        'CONN_MAX_AGE': 60,
    }
}

# Redis (Cache, Channels & Celery)
REDIS_PASSWORD = config('REDIS_PASSWORD', default='')
REDIS_HOST = config('REDIS_HOST', default='redis')
REDIS_AUTH = f':{REDIS_PASSWORD}@' if REDIS_PASSWORD else ''
REDIS_URL = config('REDIS_URL', default=f'redis://{REDIS_AUTH}{REDIS_HOST}:6379')

CACHES = {
    'default': {
        'BACKEND': 'django_redis.cache.RedisCache',
        'LOCATION': f'{REDIS_URL}/0',
        'OPTIONS': {
            'CLIENT_CLASS': 'django_redis.client.DefaultClient',
        },
    }
}

CHANNEL_LAYERS = {
    'default': {
        'BACKEND': 'channels_redis.core.RedisChannelLayer',
        'CONFIG': {
            'hosts': [f'{REDIS_URL}/1'],
        },
    },
}

# Strong Password Policy
AUTH_PASSWORD_VALIDATORS = [
    {'NAME': 'django.contrib.auth.password_validation.UserAttributeSimilarityValidator'},
    {'NAME': 'django.contrib.auth.password_validation.MinimumLengthValidator', 'OPTIONS': {'min_length': 10}},
    {'NAME': 'django.contrib.auth.password_validation.CommonPasswordValidator'},
    {'NAME': 'django.contrib.auth.password_validation.NumericPasswordValidator'},
]

# Django REST Framework (Zero-Trust + Pagination + Rate Limits)
REST_FRAMEWORK = {
    'DEFAULT_AUTHENTICATION_CLASSES': (
        'apps.core.authentication.CookieJWTAuthentication',
        'rest_framework_simplejwt.authentication.JWTAuthentication',
    ),
    'DEFAULT_PERMISSION_CLASSES': (
        'rest_framework.permissions.IsAuthenticated',
    ),
    'EXCEPTION_HANDLER': 'apps.core.exceptions.custom_exception_handler',
    'DEFAULT_THROTTLE_CLASSES': [
        'rest_framework.throttling.AnonRateThrottle',
        'rest_framework.throttling.UserRateThrottle',
    ],
    'DEFAULT_THROTTLE_RATES': {
        'anon': '30/minute',
        'user': '200/minute',
        'login': '5/minute',
        'two_fa': '5/minute',
        'public_booking': '20/minute',
    },
    # Global Default Pagination (OffsetBasedPagination)
    'DEFAULT_PAGINATION_CLASS': 'apps.core.pagination.OffsetBasedPagination',
    'PAGE_SIZE': 20,
}

# SimpleJWT + HttpOnly Cookie Settings
SIMPLE_JWT = {
    'ACCESS_TOKEN_LIFETIME': timedelta(minutes=15),
    'REFRESH_TOKEN_LIFETIME': timedelta(days=7),
    'ROTATE_REFRESH_TOKENS': True,
    'BLACKLIST_AFTER_ROTATION': True,
    'ALGORITHM': 'HS256',
    'SIGNING_KEY': config('JWT_SIGNING_KEY', default=SECRET_KEY),
    'USER_ID_FIELD': 'id',
    'USER_ID_CLAIM': 'user_id',
}

ACCESS_TOKEN_COOKIE = 'access_token'
REFRESH_TOKEN_COOKIE = 'refresh_token'

# Celery (JSON serialization only - never pickle)
CELERY_BROKER_URL = f'{REDIS_URL}/2'
CELERY_RESULT_BACKEND = f'{REDIS_URL}/3'
CELERY_ACCEPT_CONTENT = ['json']
CELERY_TASK_SERIALIZER = 'json'
CELERY_RESULT_SERIALIZER = 'json'
CELERY_TIMEZONE = 'Asia/Dhaka'

# Internationalization & Static/Media
LANGUAGE_CODE = 'en-us'
TIME_ZONE = 'Asia/Dhaka'
USE_I18N = True
USE_TZ = True

STATIC_URL = '/static/'
STATIC_ROOT = BASE_DIR / 'staticfiles'
MEDIA_URL = '/media/'
MEDIA_ROOT = BASE_DIR / 'media'

DEFAULT_AUTO_FIELD = 'django.db.models.BigAutoField'
```

---

## 4. `backend/settings/dev.py` (Local Development)

```python
from .base import *  # noqa: F403, F401
from .base import config

DEBUG = config('DJANGO_DEBUG', default=True, cast=bool)

ALLOWED_HOSTS = ['localhost', '127.0.0.1', 'backend1', 'backend2', 'backend3']

CORS_ALLOWED_ORIGINS = [
    'http://localhost',
    'http://localhost:3000',
]
CORS_ALLOW_CREDENTIALS = True

CSRF_TRUSTED_ORIGINS = [
    'http://localhost',
    'http://localhost:3000',
]

# Allow cookies over local HTTP
SESSION_COOKIE_SECURE = False
CSRF_COOKIE_SECURE = False
JWT_COOKIE_SECURE = False
JWT_COOKIE_SAMESITE = 'Lax'

EMAIL_BACKEND = 'django.core.mail.backends.console.EmailBackend'
```

---

## 5. `backend/settings/prod.py` (Production Lockdown)

```python
from decouple import Csv
from .base import *  # noqa: F403, F401
from .base import REST_FRAMEWORK, config

DEBUG = config('DJANGO_DEBUG', default=False, cast=bool)

ALLOWED_HOSTS = config('DJANGO_ALLOWED_HOSTS', cast=Csv())

CORS_ALLOWED_ORIGINS = config('CORS_ALLOWED_ORIGINS', default='', cast=Csv())
CORS_ALLOW_CREDENTIALS = True
CSRF_TRUSTED_ORIGINS = config('CSRF_TRUSTED_ORIGINS', default='', cast=Csv())

# Trust Nginx Reverse Proxy HTTPS headers
SECURE_PROXY_SSL_HEADER = ('HTTP_X_FORWARDED_PROTO', 'https')
USE_X_FORWARDED_HOST = True

# Strict HTTPS Cookies & Security Headers
SESSION_COOKIE_SECURE = True
SESSION_COOKIE_HTTPONLY = True
SESSION_COOKIE_SAMESITE = 'Lax'

CSRF_COOKIE_SECURE = True
CSRF_COOKIE_SAMESITE = 'Lax'

JWT_COOKIE_SECURE = True
JWT_COOKIE_SAMESITE = 'Lax'

SECURE_BROWSER_XSS_FILTER = True
SECURE_CONTENT_TYPE_NOSNIFF = True
X_FRAME_OPTIONS = 'DENY'
SECURE_HSTS_SECONDS = 31536000
SECURE_HSTS_INCLUDE_SUBDOMAINS = True
SECURE_HSTS_PRELOAD = True

# Disable DRF Browsable API in Production
REST_FRAMEWORK['DEFAULT_RENDERER_CLASSES'] = (
    'rest_framework.renderers.JSONRenderer',
)
```

---

## 6. Verification Command

After configuring `settings/`, always run:
```bash
python manage.py check
```
If deploying to production, also run Django's built-in security checklist:
```bash
APP_ENV=production python manage.py check --deploy
```
