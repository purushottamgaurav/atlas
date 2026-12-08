# 🔐 Authentication & Authorization — Quick Revision

## 1. AuthN vs AuthZ

| | Authentication (AuthN) | Authorization (AuthZ) |
|---|---|---|
| Question | **Who are you?** | **What can you do?** |
| Example | Login with email + password | Only Admins can delete users |
| Comes | First | After authentication |
| Fails with | **401 Unauthorized** | **403 Forbidden** |

> 🏢 Office analogy: showing your ID card at the gate = **authentication**. Your card opening only certain floors = **authorization**.

---

## 2. Types of Authentication

| Type | How it works | Use |
|---|---|---|
| **Basic Auth** | `Authorization: Basic base64(user:password)` on every request | Internal tools only, over HTTPS |
| **Cookie / Session** | Server stores session, browser sends a cookie | Traditional server-rendered websites (MVC, Razor) |
| **API Key** | `X-Api-Key: abc123` header | Server-to-server, simple public APIs |
| **Token (JWT)** | Server gives a signed token, client sends `Authorization: Bearer <token>` | SPAs (Angular/React), mobile, microservices |
| **OAuth 2.0** | Get an access token from a trusted provider | "Login with Google", third-party access |
| **OpenID Connect** | OAuth 2.0 + user identity | Single Sign-On (Azure AD / Entra ID) |
| **Multi-Factor (MFA)** | Password + something else (OTP, phone app) | Extra security |
| **Certificate (mTLS)** | Both sides prove identity with certificates | High-security service-to-service |

---

## 3. Session vs Token

```
SESSION (stateful)                         TOKEN / JWT (stateless)
1. Login                                   1. Login
2. Server saves session in memory/DB       2. Server creates a signed token
3. Browser gets cookie: SessionId=abc      3. Client stores the token
4. Every request → server looks up abc     4. Every request → server only checks the signature
```

| | Session (Cookie) | Token (JWT) |
|---|---|---|
| Server stores state | ✅ Yes | ❌ No |
| Scaling to many servers | Harder (shared session store) | Easy |
| Logout / revoke | Easy (delete session) | Harder (token valid until expiry) |
| Best for | Websites on one domain | APIs, mobile, microservices |

---

## 4. JWT (JSON Web Token)

A JWT has 3 parts separated by dots: **`header.payload.signature`**

```
eyJhbGciOiJIUzI1NiJ9.eyJzdWIiOiIxIiwicm9sZSI6IkFkbWluIn0.abc123signature
```

| Part | Contains | Example |
|---|---|---|
| **Header** | Algorithm | `{ "alg": "HS256", "typ": "JWT" }` |
| **Payload** | Claims (user info) | `{ "sub": "1", "name": "Asha", "role": "Admin", "exp": 1735689600 }` |
| **Signature** | Proves no one changed it | `HMACSHA256(header + payload, secretKey)` |

> ⚠️ The payload is **Base64-encoded, not encrypted**. Anyone can read it — **never put passwords or secrets in it**.

**Common claims:** `sub` (user id) · `exp` (expiry) · `iat` (issued at) · `iss` (issuer) · `aud` (audience) · `role`

### Access Token + Refresh Token

| | Access Token | Refresh Token |
|---|---|---|
| Lifetime | Short (5–60 min) | Long (days) |
| Used for | Calling APIs | Getting a new access token |
| If stolen | Damage limited by short expiry | Store it securely, can be revoked |

```
Access token expires → client sends refresh token → server returns a new access token (no re-login)
```

---

## 5. OAuth 2.0 & OpenID Connect

**OAuth 2.0** = lets an app access something **on your behalf** without your password.
**OpenID Connect (OIDC)** = OAuth 2.0 + tells the app **who you are** (gives an ID token).

> OAuth = **authorization** (access) · OIDC = **authentication** (identity)

**4 roles:**
- **Resource Owner** — you (the user)
- **Client** — the app wanting access
- **Authorization Server** — issues tokens (Google, Entra ID, Auth0)
- **Resource Server** — the API holding the data

**Authorization Code flow ("Login with Google"):**
```
1. App redirects you to Google's login page
2. You log in and click "Allow"
3. Google redirects back to the app with a short-lived CODE
4. App exchanges the code for an ACCESS TOKEN (server-to-server)
5. App calls the API with: Authorization: Bearer <access token>
```

| Flow | Use |
|---|---|
| **Authorization Code + PKCE** | Web apps, SPAs, mobile (users logging in) |
| **Client Credentials** | Service-to-service (no user) |
| **Refresh Token** | Renew an expired access token |

---

## 6. Types of Authorization

| Type | Checks | Example |
|---|---|---|
| **Role-based (RBAC)** | User's role | `[Authorize(Roles = "Admin")]` |
| **Claims-based** | A claim in the token | User has claim `department = HR` |
| **Policy-based** | Custom rules (can combine roles/claims) | Must be Admin **and** over 18 |
| **Resource-based** | Does the user own this item? | Only the author can edit their post |

---

## 7. ASP.NET Core Example (JWT)

### Setup (`Program.cs`)

```csharp
builder.Services.AddAuthentication(JwtBearerDefaults.AuthenticationScheme)
    .AddJwtBearer(o =>
    {
        o.TokenValidationParameters = new TokenValidationParameters
        {
            ValidateIssuer = true,
            ValidateAudience = true,
            ValidateLifetime = true,
            ValidateIssuerSigningKey = true,
            ValidIssuer = "my-api",
            ValidAudience = "my-app",
            IssuerSigningKey = new SymmetricSecurityKey(Encoding.UTF8.GetBytes(builder.Configuration["Jwt:Key"]!))
        };
    });

builder.Services.AddAuthorization(o =>
    o.AddPolicy("AdminOnly", p => p.RequireRole("Admin")));

app.UseAuthentication();   // 1st: who are you?
app.UseAuthorization();    // 2nd: what can you do?
```

### Creating a token (login)

```csharp
[HttpPost("login")]
public IActionResult Login(LoginRequest request)
{
    var user = userService.Validate(request.Email, request.Password);
    if (user is null) return Unauthorized();

    var claims = new[]
    {
        new Claim(JwtRegisteredClaimNames.Sub, user.Id.ToString()),
        new Claim(ClaimTypes.Name, user.Name),
        new Claim(ClaimTypes.Role, user.Role)
    };
    var key = new SymmetricSecurityKey(Encoding.UTF8.GetBytes(config["Jwt:Key"]!));
    var token = new JwtSecurityToken(
        issuer: "my-api",
        audience: "my-app",
        claims: claims,
        expires: DateTime.UtcNow.AddMinutes(30),
        signingCredentials: new SigningCredentials(key, SecurityAlgorithms.HmacSha256));

    return Ok(new { token = new JwtSecurityTokenHandler().WriteToken(token) });
}
```

### Protecting endpoints

```csharp
[Authorize]                                   // any logged-in user
[HttpGet("profile")]
public IActionResult Profile() => Ok(User.Identity!.Name);

[Authorize(Roles = "Admin")]                  // role-based
[HttpDelete("{id}")]
public IActionResult Delete(int id) => NoContent();

[Authorize(Policy = "AdminOnly")]             // policy-based
[HttpGet("reports")]
public IActionResult Reports() => Ok();

[AllowAnonymous]                              // open to everyone
[HttpGet("public")]
public IActionResult Public() => Ok();
```

> ⚠️ Order matters: `UseAuthentication()` **before** `UseAuthorization()`.

---

## 8. Storing Passwords

- ❌ Never store plain text.
- ❌ Never use encryption (it can be reversed) or fast hashes like MD5 / SHA-1.
- ✅ Use a **slow hash + salt**: **bcrypt**, **PBKDF2**, or **Argon2**.
- In .NET: `PasswordHasher<TUser>` (used by ASP.NET Core Identity).

**Salt** = random value added to each password before hashing, so two users with the same password get different hashes.

---

## 9. Security Best Practices

- ✅ Always use **HTTPS**.
- ✅ Keep access tokens **short-lived**; use refresh tokens.
- ✅ Store secrets (JWT key) in **Azure Key Vault** / user secrets, not in code.
- ✅ In browsers, prefer **HttpOnly, Secure cookies** over `localStorage` (protects from XSS).
- ✅ Enable **MFA** for sensitive accounts.
- ✅ Check the user **owns** the data they ask for (`/orders/42` belongs to them?).
- ✅ Lock accounts / rate-limit after many failed logins.
- ✅ Prefer a trusted provider (Entra ID, Auth0, Identity) over building auth yourself.

---

## 10. Top Interview Questions

<details>
<summary><b>Authentication vs authorization?</b></summary>

Authentication checks who you are (login). Authorization checks what you're allowed to do (roles, policies). Authentication comes first.
</details>

<details>
<summary><b>401 vs 403?</b></summary>

401 = not authenticated (no or invalid token). 403 = authenticated but not permitted.
</details>

<details>
<summary><b>What is a JWT and what are its parts?</b></summary>

A signed token with header (algorithm), payload (claims) and signature (proves it wasn't changed). The server validates the signature without a database lookup — that's why it's stateless.
</details>

<details>
<summary><b>Is a JWT encrypted?</b></summary>

No. It's only Base64-encoded and signed. Anyone can decode and read the payload, so never put sensitive data in it.
</details>

<details>
<summary><b>Session vs token authentication?</b></summary>

Session: server stores state, browser sends a session cookie; easy logout, harder to scale. Token: server stores nothing, client sends a signed token; easy to scale, harder to revoke.
</details>

<details>
<summary><b>Why use refresh tokens?</b></summary>

So access tokens can be short-lived (less damage if stolen) while users don't have to log in again every few minutes.
</details>

<details>
<summary><b>OAuth 2.0 vs OpenID Connect?</b></summary>

OAuth 2.0 is for authorization — giving an app access to resources. OpenID Connect adds authentication on top — an ID token that says who the user is.
</details>

<details>
<summary><b>Which OAuth flow for a SPA? For service-to-service?</b></summary>

SPA / mobile: Authorization Code with PKCE. Service-to-service: Client Credentials.
</details>

<details>
<summary><b>Role-based vs policy-based authorization?</b></summary>

Role-based checks a single role (`Roles = "Admin"`). Policy-based lets you combine any rules — roles, claims, custom logic — in one named policy.
</details>

<details>
<summary><b>How should passwords be stored?</b></summary>

Hashed with a slow algorithm and a unique salt (bcrypt, PBKDF2, Argon2) — never plain text or reversible encryption.
</details>

---

## ⚡ One-Minute Summary

- **AuthN** = who are you (401) · **AuthZ** = what can you do (403).
- **Session** = server stores state (cookie) · **JWT** = stateless signed token (Bearer header).
- JWT = **header.payload.signature** — readable, **not encrypted**.
- **Access token** short-lived · **Refresh token** gets a new one.
- **OAuth 2.0** = access · **OIDC** = identity. SPA → **Auth Code + PKCE**; service → **Client Credentials**.
- Authorization types: **Role**, **Claims**, **Policy**, **Resource**.
- .NET: `AddAuthentication().AddJwtBearer()`, `[Authorize]`, `[AllowAnonymous]`; **UseAuthentication before UseAuthorization**.
- Passwords: **bcrypt / PBKDF2 / Argon2 + salt**, never plain text.
