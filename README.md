# DjangoAPI

Minimal Django 4.1 project skeleton.

## Setup

```bash
python -m venv venv && source venv/bin/activate
pip install "Django==4.1.5" "django-environ==0.9.0" "psycopg2-binary==2.9.5"
# create DjangoAPI/.env with your settings (see DjangoAPI/settings.py)
python manage.py migrate
python manage.py runserver
```
