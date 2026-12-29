# Todo app in Django

A small todo list with a web page and a REST API, made with Django and Django REST Framework.

## Run it

```bash
git clone https://github.com/iabhinavrajput/todo_django.git
cd todo_django
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
python manage.py migrate
python manage.py createsuperuser
DJANGO_DEBUG=1 python manage.py runserver
```

- Todo list: http://127.0.0.1:8000/tasks/
- Admin: http://127.0.0.1:8000/admin/

## API

Every request needs a user. This lists the tasks (curl asks for the password):

```bash
curl -u <username> http://127.0.0.1:8000/api/task_list_get/
```

| Method | Path | What it does |
|---|---|---|
| GET | `/api/task_list_get/` | All tasks |
| GET | `/api/task_detail/<id>/` | One task |
| POST | `/api/task_create/` | Add a task: `{"title": "Buy milk"}` |
| PUT | `/api/task_update/<id>/` | Change a task |
| DELETE | `/api/task_delete/<id>/` | Delete a task |

## Settings

| Variable | Default | Use |
|---|---|---|
| `DJANGO_SECRET_KEY` | a new key at every start | Set your own on a server |
| `DJANGO_DEBUG` | off | `1` shows error details, for local use only |
| `DJANGO_ALLOWED_HOSTS` | `localhost,127.0.0.1` | Host names, separated by commas |

The web page has no login yet, so anyone who can open it can change the list. Run it on your own computer only.
