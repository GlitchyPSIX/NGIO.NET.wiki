# LogInfo

Namespace: NewgroundsIODotNet.Logging

Generic logging information to be handled by platform-specific logging.

```csharp
public struct LogInfo
```

Inheritance [Object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → [ValueType](https://docs.microsoft.com/en-us/dotnet/api/system.valuetype) → [LogInfo](./newgroundsiodotnet.logging.loginfo.md)

## Properties

### **Message**

Message to log

```csharp
public string Message { get; set; }
```

#### Property Value

[String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

### **Severity**

Severity of the log.

```csharp
public LogSeverity Severity { get; set; }
```

#### Property Value

[LogSeverity](./newgroundsiodotnet.logging.logseverity.md)<br>

### **Context**

Any object that can serve as context for the log.

```csharp
public object Context { get; set; }
```

#### Property Value

[Object](https://docs.microsoft.com/en-us/dotnet/api/system.object)<br>
