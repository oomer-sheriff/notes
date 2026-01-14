# FastAPI: A Detailed Guide

FastAPI is a modern, fast (high-performance), web framework for building APIs with Python 3.6+ based on standard Python **type hints**.

## Key Features

1.  **Fast**: Very high performance, on par with NodeJS and Go (thanks to Starlette and Pydantic). One of the fastest Python frameworks available.
2.  **Fast to code**: Increase the speed to develop features by about 200% to 300%.
3.  **Fewer bugs**: Reduce about 40% of human (developer) induced errors.
4.  **Intuitive**: Great editor support. Completion everywhere. Less time debugging.
5.  **Easy**: Designed to be easy to use and learn. Less time reading docs.
6.  **Short**: Minimize code duplication. Multiple features from each parameter declaration. Fewer bugs.
7.  **Robust**: Get production-ready code. With automatic interactive documentation.
8.  **Standards-based**: Based on (and fully compatible with) the open standards for APIs: **OpenAPI** (formerly known as Swagger) and **JSON Schema**.

---

## 1. Installation

You need `fastapi` for the framework and `uvicorn` for the ASGI server.

```bash
pip install fastapi uvicorn
```

---

## 2. Basic Structure

Create a file `main.py`:

```python
from fastapi import FastAPI

app = FastAPI()

@app.get("/")
def read_root():
    return {"Hello": "World"}
```

**Run it:**
```bash
uvicorn main:app --reload
```
*   `main`: the file `main.py`.
*   `app`: the object created inside `main.py` with the line `app = FastAPI()`.
*   `--reload`: make the server restart after code changes (for development).

**Access it:**
*   JSON response: `http://127.0.0.1:8000/`
*   Interactive Docs (Swagger UI): `http://127.0.0.1:8000/docs`
*   Alternative Docs (ReDoc): `http://127.0.0.1:8000/redoc`

---

## 3. Path Parameters

Get values from the URL path.

```python
@app.get("/items/{item_id}")
def read_item(item_id: int):
    return {"item_id": item_id}
```
*   FastAPI uses Python type hints (`item_id: int`) to validate data.
*   If you visit `/items/foo`, you'll get a nice HTTP validation error because "foo" is not an integer.

---

## 4. Query Parameters

Function parameters that are not part of the path path are interpreted as "query" parameters.

```python
@app.get("/items/")
def read_items(skip: int = 0, limit: int = 10):
    return {"fake_items_db": [{"item_name": "Foo"}, {"item_name": "Bar"}][skip : skip + limit]}
```
*   URL example: `http://127.0.0.1:8000/items/?skip=0&limit=10`
*   Since `skip` and `limit` have default values, they are optional.

---

## 5. Request Body

To send data from the client (e.g., JSON), use **Pydantic** models.

```python
from pydantic import BaseModel
from typing import Optional

class Item(BaseModel):
    name: str
    description: Optional[str] = None
    price: float
    tax: Optional[float] = None

@app.post("/items/")
def create_item(item: Item):
    return item
```
*   FastAPI reads the JSON body.
*   Validates it against the `Item` schema.
*   Converts types if necessary.
*   `item` inside the function is a Pydantic object, so you get auto-completion (e.g., `item.name`).

---

## 6. Combining Path, Query, and Body

You can mix them all.

```python
@app.put("/items/{item_id}")
def update_item(item_id: int, item: Item, q: Optional[str] = None):
    result = {"item_id": item_id, **item.dict()}
    if q:
        result.update({"q": q})
    return result
```
*   `item_id`: from Path (matched by `{}`)
*   `item`: from Body (Pydantic model)
*   `q`: from Query (primitive type, not in path)

---

## 7. Dependency Injection

FastAPI has a very powerful Dependency Injection system.

```python
from fastapi import Depends

def common_parameters(q: Optional[str] = None, skip: int = 0, limit: int = 100):
    return {"q": q, "skip": skip, "limit": limit}

@app.get("/items/")
async def read_items(commons: dict = Depends(common_parameters)):
    return commons

@app.get("/users/")
async def read_users(commons: dict = Depends(common_parameters)):
    return commons
```
*   `common_parameters` is a dependency.
*   FastAPI calls it and passes the result to the path operation function.
*   Useful for database connections, authentication, shared logic, etc.

---

## 8. Async and Await

FastAPI supports Python's `async` and `await` natively.

```python
@app.get("/slow-task")
async def do_slow_stuff():
    results = await some_async_library.do_something()
    return results
```
If your code uses standard blocking IO (like standard `requests` or `time.sleep`), declare the function with just `def` (like the examples above) and FastAPI will run it in a thread pool to avoid blocking the event loop.

---

## 9. Security & Authentication

FastAPI provides tools to implement security easily, including OAuth2, JWT tokens, etc.

(Simplified example snippet)
```python
from fastapi.security import OAuth2PasswordBearer

oauth2_scheme = OAuth2PasswordBearer(tokenUrl="token")

@app.get("/items/")
async def read_items(token: str = Depends(oauth2_scheme)):
    return {"token": token}
```

---

## Summary

FastAPI combines the best of Python's modern features:
1.  **Starlette** for the web parts (routing, async).
2.  **Pydantic** for the data parts (validation, serialization).
3.  **Python Type Hints** for developer experience and correctness.
