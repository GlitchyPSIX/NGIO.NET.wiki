# INgioComponentRequest

Namespace: NewgroundsIODotNet.Components.Interfaces

```csharp
public interface INgioComponentRequest
```

## Properties

### **Component**

Component's name.

```csharp
public abstract string Component { get; }
```

#### Property Value

[String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

### **Parameters**

Component's parameters. Only supply manually if you know what you're doing.

```csharp
public abstract Dictionary<string, object> Parameters { get; }
```

#### Property Value

[Dictionary&lt;String, Object&gt;](https://docs.microsoft.com/en-us/dotnet/api/system.collections.generic.dictionary-2)<br>

### **Echo**

Value is returned verbatim by the server.

```csharp
public abstract object Echo { get; set; }
```

#### Property Value

[Object](https://docs.microsoft.com/en-us/dotnet/api/system.object)<br>

### **RequiresSecureCall**

Whether this component will be made into a secure execution call if Encryption is enabled. Stripped from the final JSON.

```csharp
public abstract bool RequiresSecureCall { get; }
```

#### Property Value

[Boolean](https://docs.microsoft.com/en-us/dotnet/api/system.boolean)<br>
