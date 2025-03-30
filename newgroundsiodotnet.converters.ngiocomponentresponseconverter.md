# NgioComponentResponseConverter

Namespace: NewgroundsIODotNet.Converters

Converts a Component Response from JSON using JSON.NET. Does not write JSON.

```csharp
public class NgioComponentResponseConverter : Newtonsoft.Json.JsonConverter`1[[NewgroundsIODotNet.Components.Interfaces.INgioComponentResponse, NewgroundsIODotNet, Version=1.1.0.0, Culture=neutral, PublicKeyToken=null]]
```

Inheritance [Object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → JsonConverter → JsonConverter&lt;INgioComponentResponse&gt; → [NgioComponentResponseConverter](./newgroundsiodotnet.converters.ngiocomponentresponseconverter.md)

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

### **NgioComponentResponseConverter()**

```csharp
public NgioComponentResponseConverter()
```

## Methods

### **WriteJson(JsonWriter, INgioComponentResponse, JsonSerializer)**

```csharp
public void WriteJson(JsonWriter writer, INgioComponentResponse value, JsonSerializer serializer)
```

#### Parameters

`writer` JsonWriter<br>

`value` [INgioComponentResponse](./newgroundsiodotnet.components.interfaces.ingiocomponentresponse.md)<br>

`serializer` JsonSerializer<br>

### **ReadJson(JsonReader, Type, INgioComponentResponse, Boolean, JsonSerializer)**

```csharp
public INgioComponentResponse ReadJson(JsonReader reader, Type objectType, INgioComponentResponse existingValue, bool hasExistingValue, JsonSerializer serializer)
```

#### Parameters

`reader` JsonReader<br>

`objectType` [Type](https://docs.microsoft.com/en-us/dotnet/api/system.type)<br>

`existingValue` [INgioComponentResponse](./newgroundsiodotnet.components.interfaces.ingiocomponentresponse.md)<br>

`hasExistingValue` [Boolean](https://docs.microsoft.com/en-us/dotnet/api/system.boolean)<br>

`serializer` JsonSerializer<br>

#### Returns

[INgioComponentResponse](./newgroundsiodotnet.components.interfaces.ingiocomponentresponse.md)<br>
