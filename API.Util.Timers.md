# Timer < T > : ITimer

where `T : ITimeDeltaEvent`

```csharp
void Dispose();

Timer(float seconds);
Timer(float seconds, Action onCompleted);
Timer(float seconds, Action onCompleted, Func<bool> updateCondition);
Timer(float seconds, Action onCompleted, Behaviour behaviour, bool alwaysActive = false);

void Reset();
void Stop();

Span GetDuration();
Span GetElapsedTime();
Span GetTimeLeft();
```

# FrameTimer < T > : IFrameTimer

where `T : ITimeEvent`

```csharp
void Dispose();

FrameTimer(int frames);
FrameTimer(int frames, Action onCompleted);
FrameTimer(int frames, Action onCompleted, Func<bool> updateCondition);
FrameTimer(int frames, Action onCompleted, Behaviour behaviour, bool alwaysActive = false);

void Reset();
void Stop();

int GetDuration();
int GetElapsedFrames();
int GetFramesLeft();
```
