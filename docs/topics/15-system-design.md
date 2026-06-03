[← Previous: Advanced .NET "Plumbing"](14-advanced-plumbing.md) | [🏠 Sitemap](../../README.md)

# 15. Professional API Design & Microservices

In this final section, we move from writing code to **System Design**. We look at how to structure entire applications and ensure they can integrate with other services reliably.

### Monolith vs. Microservices
- **Monolith:** All features (Books, Users, Orders) are in a single code repository and run as one process. Best for small to medium projects due to simplicity and easy deployment.
- **Microservices:** Each feature is a separate, independent application. Best for massive systems where teams need to work independently and scale specific parts of the app.

**Key Trade-off:** Microservices solve scaling and team problems but introduce "Network Complexity" (services failing, data consistency issues).

---

### Professional API Development
Beyond just routing, professional APIs require robust documentation and versioning.

#### 1. API Documentation (Swagger/OpenAPI)
Documentation allows other developers (or your frontend team) to understand how to use your API without reading your source code.
- **Tools:** Swashbuckle or NSwag are the standard .NET libraries.
- **Auto-Generation:** .NET can automatically generate a "Swagger UI" where you can test your endpoints directly in the browser.

#### 2. API Versioning
APIs change over time. Versioning ensures that when you make a "breaking change" (like renaming a field), existing mobile apps or clients don't crash.
- **Strategy:** Usually done via the URL (`/api/v1/books`) or a request header.

---

### Service Integrations
How do different parts of a system talk to each other?

1.  **Synchronous (REST/gRPC):** Service A calls Service B and waits for a response.
2.  **Asynchronous (Messaging):** Service A sends a message to a Queue and moves on (covered in Topic 11).
3.  **Webhooks:** A way for a service to "push" data to another service when an event happens.

**Use Case (Webhooks):** When a customer pays for a book on **Stripe**, Stripe sends a "Webhook" (a POST request) to your BookStore API to notify you that the payment was successful so you can ship the book.

---

### System Design Foundations
When designing a system, always consider:
- **Scalability:** Can your system handle 10x the current users? (Caching, Load Balancing).
- **Availability:** Is your system "Up" 99.9% of the time? (Resilience, Redundancy).
- **Integrity:** Is the data correct and safe? (Validation, DB Normalization).

**To Run:** 
For Microservices, developers often use **API Gateways** (like YARP or Ocelot) which act as a single "Front Door" for all your underlying services.

**Source Link:** [Architect modern web apps with .NET](https://learn.microsoft.com/en-us/dotnet/architecture/modern-web-apps-azure/)
