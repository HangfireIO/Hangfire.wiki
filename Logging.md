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

Simple, yes?