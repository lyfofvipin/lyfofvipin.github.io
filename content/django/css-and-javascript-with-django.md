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

A web page usually has three layers. **HTML** gives the page its structure, such as headings, forms and buttons. **CSS** controls how it looks, such as colours, spacing and layout. **JavaScript** controls how it behaves, such as responding to a click or updating part of the page without reloading it.

Django runs Python on the **server**, while CSS and JavaScript run in the user's **browser**. Django's job is to deliver these files to the browser along with the HTML.

CSS, JavaScript and images are called **static files** in Django. We use CSS for styling and JavaScript for interactivity.

## 1. Folder Structure

A **static file** is sent to the browser as it is. Its content does not change for each request. A template is different, because Django fills in its variables before sending it.

We keep static files in a `static` folder so that Django knows where to find them. This also keeps our design and scripts separate from our HTML and Python code, which makes the project easier to maintain.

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

The `django.contrib.staticfiles` app manages static files. `STATIC_URL` is the beginning of the web address for these files. For example, `course/style.css` is served from `/static/course/style.css`.

`STATICFILES_DIRS` tells Django about extra folders to search, apart from the `static` folder inside each app.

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

CSS works with **selectors**. The selector `h1` picks every main heading, and the rules inside the braces are applied to it.

JavaScript works with the **DOM** (Document Object Model), which is the browser's representation of the page. In the example, we find the button by its `id` and then wait for a click **event**.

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

`{% load static %}` makes the `static` tag available in the template. The tag then builds the correct address of each file. We use it instead of typing the path ourselves, so our links keep working if `STATIC_URL` changes.

CSS is normally linked inside `<head>`, so the page is styled as it loads. Scripts are often placed at the end of `<body>`, so the elements already exist when the script runs.

Template tags are not processed inside `.css` or `.js` files, so `{% static %}` does not work there.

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

Python runs on the server before the page is sent, so JavaScript cannot read Python variables directly. The data has to be written into the page.

`json_script` converts the value to JSON and places it in a `<script>` tag safely. Putting user data straight into JavaScript with `{{ }}` can open the door to XSS attacks.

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

During development, `runserver` serves static files for us when `DEBUG = True`. It is not meant for a live website.

In production, static files from all apps are collected into `STATIC_ROOT`, so that one server or tool can deliver them efficiently. We run `collectstatic` again whenever these files change during deployment.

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
