# IEventBusService

This service provides an event bus. Used by several other services as well.

You can use channels to control the events that will be fired to the subscribers. If not specified, the channel **0** will be used.

```csharp
event EventBusServiceFiredEvent OnEventFired;

void Subscribe<T>(byte channel, ILinkHandler handle, Action<T> action, int priority = 0);

void Fire<T>(byte channel, T data);
void FireAsync<T>(byte channel, T data);

void FireSticky<T>(byte channel, T data);
void FireStickyAsync<T>(byte channel, T data);

T GetSticky<T>(byte channel);
void ClearSticky<T>(byte channel);
void ClearAllSticky();

void StopCurrentEventPropagation();
```
> _Refs: [[ILinkHandler|Usage.LinkHandlers]]_

### Extensions

```csharp
void Subscribe<T>(ILinkHandler handle, Action<T> action, int priority = 0);
void Subscribe<T>(ILinkHandler handle, Action action, int priority = 0);
void Subscribe<T>(ILinkHandler handle, Action<T> action, Func<T, bool> filter, int priority = 0);
void Subscribe<T>(ILinkHandler handle, Action action, Func<T, bool> filter, int priority = 0);
void Subscribe<T>(byte channel, ILinkHandler handle, Action<T> action, int priority = 0);
void Subscribe<T>(byte channel, ILinkHandler handle, Action action, int priority = 0);
void Subscribe<T>(byte channel, ILinkHandler handle, Action<T> action, Func<T, bool> filter, int priority = 0);
void Subscribe<T>(byte channel, ILinkHandler handle, Action action, Func<T, bool> filter, int priority = 0);

void Fire<T>(T data);
void Fire<T>() where T : struct;
void Fire<T>(byte channel) where T : struct;
void FireAsync<T>(T data);
void FireAsync<T>() where T : struct;
void FireAsync<T>(byte channel) where T : struct;

void FireSticky<T>(T data);
void FireSticky<T>() where T : struct;
void FireSticky<T>(byte channel) where T : struct;
void FireStickyAsync<T>(T data);
void FireStickyAsync<T>() where T : struct;
void FireStickyAsync<T>(byte channel) where T : struct;

T GetSticky<T>();
void ClearSticky<T>();
```
> _Refs: [[ILinkHandler|Usage.LinkHandlers]]_

---

##### `void Subscribe<T>(byte channel, ILinkHandler handle, Action<T> action, Func<T, bool> filter, int priority = 0)`

Subscribe for events in the specified **channel**. For methods without this parameter the default channel is 0.

The action callback won't be run if the **filter** returns false. Useful to filter events if its payload data doesn't meet your requirements.

Subscribers will be called in order sorted by the priority parameter (positive values will be called first). If the priority value is the same they will be called in the order they subscribed.




##### `void Fire<T>(byte channel, T data)`

Fires an event in the specified **channel**. For methods without this parameter the default channel is 0.

##### `void FireAsync<T>(byte channel, T data)`

Fires an asynchronous event in the specified **channel**. For methods without this parameter the default channel is 0.

All async events will enqueue and will be fired in the next [[LoopPostUpdateEvent|Usage.LoopUpdate-Events]] tick.

##### `void FireSticky<T>(byte channel, T data)`

Fires a sticky event in the specified **channel**. For methods without this parameter the default channel is 0.

The data of the last sticky event will be cached (per event type) and all new subscribers will receive automatically an event with that data when they subscribe.

##### `void FireStickyAsync<T>(byte channel, T data)`

Fires an asynchronous sticky event in the specified **channel**. For methods without this parameter the default channel is 0.

All async events will enqueue and will be fired in the next [[LoopPostUpdateEvent|Usage.LoopUpdate-Events]] tick.

The data of the last sticky event will be cached (per event type) and all new subscribers will receive automatically an event with that data when they subscribe.

##### `T GetSticky<T>(byte channel)`

Gets the data of the last sticky event fired on that **channel**. For methods without this parameter the default channel is 0.

##### `void ClearSticky<T>(byte channel)`

Clears the data of the last sticky event fired on that **channel**. For methods without this parameter the default channel is 0.

##### `void ClearAllSticky()`

Clears all sticky data for all channels.

##### `void StopCurrentEventPropagation()`

Stops the current event propagation.

For example if you have multiple subscribers to handle a close app event, if one of those subscribers calls this method the event won't be fired in the remaining subscribers.
