# SecurityLevel

Namespace: NewgroundsIODotNet.Enums

```csharp
public enum SecurityLevel
```

Inheritance [Object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → [ValueType](https://docs.microsoft.com/en-us/dotnet/api/system.valuetype) → [Enum](https://docs.microsoft.com/en-us/dotnet/api/system.enum) → [SecurityLevel](./newgroundsiodotnet.enums.securitylevel.md)<br>
Implements [IComparable](https://docs.microsoft.com/en-us/dotnet/api/system.icomparable), [ISpanFormattable](https://docs.microsoft.com/en-us/dotnet/api/system.ispanformattable), [IFormattable](https://docs.microsoft.com/en-us/dotnet/api/system.iformattable), [IConvertible](https://docs.microsoft.com/en-us/dotnet/api/system.iconvertible)

## Fields

| Name | Value | Description |
| --- | --: | --- |
| None | 0 | Encrypts no [Component](./newgroundsiodotnet.components.interfaces.ingiocomponentrequest.md). |
| OnlyRequired | 1 | Only encrypts [Components](./newgroundsiodotnet.components.interfaces.ingiocomponentrequest.md) that have [RequiresSecureCall](./newgroundsiodotnet.components.interfaces.ingiocomponentrequest.md#requiressecurecall) set to `true`. |
| ForceAll | 2 | Encrypts every [Component](./newgroundsiodotnet.components.interfaces.ingiocomponentrequest.md) in the request. |
