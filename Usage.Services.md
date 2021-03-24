Services are a great way to have a piece of code **with state** anywhere avaliable.

If you don't need state, you may consider using extension methods instead (functional programming).

It's **not** recommended for handling references or manipulating GameObjects in a Unity scene, use MonoBehaviours for that.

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
void Load();
```

The `IServiceLoad` interface provides one method that will be called when the service is created (**when** will depend of how it was registered, you can learn more about the Service Container [[here|Usage.Service-Container]]).

```csharp
public class MyCustomService : IServiceLoad
{
	private IMyOtherCustomService otherService;

	public void Load()
	{
		// Initialize your service.

		// Get and cache other service references (after initialization).
		otherService = Core.Get<IMyOtherCustomService>();
	}

	public void MyPublicMethod()
	{
		// Do something (you can use the cached 'otherService' reference)
	}
}
```

Just make sure that the service is fully initialized before getting other service references. That will prevent circular dependencies (if any) related problems.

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