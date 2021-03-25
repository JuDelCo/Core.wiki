# SimpleFSM

Extremely simplified finite state machine.

```csharp
void AddState(Func<bool> condition, Action action);
void Tick();
```

# Example

```csharp
var fsm = new SimpleFSM();

fsm.AddState(ConditionMethod, () =>
{
	// State logic
});

fsm.AddState(() => true, () =>
{
	// State logic
	//     As the condition always return true,
	//     this can be used as a fallback state if the first one doesn't meet the condition)
});

// Don't forget to tick the FSM
fsm.Tick();
```
