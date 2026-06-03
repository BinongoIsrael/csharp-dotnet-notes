[← Previous: Background Tasks & Messaging](11-background-tasks.md) | [🏠 Sitemap](../../README.md) | [Next: Resilience & Fault Tolerance →](13-resilience.md)

# 12. Containerization & Deployment

In this section, we cover how to package your application and its dependencies so they run reliably in any environment, from local development to the production cloud.

### When Should You Dockerize?
This is a common strategic question. The recommended industry practice is split into two parts:
1.  **Backing Services (Day 1):** You should use **Docker Compose** to run your database (SQL Server), cache (Redis), and message queues (RabbitMQ) from the very first day. This saves you from installing heavy software locally on your laptop.
2.  **The Application (During CI/CD Setup):** You should create a `Dockerfile` for your API as soon as you are ready to automate your builds or deploy to a server. However, many developers prefer to do this at project initialization to ensure the development environment perfectly matches production.

---

### Step-by-Step Setup on Windows
Modern .NET development on Windows relies on **WSL 2 (Windows Subsystem for Linux)** for the best Docker performance.

1.  **Enable WSL 2:** Open PowerShell as Administrator and run:
    ```powershell
    wsl --install
    ```
    (Restart your computer if prompted).
2.  **Install Docker Desktop:** Download and install from [docker.com](https://www.docker.com/products/docker-desktop/).
3.  **Configure Integration:** Open Docker Desktop Settings -> Resources -> WSL Integration. Ensure your default distro (e.g., Ubuntu) is toggled **ON**.
4.  **Verify:** Open a terminal and run `docker --version`.

---

### Dockerizing the API
A `Dockerfile` is a text document that contains all the commands a user could call on the command line to assemble an image.

**Example Code (Production-Ready Multi-stage Dockerfile):**
```dockerfile
# Stage 1: Build
FROM mcr.microsoft.com/dotnet/sdk:8.0 AS build
WORKDIR /src
COPY ["BookStore.API.csproj", "./"]
RUN dotnet restore
COPY . .
RUN dotnet publish -c Release -o /app

# Stage 2: Runtime
FROM mcr.microsoft.com/dotnet/aspnet:8.0 AS runtime
WORKDIR /app
COPY --from=build /app .
ENTRYPOINT ["dotnet", "BookStore.API.dll"]
```

---

### Docker Compose (The Full Stack)
Docker Compose allows you to define and run multi-container applications.

**Example Code (`docker-compose.yml`):**
```yaml
services:
  api:
    build: .
    ports:
      - "5000:8080"
    depends_on:
      - db
      - redis

  db:
    image: mcr.microsoft.com/mssql/server:2022-latest
    environment:
      - ACCEPT_EULA=Y
      - MSSQL_SA_PASSWORD=YourStrongPassword123!

  redis:
    image: redis:latest
```
**To Run:** Simply run `docker-compose up` in your project root.

---

### CI/CD (Automation)
**CI (Continuous Integration):** Automatically builds and runs tests every time you push code to GitHub.
**CD (Continuous Deployment):** Automatically deploys the built container to your cloud provider (e.g., Azure or AWS) if the tests pass.

**Use Case:** Using **GitHub Actions** to ensure your BookStore API never breaks the main branch.

**Example (GitHub Action Trigger):**
```yaml
on:
  push:
    branches: [ "main" ]
  pull_request:
    branches: [ "main" ]
```

---

### Deploying for Free
While major cloud providers like Azure and AWS have high costs for production, several platforms offer excellent "Free Tiers" for small projects and learning.

#### Recommended Platforms:
1.  **Render (Easiest for Docker):** Supports deploying directly from a `Dockerfile`.
2.  **Railway:** Offers a "Pay-as-you-go" trial that is very generous for small APIs.
3.  **Neon:** Best for a **Free PostgreSQL** database to pair with your API.

#### Step-by-Step Guide: Deploying to Render
Render is a great choice because it reads your `Dockerfile` automatically.

1.  **Push to GitHub:** Ensure your code (including the `Dockerfile`) is pushed to a GitHub repository.
2.  **Create a New Web Service:** Sign in to [Render](https://render.com) and click **"New" -> "Web Service"**.
3.  **Connect GitHub:** Connect your GitHub account and select your `BookStore.API` repository.
4.  **Set Environment Variables:**
    - Go to the **Environment** tab.
    - Add `ASPNETCORE_ENVIRONMENT` = `Production`.
    - Add your database connection string (e.g., from Neon or a Render database).
5.  **Deploy:** Click **"Create Web Service"**. Render will pull your code, build the Docker image, and host it at a public `.onrender.com` URL.

**Tip:** Free tiers on Render and Railway often "sleep" after inactivity. The first request after a break might take 30 seconds to wake up the server!

**Source Link:** [Dockerize an ASP.NET Core app](https://docs.docker.com/samples/dotnet/)
