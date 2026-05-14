# LMS4

This Django project is now configured for deployment from GitHub.

## What is included

- `requirements.txt` with pinned dependencies
- `Procfile` for Heroku/Render-style deployment
- `Dockerfile` for container deployment
- `runtime.txt` for Python runtime selection
- Production-ready Django settings with WhiteNoise static handling

## Environment variables

Set these values in your hosting environment or `.env` file:

- `SECRET_KEY`
- `DEBUG` (`True` or `False`)
- `ALLOWED_HOSTS` (comma-separated, e.g. `example.com,localhost`)
- `DB_NAME`
- `DB_USER`
- `DB_PASSWORD`
- `DB_HOST`
- `DB_PORT`
- `HF_TOKEN`

If `DB_NAME` is not set, the app falls back to a local SQLite database.

## Local development

```bash
python -m pip install -r requirements.txt
python manage.py migrate
python manage.py runserver
```

## Deploy on Render

1. Create a new Web Service in Render.
2. Connect your GitHub repo: `Kiran-2605/LMS4`.
3. Set the build command:

   ```bash
   pip install -r requirements.txt
   ```

4. Set the start command:

   ```bash
   gunicorn core.wsgi
   ```

5. Add environment variables in Render's dashboard.

## Deploy with Docker

```bash
docker build -t lms4 .
docker run -p 8000:8000 \
  -e SECRET_KEY="your-secret-key" \
  -e DEBUG=False \
  -e ALLOWED_HOSTS="127.0.0.1,localhost" \
  lms4
```

## Notes

- `.env` is ignored in Git. Do not commit secrets.
- If you deploy to a platform with MySQL, configure the DB variables.
- For initial deployment, `python manage.py migrate` should run automatically on the host or manually before startup.
