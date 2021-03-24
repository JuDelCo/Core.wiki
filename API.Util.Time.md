# Clock < T > : IClock

where T : ITimeDeltaEvent

```csharp
void Dispose();

Clock();
Clock(float elapsedSeconds);
Clock(Func<bool> updateCondition);
Clock(float elapsedSeconds, Func<bool> updateCondition);

Span Reset(float elapsedSeconds = 0f);
Span GetElapsedTime();
```

# ClockPrecise : IClock

```csharp
ClockPrecise();
ClockPrecise(float elapsedSeconds);

Span Reset(float elapsedSeconds = 0f);
Span GetTimeElapsed();
```

# Timer < T > : ITimer

where T : ITimeDeltaEvent

```csharp
void Dispose();

Timer(float seconds);
Timer(float seconds, Action onCompleted);
Timer(float seconds, Action onCompleted, Func<bool> updateCondition);

void Reset();
void Stop();

Span GetDuration();
Span GetElapsedTime();
Span GetTimeLeft();
```

# FrameClock < T > : IFrameClock

where T : ITimeEvent

```csharp
void Dispose();

FrameClock();
FrameClock(int elapsedFrames);
FrameClock(Func<bool> updateCondition);
FrameClock(int elapsedFrames, Func<bool> updateCondition);

int Reset(int elapsedFrames = 0);
int GetElapsedFrames();
```

# FrameTimer < T > : IFrameTimer

where T : ITimeEvent

```csharp
void Dispose();

FrameTimer(int frames);
FrameTimer(int frames, Action onCompleted);
FrameTimer(int frames, Action onCompleted, Func<bool> updateCondition);

void Reset();
void Stop();

int GetDuration();
int GetElapsedFrames();
int GetFramesLeft();
```

# Span

```csharp
float seconds;
int milliseconds;
long microseconds;
```

# Span (Static)

```csharp
Span zero;
Span Now();
Span Seconds(float amount);
Span Milliseconds(int amount);
Span Microseconds(long amount);
```
