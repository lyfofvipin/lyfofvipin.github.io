---
date: '2025-07-20'
tags:
- django
- python
- web-development
- templates
title: Template Inheritance in Django

---

# Template Inheritance in Django

Most websites have the same header and footer on every page. If we copy them into each file, one small change means editing all the files.

**Template inheritance** solves this. We write the common parts once in a base template and reuse it.

## 1. Creating the Base Template

`templates/base.html`:

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <title>{% block title %}My Site{% endblock %}</title>
</head>
<body>
    <header>
        <a href="{% url 'home' %}">Home</a>
        <a href="{% url 'about' %}">About</a>
    </header>

    {% block content %}{% endblock %}

    <footer>My Django Website</footer>
</body>
</html>
```

A `block` is a space that child templates can fill. `{% url 'home' %}` creates a link using the route name.

## 2. Creating a Child Template

`templates/home.html`:

```html
{% extends "base.html" %}

{% block title %}Home{% endblock %}

{% block content %}
    <h1>Welcome to the Home Page</h1>
{% endblock %}
```

Note: `{% extends %}` must be the first template tag in the file.

## 3. Keeping the Parent Content

Use `{{ block.super }}` to keep what the base block already has.

```html
{% block title %}About | {{ block.super }}{% endblock %}
```

This gives `About | My Site`.

## 4. Using include

`include` inserts a small template inside another.

`templates/header.html`:

```html
<header>
    <h2>My Site</h2>
</header>
```

In `base.html`:

```html
{% include "header.html" %}
```

| Tag | Use |
| --- | --- |
| `extends` | Build a page on top of a base layout |
| `include` | Insert a reusable piece such as a header or card |

## 5. Where to Keep base.html

For a base template shared by many apps, use a `templates` folder next to `manage.py`:

```python
'DIRS': [BASE_DIR / 'templates'],
```

## 6. Practical Assignment

1. Create a `base.html` with a header and footer.
2. Extend it in the Home, About and Contact pages.
3. Move the header to `header.html` and include it.
4. Change the header once and check all pages.
