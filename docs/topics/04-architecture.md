[← Previous: Advanced C# Features](03-advanced.md) | [🏠 Sitemap](../../README.md) | [Next: Data Access (EF Core Deep Dive) →](05-data-access.md)

# 4. Backend & .NET Architecture

In this section, we cover the core architectural patterns and components of an ASP.NET Core Web API, illustrating how our BookStore application handles requests and manages dependencies through a process-oriented lens.

### Async/Await
**Explanation:** Modern backend APIs must be non-blocking to handle high traffic and remain responsive. The `async` and `await` keywords allow the server to release its thread while waiting for an I/O operation (like a database query or external API call) to complete, instead of sitting idle.
**Use Case:** Performing an asynchronous database search for a book without blocking the thread that handles incoming requests.
**Example Code:**
```csharp
public async Task<Book?> GetBookAsync(int id)
{
    // The thread is released here while waiting for the DB
    return await _context.Books.FindAsync(id);
}

// Controller usage
[HttpGet("{id}")]
public async Task<IActionResult> Get(int id)
{
    var book = await _bookService.GetBookAsync(id);
    return book != null ? Ok(book) : NotFound();
}
```
**Source Link:** [Asynchronous programming with async and await](https://learn.microsoft.com/en-us/dotnet/csharp/asynchronous-programming/)

### Parallel Async Patterns (Task.WhenAll)
**Explanation:** While `await` is used for sequential operations, `Task.WhenAll` is critical for high-performance APIs. It allows you to start multiple independent tasks (like multiple DB queries or external API calls) and wait for all of them to finish in parallel, significantly reducing total execution time.
**Use Case:** Fetching a book's core data and its user reviews from different services at the same time.
**Example Code:**
```csharp
public async Task<BookDetailsDto> GetFullBookDetailsAsync(int id)
{
    // Start both tasks but do NOT await them yet (they run in parallel)
    Task<Book?> bookTask = _context.Books.FindAsync(id);
    Task<List<Review>> reviewsTask = _reviewService.GetReviewsForBookAsync(id);

    // Wait for all tasks to complete
    await Task.WhenAll(bookTask, reviewsTask);

    // Results are now available without further waiting
    return new BookDetailsDto(await bookTask, await reviewsTask);
}
```
**Source Link:** [Task.WhenAll Method](https://learn.microsoft.com/en-us/dotnet/api/system.threading.tasks.task.whenall)

### Dependency Injection (DI) Lifetimes
DI is a technique where an object receives other objects that it depends on. In .NET, we must decide how long these objects live relative to the application and request lifecycle.

| Lifetime | Description | BookStore Example |
| :--- | :--- | :--- |
| **Transient** | Created every time they are requested. | `SmsService`, `IEmailService` |
| **Scoped** | Created once per client request (connection). | `BookStoreContext` (EF Core), `IBookRepository` |
| **Singleton** | Created the first time they are requested (or when `Program.cs` runs). | `CacheService`, `AppConfiguration` |

**Lifecycle Diagram:**
```text
Request 1: [---Transient---] [---Transient---]  (2 instances)
           [----------Scoped----------]          (1 instance)
           [-----------------------Singleton-----------------------]

Request 2: [---Transient---] [---Transient---]  (2 new instances)
           [----------Scoped----------]          (1 new instance)
           (same Singleton instance)
```
**Source Link:** [Dependency injection in ASP.NET Core](https://learn.microsoft.com/en-us/aspnet/core/fundamentals/dependency-injection)

### The Middleware Pipeline
Middleware is software assembled into an app pipeline to handle requests and responses. It follows a **"Russian Doll"** model: each piece of middleware can perform logic before and after the next component in the chain.

**The Standard Execution Order:**
1. **Exception Handler** (Catches errors from everything below)
2. **HSTS** (Strict Transport Security)
3. **HTTPS Redirection**
4. **Static Files** (Returns images/CSS early)
5. **Routing** (Matches URL to a Controller)
6. **CORS** (Cross-Origin Resource Sharing)
7. **Authentication** (Who are you?)
8. **Authorization** (What can you do?)
9. **Custom Middleware** (Your business logic)
10. **Endpoints** (Executes the Controller Action)

**Flow Diagram:**
```text
Request  --> [Exc] --> [Auth] --> [Custom] --> [Action]
                                                  |
Response <-- [Exc] <-- [Auth] <-- [Custom] <----- +
```
**Source Link:** [ASP.NET Core Middleware](https://learn.microsoft.com/en-us/aspnet/core/fundamentals/middleware/)

### Routing & Endpoint Definition
**Explanation:** Routing is the process of mapping an incoming HTTP request to a specific handler. Modern .NET provides two primary ways to define these endpoints.
- **Controllers:** The traditional, class-based approach where methods are decorated with attributes like `[HttpGet]`. Ideal for complex APIs with many related actions.
- **Minimal APIs:** A newer, lighter alternative that uses lambdas to define endpoints directly in `Program.cs`. Ideal for microservices or simple, focused endpoints.

**Use Case:** Defining a simple endpoint to retrieve all books.

**Example Code:**
```csharp
// --- The Controller Approach ---
[ApiController]
[Route("api/[controller]")]
public class BooksController : ControllerBase
{
    [HttpGet]
    public async Task<IActionResult> GetAll() => Ok(await _repo.ListAllAsync());
}

// --- The Minimal API Approach (in Program.cs) ---
app.MapGet("/api/books", async (IBookRepository repo) => 
    Results.Ok(await repo.ListAllAsync()));
```
**Source Link:** [Routing in ASP.NET Core](https://learn.microsoft.com/en-us/aspnet/core/fundamentals/routing)

### HTTP Status Codes & REST
REST (Representational State Transfer) uses standard HTTP status codes to make the API **"self-describing."** The client knows the outcome of a request just by looking at the status code without needing to parse the response body for "success" flags.

| Method | Scenario | Status Code | Meaning |
| :--- | :--- | :--- | :--- |
| **GET** | Success | `200 OK` | Resource retrieved successfully. |
| **POST** | Created | `201 Created` | Resource created (returns `Location` header). |
| **PUT/DELETE** | Success (No Body) | `204 No Content` | Action succeeded, nothing to return. |
| **ANY** | Invalid Request | `400 Bad Request` | Client error (e.g., validation failed). |
| **ANY** | Not Found | `404 Not Found` | Resource does not exist. |
| **ANY** | Server Error | `500 Internal Server Error` | Something went wrong on our end. |

**Source Link:** [Web API design best practices](https://learn.microsoft.com/en-us/azure/architecture/best-practices/api-design)

### Logging & Error Handling
Robust applications proactively monitor health and gracefully handle failures to ensure a reliable user experience while maintaining security.

- **Global Exception Handling (Middleware):** The gold standard for backend APIs. A custom middleware is placed at the very beginning of the pipeline to catch unhandled exceptions from any downstream component. It ensures the API returns a consistent, user-friendly error format (like `ProblemDetails`) and, crucially, **prevents leaking sensitive stack trace information** to the client, which could be exploited.
- **Local Try-Catch:** Used surgically when you expect a specific, recoverable error (e.g., a database unique constraint violation) and want to provide a specific business response.

**Example: Global Error Handling vs. Secure Logging**
```csharp
// In your Global Exception Middleware
public async Task InvokeAsync(HttpContext context)
{
    try { await _next(context); }
    catch (Exception ex) {
        _logger.LogError(ex, "An unhandled exception occurred.");
        context.Response.StatusCode = 500;
        await context.Response.WriteAsJsonAsync(new { Error = "A server error occurred. Please try again later." });
    }
}

// In your Controller (Surgical handle)
[HttpDelete("{id}")]
public async Task<IActionResult> DeleteBook(int id)
{
    try {
        await _bookService.DeleteBookAsync(id);
        return NoContent(); 
    }
    catch (BookNotFoundException ex) {
        _logger.LogWarning("Delete failed: Book {Id} not found.", id);
        return NotFound();
    }
}
```
**Source Link:** [Handle errors in ASP.NET Core web APIs](https://learn.microsoft.com/en-us/aspnet/core/web-api/handle-errors)

### Configuration & Options Pattern
**Explanation:** Managing application settings (like connection strings or API keys) should be done securely and type-safely. Instead of injecting the raw `IConfiguration` object everywhere, modern .NET uses the **Options Pattern** to bind configuration sections to strongly-typed C# classes.
- **appsettings.json:** The standard location for environment-specific configuration.
- **IOptions<T>:** The interface used to inject these settings into your services.

**Use Case:** Securely managing a Stripe API key for book payments.

**Example Code:**
```json
// appsettings.json
{
  "StripeSettings": {
    "SecretKey": "sk_test_..."
  }
}
```

```csharp
// The strongly-typed class
public class StripeSettings {
    public string SecretKey { get; set; } = string.Empty;
}

// In Program.cs (Registration)
builder.Services.Configure<StripeSettings>(
    builder.Configuration.GetSection("StripeSettings"));

// In your Service (Injection)
public class PaymentService(IOptions<StripeSettings> options) {
    private readonly StripeSettings _settings = options.Value;
    public void Process() => Console.WriteLine($"Using Key: {_settings.SecretKey}");
}
```
**Source Link:** [Options pattern in ASP.NET Core](https://learn.microsoft.com/en-us/aspnet/core/fundamentals/configuration/options)
