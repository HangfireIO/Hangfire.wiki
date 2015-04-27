IIS has many ways to kill all threads of your ASP.NET application:

**Application shutdown reasons**
* Idle Time-out (default 20 minutes)
* Automatic recycling
* Initiated by hosting environment
* Stop/recycle by user

You can delay the application shutdown using the `HostingEnvironment.RegisterObject` method, but there is the shutdown timeout.

**Worker process termination reasons**
* User-initiated process termination
* Ping maximum response time
* Shutdown time limit (90 seconds by default)
* Startup time limit (90 seconds by default)

**Recycle reasons**
* Configuration changes (by default)
* Regular time interval (default 1740 minutes)
* Request limit (turned off by default)
* Specific times (turned off by default)
* Virtual memory limit (turned off by default)
* Change in the global.asax
* Bin/App_Browsers/App_Code/App_GlobalResources directory changes (re-deployments, etc.)