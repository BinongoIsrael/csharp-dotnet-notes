[← Previous: Resilience & Fault Tolerance](13-resilience.md) | [🏠 Sitemap](../../README.md) | [Next: Professional API Design & Microservices →](15-system-design.md)

# 14. Advanced .NET "Plumbing"

In this section, we dive into the internal mechanisms of the ASP.NET Core framework that allow you to write cleaner, more maintainable, and monitorable code.

### Advanced Options Pattern
In the Architecture section, we learned how to bind configuration to classes. Professional apps take this further by adding validation and monitoring.
- **Validation:** Ensuring that configuration values are valid at startup (e.g., ensuring a required API key isn't empty).
- **IOptionsMonitor:** Allows your application to react to changes in `appsettings.json` without needing to restart the server.

**Example Code (Validation):**
```csharp
builder.Services.AddOptions<StripeSettings>()
    .BindConfiguration("StripeSettings")
    .Validate(settings => !string.IsNullOrEmpty(settings.SecretKey), "Stripe Key is required.")
    .ValidateOnStart();
```

---

### Filters & Attributes
Filters allow you to run code before or after specific stages in the request processing pipeline. This is ideal for cross-cutting concerns like logging or custom validation.

**Use Case:** Automatically logging how long every API request takes to execute.

**Example Code (Custom Action Filter):**
```csharp
public class LogExecutionTimeFilter : IAsyncActionFilter
{
    public async Task OnActionExecutionAsync(ActionExecutingContext context, ActionExecutionDelegate next)
    {
        var stopwatch = Stopwatch.StartNew();
        
        // Execute the next part of the pipeline (the Controller Action)
        await next();

        stopwatch.Stop();
        Console.WriteLine($"Action {context.ActionDescriptor.DisplayName} took {stopwatch.ElapsedMilliseconds}ms");
    }
}
```

---

### Health Checks
Health Checks are a way for your application to expose its status. Monitoring tools (like Kubernetes or Azure) hit these endpoints to see if the app is "Ready" and "Live."

**Use Case:** Exposing an endpoint that checks if both the API and the SQL Database are healthy.

**Example Code (Registration):**
```csharp
// In Program.cs
builder.Services.AddHealthChecks()
    .AddSqlServer(builder.Configuration.GetConnectionString("DefaultConnection"));

// Mapping the endpoint
app.MapHealthChecks("/health");
```

---

### Congratulations!
You have completed the full 14-topic curriculum. You now have a solid understanding of everything from C# basics to advanced enterprise architectural patterns.

**What's Next?**
- **Architecture:** Explore "Domain-Driven Design" (DDD).
- **DevOps:** Learn about infrastructure as code with Terraform.
- **Frontend:** Learn how to connect this API to a React or Blazor application.

**Source Link:** [ASP.NET Core Filters](https://learn.microsoft.com/en-us/aspnet/core/mvc/controllers/filters)
