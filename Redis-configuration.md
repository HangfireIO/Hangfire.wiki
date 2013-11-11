> Documentation is being constructed right now. Please, ask your questions on the [issues page](https://github.com/odinserj/HangFire/issues).

Connection configuration
-------------------------

```csharp
// Place it before the creation of the server

RedisFactory.Host = "127.0.0.1"; // Host
RedisFactory.Host = "127.0.0.1:6379"; // Host and port
RedisFactory.Host = "pAss_Word@127.0.0.1:6379"; // Host, port and password

RedisFactory.Db = 2; // Redis Db number

var server = // ...
```

- Connections usage
- Redis persistent options