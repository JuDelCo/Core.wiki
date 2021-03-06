# FSM

```csharp
State CurrentState;
int StateFrameCounter;
float StateTimer;

void AddState(State state);
void AddState(int stateId, State state);
void AddState(string stateName, State state);

void SetState(int stateId);
void SetState(string stateName);
void SetState(State state);

int GetStateId(string stateName);
void Tick(float deltaTime);
void FixedTick();
```

### FSM Extensions

```csharp
void AddState(int stateId, State state);
void SetState(int stateId);
```

## State

```csharp
bool Condition();

void OnEnter();
void OnTick();
void OnFixedTick();
void OnExit();

bool IsAllow();
bool IsCurrent();
```

### State Extensions

```csharp
void EventSubscribe<T>(Action<T> action, int priority = 0);
void EventSubscribe<T>(Action action, int priority = 0);
void EventSubscribe<T>(Action<T> action, Func<T, bool> filter, int priority = 0);
void EventSubscribe<T>(Action action, Func<T, bool> filter, int priority = 0);
void EventSubscribe<T>(byte channel, Action<T> action, int priority = 0);
void EventSubscribe<T>(byte channel, Action action, int priority = 0);
void EventSubscribe<T>(byte channel, Action<T> action, Func<T, bool> filter, int priority = 0);
void EventSubscribe<T>(byte channel, Action action, Func<T, bool> filter, int priority = 0);

Coroutine CoroutineStart(IEnumerator routine);

IPromise WaitUntil(Func<bool> condition);
IPromise WaitWhile(Func<bool> condition);
IPromise WaitForSeconds<T>(float seconds) where T : ILoopTimeEvent;
IPromise WaitForSeconds(float seconds);
IPromise WaitForTicks<T>(int ticks) where T : ILoopEvent;
IPromise WaitForNextUpdate();
IPromise WaitForNextFixedUpdate();

Clock<T> NewClock<T>() where T : ILoopTimeEvent;
Clock<T> NewClock<T>(float elapsedSeconds) where T : ILoopTimeEvent;
Timer<T> NewTimer<T>(float seconds, Action onCompleted) where T : ILoopTimeEvent;
FrameTimer<T> NewFrameTimer<T>(int frames, Action onCompleted) where T : ILoopEvent;
```

# SimpleFSM

```csharp
void AddState(Func<bool> condition, Action action);
void Tick();
```