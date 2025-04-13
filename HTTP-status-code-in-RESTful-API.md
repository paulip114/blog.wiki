## 🧭 1. When to return what HTTP status code in RESTful API

Here’s a **cheat sheet** of common HTTP status codes and **when to use them** in a REST API:

| Code | Meaning                    | When to Use It                                                  |
|------|-----------------------------|------------------------------------------------------------------|
| `200 OK` | ✅ Success               | Successful GET, PUT, PATCH, or DELETE.                          |
| `201 Created` | ✅ Resource created | After successful POST creating a resource.                     |
| `204 No Content` | ✅ Success, no data | Successful DELETE or update with no response body.              |
| `400 Bad Request` | ❌ Client error | Malformed request (e.g., missing fields, wrong format).         |
| `401 Unauthorized` | ❌ Not authenticated | User not logged in or missing token.                         |
| `403 Forbidden` | ❌ Authenticated, but no access | User is logged in, but not allowed to do this.        |
| `404 Not Found` | ❌ Resource missing | Resource (user, file, etc.) doesn’t exist.                    |
| `409 Conflict` | ❌ Resource conflict | Duplicate email, username taken, etc.                         |
| `422 Unprocessable Entity` | ❌ Validation failed | Data is well-formed but semantically incorrect.                |
| `500 Internal Server Error` | ❌ Server crash | Bug or unhandled server error.                                 |
| `503 Service Unavailable` | ❌ Server overloaded or down | Often temporary, like for maintenance.                        |

---

## 🧪 Examples

```http
POST /users
> 201 Created

GET /users/9999
> 404 Not Found

DELETE /files/abc
> 204 No Content

POST /login (wrong password)
> 401 Unauthorized
```

---

## 💡 2. RESTful is *Stateless*, so why HTTP status codes?

**Stateless** means:
> The server does **not store session info** about the client between requests.

But HTTP status codes are:
> A **per-request response**, just like the response body.

So they are **completely compatible** with statelessness.

### 🔄 Example

You can send a request:
```http
GET /profile
Authorization: Bearer xxx
```

The server doesn't store anything about the client in memory, but it **still replies**:
```http
200 OK
{ "name": "Paul" }
```

Or, if the token is wrong:
```http
401 Unauthorized
```

So the **status code describes what happened in *this* request only**. It doesn't require server-side memory of previous requests.

---

## ✅ Summary

- REST is **stateless**, but each request gets its **own status code** response.
- HTTP status codes = way to tell the client **what happened**.
- They’re **essential for proper API communication**, just like response data.
