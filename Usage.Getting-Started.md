Install (Native C# Applications)
=====================

You can use this package as it is in native C# applications, it will work just fine (all Unity-related code is enclosed using preprocessor directives).

**Important**: [[How to manage the lifecycle of the Service Container in native C# applications|Usage.Native CSharp Projects]].

Install (Unity)
=====================

Add the following git URL in the package manager:

```
https://github.com/JuDelCo/Core.git#v1.26.0
```

If you keep the version in the URL, Unity will download always that version even if there are new versions of this repository so you can work in a stable environment.

![Unity package manager add package from Git URL](https://i.imgur.com/id8G6Km.png)

Please note that the **minimum** version supported is **Unity 2019.3** or later (it won't work in older versions).

**Important**: [[Follow this steps to finish the setup of your Unity project|Usage.Unity Projects]].

Add shorthands (optional but recommended)
=====================

It's recommend to create a static class in your project to improve your experience with the services you use more frequently as syntactic sugar:

```csharp
using Ju.Services;

public static class Core
{
	public static T Get<T>() =>                                  ServiceContainer.Get<T>();
	public static T Get<T>(string id) =>                         ServiceContainer.Get<T>(id);

	public static void Fire<T>() where T : struct =>             ServiceContainer.Get<IEventBusService>().Fire<T>();
	public static void Fire<T>(T data) =>                        ServiceContainer.Get<IEventBusService>().Fire(data);
	public static void Fire<T>(byte channel) where T : struct => ServiceContainer.Get<IEventBusService>().Fire<T>(channel);
	public static void Fire<T>(byte channel, T data) =>          ServiceContainer.Get<IEventBusService>().Fire(channel, data);

	public static ILogService Log =>                             ServiceContainer.Get<ILogService>();
	public static IEventBusService Event =>                      ServiceContainer.Get<IEventBusService>();
	public static ITaskService Task =>                           ServiceContainer.Get<ITaskService>();
	public static ICoroutineService Coroutine =>                 ServiceContainer.Get<ICoroutineService>();
	public static IDataService Data =>                           ServiceContainer.Get<IDataService>();
	public static ITimeService Time =>                           ServiceContainer.Get<ITimeService>();

	// Note: Comment out if you are using Unity
	//public static IUnityService Unity =>                       ServiceContainer.Get<IUnityService>();
	//public static IInputService Input =>                       ServiceContainer.Get<IInputService>();

	// ... add more shorthands as you need
}
```

Now you can use anywhere a static class named `Core` (you can rename it as you like) to use more easily your services or custom shorthand methods:

```csharp
// Fire damage event
Core.Fire<DamageEvent>();

// Check if Space key is held
Core.Input.Keyboard.IsKeyHeld(KeyboardKey.Space); 

// etc ...
```

And since the ```Log``` service usage is very common, you can even use an additional wrapper to write less code when logging:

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

Read [[how to use the Service Container|Usage.Service Container]] and [[how to create your own Services|Usage.Services]].

After that, read about the [[LoopUpdate Events|Usage.LoopUpdate Events]] you can use and about what [[LinkHandlers|Usage.LinkHandlers]] are.