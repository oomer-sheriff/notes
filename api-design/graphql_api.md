# GraphQL Guide (Deep Dive)

GraphQL is a query language for your API. It allows the client to ask for exactly what it needs, and nothing more.

## 1. The Core Problems it Solves

### Over-fetching
*   **REST**: `GET /users/1` returns name, email, address, friends, history... (10KB).
*   **Client**: "I only needed the name." (Wasted bandwidth).

### Under-fetching (N+1 Problem)
*   **REST**: Client needs user names and their last post title.
    1.  `GET /users` (returns ID list).
    2.  `GET /users/1/posts`
    3.  `GET /users/2/posts`
    4.  ...
*   **Result**: 101 requests for 100 users.
*   **GraphQL**: 1 Request.
    ```graphql
    query {
      users {
        name
        posts(limit: 1) { title }
      }
    }
    ```

## 2. Server-Side: Resolvers & The DataLoader

The downside of GraphQL: It's easy to accidentally write slow code.

### The Naive Resolver (Bad)
If you blindly resolve `posts` for every user, you execute 1 SQL query per user (N+1).

### The Solution: DataLoaders (Batching)
A pattern to batch requests.
1.  **Collect**: When `resolve_posts(user_id)` is called 100 times, don't execute SQL yet. Just collect the IDs: `[1, 2, ... 100]`.
2.  **Dispatch**: In the next "Tick" of the event loop, execute ONE query: `SELECT * FROM posts WHERE user_id IN (1, 2, ... 100)`.
3.  **Distribute**: Map the results back to the original resolvers.

## 3. Schema Design

### Mutations (Writes)
Always return the modified object.
```graphql
mutation CreatePost($input: PostInput!) {
  createPost(input: $input) {
    id
    title # Return this so client can update UI instantly
  }
}
```

### Federation (Apollo)
Splitting a Monolithic Graph into Microservices.
*   **User Service**: Defines `User { id, username }`.
*   **Review Service**: Extends `User`.
    ```graphql
    extend type User @key(fields: "id") {
      reviews: [Review]
    }
    ```
*   **Gateway**: Stitches them together. Client sees one unified Graph.

## 4. Python Example (Strawberry)

Strawberry is a modern, code-first GraphQL library using Python type hints.

```python
import strawberry
from typing import List

@strawberry.type
class User:
    name: str
    age: int

@strawberry.type
class Query:
    @strawberry.field
    def user(self) -> User:
        return User(name="Oomer", age=25)

schema = strawberry.Schema(query=Query)
```
