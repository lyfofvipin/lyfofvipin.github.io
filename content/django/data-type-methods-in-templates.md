---
date: '2025-07-15'
tags:
- django
- python
- web-development
- templates
title: Using String, List and Dictionary Methods in Django Templates

---

# Using String, List and Dictionary Methods in Django Templates

In Django templates, we can call some Python methods and use **filters** to change how data is shown.

## 1. The Rule for Methods

We can call a method only if it needs **no arguments**, and we don't write `()`.

| Python | Django Template |
| --- | --- |
| `name.upper()` | `{{ name.upper }}` |
| `data.items()` | `data.items` |
| `name.replace("a", "b")` | Not possible |

## 2. String Methods

Suppose the context is `{"name": "django framework"}`.

```html
<p>{{ name.upper }}</p>       <!-- DJANGO FRAMEWORK -->
<p>{{ name.title }}</p>       <!-- Django Framework -->
<p>{{ name.capitalize }}</p>  <!-- Django framework -->

{% for word in name.split %}
    <p>{{ word }}</p>
{% endfor %}
```

## 3. String Filters

```html
<p>{{ name|upper }}</p>
<p>{{ name|length }}</p>
<p>{{ name|truncatechars:8 }}</p>
<p>{{ name|cut:" " }}</p>
```

## 4. List Filters

Suppose the context is `{"tags": ["Linux", "Docker", "AWS"]}`.

```html
<p>{{ tags|length }}</p>      <!-- 3 -->
<p>{{ tags|first }}</p>       <!-- Linux -->
<p>{{ tags|last }}</p>        <!-- AWS -->
<p>{{ tags|join:", " }}</p>   <!-- Linux, Docker, AWS -->
<p>{{ tags.1 }}</p>           <!-- Docker -->

{% for tag in tags|slice:":2" %}
    <span>{{ tag }}</span>
{% endfor %}
```

## 5. Dictionary Methods

Suppose the context is `{"course": {"name": "DevOps", "mode": "Online"}}`.

```html
{% for key, value in course.items %}
    <p>{{ key }}: {{ value }}</p>
{% endfor %}
```

We can use `course.keys` and `course.values` in the same way.

## 6. Numbers and Missing Values

```html
<p>{{ price|add:100 }}</p>
<p>{{ city|default:"Not provided" }}</p>
```

## 7. Important Points

- Don't call methods that change data, such as `pop` or `clear`, from a template.
- For complex logic, prepare the data in the view and then pass it to the template.

## 8. Practical Assignment

1. Show a course name in uppercase.
2. Join a list of tags with commas.
3. Show only the first three tags.
4. Display all keys and values of a dictionary.
