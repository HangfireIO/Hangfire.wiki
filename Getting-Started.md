HangFire provides ASP.NET applications with the way to define background jobs, enqueue them and process them in parallel. It consists of three parts, `Client → Queue ← Server`: client adds the new job to the queue, server fetches it from the queue and performs needed operations.

HangFire uses [Redis](http://redis.io) to organize queues and store it's data.

**Some highlights**
* Simple API for defining new workers and enqueuing a job.
* Durable queues: no jobs will be dropped.
* Different hosts are supported: ASP.NET, Windows Service, Console, Topshelf.
* You can run as many servers as you want, they will run in parallel.
* Web interface to see what's going on.
* Constant time to work. Queue size doesn't matter. Amount of servers doesn't matter too.
* Multiple queues support.
* Delayed (not recurring) jobs.

**Prerequisites**
* .NET Framework >= 4.0
* Redis >= 2.4

Installation
------------

Install the [HangFire](http://www.nuget.org/packages/HangFire) NuGet package using Package Manager Console window:
```
Install-Package HangFire
```

Then, you need to install Redis. If you have one installed, just skip to the next section. 

For development purposes, all you need is to install the Redis either using NuGet. There are two packages, [Redis-32](http://www.nuget.org/packages/Redis-32/) and [Redis-64](http://www.nuget.org/packages/Redis-64/). You should choose the needed one and install it:

```
Install-Package Redis-64
```

For production use, read Redis Installation chapter in the wiki.

Configuration
--------------

Just after you installed the package, the file `App_Start\HangFireConfig.cs` is added into your project. It contains instructions to automatically start and stop ASP.NET version of the HangFire server via WebActivatorEx's library `PostApplicationStartMethod` and `ApplicationShutdownMethod` attributes.

### Redis connection configuration

By default, HangFire assumes that Redis is installed on localhost:6379 (it's default configuration). But you can change it through the `HangFireConfiguration` class:

```csharp
HangFireConfiguration.Configure(x => 
{
    x.RedisHost = "localhost";
    x.RedisPort = 6379;
    x.RedisDb   = 0;
    x.RedisPassword = null;
});
```

### HangFire Server configuration

In the file `HangFireConfig.cs` you can change the default server settings:

```csharp
_server = new HangFireAspNetServer
{
    ServerName = Environment.MachineName,
    QueueName = "default",
    Concurrency = Environment.ProcessorCount * 2
};
```

### HangFire Monitor Configuration

It also automatically updates your `web.config` file to add following lines of code to enable HangFire Monitor application listening on the "http://<your-app>/hangfire.axd" url.
```csharp
<configuration>
  <system.web>
    <httpHandlers>
      <add verb="*" path="hangfire.axd" type="HangFire.Web.HangFirePageFactory, HangFire.Web" />
    </httpHandlers>
  </system.web>
  <system.webServer>
    <handlers>
      <add name="HangFire" path="hangfire.axd" verb="*" type="HangFire.Web.HangFirePageFactory, HangFire.Web" />
    </handlers>
  </system.webServer>
</configuration>
```

Usage
-------

Background jobs are handled by the subclasses of the `BackgroundJob` class. It provides the virtual method `Perform`, that you should override.

```csharp
public class ConsoleJob : BackgroundJob
{
    public override void Perform()
    {
        Console.WriteLine(String.Format("Hello, {0}!", Args["Person"]));
    }
}
```

To add a job to the queue, just call:
```csharp
HangFireClient.PerformAsync<ConsoleJob>(new { Person = "world" });
```