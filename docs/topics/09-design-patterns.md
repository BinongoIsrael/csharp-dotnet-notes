[← Previous: Testing & Reliability](08-testing-observability.md) | [🏠 Sitemap](../../README.md) | [Next: Performance & Scalability (Caching) →](10-caching.md)

# 9. Advanced Design & Architecture

In this section, we explore the principles and patterns that allow software to remain maintainable, scalable, and easy to understand as it grows from a simple prototype to a production system.

### SOLID Principles
SOLID is a set of five design principles that make software designs more understandable, flexible, and maintainable.

1.  **S - Single Responsibility:** A class should have only one reason to change.
2.  **O - Open/Closed:** Code should be open for extension but closed for modification.
3.  **L - Liskov Substitution:** Objects of a superclass should be replaceable with objects of its subclasses without breaking the application.
4.  **I - Interface Segregation:** Many client-specific interfaces are better than one general-purpose interface.
5.  **D - Dependency Inversion:** Depend on abstractions, not on concretions (the core of Dependency Injection).

### Clean Architecture
Clean Architecture (also known as Onion or Hexagonal Architecture) separates the code into layers, with the core business logic (Domain) at the center. Dependencies only point inward.

**Standard Layer Structure:**
- **Domain:** Entities, Enums, Exceptions (Zero dependencies).
- **Application:** Interfaces, DTOs, Business logic, Handlers.
- **Infrastructure:** EF Core, External API clients, File system.
- **Presentation (Web API):** Controllers, Middleware, `Program.cs`.

**Use Case:** Ensuring that changing your database from SQL Server to PostgreSQL (Infrastructure) doesn't require changing your book discount logic (Domain/Application).

### Vertical Slice Architecture
While Clean Architecture organizes code by **Technical Layer**, Vertical Slice Architecture organizes code by **Business Feature**. Each feature (e.g., "Add a Book to Cart") has its own self-contained "slice" including the API endpoint, logic, and data access.

**Comparison:**
- **Clean Architecture:** Best for large, complex systems where strict layer separation is required.
- **Vertical Slice:** Best for agility and reducing "jumping between folders" to understand a single feature.

**Visualizing a Vertical Slice Folder Structure:**
```text
Features/
├── Books/
│   ├── GetBook/
│   │   ├── GetBookHandler.cs
│   │   ├── GetBookDto.cs
│   ├── CreateBook/
│   │   ├── CreateBookCommand.cs
│   │   ├── CreateBookValidator.cs
```

### Summary & Next Steps
You have now navigated through the entire BookStore API learning journey, from C# foundations to advanced architectural patterns.

**To continue your journey:**
1.  **Build It:** Start a new .NET Web API and try to implement these patterns one by one.
2.  **Explore Cloud:** Learn how to deploy your API to Azure or AWS.
3.  **Contribute:** Open-source projects are a great way to see these patterns in the wild.

**Source Link:** [Common web application architectures](https://learn.microsoft.com/en-us/dotnet/architecture/modern-web-apps-azure/common-web-application-architectures)
