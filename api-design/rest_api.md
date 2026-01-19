# REST API Guide (Deep Dive)

REST (Representational State Transfer) is an architectural style, not a protocol. It relies on **Resources** (Nouns) and **Verbs** (HTTP Methods).

## 1. Richardson Maturity Model (How "RESTful" are you?)

*   **Level 0 (The Swamp of POX)**: Using HTTP as a transport tunnel. E.g., sending XML RPC payloads to a single endpoint `/api`.
*   **Level 1 (Resources)**: Using unique URLs. `/users/123`, `/products/456`.
*   **Level 2 (HTTP Verbs)**: Using the correct methods. `GET` for reading, `DELETE` for removing. (Most APIs are here).
*   **Level 3 (Hypermedia / HATEOAS)**: The API tells you what you can do next.

### HATEOAS (Hypermedia As The Engine Of Application State)
The response includes links to related actions.

```json
{
  "id": 123,
  "status": "pending_payment",
  "_links": {
    "self": { "href": "/orders/123" },
    "payment": { "href": "/orders/123/pay", "method": "POST" },
    "cancel": { "href": "/orders/123", "method": "DELETE" }
  }
}
```
*   **Benefit**: The Client doesn't need to hardcode logic "If status is pending, show pay button". It just checks if the `payment` link exists.

## 2. Advanced Status Codes

| Code | Meaning | Context |
| :--- | :--- | :--- |
| **201 Created** | resource created | Return `Location: /items/5` header. |
| **202 Accepted** | Processing started (Async) | "We got your video upload, check back later." |
| **204 No Content** | Success, no body | `DELETE` operations. |
| **301 Moved Permanently** | SEO Redirect | "We changed domain." |
| **304 Not Modified** | Caching | "Your cached version is still valid. Save bandwidth." |
| **401 Unauthorized** | Who are you? | Missing/Bad Token. |
| **403 Forbidden** | I know you, but No. | Authenticated, but no permission (RBAC). |
| **405 Method Not Allowed** | Wrong Verb | POSTing to a Read-Only endpoint. |
| **409 Conflict** | State issue | "Email already exists" or Optimistic Locking failure. |
| **422 Unprocessable Entity** | Logic error | JSON is valid, but "age": -5 is invalid. |

## 3. Versioning Strategies

| Strategy | Example | Pros | Cons |
| :--- | :--- | :--- | :--- |
| **URI Path** | `/v1/users` | Explicit, easy to see. | Breaks bookmarks/links when moving to v2. |
| **Header** | `Accept-Version: v1` | Cleaner URLs. | Harder to test in browser. Caching is tricky. |
| **Query Param** | `/users?v=1` | Easy. | Ugly. |

**Best Practice**: Start with URI Path (`/v1`). It's the most pragmatic.

## 4. FastAPI Example (Modern Python)

```python
from fastapi import FastAPI, HTTPException, status
from pydantic import BaseModel

app = FastAPI()

class Item(BaseModel):
    name: str

@app.post("/items/", status_code=status.HTTP_201_CREATED)
async def create_item(item: Item):
    if item.name == "error":
        raise HTTPException(
            status_code=status.HTTP_409_CONFLICT,
            detail="Item exists"
        )
    return item
```
