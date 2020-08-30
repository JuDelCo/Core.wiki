# Loop Update Events

In order to provide callbacks of the most common loop events (update, fixed update, etc) there are multiple event structs that can be used to run code at a specific time in the loop of your application.

All these events have a float property called `DeltaTime`.

### `LoopPreUpdateEvent`

It will be called before the `LoopUpdateEvent`. Useful for early logic that you need to ensure that will be run **before the Update**.

### `LoopUpdateEvent`

The most common event. Useful for any code that needs to be run **every tick** of your application.

### `LoopPostUpdateEvent`

It will be called after the `LoopUpdateEvent`. Useful for late logic that you need to ensure that will be run **after the Update**.
In Unity, this is equivalent to `LateUpdate` in MonoBehaviours.

### `LoopFixedUpdateEvent`

The second most common event. Useful for any code that needs to be run every tick with the **same frequency**. Heavy code that doesn't need to run every normal tick like physics or pathfinding usually goes here.

# Usage

Read the [[EventBus service API|API.Service.EventBus]] to see how to subscribe to events.
