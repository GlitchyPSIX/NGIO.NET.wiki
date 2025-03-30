# LoaderReferralUrlRequest

Namespace: NewgroundsIODotNet.Components.Requests.Loader

Request to execute a Referral component request.

```csharp
public class LoaderReferralUrlRequest : NewgroundsIODotNet.Components.Interfaces.INgioComponentRequest
```

Inheritance [Object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → [LoaderReferralUrlRequest](./newgroundsiodotnet.components.requests.loader.loaderreferralurlrequest.md)<br>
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

Component's parameters.

```csharp
public Dictionary<string, object> Parameters { get; }
```

#### Property Value

[Dictionary&lt;String, Object&gt;](https://docs.microsoft.com/en-us/dotnet/api/system.collections.generic.dictionary-2)<br>

**Remarks:**

Do NOT modify the "`redirect`" parameter manually, as it will not return a JSON response if not false and the library only handles JSON responses.

### **Echo**

```csharp
public object Echo { get; set; }
```

#### Property Value

[Object](https://docs.microsoft.com/en-us/dotnet/api/system.object)<br>

### **Host**

Host currently running the game

```csharp
public string Host { get; set; }
```

#### Property Value

[String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

### **LogStat**

Whether to log this referral load in Stats

```csharp
public bool LogStat { get; set; }
```

#### Property Value

[Boolean](https://docs.microsoft.com/en-us/dotnet/api/system.boolean)<br>

### **ReferralName**

Name of the referral

```csharp
public string ReferralName { get; set; }
```

#### Property Value

[String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

## Constructors

### **LoaderReferralUrlRequest(Dictionary&lt;String, Object&gt;, Object)**

Use this constructor only if you know what you're doing.

```csharp
public LoaderReferralUrlRequest(Dictionary<string, object> parameters, object echo)
```

#### Parameters

`parameters` [Dictionary&lt;String, Object&gt;](https://docs.microsoft.com/en-us/dotnet/api/system.collections.generic.dictionary-2)<br>
Manually provided component parameters

`echo` [Object](https://docs.microsoft.com/en-us/dotnet/api/system.object)<br>
NGIO Echo response

### **LoaderReferralUrlRequest(String, String, Boolean)**

```csharp
public LoaderReferralUrlRequest(string host, string referralName, bool logStat)
```

#### Parameters

`host` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

`referralName` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

`logStat` [Boolean](https://docs.microsoft.com/en-us/dotnet/api/system.boolean)<br>
