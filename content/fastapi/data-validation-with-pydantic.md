---
date: '2027-01-08'
tags:
- fastapi
- python
- pydantic
- validation
title: Data Validation with Pydantic

---

# Data Validation with Pydantic

## 1. Why Validate Data?

We can never be sure what a client will send. A price may be negative, an email may be wrong or a field may be missing. **Validation** checks the data before our code uses it.

FastAPI uses **Pydantic** for this. We describe the expected data as a class, and Pydantic checks every request against it.

## 2. Request Body

Path and query parameters travel in the URL. Larger or more structured data is sent in the **request body**, usually as JSON, with POST, PUT or PATCH.

```python
from fastapi import FastAPI
from pydantic import BaseModel

app = FastAPI()

class Product(BaseModel):
    title: str
    price: float
    stock: int = 0
    brand: str | None = None

@app.post("/products")
def create_product(product: Product):
    return product
```

`title` and `price` are required. `stock` and `brand` are optional.

## 3. Adding Rules

`Field()` adds limits to a value.

```python
from pydantic import BaseModel, Field

class Product(BaseModel):
    title: str = Field(min_length=3, max_length=50)
    price: float = Field(gt=0)
    stock: int = Field(default=0, ge=0)
```

| Rule | Meaning |
| --- | --- |
| `gt` / `ge` | Greater than / greater than or equal |
| `lt` / `le` | Less than / less than or equal |
| `min_length` / `max_length` | Length limits |

## 4. Validation Errors

If the data is wrong, our function does not run. FastAPI returns **422** and lists the field and the problem.

Pydantic also converts values where it safely can. For example, `"25"` is accepted as the number `25`.

## 5. Custom Validation

For rules that `Field()` cannot express, we write a validator.

```python
from pydantic import BaseModel, field_validator

class User(BaseModel):
    name: str

    @field_validator("name")
    @classmethod
    def name_not_blank(cls, value: str):
        if not value.strip():
            raise ValueError("Name cannot be blank")
        return value.strip()
```

## 6. Response Models

A **response model** controls what we send back. Fields that are not in it are removed, so private data such as passwords is not exposed.

```python
from pydantic import BaseModel, EmailStr

class UserInput(BaseModel):
    name: str
    email: EmailStr
    password: str

class UserOutput(BaseModel):
    name: str
    email: EmailStr

@app.post("/users", response_model=UserOutput)
def create_user(user: UserInput):
    return user
```

The response contains only `name` and `email`. `EmailStr` also checks the email format.

## 7. Useful Method

`product.model_dump()` converts a Pydantic object into a dictionary.

## 8. Practical Assignment

1. Create a `Student` model.
2. Require a name of at least 3 characters.
3. Send invalid data and read the error.
4. Hide the password using a response model.
