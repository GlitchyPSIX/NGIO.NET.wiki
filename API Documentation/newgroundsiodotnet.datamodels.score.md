# Score

Namespace: NewgroundsIODotNet.DataModels

Represents a singular score.

```csharp
public struct Score
```

Inheritance [Object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → [ValueType](https://docs.microsoft.com/en-us/dotnet/api/system.valuetype) → [Score](./newgroundsiodotnet.datamodels.score.md)<br>
Attributes [IsReadOnlyAttribute](./system.runtime.compilerservices.isreadonlyattribute.md)

## Properties

### **FormattedValue**

Formatted value for the Score.

```csharp
public string FormattedValue { get; }
```

#### Property Value

[String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

### **Tag**

Tag attached to the Score

```csharp
public string Tag { get; }
```

#### Property Value

[String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

### **User**

User that holds this Score. If null, assume current player.

```csharp
public Nullable<User> User { get; }
```

#### Property Value

[Nullable&lt;User&gt;](https://docs.microsoft.com/en-us/dotnet/api/system.nullable-1)<br>

### **Value**

Raw integer value of the score.

```csharp
public int Value { get; }
```

#### Property Value

[Int32](https://docs.microsoft.com/en-us/dotnet/api/system.int32)<br>

## Constructors

### **Score(String, String, Int32, User)**

```csharp
Score(string formattedValue, string tag, int value, User user)
```

#### Parameters

`formattedValue` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

`tag` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

`value` [Int32](https://docs.microsoft.com/en-us/dotnet/api/system.int32)<br>

`user` [User](./newgroundsiodotnet.datamodels.user.md)<br>

## Methods

### **ToString()**

```csharp
string ToString()
```

#### Returns

[String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>
