# NgioServerResponse

Namespace: NewgroundsIODotNet

```csharp
public class NgioServerResponse
```

Inheritance [Object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → [NgioServerResponse](./newgroundsiodotnet.ngioserverresponse.md)

## Properties

### **AppId**

```csharp
public string AppId { get; set; }
```

#### Property Value

[String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

### **Success**

```csharp
public bool Success { get; set; }
```

#### Property Value

[Boolean](https://docs.microsoft.com/en-us/dotnet/api/system.boolean)<br>

### **Error**

```csharp
public Nullable<NgioServerError> Error { get; set; }
```

#### Property Value

[Nullable&lt;NgioServerError&gt;](https://docs.microsoft.com/en-us/dotnet/api/system.nullable-1)<br>

### **Debug**

```csharp
public Nullable<Debug> Debug { get; set; }
```

#### Property Value

[Nullable&lt;Debug&gt;](https://docs.microsoft.com/en-us/dotnet/api/system.nullable-1)<br>

### **Echo**

```csharp
public string Echo { get; set; }
```

#### Property Value

[String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

### **Results**

```csharp
public INgioComponentResponse[] Results { get; set; }
```

#### Property Value

[INgioComponentResponse[]](./newgroundsiodotnet.components.interfaces.ingiocomponentresponse.md)<br>

### **ApiVersion**

```csharp
public string ApiVersion { get; set; }
```

#### Property Value

[String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

## Constructors

### **NgioServerResponse(String, Boolean, Nullable&lt;NgioServerError&gt;, String, INgioComponentResponse[], String, Nullable&lt;Debug&gt;)**

```csharp
public NgioServerResponse(string appId, bool success, Nullable<NgioServerError> error, string echo, INgioComponentResponse[] results, string apiVersion, Nullable<Debug> debug)
```

#### Parameters

`appId` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

`success` [Boolean](https://docs.microsoft.com/en-us/dotnet/api/system.boolean)<br>

`error` [Nullable&lt;NgioServerError&gt;](https://docs.microsoft.com/en-us/dotnet/api/system.nullable-1)<br>

`echo` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

`results` [INgioComponentResponse[]](./newgroundsiodotnet.components.interfaces.ingiocomponentresponse.md)<br>

`apiVersion` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

`debug` [Nullable&lt;Debug&gt;](https://docs.microsoft.com/en-us/dotnet/api/system.nullable-1)<br>

## Methods

### **GetComponentResult&lt;T&gt;()**

```csharp
public T GetComponentResult<T>()
```

#### Type Parameters

`T`<br>

#### Returns

T<br>
