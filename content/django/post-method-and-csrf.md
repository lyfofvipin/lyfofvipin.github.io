---
date: '2025-09-04'
tags:
- django
- python
- forms
- security
title: POST Method and CSRF Protection in Django

---

# POST Method and CSRF Protection in Django

The **POST** method sends data in the body of the request. We use it to create or change data, such as in login and registration forms.

## 1. Creating a POST Form

`add_course.html`:

```html
<form method="post">
    {% csrf_token %}
    <input type="text" name="course_id" placeholder="Course ID" required>
    <input type="text" name="name" placeholder="Course name" required>
    <button type="submit">Add Course</button>
</form>

<p>{{ error }}</p>
```

## 2. Handling it in the View

```python
from django.shortcuts import render, redirect
from .models import Course

def add_course(request):
    error = ""

    if request.method == "POST":
        course_id = request.POST.get("course_id", "").strip()
        name = request.POST.get("name", "").strip()

        if not course_id or not name:
            error = "All fields are required."
        elif Course.objects.filter(course_id=course_id).exists():
            error = "This course ID already exists."
        else:
            Course.objects.create(course_id=course_id, name=name)
            return redirect("courses")

    return render(request, "add_course.html", {"error": error})
```

```python
path('add-course/', views.add_course, name='add_course'),
```

## 3. Why Redirect after POST?

If we show a page directly after saving, refreshing it may submit the form again. Redirecting prevents this.

## 4. What is CSRF?

**CSRF** stands for Cross-Site Request Forgery. In this attack, another website tricks a logged-in user's browser into sending a request to our website.

## 5. How Django Protects Us

`{% csrf_token %}` adds a hidden token to the form. When the form is submitted, Django verifies it. If the token is missing or wrong, we get **403 Forbidden**.

Avoid turning this protection off with `@csrf_exempt` for normal forms.

## 6. GET vs POST

| GET | POST |
| --- | --- |
| Data is in the URL | Data is in the request body |
| Used to read data | Used to create or change data |
| Can be bookmarked | Not normally bookmarked |
| No CSRF token needed | CSRF token needed |

POST does not encrypt data. We need **HTTPS** for that.

## 7. Practical Assignment

1. Create a form to add a course.
2. Remove `{% csrf_token %}` and observe the error.
3. Redirect to the course list after saving.
4. In a real project, allow only logged-in staff to add courses.
