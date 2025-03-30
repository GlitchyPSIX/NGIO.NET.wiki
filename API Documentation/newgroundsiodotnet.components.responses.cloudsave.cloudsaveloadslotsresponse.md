# CloudSaveLoadSlotsResponse

Namespace: NewgroundsIODotNet.Components.Responses.CloudSave

Response to a request to load Cloud Save slots.

```csharp
public class CloudSaveLoadSlotsResponse : NewgroundsIODotNet.Components.Interfaces.INgioComponentResponse
```

Inheritance [Object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → [CloudSaveLoadSlotsResponse](./newgroundsiodotnet.components.responses.cloudsave.cloudsaveloadslotsresponse.md)<br>
Implements [INgioComponentResponse](./newgroundsiodotnet.components.interfaces.ingiocomponentresponse.md)

## Properties

### **Component**

```csharp
public string Component { get; }
```

#### Property Value

[String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

### **Success**

```csharp
public bool Success { get; }
```

#### Property Value

[Boolean](https://docs.microsoft.com/en-us/dotnet/api/system.boolean)<br>

### **Data**

```csharp
public Dictionary<string, object> Data { get; }
```

#### Property Value

[Dictionary&lt;String, Object&gt;](https://docs.microsoft.com/en-us/dotnet/api/system.collections.generic.dictionary-2)<br>

### **Debug**

```csharp
public bool Debug { get; }
```

#### Property Value

[Boolean](https://docs.microsoft.com/en-us/dotnet/api/system.boolean)<br>

### **Error**

```csharp
public Nullable<NgioServerError> Error { get; }
```

#### Property Value

[Nullable&lt;NgioServerError&gt;](https://docs.microsoft.com/en-us/dotnet/api/system.nullable-1)<br>

### **AppId**

The App ID of another, approved app to load slot data from.

```csharp
public string AppId { get; }
```

#### Property Value

[String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

### **Slots**

Received Cloud Save slots

```csharp
public SaveSlot[] Slots { get; }
```

#### Property Value

[SaveSlot[]](./newgroundsiodotnet.datamodels.saveslot.md)<br>
