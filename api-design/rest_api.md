# REST API Guide (Representational State Transfer)

REST is the most common architectural style for web APIs. It treats inputs and outputs as "resources" identified by URLs.

## Core Concepts

### 1. Resources & URLs
Everything is a resource. Nouns, not verbs.

*   **Bad**: `/getUsers`, `/saveProduct`, `/deleteOrder`
*   **Good**: `/users`, `/products`, `/orders`

### 2. HTTP Methods (Verbs)
Use standard HTTP methods to describe the action.

| Method | SQL Equivalent | Description | Idempotent? |
| :--- | :--- | :--- | :--- |
| **GET** | SELECT | Retrieve a resource. Safe to call multiple times. | Yes |
| **POST** | INSERT | Create a new resource. Not safe to repeat (duplicates). | No |
| **PUT** | UPDATE | Update a full resource (replace). | Yes |
| **PATCH** | UPDATE | Update part of a resource. | No/Yes* |
| **DELETE** | DELETE | Remove a resource. | Yes |

### 3. State Codes
The server tells you what happened via standard codes.

| Code | Meaning | Why use it? |
| :--- | :--- | :--- |
| **200** | OK | Success (GET, PUT, PATCH). |
| **201** | Created | Success (POST). Resource created. |
| **204** | No Content | Success (DELETE). Nothing to return. |
| **400** | Bad Request | Client sent invalid data. |
| **401** | Unauthorized | User is not logged in. |
| **403** | Forbidden | User is logged in but lacks permission. |
| **404** | Not Found | Resource does not exist. |
| **500** | Server Error | The server crashed or failed. |

## How to Design a REST API?

### Endpoint Structure
Use hierarchy for related resources.

*   **Get all users**: `GET /users`
*   **Get specific user**: `GET /users/123`
*   **Get posts of a user**: `GET /users/123/posts`

### Versioning
Always version your API to prevent breaking changes for existing clients.
*   URL: `/api/v1/users` (Most common)
*   Header: `Accept: application/vnd.myapi.v1+json`

### Filtering, Sorting, Pagination
Use query parameters, don't change the URL structure.

*   **Filter**: `GET /users?role=admin`
*   **Sort**: `GET /users?sort=created_at_desc`
*   **Paginate**: `GET /users?page=2&limit=20`

## Example: Python (FastAPI)
```python
from fastapi import FastAPI
from pydantic import BaseModel

app = FastAPI()

class User(BaseModel):
    name: str
    age: int

# GET /users
@app.get("/users")
def get_users():
    return [{"name": "Oomer", "age": 25}]

# POST /users
@app.post("/users", status_code=201)
def create_user(user: User):
    return {"message": "User created", "user": user}
```

## When to use REST?
*   Default choice for most web applications.
*   When you need wide compatibility (browsers, cURL, third-party libraries).
*   When resources are simple and well-defined.
