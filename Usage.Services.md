# IService

Services **must** implement the `IService` interface. This interface has no methods or properties, so you're free to design your service as you want.

```csharp
using Ju;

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
using Ju;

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

Finally, the `IServiceUnload` interface implements one method that will be called on Service Container dispose (when closing the application) or when the service [[gets unloaded manually|Usage.Service-Container]].

Please take note that you can use both `IServiceLoad` and `IServiceUnload` interfaces in the same service, as the next final example:

```csharp
using Ju;

public class MyCustomService : IServiceLoad, IServiceUnload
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

	public void Unload()
	{
		// Dispose all resources here.
	}

	public void MyPublicMethod()
	{
		// Do something (you can use the cached 'otherService' reference)
	}
}
```