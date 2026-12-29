---
date: '2025-06-20'
tags:
- django
- python
- web-development
- routing
title: Dynamic Routes in Django

---

# Dynamic Routes in Django

A **dynamic route** has a part of the URL that can change.

Suppose our blog has 100 posts. We don't want to create 100 routes like `/post/1/`, `/post/2/` and so on. We create one dynamic route that handles all of them.

## 1. Creating a Dynamic Route

In `blog/urls.py`:

```python
from django.urls import path
from . import views

urlpatterns = [
    path('post/<int:post_id>/', views.post_detail, name='post_detail'),
]
```

In `blog/views.py`:

```python
from django.http import HttpResponse

def post_detail(request, post_id):
    return HttpResponse(f"You are reading post number {post_id}")
```

Here:

- `<int:post_id>` captures a number from the URL.
- `int` is the path converter.
- `post_id` is the variable name, and the view must use the same name as its parameter.

Visiting `/post/5/` shows `You are reading post number 5`.

## 2. Path Converters

| Converter | Matches | Example |
| --- | --- | --- |
| `str` | Any non-empty text without `/` (default) | `django` |
| `int` | Zero or a positive whole number | `25` |
| `slug` | Letters, numbers, hyphens and underscores | `my-first-post` |
| `uuid` | A formatted UUID | `075194d3-6885-417e-a8a8-6c931e272f00` |
| `path` | Any non-empty text, including `/` | `docs/django/intro` |

## 3. Using a String and a Slug

```python
path('user/<str:username>/', views.profile, name='profile'),
path('article/<slug:slug>/', views.article, name='article'),
```

```python
def profile(request, username):
    return HttpResponse(f"Profile of {username}")

def article(request, slug):
    return HttpResponse(f"Article: {slug}")
```

Note: When returning user input inside HTML, we should escape it to prevent XSS attacks. We can use `escape()` from `django.utils.html`. Django templates do this automatically.

## 4. Multiple Values in One URL

```python
path('post/<int:year>/<slug:slug>/', views.archive, name='archive'),
```

```python
def archive(request, year, slug):
    return HttpResponse(f"Year: {year}, Post: {slug}")
```

## 5. What Happens with a Wrong Value?

For the route `post/<int:post_id>/`, visiting `/post/abc/` gives a **404 error** because `abc` is not a number.

## 6. Practical Assignment

1. Create a route that shows a post by its ID.
2. Create a route that greets a user by name, escaping the name.
3. Create a route that takes two numbers and shows their sum.
4. Try entering text where a number is expected.
