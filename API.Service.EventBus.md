# IEventBusService

This service provides an event bus. Used by several other services as well.

You can use channels to control the events that will be fired to the subscribers. If not specified, the channel **0** will be used.

```csharp
event EventBusServiceFiredEvent OnEventFired;

void Subscribe<T>(byte channel, ILinkHandler handle, Action<T> action);
void Fire<T>(byte channel, T data);
```
> _Refs: [[ILinkHandler|Usage.LinkHandlers]]_

### Extensions

```csharp
void Fire<T>(T data);
void Fire<T>() where T : struct;
void Fire<T>(byte channel) where T : struct;
void Subscribe<T>(ILinkHandler handle, Action<T> action);
void Subscribe<T>(ILinkHandler handle, Action action);
void Subscribe<T>(ILinkHandler handle, Action<T> action, Func<T, bool> filter);
void Subscribe<T>(ILinkHandler handle, Action action, Func<T, bool> filter);
void Subscribe<T>(byte channel, ILinkHandler handle, Action action);
void Subscribe<T>(byte channel, ILinkHandler handle, Action<T> action, Func<T, bool> filter);
void Subscribe<T>(byte channel, ILinkHandler handle, Action action, Func<T, bool> filter);
```
> _Refs: [[ILinkHandler|Usage.LinkHandlers]]_

---

##### `Subscribe<T>(ILinkHandler handle, Action<T> action, Func<T, bool> filter)`

The action callback won't be run if the **filter** returns false. Useful to filter events if the value of its payload doesn't meet your requirements.

Alternatively you can use channels (will be faster).
