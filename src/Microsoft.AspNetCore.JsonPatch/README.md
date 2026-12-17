# Net4x.AspNetCore.JsonPatch

JSON Patch ([RFC 6902](https://www.rfc-editor.org/rfc/rfc6902)) support: create patch documents, serialize them and apply them to objects. A port of `Microsoft.AspNetCore.JsonPatch`.

## Installation

```xml
<PackageReference Include="Net4x.AspNetCore.JsonPatch" Version="2.5.0.*" />
```

Target frameworks: `net20`, `net30`, `net35`, `net40`, `net45`, `net451`.

## Usage

```csharp
using System;
using Microsoft.AspNetCore.JsonPatch;
using Newtonsoft.Json;

public class Customer
{
    public string Name { get; set; }
    public string City { get; set; }
}

public static class Program
{
    public static void Main()
    {
        var customer = new Customer { Name = "Ada", City = "Paris" };

        // Apply a patch received as JSON
        string json = "[{ \"op\": \"replace\", \"path\": \"/city\", \"value\": \"London\" }]";
        var patch = JsonConvert.DeserializeObject<JsonPatchDocument<Customer>>(json);
        patch.ApplyTo(customer);
        Console.WriteLine(customer.City); // London

        // Build a patch in code
        var update = new JsonPatchDocument<Customer>();
        update.Replace(c => c.Name, "Grace");
        Console.WriteLine(JsonConvert.SerializeObject(update)); // [{"value":"Grace","path":"/Name","op":"replace"}]
    }
}
```

## Notes

- The supported operations are `add`, `remove`, `replace`, `move`, `copy` and `test`.
- Without an error callback, an operation that can't be applied throws `JsonPatchException`. Pass an `Action<JsonPatchError>` to `ApplyTo` to collect errors instead.
- Operations are applied in order, and changes made before a failure aren't rolled back.
- `DynamicObject` targets aren't supported on `net20`, `net30` and `net35`.
- Serialization uses Newtonsoft.Json.

## More information

This package is part of [CuteAnt.Extensions](https://github.com/pieroviano/CuteAnt.Extensions), a set of ports of .NET libraries to older versions of the .NET Framework. It's licensed under Apache-2.0.
