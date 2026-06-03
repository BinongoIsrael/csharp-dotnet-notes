[← Previous: Security: Authentication & Authorization](06-security.md) | [🏠 Sitemap](../../README.md) | [Next: Testing & Reliability →](08-testing-observability.md)

# 7. Real-Time & Communication

In this section, we explore how to enable real-time updates in your application and understand the different architectural styles available for API communication.

### SignalR (Real-Time Functionality)
SignalR is a library for ASP.NET Core that simplifies adding real-time web functionality. It allows server-side code to send asynchronous notifications to client-side web applications instantly. It automatically handles connection management and falls back to other transport protocols (like Long Polling) if WebSockets are unavailable.

**Use Case:** Sending a live notification to all users when a book's stock level is critically low.

**Example Code (The Hub):**
```csharp
public class StockHub : Hub
{
    // Method clients can call
    public async Task SendStockAlert(string bookTitle, int currentStock)
    {
        // Method the server calls on the clients
        await Clients.All.SendAsync("ReceiveStockAlert", bookTitle, currentStock);
    }
}

// In Program.cs
app.MapHub<StockHub>("/stockHub");
```

### API Architectures
Choosing the right communication style is critical for performance and developer experience.

| Style | Best For | Characteristics |
| :--- | :--- | :--- |
| **REST** | Standard Web APIs | Resource-based, stateless, easy to cache, uses standard HTTP verbs. |
| **gRPC** | Internal Microservices | High-performance, binary protocol (Protobuf), contract-first, requires HTTP/2. |
| **GraphQL** | Complex Data Graphs | Client-driven; the client specifies exactly what fields they want, reducing over-fetching. |
| **SignalR** | Live Notifications | Server-to-client push, persistent connections, bidirectional. |

**Summary of gRPC vs. REST:**
While REST is the default for public APIs, gRPC is often preferred for high-speed internal communication between microservices because it uses a compressed binary format instead of JSON.

**Summary of GraphQL:**
GraphQL is ideal when you have deeply nested data structures (e.g., a Book has Authors, who have other Books, who have Reviews) and you want to allow the client to retrieve everything in a single request.

**Source Link:** [Introduction to ASP.NET Core SignalR](https://learn.microsoft.com/en-us/aspnet/core/signalr/introduction)
