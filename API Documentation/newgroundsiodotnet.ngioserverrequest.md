# NgioServerRequest

Namespace: NewgroundsIODotNet

Don't instantiate this class directly. Let a NgioCommunicator implementation handle that.

```csharp
public class NgioServerRequest
```

Inheritance [Object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → [NgioServerRequest](./newgroundsiodotnet.ngioserverrequest.md)

## Properties

### **SecurityLevel**

Sets whether the server request is Secure. Used for the JSON converter to determine whether to serialize as encrypted.

```csharp
public SecurityLevel SecurityLevel { get; set; }
```

#### Property Value

[SecurityLevel](./newgroundsiodotnet.enums.securitylevel.md)<br>

### **Secured**

Whether the server request is coming from an app with encryption enabled.

```csharp
public bool Secured { get; }
```

#### Property Value

[Boolean](https://docs.microsoft.com/en-us/dotnet/api/system.boolean)<br>

### **AppId**

Your application's unique ID. Set from the Communicator's information.

```csharp
public string AppId { get; }
```

#### Property Value

[String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

### **ExecutedComponents**

An Execute [(component request)](./newgroundsiodotnet.components.interfaces.ingiocomponentrequest.md) object ,or array of one-or-more Execute objects.

```csharp
public INgioComponentRequest[] ExecutedComponents { get; set; }
```

#### Property Value

[INgioComponentRequest[]](./newgroundsiodotnet.components.interfaces.ingiocomponentrequest.md)<br>

### **SessionId**

Session ID to be used with this request. Only set manually if you know what you're doing.

```csharp
public string SessionId { get; set; }
```

#### Property Value

[String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

### **Debug**

If set to `true`, calls will be executed in debug mode.

```csharp
public bool Debug { get; set; }
```

#### Property Value

[Boolean](https://docs.microsoft.com/en-us/dotnet/api/system.boolean)<br>

### **Echo**

An optional value that will be returned, verbatim, in the [NgioServerResponse](./newgroundsiodotnet.ngioserverresponse.md) object.

```csharp
public object Echo { get; set; }
```

#### Property Value

[Object](https://docs.microsoft.com/en-us/dotnet/api/system.object)<br>

## Constructors

### **NgioServerRequest(NgioCommunicator, Nullable&lt;Session&gt;)**

```csharp
public NgioServerRequest(NgioCommunicator communicator, Nullable<Session> forceSession)
```

#### Parameters

`communicator` [NgioCommunicator](./newgroundsiodotnet.ngiocommunicator.md)<br>

`forceSession` [Nullable&lt;Session&gt;](https://docs.microsoft.com/en-us/dotnet/api/system.nullable-1)<br>
