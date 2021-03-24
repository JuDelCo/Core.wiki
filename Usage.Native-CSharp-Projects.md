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

// Note: A C# native ITimeService provider is not developed yet, but should be easy implementing your own!
// ServiceContainer.RegisterService<ITimeService, TimeService>();

// Register your custom services (optional)
```

**Note**: The ILogService is registered automatically.

Read more on **[[how to use the Service Container here|Usage.Service Container]]**.

## Update loop

During the update loop of your application you need to fire events so some Services that depends on them (like the Coroutine and Task services) work as intended:

```csharp
// Update loop
Core.Event.Fire(new TimePreUpdateEvent(deltaTime));
Core.Event.Fire(new TimeUpdateEvent(deltaTime));
Core.Event.Fire(new TimePostUpdateEvent(deltaTime));

// Fixed update loop
Core.Event.Fire(new TimePreFixedUpdateEvent(fixedDeltaTime));
Core.Event.Fire(new TimeFixedUpdateEvent(fixedDeltaTime));
Core.Event.Fire(new TimePostFixedUpdateEvent(fixedDeltaTime));

// and more ... (physics events)
```

## Dispose

Before the program finalizes, you should dispose all the services using:

```csharp
ServiceContainer.Dispose();
```
