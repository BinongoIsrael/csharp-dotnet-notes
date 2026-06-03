[← Previous: Advanced Design & Architecture](09-design-patterns.md) | [🏠 Sitemap](../../README.md) | [Next: Background Tasks & Messaging →](11-background-tasks.md)

# 10. Performance & Scalability (Caching)

In this section, we explore how to optimize your application by reducing unnecessary work for your database and your server's processor.

### Why Cache?
As your application grows, your database will eventually become a bottleneck. Frequent, identical queries for data that doesn't change often (like a list of genres or a popular book's details) consume resources and increase response times. Caching allows you to serve this data instantly.

### In-Memory Caching
In-memory caching stores data in the memory of the web server itself. It is the fastest form of caching but is limited to a single server instance.

**Use Case:** Caching the "Top 10 Best Sellers" list for 30 minutes, since this list is expensive to calculate but doesn't change every second.

**Example Code (`IMemoryCache`):**
```csharp
public class BookService(IMemoryCache cache, IBookRepository repo)
{
    public async Task<List<Book>> GetTopSellersAsync()
    {
        const string cacheKey = "top_sellers";

        // Try to get data from cache
        if (!cache.TryGetValue(cacheKey, out List<Book>? topSellers))
        {
            // If not in cache, fetch from DB
            topSellers = await repo.GetTopSellersFromDbAsync();

            // Set cache options (absolute expiration)
            var cacheOptions = new MemoryCacheEntryOptions()
                .SetAbsoluteExpiration(TimeSpan.FromMinutes(30));

            // Save to cache
            cache.Set(cacheKey, topSellers, cacheOptions);
        }

        return topSellers!;
    }
}
```

### Distributed Caching (Redis)
In a modern cloud environment, you often have multiple instances of your application running (load balancing). If each instance has its own in-memory cache, they might show different data. **Distributed Caching** (usually using **Redis**) stores data in an external service that all app instances share.

**Key Interface:** `.NET` provides the `IDistributedCache` interface to interact with Redis or SQL Server as a cache provider.

**Example Code (Configuration in Program.cs):**
```csharp
builder.Services.AddStackExchangeRedisCache(options =>
{
    options.Configuration = builder.Configuration.GetConnectionString("Redis");
    options.InstanceName = "BookStore_";
});
```

### Cache Patterns
1.  **Cache-Aside (Most Common):** The application first checks the cache. If the data is missing (a "cache miss"), it fetches it from the DB and saves it back to the cache for future requests.
2.  **Write-Through:** The application writes data to the cache and the database simultaneously. This ensures the cache is never stale but adds latency to write operations.

### The Hardest Problem: Cache Invalidation
Deciding **when** to remove or update data in the cache is notoriously difficult. If you update a book's price in the DB, but the old price is still in the cache, customers will see the wrong price. Strategies include:
- **Time-to-Live (TTL):** Letting the cache expire naturally after a few minutes.
- **Manual Eviction:** Explicitly calling `cache.Remove(key)` when data is updated.

**Source Link:** [Cache in ASP.NET Core](https://learn.microsoft.com/en-us/aspnet/core/performance/caching/memory)
