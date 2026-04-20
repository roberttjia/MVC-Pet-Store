# MVC Pet Store

A sample ASP.NET MVC 5 application built with .NET Framework 4.8, Entity Framework 6, and SQL Server LocalDB. This project is used as a test subject for database migration tooling (SQL Server → PostgreSQL/Npgsql).

## Features

- Pet listing and details with adoption applications
- ASP.NET Identity authentication with role-based access (Manager/User)
- Lookup tables for Color, Gender, and PetType
- Entity Framework Code First with migrations

## Prerequisites

- Visual Studio 2022 (or later)
- .NET Framework 4.8 targeting pack
- SQL Server LocalDB

## Getting Started

1. Open `MVC-Pet-Store.sln` in Visual Studio
2. Restore NuGet packages
3. Run `Update-Database` from the Package Manager Console (or just build and run — the `.mdf` file is included)
4. Press F5 to launch

## Database

The app uses SQL Server LocalDB with the database file stored in `App_Data/`. The schema is managed via EF6 Code First migrations in the `Migrations/` folder.

## License

This project is provided as-is for testing and educational purposes.
