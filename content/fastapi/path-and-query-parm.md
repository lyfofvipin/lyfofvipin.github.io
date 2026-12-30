---
date: '2027-01-02'
tags:
- fastapi
- python
- api
- routing
title: Path and Query Parameters in FastAPI

---

# Path and Query Parameters in FastAPI

APIs often need input from the client, such as which user to show or what to search for. We can send this input in the URL.

## 1. Path Parameters

A **path parameter** is a changeable part of the URL path. It usually identifies one particular item.

```python
from fastapi import FastAPI

app = FastAPI()

users = [
    {"id": 1, "name": "Aarav", "city": "Delhi"},
    {"id": 2, "name": "Priya", "city": "Ahmedabad"},
]

@app.get("/user/{user_id}")
def get_user(user_id: int):
    for user in users:
        if user["id"] == user_id:
            return user
    return {"message": "User not found"}
```

`/user/1` returns Aarav. The name inside `{}` must match the function parameter.

## 2. Type Validation

The type hint `int` does two jobs. FastAPI converts the text from the URL into a number, and rejects values that are not numbers.

`/user/abc` returns **422 Unprocessable Content** with a message explaining the problem. We don't need to write `int(user_id)` ourselves.

## 3. Order of Routes

Routes are checked from top to bottom. A fixed path must come before a dynamic one.

```python
@app.get("/user/me")
def get_me():
    return {"name": "Current user"}

@app.get("/user/{name}")
def get_by_name(name: str):
    return {"name": name}
```

If the order is reversed, `me` is treated as a name.

## 4. Query Parameters

A **query parameter** comes after `?` in the URL. It is commonly used for searching, filtering and pagination.

Any function parameter that is not part of the path is normally a query parameter.

```python
@app.get("/users")
def all_users(city: str | None = None, limit: int = 10):
    result = users
    if city:
        result = [u for u in users if u["city"].lower() == city.lower()]
    return result[:limit]
```

```text
/users?city=delhi&limit=5
```

`&` separates the parameters.

## 5. Required and Optional

| Parameter | Meaning |
| --- | --- |
| `name: str` | Required |
| `limit: int = 10` | Optional, with a default |
| `city: str \| None = None` | Optional, may be empty |

## 6. Adding Rules

```python
from typing import Annotated
from fastapi import Path, Query

@app.get("/item/{item_id}")
def get_item(
    item_id: Annotated[int, Path(gt=0)],
    q: Annotated[str | None, Query(min_length=3)] = None,
):
    return {"item_id": item_id, "q": q}
```

Here, `item_id` must be greater than 0 and `q`, if given, needs at least 3 characters.

## 7. Path or Query?

Use a **path** parameter to identify a resource, as in `/user/5`. Use a **query** parameter to modify the result, as in `/users?city=delhi`.

Do not send passwords in either one, because URLs are often saved in logs and browser history.

## 8. Practical Assignment

1. Get a product by its ID.
2. Filter products by category.
3. Add a `limit` parameter.
4. Send text where a number is expected and read the error.
