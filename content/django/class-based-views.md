---
date: '2025-09-09'
tags:
- django
- python
- web-development
- views
title: Understanding Class-Based Views in Django

---

# Understanding Class-Based Views in Django

A **view** receives a web request and returns a response. With a function, we write every step ourselves. Many pages repeat the same steps, such as fetching records, choosing a template and handling a form.

Django puts these common steps into ready-made classes. We **inherit** from a class and change only what is different for our page. This is called reuse through inheritance, and it follows the DRY principle: Don't Repeat Yourself.

A view can be a function or a class. **Class-based views (CBVs)** let us organise view code in classes and reuse it through inheritance.

## 1. A Basic Class-Based View

A URL pattern needs a function to call. `as_view()` creates that function from our class. For every request, it makes a new object of the class and calls `dispatch()`.

`dispatch()` checks the request type. A GET request goes to `get()` and a POST request goes to `post()`. If we have not written the matching method, Django returns **405 Method Not Allowed**. This avoids long `if request.method` checks.

```python
from django.views import View
from django.http import HttpResponse

class HomeView(View):
    def get(self, request):
        return HttpResponse("Welcome to the Home Page")
```

```python
path('', HomeView.as_view(), name='home'),
```

We must use `.as_view()` in the URL pattern.

Separate methods such as `get()` and `post()` handle different request types.

## 2. TemplateView

**Generic views** are ready-made class-based views for common tasks. `TemplateView` is the simplest one. It only renders a template, so it suits pages such as About or Help.

```python
from django.views.generic import TemplateView

class AboutView(TemplateView):
    template_name = "about.html"
```

## 3. ListView

Showing a list of records is a very common task. `ListView` runs the query, builds the context and renders the template for us.

Without `context_object_name`, the list is available as `object_list` and `course_list`. A clearer name makes the template easier to read.

```python
from django.views.generic import ListView
from .models import Course

class CourseListView(ListView):
    model = Course
    template_name = "course.html"
    context_object_name = "data"
```

It fetches all courses and passes them to the template as `data`.

## 4. DetailView

`DetailView` shows one record. It needs to know which record to fetch, so it takes a value from the URL, usually `pk` or a slug. Here, `slug_field` is the model field to search and `slug_url_kwarg` is the name used in the URL.

```python
from django.views.generic import DetailView

class CourseDetailView(DetailView):
    model = Course
    template_name = "dynamic_course.html"
    context_object_name = "course"
    slug_field = "course_id"
    slug_url_kwarg = "course_id"
```

```python
path('course/<str:course_id>/', CourseDetailView.as_view(), name='course_detail'),
```

If the course does not exist, it returns a 404 error.

## 5. CreateView

`CreateView` handles both steps of a form. On GET, it shows an empty form. On POST, it validates the data, saves a valid record and redirects to `success_url`. An invalid form is shown again with errors.

We use `reverse_lazy()` because the URLs may not be loaded yet when Python reads the class.

```python
from django.urls import reverse_lazy
from django.views.generic import CreateView

class CourseCreateView(CreateView):
    model = Course
    fields = ["course_id", "name", "description", "mode"]
    template_name = "course_form.html"
    success_url = reverse_lazy("courses")
```

The template needs `{% csrf_token %}`, `{{ form.as_p }}` and a submit button. Django also provides `UpdateView` and `DeleteView`.

## 6. UpdateView and DeleteView

Both views work on an existing record, so the URL must say which one. `UpdateView` shows the form already filled with the current values.

`DeleteView` shows a confirmation page on GET and deletes only on POST. This prevents a record from being removed just by opening a link.

```python
from django.urls import reverse_lazy
from django.views.generic import UpdateView, DeleteView

class CourseUpdateView(UpdateView):
    model = Course
    fields = ["name", "description", "mode"]
    template_name = "course_form.html"
    success_url = reverse_lazy("courses")

class CourseDeleteView(DeleteView):
    model = Course
    template_name = "course_delete.html"
    success_url = reverse_lazy("courses")
```

```python
path('course/<int:pk>/update/', CourseUpdateView.as_view(), name='course_update'),
path('course/<int:pk>/delete/', CourseDeleteView.as_view(), name='course_delete'),
```

`pk` is the primary key of the row.

`course_delete.html`:

```html
<form method="post">
    {% csrf_token %}
    <h3>Are you sure you want to delete {{ object.name }}?</h3>
    <button type="submit">Yes, Delete</button>
</form>
```

## 7. Adding Extra Context

The **context** is the data a template receives. `super().get_context_data()` returns what the parent class has already prepared. We add our values to it, so nothing is lost.

Use `get_context_data()` to send more data to the template.

```python
class HomeTemplateView(TemplateView):
    template_name = "home.html"

    def get_context_data(self, **kwargs):
        context = super().get_context_data(**kwargs)
        context["message"] = "Hello Django!"
        return context
```

```html
<p>{{ message }}</p>
```

## 8. RedirectView

`RedirectView` sends the user to another URL.

```python
from django.views.generic import RedirectView

path('home/', RedirectView.as_view(url='/')),
```

## 9. CRUD Overview

| Operation | View | Purpose |
| --- | --- | --- |
| Create | `CreateView` | Add a record |
| Read | `ListView`, `DetailView` | Show all records or one record |
| Update | `UpdateView` | Edit a record |
| Delete | `DeleteView` | Remove a record |

In a real project, allow only authorised users to create, update and delete records.

## 10. Function-Based vs Class-Based Views

Neither style is always better. Class-based views save code for standard tasks, but much of their work happens inside parent classes, so beginners may find the flow harder to follow. Function-based views show every step clearly.

| Function-Based | Class-Based |
| --- | --- |
| Simple and easy to read | Reusable through inheritance |
| Good for custom logic | Good for common tasks |
| More code for CRUD | Less code for CRUD |

## 11. Practical Assignment

1. Convert the Home view into a class.
2. Create a course list using `ListView`.
3. Create a detail page using `DetailView`.
4. Add courses using `CreateView`.
