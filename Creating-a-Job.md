HangFire prefers convention over configuration, and every public class that has the void method `Perform` could be a **Job**. No interfaces or base classes required, although you can use your own ones. Let's try to define the Job:

```csharp
public class SomeJob
{
    public void Perform()
    {
    }
}
```

You may have noticed that the name of the class ends with *Job*. Although this suffix doesn't have any semantic meaning, it is better to follow this convention. 

> NOTE: In the future I would like to add T4 templates to generate simplified methods to add a job to the queue, and I think it would use this convention to scan all job classes.

But this is all you need to define a basic Job. You can now push it to the **Job Queue** as described below.

```csharp
HangFireClient.PerformAsync<SomeJob>();
```

When the Server starts to process a job, it will call the `Perform` method using the .NET's Reflection API. 

> If specified in the `PerformAsync` method job class doesn't have the `Perform` method by misfortune or disaster, you learn about it only during its execution on a *Server*. But nothing bad will happen, and it will just be moved to the *Failed Queue* with possibility to retry it later.

In the real world usage, the things can be more complicated. Let's start with constructor.

Defining the Constructor
---------------------------

With the default HangFire configuration you can define *default* constructor and place the initialization logic into it:

```csharp
public class SomeJob
{
    public SomeJob()
    {
        // Initialization logic
    }

    public void Perform()
    {
        // Job logic
    }
}
```

And everything will be fine: the constructor will be called during the Job activation process on a **Server**. This Job activation process is performed by an instance of the `HangFireJobActivator` class. It's default implementation uses `Activator.CreateInstance(Type type)` method to create an instance of a Job. Therefore you  can have **only default constructors** with default HangFire configuration. Otherwise the activator will throw an exception.

> When default or custom activator throws an exception or returns the null value instead of the instance of a Job class, the job will be moved to the Failed Queue. And you could retry to perform it later.

But how can we pass different dependencies, such as database connections or application services, in our Job classes? Of course, we can use static factories or something like that, but there is a better way, especially if you use IoC Containers (Autofac, Ninject, etc.).

> Beware of using ASP.NET MVC's `DependencyResolver` class in your jobs. It was designed to be used **within HTTP-request only**, but the Server process jobs outside of any request. And such use can lead to different Job activation issues.

To modify the job activation process, you can create a custom class, derive it from the `HangFireJobActivator` class and override the method `ActivateJob`. For example, if you are using Autofac IoC Container, your code will look like this:

```csharp
public class AutofacJobActivator : HangFireJobActivator
{
    public override object ActivateJob(Type jobType)
    {
        return GlobalLifetimeScope.Resolve(jobType);
    }
}
```

And you need to plug in this activator to all of the server instances:
```csharp
var server = new HangFireAspNetServer { JobActivator = new AutofacJobActivator() };
```

And now you can inject all the needed dependencies through the constructor:
```csharp
public class SomeJob
{
    public SomeJob(DbContext context)
    {
        // Initialization logic
    }

    public void Perform()
    {
        // Database logic
    }
}
```

Defining Job Arguments
-----------------------

In addition to defining the constructors, we also may need to pass the parameters to the Job. We need to be able to define the arguments on the Client side, and use them on the Server side. To pass the parameters to the Job, you should pass an anonymous object to the `PerformAsync` method that contains all needed parameter names and their values.

```csharp
HangFireClient.PerformAsync<SomeJob>(new { PersonId = 3, Greeting = "Hello, {0}!" });
```

To use them in your Job, just add them as `Perform` method parameters with their corresponding names and types. Their order is not important. Argument names are case-insensitive, and before enqueueing the job they are lowercased.

```csharp
public class SomeJob
{
    public void Perform(string greeting, int personId)
    {
       Mail.Send(personId, greeting);
    }
}
```

Given arguments are serialized to `String` on the Client side, and deserialized from the `String` on the Server side. HangFire uses `TypeConverter`'s `ConvertToInvariantString` and `ConvertFromInvariantString` to do this conversion. So, each type you use as an argument, must have corresponding `TypeConverter` and ability to convert it's values to and from `String`.

### Adding new arguments

If you want to add more arguments to your existing Job classes, you need to define their default values first, because there the Job Queue could contain jobs with the old set of parameters. Otherwise the Job will be failed.

```csharp
public class SomeJob
{
    public void Perform(int personId, string greeting, string subject = null)
    {
        // Some code
    }
}
```

### Removing arguments

If some of the arguments became obsolete, simply remove their corresponding parameters from the `Perform` method and they will be simply ignored.

Disposable Jobs
----------------

If your job captures some resources or takes disposable objects as dependencies in the constructor, and you want to release them after the job has been completed (succeeded or failed), implement the `IDisposable` interface in your Job class.

```csharp
public class SomeJob : IDisposable
{
    public void Perform() {}
    public void Dispose() {}
}
```