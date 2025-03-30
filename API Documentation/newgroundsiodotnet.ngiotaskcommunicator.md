# NgioTaskCommunicator

Namespace: NewgroundsIODotNet

Communicator implementation for use in Desktop/Task supported platforms (Windows, Linux, Unity Desktop).

```csharp
public class NgioTaskCommunicator : NgioCommunicator
```

Inheritance [Object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → [NgioCommunicator](./newgroundsiodotnet.ngiocommunicator.md) → [NgioTaskCommunicator](./newgroundsiodotnet.ngiotaskcommunicator.md)

**Remarks:**

Do NOT use with WebGL runtimes unless Task/`await async` is supported by the target platform. Usage on Mobile has not been tested.

## Fields

### **RequestConverter**

```csharp
protected NgioComponentRequestConverter RequestConverter;
```

### **ResponseConverter**

```csharp
protected NgioComponentResponseConverter ResponseConverter;
```

### **SecureRequestConverter**

```csharp
protected NgioSecureRequestConverter SecureRequestConverter;
```

### **ServerResponseConverter**

```csharp
protected NgioServerResponseConverter ServerResponseConverter;
```

### **_connectionStatus**

```csharp
protected ConnectionStatus _connectionStatus;
```

### **_sessionId**

```csharp
protected string _sessionId;
```

### **_host**

```csharp
protected string _host;
```

### **_logViewOnInit**

```csharp
protected bool _logViewOnInit;
```

### **_heartbeatPending**

```csharp
protected bool _heartbeatPending;
```

## Properties

### **NewgroundsGatewayUrl**

```csharp
public string NewgroundsGatewayUrl { get; }
```

#### Property Value

[String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

### **AppId**

The App ID to use with this Communicator.

```csharp
public string AppId { get; }
```

#### Property Value

[String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

### **Secured**

Whether this Communicator was created with an Encryption key.

```csharp
public bool Secured { get; }
```

#### Property Value

[Boolean](https://docs.microsoft.com/en-us/dotnet/api/system.boolean)<br>

### **DebugMode**

Toggles NGIO's debug mode

```csharp
public bool DebugMode { get; set; }
```

#### Property Value

[Boolean](https://docs.microsoft.com/en-us/dotnet/api/system.boolean)<br>

### **Session**

The current Session. `null` if the session is uninitialized.

```csharp
public Nullable<Session> Session { get; protected set; }
```

#### Property Value

[Nullable&lt;Session&gt;](https://docs.microsoft.com/en-us/dotnet/api/system.nullable-1)<br>

### **ConnectionStatus**

```csharp
public ConnectionStatus ConnectionStatus { get; protected set; }
```

#### Property Value

[ConnectionStatus](./newgroundsiodotnet.enums.connectionstatus.md)<br>

### **CurrentUser**

The current User. `null` if there's nobody logged in.

```csharp
public Nullable<User> CurrentUser { get; protected set; }
```

#### Property Value

[Nullable&lt;User&gt;](https://docs.microsoft.com/en-us/dotnet/api/system.nullable-1)<br>

### **LegalHost**

Is this game running on a legal host? Defaults to `true` unless server responds otherwise at any point.

```csharp
public bool LegalHost { get; protected set; }
```

#### Property Value

[Boolean](https://docs.microsoft.com/en-us/dotnet/api/system.boolean)<br>

### **IsLatestVersion**

Is this the latest version of the game? Defaults to `true` unless server responds otherwise at any point.

```csharp
public bool IsLatestVersion { get; protected set; }
```

#### Property Value

[Boolean](https://docs.microsoft.com/en-us/dotnet/api/system.boolean)<br>

### **LoginPageOpen**

Whether the login page is open.

```csharp
public bool LoginPageOpen { get; protected set; }
```

#### Property Value

[Boolean](https://docs.microsoft.com/en-us/dotnet/api/system.boolean)<br>

### **AppVersion**

App's version defined by the constructor

```csharp
public string AppVersion { get; }
```

#### Property Value

[String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

### **MedalsPreloaded**

`true` if medals have been preloaded inside the Communicator. Required to unlock Medals through the friendly methods.

```csharp
public bool MedalsPreloaded { get; protected set; }
```

#### Property Value

[Boolean](https://docs.microsoft.com/en-us/dotnet/api/system.boolean)<br>

### **ScoreboardsPreloaded**

`true` if scoreboards have been preloaded inside the Communicator. Required to post and get Scores through the friendly methods.

```csharp
public bool ScoreboardsPreloaded { get; protected set; }
```

#### Property Value

[Boolean](https://docs.microsoft.com/en-us/dotnet/api/system.boolean)<br>

### **SaveSlotsPreloaded**

`true` if save slots have been preloaded inside the Communicator. Required to load and save to Save Slots through the friendly methods.

```csharp
public bool SaveSlotsPreloaded { get; protected set; }
```

#### Property Value

[Boolean](https://docs.microsoft.com/en-us/dotnet/api/system.boolean)<br>

### **LoadedMedals**

```csharp
public IReadOnlyDictionary<int, Medal> LoadedMedals { get; }
```

#### Property Value

[IReadOnlyDictionary&lt;Int32, Medal&gt;](https://docs.microsoft.com/en-us/dotnet/api/system.collections.generic.ireadonlydictionary-2)<br>

### **LoadedScoreboards**

```csharp
public IReadOnlyDictionary<int, ScoreBoard> LoadedScoreboards { get; }
```

#### Property Value

[IReadOnlyDictionary&lt;Int32, ScoreBoard&gt;](https://docs.microsoft.com/en-us/dotnet/api/system.collections.generic.ireadonlydictionary-2)<br>

### **LoadedSaveSlots**

```csharp
public IReadOnlyDictionary<int, SaveSlot> LoadedSaveSlots { get; }
```

#### Property Value

[IReadOnlyDictionary&lt;Int32, SaveSlot&gt;](https://docs.microsoft.com/en-us/dotnet/api/system.collections.generic.ireadonlydictionary-2)<br>

### **LoginSkipped**

```csharp
public bool LoginSkipped { get; protected set; }
```

#### Property Value

[Boolean](https://docs.microsoft.com/en-us/dotnet/api/system.boolean)<br>

### **IsReady**

```csharp
public bool IsReady { get; }
```

#### Property Value

[Boolean](https://docs.microsoft.com/en-us/dotnet/api/system.boolean)<br>

### **HasUser**

```csharp
public bool HasUser { get; }
```

#### Property Value

[Boolean](https://docs.microsoft.com/en-us/dotnet/api/system.boolean)<br>

### **LastSuccessfulPing**

Last time a [Gateway.ping](./newgroundsiodotnet.components.responses.gateway.gatewaypingresponse.md) or [App.checkSession](./newgroundsiodotnet.components.responses.app.appchecksessionresponse.md) request replies successfully.

```csharp
public DateTime LastSuccessfulPing { get; protected set; }
```

#### Property Value

[DateTime](https://docs.microsoft.com/en-us/dotnet/api/system.datetime)<br>

### **LastExecution**

Last time any component was executed.

```csharp
public DateTime LastExecution { get; protected set; }
```

#### Property Value

[DateTime](https://docs.microsoft.com/en-us/dotnet/api/system.datetime)<br>

### **LastScoresResult**

Last scores fetched by the Communicator through [GetScoreboardScores](./newgroundsiodotnet.ngiocommunicator.md#getscoreboardscoresscoreboard-scoreboardperiod-int32-int32-boolean-string-actionscoreboardgetscoresresponse).

```csharp
public Nullable<ValueTuple<Score[], ScoreBoardPeriod>> LastScoresResult { get; protected set; }
```

#### Property Value

[Nullable&lt;ValueTuple&lt;Score[], ScoreBoardPeriod&gt;&gt;](https://docs.microsoft.com/en-us/dotnet/api/system.nullable-1)<br>

### **LastScorePosted**

Last score posted through [PostScore](./newgroundsiodotnet.ngiocommunicator.md#postscorescoreboard-int32-string-actionnullablescore).

```csharp
public Nullable<Score> LastScorePosted { get; protected set; }
```

#### Property Value

[Nullable&lt;Score&gt;](https://docs.microsoft.com/en-us/dotnet/api/system.nullable-1)<br>

**Remarks:**

NOTE:[User](./newgroundsiodotnet.datamodels.user.md) in this Score will always be null; assume it's the current player.

### **LastSlotSaved**

Last save slot saved to through [SetSaveSlot](./newgroundsiodotnet.ngiocommunicator.md#setsaveslotsaveslot-string-actionnullablesaveslot).

```csharp
public Nullable<SaveSlot> LastSlotSaved { get; protected set; }
```

#### Property Value

[Nullable&lt;SaveSlot&gt;](https://docs.microsoft.com/en-us/dotnet/api/system.nullable-1)<br>

### **LastSlotLoaded**

Last save slot that has been fetched data using [GetSaveSlotData](./newgroundsiodotnet.ngiocommunicator.md#getsaveslotdatasaveslot-actionstring).

```csharp
public Nullable<SaveSlot> LastSlotLoaded { get; protected set; }
```

#### Property Value

[Nullable&lt;SaveSlot&gt;](https://docs.microsoft.com/en-us/dotnet/api/system.nullable-1)<br>

### **LastUnlockedMedal**

Last medal unlocked through [UnlockMedal](./newgroundsiodotnet.ngiocommunicator.md#unlockmedalmedal-actionmedal).

```csharp
public Nullable<Medal> LastUnlockedMedal { get; protected set; }
```

#### Property Value

[Nullable&lt;Medal&gt;](https://docs.microsoft.com/en-us/dotnet/api/system.nullable-1)<br>

## Constructors

### **NgioTaskCommunicator(String, String, String, Boolean, Boolean, Boolean, Boolean, String, String)**

Creates a new Desktop Communicator instance.

```csharp
public NgioTaskCommunicator(string appId, string encryptionKey, string appVersion, bool debugMode, bool preloadMedals, bool preloadScores, bool logViewOnInit, string sessionId, string host)
```

#### Parameters

`appId` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>
Required. The App ID of your Newgrounds Game project.

`encryptionKey` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>
Required if you want to use medals. The Encryption Key of your Newgrounds Game project.

`appVersion` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>
App version as defined in your Game project's API Tools. Defaults to "0.0.0".

`debugMode` [Boolean](https://docs.microsoft.com/en-us/dotnet/api/system.boolean)<br>
Whether to enable the debug mode for extra NGIO developer-related info.

`preloadMedals` [Boolean](https://docs.microsoft.com/en-us/dotnet/api/system.boolean)<br>
Whether to preload Medals from the server. Required to use the Medal methods.

`preloadScores` [Boolean](https://docs.microsoft.com/en-us/dotnet/api/system.boolean)<br>
Whether to preload Scoreboards from the server. Required to use the Score methods.

`logViewOnInit` [Boolean](https://docs.microsoft.com/en-us/dotnet/api/system.boolean)<br>
Whether to log a view when the Communicator is initialized.

`sessionId` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>
Optional session ID to pass and use right after initialization. Usually given by Newgrounds through the browser.

`host` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>
Where your game is running. Extract this from the browser's URI. Defaults to "localhost".

## Methods

### **GetSaveSlotData(SaveSlot, Action&lt;String&gt;)**

Fetches the data from a Save Slot, if populated.

```csharp
public void GetSaveSlotData(SaveSlot slot, Action<string> responseCallback)
```

#### Parameters

`slot` [SaveSlot](./newgroundsiodotnet.datamodels.saveslot.md)<br>
The Save Slot from which to get data.

`responseCallback` [Action&lt;String&gt;](https://docs.microsoft.com/en-us/dotnet/api/system.action-1)<br>
The function to execute with the save data, if any.

**Remarks:**

All Save Slot data is saved and fetched as [string](https://docs.microsoft.com/en-us/dotnet/api/system.string).

### **GetSaveSlotDataAsync(SaveSlot)**

Fetches a slot's data asynchronously, if populated.

```csharp
public Task<string> GetSaveSlotDataAsync(SaveSlot slot)
```

#### Parameters

`slot` [SaveSlot](./newgroundsiodotnet.datamodels.saveslot.md)<br>
The Save Slot from which to get data.

#### Returns

[Task&lt;String&gt;](https://docs.microsoft.com/en-us/dotnet/api/system.threading.tasks.task-1)<br>
The data of the Save Slot if populated, null if nothing.

#### Exceptions

T:System.Net.Http.HttpRequestException<br>
Thrown if the request fails for any reason.

### **OpenUrl(String)**

Opens an URL with shell execution. Intended to open the browser for an URl given from referral or NG Passport.

```csharp
public void OpenUrl(string url)
```

#### Parameters

`url` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>
The URL to open

### **StartHeartbeat(Single)**

```csharp
public void StartHeartbeat(float seconds)
```

#### Parameters

`seconds` [Single](https://docs.microsoft.com/en-us/dotnet/api/system.single)<br>

### **SetHeartbeatSpeed(Single)**

```csharp
public void SetHeartbeatSpeed(float newSeconds)
```

#### Parameters

`newSeconds` [Single](https://docs.microsoft.com/en-us/dotnet/api/system.single)<br>

### **StopHeartbeat()**

```csharp
public void StopHeartbeat()
```

### **SendRequest(INgioComponentRequest[], Action&lt;NgioServerResponse&gt;, Nullable&lt;Session&gt;)**

```csharp
public void SendRequest(INgioComponentRequest[] components, Action<NgioServerResponse> callback, Nullable<Session> forceSession)
```

#### Parameters

`components` [INgioComponentRequest[]](./newgroundsiodotnet.components.interfaces.ingiocomponentrequest.md)<br>

`callback` [Action&lt;NgioServerResponse&gt;](https://docs.microsoft.com/en-us/dotnet/api/system.action-1)<br>

`forceSession` [Nullable&lt;Session&gt;](https://docs.microsoft.com/en-us/dotnet/api/system.nullable-1)<br>

### **SendSecureRequest(INgioComponentRequest, Action&lt;NgioServerResponse&gt;)**

```csharp
public void SendSecureRequest(INgioComponentRequest component, Action<NgioServerResponse> callback)
```

#### Parameters

`component` [INgioComponentRequest](./newgroundsiodotnet.components.interfaces.ingiocomponentrequest.md)<br>

`callback` [Action&lt;NgioServerResponse&gt;](https://docs.microsoft.com/en-us/dotnet/api/system.action-1)<br>

### **SendRequestAsync(INgioComponentRequest[], Nullable&lt;Session&gt;)**

```csharp
public Task<NgioServerResponse> SendRequestAsync(INgioComponentRequest[] components, Nullable<Session> forceSession)
```

#### Parameters

`components` [INgioComponentRequest[]](./newgroundsiodotnet.components.interfaces.ingiocomponentrequest.md)<br>

`forceSession` [Nullable&lt;Session&gt;](https://docs.microsoft.com/en-us/dotnet/api/system.nullable-1)<br>

#### Returns

[Task&lt;NgioServerResponse&gt;](https://docs.microsoft.com/en-us/dotnet/api/system.threading.tasks.task-1)<br>

### **SendSecureRequestAsync(INgioComponentRequest)**

```csharp
public Task<NgioServerResponse> SendSecureRequestAsync(INgioComponentRequest component)
```

#### Parameters

`component` [INgioComponentRequest](./newgroundsiodotnet.components.interfaces.ingiocomponentrequest.md)<br>

#### Returns

[Task&lt;NgioServerResponse&gt;](https://docs.microsoft.com/en-us/dotnet/api/system.threading.tasks.task-1)<br>

## Events

### **UserWriteFailure**

Fires when a user write operation is performed (medal, save slot, scoreboard) with the friendly methods and was not successful

```csharp
public event EventHandler<INgioComponentResponse> UserWriteFailure;
```

### **MedalUnlocked**

Fires when a medal that wasn't previously unlocked is successfully unlocked through the friendly method.

```csharp
public event EventHandler<Medal> MedalUnlocked;
```

### **ResponseReceived**

Fires when a response is received, prior to the Communicator knowing they came through.

```csharp
public event EventHandler<NgioServerResponse> ResponseReceived;
```

### **CommunicationError**

Fires when the HTTP client of the Communicator fails to connect to NG.

```csharp
public event EventHandler CommunicationError;
```

### **ServerUnavailable**

Fires the moment that NG does not report an HTTP 200 when making a request.

```csharp
public event EventHandler ServerUnavailable;
```

### **ResponseError**

Fires when the response has an error.

```csharp
public event EventHandler<NgioServerResponse> ResponseError;
```

### **ComponentResponseError**

Fires when any components inside a response have an error.

```csharp
public event EventHandler<INgioComponentResponse[]> ComponentResponseError;
```

### **LogMessageReceived**

Fires when anywhere within the code a Log is sent.

```csharp
public event EventHandler<LogInfo> LogMessageReceived;
```

### **Ready**

Fires the moment the communicator signals Ready.

```csharp
public event EventHandler Ready;
```

### **ConnectionStatusChange**

Fires whenever the connection status changes.

```csharp
public event EventHandler<ConnectionStatus> ConnectionStatusChange;
```
