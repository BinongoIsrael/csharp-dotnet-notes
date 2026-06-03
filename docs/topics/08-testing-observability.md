[← Previous: Real-Time & Communication](07-real-time.md) | [🏠 Sitemap](../../README.md) | [Next: Advanced Design & Architecture →](09-design-patterns.md)

# 8. Testing & Reliability

In this section, we cover how to build robust, observable, and verifiable applications using industry-standard testing frameworks and logging practices.

### Logging & Observability
**Observability** is the ability to understand the internal state of your system by looking at the data it produces. In .NET, we use `ILogger` for basic logging and **Serilog** for structured logging.

- **Structured Logging:** Instead of logging raw strings, we log data as key-value pairs. This allows tools (like Seq, ELK, or Azure Insights) to easily filter and search logs.

**Use Case:** Logging a "Purchase Failed" event with the specific `BookId` and `ErrorReason` as searchable metadata.

**Example Code (Serilog Configuration):**
```csharp
Log.Logger = new LoggerConfiguration()
    .WriteTo.Console()
    .WriteTo.File("logs/log-.txt", rollingInterval: RollingInterval.Day)
    .CreateLogger();

// Usage in a Service
_logger.LogWarning("Order processing failed for Book {BookId}. Reason: {Reason}", bookId, "Insufficient Stock");
```

### Global Error Handling
As discussed in the Architecture section, a global middleware ensures consistent API responses. It acts as a safety net to catch unhandled exceptions, log them securely, and return a standardized `ProblemDetails` object to the client.

**Example Code (Global Exception Middleware):**
```csharp
app.UseExceptionHandler(exceptionHandlerApp =>
{
    exceptionHandlerApp.Run(async context =>
    {
        context.Response.StatusCode = StatusCodes.Status500InternalServerError;
        context.Response.ContentType = MediaTypeNames.Application.Json;

        var exceptionHandlerPathFeature = context.Features.Get<IExceptionHandlerPathFeature>();
        
        // Securely log the full exception
        Log.Error(exceptionHandlerPathFeature?.Error, "An unhandled error occurred.");

        // Return a safe, sanitized message to the client
        await context.Response.WriteAsJsonAsync(new { 
            Status = 500, 
            Message = "Internal Server Error. Please contact support." 
        });
    });
});
```

### Automated Testing
Testing ensures that your code works as expected and prevents future changes from breaking existing functionality.

- **Unit Tests:** Test a single "unit" of code (like a method) in isolation. We use **xUnit** as the framework and **Moq** to simulate dependencies.
- **Integration Tests:** Test how different parts of the system work together (e.g., API endpoint -> Service -> Database).

**Use Case:** Verifying that the `BookService.ApplyDiscount` method calculates the correct price.

**Example Code (xUnit + Moq):**
```csharp
[Fact]
public void ApplyDiscount_ValidPercentage_ReturnsDiscountedPrice()
{
    // Arrange
    var service = new BookService();
    decimal originalPrice = 100m;
    decimal discount = 10m;

    // Act
    var result = service.CalculateSalePrice(originalPrice, discount);

    // Assert
    Assert.Equal(90m, result);
}
```

### The Testing Pyramid & AAA Pattern
The **Testing Pyramid** suggests that you should have many fast, isolated unit tests at the bottom, fewer integration tests in the middle, and even fewer end-to-end tests at the top.

When writing tests (especially Unit Tests), the **AAA (Arrange, Act, Assert)** pattern is the industry standard for keeping tests readable.

- **Arrange:** Set up the initial state (create objects, set up mocks).
- **Act:** Call the method you want to test.
- **Assert:** Verify the result or behavior.

**Example Code (AAA Pattern):**
```csharp
[Fact]
public void CalculateSalePrice_ValidDiscount_ReturnsCorrectValue()
{
    // Arrange
    var service = new PricingService();
    var book = new Book { Price = 100m };

    // Act
    var result = service.CalculateSalePrice(book, 10m); // 10% off

    // Assert
    Assert.Equal(90m, result);
}
```

### Advanced Mocking (Moq Deep Dive)
Real-world services depend on other services, databases, or external APIs. To test a service in isolation, we "mock" its dependencies. **Moq** is the standard library for this in .NET.

**Use Case:** Testing that a `BookService` throws an exception when it tries to delete a book that doesn't exist in the repository.

**Example Code (Mocking a Repository):**
```csharp
[Fact]
public async Task DeleteBookAsync_BookNotFound_ThrowsException()
{
    // Arrange
    var mockRepo = new Mock<IBookRepository>();
    
    // Configure the mock: When GetByIdAsync is called with ANY int, return null.
    mockRepo.Setup(repo => repo.GetByIdAsync(It.IsAny<int>()))
            .ReturnsAsync((Book?)null);

    var service = new BookService(mockRepo.Object);

    // Act & Assert
    await Assert.ThrowsAsync<BookNotFoundException>(() => service.DeleteBookAsync(99));
    
    // Verify that Delete was NEVER called on the repository
    mockRepo.Verify(repo => repo.DeleteAsync(It.IsAny<Book>()), Times.Never);
}
```

### Integration Testing (WebApplicationFactory)
Unit tests don't catch routing errors, middleware misconfigurations, or database mapping issues. **Integration Tests** spin up your entire application in memory to test the full request pipeline.

Using `WebApplicationFactory`, you can create an in-memory `HttpClient` that makes requests to your API just like a real user.

**Use Case:** Verifying that the `GET /api/books` endpoint returns a 200 OK status.

**Example Code (Integration Test):**
```csharp
// The class implements IClassFixture to share the setup across multiple tests
public class BooksApiTests : IClassFixture<WebApplicationFactory<Program>>
{
    private readonly HttpClient _client;

    public BooksApiTests(WebApplicationFactory<Program> factory)
    {
        // Creates a client that points to the in-memory test server
        _client = factory.CreateClient();
    }

    [Fact]
    public async Task GetBooks_ReturnsSuccessStatusCode()
    {
        // Act
        var response = await _client.GetAsync("/api/books");

        // Assert
        response.EnsureSuccessStatusCode(); // Throws if not 200-299
        Assert.Equal("application/json; charset=utf-8", response.Content.Headers.ContentType?.ToString());
    }
}
```
*Note: For testing the database, you can configure the WebApplicationFactory to replace your real SQL DbContext with an In-Memory Database or a Testcontainers SQL instance.*

### Structured Logging & Correlation IDs
In a microservices or highly concurrent environment, logs from hundreds of different users interleave. If a user reports an error, how do you find *their* specific logs?

A **Correlation ID** is a unique identifier generated at the start of a request and passed along to all logs and downstream services.

**Use Case:** A custom middleware reads a `X-Correlation-ID` header from the request (or generates a new Guid). It then pushes this ID into the Serilog `LogContext` so every log in that request shares the same ID.

**Example Code (Correlation ID Middleware):**
```csharp
public class CorrelationIdMiddleware
{
    private readonly RequestDelegate _next;

    public CorrelationIdMiddleware(RequestDelegate next) => _next = next;

    public async Task InvokeAsync(HttpContext context)
    {
        var correlationId = context.Request.Headers["X-Correlation-ID"].FirstOrDefault() ?? Guid.NewGuid().ToString();
        
        // Ensure the ID is returned in the response so the client knows it
        context.Response.Headers.Append("X-Correlation-ID", correlationId);

        // Push the property into Serilog's context
        using (LogContext.PushProperty("CorrelationId", correlationId))
        {
            await _next(context);
        }
    }
}
```
*When searching logs in Seq or Azure Insights, you can now query: `CorrelationId = 'abc-123'` to see the entire lifecycle of a single request.*

**Source Link:** [Integration tests in ASP.NET Core](https://learn.microsoft.com/en-us/aspnet/core/test/integration-tests)
