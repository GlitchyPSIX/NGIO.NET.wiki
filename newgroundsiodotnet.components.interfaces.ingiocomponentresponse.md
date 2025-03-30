# INgioComponentResponse

Namespace: NewgroundsIODotNet.Components.Interfaces

```csharp
public interface INgioComponentResponse
```

## Properties

### **Component**

Component's name.

```csharp
public abstract string Component { get; }
```

#### Property Value

[String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

### **Success**

Whether this component's response returned a success.

```csharp
public abstract bool Success { get; }
```

#### Property Value

[Boolean](https://docs.microsoft.com/en-us/dotnet/api/system.boolean)<br>

### **Data**

Component's response data.

```csharp
public abstract Dictionary<string, object> Data { get; }
```

#### Property Value

[Dictionary&lt;String, Object&gt;](https://docs.microsoft.com/en-us/dotnet/api/system.collections.generic.dictionary-2)<br>

### **Debug**

Whether debug mode was enabled

```csharp
public abstract bool Debug { get; }
```

#### Property Value

[Boolean](https://docs.microsoft.com/en-us/dotnet/api/system.boolean)<br>

### **Error**

If success is `false`, this will contain error information.

```csharp
public abstract Nullable<NgioServerError> Error { get; }
```

#### Property Value

[Nullable&lt;NgioServerError&gt;](https://docs.microsoft.com/en-us/dotnet/api/system.nullable-1)<br>
