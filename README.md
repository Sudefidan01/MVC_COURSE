# Supermarket Management – Category Module (ASP.NET Core MVC)

Final project of my software development training at **SmartPro Technology** (first year of university).
A small web application built with **ASP.NET Core MVC (.NET 7)** that manages supermarket product categories with full CRUD operations.

## Features
- List all categories in a Bootstrap table
- Add a new category (form with server-side validation)
- Edit an existing category
- Delete a category with a JavaScript confirmation dialog
- Shared form as a partial view (`_Category.cshtml`) reused by both Add and Edit pages

## Technologies
- ASP.NET Core MVC (.NET 7), C#
- Razor views, Tag Helpers, partial views, layout sections
- Bootstrap 5
- In-memory data store (repository class)

## Project Structure
```
Controllers/
  HomeController.cs         -> Home page
  CategoriesController.cs   -> Index, Add (GET/POST), Edit (GET/POST), Delete
Models/
  Category.cs               -> CategoryId, Name, Description
  CategoriesRepository.cs   -> Data access: Get, GetById, Add, Update, Delete
Views/
  Shared/Layout.cshtml      -> Navbar + common page layout
  Categories/Index.cshtml   -> Category table
  Categories/Add.cshtml     -> Add page
  Categories/Edit.cshtml    -> Edit page
  Categories/_Category.cshtml -> Shared form (partial view)
Program.cs                  -> Services, static files, routing
```

## How It Works
1. A request such as `/categories/edit/2` is matched by the default route `{controller}/{action}/{id?}`.
2. `CategoriesController` handles the request and calls `CategoriesRepository`.
3. The controller passes the model to a Razor view, which renders the HTML.
4. On form submit (POST), model binding creates a `Category` object; `ModelState.IsValid` checks validation
   (the `Name` field is required because it is a non-nullable string), then the user is redirected to the list
   (Post/Redirect/Get pattern).

Data access is kept in a separate repository class so the controller does not depend on how data is stored.
Data is currently held in memory, so changes are reset when the application restarts.

## How to Run
```
git clone https://github.com/Sudefidan01/MVC_COURSE.git
cd MVC_COURSE
dotnet run
```
Then open the URL shown in the terminal (e.g. `http://localhost:5270`). Requires the .NET 7 SDK.

## Planned Improvements
- Persist data in SQL Server with Entity Framework Core (DbContext + migrations)
- Introduce an `ICategoryRepository` interface and register it with dependency injection
- Add explicit Data Annotations (`[Required]`, `[StringLength]`) for validation messages
- Use POST + anti-forgery token for delete operations
- Add a Products module related to Categories (one-to-many)

## What I Learned
- MVC architecture and separation of concerns
- Routing, model binding, and server-side validation in ASP.NET Core
- Reusing UI with layouts and partial views
- Structuring data access in a separate layer
