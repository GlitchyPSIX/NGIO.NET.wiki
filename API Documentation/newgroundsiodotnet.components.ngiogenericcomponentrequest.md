# NgioGenericComponentRequest

Namespace: NewgroundsIODotNet.Components

```csharp
public struct NgioGenericComponentRequest
```

Inheritance [Object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → [ValueType](https://docs.microsoft.com/en-us/dotnet/api/system.valuetype) → [NgioGenericComponentRequest](./newgroundsiodotnet.components.ngiogenericcomponentrequest.md)<br>
Implements [INgioComponentRequest](./newgroundsiodotnet.components.interfaces.ingiocomponentrequest.md)<br>
Attributes JsonConverterAttribute

## Properties

### **Component**

```csharp
public string Component { get; set; }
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

### **RequiresSecureCall**

```csharp
public bool RequiresSecureCall { get; set; }
```

#### Property Value

[Boolean](https://docs.microsoft.com/en-us/dotnet/api/system.boolean)<br>

## Constructors

### **NgioGenericComponentRequest(String, Object)**

```csharp
NgioGenericComponentRequest(string component, object echo)
```

#### Parameters

`component` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

`echo` [Object](https://docs.microsoft.com/en-us/dotnet/api/system.object)<br>
