# ScoreBoardPostScoreRequest

Namespace: NewgroundsIODotNet.Components.Requests.ScoreBoard

Request to post a score to a ScoreBoard.

```csharp
public class ScoreBoardPostScoreRequest : NewgroundsIODotNet.Components.Interfaces.INgioComponentRequest
```

Inheritance [Object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → [ScoreBoardPostScoreRequest](./newgroundsiodotnet.components.requests.scoreboard.scoreboardpostscorerequest.md)<br>
Implements [INgioComponentRequest](./newgroundsiodotnet.components.interfaces.ingiocomponentrequest.md)

## Properties

### **Component**

```csharp
public string Component { get; }
```

#### Property Value

[String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

### **Parameters**

```csharp
public Dictionary<string, object> Parameters { get; }
```

#### Property Value

[Dictionary&lt;String, Object&gt;](https://docs.microsoft.com/en-us/dotnet/api/system.collections.generic.dictionary-2)<br>

### **Echo**

```csharp
public object Echo { get; set; }
```

#### Property Value

[Object](https://docs.microsoft.com/en-us/dotnet/api/system.object)<br>

### **RequiresSecureCall**

```csharp
public bool RequiresSecureCall { get; }
```

#### Property Value

[Boolean](https://docs.microsoft.com/en-us/dotnet/api/system.boolean)<br>

### **Id**

ID of the ScoreBoard to post to.

```csharp
public int Id { get; set; }
```

#### Property Value

[Int32](https://docs.microsoft.com/en-us/dotnet/api/system.int32)<br>

### **Value**

Value to post.

```csharp
public int Value { get; set; }
```

#### Property Value

[Int32](https://docs.microsoft.com/en-us/dotnet/api/system.int32)<br>

**Remarks:**

NOTE: Depending on your Scoreboard display setting, the argument `amount` might be interpreted differently:

- Simple: interpreted as-is, displayed as-is.<br>
 - Decimal: interpreted as-is, displayed as `amount` divided by 100.<br>
 - Currency: interpreted as-is, displayed like Decimal with a "$" symbol as prefix.<br>
 - Time: `amount` is interpreted as milliseconds, displayed as HH:mm:ss.SS .<br>
 - Distance: `amount` is interpreted as inches, displayed as ft' in''.<br>
 - Metric Distance (m): `amount` is interpreted as centimeters, displayed as meters.<br>
 - Metric distance (km): `amount` is interpreted as meters, displayed as kilometers.

### **Tag**

Tag that can be used to filter scores by.

```csharp
public string Tag { get; set; }
```

#### Property Value

[String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

## Constructors

### **ScoreBoardPostScoreRequest(Dictionary&lt;String, Object&gt;, Object)**

Use this constructor only if you know what you're doing.

```csharp
public ScoreBoardPostScoreRequest(Dictionary<string, object> parameters, object echo)
```

#### Parameters

`parameters` [Dictionary&lt;String, Object&gt;](https://docs.microsoft.com/en-us/dotnet/api/system.collections.generic.dictionary-2)<br>
Manually provided component parameters

`echo` [Object](https://docs.microsoft.com/en-us/dotnet/api/system.object)<br>
NGIO Echo response

### **ScoreBoardPostScoreRequest(Int32, Int32, String)**

```csharp
public ScoreBoardPostScoreRequest(int id, int value, string tag)
```

#### Parameters

`id` [Int32](https://docs.microsoft.com/en-us/dotnet/api/system.int32)<br>

`value` [Int32](https://docs.microsoft.com/en-us/dotnet/api/system.int32)<br>

`tag` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

### **ScoreBoardPostScoreRequest(ScoreBoard, Int32, String)**

```csharp
public ScoreBoardPostScoreRequest(ScoreBoard board, int value, string tag)
```

#### Parameters

`board` [ScoreBoard](./newgroundsiodotnet.datamodels.scoreboard.md)<br>

`value` [Int32](https://docs.microsoft.com/en-us/dotnet/api/system.int32)<br>

`tag` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>
