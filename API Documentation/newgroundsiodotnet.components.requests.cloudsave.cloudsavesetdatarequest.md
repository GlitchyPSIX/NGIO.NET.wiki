# CloudSaveSetDataRequest

Namespace: NewgroundsIODotNet.Components.Requests.CloudSave

Request to save data to a Cloud Save slot.

```csharp
public class CloudSaveSetDataRequest : NewgroundsIODotNet.Components.Interfaces.INgioComponentRequest
```

Inheritance [Object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → [CloudSaveSetDataRequest](./newgroundsiodotnet.components.requests.cloudsave.cloudsavesetdatarequest.md)<br>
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

### **Id**

ID of the Cloud Save slot to save to

```csharp
public int Id { get; set; }
```

#### Property Value

[Int32](https://docs.microsoft.com/en-us/dotnet/api/system.int32)<br>

### **Data**

Data to store

```csharp
public string Data { get; set; }
```

#### Property Value

[String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

## Constructors

### **CloudSaveSetDataRequest(Dictionary&lt;String, Object&gt;, Object)**

Use this constructor only if you know what you're doing.

```csharp
public CloudSaveSetDataRequest(Dictionary<string, object> parameters, object echo)
```

#### Parameters

`parameters` [Dictionary&lt;String, Object&gt;](https://docs.microsoft.com/en-us/dotnet/api/system.collections.generic.dictionary-2)<br>
Manually provided component parameters

`echo` [Object](https://docs.microsoft.com/en-us/dotnet/api/system.object)<br>
NGIO Echo response

### **CloudSaveSetDataRequest(String, Int32)**

```csharp
public CloudSaveSetDataRequest(string data, int id)
```

#### Parameters

`data` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

`id` [Int32](https://docs.microsoft.com/en-us/dotnet/api/system.int32)<br>

#### Exceptions

[ArgumentException](https://docs.microsoft.com/en-us/dotnet/api/system.argumentexception)<br>
Thrown if `data` is null.

**Remarks:**

Newgrounds only accepts data as string. Consider encoding to base-64 if your data is binary.
