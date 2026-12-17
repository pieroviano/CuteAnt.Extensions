# Net4x.Reflection.Metadata

A low-level reader and writer for .NET (ECMA-335) metadata and PE files. It inspects assemblies without loading them. A port of `System.Reflection.Metadata`.

## Installation

```xml
<PackageReference Include="Net4x.Reflection.Metadata" Version="2.5.0.*" />
```

Target frameworks: `net40`.

## Usage

```csharp
using System;
using System.IO;
using System.Reflection.Metadata;
using System.Reflection.PortableExecutable;

public static class Program
{
    public static void Main()
    {
        string path = typeof(Program).Assembly.Location;

        using (var stream = File.OpenRead(path))
        using (var peReader = new PEReader(stream))
        {
            MetadataReader reader = peReader.GetMetadataReader();
            foreach (TypeDefinitionHandle handle in reader.TypeDefinitions)
            {
                TypeDefinition type = reader.GetTypeDefinition(handle);
                Console.WriteLine(reader.GetString(type.Name)); // <Module>, Program, ...
            }
        }
    }
}
```

## Notes

- `MetadataReader` reads memory owned by the `PEReader`. Don't use it after disposing the `PEReader`.
- Check `peReader.HasMetadata` first if the file might not be a .NET assembly.
- To write assemblies, use `MetadataBuilder` (`System.Reflection.Metadata.Ecma335`) and `ManagedPEBuilder` (`System.Reflection.PortableExecutable`).

## Related packages

- `Net4x.Collections.Immutable`: the immutable collections used by this API

## More information

This package is part of [CuteAnt.Extensions](https://github.com/pieroviano/CuteAnt.Extensions), a set of ports of .NET libraries to older versions of the .NET Framework. It's licensed under Apache-2.0.
