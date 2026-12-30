---
date: '2025-08-25'
tags:
- django
- python
- web-development
- forms
title: Understanding Forms in Django

---

# Understanding Forms in Django

A **form** collects input from users, such as in login, registration, search and contact pages.

Django has a forms system that can create the fields, check the input and show error messages.

## 1. Creating a Form Class

Create `basics/forms.py`:

```python
from django import forms

class ContactForm(forms.Form):
    name = forms.CharField(max_length=100)
    email = forms.EmailField()
    message = forms.CharField(widget=forms.Textarea)
```

## 2. Using the Form in a View

```python
from django.http import HttpResponse
from django.shortcuts import render
from .forms import ContactForm

def contact(request):
    if request.method == "POST":
        form = ContactForm(request.POST)
        if form.is_valid():
            name = form.cleaned_data["name"]
            return HttpResponse("Thank you for contacting us.")
    else:
        form = ContactForm()

    return render(request, "contact.html", {"form": form})
```

- `is_valid()` checks the submitted data.
- `cleaned_data` holds the validated values.
- An invalid form is shown again with its errors.

## 3. Showing the Form

`contact.html`:

```html
<form method="post">
    {% csrf_token %}
    {{ form.as_p }}
    <button type="submit">Send</button>
</form>
```

Django does not create the `<form>` tag or the button. We write them ourselves.

## 4. Adding Custom Validation

Add this method inside the form class:

```python
def clean_message(self):
    message = self.cleaned_data["message"]
    if len(message) < 10:
        raise forms.ValidationError("Message is too short.")
    return message
```

## 5. ModelForm

A `ModelForm` creates a form from a model.

```python
from django import forms
from course.models import Course

class CourseForm(forms.ModelForm):
    class Meta:
        model = Course
        fields = ["course_id", "name", "description", "mode"]
```

Calling `form.save()` after `is_valid()` stores the data in the database.

## 6. Different Ways to Show a Form

| Code | Output |
| --- | --- |
| `{{ form.as_p }}` | Fields inside paragraphs |
| `{{ form.as_table }}` | Fields as table rows (add the `<table>` tag yourself) |
| `{{ form.as_ul }}` | Fields as list items (add the `<ul>` tag yourself) |
| `{{ form.name }}` | Only the `name` field |

## 7. Using All Model Fields

```python
class Meta:
    model = Course
    fields = "__all__"
```

This includes every editable field. Listing the fields is safer, because a field added to the model later does not appear in the form by accident.

## 8. Practical Assignment

1. Create a contact form.
2. Show it on a page.
3. Add validation for the message.
4. Create a `ModelForm` for courses and save a new course.
