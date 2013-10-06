HangFire was designed to run in ASP.NET applications. Additional deployment artifacts, such as Windows Services and so one can greatly complicate the deployment task. And it is not the job you want to perform, especially within the first stages of application development.

However, ASP.NET applications have specific features related to their lifecycle and hosting environment, and HangFire knows about them.

ASP.NET application lifecycle
------------------------------

IIS Server is the primary hosting environment for ASP.NET application. It was designed to load the server hardware as low as possible. To do this, it implements some optimization mechanics, such as following:

* Worker process startup.
* Idle workers shutdown
* Web Gardens
* Shutdown and startup time limits
* Recycling
* Overlapped recycle
* Rapid-Fail Protection
* Statelessness

Does application re-deployment using MSBuild and web.config changes using the recycling feature?

I will not go into details of these features, but let's consider about the application behaviour this specifics can lead to.

1. **Application can be unavailable** for a considerable amount of time due to no user issued a request.
2. **Unexpected process shutdown**. Simple scenario: the user simple kills the worker process, because the application is stateless and every method modifying data is transactional.
3. Multiple instance of the HangFire Server could be run at the same time. This can happen due to Web Gardens enabled or overlapped recycle turned on.

The first case can lead to situation, when HangFire Server will not process enqueued jobs. It can't solve this behaviour, but you can do it manually, read the next section.

Within the second case, HangFire Server guarantees that no jobs will be lost.

The third case is still unsupported, you should disable the overlapped recycle feature and not to use Web Gardens at all or run HangFire Server out of the process. Learn how to do this from the following sections.

### IIS Application autostart

There are two options to complete this task: IIS Application Pool Autostart and Application Initialization Module. The second one initializes application only after the application pool startup, so it does not help in many cases, including Recycling (prove it and write details). So we'll use the Autostart feature.

<Write about autostart>

### Ensuring preconditions are satisfied

<Write how to ensure web gardens are turned off and how to disable the overlapped lifecycle feature.>

HangFire Server outside the ASP.NET Application
------------------------------------------------

As I already stated, you don't have to deploy additional programs and services to do the background processing. But there are some cases you want to do it:

* Unsupported by HangFire environments: Web Gardens, enabled Overlapped Recycle feature.
* Single HangFire Server can not handle the load, and you want to scale it.

<Write about it>