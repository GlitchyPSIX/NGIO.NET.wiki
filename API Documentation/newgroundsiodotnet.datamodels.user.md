# User

Namespace: NewgroundsIODotNet.DataModels

Represents a user.

```csharp
public struct User
```

Inheritance [Object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → [ValueType](https://docs.microsoft.com/en-us/dotnet/api/system.valuetype) → [User](./newgroundsiodotnet.datamodels.user.md)

## Properties

### **Id**

The user's numeric ID.

```csharp
public int Id { get; set; }
```

#### Property Value

[Int32](https://docs.microsoft.com/en-us/dotnet/api/system.int32)<br>

### **Name**

The user's textual name.

```csharp
public string Name { get; set; }
```

#### Property Value

[String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

### **IsSupporter**

Returns true if the user has a Newgrounds Supporter upgrade.

```csharp
public bool IsSupporter { get; set; }
```

#### Property Value

[Boolean](https://docs.microsoft.com/en-us/dotnet/api/system.boolean)<br>

### **Icons**

The user's icon images.

```csharp
public UserIcons Icons { get; set; }
```

#### Property Value

[UserIcons](./newgroundsiodotnet.datamodels.usericons.md)<br>
