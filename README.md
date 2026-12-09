# MGERT Website

**Company website** for MGERT, built with ASP.NET Core MVC.

This project is a server-rendered website that presents the company, its products, and related information. It uses the classic ASP.NET Core MVC structure with Razor views and static assets.

## Main Features

- Multi-page company website
- Sections for company information, products, and electrical panels
- Responsive layout using Bootstrap
- Server-side rendered pages with Razor
- Static assets (images, CSS, JavaScript) served from `wwwroot`

## Technology

- **ASP.NET Core MVC** (.NET 7)
- **Razor** views
- **Bootstrap** and jQuery
- Static file serving

## How to Run

```bash
dotnet restore
dotnet build
dotnet run
```

Or with file watching during development:

```bash
dotnet watch run
```

## Project Structure

- `Controllers/` — MVC controllers
- `Views/` — Razor views
- `wwwroot/` — static files (CSS, JavaScript, images)
- `Program.cs` — application entry point and middleware configuration

The original private development repository is available at:

**[WebMgert](https://github.com/hcm1989/WebMgert)**

## Project Photos

> Screenshots of the website will be added here.

<!-- 
Example:
![Home Page](images/home.png)
*Home page of the MGERT website.*
-->

## Notes

- This is a server-rendered MVC application.
- No database is used in the current version.
- Static images and assets are stored in `wwwroot/images`.

---

*Developed by Hélder Mateus*
