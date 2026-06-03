[← Previous: Data Access (EF Core Deep Dive)](05-data-access.md) | [🏠 Sitemap](../../README.md) | [Next: Real-Time & API Styles →](07-real-time.md)

# 6. Security: Authentication & Authorization

In this section, we cover how to protect the BookStore API, ensuring that only authenticated users can access resources and that their actions are restricted based on their permissions.

### Authentication vs. Authorization
- **Authentication (AuthN):** The process of verifying **who** a user is (e.g., checking credentials).
- **Authorization (AuthZ):** The process of verifying **what** an authenticated user is allowed to do (e.g., can they delete a book?).

### JWT-Based Authentication
JSON Web Tokens (JWT) are the industry standard for stateless authentication in Web APIs. The server issues a token upon login, and the client sends it in the `Authorization` header (`Bearer <token>`) for subsequent requests.

**Use Case:** Issuing a token when a customer logs into the BookStore.

**Example Code (Configuration in Program.cs):**
```csharp
builder.Services.AddAuthentication(JwtBearerDefaults.AuthenticationScheme)
    .AddJwtBearer(options =>
    {
        options.TokenValidationParameters = new TokenValidationParameters
        {
            ValidateIssuer = true,
            ValidateAudience = true,
            ValidateLifetime = true,
            ValidIssuer = "BookStoreAPI",
            IssuerSigningKey = new SymmetricSecurityKey(Encoding.UTF8.GetBytes("YourSuperSecretKey123"))
        };
    });
```

### Authorization Patterns
1. **Role-Based Access Control (RBAC):** Users are assigned roles (e.g., `Admin`, `Customer`). Access is granted if the user has the required role.
2. **Policy-Based Authorization:** A more flexible approach where you define complex requirements (e.g., "Must be over 18" or "Must have an EmployeeID claim").

**Use Case:** Restricting the "Delete Book" action to Admins only.

**Example Code:**
```csharp
// Simple Role check
[Authorize(Roles = "Admin")]
[HttpDelete("{id}")]
public async Task<IActionResult> Delete(int id) { ... }

// Using a Custom Policy
[Authorize(Policy = "AtLeast21")]
[HttpGet("restricted-content")]
public IActionResult GetRestricted() { ... }
```

### Security Best Practices
- **HTTPS Only:** Always use `app.UseHttpsRedirection()` to encrypt data in transit.
- **Password Hashing:** Never store plaintext passwords. Use `IPasswordHasher<TUser>` from ASP.NET Core Identity to hash and salt passwords before saving to the database.
- **Rate Limiting:** Protect your API from brute-force attacks or abuse by limiting the number of requests a client can make in a given timeframe.
- **Secret Management:** Use **User Secrets** (for local development) or **Azure Key Vault** (for production) to store sensitive keys. **Never** hardcode secrets or commit them to source control.

**Example Code (Rate Limiting in .NET 7+):**
```csharp
builder.Services.AddRateLimiter(options =>
{
    options.AddFixedWindowLimiter("PublicPolicy", opt =>
    {
        opt.Window = TimeSpan.FromMinutes(1);
        opt.PermitLimit = 100; // Max 100 requests per minute
    });
});

// Applying to an endpoint
[EnableRateLimiting("PublicPolicy")]
[HttpGet]
public async Task<IActionResult> ListBooks() { ... }
```

**Source Link:** [Overview of ASP.NET Core Security](https://learn.microsoft.com/en-us/aspnet/core/security/)
