# medignore-heroku

A separate copy of [medignore](https://github.com/hsyun89/medignore) (drug warnings from prescription OCR) made for deploying to Heroku (2019.11).
Features and code are explained in the medignore repo; this one only adds what deployment needs.

## Differences from medignore

| File | Change |
|---|---|
| `Procfile` | Runs the server with `gunicorn hackathon.wsgi` |
| `requirements.txt` | gunicorn, django-heroku, whitenoise (static files), dj-database-url and psycopg2 (Heroku Postgres), opencv-python (image downscaling) |
| `Aptfile` | System libraries OpenCV needs (libsm6 and others), installed with the Heroku apt buildpack |
| `hackathon/settings.py` | Reads `SECRET_KEY` and `DEBUG` from environment variables and calls `django_heroku.settings(locals())` at the end |
| `runtime.txt` | `python-3.7.4` |

The folder layout also follows Heroku's expectations, with the Django project (`manage.py`) at the top of the repo.
`media/medignore/a.PNG` is part of a prescription image used to test the OCR.

## Deploying

```bash
heroku create {app name}
heroku buildpacks:add --index 1 heroku-community/apt
heroku buildpacks:add heroku/python
heroku config:set SECRET_KEY=any_long_string DEBUG=False KAKAO_KEY=your_Kakao_REST_API_key
git push heroku master
```

Caution: `DEBUG = config('DEBUG')` in `settings.py` reads the value as a string, so even with `DEBUG=False` the string `"False"` is truthy and debug mode stays on. To really turn it off, change it to `config('DEBUG', cast=bool)`.
