# AppLogViewRequest

Namespace: NewgroundsIODotNet.Components.Requests.App

Requests to log a View event to this game.

```csharp
public class AppLogViewRequest : NewgroundsIODotNet.Components.Interfaces.INgioComponentRequest
```

Inheritance [Object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → [AppLogViewRequest](./newgroundsiodotnet.components.requests.app.applogviewrequest.md)<br>
Implements [INgioComponentRequest](./newgroundsiodotnet.components.interfaces.ingiocomponentrequest.md)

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

### **Host**

Host address that is currently hosting the game

```csharp
public string Host { get; set; }
```

#### Property Value

[String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

## Constructors

### **AppLogViewRequest(Dictionary&lt;String, Object&gt;, Object)**

Use this constructor only if you know what you're doing.

```csharp
public AppLogViewRequest(Dictionary<string, object> parameters, object echo)
```

#### Parameters

`parameters` [Dictionary&lt;String, Object&gt;](https://docs.microsoft.com/en-us/dotnet/api/system.collections.generic.dictionary-2)<br>
Manually provided component parameters

`echo` [Object](https://docs.microsoft.com/en-us/dotnet/api/system.object)<br>
NGIO Echo response

### **AppLogViewRequest(String)**

```csharp
public AppLogViewRequest(string host)
```

#### Parameters

`host` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>
