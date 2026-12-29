---
date: '2025-06-30'
tags:
- django
- python
- web-development
- templates
title: Templates and Render in Django

---

# Templates and Render in Django

A **template** is an HTML file that Django sends to the browser. It keeps our HTML separate from our Python code.

## 1. Creating the templates Folder

Create a folder named `templates` inside the app.

```text
basics/
├── templates/
│   ├── home.html
│   └── about.html
└── views.py
```

The folder name must be `templates`.

## 2. Registering the App

Django looks inside an app's `templates` folder only if the app is in `INSTALLED_APPS`.

```python
INSTALLED_APPS = [
    # default apps
    'basics',
]
```

In `settings.py`, `APP_DIRS` must also be `True`. A new project has this by default.

## 3. Creating a Template

`basics/templates/home.html`:

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <title>Home</title>
</head>
<body>
    <h1>Welcome to the Home Page</h1>
</body>
</html>
```

## 4. Using the render Function

`basics/views.py`:

```python
from django.shortcuts import render

def home(request):
    return render(request, "home.html")

def about(request):
    return render(request, "about.html")
```

`render()` loads the template, processes it and returns an `HttpResponse`.

## 5. Adding the Routes

`urls.py` of the project:

```python
from django.urls import path
from basics import views

urlpatterns = [
    path('', views.home, name='home'),
    path('about/', views.about, name='about'),
]
```

## 6. Using a Common templates Folder

We can also keep one `templates` folder next to `manage.py`. Then we tell Django about it in `settings.py`:

```python
'DIRS': [BASE_DIR / 'templates'],
```

## 7. The TemplateDoesNotExist Error

If we see this error, check:

- The spelling of the file name.
- The folder is named `templates`.
- The app is added to `INSTALLED_APPS`.
- `DIRS` is set, if we use a common folder.

Note: If two apps have a template with the same name, Django uses the first one it finds. To avoid this, we can use `templates/basics/home.html` and render `"basics/home.html"`.

## 8. Practical Assignment

1. Create a `templates` folder in your app.
2. Create Home, About and Contact pages.
3. Render each page using `render()`.
4. Use a wrong template name and read the error.
