# COMP2139---In-Class-Exercise-2

ASP.NET Core MVC project (Labs 1-9 + CombinedFixes) for COMP2139 ICE2.

## Run it (Rider on Mac)
1. Install the .NET 9 SDK and PostgreSQL (pgAdmin optional).
2. In `COMP2139-ICE/appsettings.json`, set the `Password` in `DefaultConnection` to your PostgreSQL `postgres` password.
3. Open `COMP2139-ICE.sln` in Rider, let it restore NuGet packages, press the green Run button.
4. On first start the app creates the `ProjectManagementDB` database and the Projects, ProjectTasks and ProjectComments tables.
5. Logs go to the console and to `COMP2139-ICE/Logs/log-<date>.txt`.

If you only have the .NET 10 SDK, change `TargetFramework` to `net10.0` and the `9.*` package versions to `10.*` in the .csproj.

## Where each lab lives
- Lab 8 (partial views, view component, display templates): `Views/Shared/_Layout|_Header|_Navbar|_Footer.cshtml`, `Views/Shared/DisplayTemplates/*`, `Views/Shared/Components/ProjectSummary/Default.cshtml`, `Areas/ProjectManagement/Components/ProjectSummary/ProjectSummaryViewComponent.cs`
- Lab 9 (async, AJAX comments, styling, Serilog): `Areas/ProjectManagement/Models/ProjectComment.cs`, `Areas/ProjectManagement/Controllers/ProjectCommentController.cs`, `wwwroot/js/projectComments.js`, `wwwroot/css/site.css`, `Program.cs`, `appsettings.json`, async actions in both controllers
- CombinedFixes: search routes (`HomeController`, `_Navbar`, both controllers), edit page fields, custom 404 (`NotFound.cshtml`, `Program.cs`), delete-task fix, non-nullable models, `<partial>` tag helpers

## Commit in steps (Rider: Git > Commit, tick only the files, then Push)
1. "Initial project setup" - everything not listed in 2 or 3
2. "Lab 8" - the Lab 8 files above
3. "Lab 9" - the Lab 9 files above
