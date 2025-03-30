# AppCheckSessionResponse

Namespace: NewgroundsIODotNet.Components.Responses.App

Response from a session check.

```csharp
public class AppCheckSessionResponse : NewgroundsIODotNet.Components.Interfaces.INgioComponentResponse, NewgroundsIODotNet.Components.Interfaces.INgioSessionResponse
```

Inheritance [Object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → [AppCheckSessionResponse](./newgroundsiodotnet.components.responses.app.appchecksessionresponse.md)<br>
Implements [INgioComponentResponse](./newgroundsiodotnet.components.interfaces.ingiocomponentresponse.md), [INgioSessionResponse](./newgroundsiodotnet.components.interfaces.ingiosessionresponse.md)

## Properties

### **Component**

```csharp
public string Component { get; }
```

#### Property Value

[String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

### **Success**

```csharp
public bool Success { get; set; }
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

### **Session**

Session object returned by the check.

```csharp
public Nullable<Session> Session { get; }
```

#### Property Value

[Nullable&lt;Session&gt;](https://docs.microsoft.com/en-us/dotnet/api/system.nullable-1)<br>
