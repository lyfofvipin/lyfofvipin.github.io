---
date: '2025-07-05'
tags:
- django
- python
- web-development
- templates
title: Passing Data to Templates with Context

---

# Passing Data to Templates with Context

A **context** is a dictionary that carries data from a view to a template.

The dictionary keys become variable names in the template.

## 1. Basic Example

`views.py`:

```python
from django.shortcuts import render

def home(request):
    context = {"name": "Django", "mode": "Online"}
    return render(request, "home.html", context)
```

`home.html`:

```html
<h1>Welcome to {{ name }}</h1>
<p>Mode: {{ mode }}</p>
```

Here, `{{ }}` displays the value of a variable.

## 2. Passing a List

```python
courses = [
    {"id": "CP001", "name": "Agentic AI Developer"},
    {"id": "CP003", "name": "DevOps"},
]

def show_courses(request):
    return render(request, "course.html", {"data": courses})
```

In the template, we can access items using a dot:

```html
<p>{{ data.0.name }}</p>
<p>{{ data.1.id }}</p>
```

In templates, we write `data.0.name`, not `data[0]["name"]`.

## 3. Passing a Dictionary Directly

If our data is already a dictionary, we can pass it as the context.

```python
def show_first_course(request):
    return render(request, "dynamic_course.html", courses[0])
```

```html
<h1>{{ name }}</h1>
<p>{{ id }}</p>
```

## 4. Context with a Dynamic Route

```python
# urls.py
path('course/<str:course_id>/', views.show_course_info),
```

```python
# views.py
from django.http import HttpResponse

def show_course_info(request, course_id):
    for course in courses:
        if course["id"].lower() == course_id.lower():
            return render(request, "dynamic_course.html", course)

    return HttpResponse("Course not found.", status=404)
```

## 5. Important Points

- The context must be a dictionary. A list must be placed inside one, as in `{"data": courses}`.
- A missing variable does not cause an error by default. It shows as empty.
- Django escapes variables automatically, which helps protect against XSS.

## 6. Practical Assignment

1. Pass your name and city to a template.
2. Pass a list of courses and show the first one.
3. Create a dynamic page for each course.
4. Use a wrong variable name and observe the output.
