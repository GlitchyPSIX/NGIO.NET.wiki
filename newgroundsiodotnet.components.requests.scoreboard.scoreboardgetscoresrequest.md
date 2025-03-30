# ScoreBoardGetScoresRequest

Namespace: NewgroundsIODotNet.Components.Requests.ScoreBoard

Request to get the Scores from a Scoreboard

```csharp
public class ScoreBoardGetScoresRequest : NewgroundsIODotNet.Components.Interfaces.INgioComponentRequest
```

Inheritance [Object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → [ScoreBoardGetScoresRequest](./newgroundsiodotnet.components.requests.scoreboard.scoreboardgetscoresrequest.md)<br>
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

### **AppId**

App ID of another game to get the scores from. Set to null to use the current game

```csharp
public string AppId { get; set; }
```

#### Property Value

[String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

### **Id**

ID of the ScoreBoard to get scores from.

```csharp
public int Id { get; set; }
```

#### Property Value

[Int32](https://docs.microsoft.com/en-us/dotnet/api/system.int32)<br>

### **Limit**

How many score entries to fetch

```csharp
public int Limit { get; set; }
```

#### Property Value

[Int32](https://docs.microsoft.com/en-us/dotnet/api/system.int32)<br>

### **Period**

Period of time to get the scores from

```csharp
public ScoreBoardPeriod Period { get; set; }
```

#### Property Value

[ScoreBoardPeriod](./newgroundsiodotnet.enums.scoreboardperiod.md)<br>

### **Skip**

How many scores to skip before fetching

```csharp
public int Skip { get; set; }
```

#### Property Value

[Int32](https://docs.microsoft.com/en-us/dotnet/api/system.int32)<br>

### **Social**

Whether the scores will only include the logged in user and their friends

```csharp
public bool Social { get; set; }
```

#### Property Value

[Boolean](https://docs.microsoft.com/en-us/dotnet/api/system.boolean)<br>

**Remarks:**

Useless if there's no Session with a specified User.

### **FilterTag**

Tag to filter scores by.

```csharp
public string FilterTag { get; set; }
```

#### Property Value

[String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

### **User**

ID or Username of the User to get local stores in relation to.

```csharp
public string User { get; set; }
```

#### Property Value

[String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

## Constructors

### **ScoreBoardGetScoresRequest(Dictionary&lt;String, Object&gt;, Object)**

Use this constructor only if you know what you're doing.

```csharp
public ScoreBoardGetScoresRequest(Dictionary<string, object> parameters, object echo)
```

#### Parameters

`parameters` [Dictionary&lt;String, Object&gt;](https://docs.microsoft.com/en-us/dotnet/api/system.collections.generic.dictionary-2)<br>
Manually provided component parameters

`echo` [Object](https://docs.microsoft.com/en-us/dotnet/api/system.object)<br>
NGIO Echo response

### **ScoreBoardGetScoresRequest(Int32, String, Int32, ScoreBoardPeriod, Int32, Boolean, String, Nullable&lt;User&gt;)**

```csharp
public ScoreBoardGetScoresRequest(int id, string appId, int limit, ScoreBoardPeriod period, int skip, bool social, string tag, Nullable<User> user)
```

#### Parameters

`id` [Int32](https://docs.microsoft.com/en-us/dotnet/api/system.int32)<br>

`appId` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

`limit` [Int32](https://docs.microsoft.com/en-us/dotnet/api/system.int32)<br>

`period` [ScoreBoardPeriod](./newgroundsiodotnet.enums.scoreboardperiod.md)<br>

`skip` [Int32](https://docs.microsoft.com/en-us/dotnet/api/system.int32)<br>

`social` [Boolean](https://docs.microsoft.com/en-us/dotnet/api/system.boolean)<br>

`tag` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

`user` [Nullable&lt;User&gt;](https://docs.microsoft.com/en-us/dotnet/api/system.nullable-1)<br>

### **ScoreBoardGetScoresRequest(ScoreBoard, String, Int32, ScoreBoardPeriod, Int32, Boolean, String, Nullable&lt;User&gt;)**

```csharp
public ScoreBoardGetScoresRequest(ScoreBoard board, string appId, int limit, ScoreBoardPeriod period, int skip, bool social, string tag, Nullable<User> user)
```

#### Parameters

`board` [ScoreBoard](./newgroundsiodotnet.datamodels.scoreboard.md)<br>

`appId` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

`limit` [Int32](https://docs.microsoft.com/en-us/dotnet/api/system.int32)<br>

`period` [ScoreBoardPeriod](./newgroundsiodotnet.enums.scoreboardperiod.md)<br>

`skip` [Int32](https://docs.microsoft.com/en-us/dotnet/api/system.int32)<br>

`social` [Boolean](https://docs.microsoft.com/en-us/dotnet/api/system.boolean)<br>

`tag` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

`user` [Nullable&lt;User&gt;](https://docs.microsoft.com/en-us/dotnet/api/system.nullable-1)<br>
