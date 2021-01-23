# ITimeService

This service provides time related info and manages the time scale of the game.

```csharp
float TimeScale;

float Time;
float FixedTime;

float DeltaTime;
float DeltaTimeSmooth;
float FixedDeltaTime;

float UnscaledTime;
float UnscaledFixedTime;

float UnscaledDeltaTime;
float UnscaledDeltaTimeSmooth;
float UnscaledFixedDeltaTime;

uint FrameCount;

void SetTimeScale(float timeScale);
```