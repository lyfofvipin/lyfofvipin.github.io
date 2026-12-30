---
date: '2026-12-30'
tags:
- fastapi
- python
- api
- backend
title: FastAPI Basics

---

# FastAPI Basics

## 1. What is an API?

An **API** (Application Programming Interface) lets two programs talk to each other. For example, a mobile app asks a server for a list of products, and the server sends the data back, usually as **JSON**.

The mobile app does not need to know how the server stores the data. It only needs to know which URL to call and what it will get back.

## 2. What is FastAPI?

**FastAPI** is a Python framework for building APIs.

- It uses Python **type hints** to validate data.
- It generates interactive API documentation automatically.
- It supports both normal and `async` functions.
- It needs very little code to get started.

It is built on **Starlette**, which handles web requests, and **Pydantic**, which handles data validation.

## 3. Installation

A virtual environment keeps each project's packages separate.

```bash
python -m venv venv
source venv/bin/activate      # Linux or macOS
venv\Scripts\activate         # Windows
python -m pip install "fastapi[standard]"
```

The `standard` option also installs the server, **Uvicorn**, and the `fastapi` command.

## 4. Our First API

`main.py`:

```python
from fastapi import FastAPI

app = FastAPI()

@app.get("/")
def home():
    return {"message": "This is the homepage."}
```

- `app = FastAPI()` creates the application.
- `@app.get("/")` connects GET requests for `/` to the function below it.
- The returned dictionary is converted to JSON.

## 5. Running the App

```bash
fastapi dev main.py
```

We can also use Uvicorn:

```bash
uvicorn main:app --reload
```

Here, `main` is the file name, `app` is the FastAPI object and `--reload` restarts the server when the code changes. Both commands are for development.

Open `http://127.0.0.1:8000/`.

## 6. Automatic Documentation

| URL | Purpose |
| --- | --- |
| `/docs` | Swagger UI, where we can try each API |
| `/redoc` | A clean reference page |

We can test our APIs from `/docs` without writing a frontend.

## 7. HTTP Methods

An HTTP method tells the server what we want to do.

| Method | Use | Decorator |
| --- | --- | --- |
| GET | Read data | `@app.get` |
| POST | Create data | `@app.post` |
| PUT | Replace data | `@app.put` |
| PATCH | Update part of the data | `@app.patch` |
| DELETE | Remove data | `@app.delete` |

## 8. Practical Assignment

1. Create and run your first API.
2. Add `/about` and `/users` routes.
3. Return a list from `/users`.
4. Try all your APIs from `/docs`.
