# GraphQL Guide

GraphQL is a query language for your API, and a server-side runtime for executing queries. It was developed by Facebook to solve the "over-fetching" and "under-fetching" problems of REST.

## Core Concepts

### 1. Single Endpoint
Unlike REST which has many URLs (`/users`, `/posts`), GraphQL typically has **one single endpoint**: `/graphql`. You send different queries to this same URL.

### 2. The Client Decides
In REST, the server decides what data to send. In GraphQL, the **client** asks for exactly what it needs.

*   **REST**: `GET /users/1` might return 50 fields (name, age, address, history...), even if you only need the name. (Over-fetching).
*   **GraphQL**: You ask for `name` only, you get `name` only.

### 3. Schema & Types
GraphQL is strongly typed. You define a schema that describes your data graph.

```graphql
type User {
  id: ID!
  name: String!
  posts: [Post]
}

type Post {
  title: String!
  content: String
}
```

## How it Works

### Query (Reading Data)
Equivalent to GET.

**Request:**
```graphql
query {
  user(id: "1") {
    name
    posts {
      title
    }
  }
}
```

**Response:**
```json
{
  "data": {
    "user": {
      "name": "Oomer",
      "posts": [
        {"title": "My First Post"},
        {"title": "GraplQL is Cool"}
      ]
    }
  }
}
```

### Mutation (Changing Data)
Equivalent to POST, PUT, DELETE.

**Request:**
```graphql
mutation {
  createUser(name: "Alice") {
    id
    name
  }
}
```

## When to use GraphQL?
1.  **Complex Data Requirements**: When your UI needs nested data (e.g., A User with their Posts, and the Comments on those posts, and the Author of those comments). In REST, this might require 3-4 separate API calls. In GraphQL, it's 1 call.
2.  **Mobile Apps**: Bandwidth is expensive. fetching only the exact fields needed saves data.
3.  **Multiple Clients**: Web, iOS, and Android might need different data shapes. GraphQL lets them each ask for what they need without changing the backend.

## Cons (Why NOT to use it)
*   **Caching**: HTTP caching (CDN) is harder because everything is a POST request to `/graphql`.
*   **Complexity**: Adds a learning curve and setup cost.
*   **N+1 Problem**: If not careful, the backend might make 100 database queries for 1 API call (Requires "DataLoaders" to fix).
