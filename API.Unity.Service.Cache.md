# ICacheService (Extensions)

Extension methods to allow using the `ICacheService` with ScriptableObjects

```csharp
T InstanceSO<T>();
T SetSO<T>(T data);
T SetSO<T>(T data, string id);
T GetSO<T>(bool autoCreate = true);
T GetSO<T>(string id, bool autoCreate = true);
```
