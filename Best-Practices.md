HangFire uses some techiques that have influence on implementation of background job methods. To provide the best experience, you should consider these techiques while implementing your jobs.

### HttpContext

HangFire jobs are performing outside of the context. They can be even performed outside of your ASP.NET application, so `HttpContext.Current` **is not available**.

### Passing arguments

Method call arguments are being serialized on a client into a string using the `TypeConverter.ConvertToInvariantString` method and deserialized back on a server using the `TypeConverter.ConvertFromInvariantString` method. Type converter supports serialization of almost all standard types (numbers, strings, dates, etc.), however if you want to serialize your own classes, you should provide the [custom type converter](http://msdn.microsoft.com/en-us/library/ayybcxe5.aspx).

But remember, that the the job could be performed after a certain time, and your arguments can become stale. Consider this situation: you have an article and want it to be published tomorrow. So, you schedule a job:

```csharp
BackgroundJob.Schedule(() => ArticleService.Publish(article.Body), TimeSpan.FromDays(1));
```

If you decide to edit the text, your job will publish the stale article. Instead of doing this, consider to pass identifiers instead of entities:

```csharp
BackgroundJob.Schedule(() => ArticleService.Publish(article.Id), TimeSpan.FromDays(1));
```

When you are using this method, your jobs will be small and always use the freshest data.

### Idempotance

Asynchronous error handling is the cornerstone of async programming. It can be done only after completion of the async operation. Regular [MVC4 asynchronous actions](http://www.asp.net/mvc/tutorials/mvc-4/using-asynchronous-methods-in-aspnet-mvc-4) or [AsyncController](http://msdn.microsoft.com/en-US/library/system.web.mvc.asynccontroller(v=vs.118).aspx) wait for a completion of all async tasks before returning response to a client (that is why they can't help with long running jobs – the user will wait for its completion anyway). When it fails to complete, user can see the failure and retry the operation sooner or later.

HangFire uses a bit different asynchrony – no one is waiting for the completion of a job. It may fail after several hours of processing and no one can know about the failure. That is why there is need to guarantee the processing of your jobs **at least once** – you can't ask user to come back and re-run your job otherwise.

Saying *at least once* I mean that your job can be executed several times when one of the following conditions are met during the performance of a job.

* Exception inside the calling method, that triggered the job retry.
* Job storage errors (transient or not).
* Application crash during the processing of a job.

That is why your methods **should be** [idempotent](http://en.wikipedia.org/wiki/Idempotence#Computer_science_meaning): it should produce the same results if executed once or multiple times. Update of the existing record in a database with constant arguments is an idempotent operation. New record creation is not idempotent operation. The simplest way to check the method idempotence is to call it multiple times and check the result:

```csharp
CheckIdempotence("ConstantValue");
CheckIdempotence("ConstantValue");
CheckIdempotence("ConstantValue");
```

If the result of this operation is equal to the result of a single call `CheckIdempotence("ConstantValue")` then the `CheckIdempotence` method is idempotent.

As I said, it **should be** idempotent, but not *must be*. Sometimes you can't make your method idempotent, for example when you send an email. You will send a new email on each call anyway. But if this very rare behaviour is acceptable, the idempotency can be neglected.