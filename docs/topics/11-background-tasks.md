[← Previous: Performance & Scalability (Caching)](10-caching.md) | [🏠 Sitemap](../../README.md) | [Next: Containerization & Deployment →](12-deployment.md)

# 11. Background Tasks & Messaging

In this section, we explore how to handle operations that take a long time to complete or need to run independently of user requests.

### Why Background Processing?
If a user clicks "Buy Now," the API should process the payment and confirm the order instantly. However, sending a confirmation email, generating a PDF invoice, or updating global sales statistics can take several seconds. If you perform these inside the API request, the user has to wait. Background processing allows you to "fire and forget" these tasks.

### Background Services (IHostedService)
ASP.NET Core provides the `BackgroundService` class, which allows you to run long-running tasks in the background of your application.

**Use Case:** A worker that runs every 24 hours to automatically remove "Featured" status from books whose promotion period has ended.

**Example Code:**
```csharp
public class DiscountCleanupWorker(ILogger<DiscountCleanupWorker> logger, IServiceProvider services) 
    : BackgroundService
{
    protected override async Task ExecuteAsync(CancellationToken stoppingToken)
    {
        while (!stoppingToken.IsCancellationRequested)
        {
            logger.LogInformation("Discount Cleanup Worker running at: {time}", DateTimeOffset.Now);

            using (var scope = services.CreateScope())
            {
                var repo = scope.ServiceProvider.GetRequiredService<IBookRepository>();
                await repo.CleanupExpiredDiscountsAsync();
            }

            // Wait 24 hours before running again
            await Task.Delay(TimeSpan.FromHours(24), stoppingToken);
        }
    }
}
```

### Job Schedulers (Hangfire)
While `BackgroundService` is great for simple loops, enterprise apps often use libraries like **Hangfire** or **Quartz.NET**.
- **Persistence:** If the server restarts, Hangfire remembers which jobs were supposed to run and finishes them.
- **Dashboard:** Provides a web UI to see successful, failed, and scheduled jobs.
- **Retries:** Automatically retries failed jobs (e.g., if the email server was temporarily down).

### Message Queues & Messaging
In a microservices architecture, you often need to notify other systems about an event. Instead of calling them directly (which creates tight coupling), you send a message to a **Message Queue** (like **RabbitMQ** or **Azure Service Bus**).

**The Pub/Sub Pattern:**
1.  The BookStore API publishes an "OrderPlaced" message to the queue.
2.  The **Inventory Service** listens for that message and reduces stock.
3.  The **Shipping Service** listens for that message and creates a label.
4.  The API doesn't care who is listening; it just sends the message and moves on.

**Source Link:** [Background tasks with hosted services](https://learn.microsoft.com/en-us/aspnet/core/fundamentals/host/hosted-services)
