This framework provides some services that will serve as "glue" for the Unity backend.

# ILogUnityService

This simple service will pipe all logging of your application to the Unity console.

```csharp
void SetLogLevel(LogLevel logLevel);
void ToggleStackTraces(bool enabled);
```

# InputUnityService

There are two implementations of this service. One will use the **Unity Input Manager** (legacy) as the backend for the Input, the other will use the new **Unity Input System** package.

The used backend will be selected **automatically** depending on if you have enabled the InputSystem package one and the other one will be disabled using preprocessor directives.

There are also extension methods provided for easier use in Unity.

```csharp
// For IGamepadController
Vector2 GetAxisRaw(GamepadAxis axis);

// For IMouseController
Vector2Int GetPosition();
Vector2 GetPositionDelta();

// For IInputAction
Vector2 GetAxisRawValue();

// For IAIInputAction
Set(Vector2 value);
```

# IUnityService

This service handles the Time Update events and expose new ones.

It's also responsible to manage the lifecycle of the ServiceContainer for you in Unity projects.

```csharp
void CancelAppQuit();
```

### Events

```csharp
UnityAppFocusEvent(bool hasFocus);
UnitySceneLoadedEvent(int sceneIndex, string sceneName, LoadSceneMode loadMode);

UnityQuitRequestedEvent();
UnityQuitEvent();
```

# IPrefabPoolService

This service handles pools of GameObjects / Components / Prefabs.

All pooled GameObjects will be inside an indestructible GameObject in the root managed by this service. All pooled objects will be destroyed automatically on service unload.

```csharp
GameObject Spawn(GameObject prefab, Transform parent, Vector3 position, Quaternion rotation);
GameObject Spawn(GameObject prefab, Transform parent, Vector3 position);
GameObject Spawn(GameObject prefab, Transform parent);
GameObject Spawn(GameObject prefab, Vector3 position, Quaternion rotation);
GameObject Spawn(GameObject prefab, Vector3 position);
GameObject Spawn(GameObject prefab);

T Spawn<T>(T prefabComponent, Transform parent, Vector3 position, Quaternion rotation) where T : Component;
T Spawn<T>(T prefabComponent, Transform parent, Vector3 position) where T : Component;
T Spawn<T>(T prefabComponent, Transform parent) where T : Component;
T Spawn<T>(T prefabComponent, Vector3 position, Quaternion rotation) where T : Component;
T Spawn<T>(T prefabComponent, Vector3 position) where T : Component;
T Spawn<T>(T prefabComponent) where T : Component;

void Recycle(GameObject target);
void Recycle<T>(T targetComponent) where T : Component;

int Count(GameObject prefab);
int CountAll();

void SetCapacity(GameObject prefab, int capacity);
void Shrink(GameObject prefab, int maxSize, bool clearSpawned = false);
void Clear(GameObject prefab, bool clearSpawned = false);
void ClearAll(bool clearSpawned = false);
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