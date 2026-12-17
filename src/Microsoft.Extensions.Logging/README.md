# Net4x.Extensions.Logging.Library

The default logging infrastructure: `LoggerFactory`, log level filtering, and registration with dependency injection. A port of `Microsoft.Extensions.Logging`.

## Installation

```xml
<PackageReference Include="Net4x.Extensions.Logging.Library" Version="2.5.0.*" />
```

Target frameworks: `net20`, `net30`, `net35`, `net40`, `net45`, `net451`.

## Usage

No logging provider is included, so you need to supply one. This example writes a minimal console provider:

```csharp
using System;
using Microsoft.Extensions.DependencyInjection;
using Microsoft.Extensions.Logging;

public class ConsoleLoggerProvider : ILoggerProvider
{
    public ILogger CreateLogger(string categoryName) { return new ConsoleLogger(categoryName); }
    public void Dispose() { }

    private class ConsoleLogger : ILogger, IDisposable
    {
        private readonly string _category;
        public ConsoleLogger(string category) { _category = category; }

        public IDisposable BeginScope<TState>(TState state) { return this; }
        public bool IsEnabled(LogLevel logLevel) { return logLevel != LogLevel.None; }
        public void Dispose() { }

        public void Log<TState>(LogLevel logLevel, EventId eventId, TState state,
            Exception exception, Func<TState, Exception, string> formatter)
        {
            Console.WriteLine(logLevel + " " + _category + ": " + formatter(state, exception));
        }
    }
}

public static class Program
{
    public static void Main()
    {
        var services = new ServiceCollection();
        services.AddLogging(builder => builder
            .SetMinimumLevel(LogLevel.Debug)
            .AddFilter("Noisy", LogLevel.Warning)
            .AddProvider(new ConsoleLoggerProvider()));

        using (var provider = services.BuildServiceProvider())
        {
            var factory = provider.GetRequiredService<ILoggerFactory>();
            factory.CreateLogger("App").LogDebug("Started {Name}", "demo"); // Debug App: Started demo
            factory.CreateLogger("Noisy").LogInformation("Hidden");         // filtered out
        }
    }
}
```

## Notes

- With `AddLogging`, the default minimum level is `Information`.
- Filters match category names by prefix, and the most specific filter applies.

## Related packages

- `Net4x.Extensions.Logging.Abstractions`: the interfaces and `Log*` methods
- `Net4x.Extensions.DependencyInjection.Library`: the container

## More information

This package is part of [CuteAnt.Extensions](https://github.com/pieroviano/CuteAnt.Extensions), a set of ports of .NET libraries to older versions of the .NET Framework. It's licensed under Apache-2.0.
