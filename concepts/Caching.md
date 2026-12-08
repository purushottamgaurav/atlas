# ⚡ Caching — Quick Revision

## 1. What is Caching?

**Caching** = keeping a copy of data somewhere **faster** so you don't fetch or compute it again.

```
Without cache:  Request ──▶ API ──▶ Database (slow, 200 ms)
With cache:     Request ──▶ API ──▶ Cache    (fast, 2 ms)  ✅
```

**Why?** Faster responses · less load on the database · lower cost.
**Trade-off:** data in the cache can become **stale** (out of date).

---

## 2. Where Can You Cache?

| Layer | Example | Stores |
|---|---|---|
| **Browser** | `Cache-Control` header | Pages, images, API responses |
| **CDN** | Azure Front Door, Cloudflare | Static files (JS, CSS, images) near the user |
| **Server (in-memory)** | `IMemoryCache` | Data inside your app's RAM |
| **Distributed** | Redis | Data shared by all servers |
| **Database** | Query plan / buffer cache | Handled by the DB itself |

---

## 3. Types of Cache in .NET

### 3.1 In-Memory Cache (`IMemoryCache`)

Stored in the app's own memory. **Fastest**, but each server has its own copy, and it's lost on restart.

```csharp
builder.Services.AddMemoryCache();

public class ProductService(IMemoryCache cache, AppDbContext db)
{
    public async Task<Product?> GetAsync(int id)
    {
        return await cache.GetOrCreateAsync($"product:{id}", async entry =>
        {
            entry.AbsoluteExpirationRelativeToNow = TimeSpan.FromMinutes(10);
            return await db.Products.FindAsync(id);   // only runs on a cache miss
        });
    }
}
```

### 3.2 Distributed Cache (Redis)

Stored on a **separate server**, so all app instances share it, and it survives app restarts.

```csharp
builder.Services.AddStackExchangeRedisCache(o => o.Configuration = "localhost:6379");

public class ProductService(IDistributedCache cache, AppDbContext db)
{
    public async Task<Product?> GetAsync(int id)
    {
        var key = $"product:{id}";
        var json = await cache.GetStringAsync(key);
        if (json is not null)
            return JsonSerializer.Deserialize<Product>(json);       // cache hit

        var product = await db.Products.FindAsync(id);              // cache miss → DB
        if (product is not null)
            await cache.SetStringAsync(key, JsonSerializer.Serialize(product),
                new DistributedCacheEntryOptions { AbsoluteExpirationRelativeToNow = TimeSpan.FromMinutes(10) });
        return product;
    }
}
```

### 3.3 Output Cache (whole API response)

Caches the **entire HTTP response** of an endpoint.

```csharp
builder.Services.AddOutputCache();
app.UseOutputCache();

app.MapGet("/products", GetProducts).CacheOutput(p => p.Expire(TimeSpan.FromSeconds(60)));
```

### 3.4 HybridCache (.NET 9+)

Memory (fast) **+** Redis (shared) together, in one simple API. It also stops many requests hitting the DB at once.

```csharp
builder.Services.AddHybridCache();

var product = await hybridCache.GetOrCreateAsync($"product:{id}",
    async ct => await db.Products.FindAsync(id, ct));
```

### In-Memory vs Distributed

| | In-Memory | Distributed (Redis) |
|---|---|---|
| Speed | Fastest | Fast (network call) |
| Shared across servers | ❌ | ✅ |
| Survives app restart | ❌ | ✅ |
| Best for | Single server, small data | Multiple servers, load balancers |

---

## 4. Caching Strategies (Patterns)

| Pattern | How it works | Use when |
|---|---|---|
| **Cache-Aside** (most common) | App checks cache → on miss, reads DB and fills cache | Read-heavy data |
| **Read-Through** | Cache itself loads from DB on a miss | Cache library supports it |
| **Write-Through** | Write to cache **and** DB at the same time | Data must always be fresh |
| **Write-Behind** | Write to cache now, DB later (async) | Very high write volume (risk of data loss) |

**Cache-Aside flow:**
```
1. Check cache  → found?  return it ✅ (cache HIT)
2. Not found    → read from DB         (cache MISS)
3. Save to cache → return it
```

---

## 5. Expiration & Eviction

| Term | Meaning |
|---|---|
| **Absolute expiration** | Removed after a fixed time (e.g., 10 minutes) |
| **Sliding expiration** | Timer resets every time it's used (removed if unused for X min) |
| **Eviction** | Cache is full → removes items to make space |
| **LRU** | Evicts the **Least Recently Used** item (most common policy) |
| **TTL** | **Time To Live** — how long an item stays |

> 💡 Combine both: sliding 5 min + absolute 1 hour, so popular items still refresh eventually.

---

## 6. Cache Invalidation

> *"There are only two hard things in computer science: cache invalidation and naming things."* — Phil Karlton

When data changes, the old cached copy must go:

```csharp
public async Task UpdateAsync(Product product)
{
    db.Products.Update(product);
    await db.SaveChangesAsync();
    await cache.RemoveAsync($"product:{product.Id}");   // remove stale copy
}
```

Ways to invalidate: **expire by time (TTL)** · **delete on update** · **publish an event** so all servers clear it.

---

## 7. Common Problems

| Problem | What happens | Fix |
|---|---|---|
| **Stale data** | User sees old data | Short TTL, remove on update |
| **Cache stampede** | Cache expires → 1000 requests hit the DB together | Locking, HybridCache, random TTL |
| **Cache penetration** | Requests for IDs that don't exist always miss | Cache "not found" for a short time |
| **Cache avalanche** | Many keys expire at the same moment | Add random jitter to TTL |

---

## 8. HTTP Caching (Browser / CDN)

```http
Cache-Control: public, max-age=3600     ← anyone can cache for 1 hour
Cache-Control: private, max-age=60      ← only the user's browser
Cache-Control: no-store                 ← never cache (passwords, bank data)
```

**ETag** — a version tag for a response:
```
1. Server → 200 OK,  ETag: "v5"
2. Client → GET again with If-None-Match: "v5"
3. Server → 304 Not Modified (no body sent — saves bandwidth)
```

---

## 9. What to Cache (and What Not To)

✅ **Cache:** product lists, settings, country lists, reports, data that's read often and changes rarely.
❌ **Don't cache:** passwords, payment data, fast-changing data (stock prices), user-specific data in a **shared** cache without the user ID in the key.

---

## 10. Top Interview Questions

<details>
<summary><b>What is caching and why use it?</b></summary>

Storing a copy of data in a faster place to avoid repeating slow work. It makes apps faster and reduces DB load.
</details>

<details>
<summary><b>In-memory vs distributed cache?</b></summary>

In-memory lives inside one app's RAM — fastest but not shared and lost on restart. Distributed (Redis) is a separate server shared by all instances — needed behind a load balancer.
</details>

<details>
<summary><b>What is cache-aside?</b></summary>

App checks the cache first; on a miss, reads from the DB, stores the result in the cache, then returns it.
</details>

<details>
<summary><b>Absolute vs sliding expiration?</b></summary>

Absolute removes the item after a fixed time. Sliding removes it only if it hasn't been used for a set time.
</details>

<details>
<summary><b>How do you keep cache and database in sync?</b></summary>

Remove (or update) the cache key whenever the data changes, and keep a TTL as a safety net.
</details>

<details>
<summary><b>What is a cache stampede?</b></summary>

When a popular key expires and many requests hit the database at once. Fix with locking (only one request reloads), HybridCache, or random expiry times.
</details>

<details>
<summary><b>Why Redis?</b></summary>

In-memory, very fast, shared across servers, supports expiry, and has extra data types (lists, sets, pub/sub).
</details>

---

## ⚡ One-Minute Summary

- Cache = faster copy of data. Trade-off = **stale data**.
- **IMemoryCache** → one server · **Redis** → many servers · **Output cache** → whole response · **HybridCache** → both.
- **Cache-aside**: check cache → miss → DB → save → return.
- **Absolute** = fixed time · **Sliding** = resets on use · **LRU** = remove least used.
- Data changes → **remove the key**.
- Problems: **stale**, **stampede**, **penetration**, **avalanche**.
- HTTP: `Cache-Control`, **ETag → 304 Not Modified**.
- Never cache passwords or payment data.
