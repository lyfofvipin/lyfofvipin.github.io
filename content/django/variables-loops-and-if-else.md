---
date: '2025-07-10'
tags:
- django
- python
- web-development
- templates
title: Variables, Loops and If Else in Django Templates

---

# Variables, Loops and If Else in Django Templates

Django has its own template language, called the **Django Template Language (DTL)**. Its syntax looks similar to **Jinja**, but they are not the same.

| Syntax | Purpose |
| --- | --- |
| `{{ }}` | Display a value |
| `{% %}` | Logic such as loops and conditions |
| `{# #}` | Comment |

## 1. Variables

```python
def home(request):
    context = {"topic": "Django", "questions": ["What is Django?", "What is a view?"]}
    return render(request, "list_qna.html", context)
```

```html
<h1>{{ topic }} Questions</h1>
<p>Total: {{ questions|length }}</p>
```

`length` is a **filter**. We apply filters using `|`.

## 2. For Loop

```html
<ul>
{% for question in questions %}
    <li>{{ forloop.counter }}. {{ question }}</li>
{% empty %}
    <li>No questions found.</li>
{% endfor %}
</ul>
```

- `forloop.counter` gives the position, starting from 1.
- `{% empty %}` runs when the list is empty or missing.
- Every `for` must end with `endfor`.

## 3. If, Elif and Else

```html
{% if questions|length > 5 %}
    <p>Many questions</p>
{% elif questions %}
    <p>A few questions</p>
{% else %}
    <p>No questions</p>
{% endif %}
```

Keep spaces around operators such as `>` and `==`.

## 4. Loop with a Condition

```html
{% for course in data %}
    <h3>{{ course.name }}</h3>
    {% if course.mode == "Online" %}
        <p>Join from anywhere.</p>
    {% else %}
        <p>Visit our centre.</p>
    {% endif %}
{% endfor %}
```

## 5. Nested Loop

```html
{% for course in data %}
    <h3>{{ course.name }}</h3>
    {% for tag in course.tags %}
        <span>{{ tag }}</span>
    {% endfor %}
{% endfor %}
```

## 6. Comments

```html
{# This line will not appear in the page #}
```

Note: HTML comments `<!-- -->` do not stop template code from running. Use `{# #}` for one line, or `{% comment %}` and `{% endcomment %}` for many lines.

## 7. Practical Assignment

1. Show a list of questions using a loop.
2. Number each question using `forloop.counter`.
3. Show a message when the list is empty.
4. Show the options of each question using a nested loop.
