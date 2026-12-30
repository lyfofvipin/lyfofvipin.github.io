---
date: '2025-09-14'
tags:
- django
- python
- css
- javascript
title: Using CSS and JavaScript with Django

---

# Using CSS and JavaScript with Django

CSS, JavaScript and images are called **static files** in Django. We use CSS for styling and JavaScript for interactivity.

## 1. Folder Structure

```text
course/
└── static/
    └── course/
        ├── style.css
        ├── script.js
        └── logo.png
```

The extra `course` folder avoids clashes between files with the same name in different apps.

## 2. Settings

A new project already has:

```python
INSTALLED_APPS = [
    'django.contrib.staticfiles',
    # other apps, including 'course'
]

STATIC_URL = 'static/'
```

For a common `static` folder next to `manage.py`, add:

```python
STATICFILES_DIRS = [BASE_DIR / 'static']
```

## 3. Writing CSS and JavaScript

`style.css`:

```css
h1 {
    color: darkblue;
}
```

`script.js`:

```javascript
const button = document.getElementById("greet");

button.addEventListener("click", () => {
    alert("Welcome to Django!");
});
```

## 4. Linking Them in a Template

```html
{% load static %}
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <link rel="stylesheet" href="{% static 'course/style.css' %}">
</head>
<body>
    <img src="{% static 'course/logo.png' %}" alt="Logo">
    <h1>Our Courses</h1>
    <button id="greet">Greet</button>

    <script src="{% static 'course/script.js' %}"></script>
</body>
</html>
```

Add `{% load static %}` in every template that uses `{% static %}`, even if it extends a base template.

## 5. Passing Data to JavaScript

Use the `json_script` filter to pass data safely.

```html
{{ course_names|json_script:"course-data" }}

<script>
    const names = JSON.parse(document.getElementById("course-data").textContent);
    console.log(names);
</script>
```

Here, `course_names` is a list sent from the view.

## 6. Static Files in Production

```python
STATIC_ROOT = BASE_DIR / 'staticfiles'
```

```bash
python manage.py collectstatic
```

This copies all static files into one folder, which a web server or a tool such as WhiteNoise can serve. With `DEBUG = False`, `runserver` does not serve static files by default.

## 7. Practical Assignment

1. Add a CSS file and style your header.
2. Show a logo on the page.
3. Add a button that shows a message.
4. Link the CSS in `base.html` so every page uses it.
