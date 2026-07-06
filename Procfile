web: cd /app && python manage.py migrate --noinput && gunicorn lamlibaas_api.wsgi --bind 0.0.0.0:$PORT --workers 2 --timeout 120 --chdir /app
