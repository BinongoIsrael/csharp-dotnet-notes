[🏠 Sitemap](../../README.md) | [Next: Object-Oriented Programming (OOP) →](02-oop.md)

# 1. C# Foundations

In this section, we cover the essential building blocks of C# as applied to our BookStore API.

### C# Naming Conventions
Following consistent naming conventions makes your code readable and professional.

| Identifier | Convention | Example |
| :--- | :--- | :--- |
| **Classes, Records, Structs** | **PascalCase** | `BookStore`, `PhysicalBook` |
| **Methods / Functions** | **PascalCase** | `CalculateDiscount`, `SaveBook` |
| **Properties** | **PascalCase** | `Title`, `Price` |
| **Local Variables** | **camelCase** | `bookTitle`, `stockCount` |
| **Method Parameters** | **camelCase** | `originalPrice`, `discount` |
| **Private Fields** | **_camelCase** | `_price`, `_dbContext` |
| **Interfaces** | **IPascalCase** | `IBookRepository` |
| **File Names** | **PascalCase** | `BookService.cs` |

#### The Underscore (`_`) Prefix
**Explanation:** In C#, we prefix **private fields** with an underscore (e.g., `_price`). This is a vital convention because:
1. **Visual Distinction:** It instantly tells you the variable is a class-level dependency or internal state, not a local variable.
2. **Avoiding Collisions:** It prevents naming conflicts with properties or method parameters (e.g., `this.price = price` becomes `_price = price`).

**Example Code:**
```csharp
public class Book
{
    private decimal _price; // Private field (internal state)

    public decimal Price => _price; // Public property (exposed behavior)

    public void UpdatePrice(decimal price) // Parameter (camelCase)
    {
        _price = price; // No 'this.' required due to underscore
    }
}
```

### Variables & Data Types
**Explanation:** Variables are containers for storing data values. In C#, every variable has a specific data type which determines the size and layout of the variable's memory.
**Use Case:** Storing book details like the title, price, and current stock level in the BookStore API.
**Example Code:**
```csharp
string bookTitle = "The C# Player's Guide";
decimal price = 29.99m;
int stockCount = 15;
bool isAvailable = true;
```
**Source Link:** [Types and variables - C# Fundamentals](https://learn.microsoft.com/en-us/dotnet/csharp/fundamentals/types/)

### Nullable Reference Types
**Explanation:** Modern C# uses null-safety features to prevent common runtime crashes (like the infamous `NullReferenceException`). By using the `?` operator (e.g., `string?`), you explicitly tell the compiler and other developers that a variable is allowed to be null.
**Use Case:** Handling optional book details, such as a `Description` or `Subtitle` that might not be provided for every book.
**Example Code:**
```csharp
public class Book
{
    public string Title { get; set; } = string.Empty; // Non-nullable
    public string? Description { get; set; } // Nullable (Optional)
}

Book myBook = new Book { Title = "C# in Depth" };
Console.WriteLine(myBook.Description?.Length ?? 0); // Safe access using ?.
```
**Source Link:** [Nullable reference types](https://learn.microsoft.com/en-us/dotnet/csharp/nullable-references)

### Conditionals
**Explanation:** Conditional statements are used to perform different actions based on different conditions.
**Use Case:** Checking if a book is in stock before allowing a purchase.
**Example Code:**
```csharp
if (stockCount > 0)
{
    Console.WriteLine("Purchase successful!");
    stockCount--;
}
else
{
    Console.WriteLine("Sorry, out of stock.");
}
```
**Source Link:** [Selection statements - if, if-else, and switch](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/statements/selection-statements)

### Loops
**Explanation:** Loops are used to repeat a block of code as long as a specified condition is met.
**Use Case:** Iterating through a list of new arrivals to display them on the storefront.
**Example Code:**
```csharp
string[] newArrivals = { "C# in Depth", "Clean Code", "Pro .NET 8" };

foreach (var book in newArrivals)
{
    Console.WriteLine($"New Arrival: {book}");
}
```
**Source Link:** [Iteration statements - for, foreach, do, and while](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/statements/iteration-statements)

### Arrays
**Explanation:** Arrays are used to store multiple values of the same type in a single variable.
**Use Case:** Managing a list of book categories available in the store.
**Example Code:**
```csharp
string[] categories = { "Programming", "Databases", "Web Development", "Cloud" };
Console.WriteLine($"First category: {categories[0]}");
```
**Source Link:** [Arrays - C# Programming Guide](https://learn.microsoft.com/en-us/dotnet/csharp/programming-guide/arrays/)

### Methods
**Explanation:** A method is a code block that contains a series of statements. It only runs when it is called.
**Use Case:** Calculating a discount on a book's price during a sale event.
**Example Code:**
```csharp
decimal CalculateDiscount(decimal originalPrice, decimal discountPercentage)
{
    return originalPrice - (originalPrice * discountPercentage / 100);
}

decimal salePrice = CalculateDiscount(price, 10); // 10% off
```
**Source Link:** [Methods - C# Programming Guide](https://learn.microsoft.com/en-us/dotnet/csharp/programming-guide/classes-and-structs/methods)

### Modern C# Features
**Explanation:** Recent versions of C# have introduced features that reduce boilerplate and make code more expressive.
- **Records:** Reference types that provide built-in value equality, ideal for immutable data.
- **Primary Constructors:** Allow declaring constructor parameters directly on the class or record declaration line.
- **Pattern Matching:** A concise way to test an expression against a pattern and extract data if it matches.

**Use Case:** Using a record to represent an immutable `BookDto` returned from the API, and pattern matching to handle different discount logic based on a book's category.

**Example Code:**
```csharp
// Record with a Primary Constructor
public record BookDto(int Id, string Title, decimal Price, string Category);

// Pattern Matching
decimal CalculateCategoryDiscount(BookDto book)
{
    return book.Category switch
    {
        "Programming" => book.Price * 0.9m,  // 10% off
        "Fiction" => book.Price * 0.8m,      // 20% off
        _ => book.Price                      // No discount
    };
}
```
**Source Link:** [What's new in C#](https://learn.microsoft.com/en-us/dotnet/csharp/whats-new/csharp-version-history)
