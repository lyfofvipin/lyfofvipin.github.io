---
date: '2025-09-29'
tags:
- django
- python
- messages
- pagination
title: Flash Messages and Pagination in Django

---

# Flash Messages and Pagination in Django

These two features make a website easier to use. Messages tell users what happened, and pagination keeps long lists manageable.

## 1. What are Flash Messages?

A **flash message** is a one-time notice, such as "Course added successfully". After saving a form we usually redirect, so the view cannot simply pass the text in its context. Django's messages framework keeps the message until it is shown, and then removes it.

A new project already includes `django.contrib.messages` and its middleware.

## 2. Adding a Message

```python
from django.contrib import messages
from django.shortcuts import redirect
from .models import Course

def delete_course(request, pk):
    if request.method == "POST":
        Course.objects.filter(pk=pk).delete()
        messages.success(request, "Course deleted successfully.")
    return redirect("courses")
```

In a real project, protect this view with a permission check.

| Function | Use |
| --- | --- |
| `messages.success()` | An action worked |
| `messages.info()` | General information |
| `messages.warning()` | Something needs attention |
| `messages.error()` | An action failed |

## 3. Showing Messages

We place this in `base.html`, so every page can show them.

```html
{% for message in messages %}
    <p class="{{ message.tags }}">{{ message }}</p>
{% endfor %}
```

`message.tags` gives names such as `success` or `error`, which we can style with CSS.

## 4. What is Pagination?

Imagine a website with 1,000 courses. Showing them all at once makes the page slow and hard to read. **Pagination** splits the records into smaller pages.

The page number usually comes from the query string, such as `?page=2`. Because it is in the URL, users can bookmark or share a page.

## 5. Using Paginator

`Paginator` takes the records and the number of items per page. `get_page()` safely handles bad input: a non-number gives the first page, and a number out of range gives the last page.

```python
from django.core.paginator import Paginator
from django.shortcuts import render

def show_courses(request):
    courses = Course.objects.order_by("name")
    paginator = Paginator(courses, 5)
    page_obj = paginator.get_page(request.GET.get("page"))
    return render(request, "course.html", {"page_obj": page_obj})
```

We order the records so that items don't shift unpredictably between pages.

## 6. Page Links in the Template

```html
{% for course in page_obj %}
    <h3>{{ course.name }}</h3>
{% endfor %}

{% if page_obj.has_previous %}
    <a href="?page={{ page_obj.previous_page_number }}">Previous</a>
{% endif %}

<span>Page {{ page_obj.number }} of {{ page_obj.paginator.num_pages }}</span>

{% if page_obj.has_next %}
    <a href="?page={{ page_obj.next_page_number }}">Next</a>
{% endif %}
```

If the page also has a search, keep the search term in these links.

## 7. Pagination in ListView

Class-based views have pagination built in.

```python
class CourseListView(ListView):
    model = Course
    ordering = ["name"]
    paginate_by = 5
    template_name = "course.html"
```

The template receives `page_obj` automatically. Unlike `get_page()`, an invalid page number here gives a 404 error.

## 8. Practical Assignment

1. Show a success message after adding a course.
2. Style success and error messages differently.
3. Show five courses per page.
4. Try `?page=abc` and `?page=100`.
