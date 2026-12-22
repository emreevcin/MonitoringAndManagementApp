# Windows service and IIS monitoring

What should happen when a Windows service stops or an IIS application pool goes offline? This C# project checks the configured target on a timer and attempts a restart while attempts remain. The tests exercise the same decisions with mocked service controllers.

## Follow a failure through the code

1. [MonitoringService](MonitoringService/MonitoringService.cs) reads the settings and schedules checks by service category.
2. [WindowsServiceMonitor](MonitoringService/Services/WindowsServiceMonitor.cs) and [IISServiceMonitor](MonitoringService/Services/IISServiceMonitor.cs) handle the two target types.
3. [ServiceHelpers](MonitoringService/Helpers/ServiceHelpers.cs) checks state and the remaining restart budget. For example, when a stopped pool has zero attempts left, the helper logs an error and skips the start call.
4. [IISServiceTests](MaMApp.Test/Services.Tests/IISServiceTests.cs) checks that boundary with Moq. The [settings tests](MaMApp.Test/SettingsApplication.Tests/SettingsTests.cs) cover missing configuration and defaults.

The WebApis category checks IIS application pool state. An active pool alone cannot establish that a particular HTTP endpoint is healthy. The repository also includes a sample ASP.NET Core API, a Windows Forms settings editor and a file watcher.

## Development environment

Open [ManagementService.sln](ManagementService.sln) on Windows with the .NET Framework 4.8 targeting pack, .NET 8 SDK and IIS management assemblies available. Restore the NuGet packages and build the solution. Run the xUnit tests in MaMApp.Test through Test Explorer.

Review [the default paths](Util/Generics/Constants.cs) and target names before running any services. Use a disposable Windows environment with test targets. The monitor can change real service state. Coverage reports are generated locally and excluded from Git.
