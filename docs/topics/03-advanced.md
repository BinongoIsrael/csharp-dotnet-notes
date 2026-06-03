[← Previous: Object-Oriented Programming (OOP)](02-oop.md) | [🏠 Sitemap](../../README.md) | [Next: Backend & .NET Architecture →](04-architecture.md)

# 3. Advanced C# Features

In this section, we explore advanced language features that enable cleaner, more maintainable, and highly flexible code for the BookStore API.

### Collections
**Explanation:** Collections are used to group objects and move data efficiently between your database and your application code. In backend development, you'll constantly work with `List<T>` (for ordered sequences), `Dictionary<TKey, TValue>` (for fast lookups by key), and `IEnumerable<T>` (the base interface for iterating over data).
**Use Case:** Retrieving a list of all books from the database or creating a dictionary to quickly find a book by its ISBN.
**Example Code:**
```csharp
// List for sequential data
List<Book> bookList = new List<Book>();

// Dictionary for O(1) lookups
Dictionary<string, Book> bookCatalog = new();
bookCatalog.Add("978-0132350884", new Book { Title = "Clean Code" });

// IEnumerable for returning read-only data
public IEnumerable<Book> GetTopSellers() => bookList.Take(5);
```
**Source Link:** [Collections and Data Structures](https://learn.microsoft.com/en-us/dotnet/standard/collections/)

### Generics & Constraints
**Explanation:** Generics allow you to define classes, interfaces, and methods with placeholders for the types they use. **Generic Constraints** refine these placeholders, ensuring the types used meet specific requirements (e.g., must be a class, must have a parameterless constructor).
**Use Case:** Standardizing all API responses using a single `ApiResponse<T>` wrapper, ensuring every endpoint returns a consistent JSON structure.
**Example Code:**
```csharp
// Standardized API Response Wrapper
public class ApiResponse<T>
{
    public bool Success { get; set; }
    public T? Data { get; set; }
    public string? Message { get; set; }
}

// Usage in a Repository or Controller
public ApiResponse<Book> GetBook(int id)
{
    var book = _repo.Find(id);
    return new ApiResponse<Book> { Success = true, Data = book };
}
```
**Source Link:** [Generics in C#](https://learn.microsoft.com/en-us/dotnet/csharp/fundamentals/types/generics)

### LINQ Operator Catalog
**Explanation:** Language Integrated Query (LINQ) is a powerful set of technologies based on the integration of query capabilities directly into the C# language.

#### **1. Filtering**
*   `Where`: Filters a sequence based on a predicate.
*   `OfType`: Filters elements based on a specified type.
```csharp
// Get all books cheaper than $30
var cheapBooks = books.Where(b => b.Price < 30.00m);

// From a mixed list of items, get only the PhysicalBooks
var physicalOnly = items.OfType<PhysicalBook>();
```

#### **2. Projection**
*   `Select`: Projects each element into a new form.
*   `SelectMany`: Flattens a sequence of sequences (e.g., Author -> Books -> single list of Books).
```csharp
// Get just the titles of all books
var titles = books.Select(b => b.Title);

// Flatten authors' book collections into a single list
var allBooksFromAuthors = authors.SelectMany(a => a.Books);
```

#### **3. Ordering**
*   `OrderBy` / `OrderByDescending`: Sorts elements in ascending or descending order.
*   `ThenBy` / `ThenByDescending`: Performs a secondary sort.
*   `Reverse`: Reverses the order of elements.
```csharp
// Sort books by Price (Asc) then by Title (Desc)
var sortedCatalog = books.OrderBy(b => b.Price)
                         .ThenByDescending(b => b.Title);

// Reverse the order of a list
var reversedBooks = books.Reverse<Book>();
```

#### **4. Grouping & Aggregating**
*   `GroupBy`: Groups elements that share a common key.
*   `Count`, `Sum`, `Average`, `Min`, `Max`: Performs math/counting on sequences.
```csharp
// Group books by Genre and count them
var genreCounts = books.GroupBy(b => b.Genre)
                       .Select(g => new { Genre = g.Key, Count = g.Count() });
```

#### **5. Element Operators**
*   `First` / `FirstOrDefault`: Returns the first element (or default if empty).
*   `Single` / `SingleOrDefault`: Returns the only element; throws if more than one exists.
```csharp
// Get the first book in the list (throws if empty)
var first = books.First();

// Safely get the first book starting with 'A' (returns null if none found)
var maybeBook = books.FirstOrDefault(b => b.Title.StartsWith("A"));

// Get the unique book with a specific ISBN (throws if multiple or none found)
var unique = books.Single(b => b.Isbn == "123-456");
```

#### **6. Quantifiers**
*   `Any`: Checks if any elements match a condition.
*   `All`: Checks if all elements match a condition.
*   `Contains`: Checks if a sequence contains a specific element.
```csharp
// Check if we have ANY books out of stock
bool hasOutofStock = books.Any(b => b.StockCount == 0);

// Check if ALL books are priced above $10
bool allPremium = books.All(b => b.Price > 10.00m);

// Check if a specific book object is in our collection
bool isStocked = books.Contains(myBook);
```

**Source Link:** [LINQ (Language Integrated Query)](https://learn.microsoft.com/en-us/dotnet/csharp/programming-guide/concepts/linq/)

### Modern Delegates: Func, Action, and Predicate
**Explanation:** In modern .NET, pre-defined delegate types are preferred over custom ones to promote consistency and reduce boilerplate.
*   `Func<T, TResult>`: A method that takes arguments and returns a value.
*   `Action<T>`: A method that takes arguments but returns `void`.
*   `Predicate<T>`: A method that takes one argument and returns a `bool`.
**Use Case:** Decoupling logic by passing behaviors as parameters without declaring custom delegate types.
**Example Code:**
```csharp
// Using Predicate<Book> instead of a custom delegate
public List<Book> FindBooks(List<Book> books, Predicate<Book> match)
{
    return books.FindAll(match);
}

// Usage with Lambda
var scifi = FindBooks(allBooks, b => b.Genre == "Sci-Fi");
```
**Source Link:** [Lambda expressions](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/operators/lambda-expressions)

### Extension Methods
**Explanation:** Extension methods allow you to "add" methods to existing types without creating a new derived type or modifying the original type. This promotes clean, fluent syntax and deeper "educational" utility by keeping core types lean while adding context-specific functionality.
**Use Case:** Adding a `.ToCurrency()` method to the `decimal` type to consistently format prices across the API.
**Example Code:**
```csharp
public static class DecimalExtensions
{
    public static string ToCurrency(this decimal amount)
    {
        return $"${amount:N2}";
    }
}

// Usage
decimal price = 29.99m;
string formattedPrice = price.ToCurrency(); // "$29.99"
```
**Source Link:** [Extension Methods](https://learn.microsoft.com/en-us/dotnet/csharp/programming-guide/classes-and-structs/extension-methods)

### Attributes
**Explanation:** Attributes provide a powerful way of associating metadata (data about data) with code elements like classes, properties, and methods. In .NET, they are used to "decorate" code and tell the framework how to handle specific logic (e.g., routing, security, or validation).
**Use Case:** Using `[ApiController]` to enable API-specific behaviors, `[HttpGet]` to define the HTTP verb, and `[Authorize]` to restrict access to authenticated users.
**Example Code:**
```csharp
[ApiController]
[Route("api/[controller]")]
public class BooksController : ControllerBase
{
    [HttpGet] // Defines this as a GET endpoint
    [Authorize(Roles = "Admin")] // Only Admins can access
    public IActionResult GetAdminReport() => Ok();
}
```
**Source Link:** [Attributes (C# Programming Guide)](https://learn.microsoft.com/en-us/dotnet/csharp/programming-guide/concepts/attributes/)
