This framework provides some services that will serve as "glue" for the Unity backend.

# ILogUnityService

This simple service will pipe all logging of your application to the Unity console.

# InputUnityService

There are two implementations of this service. One will use the **Unity Input Manager** (legacy) as the backend for the Input, the other will use the new **Unity Input System** package.

The used backend will be selected **automatically** depending on if you have enabled the InputSystem package one and the other one will be disabled using preprocessor directives.

# IUnityService

This service handles the Loop Update events and expose new ones.

It's also responsible to manage the lifecycle of the ServiceContainer for you in Unity projects.

```csharp
event UnityServiceQuitRequestedEvent OnApplicationWantsToQuit;
event UnityServiceQuitEvent OnApplicationQuit;
```

It also fires some lifecycle events as well.

```csharp
UnitySceneLoadedEvent
UnityApplicationFocusEvent
```

# IDataService (Extensions)

Extension methods to allow using the `IDataService` with ScriptableObjects

```csharp
T InstanceSO<T>();
T SetSO<T>(T data);
T SetSO<T>(T data, string id);
T GetSO<T>(bool autoCreate = true);
T GetSO<T>(string id, bool autoCreate = true);
```