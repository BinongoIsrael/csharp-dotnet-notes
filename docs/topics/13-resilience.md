[← Previous: Containerization & Deployment](12-deployment.md) | [🏠 Sitemap](../../README.md) | [Next: Advanced .NET Plumbing →](14-advanced-plumbing.md)

# 13. Resilience & Fault Tolerance

In this section, we cover how to design your application to survive and recover from failures in external dependencies (like third-party APIs, databases, or microservices).

### Why Resilience Matters
In a distributed system, network glitches and service outages are inevitable. If your BookStore API depends on an external "Payment Gateway," and that gateway goes down for 5 seconds, your application shouldn't crash or keep the user waiting forever. Resilience patterns allow your app to handle these situations gracefully.

### Polly: The Resilience Library
**Polly** is the standard .NET library for defining resilience policies.

#### 1. Retries
Automatically attempts an operation again if it fails due to a transient error (e.g., a temporary network timeout).

#### 2. Circuit Breakers
Monitors for failures. if a service fails too many times, the circuit "trips," and all subsequent calls fail immediately (saving resources) until the service is healthy again.

#### 3. Timeouts
Ensures that a call to a dependency doesn't hang forever, which could otherwise exhaust your server's thread pool.

---

### Use Case: Safe External Payment Calls
Ensuring that calling the external "BookPay" gateway is robust.

**Example Code (Configuring HttpClient with Polly):**
```csharp
// In Program.cs (using Microsoft.Extensions.Http.Resilience)
builder.Services.AddHttpClient("PaymentGateway", client =>
{
    client.BaseAddress = new Uri("https://api.bookpay.com");
})
.AddStandardResilienceHandler(options =>
{
    // Configure specific policies
    options.Retry.MaxRetryAttempts = 3;
    options.Retry.Delay = TimeSpan.FromSeconds(2);
    options.CircuitBreaker.SamplingDuration = TimeSpan.FromSeconds(30);
    options.AttemptTimeout.Timeout = TimeSpan.FromSeconds(5);
});
```

### Implementing a Manual Policy
If you aren't using HttpClient, you can define policies manually.

**Example Code:**
```csharp
var retryPolicy = Policy
    .Handle<HttpRequestException>()
    .WaitAndRetryAsync(3, i => TimeSpan.FromSeconds(Math.Pow(2, i)));

await retryPolicy.ExecuteAsync(async () => 
{
    // Your failing code here
});
```

**Source Link:** [App resilience - .NET Guide](https://learn.microsoft.com/en-us/dotnet/core/resilience/app-resilience)
