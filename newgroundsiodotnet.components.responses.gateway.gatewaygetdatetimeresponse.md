# GatewayGetDateTimeResponse

Namespace: NewgroundsIODotNet.Components.Responses.Gateway

Response to a request to get the date and time from the server.

```csharp
public class GatewayGetDateTimeResponse : NewgroundsIODotNet.Components.Interfaces.INgioComponentResponse
```

Inheritance [Object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → [GatewayGetDateTimeResponse](./newgroundsiodotnet.components.responses.gateway.gatewaygetdatetimeresponse.md)<br>
Implements [INgioComponentResponse](./newgroundsiodotnet.components.interfaces.ingiocomponentresponse.md)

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

### **Date**

The date you asked for

```csharp
public DateTime Date { get; }
```

#### Property Value

[DateTime](https://docs.microsoft.com/en-us/dotnet/api/system.datetime)<br>
