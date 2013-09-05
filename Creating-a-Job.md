HangFire prefers convention over configuration, and every public class that has the void method `Perform` could be a **Job**. No interfaces or base classes required. Let's try to define it:

```csharp
public class SomeJob
{
    public void Perform()
    {
    }
}
```

You may have noticed that the name of the class ends with *Job*. Although this suffix doesn't have any semantic meaning, it is better to follow this convention. In the future I would like to add T4 templates to generate simplified methods to add a job to the queue, and it will use this convention.

But this is all you need to define a basic Job. You can now push it to the **Job Queue**.

```csharp
HangFireClient.PerformAsync<SomeJob>();
```

But in the real world usage, the things can be more complicated. Let's start with constructor.

Defining Job's constructor
---------------------------

