# ScoreBoardGetScoresResponse

Namespace: NewgroundsIODotNet.Components.Responses.ScoreBoard

Response to getting the scores from a Scoreboard.

```csharp
public class ScoreBoardGetScoresResponse : NewgroundsIODotNet.Components.Interfaces.INgioComponentResponse
```

Inheritance [Object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → [ScoreBoardGetScoresResponse](./newgroundsiodotnet.components.responses.scoreboard.scoreboardgetscoresresponse.md)<br>
Implements [INgioComponentResponse](./newgroundsiodotnet.components.interfaces.ingiocomponentresponse.md)

## Properties

### **Component**

```csharp
public string Component { get; }
```

#### Property Value

[String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

### **Success**

```csharp
public bool Success { get; }
```

#### Property Value

[Boolean](https://docs.microsoft.com/en-us/dotnet/api/system.boolean)<br>

### **Data**

```csharp
public Dictionary<string, object> Data { get; }
```

#### Property Value

[Dictionary&lt;String, Object&gt;](https://docs.microsoft.com/en-us/dotnet/api/system.collections.generic.dictionary-2)<br>

### **Debug**

```csharp
public bool Debug { get; }
```

#### Property Value

[Boolean](https://docs.microsoft.com/en-us/dotnet/api/system.boolean)<br>

### **Error**

```csharp
public Nullable<NgioServerError> Error { get; }
```

#### Property Value

[Nullable&lt;NgioServerError&gt;](https://docs.microsoft.com/en-us/dotnet/api/system.nullable-1)<br>

### **AppId**

The App ID of another, approved app to load medals from.

```csharp
public string AppId { get; }
```

#### Property Value

[String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

### **Limit**

Scores fetched

```csharp
public int Limit { get; }
```

#### Property Value

[Int32](https://docs.microsoft.com/en-us/dotnet/api/system.int32)<br>

### **Period**

Period from which the scores were fetched

```csharp
public ScoreBoardPeriod Period { get; }
```

#### Property Value

[ScoreBoardPeriod](./newgroundsiodotnet.enums.scoreboardperiod.md)<br>

### **Scores**

Received scores

```csharp
public Score[] Scores { get; }
```

#### Property Value

[Score[]](./newgroundsiodotnet.datamodels.score.md)<br>

### **Scoreboard**

Scoreboard that was fetched from

```csharp
public ScoreBoard Scoreboard { get; }
```

#### Property Value

[ScoreBoard](./newgroundsiodotnet.datamodels.scoreboard.md)<br>

### **Social**

Whether these scores only reflect the user's social circle (friends).

```csharp
public bool Social { get; }
```

#### Property Value

[Boolean](https://docs.microsoft.com/en-us/dotnet/api/system.boolean)<br>

### **User**

User that was considered for the [Social](./newgroundsiodotnet.components.responses.scoreboard.scoreboardgetscoresresponse.md#social) parameter.

```csharp
public Nullable<User> User { get; }
```

#### Property Value

[Nullable&lt;User&gt;](https://docs.microsoft.com/en-us/dotnet/api/system.nullable-1)<br>
