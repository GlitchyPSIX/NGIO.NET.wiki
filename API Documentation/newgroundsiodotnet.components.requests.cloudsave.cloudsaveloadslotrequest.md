# CloudSaveLoadSlotRequest

Namespace: NewgroundsIODotNet.Components.Requests.CloudSave

Request to load up a single Cloud Save slot.

```csharp
public class CloudSaveLoadSlotRequest : NewgroundsIODotNet.Components.Interfaces.INgioComponentRequest
```

Inheritance [Object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → [CloudSaveLoadSlotRequest](./newgroundsiodotnet.components.requests.cloudsave.cloudsaveloadslotrequest.md)<br>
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

### **CloudSaveId**

Cloud Save slot to load

```csharp
public int CloudSaveId { get; set; }
```

#### Property Value

[Int32](https://docs.microsoft.com/en-us/dotnet/api/system.int32)<br>

### **AppId**

App ID to load save slots from. Leave null to use the current app.

```csharp
public string AppId { get; set; }
```

#### Property Value

[String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

## Constructors

### **CloudSaveLoadSlotRequest(Dictionary&lt;String, Object&gt;, Object)**

Use this constructor only if you know what you're doing.

```csharp
public CloudSaveLoadSlotRequest(Dictionary<string, object> parameters, object echo)
```

#### Parameters

`parameters` [Dictionary&lt;String, Object&gt;](https://docs.microsoft.com/en-us/dotnet/api/system.collections.generic.dictionary-2)<br>
Manually provided component parameters

`echo` [Object](https://docs.microsoft.com/en-us/dotnet/api/system.object)<br>
NGIO Echo response

### **CloudSaveLoadSlotRequest(Int32, String)**

```csharp
public CloudSaveLoadSlotRequest(int saveId, string appId)
```

#### Parameters

`saveId` [Int32](https://docs.microsoft.com/en-us/dotnet/api/system.int32)<br>

`appId` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>
