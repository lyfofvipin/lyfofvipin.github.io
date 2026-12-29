---
date: '2025-08-20'
tags:
- django
- python
- web-development
- error-handling
title: Raising 404 Errors with get_object_or_404

---

# Raising 404 Errors with get_object_or_404

A **404 error** means the requested page or item was not found.

Suppose a user visits `/course/XYZ/`, but no such course exists. We should show a 404 page instead of letting the application crash.

## 1. The Problem

```python
course = Course.objects.get(course_id="XYZ")
```

If nothing matches, `get()` raises `Course.DoesNotExist`. If we don't handle it, the user gets a server error (500).

## 2. Handling it Manually

```python
from django.http import Http404
from django.shortcuts import render
from .models import Course

def show_course_info(request, course_id):
    try:
        course = Course.objects.get(course_id=course_id)
    except Course.DoesNotExist:
        raise Http404("Course not found")

    return render(request, "dynamic_course.html", {"course": course})
```

## 3. Using get_object_or_404

Django gives us a shorter way.

```python
from django.shortcuts import render, get_object_or_404
from .models import Course

def show_course_info(request, course_id):
    course = get_object_or_404(Course, course_id=course_id)
    return render(request, "dynamic_course.html", {"course": course})
```

It returns the object if it exists, otherwise it raises a 404 error.

Note: If more than one row matches, it raises `MultipleObjectsReturned`. So we search using a unique field.

## 4. get_list_or_404

```python
from django.shortcuts import get_list_or_404

courses = get_list_or_404(Course, mode="Online")
```

It raises a 404 error if the list is empty.

## 5. Creating a Custom 404 Page

Create `templates/404.html`:

```html
<h1>Page Not Found</h1>
<a href="/">Go to Home</a>
```

The custom page is shown only when `DEBUG` is off:

```python
DEBUG = False
ALLOWED_HOSTS = ['127.0.0.1', 'localhost']

# inside TEMPLATES
'DIRS': [BASE_DIR / 'templates'],
```

With `DEBUG = True`, Django shows its technical error page. Never keep `DEBUG = True` on a live website.

## 6. Practical Assignment

1. Use `get_object_or_404` in the course detail page.
2. Visit a course ID that does not exist.
3. Create a custom `404.html` page.
4. Test it with `DEBUG = False`.
