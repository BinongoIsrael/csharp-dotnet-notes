[← Previous: Backend & .NET Architecture](04-architecture.md) | [🏠 Sitemap](../../README.md) | [Next: Security: Authentication & Authorization →](06-security.md)

# 5. Data Access (EF Core Deep Dive)

In this section, we explore how to interact with databases to persist our BookStore API data, focusing on Entity Framework Core (EF Core) as our primary Object-Relational Mapper (ORM).

### Database Fundamentals
Before using an ORM, it's vital to understand the relational database concepts that power it.
- **Normalization:** The process of organizing data to reduce redundancy and improve integrity (e.g., storing Authors in one table and Books in another, linked by an ID).
- **Indexing:** Creating a special data structure that allows for lightning-fast lookups (e.g., indexing the `Isbn` column so we can find a book without scanning every row).
- **Joins:** Combining rows from two or more tables based on a related column between them.

**Example Code (SQL):**
```sql
-- Creating an Index for performance
CREATE INDEX IX_Books_Isbn ON Books (Isbn);

-- Using an INNER JOIN to combine Book and Author data
SELECT b.Title, a.Name AS AuthorName
FROM Books b
INNER JOIN Authors a ON b.AuthorId = a.Id
WHERE b.Price < 50.00;
```

### DbContext & LINQ Queries
The `DbContext` is the heart of Entity Framework Core. It represents a session with the database and allows you to query and save instances of your entities.
- **Querying with LINQ:** Language Integrated Query allows you to write queries in C# that are converted to optimized SQL by EF Core.

**Example Code:**
```csharp
public class BookStoreContext : DbContext
{
    public DbSet<Book> Books { get; set; }
    public DbSet<Author> Authors { get; set; }
}

// Complex LINQ Query in a Service
var expensiveSciFiTitles = await _context.Books
    .Where(b => b.Genre == "Sci-Fi" && b.Price > 50.00m)
    .OrderByDescending(b => b.Price)
    .Select(b => b.Title) // Projection: Only fetch the Title strings
    .ToListAsync();
```

### EF Core Loading Patterns
Loading related data is a critical aspect of database performance and application behavior.

- **Eager Loading:** Loads related data as part of the initial query using the `.Include()` method. This is best when you know you'll need the related data immediately.
  ```csharp
  // Fetches the book and its associated author in a single SQL JOIN
  var book = await _context.Books
      .Include(b => b.Author)
      .FirstOrDefaultAsync(b => b.Id == id);
  ```
- **Explicit Loading:** Loads related data for an entity that is already in memory. Useful when you only need related data conditionally.
  ```csharp
  var book = await _context.Books.FindAsync(id);
  // ... logic ...
  await _context.Entry(book).Reference(b => b.Author).LoadAsync();
  ```
- **Lazy Loading:** Related data is transparently loaded from the database when the navigation property is accessed. It requires properties to be marked as `virtual` and the `Microsoft.EntityFrameworkCore.Proxies` package. Use with caution to avoid the "N+1" query problem.

**Source Link:** [Loading Related Data - EF Core](https://learn.microsoft.com/en-us/ef/core/querying/related-data/)

### Fluent API vs. Data Annotations
While **Data Annotations** (like `[Required]`) are easy to use for simple validation, the **Fluent API** is preferred for complex configurations and keeping your entity classes clean of database-specific logic.

- **Fluent API (`OnModelCreating`):** Provides the most power and flexibility, allowing you to configure precision, relationships, and keys that aren't possible with annotations.
  ```csharp
  protected override void OnModelCreating(ModelBuilder modelBuilder)
  {
      modelBuilder.Entity<Book>()
          .Property(b => b.Price)
          .HasPrecision(18, 2); // Setting decimal precision for a currency value

      modelBuilder.Entity<Book>()
          .Property(b => b.Title)
          .IsRequired();
  }
  ```

**Source Link:** [Modeling - EF Core](https://learn.microsoft.com/en-us/ef/core/modeling/)

### One-to-Many Relationships
In our BookStore API, an **Author** can have many **Books**, but each book belongs to a single author.

**Entity Classes:**
```csharp
public class Author
{
    public int Id { get; set; }
    public string Name { get; set; }
    public ICollection<Book> Books { get; set; } = new List<Book>();
}

public class Book
{
    public int Id { get; set; }
    public string Title { get; set; }
    public int AuthorId { get; set; } // Foreign Key
    public Author Author { get; set; } // Navigation Property
}
```

**DbContext Configuration:**
```csharp
modelBuilder.Entity<Author>()
    .HasMany(a => a.Books)
    .WithOne(b => b.Author)
    .HasForeignKey(b => b.AuthorId)
    .IsRequired();
```

**Source Link:** [One-to-many relationship - EF Core](https://learn.microsoft.com/en-us/ef/core/modeling/relationships/one-to-many)

### Migrations
Migrations bridge the gap between your C# models and the SQL schema.
- **What `Update-Database` does:** It compares the migrations already applied to the database (tracked in a `__EFMigrationsHistory` table) with the migrations in your project. It then generates and executes the necessary SQL scripts to bring the database schema in line with your code.

**Source Link:** [Migrations Overview - EF Core](https://learn.microsoft.com/en-us/ef/core/managing-schemas/migrations/)

### Repository & Unit of Work Patterns
As applications grow, injecting the `DbContext` directly into every service can lead to code duplication and difficulty in testing. These patterns provide a layer of abstraction.
- **Repository Pattern:** Encapsulates the logic required to access data sources. It centralizes common data access queries.
- **Unit of Work:** Coordinates the work of multiple repositories by creating a single database context shared by all of them. This ensures that when you save changes, all repositories are updated in a single transaction.

**Example Code:**
```csharp
// Repository Interface
public interface IBookRepository {
    Task<Book?> GetByIdAsync(int id);
    Task AddAsync(Book book);
}

// Usage in a Controller (Abstracted from EF Core)
[HttpPost]
public async Task<IActionResult> Create(Book book) {
    await _unitOfWork.Books.AddAsync(book);
    await _unitOfWork.CompleteAsync(); // Saves all changes via Unit of Work
    return CreatedAtAction(nameof(Get), new { id = book.Id }, book);
}
```
**Source Link:** [Design the infrastructure layer - .NET Guide](https://learn.microsoft.com/en-us/dotnet/architecture/microservices/microservice-ddd-cqrs-patterns/infrastructure-persistence-layer-design)
