### Important

Add first `using Ju.Extensions;` so you can use these extension methods.

# String Extensions

```csharp
GetSimpleHash();
GetDeterministicHashCode();
```

# Bool Extension

```csharp
int ToInt();
uint ToUInt();
```

# ICollection Extension

```csharp
void RemoveIf<TSource>(Func<TSource, bool> condition);
```

# IEnumerable Extensions

```csharp
bool All<TSource>(Func<TSource, bool> predicate);
bool Any<TSource>(Func<TSource, bool> predicate);
IEnumerable<TResult> Cast<TResult>();
IEnumerable<TSource> Concatenate<TSource>(params IEnumerable<TSource>[] others);
bool Contains<TSource>(TSource value);
int Count<TSource>();
TSource ElementAt<TSource>(int index);
IEnumerable<TSource> Filter<TSource>(Func<TSource, bool> predicate);
TSource Find<TSource>(Func<TSource, bool> predicate);
TSource Find<TSource>(TSource defaultValue, Func<TSource, bool> predicate);
TSource FindUnique<TSource>(Func<TSource, bool> predicate);
TSource FindUnique<TSource>(TSource defaultValue, Func<TSource, bool> predicate);
TSource First<TSource>();
IEnumerable<TResult> Flatten<TSource, TResult>(Func<TSource, IEnumerable<TResult>> selector);
void ForEach<TSource>(Action<TSource> action);
void ForEach<TSource>(Func<TSource, bool> action);
void ForEachReverse<TSource>(Action<TSource> action);
void ForEachReverse<TSource>(Func<TSource, bool> action);
bool IsNullOrEmpty<TSource>();
TSource Last<TSource>();
IEnumerable<TResult> Map<TSource, TResult>(Func<TSource, TResult> selector);
IEnumerable<TSource> OrderBy<TSource, TKey>(Func<TSource, TKey> keySelector);
TSource Reduce<TSource>(Func<TSource, TSource, TSource> function);
TResult Reduce<TSource, TResult>(TResult startValue, Func<TResult, TSource, TResult> function);
IEnumerable<TSource> Reverse<TSource>();
bool Some<TSource>(Func<TSource, bool> predicate);
TSource[] ToArray<TSource>();
IEnumerable<TSource> ToEnumerable<TSource>();
List<TSource> ToList<TSource>();
```