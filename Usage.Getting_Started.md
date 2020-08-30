Install
=====================

**You can use this package as it is in native C# applications**, it will work just fine (all Unity-related code is enclosed using preprocessor directives).

If you are using Unity the minimum version supported is 2019.3 or later. In that case you can add this to the package manager directly using the following URL:

```
https://github.com/JuDelCo/Core.git#v1.22.0
```

![Unity package manager add package from Git URL](https://i.imgur.com/id8G6Km.png)

Prepare your code (optional)
=====================

I recommend you to create a static class in your project (you can name it Core or whatever) to ease the usage of the service container for the services you use frequently as syntactic sugar:

```csharp
using Ju.Services;

public static class Core
{
	public static T Get<T>() =>                      ServiceContainer.Get<T>();
	public static T Get<T>(string id) =>             ServiceContainer.Get<T>(id);

	public static void Fire<T>() where T : struct => ServiceContainer.Get<IEventBusService>().Fire<T>();
	public static void Fire<T>(T msg) =>             ServiceContainer.Get<IEventBusService>().Fire(msg);

	public static ILogService Log =>                 ServiceContainer.Get<ILogService>();
	public static IEventBusService Event =>          ServiceContainer.Get<IEventBusService>();
	public static ITaskService Task =>               ServiceContainer.Get<ITaskService>();
	public static ICoroutineService Coroutine =>     ServiceContainer.Get<ICoroutineService>();
	public static IDataService Data =>               ServiceContainer.Get<IDataService>();

	// Note: Comment out if you are using Unity
	//public static IUnityService Unity =>           ServiceContainer.Get<IUnityService>();
	//public static IInputService Input =>           ServiceContainer.Get<IInputService>();

	// ... add more shorthands as you need
}
```

Now you can use a static class named "Core" to access your services or custom shorthand methods:

```csharp
// Fire damage event
Core.Fire<DamageEvent>();

// Check if Space key is held
Core.Input.Keyboard.IsKeyHeld(KeyboardKey.Space); 

// etc ...
```

And since the ```Log``` service usage is very common, you can even use a wrapper to write less code when logging:

```csharp
public static class Log
{
	public static void Debug(string msg, params object[] args) =>   Core.Log.Debug(msg, args);
	public static void Info(string msg, params object[] args) =>    Core.Log.Info(msg, args);
	public static void Notice(string msg, params object[] args) =>  Core.Log.Notice(msg, args);
	public static void Warning(string msg, params object[] args) => Core.Log.Warning(msg, args);
	public static void Error(string msg, params object[] args) =>   Core.Log.Error(msg, args);
}
```

Now you can use `Log.Debug("foo")` anywhere in your code !

Next steps
=====================

Read [[how to use the Service Container|Usage.Service_Container]] and [[how to create your own Services|Usage.Services]].

After that, read about the [[LoopUpdate Events|Usage.LoopUpdate_Events]] and what the [[LinkHandlers|Usage.LinkHandlers]] are and how to use them.