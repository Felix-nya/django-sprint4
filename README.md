# Блогикум

Учебный проект на Django: публикации, категории, профили пользователей и комментарии.

## Запуск

```powershell
py -3.12 -m venv venv
.\venv\Scripts\Activate.ps1
python -m pip install -r requirements.txt
cd blogicum
python manage.py migrate
python manage.py loaddata ..\db.json
python manage.py runserver
```