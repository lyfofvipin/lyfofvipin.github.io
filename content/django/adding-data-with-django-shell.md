---
date: '2025-08-04'
tags:
- django
- python
- database
- orm
title: Adding Data Manually using the Django Shell

---

# Adding Data Manually using the Django Shell

The **Django shell** is a Python shell with our project already loaded. We can use it to work with the database directly.

## 1. Opening the Shell

```bash
python manage.py shell
```

Import the model:

```python
from course.models import Course
```

## 2. Creating Data using save()

```python
c = Course(course_id="CP001", name="Agentic AI Developer")
c.save()
```

The row is written to the database only when we call `save()`.

## 3. Creating Data using create()

```python
Course.objects.create(course_id="CP003", name="DevOps", mode="Online")
```

`create()` builds and saves the object in one step.

## 4. Adding Many Rows

```python
Course.objects.bulk_create([
    Course(course_id="CP004", name="Full Stack With MERN Stack"),
    Course(course_id="CP005", name="Automation Testing Engineer"),
])
```

## 5. Reading Data

```python
Course.objects.all()
Course.objects.get(course_id="CP001")
Course.objects.filter(mode="Online")
Course.objects.count()
```

- `get()` returns exactly one object. It raises an error if none or more than one is found.
- `filter()` returns a QuerySet, which can be empty.

## 6. Updating Data

```python
c = Course.objects.get(course_id="CP003")
c.name = "DevOps Engineering"
c.save()
```

## 7. Deleting Data

```python
c = Course.objects.get(course_id="CP005")
c.delete()
```

Deletion is permanent, so check the object before deleting it.

## 8. Exiting the Shell

```python
exit()
```

## 9. Practical Assignment

1. Add five courses using the shell.
2. Fetch one course by its ID.
3. Update the name of a course.
4. Delete a course and check the count.
5. Try adding two courses with the same `course_id`.
