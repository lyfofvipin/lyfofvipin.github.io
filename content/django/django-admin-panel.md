---
date: '2025-08-15'
tags:
- django
- python
- admin
- database
title: Understanding the Django Admin Panel

---

# Understanding the Django Admin Panel

Django comes with a ready-made **admin panel**. It lets us add, view, edit and delete data from the browser, without writing those pages ourselves.

## 1. Creating a Superuser

First apply the migrations, then create an admin user:

```bash
python manage.py migrate
python manage.py createsuperuser
```

It asks for a username, email and password. The password is not visible while typing.

## 2. Logging In

```bash
python manage.py runserver
```

Open `http://127.0.0.1:8000/admin/` and log in.

## 3. Registering a Model

Our models appear in the panel only after we register them.

`course/admin.py`:

```python
from django.contrib import admin
from .models import Course

admin.site.register(Course)
```

## 4. Customising the List Page

```python
from django.contrib import admin
from .models import Course

@admin.register(Course)
class CourseAdmin(admin.ModelAdmin):
    list_display = ("course_id", "name", "mode")
    search_fields = ("course_id", "name")
    list_filter = ("mode",)
    ordering = ("course_id",)
```

| Option | Purpose |
| --- | --- |
| `list_display` | Columns shown in the list |
| `search_fields` | Adds a search box |
| `list_filter` | Adds filters |
| `ordering` | Sets the sort order |

Use either `admin.site.register()` or `@admin.register()` for a model, not both.

## 5. Changing the Headings

```python
admin.site.site_header = "My Site Administration"
admin.site.site_title = "My Site Admin"
```

## 6. Users and Permissions

The admin panel also manages users and groups.

| Status | Meaning |
| --- | --- |
| Staff | Can log in to the admin panel |
| Superuser | Has all permissions |

Use a strong password, especially on a live website.

## 7. Practical Assignment

1. Create a superuser.
2. Register the `Course` model.
3. Add three courses from the admin panel.
4. Add a search box and a filter.
