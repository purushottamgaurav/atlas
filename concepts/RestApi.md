# 🌐 APIs — Quick Revision

## 1. What is an API?

An **API** is a contract that lets one program talk to another.
A **Web API** does this over HTTP: the client sends a **request**, the server sends back a **response**.

```
Client  ── GET /api/products/1 ──▶  Server
Client  ◀── 200 OK {"id":1,"name":"Laptop"} ──  Server
```

---

## 2. Types of API Styles

| Style | In one line | Data | Use it for |
|---|---|---|---|
| **REST** | Resources (URLs) + HTTP verbs | JSON | Default choice: web & mobile apps |
| **SOAP** | Strict XML messages with a contract (WSDL) | XML | Banking, old enterprise systems |
| **GraphQL** | One endpoint, client picks the fields it wants | JSON | Apps needing flexible data |
| **gRPC** | Call methods on another service, very fast | Binary (Protobuf) | Microservice ↔ microservice |
| **WebSocket** | Connection stays open, both sides talk | Any | Chat, live games |
| **Webhook** | Server calls *your* URL when something happens | JSON | Payment success, GitHub events |

**Same request in each style:**

```http
# REST
GET /api/users/1
```
```graphql
# GraphQL — ask only for what you need
query { user(id: 1) { name email } }
```
```protobuf
// gRPC — define the method in a .proto file
rpc GetUser (UserRequest) returns (UserReply);
```
```xml
<!-- SOAP -->
<soap:Envelope><soap:Body><GetUser><Id>1</Id></GetUser></soap:Body></soap:Envelope>
```

> 💡 **Rule of thumb:** REST for public APIs · gRPC for internal speed · GraphQL for flexible frontends · WebSocket for real-time.

---

## 3. REST Principles (the 6 rules)

1. **Client–Server** — frontend and backend are separate.
2. **Stateless** — every request carries everything needed (e.g., the token). Server keeps no session.
3. **Cacheable** — responses say whether they can be cached.
4. **Uniform Interface** — standard URLs, verbs and status codes.
5. **Layered** — client doesn't know if there's a load balancer or gateway in between.
6. **Code on Demand** *(optional)* — server can send code (like JS).

---

## 4. HTTP Methods

| Method | Does | Idempotent? | Success code |
|---|---|---|---|
| **GET** | Read | ✅ | 200 OK |
| **POST** | Create | ❌ | 201 Created |
| **PUT** | Replace whole object | ✅ | 200 / 204 |
| **PATCH** | Update some fields | ❌ | 200 / 204 |
| **DELETE** | Remove | ✅ | 204 No Content |

**Idempotent** = calling it 10 times has the same effect as calling it once.

**PUT vs PATCH** — user is `{ "name": "Asha", "city": "Pune" }`

```http
PUT   /api/users/1   { "name": "Asha K" }   → city is lost (whole object replaced)
PATCH /api/users/1   { "name": "Asha K" }   → city stays (only name changed)
```

---

## 5. Status Codes

| Code | Meaning | When |
|---|---|---|
| **200** | OK | Request worked |
| **201** | Created | New item created (POST) |
| **204** | No Content | Worked, nothing to return (DELETE) |
| **400** | Bad Request | Invalid input |
| **401** | Unauthorized | Not logged in / bad token |
| **403** | Forbidden | Logged in, but not allowed |
| **404** | Not Found | Item doesn't exist |
| **409** | Conflict | Duplicate (e.g., email already used) |
| **429** | Too Many Requests | Rate limit hit |
| **500** | Server Error | Bug on the server |

> **2xx** = success · **4xx** = client's mistake · **5xx** = server's mistake
> **401** = "Who are you?" · **403** = "I know you, but no."

---

## 6. Designing Good URLs

| ❌ Bad | ✅ Good |
|---|---|
| `GET /getAllUsers` | `GET /users` |
| `POST /createUser` | `POST /users` |
| `POST /deleteUser/1` | `DELETE /users/1` |
| `GET /user/1/order/5` | `GET /users/1/orders/5` |

- Use **nouns**, not verbs — the HTTP method is the verb.
- Use **plural** names: `/users`, `/orders`.
- Filter, sort and page with the **query string**:
  `GET /products?category=books&sort=price&page=2&pageSize=20`
- **Version** your API: `/api/v1/products`

---

## 7. Authentication

| Method | How it's sent | Use |
|---|---|---|
| **API Key** | `X-Api-Key: abc123` | Simple server-to-server |
| **JWT (Bearer token)** | `Authorization: Bearer eyJ...` | Most web & mobile apps |
| **OAuth 2.0** | Get a token from a login provider | "Login with Google/Microsoft" |

**JWT** = `header.payload.signature`. The payload is only encoded, **not encrypted** — never put passwords in it.

---

## 8. ASP.NET Core Example (full CRUD)

```csharp
[ApiController]
[Route("api/v1/products")]
public class ProductsController(IProductService service) : ControllerBase
{
    [HttpGet]                                   // GET /api/v1/products
    public async Task<IActionResult> GetAll()
        => Ok(await service.GetAllAsync());

    [HttpGet("{id}")]                           // GET /api/v1/products/5
    public async Task<IActionResult> GetById(int id)
    {
        var product = await service.GetByIdAsync(id);
        return product is null ? NotFound() : Ok(product);
    }

    [HttpPost]                                  // POST /api/v1/products
    public async Task<IActionResult> Create(Product product)
    {
        var created = await service.CreateAsync(product);
        return CreatedAtAction(nameof(GetById), new { id = created.Id }, created); // 201
    }

    [HttpPut("{id}")]                           // PUT /api/v1/products/5
    public async Task<IActionResult> Update(int id, Product product)
        => await service.UpdateAsync(id, product) ? NoContent() : NotFound();

    [HttpDelete("{id}")]                        // DELETE /api/v1/products/5
    public async Task<IActionResult> Delete(int id)
        => await service.DeleteAsync(id) ? NoContent() : NotFound();
}
```

**Calling another API:** use `IHttpClientFactory`, never `new HttpClient()` for each request (it can run out of sockets).

```csharp
builder.Services.AddHttpClient<WeatherClient>(c => c.BaseAddress = new Uri("https://api.weather.com/"));
```

---

## 9. Top Interview Questions

<details>
<summary><b>What makes an API RESTful?</b></summary>

It follows the REST rules: stateless, client–server, cacheable, uses resource URLs with standard HTTP methods and status codes.
</details>

<details>
<summary><b>PUT vs PATCH?</b></summary>

PUT replaces the whole object. PATCH changes only the fields you send.
</details>

<details>
<summary><b>Which methods are idempotent?</b></summary>

GET, PUT, DELETE. POST is not — calling it twice creates two items.
</details>

<details>
<summary><b>401 vs 403?</b></summary>

401 = not authenticated (no or bad token). 403 = authenticated but no permission.
</details>

<details>
<summary><b>REST vs GraphQL vs gRPC?</b></summary>

REST: simple, standard, good for public APIs. GraphQL: client chooses fields, one endpoint, no over-fetching. gRPC: binary and very fast, best between internal services.
</details>

<details>
<summary><b>REST vs SOAP?</b></summary>

REST is a lightweight style, usually JSON. SOAP is a strict protocol, XML only, with built-in security standards — heavier, used in legacy enterprise systems.
</details>

<details>
<summary><b>Why is REST stateless? What's the benefit?</b></summary>

The server stores no session, so any server can handle any request — easy to scale by adding servers.
</details>

<details>
<summary><b>How do you secure an API?</b></summary>

HTTPS, JWT/OAuth tokens, role-based authorization, input validation, rate limiting, and never returning stack traces in errors.
</details>

<details>
<summary><b>How do you version an API?</b></summary>

Most common: in the URL (`/api/v1/...`). Other options: query string (`?api-version=1`) or a header.
</details>

---

## ⚡ One-Minute Summary

- **REST** = resources + HTTP verbs + status codes, **stateless**.
- **GET** read · **POST** create · **PUT** replace · **PATCH** partial · **DELETE** remove.
- **Idempotent:** GET, PUT, DELETE (not POST).
- **201** created · **204** no content · **400** bad input · **401** not logged in · **403** not allowed · **404** not found · **500** server bug.
- URLs: **plural nouns**, version with **/v1**, filter with **query string**.
- Auth: **JWT Bearer** token in the `Authorization` header.
- **REST** default · **gRPC** internal speed · **GraphQL** flexible · **WebSocket** real-time · **Webhook** event callback · **SOAP** legacy.
