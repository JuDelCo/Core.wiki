**Note**: Add first `using Ju.Extensions;` so you can use these extension methods.

## LayerMask Extensions

For Unity `GameObject`, `Collision` and `Collider` classes.

```csharp
bool IsInLayerMask(LayerMask layerMask);
```

## Color & Color32

Allows implicit and explicit conversion of `Color` & `Color32` structs to and from the Unity ones.

## Observable Extensions

This method will use a `BehaviourLinkHandler` to subscribe the `Behaviour` to the Observable.

```csharp
void Subscribe<T>(Behaviour actor, Action<T> action, bool alwaysActive = false);
```

## Clock Constructors

```csharp
Clock(Behaviour behaviour, bool alwaysActive = false);
Clock(float elapsedSeconds, Behaviour behaviour, bool alwaysActive = false);
```

## Timer Constructor

```csharp
Timer(float seconds, Action onCompleted, Behaviour behaviour, bool alwaysActive = false);
```

## FrameTimer Constructor

```csharp
FrameTimer(int frames, Action onCompleted, Behaviour behaviour, bool alwaysActive = false);
```
