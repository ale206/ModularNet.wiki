# Overview

The `EnumHelper` class, found in the `ModularNet.Shared.Helpers` namespace, is a `static` utility class designed to provide helper methods for working with enumeration (Enum) types. Its primary function in this implementation is to retrieve human-readable descriptions associated with enum values using the `System.ComponentModel.DescriptionAttribute`.

Being part of the **Shared** layer, its methods can be utilised by any project referencing `ModularNet.Shared`, such as the Business Logic or API layers, often for displaying user-friendly enum representations.

# Methods

### `static string GetDescription<T>(this T e) where T : IConvertible`

* **Type:** Extension Method. This method extends enum types directly, allowing you to call it like `myEnumValue.GetDescription()`.
* **Purpose:** Retrieves the string value defined in the `[Description("...")]` attribute applied to a specific enum member.
* **Input:** An enum value (`e`). The generic constraint `where T : IConvertible` ensures it works with enum types.
* **Mechanism:**
    1. Uses **Reflection** to inspect the type and members of the input enum value `e`.
    2. It iterates through the defined values of the enum type.
    3. When it finds the field corresponding to the input enum value `e`, it looks for a `DescriptionAttribute` applied to that field.
    4. If a `DescriptionAttribute` is found, its `Description` property (the string value provided in the attribute) is returned.
    5. If the input value doesn't match a defined enum member or the matching member does not have a `DescriptionAttribute`, the method returns `string.Empty`.

* **Example:**

  Consider this enum:
  ```csharp
  using System.ComponentModel;

  public enum OrderStatus
  {
      [Description("Order Received")]
      Received,

      [Description("Processing Payment")]
      Processing
  }