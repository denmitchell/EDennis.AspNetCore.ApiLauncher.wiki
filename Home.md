# EDennis.AspNetCore.ApiLauncher
ASP.NET Core Web API patterns for NuGet Apis and testing multiple dependent APIs

## Motivation
The motivation for this solution steps from two general problems
1. Often, ASP.NET Core web applications depend upon one or more child APIs.  When integration testing these APIs, it is a little cumbersome to setup Visual Studio to start multiple projects or to manually start the projects, one by one.  Futhermore, one must ensure that the configured ports for the projects are distinct from each other -- which requires inspecting/updating launchSettings.json files in individual projects. An easier way to launch multiple dependent applications was needed.
2. When an application depend upon one or more reusable APIs, a developer needs to be able to debug and test the main project with these reusable APIs.  The simplest approach is to create a solution that includes the main project and project references to the reusable APIs (whose homes are other solutions).  Unfortunately, with this approach, the source code for the reusable APIs can be modified outside of each API's home solution.  If the reusable APIs could be published as NuGet packages, then client applications could reference the APIs without the possibility of modifying their source code.

## Microsoft Default Program Class 

In ASP.NET Core web applications, the scaffolded Program class has a well-defined structure consisting of a Main method (the entry point for the application) and a CreateHostBuilder method. The latter method calls CreateDefaultBuilder, which performs some initial setup/configuration, including the identification of the application's Startup class, the identification of the underyling HTTP server (e.g., Kestrel) and the reading of appsettings files.  CreateHostBuilder returns an IHostBuilder, which the Main method Builds and runs (synchronously) as an IHost/WebHost instance.  The typical scaffolded Program.cs (.NET Core 3.0) is displayed below.

```C#
// default scaffolded Program.cs (.NET Core 3.0)
// usings omitted
namespace My.Api {    
    public class Program {
        public static void Main(string[] args) {
            CreateHostBuilder(args).Build().Run();
        }

        public static IHostBuilder CreateHostBuilder(string[] args) =>
            Host.CreateDefaultBuilder(args)
                .ConfigureWebHostDefaults(webBuilder => {
                    webBuilder.UseStartup<Startup>();
                });
    }
}
```

## Breaking Up the Program Class 

The Microsoft scaffolded Program.cs is simple, elegant, and quite serviceable; however, by breaking up the class into separate classes that reside in separate projects, one can achieve much great flexibility without too much added complexity.

For pedagogic purposes, let's breakup recompose the Program class in a couple of steps. 

### Step 1: Moving Main and launchSettings.Json

The first step involves moving the entry-point method and launchSettings.json to a separate Web Application project so that the original API project has reusable, NuGet-packable code without an entry-point.  The image below illustrates this split.  

![Split Project Step 1 Image](https://github.com/denmitchell/EDennis.AspNetCore.ApiLauncher/blob/master/doc/ProjectSplitStep1.svg)

### Step 1a: Creating a Reusable ProgramBase

Although it wasn't essential, I kept reusable code in the .Lib Program class and transitioned its main static method to an instance method.  With this change, the developer can move reusable code to yet another project/NuGet library that can be used by multiple APIs that are built in the same way (e.g., using the same configuration pipeline).

![Split Project Step 1a Image](https://github.com/denmitchell/EDennis.AspNetCore.ApiLauncher/blob/master/doc/ProjectSplitStep1a.svg)

### Step 2: Adding an Alternative Entry-Point Project That Can Launch Multiple APIs

The default IHost/WebHost Run() method is synchronous, which means that the executing thread will block on the line of code that calls Run().  If you want to launch more than one API, you can wrap the call to IHost/WebHost Run in a Task.Run(()=>{}.  Then you must block the thread from exiting using Console.ReadKey() or some other means.  The image below illustrates an Launcher project that hides the asynchronous work in a Lib.Program().Run command and provides thread blocking as needed. 

![Split Project Step 2 Image](https://github.com/denmitchell/EDennis.AspNetCore.ApiLauncher/blob/master/doc/ProjectSplitStep2.svg)

## Integration Testing Approaches

### Launcher Pattern
The current Launcher pattern can be used with both interactive and automated integration testing.  The integration tests merely call each API library's Program().Run command.  To keep the APIs alive, this approach provides an overloaded LauncherUtils.Block() method.  During interactive testing, the threads are blocked on Console.ReadKey().  During automated testing, the threads are blocked on an EventWaitHandle with a specific named GUID signal.

![Launcher Pattern Image](https://github.com/denmitchell/EDennis.AspNetCore.ApiLauncher/blob/master/doc/LauncherPattern.svg)
 
See the provided projects (especially the .Launcher projects, .Tester projects, and the .Utils project) for an example implementation of the Launcher Pattern.

### Factory Pattern
One can use Microsoft's WebApplicationFactory class to launch multiple APIs for automated integration testing.  Out of the box, the WebApplicationFactory servers wouldn't be able to talk to each other as they are not really accessible to the host computer's virtual loopback interface.  The developer can create communication channels between these test servers by injecting each server's privileged HttpClient into the other APIs.  With this approach, the developer can perform integration tests involving multiple APIs pretty efficiently.  

![Factory Pattern Image](https://github.com/denmitchell/EDennis.AspNetCore.ApiLauncher/blob/master/doc/FactoryPattern.svg)

See the provided projects (especially the .Tester projects, and the .Utils project) for an example implementation of the Factory Pattern.

## Revisiting API Source Code Control

I had argued that source code control for reusable APIs would be safer if the APIs could be referenced by other solutions as NuGet packages.  In splitting up the API into two or more projects, the bulk of the API source code would be placed in a NuGet package, to which referencing solutions would have read-only access.  

To explore APIs as NuGet packages, I created a separate solution, "SampleExternalSolution" in this Git repository.  That solution includes a folder that holds all of the .Lib project NuGet packages.  The solution includes entry-point projects for the APIs to demonstrate that each API can be run as a combination of an entry-point project and a NuGet package.

In generating the APIs as NuGet packages, ensure that the .csproj file is correctly composed.  There is special handling for the configuration files (appsettings.json/appsettings.Development.json) as embedded resources.  You need to specify ```<GenerateEmbeddedFilesManifest>true</GenerateEmbeddedFilesManifest>```, specify each embedded resource (e.g., ```<EmbeddedResource Include="appsettings.Development.json" />```), and include a reference to the ```Microsoft.Extensions.FileProviders.Embedded``` NuGet package.  

Also, merely specifying in the Project Properties GUI that you wish to have the .Lib project "Generate NuGet package on build" is not enough.  In the .csproj file, you should specify both ```<GeneratePackageOnBuild>true</GeneratePackageOnBuild>``` and ```<IsPackable>true</IsPackable>```.  This seems to be required if your project SDK = ```Microsoft.NET.Sdk.Web``` even in your OutputType is ```Library```.

