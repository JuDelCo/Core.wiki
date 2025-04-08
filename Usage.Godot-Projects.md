# Install (Godot projects)

Run the following command in the console of your .NET project to add the package:

```bash
dotnet add package JuDelCo.Lib.Core
```

# Quickstart configuration

To use services you need to register them first. One way you can automatically register the services on runtime is creating this static class anywhere in your project and [register it as an autoload](https://docs.godotengine.org/en/latest/tutorials/scripting/singletons_autoload.html#autoload), so it will run before any scene so it's the perfect **entry point** for the services to setup:

```csharp
using System;
using System.Globalization;
using System.Threading;
using Godot;
using Ju.Services;

// Autoload
public partial class Bootstrap : Node
{
	public override void _EnterTree()
	{
		// Core services

		ServiceContainer.RegisterService<ITaskService, TaskService>();
		ServiceContainer.RegisterService<ICoroutineService, CoroutineService>();
		ServiceContainer.RegisterService<ICacheService, CacheService>();

		// Godot related services

		ServiceContainer.RegisterService<ILogGodotService, LogGodotService>();
		ServiceContainer.RegisterService<ITimeService, GodotTimeService>();
		ServiceContainer.RegisterService<IInputService, InputGodotService>();
		GodotService.SetProcessProxyNodeType(typeof(GodotProcessProxyNode));
		ServiceContainer.RegisterService<IGodotService, GodotService>();
		ServiceContainer.RegisterService<INodePoolService, NodePoolService>();

		// Register your custom services here
	}

	public partial class GodotProcessProxyNode : Node, IGodotProcessProxyNode
	{
		public event Action<int> OnNotificationEvent;
		public event Action<InputEvent> OnInputEvent;

		private Action deferredAction;

		public override void _Notification(int what)
		{
			OnNotificationEvent?.Invoke(what);
		}

		public override void _Input(InputEvent inputEvent)
		{
			OnInputEvent?.Invoke(inputEvent);
		}

		public void ProxyCallDeferred(Action action)
		{
			deferredAction = action;

			this.CallDeferred(nameof(RunDeferredAction));
		}

		private void RunDeferredAction()
		{
			if (deferredAction != null)
			{
				deferredAction();
			}

			deferredAction = null;
		}
	}
}
```

You can rename the class and the method to whatever you want. Please note that the `GodotProcessProxyNode` class is essential for connecting to specific Godot events in the `GodotService`.

Read more on **[[how to use the Service Container here|Usage.Service Container]]**.

## Alternative (register services manually)

You can register the services in your own **entry point** method to control whenever the services get registered like it's done in [[native C# projects|Usage.Native CSharp Projects]]. Just keep in mind that the `GodotService` will fire all the [[update loop events|Usage.TimeUpdate-Events]] and dispose the Service Container automatically.

Next steps
=====================

Read [[how to use the Service Container|Usage.Service Container]] and [[how to create your own Services|Usage.Custom-Services]].

After that, read about the [[Update Loop Events|Usage.TimeUpdate Events]] you can use, [[how to do logging|Usage.Logging]] and what [[LinkHandlers|Usage.LinkHandlers]] are.