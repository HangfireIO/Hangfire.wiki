It is not difficult. But be aware that the storage could contain jobs in the old format. In this case, you need to save your existing job classes that are based on the `BackgroundJob` class.

```csharp
public class EmailJob : BackgroundJob
{
    public string Message { get; set; }
    public int UserId { get; set; }

    public void Perform()
    {
        /* Implementation goes here */
    }
}
```

1. **Don't modify your existing job classes and don't remove them:** your storage can still contain jobs in the old format.
2. Create a new class or use existing one, for example, `EmailService`. If you don't use custom `JobActivator`, ensure that your new class contains default constructor.
3. Create new method, for example, `SendMessage` and add all the properties as arguments of this method (see below).
4. Start to use new Client API.
5. When all jobs in the old format will be processed, remove the source job class.

Here is converted job:

```csharp
public class EmailService
{
    public void SendMessage(string message, int userId)
    {
        /* Implementation goes here */
    }
}
```

or static method:

```csharp
public static class EmailService
{
    public static void SendMessage(string message, int userId)
    {
        /* Implementation goes here */
    }
}
```