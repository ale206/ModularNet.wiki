# `EnumHelper` (`ModularNet.Shared.Helpers`)

Static utility class providing extension methods for enum types.

## Methods

- **`string GetDescription<T>(this T e) where T : IConvertible`**: Uses reflection to return the `[Description("...")]` attribute value on an enum member, or `string.Empty` if no `DescriptionAttribute` is present.

```csharp
using System.ComponentModel;

public enum OrderStatus
{
    [Description("Order Received")]
    Received,

    [Description("Processing Payment")]
    Processing
}
```
