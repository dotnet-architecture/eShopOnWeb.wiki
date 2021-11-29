The main application in the eShopOnWeb solution is a monolithic ASP.NET Core web app. It is organized according to Clean Architecture principles, such that dependencies on infrastructure concerns are minimized throughout the application. Business concepts and domain model concerns are kept in the ApplicationCore project, which other projects depend on.

Learn more about Clean Architecture with ASP.NET Core 6 in this dotNetCONF video:

[![Clean Architecture with ASP.NET Core 6](http://img.youtube.com/vi/lkmvnjypENw/0.jpg)](https://www.youtube.com/watch?v=lkmvnjypENw&ab_channel=dotNET)

