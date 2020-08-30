# Loop Update Events

In order to provide callbacks of the most common loop events (update, fixed update, etc) there are multiple event structs that can be used to run code at a specific time in the loop of your application.

### `LoopPreUpdateEvent`

It will be called before the `LoopUpdateEvent`. Useful for early logic that you need to ensure that will be run **before the Update**.

### `LoopUpdateEvent`

The most common event. Useful for any code that needs to be run **every tick** of your application.

### `LoopPostUpdateEvent`

It will be called after the `LoopUpdateEvent`. Useful for late logic that you need to ensure that will be run **after the Update**.
In Unity, this is equivalent to `LateUpdate` in MonoBehaviours.

### `LoopFixedUpdateEvent`

The second most common event. Useful for any code that needs to be run every tick with the **same frequency**. Heavy code that doesn't need to run every normal tick like physics or pathfinding usually goes here.

# Usage (Examples)

Here is an example where a method named `Update` will be run each time the `LoopUpdateEvent` is fired (each tick).

```csharp
private void SubscribeToEvents()
{
	ServiceContainer.Get<IEventBusService>().Subscribe<LoopUpdateEvent>(new KeepLinkHandler(), e => Update(e.DeltaTime));
}

private void Update(float deltaTime)
{
	// Method will run each tick
}
```

Please take note that if you want to subscribe to events there are extension methods that will ease a lot the usage of the EventBus service. Those extension methods are available for [[Services|API.Service.EventBus]], [[FSM states|API.Util.FSM]] and [[Behaviours|API.Unity.Util-Extensions]].

For example, in your custom services, you can do:

```csharp
// Inside a IService method:
this.EventSubscribe<LoopUpdateEvent>(e => Update(e.DeltaTime));
this.EventSubscribe<CustomEvent>(CustomServiceMethod);
```