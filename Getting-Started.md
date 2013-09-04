HangFire - это библиотека, предназначенная для работы с фоновыми заданиями в приложениях ASP.NET. Включает в себя веб-интерфейс для отслеживания статистики и использует Redis для организации очередей и хранения статистики по заданиям.

**Особенности HangFire**
* Простое API для описания фоновых задач и постановки их в очередь.
* Возможность работы с несколькими очередями.
* Обработка и логирование ошибок, возникающих во время обработки заданий.
* Веб-интерфейс для мониторинга состояния системы и отображения статистики.
* Возможность обработки заданий как внутри приложения ASP.NET, так и вне его.
* Возможность запуска обработчиков одновременно на нескольких серверах.
* Константное время работы как с очередью, так и с хранилищем.
* Отложенные на некоторое время задания.

Installation
------------

Install the [HangFire](http://www.nuget.org/packages/HangFire) NuGet package using Package Manager Console window:
```
Install-Package HangFire
```

Then, you need to install Redis. If you have one installed, just skip to the next section. 

For development purposes, all you need is to install the Redis either using NuGet. There are two packages, [Redis-32](http://www.nuget.org/packages/Redis-32/) and [Redis-64](http://www.nuget.org/packages/Redis-64/). You should choose the needed one and install it:

```
Install-Package Redis-64
```

For production use, read Redis Installation chapter in the wiki.

Usage
-------



```csharp
public class ConsoleWorker : HangFire.Worker
{
    public override void Perform()
    {
        Console.WriteLine(String.Format("Hello, {0}!", Args["Person"]));
    }
}
```

С помощью статических методов класса `HangFireClient` можно добавить новую задачу в очередь:
```csharp
HangFireClient.PerformAsync<ConsoleWorker>(new { Person = "world" });
```