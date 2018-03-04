An ASP.NET Core 2.0 application is quite different than traditional ASP.NET applications. First and foremost, ASP.NET Core is just a framework for building cross-platform applications, generally web apps. 

Under the hood, an ASP.NET Core application is structured like a console application. You can run it from the command-line. The ASP.NET Core MVC is just a piece of middleware that we can add to the app in order to build websites using the MVC design pattern.

# Configuration

By default, the DefaultWebHostBuilder will create an object that implements an `IConfiguration` interface. We can access this object throughout the app through a few different mechanisms:

1. JSON file (`appsettings.json`)
2. User secrets
3. Environment variables
4. Command line args
