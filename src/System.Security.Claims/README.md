# Net4x.Security.Claims

Claims-based identity for versions of the .NET Framework that don't include it: `Claim`, `ClaimsIdentity`, `ClaimsPrincipal`, and claims-based versions of `GenericIdentity` and `GenericPrincipal`.

## Installation

```xml
<PackageReference Include="Net4x.Security.Claims" Version="2.5.0.*" />
```

Target frameworks: `net35`, `net40`.

## Usage

> [!IMPORTANT]
> The types are in **`System.Text.Claims`**, not in `System.Security.Claims` as in .NET Framework 4.5.

```csharp
using System;
using System.Text.Claims;

public static class Program
{
    public static void Main()
    {
        var identity = new ClaimsIdentity(new[]
        {
            new Claim(ClaimTypes.Name, "ada"),
            new Claim(ClaimTypes.Role, "Admin")
        }, "Custom");
        var principal = new ClaimsPrincipal(identity);

        Console.WriteLine(principal.Identity.Name);            // ada
        Console.WriteLine(principal.Identity.IsAuthenticated); // True
        Console.WriteLine(principal.IsInRole("Admin"));        // True
    }
}
```

## Notes

- An identity is authenticated only if you pass a non-empty authentication type.
- `GenericIdentity` and `GenericPrincipal` are in `CuteAnt.Security.Principal`. Don't confuse them with the framework types of the same name in `System.Security.Principal`.
- These types are unrelated to the ones in .NET Framework 4.5. When you move to `net45` or later, use the built-in `System.Security.Claims` instead.

## More information

This package is part of [CuteAnt.Extensions](https://github.com/pieroviano/CuteAnt.Extensions), a set of ports of .NET libraries to older versions of the .NET Framework. It's licensed under Apache-2.0.
