# IEventBusService

This service provides an event bus. Used by several other services as well.

```csharp
event EventBusServiceFiredEvent OnEventFired;

void Subscribe<T>(ILinkHandler handle, Action<T> action);
void Fire<T>();
void Fire<T>(T data);
```
> _Refs: [[ILinkHandler|Usage.LinkHandlers]]_

### Extensions

```csharp
void Subscribe<T>(ILinkHandler handle, Action action);
void Subscribe<T>(ILinkHandler handle, Action<T> action, Func<T, bool> filter);
void Subscribe<T>(ILinkHandler handle, Action action, Func<T, bool> filter);
```
> _Refs: [[ILinkHandler|Usage.LinkHandlers]]_

##### `Subscribe<T>(ILinkHandler handle, Action<T> action, Func<T, bool> filter)`

The action callback won't be run if the filter returns false.

Useful to filter events if the value of its payload doesn't meet your requirements.
