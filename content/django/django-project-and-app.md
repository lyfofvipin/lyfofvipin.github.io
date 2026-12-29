---
date: '2025-06-10'
tags:
- django
- python
- web-development
- backend
title: Django Project and App

---

# Django Project and App

In Django, our work is organised into a **project** and one or more **apps**.

## 1. Creating a Project

With Django installed and the virtual environment active, run:

```bash
django-admin startproject mysite
cd mysite
```

Here, `mysite` is the name of our project.

To run the development server:

```bash
python manage.py runserver
```

Now open `http://127.0.0.1:8000/` in the browser.

## 2. Creating an App

Run this inside the folder that contains `manage.py`:

```bash
python manage.py startapp blog
```

Here, `blog` is the name of our app.

To tell Django about the app, add it to `INSTALLED_APPS` in `settings.py`:

```python
INSTALLED_APPS = [
    # default apps
    'blog',
]
```

Keep the default apps in the list and add `'blog'` at the end.

## 3. Difference Between a Project and an App

| Project | App |
| --- | --- |
| The complete website | One feature or module of the website |
| Holds the overall configuration | Holds the logic for its feature |
| Can contain many apps | Can be reused in other projects |
| Created using `startproject` | Created using `startapp` |

For example, a college website is a **project**. Admissions, results and library can be separate **apps**.

## 4. Folder Structure

```text
mysite/
├── manage.py
├── mysite/
│   ├── __init__.py
│   ├── settings.py
│   ├── urls.py
│   ├── asgi.py
│   └── wsgi.py
└── blog/
    ├── migrations/
    │   └── __init__.py
    ├── __init__.py
    ├── admin.py
    ├── apps.py
    ├── models.py
    ├── tests.py
    └── views.py
```

## 5. Project Files

| File | Purpose |
| --- | --- |
| `manage.py` | Runs commands such as `runserver`, `startapp` and `migrate` |
| `__init__.py` | Marks the folder as a Python package |
| `settings.py` | Settings such as installed apps, database and templates |
| `urls.py` | The main URL routes of the project |
| `asgi.py` | Entry point for ASGI servers (asynchronous) |
| `wsgi.py` | Entry point for WSGI servers (synchronous) |

## 6. App Files

| File | Purpose |
| --- | --- |
| `migrations/` | Stores the history of database changes |
| `__init__.py` | Marks the folder as a Python package |
| `admin.py` | Registers models in the admin panel |
| `apps.py` | Configuration of the app |
| `models.py` | Defines the structure of database tables |
| `tests.py` | Test cases for the app |
| `views.py` | Logic that receives requests and returns responses |

Note: `startapp` does not create a `urls.py` file or a `templates` folder. We create them ourselves when we need them.

## 7. Practical Assignment

1. Create a project named `mysite`.
2. Create an app named `blog`.
3. Add the app to `INSTALLED_APPS`.
4. Run the development server.
5. Explain the difference between a project and an app.