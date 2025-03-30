# NgioSecureRequestConverter

Namespace: NewgroundsIODotNet.Converters

This Converter encrypts the Execute components of the request if Secure is enabled in the request. Does not read JSON.

```csharp
public class NgioSecureRequestConverter : Newtonsoft.Json.JsonConverter`1[[NewgroundsIODotNet.NgioServerRequest, NewgroundsIODotNet, Version=1.1.0.0, Culture=neutral, PublicKeyToken=null]]
```

Inheritance [Object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → JsonConverter → JsonConverter&lt;NgioServerRequest&gt; → [NgioSecureRequestConverter](./newgroundsiodotnet.converters.ngiosecurerequestconverter.md)

## Properties

### **CanRead**

```csharp
public bool CanRead { get; }
```

#### Property Value

[Boolean](https://docs.microsoft.com/en-us/dotnet/api/system.boolean)<br>

### **EncryptionKey**

```csharp
public Byte[] EncryptionKey { get; set; }
```

#### Property Value

[Byte[]](https://docs.microsoft.com/en-us/dotnet/api/system.byte)<br>

### **CanWrite**

```csharp
public bool CanWrite { get; }
```

#### Property Value

[Boolean](https://docs.microsoft.com/en-us/dotnet/api/system.boolean)<br>

## Constructors

### **NgioSecureRequestConverter()**

```csharp
public NgioSecureRequestConverter()
```

## Methods

### **WriteJson(JsonWriter, NgioServerRequest, JsonSerializer)**

```csharp
public void WriteJson(JsonWriter writer, NgioServerRequest value, JsonSerializer serializer)
```

#### Parameters

`writer` JsonWriter<br>

`value` [NgioServerRequest](./newgroundsiodotnet.ngioserverrequest.md)<br>

`serializer` JsonSerializer<br>

### **ReadJson(JsonReader, Type, NgioServerRequest, Boolean, JsonSerializer)**

```csharp
public NgioServerRequest ReadJson(JsonReader reader, Type objectType, NgioServerRequest existingValue, bool hasExistingValue, JsonSerializer serializer)
```

#### Parameters

`reader` JsonReader<br>

`objectType` [Type](https://docs.microsoft.com/en-us/dotnet/api/system.type)<br>

`existingValue` [NgioServerRequest](./newgroundsiodotnet.ngioserverrequest.md)<br>

`hasExistingValue` [Boolean](https://docs.microsoft.com/en-us/dotnet/api/system.boolean)<br>

`serializer` JsonSerializer<br>

#### Returns

[NgioServerRequest](./newgroundsiodotnet.ngioserverrequest.md)<br>
