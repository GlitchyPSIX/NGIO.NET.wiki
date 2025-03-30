# Debug

Namespace: NewgroundsIODotNet.DataModels

Newgrounds.IO Debug object.

```csharp
public struct Debug
```

Inheritance [Object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → [ValueType](https://docs.microsoft.com/en-us/dotnet/api/system.valuetype) → [Debug](./newgroundsiodotnet.datamodels.debug.md)

## Properties

### **ExecutionTime**

The time, in milliseconds, that it took to execute a request.

```csharp
public string ExecutionTime { get; }
```

#### Property Value

[String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

### **Request**

A copy of the NON DESERIALIZED request object that was posted to the server.

```csharp
public object Request { get; }
```

#### Property Value

[Object](https://docs.microsoft.com/en-us/dotnet/api/system.object)<br>
