HangFire is a framework for background job processing. It allows you to scale your application by performing work in the background. This requires three parts:

## Client

The HangFire client runs in your web application process (typically a IIS worker process) and allows you to push jobs into the background for processing. Use the following methods to create a job in your application code:

```csharp
HangFireClient.PerformAsync<MyJob>(new { Hello = "World" });
```

This method create a new object called *Job Descriptor*, fills it with all needed information, serializes it to a JSON string and pushes that string into a queue in Redis. **This means the arguments to your worker must be simple JSON datatypes (numbers, strings, boolean, array, hash, date).** Complex .NET objects (e.g. entities) will not serialize properly.

## Redis

Redis provides data storage for HangFire.  It holds all the job data along with runtime and historical data to power HangFire Monitor.

## Server

Each HangFire Server instance pulls jobs from the queue in Redis and processes them. The server will instantiate your job and pass the arguments.  Everything else is up to your code.

Next you might want to read about [[Error Handling]] in your worker or [[Best Practices]] for designing your workers.