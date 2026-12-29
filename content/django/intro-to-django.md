---
date: '2025-06-05'
tags:
- django
- python
- web-development
- backend
title: What is Django

---

# What is Django?

Django is a high-level web framework written in Python. It helps us build websites and web applications quickly, without writing everything from scratch.

For example, suppose we want to build a blog. We need pages, URLs, a database, user login and a way to manage posts. Django gives us tools for all of these.

With Django, we can:

- Create URLs (routes) for our pages.
- Show dynamic data in HTML pages.
- Work with databases using Python code.
- Handle forms and user input.
- Add user authentication.
- Manage data through a built-in admin panel.

## 1. What is a Web Framework?

A web framework is a collection of tools and ready-made code for building web applications.

When a user opens a page, the browser sends a **request** to the server. The server processes it and sends back a **response**. Django helps us write the code that handles this.

## 2. Why Use Django?

- **Batteries included:** Many common features come built in.
- **Security:** It helps protect against common attacks such as SQL injection, XSS and CSRF.
- **ORM:** We can work with database tables using Python classes.
- **Admin panel:** We get an interface to add, edit and delete data.
- **Scalable:** It can be used for small projects as well as large applications.

## 3. How Django Works (MVT)

Django follows the **MVT** pattern: Model, View, Template.

| Part | Purpose |
| --- | --- |
| Model | Defines the structure of our data |
| View | Contains the logic that handles a request |
| Template | The HTML that the user sees |

The basic flow is:

```text
Browser → URL → View → Model (if data is needed) → Template → Browser
```

## 4. Before Installing Django

We need Python and pip on our machine.

```bash
python --version
python -m pip --version
```

On some Linux and macOS systems, the command is `python3` instead of `python`.

## 5. Creating a Virtual Environment

A virtual environment keeps the packages of one project separate from other projects.

```bash
python -m venv venv
```

Activate it on Linux or macOS:

```bash
source venv/bin/activate
```

Activate it on Windows:

```bash
venv\Scripts\activate
```

## 6. Installing Django

We can install Django in two ways.

### Using python -m pip (Recommended)

```bash
python -m pip install Django
```

Here:

- `python` is the Python interpreter.
- `-m pip` runs pip as a module of that interpreter.
- `install Django` downloads and installs Django.

### Using pip

```bash
pip install Django
```

This runs whichever `pip` command is found first on our system.

### What is the Difference?

| Command | Which Python gets Django? |
| --- | --- |
| `python -m pip install Django` | The one that the `python` command runs |
| `pip install Django` | The one that the `pip` command belongs to |

If we have multiple Python versions, `pip` and `python` may point to different installations. Django may then install successfully but fail to import. Using `python -m pip` avoids this problem.

## 7. Verifying the Installation

```bash
python -m django --version
```

If a version number appears, Django is installed.

## 8. Quick Revision

| Command | Purpose |
| --- | --- |
| `python -m venv venv` | Create a virtual environment |
| `python -m pip install Django` | Install Django (recommended) |
| `pip install Django` | Install Django using pip |
| `python -m django --version` | Check the Django version |
| `python -m pip show Django` | View details of the installed package |

## 9. Practical Assignment

1. Check your Python and pip versions.
2. Create and activate a virtual environment.
3. Install Django using `python -m pip`.
4. Verify the installed version.
5. Explain the MVT pattern in your own words.
