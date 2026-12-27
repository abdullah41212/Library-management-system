# Library Management System

A REST API for a small library. Members borrow and return books, and publishers and admins manage the catalogue.

Built with ASP.NET Core on .NET 10, Entity Framework Core and SQL Server.

## What it does

- Registers users and logs them in with a JWT. Passwords are hashed with BCrypt.
- Limits actions by role: admin, publisher or user.
- Adds, updates and lists books. Deleting a book marks it as deleted and keeps its loan history.
- Lends a book only when a copy is free, and updates the number of copies on each loan and return.
- Lets a member return only their own loans, and only once.

## Endpoints

| Method | Path | Who can use it |
|---|---|---|
| POST | `/api/auth/register` | Anyone |
| POST | `/login` | Anyone |
| GET | `/api/books/GetAll` | Any logged-in user |
| POST | `/api/books/AddBook` | Publisher, admin |
| PUT | `/api/books/Update` | Publisher, admin |
| POST | `/Delete?id={bookId}` | Publisher, admin |
| POST | `/api/books/LoanBook` | User |
| POST | `/api/books/ReturnBook?loanID={loanId}` | User |

## Run it

You need the .NET 10 SDK and SQL Server Express.

1. Set your own signing key, at least 32 characters long:

   ```
   dotnet user-secrets init
   dotnet user-secrets set "Jwt:Key" "<your key>"
   ```

2. If your SQL Server isn't `localhost\SQLEXPRESS`, change `DefaultConnection` in `appsettings.json`.
3. Create the database and start the API:

   ```
   dotnet tool install --global dotnet-ef
   dotnet ef database update
   dotnet run --launch-profile https
   ```

4. Open `https://localhost:7045/swagger`, or use the sample requests in `Library-management-system.http`.

## How it's organised

- `Controllers`: routes and HTTP responses
- `Services`: the rules for users, books, loans and tokens
- `Models/database`: tables and the EF Core context
- `DTOs`: what the API accepts and returns

## What I'd do next

- Stop people from choosing the admin or publisher role when they register
- Handle two people borrowing the last copy at the same moment
- Add automated tests
