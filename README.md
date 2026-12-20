# medignore-heroku

[medignore](https://github.com/hsyun89/medignore)(처방전 OCR로 약 주의사항 찾기)를 Heroku에 올리려고 따로 만든 배포본입니다(2019.11).
기능과 코드 설명은 medignore 리포에 있고, 여기에는 배포에 필요한 것만 더했습니다.

## medignore와 다른 점

| 파일 | 바꾼 것 |
|---|---|
| `Procfile` | `gunicorn hackathon.wsgi`로 서버 실행 |
| `requirements.txt` | gunicorn, django-heroku, whitenoise(정적 파일), dj-database-url·psycopg2(Heroku Postgres), opencv-python(이미지 축소) |
| `Aptfile` | OpenCV가 쓰는 시스템 라이브러리(libsm6 등). Heroku apt 빌드팩으로 설치 |
| `hackathon/settings.py` | `SECRET_KEY`, `DEBUG`를 환경 변수에서 읽고, 맨 끝에서 `django_heroku.settings(locals())` 호출 |
| `runtime.txt` | `python-3.7.4` |

폴더 구조도 Heroku에 맞춰 Django 프로젝트(`manage.py`)를 리포 최상위에 두었습니다.
`media/medignore/a.PNG`는 OCR 시험에 쓴 처방전 일부 이미지입니다.

## 배포하려면

```bash
heroku create {앱 이름}
heroku buildpacks:add --index 1 heroku-community/apt
heroku buildpacks:add heroku/python
heroku config:set SECRET_KEY=아무_긴_문자열 DEBUG=False KAKAO_KEY=카카오_REST_API_키
git push heroku master
```

주의: `settings.py`의 `DEBUG = config('DEBUG')`는 값을 문자열로 읽어서, `DEBUG=False`로 두어도 `"False"`라는 문자열이 참으로 취급되어 디버그 모드가 켜집니다. 실제로 끄려면 `config('DEBUG', cast=bool)`로 바꿔야 합니다.
