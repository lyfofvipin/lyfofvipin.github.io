---
date: '2025-06-15'
tags:
- django
- python
- web-development
- routing
title: Basic Routes in Django

---

# Basic Routes in Django

A **route** connects a URL to the code that should run when someone visits it.

For example, `/about/` can show the About page and `/contact/` can show the Contact page.

In Django, we need two things:

- **View:** A function that receives a request and returns a response.
- **URL pattern:** A path that points to that view.

## 1. Creating a View

Open `blog/views.py`:

```python
from django.http import HttpResponse

def home(request):
    return HttpResponse("Welcome to the Home Page")

def about(request):
    return HttpResponse("This is the About Page")
```

Here:

- `request` holds information about the incoming request.
- `HttpResponse` sends content back to the browser.

## 2. Creating URLs for the App

Create a new file, `blog/urls.py`:

```python
from django.urls import path
from . import views

urlpatterns = [
    path('', views.home, name='home'),
    path('about/', views.about, name='about'),
]
```

The `path()` function takes:

| Argument | Purpose |
| --- | --- |
| `'about/'` | The URL path |
| `views.about` | The view to run |
| `name='about'` | A name to refer to this route |

## 3. Connecting App URLs to the Project

Open `mysite/urls.py`:

```python
from django.contrib import admin
from django.urls import path, include

urlpatterns = [
    path('admin/', admin.site.urls),
    path('', include('blog.urls')),
]
```

`include()` tells Django to look inside `blog/urls.py` for more routes.

## 4. Running the Server

```bash
python manage.py runserver
```

| URL | Output |
| --- | --- |
| `http://127.0.0.1:8000/` | Welcome to the Home Page |
| `http://127.0.0.1:8000/about/` | This is the About Page |

## 5. Adding a Prefix

We can give all routes of an app a common prefix:

```python
path('blog/', include('blog.urls')),
```

Now the About page is available at `/blog/about/`.

## 6. Important Points

- Do not start a path with `/`. Write `'about/'`, not `'/about/'`.
- Django checks the patterns from top to bottom and uses the first match.
- If no pattern matches, we get a 404 error.

## 7. Practical Assignment

1. Create a Home and an About route.
2. Add a Contact route at `/contact/`.
3. Add the `blog/` prefix and test the URLs again.
4. Visit a URL that does not exist and observe the result.
