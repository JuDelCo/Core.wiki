**_Namespace_**: `Ju.Util`

# ObjectPool < T >

A very simple but functional object pool. It will instantiate a new object if there is none cached.

```csharp
T Get();
void Push(T obj);
```
