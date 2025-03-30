# MedalUnlockRequest

Namespace: NewgroundsIODotNet.Components.Requests.Medal

```csharp
public class MedalUnlockRequest : NewgroundsIODotNet.Components.Interfaces.INgioComponentRequest
```

Inheritance [Object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → [MedalUnlockRequest](./newgroundsiodotnet.components.requests.medal.medalunlockrequest.md)<br>
Implements [INgioComponentRequest](./newgroundsiodotnet.components.interfaces.ingiocomponentrequest.md)

## Properties

### **Component**

Request to unlock a Medal.

```csharp
public string Component { get; }
```

#### Property Value

[String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

**Remarks:**

This requires a Secure Call; will not work without encryption enabled.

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

### **MedalId**

ID of the Medal to unlock.

```csharp
public int MedalId { get; set; }
```

#### Property Value

[Int32](https://docs.microsoft.com/en-us/dotnet/api/system.int32)<br>

## Constructors

### **MedalUnlockRequest(Dictionary&lt;String, Object&gt;, Object)**

Use this constructor only if you know what you're doing.

```csharp
public MedalUnlockRequest(Dictionary<string, object> parameters, object echo)
```

#### Parameters

`parameters` [Dictionary&lt;String, Object&gt;](https://docs.microsoft.com/en-us/dotnet/api/system.collections.generic.dictionary-2)<br>
Manually provided component parameters

`echo` [Object](https://docs.microsoft.com/en-us/dotnet/api/system.object)<br>
NGIO Echo response

### **MedalUnlockRequest(Int32)**

```csharp
public MedalUnlockRequest(int medalId)
```

#### Parameters

`medalId` [Int32](https://docs.microsoft.com/en-us/dotnet/api/system.int32)<br>
