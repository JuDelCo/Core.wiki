Services are a great way to have a piece of code **with state** anywhere avaliable.

If you don't need state, you may consider using public static classes with static methods instead (functional programming).

In Unity, it's **not** recommended a service handling references or manipulating GameObjects in a scene, use MonoBehaviours for that.

# IService

Services **must** implement the `IService` interface. This interface has no methods or properties, so you're free to design your service as you want.

```csharp
public class MyCustomService : IService
{
	public void MyPublicMethod()
	{
		// Do something
	}
}
```

But there are two special interfaces (that implement `IService` as well) that can be used for special requirements:

# IServiceLoad

```csharp
void Setup();
void Start();
```

The `IServiceLoad` interface provides two methods that will be called when the service is created depending of how it was registered (you can learn more about the Service Container [[here|Usage.Service-Container]]).

The method `Setup` will be called first and you can use it to initialize any internal dependency or state on your service. But **you mustn't get references to other services here**.

The method `Start` will be called just **after** the `Setup` method was called for all services implementing the `IServiceLoad` interface. You can use it to get and cache other services references if you need, as they will be loaded and ready. This prevents circular dependencies.

```csharp
public class MyCustomService : IServiceLoad
{
	private IMyOtherCustomService otherService;

	public void Setup()
	{
		// Initialize your service.
	}

	public void Start()
	{
		// Get and cache other service references.
		otherService = ServiceContainer.Get<IMyOtherCustomService>();
	}

	public void MyPublicMethod()
	{
		// Do something (you can use the cached 'otherService' reference)
	}
}
```

# IServiceUnload

```csharp
void Unload();
```

The `IServiceUnload` interface implements one method that will be called on Service Container dispose (when closing the application) or when the service [[gets unloaded manually|Usage.Service-Container]].

```csharp
public class MyCustomService : IServiceUnload
{
	public void Unload()
	{
		// Dispose all resources here.
	}

	public void MyPublicMethod()
	{
		// Do something
	}
}
```

# ILoggableService

```csharp
event LogMessageEvent OnLogDebug;
event LogMessageEvent OnLogInfo;
event LogMessageEvent OnLogNotice;
event LogMessageEvent OnLogWarning;
event LogMessageEvent OnLogError;
```

Finally, you can use the `ILoggableService` interface to integrate the service logging with the core log service that is bundled with the framework. The Log service will subscribe to the events automatically for you and you can later [[change what level of logging you want|API.Service.Log]].

Please take note that you can use **all** of the interfaces at once in the same service as you can see in the final full example:

```csharp
public interface IMyCustomService : IServiceLoad, IServiceUnload, ILoggableService
{
	void MyPublicMethod();
}

public class MyCustomService : IMyCustomService 
{
	public event LogMessageEvent OnLogDebug = delegate { };
	public event LogMessageEvent OnLogInfo = delegate { };
	public event LogMessageEvent OnLogNotice = delegate { };
	public event LogMessageEvent OnLogWarning = delegate { };
	public event LogMessageEvent OnLogError = delegate { };

	private IMyOtherCustomService otherService;

	public void Setup()
	{
		// Initialize your service.
		OnLogDebug("MyCustomService Setup");
	}

	public void Start()
	{
		// Get and cache other service references.
		otherService = ServiceContainer.Get<IMyOtherCustomService>();
		OnLogDebug("MyCustomService Start");
	}

	public void Unload()
	{
		// Dispose all resources here.
		OnLogDebug("MyCustomService Unload");
	}

	public void MyPublicMethod()
	{
		// Do something (you can use the cached 'otherService' reference)
		var bar = "bar";
		OnLogDebug("foo {0}", bar);
	}
}
```