# AppStartSessionResponse

Namespace: NewgroundsIODotNet.Components.Responses.App

```csharp
public class AppStartSessionResponse : NewgroundsIODotNet.Components.Interfaces.INgioComponentResponse, NewgroundsIODotNet.Components.Interfaces.INgioSessionResponse
```

Inheritance [Object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → [AppStartSessionResponse](./newgroundsiodotnet.components.responses.app.appstartsessionresponse.md)<br>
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

### **Session**

The newly created session

```csharp
public Nullable<Session> Session { get; }
```

#### Property Value

[Nullable&lt;Session&gt;](https://docs.microsoft.com/en-us/dotnet/api/system.nullable-1)<br>
