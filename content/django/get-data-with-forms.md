---
date: '2025-08-30'
tags:
- django
- python
- web-development
- forms
title: Getting GET Data from HTML Forms in Django

---

# Getting GET Data from HTML Forms in Django

The **GET** method sends form data as part of the URL. It is commonly used for search and filtering.

```text
/search/?q=python&mode=Online
```

The part after `?` is called the **query string**.

## 1. Creating the HTML Form

`search.html`:

```html
<form method="get" action="{% url 'search' %}">
    <input type="text" name="q" value="{{ query }}" placeholder="Search courses">
    <button type="submit">Search</button>
</form>

{% for course in results %}
    <p>{{ course.name }}</p>
{% empty %}
    {% if query %}<p>No courses found.</p>{% endif %}
{% endfor %}
```

The `name` attribute of the input is the key we read in the view.

## 2. Reading the Data in the View

```python
from django.shortcuts import render
from .models import Course

def search(request):
    query = request.GET.get("q", "").strip()
    results = Course.objects.none()

    if query:
        results = Course.objects.filter(name__icontains=query)

    return render(request, "search.html", {"query": query, "results": results})
```

`request.GET.get("q", "")` returns an empty string if `q` is missing.

## 3. Adding the Route

```python
path('search/', views.search, name='search'),
```

## 4. Reading Multiple Values

For checkboxes that share a name:

```html
<input type="checkbox" name="mode" value="Online"> Online
<input type="checkbox" name="mode" value="Offline"> Offline
```

```python
modes = request.GET.getlist("mode")
```

## 5. When to Use GET

- For searching and filtering.
- When the URL should be shareable or bookmarkable.

Do not use GET for passwords or other private data, because it appears in the URL, browser history and server logs. Also, do not use GET to change data.

## 6. Practical Assignment

1. Create a course search form.
2. Observe how the URL changes after searching.
3. Add a filter for the course mode.
4. Show a message when nothing is found.
