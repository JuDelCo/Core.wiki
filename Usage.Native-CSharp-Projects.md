Service Container Lifecycle
=====================

**In native C# applications**, you need to ensure the lifecycle of the Service Container and fire some events (this is all handled by the Unity Service in Unity projects).

## Start:

At some point in the entry point of your program, register the services using:

```csharp
ServiceContainer.RegisterService<IEventBusService, EventBusService>();
ServiceContainer.RegisterService<ITaskService, TaskService>();
ServiceContainer.RegisterService<ICoroutineService, CoroutineService>();
ServiceContainer.RegisterService<IDataService, DataService>();

// Register your custom services (optional)
```

**Note**: The ILogService is registered automatically.

Read more on **[[how to use the Service Container here|Usage.Service Container]]**.

## Update loop

During the update loop of your application you need to fire events so some Services that depends on them (like the Coroutine and Task services) work as intended:

```csharp
// Update loop
ServiceContainer.Get<IEventBusService>().Fire(new LoopPreUpdateEvent(deltaTime));
ServiceContainer.Get<IEventBusService>().Fire(new LoopUpdateEvent(deltaTime));
ServiceContainer.Get<IEventBusService>().Fire(new LoopPostUpdateEvent(deltaTime));

// Fixed update loop
ServiceContainer.Get<IEventBusService>().Fire(new LoopFixedUpdateEvent(fixedDeltaTime));
```

## Dispose

Before the program finalizes, you should dispose all the services using:

```csharp
ServiceContainer.Dispose();
```
