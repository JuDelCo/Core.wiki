Service Container Lifecycle (Unity)
=====================

In order to register automatically the services it's recommended to create this static class anywhere in your project, it will run before any scene so it's the perfect entry point for the services to setup:

```csharp
using UnityEngine;
using Ju.Services;

public static class Bootstrap
{
	[RuntimeInitializeOnLoadMethod(RuntimeInitializeLoadType.BeforeSceneLoad)]
	private static void Init()
	{
		// Core services
		ServiceContainer.RegisterService<IEventBusService, EventBusService>();
		ServiceContainer.RegisterService<ITaskService, TaskService>();
		ServiceContainer.RegisterService<ICoroutineService, CoroutineService>();
		ServiceContainer.RegisterService<IDataService, DataService>();

		// Unity related services
		ServiceContainer.RegisterService<ILogUnityService, LogUnityService>();
		ServiceContainer.RegisterService<IInputService, InputUnityService>();
		ServiceContainer.RegisterService<ITimeService, UnityTimeService>();
		ServiceContainer.RegisterService<IUnityService, UnityService>();
		ServiceContainer.RegisterService<IPrefabPoolService, PrefabPoolService>();

		// Register your custom services here
	}
}
```

You can rename the class and the method to whatever you want.

Read more on **[[how to use the Service Container here|Usage.Service Container]]**.

### Alternative (register services manually)

You can register the services in your own entry point method to control whenever the services get registered like it's done in [[native C# projects|Usage.Native CSharp Projects]]. Just keep in mind that the UnityService will fire all the loop events and dispose the Service Container automatically unlike in native C# projects.