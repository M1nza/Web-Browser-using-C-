# Simple Web Browser · C# and Windows Forms

A Windows desktop browser exercise that combines asynchronous HTTP requests, HTML inspection and per-user browsing data stored in SQLite.

## What it demonstrates

- A local sign-in or registration dialog that opens the browsing form.
- Asynchronous HTTP/HTTPS requests via `HttpClient`.
- HTML parsing with Html Agility Pack and inspection of response details.
- Browsing history, bookmarks and a homepage preference backed by a local SQLite database.

| File | Role |
| --- | --- |
| [Program.cs](Program.cs) | Application startup and login-to-browser flow |
| [LoginForm.cs](LoginForm.cs) | Local sign-in and registration |
| [Form1.cs](Form1.cs) | Requests, page inspection and navigation UI |
| [Database.cs](Database.cs) | SQLite setup and persistence |
| [WinFormsApp1.csproj](WinFormsApp1.csproj) | .NET 8 Windows target and NuGet dependencies |

## Run on Windows

Install the .NET 8 SDK, then run the following commands from the repository root. You can also open [WinFormsApp1.sln](WinFormsApp1.sln) in Visual Studio with the .NET desktop development workload.

```sh
dotnet restore WinFormsApp1.sln
dotnet run --project WinFormsApp1.csproj
```

The app creates `browser.db` locally. Use disposable local credentials for the exercise. Page fetching and inspection demonstrate desktop and HTTP fundamentals. Modern browser behaviour, isolated web execution and hardened authentication are outside the project's scope.
