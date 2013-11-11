> Documentation is being constructed right now. Please, ask your questions on the [issues page](https://github.com/odinserj/HangFire/issues).

Job class
-----------

```csharp
public class MyJob : BackgroundJob
{
    public override void Perform()
    {
        // Job logic goes here
    }
}
```

Specifying arguments
---------------------

```csharp
public class ArgumentJob : BackgroundJob
{
    public int ArticleId { get; set; }
    public string AuthorName { get; set; }
    public DateTime CreatedAt { get; set; }

    public override void Perform() { }
}
```

Defining the constructor
-------------------------

```csharp
public class DefaultConstructorJob : BackgroundJob
{
    public DefaultConstructorJob()
    {
        // Will be called before performing
        // a job on the Server.
    }

    public override void Perform() { }
}
```

### Dependency injection

```csharp
public class NonDefaultConstructorJob : BackgroundJob
{
    public NonDefaultConstructorJob(ISomeService service)
    {
        // Exception will be thrown with the default implementation
        // of the JobActivator class.
    }

    public override void Perform() { }
}
```

### Job activator

```csharp
public class NinjectActivator : JobActivator
{
    public override BackgroundJob CreateJob(Type type)
    {
        // For demonstration purposes only, the GlobalNinjectKernel 
        // class does not exist in the Ninject library.
        return (BackgroundJob)GlobalNinjectKernel.Get(type);
    }
}
```

```csharp
var server = new AspNetBackgroundJobServer { Activator = new NinjectActivator() };
```

Disposable jobs
----------------

```csharp
public class DisposableJob : BackgroundJob, IDisposable
{
    public override void Perform() { }

    public void Dispose()
    {
        // Will be called after the Perform method invocation
    }
}
```

Best practices
---------------

- Idempotence
- Concurrency
- Atomicity