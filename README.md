# Блогикум — финальная доработка

Финальная версия учебного проекта на Django: регистрация и профили пользователей, публикации с изображениями, комментарии, пагинация, страницы ошибок, статические страницы и файловая отправка писем для сброса пароля.

Для проверки проекта используйте Python 3.12, как указано в требованиях Яндекс Практикума.

## Локальный запуск в Windows PowerShell

Команды выполняются из корневой папки репозитория `django-sprint4`:

```powershell
py -3.12 --version
py -3.12 -m venv venv
.\venv\Scripts\Activate.ps1
python -m pip install -r requirements.txt
cd blogicum
python manage.py migrate
python manage.py loaddata ..\db.json
python manage.py createsuperuser
python manage.py runserver
```

Сайт будет доступен по адресу `http://127.0.0.1:8000/`, панель управления — `http://127.0.0.1:8000/admin/`.

Загруженные изображения сохраняются в `blogicum/media/`. Письма сброса пароля создаются в `blogicum/sent_emails/`; эта папка исключена из Git.

## Основные адреса

- `/` — лента публикаций;
- `/category/<slug>/` — публикации категории;
- `/posts/<post_id>/` — отдельная публикация и комментарии;
- `/posts/create/` — создание публикации для авторизованного пользователя;
- `/profile/<username>/` — профиль и публикации пользователя;
- `/auth/login/` и `/auth/registration/` — вход и регистрация;
- `/pages/about/` и `/pages/rules/` — информационные страницы.
