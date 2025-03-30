# ScoreBoardPostScoreResponse

Namespace: NewgroundsIODotNet.Components.Responses.ScoreBoard

Response to posting to a Scoreboard.

```csharp
public class ScoreBoardPostScoreResponse : NewgroundsIODotNet.Components.Interfaces.INgioComponentResponse
```

Inheritance [Object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → [ScoreBoardPostScoreResponse](./newgroundsiodotnet.components.responses.scoreboard.scoreboardpostscoreresponse.md)<br>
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

### **Score**

Score that was just posted.

```csharp
public Score Score { get; }
```

#### Property Value

[Score](./newgroundsiodotnet.datamodels.score.md)<br>

### **ScoreBoard**

ScoreBoard that was just posted to.

```csharp
public ScoreBoard ScoreBoard { get; }
```

#### Property Value

[ScoreBoard](./newgroundsiodotnet.datamodels.scoreboard.md)<br>
