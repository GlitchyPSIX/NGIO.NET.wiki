# EventLogEventResponse

Namespace: NewgroundsIODotNet.Components.Responses.Event

One Logging response to rule them all (they all have the same response.)

```csharp
public class EventLogEventResponse : NewgroundsIODotNet.Components.Interfaces.INgioComponentResponse
```

Inheritance [Object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → [EventLogEventResponse](./newgroundsiodotnet.components.responses.event.eventlogeventresponse.md)<br>
Implements [INgioComponentResponse](./newgroundsiodotnet.components.interfaces.ingiocomponentresponse.md)

## Properties

### **Component**

The value returned by this property in this class is not standard in NG documentation because this is a combined response.

```csharp
public string Component { get; }
```

#### Property Value

[String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

### **Success**

```csharp
public bool Success { get; }
```

#### Property Value

[Boolean](https://docs.microsoft.com/en-us/dotnet/api/system.boolean)<br>

### **Data**

```csharp
public Dictionary<string, object> Data { get; }
```

#### Property Value

[Dictionary&lt;String, Object&gt;](https://docs.microsoft.com/en-us/dotnet/api/system.collections.generic.dictionary-2)<br>

### **Debug**

```csharp
public bool Debug { get; }
```

#### Property Value

[Boolean](https://docs.microsoft.com/en-us/dotnet/api/system.boolean)<br>

### **Error**

```csharp
public Nullable<NgioServerError> Error { get; }
```

#### Property Value

[Nullable&lt;NgioServerError&gt;](https://docs.microsoft.com/en-us/dotnet/api/system.nullable-1)<br>

### **EventName**

Event name that was logged

```csharp
public string EventName { get; }
```

#### Property Value

[String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>
