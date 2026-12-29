---
date: '2025-07-25'
tags:
- django
- python
- web-development
- database
title: Defining Models and Registering the App

---

# Defining Models and Registering the App

So far, data can be written directly in Python lists. That data is fixed in the code. To store and change it, we use a database.

A **model** is a Python class that describes the data we want to store. Usually, one model is one database table.

## 1. Registering the App

Django finds our models only if the app is registered in `settings.py`.

```python
INSTALLED_APPS = [
    # default apps
    'course',
]
```

We can also write the full configuration class:

```python
'course.apps.CourseConfig',
```

## 2. Defining a Model

`course/models.py`:

```python
from django.db import models

class Course(models.Model):
    course_id = models.CharField(max_length=10, unique=True)
    name = models.CharField(max_length=100)
    description = models.TextField(blank=True)
    mode = models.CharField(max_length=20, default="Online")
    url = models.URLField(blank=True)

    def __str__(self):
        return self.name
```

- Every model inherits from `models.Model`.
- Each class attribute becomes a column.
- Django adds an `id` primary key automatically.
- `__str__` decides how an object is shown as text.

## 3. Common Field Types

| Field | Stores |
| --- | --- |
| `CharField` | Short text, usually with `max_length` |
| `TextField` | Long text |
| `IntegerField` | Whole numbers |
| `DecimalField` | Exact decimal numbers, such as prices |
| `BooleanField` | `True` or `False` |
| `DateTimeField` | Date and time |
| `EmailField` | Email address |
| `URLField` | Web address |
| `JSONField` | Lists and dictionaries |

## 4. Common Field Options

| Option | Purpose |
| --- | --- |
| `max_length` | Maximum number of characters |
| `default` | Value used when none is given |
| `unique` | No two rows can have the same value |
| `blank` | The field may be left empty in forms |
| `null` | The database may store `NULL` |

## 5. Relationships

One course can have many students:

```python
class Student(models.Model):
    name = models.CharField(max_length=100)
    course = models.ForeignKey(Course, on_delete=models.CASCADE)
```

`CASCADE` means that deleting a course also deletes its students.

Django also provides `ManyToManyField` and `OneToOneField`.

## 6. Important Point

Writing a model does not create the table by itself. The database changes are applied through **migrations**.

## 7. Practical Assignment

1. Register your app.
2. Create a `Course` model.
3. Create a `Question` model with a question, options and a correct answer.
4. Add a `__str__` method to each model.
