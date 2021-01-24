# IDataService

This service provides a centralized storage of objects. Can be used to store and retrieve easily objects using string identifiers.

You can also store list of objects of the same type and retrieve all the objects at once.

```csharp
void Set<T>(T obj, string id, bool overwrite = true);
T Get<T>(string id);
void Unset<T>(string id);
IEnumerable<Type> GetTypes();

event DataServiceListEvent OnListAdd;
event DataServiceListEvent OnListRemove;

void ListAdd<T>(T obj, string id);
List<T> ListGet<T>(string id);
void ListRemove<T>(T obj, string id);
IEnumerable<Type> ListGetTypes();
```

### Extensions

```csharp
void Set<T>(T obj, bool overwrite = true);
T Get<T>();
void Unset<T>();

void ListAdd<T>(T obj);
List<T> ListGet<T>();
void ListRemove<T>(T obj);
```

---

##### `GetTypes()`

Get all the object types stored in the service.

##### `ListGetTypes()`

Get all the list object types stored in the service.