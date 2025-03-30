# NgioCommunicator

Namespace: NewgroundsIODotNet

```csharp
public abstract class NgioCommunicator
```

Inheritance [Object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → [NgioCommunicator](./newgroundsiodotnet.ngiocommunicator.md)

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

### **NgioCommunicator(String, String, String, Boolean, Boolean, Boolean, Boolean, String, String)**

Creates a new Communicator instance.

```csharp
protected NgioCommunicator(string appId, string encryptionKey, string appVersion, bool debugMode, bool preloadMedals, bool preloadScores, bool logViewOnInit, string sessionId, string host)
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

### **Initialize()**

Initializes the Communicator.

```csharp
public void Initialize()
```

### **OnLogMessage(String, Object, LogSeverity)**

Triggers the event in which an instance of the Communicator sends a log to console, event log, etc.

```csharp
public void OnLogMessage(string message, object context, LogSeverity severity)
```

#### Parameters

`message` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>
Message to log

`context` [Object](https://docs.microsoft.com/en-us/dotnet/api/system.object)<br>
Additional context to the log, such as an Exception or something of the sort.

`severity` [LogSeverity](./newgroundsiodotnet.logging.logseverity.md)<br>
Severity of the log. How this is handled is dependent on the target platform.

### **GetMedal(Int32)**

Gets the info of a preloaded medal. Returns null on failure.

```csharp
public Nullable<Medal> GetMedal(int id)
```

#### Parameters

`id` [Int32](https://docs.microsoft.com/en-us/dotnet/api/system.int32)<br>
Medal ID

#### Returns

[Nullable&lt;Medal&gt;](https://docs.microsoft.com/en-us/dotnet/api/system.nullable-1)<br>
The found medal.

### **UnlockMedal(Medal, Action&lt;Medal&gt;)**

Attempts to unlock a Medal.

```csharp
public void UnlockMedal(Medal medal, Action<Medal> responseCallback)
```

#### Parameters

`medal` [Medal](./newgroundsiodotnet.datamodels.medal.md)<br>
The Medal to unlock.

`responseCallback` [Action&lt;Medal&gt;](https://docs.microsoft.com/en-us/dotnet/api/system.action-1)<br>
Callback to execute when the medal is unlocked

### **GetSaveSlot(Int32)**

Gets the info of a Cloud Save slot. Returns null on failure.

```csharp
public Nullable<SaveSlot> GetSaveSlot(int id)
```

#### Parameters

`id` [Int32](https://docs.microsoft.com/en-us/dotnet/api/system.int32)<br>
ID of the Cloud Save slot

#### Returns

[Nullable&lt;SaveSlot&gt;](https://docs.microsoft.com/en-us/dotnet/api/system.nullable-1)<br>
The info for the Save Slot

#### Exceptions

[ApplicationException](https://docs.microsoft.com/en-us/dotnet/api/system.applicationexception)<br>

[ArgumentException](https://docs.microsoft.com/en-us/dotnet/api/system.argumentexception)<br>

### **SetSaveSlot(SaveSlot, String, Action&lt;Nullable&lt;SaveSlot&gt;&gt;)**

Sets data in a Save Slot.

```csharp
public void SetSaveSlot(SaveSlot slot, string data, Action<Nullable<SaveSlot>> responseCallback)
```

#### Parameters

`slot` [SaveSlot](./newgroundsiodotnet.datamodels.saveslot.md)<br>
Save Slot to save to.

`data` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>
Data to save in the Save Slot

`responseCallback` [Action&lt;Nullable&lt;SaveSlot&gt;&gt;](https://docs.microsoft.com/en-us/dotnet/api/system.action-1)<br>
Callback to execute when data is received

### **GetSaveSlotData(SaveSlot, Action&lt;String&gt;)**

Gets the data from the Save Slot.

```csharp
public abstract void GetSaveSlotData(SaveSlot slot, Action<string> responseCallback)
```

#### Parameters

`slot` [SaveSlot](./newgroundsiodotnet.datamodels.saveslot.md)<br>
The Save slot to get data from.

`responseCallback` [Action&lt;String&gt;](https://docs.microsoft.com/en-us/dotnet/api/system.action-1)<br>
Callback to execute when the data arrives.

**Remarks:**

All Cloud Save data is stored as [string](https://docs.microsoft.com/en-us/dotnet/api/system.string).

### **LoadUrl(StandardLoaderType, Boolean)**

Loads and opens a Loader URL.

```csharp
public void LoadUrl(StandardLoaderType type, bool logStat)
```

#### Parameters

`type` [StandardLoaderType](./newgroundsiodotnet.enums.standardloadertype.md)<br>
The kind of URL to get from Newgrounds

`logStat` [Boolean](https://docs.microsoft.com/en-us/dotnet/api/system.boolean)<br>
Whether to log this load in the stats.

### **LoadReferral(String, Boolean)**

Loads and opens a Loader Referral URL.

```csharp
public void LoadReferral(string referral, bool logStat)
```

#### Parameters

`referral` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>
The ID of the referral from your API Tools dashboard.

`logStat` [Boolean](https://docs.microsoft.com/en-us/dotnet/api/system.boolean)<br>
Whether to log this load in the stats.

#### Exceptions

[ArgumentException](https://docs.microsoft.com/en-us/dotnet/api/system.argumentexception)<br>
Thrown if the server returns unsuccessful.

### **LogEvent(String, Action&lt;EventLogEventResponse&gt;)**

Logs an event with an ID as specified in your Referrals and Events page. Newgrounds.IO Documentation

```csharp
public void LogEvent(string eventId, Action<EventLogEventResponse> responseCallback)
```

#### Parameters

`eventId` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>
ID of the event to log.

`responseCallback` [Action&lt;EventLogEventResponse&gt;](https://docs.microsoft.com/en-us/dotnet/api/system.action-1)<br>
Callback to execute when data is received

#### Exceptions

[Exception](https://docs.microsoft.com/en-us/dotnet/api/system.exception)<br>
Thrown when the operation returns unsuccessful.

### **GetDateTime(Action&lt;DateTime&gt;)**

Gets the date and time from the Newgrounds.IO server.

```csharp
public void GetDateTime(Action<DateTime> responseCallback)
```

#### Parameters

`responseCallback` [Action&lt;DateTime&gt;](https://docs.microsoft.com/en-us/dotnet/api/system.action-1)<br>
Action to execute when data is received

#### Exceptions

[Exception](https://docs.microsoft.com/en-us/dotnet/api/system.exception)<br>
You know, this shouldn't happen unless the server is dying, or you're offline.

### **GetScoreboard(Int32)**

Gets the info of a Scoreboard. Returns null if unsuccessful.

```csharp
public Nullable<ScoreBoard> GetScoreboard(int id)
```

#### Parameters

`id` [Int32](https://docs.microsoft.com/en-us/dotnet/api/system.int32)<br>
ID of the Scoreboard

#### Returns

[Nullable&lt;ScoreBoard&gt;](https://docs.microsoft.com/en-us/dotnet/api/system.nullable-1)<br>
The info for the Scoreboard

#### Exceptions

[ApplicationException](https://docs.microsoft.com/en-us/dotnet/api/system.applicationexception)<br>

[ArgumentException](https://docs.microsoft.com/en-us/dotnet/api/system.argumentexception)<br>

### **GetScoreboardScores(ScoreBoard, ScoreBoardPeriod, Int32, Int32, Boolean, String, Action&lt;ScoreBoardGetScoresResponse&gt;)**

Gets the scores of a Scoreboard

```csharp
public void GetScoreboardScores(ScoreBoard scoreBoard, ScoreBoardPeriod period, int limit, int skip, bool social, string filterTag, Action<ScoreBoardGetScoresResponse> responseCallback)
```

#### Parameters

`scoreBoard` [ScoreBoard](./newgroundsiodotnet.datamodels.scoreboard.md)<br>
Scoreboard to get scores from

`period` [ScoreBoardPeriod](./newgroundsiodotnet.enums.scoreboardperiod.md)<br>
Period from which to get scores

`limit` [Int32](https://docs.microsoft.com/en-us/dotnet/api/system.int32)<br>
Limit number of scores returned

`skip` [Int32](https://docs.microsoft.com/en-us/dotnet/api/system.int32)<br>
Skip number of scores, used for pagination

`social` [Boolean](https://docs.microsoft.com/en-us/dotnet/api/system.boolean)<br>
Whether to only include the logged in user's friends

`filterTag` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>
Tag to filter scores with

`responseCallback` [Action&lt;ScoreBoardGetScoresResponse&gt;](https://docs.microsoft.com/en-us/dotnet/api/system.action-1)<br>
Callback to execute when data is received

### **PostScore(ScoreBoard, Int32, String, Action&lt;Nullable&lt;Score&gt;&gt;)**

Posts a score to a given scoreboard.

```csharp
public void PostScore(ScoreBoard scoreBoard, int amount, string tag, Action<Nullable<Score>> responseCallback)
```

#### Parameters

`scoreBoard` [ScoreBoard](./newgroundsiodotnet.datamodels.scoreboard.md)<br>

`amount` [Int32](https://docs.microsoft.com/en-us/dotnet/api/system.int32)<br>

`tag` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

`responseCallback` [Action&lt;Nullable&lt;Score&gt;&gt;](https://docs.microsoft.com/en-us/dotnet/api/system.action-1)<br>

**Remarks:**

NOTE: Depending on your Scoreboard display setting, the argument `amount` might be interpreted differently:

- Simple: interpreted as-is, displayed as-is.<br>
 - Decimal: interpreted as-is, displayed as `amount` divided by 100.<br>
 - Currency: interpreted as-is, displayed like Decimal with a "$" symbol as prefix.<br>
 - Time: `amount` is interpreted as milliseconds, displayed as HH:mm:ss.SS .<br>
 - Distance: `amount` is interpreted as inches, displayed as ft' in''.<br>
 - Metric Distance (m): `amount` is interpreted as centimeters, displayed as meters.<br>
 - Metric distance (km): `amount` is interpreted as meters, displayed as kilometers.

### **ResetConnectionState()**

Resets login, session, caches for last saves/medals/scores and login-skip state.

```csharp
public void ResetConnectionState()
```

### **LogIn()**

Opens the Newgrounds Passport URL supplied by a given session, or starts a new session and then opens the page.

```csharp
public void LogIn()
```

### **LogOut()**

Cancels login if in progress and terminates the user session.

```csharp
public void LogOut()
```

### **CancelLogin()**

Cancels login if the login window was opened.

```csharp
public void CancelLogin()
```

### **SkipLogin()**

Skips login, sets NGIO.NET to be ready with no session. Scoreboards and medals disabled.

```csharp
public void SkipLogin()
```

### **OpenLoginPage()**

Opens the login page from an existing

```csharp
public void OpenLoginPage()
```

### **OpenUrl(String)**

Opens an URL. Implementation is platform dependent.

```csharp
public abstract void OpenUrl(string url)
```

#### Parameters

`url` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>
The URL to open

**Remarks:**

This is intended to be used with any methods that return a URL, such as the NG Passport URL or referrals.

### **PopulateSessionFromId(String)**

Gives a Session ID to the Communicator and then talks to NG to populate it.

```csharp
public void PopulateSessionFromId(string sessionId)
```

#### Parameters

`sessionId` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>
The Session ID to use

### **SetStartupSessionId(String)**

```csharp
public void SetStartupSessionId(string sessionId)
```

#### Parameters

`sessionId` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

### **HeartBeat()**

```csharp
public void HeartBeat()
```

### **StartHeartbeat(Single)**

Starts the session heartbeat and keeps it running until stopped or server stops responding.

```csharp
public abstract void StartHeartbeat(float seconds)
```

#### Parameters

`seconds` [Single](https://docs.microsoft.com/en-us/dotnet/api/system.single)<br>

**Remarks:**

Turning this on will keep the session alive by sending Gateway pings every `seconds`. Normally, a Communicator implementation would send session checks instead if the login page is opened to catch the user info. Newgrounds.IO Documentation

### **SetHeartbeatSpeed(Single)**

Changes the Heartbeat's speed, mostly used to accelerate checking the session when the login page is open.

```csharp
public abstract void SetHeartbeatSpeed(float newSeconds)
```

#### Parameters

`newSeconds` [Single](https://docs.microsoft.com/en-us/dotnet/api/system.single)<br>

### **StopHeartbeat()**

Stops the session heartbeat.

```csharp
public abstract void StopHeartbeat()
```

### **SendRequest(INgioComponentRequest[], Action&lt;NgioServerResponse&gt;, Nullable&lt;Session&gt;)**

Uses the appropriate HTTP Client to send the components over the wire.

```csharp
public abstract void SendRequest(INgioComponentRequest[] components, Action<NgioServerResponse> callback, Nullable<Session> forcedSession)
```

#### Parameters

`components` [INgioComponentRequest[]](./newgroundsiodotnet.components.interfaces.ingiocomponentrequest.md)<br>
Components to send.

`callback` [Action&lt;NgioServerResponse&gt;](https://docs.microsoft.com/en-us/dotnet/api/system.action-1)<br>
Callback to execute.

`forcedSession` [Nullable&lt;Session&gt;](https://docs.microsoft.com/en-us/dotnet/api/system.nullable-1)<br>
Whether to use this provided Session instead of the Communicator's

### **SendRequest(INgioComponentRequest, Action&lt;NgioServerResponse&gt;, Nullable&lt;Session&gt;)**

Uses the appropriate HTTP Client to send a single component over the wire.

```csharp
public void SendRequest(INgioComponentRequest component, Action<NgioServerResponse> callback, Nullable<Session> forcedSession)
```

#### Parameters

`component` [INgioComponentRequest](./newgroundsiodotnet.components.interfaces.ingiocomponentrequest.md)<br>
Component to send.

`callback` [Action&lt;NgioServerResponse&gt;](https://docs.microsoft.com/en-us/dotnet/api/system.action-1)<br>
Callback to execute.

`forcedSession` [Nullable&lt;Session&gt;](https://docs.microsoft.com/en-us/dotnet/api/system.nullable-1)<br>
Whether to use this provided Session instead of the Communicator's

### **SendSecureRequest(INgioComponentRequest, Action&lt;NgioServerResponse&gt;)**

Uses the appropriate HTTP Client to send a single secure component over the wire.

```csharp
public abstract void SendSecureRequest(INgioComponentRequest component, Action<NgioServerResponse> callback)
```

#### Parameters

`component` [INgioComponentRequest](./newgroundsiodotnet.components.interfaces.ingiocomponentrequest.md)<br>
Component to send.

`callback` [Action&lt;NgioServerResponse&gt;](https://docs.microsoft.com/en-us/dotnet/api/system.action-1)<br>
Callback to execute

### **ProcessResponse(NgioServerResponse)**

Calls appropriate events and methods for a received response. Should only be overriden if a special implementation requires it.

```csharp
protected void ProcessResponse(NgioServerResponse response)
```

#### Parameters

`response` [NgioServerResponse](./newgroundsiodotnet.ngioserverresponse.md)<br>
The received response.

### **CheckForErrors(NgioServerResponse)**

```csharp
protected void CheckForErrors(NgioServerResponse response)
```

#### Parameters

`response` [NgioServerResponse](./newgroundsiodotnet.ngioserverresponse.md)<br>

### **HandleMedalListResponse(MedalListResponse)**

```csharp
protected void HandleMedalListResponse(MedalListResponse response)
```

#### Parameters

`response` [MedalListResponse](./newgroundsiodotnet.components.responses.medal.medallistresponse.md)<br>

### **HandleSaveSlotsResponse(CloudSaveLoadSlotsResponse)**

```csharp
protected void HandleSaveSlotsResponse(CloudSaveLoadSlotsResponse response)
```

#### Parameters

`response` [CloudSaveLoadSlotsResponse](./newgroundsiodotnet.components.responses.cloudsave.cloudsaveloadslotsresponse.md)<br>

### **HandleScoreboardListResponse(ScoreBoardGetBoardsResponse)**

```csharp
protected void HandleScoreboardListResponse(ScoreBoardGetBoardsResponse response)
```

#### Parameters

`response` [ScoreBoardGetBoardsResponse](./newgroundsiodotnet.components.responses.medal.scoreboardgetboardsresponse.md)<br>

### **HandleVersionCheckResponse(AppGetCurrentVersionResponse)**

```csharp
protected void HandleVersionCheckResponse(AppGetCurrentVersionResponse response)
```

#### Parameters

`response` [AppGetCurrentVersionResponse](./newgroundsiodotnet.components.responses.app.appgetcurrentversionresponse.md)<br>

### **HandleHostCheckResponse(AppGetHostLicenseResponse)**

```csharp
protected void HandleHostCheckResponse(AppGetHostLicenseResponse response)
```

#### Parameters

`response` [AppGetHostLicenseResponse](./newgroundsiodotnet.components.responses.app.appgethostlicenseresponse.md)<br>

### **ReceiveVersionCheck(NgioServerResponse)**

```csharp
protected void ReceiveVersionCheck(NgioServerResponse resp)
```

#### Parameters

`resp` [NgioServerResponse](./newgroundsiodotnet.ngioserverresponse.md)<br>

### **PreloadData()**

```csharp
protected void PreloadData()
```

### **HandleSessionResponse(INgioSessionResponse)**

```csharp
protected void HandleSessionResponse(INgioSessionResponse sessionResponse)
```

#### Parameters

`sessionResponse` [INgioSessionResponse](./newgroundsiodotnet.components.interfaces.ingiosessionresponse.md)<br>

### **OnCommunicationError()**

Under any circumstance NG returns a non HTTP 200 response

```csharp
protected void OnCommunicationError()
```

### **OnServerUnavailable()**

Under any circumstance the NG gateway is unreachable (offline, etc)

```csharp
protected void OnServerUnavailable()
```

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
