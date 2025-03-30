# SaveSlot

Namespace: NewgroundsIODotNet.DataModels

Represents a Cloud Save slot.

```csharp
public struct SaveSlot
```

Inheritance [Object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → [ValueType](https://docs.microsoft.com/en-us/dotnet/api/system.valuetype) → [SaveSlot](./newgroundsiodotnet.datamodels.saveslot.md)

## Properties

### **DateTime**

Last time this Slot was modified

```csharp
public Nullable<DateTime> DateTime { get; }
```

#### Property Value

[Nullable&lt;DateTime&gt;](https://docs.microsoft.com/en-us/dotnet/api/system.nullable-1)<br>

### **Id**

ID of this Cloud Save slot

```csharp
public int Id { get; }
```

#### Property Value

[Int32](https://docs.microsoft.com/en-us/dotnet/api/system.int32)<br>

### **Size**

Size in bytes of the slot

```csharp
public int Size { get; }
```

#### Property Value

[Int32](https://docs.microsoft.com/en-us/dotnet/api/system.int32)<br>

### **Timestamp**

Timestamp of last modification

```csharp
public uint Timestamp { get; }
```

#### Property Value

[UInt32](https://docs.microsoft.com/en-us/dotnet/api/system.uint32)<br>

### **Url**

URL to fetch the Slot data from

```csharp
public string Url { get; }
```

#### Property Value

[String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

## Constructors

### **SaveSlot(Nullable&lt;DateTime&gt;, Int32, Int32, UInt32, String)**

```csharp
SaveSlot(Nullable<DateTime> dateTime, int id, int size, uint timestamp, string url)
```

#### Parameters

`dateTime` [Nullable&lt;DateTime&gt;](https://docs.microsoft.com/en-us/dotnet/api/system.nullable-1)<br>

`id` [Int32](https://docs.microsoft.com/en-us/dotnet/api/system.int32)<br>

`size` [Int32](https://docs.microsoft.com/en-us/dotnet/api/system.int32)<br>

`timestamp` [UInt32](https://docs.microsoft.com/en-us/dotnet/api/system.uint32)<br>

`url` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

## Methods

### **ToString()**

```csharp
string ToString()
```

#### Returns

[String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>
