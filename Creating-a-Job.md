HangFire prefers convention over configuration, and every public class that has the void method `Perform` could be a **Job**. No interfaces or base classes required. Let's try to define it:

```csharp
public class SomeJob
{
    public void Perform()
    {
    }
}
```

You may have noticed that the name of the class ends with *Job*. Although this suffix doesn't have any semantic meaning, it is better to follow this convention. *NOTE: In the future I would like to add T4 templates to generate simplified methods to add a job to the queue, and I think it would use this convention to scan all job classes.*

But this is all you need to define a basic Job. You can now push it to the **Job Queue**.

```csharp
HangFireClient.PerformAsync<SomeJob>();
```

But in the real world usage, the things can be more complicated. Let's start with constructor.

Defining the Constructor
---------------------------

With the default HangFire configuration you can define *default* constructor and place initialization logic into it:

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

And everything will be fine: the constructor will be called during the Job activation process on a **Server**. This Job activation process is performed by an instance of the `HangFireJobActivator` class. It's default implementation uses `Activator.CreateInstance(Type type)` method to create an instance of a Job. Therefore you  can have **only default constructors** with default HangFire configuration.

But how can we pass different dependencies, such as database connections or application services, in my Job class? Of course, we can use static factories or something like that, but there is a better way, especially if you use IoC Containers (Autofac, Ninject, etc.).

