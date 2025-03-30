# Medal

Namespace: NewgroundsIODotNet.DataModels

Newgrounds Medal.

```csharp
public struct Medal
```

Inheritance [Object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → [ValueType](https://docs.microsoft.com/en-us/dotnet/api/system.valuetype) → [Medal](./newgroundsiodotnet.datamodels.medal.md)

## Properties

### **Description**

Description of the Medal

```csharp
public string Description { get; }
```

#### Property Value

[String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

### **Difficulty**

Difficulty of the Medal.

```csharp
public MedalDifficulty Difficulty { get; }
```

#### Property Value

[MedalDifficulty](./newgroundsiodotnet.enums.medaldifficulty.md)<br>

### **MedalIcon**

Icon URL for the Medal.

```csharp
public string MedalIcon { get; }
```

#### Property Value

[String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

### **Id**

ID of the Medal.

```csharp
public int Id { get; }
```

#### Property Value

[Int32](https://docs.microsoft.com/en-us/dotnet/api/system.int32)<br>

### **Name**

Name of the Medal

```csharp
public string Name { get; }
```

#### Property Value

[String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

### **Secret**

Whether this Medal is Secret

```csharp
public bool Secret { get; }
```

#### Property Value

[Boolean](https://docs.microsoft.com/en-us/dotnet/api/system.boolean)<br>

### **Value**

Value of the medal in Medal Score. 0 if it has not been unlocked by anyone.

```csharp
public int Value { get; }
```

#### Property Value

[Int32](https://docs.microsoft.com/en-us/dotnet/api/system.int32)<br>

### **Unlocked**

Have you already unlocked this Medal?

```csharp
public Nullable<bool> Unlocked { get; }
```

#### Property Value

[Nullable&lt;Boolean&gt;](https://docs.microsoft.com/en-us/dotnet/api/system.nullable-1)<br>

## Constructors

### **Medal(String, MedalDifficulty, String, Int32, String, Boolean, Int32, Nullable&lt;Boolean&gt;)**

```csharp
Medal(string description, MedalDifficulty difficulty, string medalIcon, int id, string name, bool secret, int value, Nullable<bool> unlocked)
```

#### Parameters

`description` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

`difficulty` [MedalDifficulty](./newgroundsiodotnet.enums.medaldifficulty.md)<br>

`medalIcon` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

`id` [Int32](https://docs.microsoft.com/en-us/dotnet/api/system.int32)<br>

`name` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

`secret` [Boolean](https://docs.microsoft.com/en-us/dotnet/api/system.boolean)<br>

`value` [Int32](https://docs.microsoft.com/en-us/dotnet/api/system.int32)<br>

`unlocked` [Nullable&lt;Boolean&gt;](https://docs.microsoft.com/en-us/dotnet/api/system.nullable-1)<br>

## Methods

### **ToString()**

```csharp
string ToString()
```

#### Returns

[String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>
