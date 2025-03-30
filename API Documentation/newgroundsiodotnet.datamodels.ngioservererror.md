# NgioServerError

Namespace: NewgroundsIODotNet.DataModels

A cry of help from the server indicating something's wrong.

```csharp
public struct NgioServerError
```

Inheritance [Object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → [ValueType](https://docs.microsoft.com/en-us/dotnet/api/system.valuetype) → [NgioServerError](./newgroundsiodotnet.datamodels.ngioservererror.md)

## Properties

### **Code**

```csharp
public int Code { get; set; }
```

#### Property Value

[Int32](https://docs.microsoft.com/en-us/dotnet/api/system.int32)<br>

### **ErrorCode**

```csharp
public NgioErrorCode ErrorCode { get; }
```

#### Property Value

[NgioErrorCode](./newgroundsiodotnet.enums.ngioerrorcode.md)<br>

### **Message**

```csharp
public string Message { get; set; }
```

#### Property Value

[String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>
