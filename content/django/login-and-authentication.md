---
date: '2025-09-19'
tags:
- django
- python
- authentication
- security
title: Login and Authentication in Django

---

# Login and Authentication in Django

Most websites need to know who is using them. Django has a built-in system for this, so we don't have to write password handling ourselves.

Two terms are important:

- **Authentication** checks *who you are*, for example with a username and password.
- **Authorization** checks *what you are allowed to do*, for example whether you can delete a course.

## 1. How Login Works

HTTP does not remember earlier requests. Django uses a **session** to remember a logged-in user. After login, the browser receives a cookie with a session ID and sends it with later requests. Django uses it to set `request.user`.

Passwords are not stored as plain text. Django stores a **hash**, which is a one-way transformation of the password.

## 2. Setup

A new project already includes `django.contrib.auth` and the session and authentication middleware. We only need the tables:

```bash
python manage.py migrate
```

## 3. Registration

Django's `UserCreationForm` asks for a username and the password twice, and validates them.

`basics/views.py`:

```python
from django.contrib.auth import login
from django.contrib.auth.forms import UserCreationForm
from django.shortcuts import render, redirect

def register(request):
    form = UserCreationForm(request.POST or None)

    if request.method == "POST" and form.is_valid():
        user = form.save()
        login(request, user)
        return redirect("profile")

    return render(request, "register.html", {"form": form})
```

`register.html`:

```html
<h1>Register</h1>
<form method="post">
    {% csrf_token %}
    {{ form.as_p }}
    <button type="submit">Create Account</button>
</form>
```

## 4. Login and Logout

Django provides ready-made class-based views for both. `LoginView` checks the username and password and starts the session. `LogoutView` ends it.

`urls.py`:

```python
from django.contrib.auth import views as auth_views
from django.urls import path
from basics import views

urlpatterns = [
    path('register/', views.register, name='register'),
    path('login/', auth_views.LoginView.as_view(), name='login'),
    path('logout/', auth_views.LogoutView.as_view(), name='logout'),
    path('profile/', views.profile, name='profile'),
]
```

`LoginView` looks for `registration/login.html` inside a `templates` folder:

```html
<h1>Login</h1>
<form method="post">
    {% csrf_token %}
    {{ form.as_p }}
    <button type="submit">Login</button>
</form>
```

In `settings.py`:

```python
LOGIN_REDIRECT_URL = 'profile'
LOGOUT_REDIRECT_URL = 'login'
```

Since Django 5.0, `LogoutView` accepts only POST, so we use a form instead of a link.

## 5. Protecting a Page

The `login_required` decorator sends visitors who are not logged in to the login page.

```python
from django.contrib.auth.decorators import login_required

@login_required
def profile(request):
    return render(request, "profile.html")
```

`profile.html`:

```html
<h1>Welcome, {{ user.username }}</h1>

<form method="post" action="{% url 'logout' %}">
    {% csrf_token %}
    <button type="submit">Logout</button>
</form>
```

For class-based views, we use `LoginRequiredMixin` and write it first:

```python
from django.contrib.auth.mixins import LoginRequiredMixin

class CourseCreateView(LoginRequiredMixin, CreateView):
    ...
```

## 6. Permissions

Logging in does not mean a user may do everything. Django creates add, change, delete and view permissions for each model.

```python
from django.contrib.auth.decorators import permission_required

@permission_required("course.delete_course", raise_exception=True)
def delete_course(request, course_id):
    ...
```

## 7. Practical Assignment

1. Create registration, login and logout pages.
2. Protect the profile page.
3. Show different links to logged-in users with `{% if user.is_authenticated %}`.
4. Allow only permitted users to delete a course.
