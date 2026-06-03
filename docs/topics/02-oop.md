[← Previous: C# Foundations](01-foundations.md) | [🏠 Sitemap](../../README.md) | [Next: Advanced C# Features →](03-advanced.md)

# 2. Object-Oriented Programming (OOP)

In this section, we transition from foundational syntax to the core principles of Object-Oriented Programming, using the BookStore API entities as our model.

### Classes, Objects & Encapsulation
**Explanation:** A **Class** is a blueprint for creating objects, defining their data (fields/properties) and behavior (methods). An **Object** is a specific instance of that blueprint.
- **Access Modifiers:** Control visibility. `public` (accessible everywhere), `private` (class only), `protected` (class and derived), `internal` (assembly only).
- **Properties vs Fields:** **Fields** store data directly (usually `private`). **Properties** provide a flexible mechanism to read, write, or compute the value of a private field, enabling **Encapsulation** (hiding internal state and exposing it safely).

**Use Case:** Ensuring that a `Book`'s price cannot be negative and that its unique ID can only be set during initialization.

**Example Code:**
```csharp
public class Book
{
    // Private backing field
    private decimal _price;

    // Auto-property with restricted setter (Encapsulation)
    public int Id { get; private set; }
    public string Title { get; set; }

    // Property with validation logic (Encapsulation)
    public decimal Price
    {
        get => _price;
        set
        {
            if (value < 0) throw new ArgumentException("Price cannot be negative.");
            _price = value;
        }
    }

    public Book(int id) => Id = id;
}

// Usage
Book myBook = new Book(1) { Title = "Clean Architecture", Price = 45.00m };
```
**Source Link:** [Encapsulation (C# Programming Guide)](https://learn.microsoft.com/en-us/dotnet/csharp/programming-guide/classes-and-structs/properties)

### Inheritance & Polymorphism
**Explanation:** 
- **Inheritance:** Establishes an **"Is-A" relationship** where a derived class inherits members from a base class. It promotes code reuse and logical hierarchy.
- **Abstract Classes:** Defined with the `abstract` keyword, these classes cannot be instantiated and serve as base blueprints. They can contain `abstract` methods that *force* derived classes to provide an implementation.
- **Polymorphism:** Allows objects of different types to be treated as a common base type. Through `virtual` and `override`, derived classes provide specific implementations of base behaviors.

**Use Case:** Modeling `EBook` and `PhysicalBook` which are both types of books but have different display and delivery requirements.

**Example Code:**
```csharp
public abstract class BookBase
{
    public string Title { get; set; }
    
    // Abstract method: MUST be implemented by derived classes
    public abstract void DisplayDetails();
}

public class EBook : BookBase
{
    public string DownloadUrl { get; set; }
    public override void DisplayDetails() => Console.WriteLine($"[E-Book] {Title} - URL: {DownloadUrl}");
}

public class PhysicalBook : BookBase
{
    public double WeightLbs { get; set; }
    public override void DisplayDetails() => Console.WriteLine($"[Physical] {Title} - Weight: {WeightLbs}lbs");
}
```
**Source Link:** [Inheritance in C# and .NET](https://learn.microsoft.com/en-us/dotnet/csharp/fundamentals/object-oriented/inheritance)

### Abstract Classes vs. Interfaces
While both provide a way to define contracts, they serve different architectural purposes:

| Feature | Abstract Class | Interface |
| :--- | :--- | :--- |
| **Relationship** | "Is-A" (Logical hierarchy) | "Can-Do" (Behavioral contract) |
| **Inheritance** | Single class inheritance | Multiple interface implementation |
| **State** | Can contain fields and constants | Cannot contain instance state (fields) |
| **Access Modifiers** | Supports all modifiers | Members are usually `public` |
| **Implementation** | Can provide base functionality | Primarily signatures (modern C# allows defaults) |

**Source Link:** [Abstract and Sealed Classes and Class Members](https://learn.microsoft.com/en-us/dotnet/csharp/programming-guide/classes-and-structs/abstract-and-sealed-classes-and-class-members)

### Composition over Inheritance
**Explanation:** This principle suggests that classes should achieve polymorphic behavior and code reuse by **containing** other objects (composition) rather than inheriting from a base class. This leads to more flexible, loosely coupled systems that are easier to test and modify at runtime.

**Use Case:** Instead of creating a `DiscountedBook` subclass, a `Book` contains a `IDiscountStrategy`. This allows us to change the discount logic dynamically without changing the book's type.

**Example Code:**
```csharp
public interface IDiscountStrategy
{
    decimal ApplyDiscount(decimal price);
}

public class PercentageDiscount : IDiscountStrategy
{
    public decimal ApplyDiscount(decimal price) => price * 0.9m; // 10% off
}

public class Book
{
    public string Title { get; set; }
    public decimal BasePrice { get; set; }
    
    // Composition: The book "has-a" discount strategy
    public IDiscountStrategy DiscountStrategy { get; set; }

    public decimal GetCurrentPrice() => 
        DiscountStrategy?.ApplyDiscount(BasePrice) ?? BasePrice;
}
```
**Source Link:** [Composition vs Inheritance](https://learn.microsoft.com/en-us/dotnet/csharp/fundamentals/object-oriented/inheritance#composition-vs-inheritance)
