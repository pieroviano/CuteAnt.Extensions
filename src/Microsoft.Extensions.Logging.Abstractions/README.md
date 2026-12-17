# Net4x.Extensions.Logging.Abstractions

Logging abstractions: `ILogger`, `ILogger<T>`, `ILoggerFactory`, `ILoggerProvider`, the `Log*` extension methods, and loggers that do nothing. A port of `Microsoft.Extensions.Logging.Abstractions`.

## Installation

```xml
<PackageReference Include="Net4x.Extensions.Logging.Abstractions" Version="2.5.0.*" />
```

Target frameworks: `net20`, `net30`, `net35`, `net40`, `net45`, `net451`.

## Usage

Reference this package from libraries that write logs.

```csharp
using System;
using Microsoft.Extensions.Logging;
using Microsoft.Extensions.Logging.Abstractions;

public class OrderService
{
    private readonly ILogger _logger;

    public OrderService() : this(NullLogger<OrderService>.Instance) { }
    public OrderService(ILogger<OrderService> logger) { _logger = logger; }

    public void Place(int orderId)
    {
        _logger.LogInformation("Placing order {OrderId}", orderId);
        try
        {
            // ...
        }
        catch (Exception ex)
        {
            _logger.LogError(ex, "Order {OrderId} failed", orderId);
            throw;
        }
    }
}
```

## Notes

- Use message templates such as `{OrderId}` rather than string concatenation, so that providers can read the values.
- For messages logged very often, `LoggerMessage.Define` creates cached delegates that avoid parsing the template each time.
- This package doesn't write logs anywhere. The application needs `Net4x.Extensions.Logging.Library` and a logging provider.

## Related packages

- `Net4x.Extensions.Logging.Library`: the logger factory and filtering

## More information

This package is part of [CuteAnt.Extensions](https://github.com/pieroviano/CuteAnt.Extensions), a set of ports of .NET libraries to older versions of the .NET Framework. It's licensed under Apache-2.0.
