# Session

Namespace: NewgroundsIODotNet.DataModels

Represents a user's session.

```csharp
public struct Session
```

Inheritance [Object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → [ValueType](https://docs.microsoft.com/en-us/dotnet/api/system.valuetype) → [Session](./newgroundsiodotnet.datamodels.session.md)

## Properties

### **Expired**

If true, the session_id is expired. Use App.startSession to get a new one.

```csharp
public bool Expired { get; }
```

#### Property Value

[Boolean](https://docs.microsoft.com/en-us/dotnet/api/system.boolean)<br>

### **Id**

A unique session identifier

```csharp
public string Id { get; set; }
```

#### Property Value

[String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

### **PassportUrl**

If the session has no associated user but is not expired, this property will provide a URL that can be used to sign the user in.

```csharp
public string PassportUrl { get; }
```

#### Property Value

[String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

### **RememberSession**

If true, the user would like you to remember their session id.

```csharp
public bool RememberSession { get; }
```

#### Property Value

[Boolean](https://docs.microsoft.com/en-us/dotnet/api/system.boolean)<br>

### **User**

The user associated with the session.

```csharp
public Nullable<User> User { get; }
```

#### Property Value

[Nullable&lt;User&gt;](https://docs.microsoft.com/en-us/dotnet/api/system.nullable-1)<br>

## Constructors

### **Session(Boolean, String, String, Boolean, Nullable&lt;User&gt;)**

```csharp
Session(bool expired, string id, string passportUrl, bool rememberSession, Nullable<User> user)
```

#### Parameters

`expired` [Boolean](https://docs.microsoft.com/en-us/dotnet/api/system.boolean)<br>

`id` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

`passportUrl` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

`rememberSession` [Boolean](https://docs.microsoft.com/en-us/dotnet/api/system.boolean)<br>

`user` [Nullable&lt;User&gt;](https://docs.microsoft.com/en-us/dotnet/api/system.nullable-1)<br>
