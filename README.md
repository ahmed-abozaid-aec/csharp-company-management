# Company Management System

![C#](https://img.shields.io/badge/C%23-239120?style=flat-square)
![.NET 10](https://img.shields.io/badge/.NET-10-512BD4?style=flat-square)
![EF Core 10](https://img.shields.io/badge/EF%20Core-10.0.3-6C3FC5?style=flat-square)
![SQLite](https://img.shields.io/badge/SQLite-003B57?style=flat-square)

A C# console app that manages a small company database: departments, employees, projects, and which employees work on which project. The data is kept in a local SQLite file through Entity Framework Core (code first, with migrations).

*Individual project. ITI BIM Automation Developer program, final project of the C# course.*

![Adding an employee (age 17 is refused), the employee list, assigning an employee to a project, the project list, and a refused delete](evidence/screenshots/company-management-demo.gif)

*The same demo as a [30-second video](evidence/demo/company-management-demo.mp4).*

<!-- After the YouTube upload (Unlisted), replace this comment with:
*A 1-minute 21-second walkthrough with captions: [watch on YouTube](https://youtu.be/<id>).* -->
<!-- At go-live (page Public), add:
*Case study with the full story: [ahmed20abozaid24-sudo.github.io/company-management](https://ahmed20abozaid24-sudo.github.io/company-management/).* -->

## The problem

The assignment: model a company with at least three entities (Employee, Department, Project), link them with real relationships (one-to-many and many-to-many), and give the user Add, Update, Delete and Display for each one. It should work from one console screen that loops back to the menu, and it should never crash on bad input or a database error.

## What it does

- **Departments, employees and projects:** Add, Update, Delete and Display All for each one, which makes 12 operations.
- **Assign Employee To Project**, the 13th operation. It checks that both Ids exist and refuses the same pair twice.
- **Display screens** join the related data: each employee with their department name, each department with its employee count, each project with its assigned-employee count.
- **Database setup:** on the first start the app creates the database next to the program and applies the migration (`Database.Migrate()`). The data stays there for the next run.

![The main menu](evidence/screenshots/company-management-menu.png)

![The employee list with age, salary and department](evidence/screenshots/company-management-employees.png)

## How it fits together

![The console menus call the input readers; AppDbContext (EF Core, code first) saves each change to company.db in SQLite. Below: the delete rules, the many-to-many join and the salary stored as TEXT](evidence/diagram/company-management-diagram.png)

## Data model

Four tables, created by one EF Core migration (`InitialCreate`):

```mermaid
erDiagram
    Departments ||--o{ Employees : "1:N, delete restricted"
    Employees ||--o{ EmployeeProjects : "cascade"
    Projects ||--o{ EmployeeProjects : "cascade"
    Departments {
        int Id PK
        string Name "required, max 100"
    }
    Employees {
        int Id PK
        string FullName "required, max 150"
        int Age
        decimal Salary "stored as TEXT"
        int DepartmentId FK
    }
    Projects {
        int Id PK
        string Name "required, max 150"
    }
    EmployeeProjects {
        int EmployeeId PK, FK
        int ProjectId PK, FK
    }
```

- **Employee ↔ Project is many-to-many.** It goes through the explicit join entity `EmployeeProject`, whose composite primary key (`EmployeeId`, `ProjectId`) makes a duplicate assignment impossible.
- **Department → Employees is one-to-many** with `DeleteBehavior.Restrict`, so a department that still has employees cannot be removed.
- **Salary is a `decimal` stored as SQLite TEXT**, which avoids floating-point rounding.
- **The schema is set in `OnModelCreating`** with the Fluent API: required fields, maximum lengths, keys, relationships and delete behavior.
- **`dotnet ef` tools** use a design-time `DbContextFactory`.

## Input checks

Every prompt asks again until the value is valid, so a typing mistake never stops the app.

| Field | Rule | Message on screen |
|---|---|---|
| Employee name | 2–150 characters | `Invalid length. Must be between 2 and 150.` |
| Age | whole number, 18–60 | `Invalid number.` · `Out of range (18..60).` |
| Salary | number, 0–1,000,000,000 | `Invalid decimal.` · `Out of range (0..1000000000).` |
| Department name | 2–100 characters | `Invalid length. Must be between 2 and 100.` |
| Project name | 2–150 characters | `Invalid length. Must be between 2 and 150.` |
| Any Id | whole number, 1 or more | `Out of range (1..2147483647).` |
| Menu choice | one of the listed keys | `Invalid choice.` |

![Adding an employee: age 17, the salary "abc" and department 9 are refused](evidence/screenshots/company-management-validation.png)

## Business rules

Errors are caught by a `try-catch` around every menu action and shown as `Error: …`. The user stays in the menu and can continue.

| Rule | Message |
|---|---|
| An employee's department must exist | `Error: DepartmentId does not exist.` |
| A department with employees cannot be deleted | `Error: Cannot delete department that has employees (DeleteBehavior.Restrict).` |
| A project with assigned employees cannot be deleted | `Error: Cannot delete project that has assigned employees.` |
| An assignment needs an existing employee and project | `Error: EmployeeId not found.` · `Error: ProjectId not found.` |
| The same employee cannot be assigned to the same project twice | `Already assigned.` |
| Deleting an employee removes their project assignments | (cascade in the database) |

![Assigning employees, the same pair refused, and the project list with the counts](evidence/screenshots/company-management-assign.png)

![A project and a department that cannot be deleted, and the project list after an employee was deleted: the assignment is gone](evidence/screenshots/company-management-delete-rules.png)

## How it is checked

- **Build:** 0 errors (.NET 10, Debug). There are 2 warnings, both the same NuGet advisory (NU1903) for a SQLite package that EF Core 10.0.3 brings in.
- **Scripted runs** on the real app, each starting with a fresh database, covered:
  - all 13 operations
  - every validation and error message above
  - the "not found" cases
  - the cascade after deleting an employee
- **Restart:** a second start on the same database showed that the data is still there.
- **Media:** every image and the demo were captured from the running app in a Windows console window, with invented sample data.

## Limits

- **Console app for one user**, with one local database file next to the program. It has no search and no report of which employees work on which project; the project list shows only the count.
- **Delete has no confirmation step.**
- **Salary format after a restart:** a salary typed as `12000` shows as `12000` in the same session, but as `12000.0` after a restart. SQLite keeps the TEXT value in EF Core's own decimal format.
- **Update Employee does not list the departments** before asking for one, unlike Add Employee. Add Department and Add Project do not show the new Id.
- **No redirected output:** the screens are cleared with `Console.Clear()`, so the app needs a real console window. Sending its output to a file or a pipe stops it with an error.

---

[Ahmed Abozaid](https://github.com/ahmed20abozaid24-sudo) · BIM Developer · [Portfolio](https://ahmed20abozaid24-sudo.github.io/) · Project documentation only. Source code is not included.
