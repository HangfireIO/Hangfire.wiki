> **Warning** This page contains a huge amount of grammatical and spelling errors.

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

### Redis connection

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

### HangFire Server

In the file `HangFireConfig.cs` you can change the default server settings:

```csharp
_server = new HangFireAspNetServer
{
    ServerName = Environment.MachineName,
    QueueName = "default",
    Concurrency = Environment.ProcessorCount * 2,
};
```

### HangFire Monitor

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

### Dependency injection

Job class is instantinated by an instance of the `HangFireJobActivator` class that is specified for the server. This default implementation uses `Activator.CreateInstance(Type type)` method to create the worker. This is why it does not support the cases in which you define non-default constructor.

However, you should be able to use your model classes in your jobs. Of course, you can use different static factories, but there is a more simple way. You can define custom constructors, and need only to create subclass of `HangFireJobActivator` and override it's `ActivateJob(Type type)` method:

```csharp
public class AutofacJobActivator : HangFireJobActivator
{
    private ILifetimeScope _lifetimeScope;

    public AutofacJobActivator(ILifetimeScope lifetimeScope)
    {
        _lifetimeScope = lifetimeScope;
    }

    public override HangFireJob ActivateJob(Type jobType)
    {
        return _lifetimeScope.Resolve<HangFireJob>(jobType);
    }
}

// In your initialization code:
_server = new HangFireAspNetServer
{
    JobActivator = new AutofacJobActivator(lifetimeScope)
}
```

### Logging 

If you want to know, what is going on in your HangFire installation, you should turn on the logging. HangFire uses dependency-free logger implementation provided by [ServiceStack.Logging](https://github.com/ServiceStack/ServiceStack.Logging) library. And it, in turn, allows you to plug the logging library you want through different adapters, including [NLog](http://nlog-project.org), [log4net](http://logging.apache.org/log4net/) and other adapters. So, please refer to its [documentation](https://github.com/ServiceStack/ServiceStack.Logging).

The most annoying step is to set up the logging library itself. When you are done with it, all that you need is to do the following simple steps.

First, install the needed package through NuGet Package Manager Console. For example, NLog adapter:
```
Install-Package ServiceStack.Logging.NLog
```

Second, initialize the logging factory:
```csharp
// Somewhere in your initialization logic (global.asax.cs?)
LogManager.LogFactory = new NLogFactory();
```

Usage
-------

HangFire uses convention over configuration strategy, and you can make almost any class to be a background job: you should only defined `Perform` method.

You can specify any number of parameters for this method. They must have corresponding `TypeConverter` to and from `String`. Some of the parameters can have default values.

```csharp
public class ConsoleJob
{
    public void Perform(string person)
    {
        Console.WriteLine(String.Format("Hello, {0}!", person));
    }
}
```

To add a job to the queue, just call:
```csharp
HangFireClient.PerformAsync<ConsoleJob>(new { Person = "world" });
```

Parameter names are case-insensitive.

And the job will be processed by one of the workers on on of the servers.