# NgioServerResponseConverter

Namespace: NewgroundsIODotNet.Converters

Converts a Response from JSON using JSON.NET. Does not write JSON.

```csharp
public class NgioServerResponseConverter : Newtonsoft.Json.JsonConverter`1[[NewgroundsIODotNet.NgioServerResponse, NewgroundsIODotNet, Version=1.1.0.0, Culture=neutral, PublicKeyToken=null]]
```

Inheritance [Object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → JsonConverter → JsonConverter&lt;NgioServerResponse&gt; → [NgioServerResponseConverter](./newgroundsiodotnet.converters.ngioserverresponseconverter.md)

## Properties

### **CanWrite**

```csharp
public bool CanWrite { get; }
```

#### Property Value

[Boolean](https://docs.microsoft.com/en-us/dotnet/api/system.boolean)<br>

### **CanRead**

```csharp
public bool CanRead { get; }
```

#### Property Value

[Boolean](https://docs.microsoft.com/en-us/dotnet/api/system.boolean)<br>

## Constructors

### **NgioServerResponseConverter()**

```csharp
public NgioServerResponseConverter()
```

## Methods

### **WriteJson(JsonWriter, NgioServerResponse, JsonSerializer)**

```csharp
public void WriteJson(JsonWriter writer, NgioServerResponse value, JsonSerializer serializer)
```

#### Parameters

`writer` JsonWriter<br>

`value` [NgioServerResponse](./newgroundsiodotnet.ngioserverresponse.md)<br>

`serializer` JsonSerializer<br>

### **ReadJson(JsonReader, Type, NgioServerResponse, Boolean, JsonSerializer)**

```csharp
public NgioServerResponse ReadJson(JsonReader reader, Type objectType, NgioServerResponse existingValue, bool hasExistingValue, JsonSerializer serializer)
```

#### Parameters

`reader` JsonReader<br>

`objectType` [Type](https://docs.microsoft.com/en-us/dotnet/api/system.type)<br>

`existingValue` [NgioServerResponse](./newgroundsiodotnet.ngioserverresponse.md)<br>

`hasExistingValue` [Boolean](https://docs.microsoft.com/en-us/dotnet/api/system.boolean)<br>

`serializer` JsonSerializer<br>

#### Returns

[NgioServerResponse](./newgroundsiodotnet.ngioserverresponse.md)<br>
