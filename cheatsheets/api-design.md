# REST API Design Interview Cheat Sheet

## 1. Core REST Principles (Constraints)
*   **Client-Server:** Separation of concerns; UI handles presentation, Server handles data/business logic.
*   **Stateless:** Each request contains all necessary context to be understood. No server-side session storage for client state.
*   **Cacheable:** Responses must define themselves as cacheable or non-cacheable (via headers) to improve performance and scalability.
*   **Uniform Interface:** Standardized interaction between components.
    *   Identification of resources (`GET /users/1`)
    *   Manipulation through representations (JSON/XML)
    *   Self-descriptive messages (Headers + Body)
    *   HATEOAS (Hypermedia as the Engine of Application State)
*   **Layered System:** Client cannot tell if it's connected to the end server or an intermediary (proxy/load balancer).

## 2. HTTP Methods & Idempotency
| Method | Safe? | Idempotent? | Use Case |
| :--- | :---: | :---: | :--- |
| **GET** | Yes | Yes | Retrieve resource without side effects. |
| **HEAD** | Yes | Yes | Same as GET, but no response body (headers only). |
| **POST** | No | No | Create new resource or trigger processing. Non-idempotent by default. |
| **PUT** | No | **Yes** | Replace entire resource. Creating at specific URI (`/users/{id}`). |
| **PATCH** | No | **No*** | Partial update. Idempotency depends on implementation (e.g., `SET field = value`). |
| **DELETE** | No | **Yes** | Remove a resource. Repeated calls return 404 after initial success. |

*   **Idempotency Key:** For POST/PATCH operations where network retries may occur, include an `Idempotency-Key` header in the request to ensure atomic processing on the server side.
*   **Safe Methods:** Only GET and HEAD are guaranteed not to modify state (except for caching headers).

## 3. Status Codes Reference
### 2xx Success
| Code | Name | Usage |
| :--- | :--- | :--- |
| **200** | OK | Standard response for successful HTTP requests. |
| **201** | Created | POST request successfully created a resource (include `Location` header). |
| **204** | No Content | DELETE or PUT success; no body to return (common for PUT/DELETE). |

### 3xx Redirection
| Code | Name | Usage |
| :--- | :--- | :--- |
| **301** | Moved Permanently | Resource moved permanently (update bookmarks/cache). |
| **302** | Found | Temporary redirect. |
| **304** | Not Modified | Conditional GET; resource unchanged (use `If-Modified-Since` or `ETag`). |

### 4xx Client Errors
| Code | Name | Usage |
| :--- | :--- | :--- |
| **400** | Bad Request | Malformed JSON, missing required fields, invalid syntax. |
| **401** | Unauthorized | Authentication failed (no token or invalid). Use `WWW-Authenticate`. |
| **403** | Forbidden | Authenticated user lacks permission for the action/resource. |
| **404** | Not Found | Resource does not exist at this endpoint. |
| **405** | Method Not Allowed | HTTP method used is not supported (check `Allow` header). |
| **409** | Conflict | Request conflicts with current state of resource (e.g., duplicate entry, versioning conflict). |
| **422** | Unprocessable Entity | Valid syntax, semantic error (e.g., business logic validation failure). Often preferred over 400 for validation. |

### 5xx Server Errors
| Code | Name | Usage |
| :--- | :--- | :--- |
| **500** | Internal Error | Generic server-side crash or unexpected condition. |
| **502** | Bad Gateway | Upstream service failed. |
| **503** | Service Unavailable | Server overloaded, maintenance mode, or dependency down (often with `Retry-After`). |

## 4. API Versioning Strategies
1.  **URI Path (`/v1/users`)**
    *   *Pros:* Explicit, easy to test/curl, clear in logs.
    *   *Cons:* Clutters URL structure.
    *   *Verdict:* **Best for public APIs.** Most common standard.
2.  **Request Header (`Accept: application/vnd.myapi.v1+json`)**
    *   *Pros:* Keeps URLs clean; allows semantic versioning in Accept header logic.
    *   *Cons:* Harder to cache (CDNs ignore custom headers sometimes), harder for developers to test manually.
    *   *Verdict:* **Best for internal/private APIs** or strict content negotiation.
3.  **Query Param (`/users?version=1`)**
    *   *Pros:* Easy to change in client apps without code changes.
    *   *Cons:* Violates URI uniqueness (caching issues), looks messy.
    *   *Verdict:* Avoid for versioning; use for feature flags or pagination.

## 5. Authentication Patterns
| Pattern | Description | Best Use Case | Security Notes |
| :--- | :--- | :--- | :--- |
| **API Keys** | Simple string in header/param (`X-API-Key`). | Server-to-Server, IoT devices, Backend services. | Rotate keys regularly; never send over HTTP. Not for user identity. |
| **JWT (JSON Web Token)** | Stateless token signed by server containing claims (`sub`, `exp`, `role`). | SPA/Mobile apps, Microservices auth. | Short expiration (15min) + Refresh Tokens. Store in **HttpOnly** cookies to prevent XSS. |
| **OAuth 2.0** | Framework for authorization flows. | Third-party app access (e.g., "Login with Google"). | Use **Authorization Code Flow** for public clients. Use **Client Credentials** for services. |

*   **Bearer Token:** Standard header format `Authorization: Bearer <token>`.
*   **Refresh Tokens:** Long-lived tokens used solely to acquire new short-lived access tokens. Rotate refresh tokens on use to prevent replay attacks.

## 6. Pagination Strategies
| Strategy | Format | Pros | Cons | When to Use |
| :--- | :--- | :--- | :--- | :--- |
| **Offset** | `?page=2&limit=10` or `?offset=20` | Simple, easy for admin tools. | Performance degrades on large datasets; "gap" issues during concurrent inserts/deletes. | Small datasets (< 10k rows), internal dashboards. |
| **Cursor** | `?cursor=<base64_hash>` | Consistent results under load; fast index seek. | Cannot jump to specific page number (must follow chain). | Infinite scroll, large datasets (> 50k rows), high-write environments. |

*   **Header:** Include `Link` header for next/prev links (RFC 5988) or custom headers (`X-Total-Count`, `X-Page-Size`).

## 7. Error Response Best Practices
Do not return stack traces to clients. Follow **RFC 7807 (Problem Details)** structure:

```json
{
  "type": "https://api.example.com/errors/validation-error",
  "title": "Validation Failed",
  "status": 422,
  "detail": "The 'email' field is required.",
  "instance": "/v1/users",
  "errors": [
    { "field": "email", "message": "Invalid email format" },
    { "field": "age", "message": "Must be over 18" }
  ]
}
```
*   **HTTP Status:**