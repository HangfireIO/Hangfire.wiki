> This page is not ready yet

Roadmap 1.x
--------

* Think about job details page extensibility (for continuations, batched jobs and messages).
* Support ASP.NET 5 (at least full .NET).
* Support .NET Core CLR.
* Allow to plug in user `IServerComponent` implementations.
* One database for multiple applications using different schemas (community driven).
* Lifetime scope for background jobs and IoC containers.
* Help for newcomers in dashboard.
* Messages, run command line.
* update dependencies.
* improve batch creation & processing time.
* increase duration precision.
* Remote MSMQ queues
* Use last heartbeat to decrease problems with invisibility timeout.

Roadmap 2.x
------------

* `async` job methods support.
* Late argument binding (ability to use parent job result for continuations).
* limit connection scope.

### Package changes

Hangfire.Core → Hangfire. Many people think that Hangfire is the base package and add it as an unnecessary dependency.
Hangfire → Hangfire.AspNet, but what with SQL Server? This package is intended for quick start case. Maybe Hangfire.QuickStart or Hangfire.GettingStarted or Hangfire.Starter?