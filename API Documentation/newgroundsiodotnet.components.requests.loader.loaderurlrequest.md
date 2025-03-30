# LoaderUrlRequest

Namespace: NewgroundsIODotNet.Components.Requests.Loader

Request that represents one of the many specific Loader URL types Newgrounds provides.

```csharp
public class LoaderUrlRequest : NewgroundsIODotNet.Components.Interfaces.INgioComponentRequest
```

Inheritance [Object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → [LoaderUrlRequest](./newgroundsiodotnet.components.requests.loader.loaderurlrequest.md)<br>
Implements [INgioComponentRequest](./newgroundsiodotnet.components.interfaces.ingiocomponentrequest.md)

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

Host where the game is running

```csharp
public string Host { get; set; }
```

#### Property Value

[String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

### **LogStat**

Whether to log this referral call in Stats

```csharp
public bool LogStat { get; set; }
```

#### Property Value

[Boolean](https://docs.microsoft.com/en-us/dotnet/api/system.boolean)<br>

## Constructors

### **LoaderUrlRequest(Dictionary&lt;String, Object&gt;, Object)**

Use this constructor only if you know what you're doing.

```csharp
public LoaderUrlRequest(Dictionary<string, object> parameters, object echo)
```

#### Parameters

`parameters` [Dictionary&lt;String, Object&gt;](https://docs.microsoft.com/en-us/dotnet/api/system.collections.generic.dictionary-2)<br>
Manually provided component parameters

`echo` [Object](https://docs.microsoft.com/en-us/dotnet/api/system.object)<br>
NGIO Echo response

### **LoaderUrlRequest(StandardLoaderType, String, Boolean)**

```csharp
public LoaderUrlRequest(StandardLoaderType type, string host, bool logStat)
```

#### Parameters

`type` [StandardLoaderType](./newgroundsiodotnet.enums.standardloadertype.md)<br>

`host` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

`logStat` [Boolean](https://docs.microsoft.com/en-us/dotnet/api/system.boolean)<br>
