---
date: '2027-01-05'
tags:
- fastapi
- python
- api
- error-handling
title: Status Codes and Responses in FastAPI

---

# Status Codes and Responses in FastAPI

## 1. What is a Response?

Every request gets a **response** from the server. It has a **status code**, some **headers** that describe the response, and usually a **body** with the data.

The status code tells the client what happened, without the client having to read the message.

## 2. Status Code Groups

| Range | Meaning |
| --- | --- |
| `2xx` | Success |
| `3xx` | Redirection |
| `4xx` | Problem with the client's request |
| `5xx` | Problem on the server |

## 3. Common Codes

| Code | Meaning | Example |
| --- | --- | --- |
| 200 | OK | Data fetched |
| 201 | Created | New user added |
| 204 | No Content | Deleted, nothing to return |
| 400 | Bad Request | Request cannot be processed |
| 401 | Unauthorized | Login missing or invalid |
| 403 | Forbidden | No permission |
| 404 | Not Found | User does not exist |
| 409 | Conflict | Email already registered |
| 422 | Unprocessable Content | Validation failed |
| 500 | Internal Server Error | Unhandled error in our code |

## 4. Setting a Status Code

FastAPI returns 200 by default. We can set another code in the decorator.

```python
from fastapi import FastAPI, HTTPException, Response, status

app = FastAPI()
users = {1: "Aarav", 2: "Priya"}

@app.post("/users", status_code=status.HTTP_201_CREATED)
def create_user(name: str):
    user_id = max(users, default=0) + 1
    users[user_id] = name
    return {"id": user_id, "name": name}
```

The `status` names make the code easier to read than plain numbers.

## 5. Handling Errors with HTTPException

Returning an error message with status 200 misleads the client, because it looks like success. We **raise** an `HTTPException` instead.

```python
@app.get("/users/{user_id}")
def get_user(user_id: int):
    if user_id not in users:
        raise HTTPException(status_code=404, detail="User not found")
    return {"id": user_id, "name": users[user_id]}
```

Raising stops the function immediately. The client receives:

```json
{"detail": "User not found"}
```

## 6. Changing the Status Inside a Function

The `Response` object lets us choose the code while the function runs.

```python
@app.put("/users/{user_id}")
def save_user(user_id: int, name: str, response: Response):
    if user_id not in users:
        response.status_code = status.HTTP_201_CREATED
    users[user_id] = name
    return {"id": user_id, "name": name}
```

## 7. Deleting with 204

```python
@app.delete("/users/{user_id}", status_code=status.HTTP_204_NO_CONTENT)
def delete_user(user_id: int):
    if users.pop(user_id, None) is None:
        raise HTTPException(status_code=404, detail="User not found")
```

A 204 response has no body.

## 8. Practical Assignment

1. Return 201 when creating a product.
2. Raise 404 for a missing product.
3. Raise 409 for a duplicate email.
4. Check each status code in `/docs`.
