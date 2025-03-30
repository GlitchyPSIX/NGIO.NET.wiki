# NgioComponentRequestConverter

Namespace: NewgroundsIODotNet.Converters

Converts a Component Request to a suitable JSON using JSON.NET. Does not read JSON.

```csharp
public class NgioComponentRequestConverter : Newtonsoft.Json.JsonConverter`1[[NewgroundsIODotNet.Components.Interfaces.INgioComponentRequest, NewgroundsIODotNet, Version=1.1.0.0, Culture=neutral, PublicKeyToken=null]]
```

Inheritance [Object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → JsonConverter → JsonConverter&lt;INgioComponentRequest&gt; → [NgioComponentRequestConverter](./newgroundsiodotnet.converters.ngiocomponentrequestconverter.md)

## Properties

### **CanRead**

```csharp
public bool CanRead { get; }
```

#### Property Value

[Boolean](https://docs.microsoft.com/en-us/dotnet/api/system.boolean)<br>

### **CanWrite**

```csharp
public bool CanWrite { get; }
```

#### Property Value

[Boolean](https://docs.microsoft.com/en-us/dotnet/api/system.boolean)<br>

## Constructors

### **NgioComponentRequestConverter()**

```csharp
public NgioComponentRequestConverter()
```

## Methods

### **WriteJson(JsonWriter, INgioComponentRequest, JsonSerializer)**

```csharp
public void WriteJson(JsonWriter writer, INgioComponentRequest value, JsonSerializer serializer)
```

#### Parameters

`writer` JsonWriter<br>

`value` [INgioComponentRequest](./newgroundsiodotnet.components.interfaces.ingiocomponentrequest.md)<br>

`serializer` JsonSerializer<br>

### **ReadJson(JsonReader, Type, INgioComponentRequest, Boolean, JsonSerializer)**

```csharp
public INgioComponentRequest ReadJson(JsonReader reader, Type objectType, INgioComponentRequest existingValue, bool hasExistingValue, JsonSerializer serializer)
```

#### Parameters

`reader` JsonReader<br>

`objectType` [Type](https://docs.microsoft.com/en-us/dotnet/api/system.type)<br>

`existingValue` [INgioComponentRequest](./newgroundsiodotnet.components.interfaces.ingiocomponentrequest.md)<br>

`hasExistingValue` [Boolean](https://docs.microsoft.com/en-us/dotnet/api/system.boolean)<br>

`serializer` JsonSerializer<br>

#### Returns

[INgioComponentRequest](./newgroundsiodotnet.components.interfaces.ingiocomponentrequest.md)<br>
