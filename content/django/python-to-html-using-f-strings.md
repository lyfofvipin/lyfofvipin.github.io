---
date: '2025-06-25'
tags:
- django
- python
- web-development
- html
title: Sending Data from Python to HTML using F-Strings

---

# Sending Data from Python to HTML using F-Strings

An **f-string** lets us put Python values inside a string using `{}`. Since HTML can be written as a string, we can use f-strings to create a page with our Python data.

## 1. A Simple Example

```python
from django.http import HttpResponse

def home(request):
    name = "Django"
    return HttpResponse(f"<h1>Welcome to {name}</h1>")
```

The browser shows **Welcome to Django** as a heading.

## 2. Using a Multi-line F-String

For bigger HTML, we use triple quotes.

```python
def course(request):
    name = "DevOps"
    mode = "Online"

    html = f"""
    <h1>{name}</h1>
    <p>Mode: {mode}</p>
    """
    return HttpResponse(html)
```

## 3. Showing a List

```python
def course_list(request):
    courses = ["Agentic AI Developer", "Full Stack With Python", "DevOps"]

    items = ""
    for course in courses:
        items += f"<li>{course}</li>"

    return HttpResponse(f"<h1>Our Courses</h1><ul>{items}</ul>")
```

## 4. Using F-Strings with a Dynamic Route

```python
# urls.py
path('course/<str:course_id>/', views.show_course, name='show_course'),
```

```python
# views.py
from django.http import HttpResponse
from django.utils.html import escape

courses = {"CP001": "Agentic AI Developer", "CP003": "DevOps"}

def show_course(request, course_id):
    name = courses.get(course_id.upper())

    if name:
        return HttpResponse(f"<h1>{name}</h1>")

    return HttpResponse(f"{escape(course_id)} not found.", status=404)
```

Here, `escape()` stops user input from being treated as HTML. This protects us from XSS attacks.

## 5. Writing CSS inside an F-String

CSS also uses curly braces, so we must double them.

```python
color = "blue"
html = f"<style>h1 {{ color: {color}; }}</style>"
```

## 6. Limitations of F-Strings

- HTML and Python get mixed together.
- Large pages become difficult to read and maintain.
- We must escape user data ourselves.

For full pages, Django **templates** are the better choice. F-strings are useful for learning and for very small responses.

## 7. Practical Assignment

1. Show your name in a heading using an f-string.
2. Display a list of five courses.
3. Create a dynamic route that shows the details of one course.
4. Show a "not found" message for a wrong course ID.
