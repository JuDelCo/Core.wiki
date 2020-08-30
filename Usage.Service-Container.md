# Service Container API

```csharp
void RegisterService<T>() where T : IService, new();
void RegisterService<T1, T2>() where T2 : T1, IService, new();
void RegisterLazyService<T>() where T : IService, new();
void RegisterLazyService<T1, T2>() where T2 : T1, IService, new();
void RegisterFactory<T>(Func<T> classConstructor);

T Get<T>();

void UnloadService<T>() where T : IService, new();
```

### **`void RegisterService<T>()`**
### **`void RegisterService<T1, T2>()`**

Register a service in the Service Container. The service will be loaded right away when you get any service for the first time.

You can register a service T2 but as the type T1 (T2 must inherit or implement T1) so you can use interfaces or abstract services.

For example with `ServiceContainer.RegisterService<IEventBusService, EventBusService>()` you will register EventBusService using IEventBusService as a type, so whenever you get the service using `ServiceContainer.Get<IEventBusService>()` you will get and use the interface `IEventBusService` instead of the real class.

### **`void RegisterLazyService<T>()`**
### **`void RegisterLazyService<T1, T2>()`**

This works the same as `RegisterService` but the service won't load **until** you get it for the first time using `Get`.

### **`RegisterFactory<T>(Func<T> classConstructor)`**

Register a constructor function in order to setup a factory of objects. You can use any type you want.

### **`T Get<T>()`**

This method will return a service reference or constructs a new object if it was registered as a factory.

### **`void UnloadService<T>()`**

Unloads a service so it won't be available anymore.

# Service Container API (Using string IDs)

Additionally, you can register multiple services or factories of the same type if you give them a string ID.

```csharp
void RegisterService<T>(string id) where T : IService, new();
void RegisterService<T1, T2>(string id) where T2 : T1, IService, new();
void RegisterLazyService<T>(string id) where T : IService, new();
void RegisterLazyService<T1, T2>(string id) where T2 : T1, IService, new();
void RegisterFactory<T>(string id, Func<T> classConstructor);

T Get<T>(string id);

void UnloadService<T>(string id) where T : IService, new();
```