Smart Campus Service Portal (ASP.NET Core 8 MVC + SQLite + REST API)

Run in Visual Studio 2022 (needs the ".NET 8 SDK" / "ASP.NET and web development" workload):
1. Unzip, double-click SmartCampusServicePortal.sln
2. Press F5 (NuGet packages restore automatically; needs internet the first time)
3. Browser opens at https://localhost:7148

Pages:  /  (Dashboard)   /Requests   /Requests/Create   /api/requests (JSON)
The SQLite database (campus.db) is created and seeded automatically on first run.

CLI alternative:  cd SmartCampusServicePortal  then  dotnet run
