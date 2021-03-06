### Important

Add first `using Ju.Extensions;` so you can use these extension methods.

### Behaviour Extensions

You can use these on all classes inherited from Behaviour like `MonoBehaviour` or `UIBehaviour`.

```csharp
Vector3 GetPosition();
Vector3 GetLocalPosition();
Quaternion GetRotation();
Quaternion GetLocalRotation();
Vector3 GetScale();

void EventSubscribe<T>(Action<T> action, bool alwaysActive = false);
void EventSubscribe<T>(Action action, bool alwaysActive = false);
void EventSubscribe<T>(Action<T> action, Func<T, bool> filter, bool alwaysActive = false);
void EventSubscribe<T>(Action action, Func<T, bool> filter, bool alwaysActive = false);

Coroutine CoroutineStart(IEnumerator routine, bool alwaysActive = true);

IPromise WaitUntil(Func<bool> condition, bool alwaysActive = false);
IPromise WaitWhile(Func<bool> condition, bool alwaysActive = false);
IPromise WaitForSeconds(float seconds, bool alwaysActive = false);

Clock<T> NewClock<T>(bool alwaysActive = false);
Clock<T> NewClock<T>(float elapsedSeconds, bool alwaysActive = false);
Timer<T> NewTimer<T>(float seconds, Action onCompleted, bool alwaysActive = false);
FrameTimer<T> NewFrameTimer<T>(int frames, Action onCompleted, bool alwaysActive = false);
```

### LayerMask Extensions

```csharp
// For GameObject, Collision and Collider classes
bool IsInLayerMask(LayerMask layerMask);
```

### Color & Color32

Allows implicit and explicit conversion of Color & Color32 structs to and from the Unity ones.

### Observable Extensions

This method will use a `BehaviourLinkHandler` to subscribe the `Behaviour` to the Observable.

```csharp
void Subscribe<T>(Behaviour actor, Action<T> action, bool alwaysActive = false);
```

