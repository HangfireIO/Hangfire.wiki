> Documentation is being constructed right now. Please, ask your questions on the [issues page](https://github.com/odinserj/HangFire/issues).

Enqueueing jobs
----------------

```csharp
Perform.Async<MyJob>();
```

```csharp
Perform.Async<ArgumentJob>(new { ArticleId = 3, CreatedAt = DateTime.UtcNow });
```

Delayed jobs
--------------

```csharp
Perform.In<MyJob>(TimeSpan.FromDays(1));
```

```csharp
Perform.In<ArgumentJob>(TimeSpan.FromMonths(6), new { AuthorName = "rabbit", ArticleId = 5 });
```

Redis connections usage
------------------------

Connection pool is being used.