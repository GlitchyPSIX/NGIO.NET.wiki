# GatewayGetDateTimeRequest

Namespace: NewgroundsIODotNet.Components.Requests.Gateway

Request to get the date and time from NG.

```csharp
public class GatewayGetDateTimeRequest : NewgroundsIODotNet.Components.Interfaces.INgioComponentRequest
```

Inheritance [Object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → [GatewayGetDateTimeRequest](./newgroundsiodotnet.components.requests.gateway.gatewaygetdatetimerequest.md)<br>
Implements [INgioComponentRequest](./newgroundsiodotnet.components.interfaces.ingiocomponentrequest.md)

**Remarks:**

This component has no parameters.

## Properties

### **Component**

```csharp
public string Component { get; }
```

#### Property Value

[String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

### **RequiresSecureCall**

```csharp
public bool RequiresSecureCall { get; }
```

#### Property Value

[Boolean](https://docs.microsoft.com/en-us/dotnet/api/system.boolean)<br>

### **Parameters**

```csharp
public Dictionary<string, object> Parameters { get; }
```

#### Property Value

[Dictionary&lt;String, Object&gt;](https://docs.microsoft.com/en-us/dotnet/api/system.collections.generic.dictionary-2)<br>

### **Echo**

```csharp
public object Echo { get; set; }
```

#### Property Value

[Object](https://docs.microsoft.com/en-us/dotnet/api/system.object)<br>

## Constructors

### **GatewayGetDateTimeRequest(Object)**

```csharp
public GatewayGetDateTimeRequest(object echo)
```

#### Parameters

`echo` [Object](https://docs.microsoft.com/en-us/dotnet/api/system.object)<br>
