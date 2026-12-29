---
date: '2025-08-10'
tags:
- django
- python
- database
- orm
title: Connecting Views to the Database using the ORM

---

# Connecting Views to the Database using the ORM

Now we replace fixed Python lists with data from the database. The view reads data using the ORM and passes it to a template.

```text
Browser → URL → View → Model → Database
Browser ← Template ← View
```

## 1. Showing All Courses

`course/views.py`:

```python
from django.shortcuts import render
from .models import Course

def show_courses(request):
    courses = Course.objects.all()
    return render(request, "course.html", {"data": courses})
```

`course.html`:

```html
{% for course in data %}
    <h3><a href="{% url 'course_detail' course.course_id %}">{{ course.name }}</a></h3>
    <p>{{ course.mode }}</p>
{% empty %}
    <p>No courses available.</p>
{% endfor %}
```

## 2. Showing a Single Course

```python
from django.http import HttpResponse

def show_course_info(request, course_id):
    course = Course.objects.filter(course_id__iexact=course_id).first()

    if course is None:
        return HttpResponse("Course not found.", status=404)

    return render(request, "dynamic_course.html", {"course": course})
```

`iexact` matches the text without caring about upper or lower case.

`dynamic_course.html`:

```html
<h1>{{ course.name }}</h1>
<p>{{ course.description }}</p>
```

## 3. Adding the Routes

```python
path('courses/', views.show_courses, name='courses'),
path('course/<str:course_id>/', views.show_course_info, name='course_detail'),
```

## 4. Filtering, Searching and Ordering

```python
Course.objects.filter(mode="Online")
Course.objects.filter(name__icontains="python")
Course.objects.exclude(mode="Online")
Course.objects.order_by("name")
Course.objects.order_by("-id")[:3]
```

| Lookup | Meaning |
| --- | --- |
| `__iexact` | Equal, ignoring case |
| `__icontains` | Contains, ignoring case |
| `__gt` / `__lt` | Greater than / less than |
| `__in` | Present in a given list |

## 5. Practical Assignment

1. Show all courses from the database.
2. Create a detail page for each course.
3. Show only online courses.
4. Show the three most recently added courses.
