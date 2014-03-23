Instance method invocation is great, because it simplifies the testability of your methods – no static method invocation, no factories, etc. If you are using an IoC container ([Ninject](http://www.ninject.org), [Autofac](http://autofac.org), etc.), you can inject it to the job activation process to use custom constructors for your classes.

```csharp
public class AutofacActivator : JobActivator
{
    private readonly ILifetimeScope _scope;

    public AutofacActivator(ILifetimeScope scope)
    {
        _scope = scope;
    }

    public object ActivateJob(Type type)
    {
        return _scope.Resolve(type);
    }
}

/* Global.asax.cs */
JobActivator.Current = new AutofacActivator(scope);
```

After that, you could use any constructors.

```csharp
public class NotificationService : IDisposable
{
    private readonly DbContext _context;
    private readonly IEmailService _email;    

    public NotificationService(DbContext context, IEmailService email)
    {
        _context = context;
        _email = email;
    }

    public void SendNotification(int userId, string template)
    {
        var user = _context.Users.Get(1);
        _email.Send(user.Email, template);
    }

    // Instances of classes that implement the IDisposable
    // interface, will be disposed.
    public void Dispose()
    {
        _context.Dispose();
    }
}
```