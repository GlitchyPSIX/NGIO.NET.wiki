# MedalGetMedalScoreRequest

Namespace: NewgroundsIODotNet.Components.Requests.Medal

Request to get the Medal Score from the logged-in user.

```csharp
public class MedalGetMedalScoreRequest : NewgroundsIODotNet.Components.Interfaces.INgioComponentRequest
```

Inheritance [Object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → [MedalGetMedalScoreRequest](./newgroundsiodotnet.components.requests.medal.medalgetmedalscorerequest.md)<br>
Implements [INgioComponentRequest](./newgroundsiodotnet.components.interfaces.ingiocomponentrequest.md)

**Remarks:**

This component has no parameters.

## Properties

### **RequiresSecureCall**

```csharp
public bool RequiresSecureCall { get; }
```

#### Property Value

[Boolean](https://docs.microsoft.com/en-us/dotnet/api/system.boolean)<br>

### **Component**

```csharp
public string Component { get; }
```

#### Property Value

[String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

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

### **MedalGetMedalScoreRequest(Object)**

```csharp
public MedalGetMedalScoreRequest(object echo)
```

#### Parameters

`echo` [Object](https://docs.microsoft.com/en-us/dotnet/api/system.object)<br>
