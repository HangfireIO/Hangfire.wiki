Follow these rules to improve your HangFire experience.

### 1. Make your jobs input small and simple

HangFire persists the arguments to `PerformAsync` to Redis.  I see a lot of people do this:

```csharp
var article = _db.Articles.Single(x => x.Id == id);
HangFireClient.PerformAsync<SomeJob>(article);
```

What you are doing here is serializing the entire Article object.  What if your queue backs up and that article object changes in the meantime?  **Don't save state to HangFire, save simple identifiers**.  Look up the objects once you actually need them in the job.

```csharp
HangFireClient.PerformAsync<SomeJob>(new { ArticleId = id });
```

The arguments you pass to `PerformAsync` **must** be composed of simple JSON datatypes: string, integer, float, boolean, null, array and hash.  The HangFire client API uses `JsonSerializer.Serialize` to send the data to Redis.  The HangFire server pulls that JSON data from Redis and uses `JsonSerializer.Deserialize` to convert the data back into .NET types to pass to your perform method.  Don't pass symbols or complex .Net objects (like EntityFramework entities) as those will not survive the serialize/deserialize round trip correctly.

### 2. Make your jobs idempotent and transactional

`Idempotency` means that your worker will safely process the same job twice.  For instance, with the error retry functionality, your job might be half-processed, throw an error, and then be re-processed over and over until it successfully completes.  Let's say you have a worker which voids a credit card transaction and emails the user to let them know the charge has been refunded:

```csharp
public override void Perform()
{
    var charge = _db.CardCharges.Single(x => x.Id == Args["CardChargeId"]);
    charge.VoidTransaction();
    Emailer.ChargeRefunded(charge).Deliver();
}
```

What happens when the email fails to render due to a bug?  Will the `VoidTransaction` method handle the case where a charge has already been refunded?  You can use a database transaction to ensure data changes are rolled back if there is an error or you can write your code to be resilient in the face of errors.  Just remember that HangFire will execute your job **at least** once.

### 3. Embrace Concurrency

HangFire is designed for parallel execution so design your jobs so you can run lots of them parallel.  HangFire has basic features for tuning concurrency (e.g. targeting a sidekiq process at a queue with a defined number of workers) but your system architecture is much simpler if you don't have such specialization.

HangFire will not provide features which hack around a lack of concurrency in your jobs.

You can use a connection pool to limit the overall number of connections to a resource-limited server if your workers are overwhelming it with traffic.