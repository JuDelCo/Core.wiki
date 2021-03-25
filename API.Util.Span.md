# Span

```csharp
float seconds;
int milliseconds;
long microseconds;
```

# Span (Static)

```csharp
Span zero;
Span Now();
Span Seconds(float amount);
Span Milliseconds(int amount);
Span Microseconds(long amount);
```

---

##### `Now()`

Will generate a new Span struct with the current system UTC time.