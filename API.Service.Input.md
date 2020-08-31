# IInputService

This service provides a high level and a low level input API.

```csharp
event InputServiceGamepadStatusEvent OnGamepadConnected;
event InputServiceGamepadStatusEvent OnGamepadDisconnected;

IEnumerable<IInputPlayer> Players;
IMouseController Mouse;
IKeyboardController Keyboard;
IEnumerable<IGamepadController> Gamepads;
IEnumerable<IGamepadController> CustomControllers;

IInputPlayer AddPlayer(string playerId);
void RemovePlayer(IInputPlayer player);

void AddCustomController(IGamepadController controller);
void RemoveCustomController(IGamepadController controller);

bool IsAnyPressed();
```

### IInputPlayer

```csharp
string Id;
IEnumerable<IInputAction> Actions;
IEnumerable<IController> Controllers;

IInputAction AddAction(string actionId);
void RemoveAction(IInputAction action);
void BindController(IController controller);
void UnbindController(IController controller);
```

### IInputAction

```csharp
event InputServiceActionEvent OnPressed;
event InputServiceActionEvent OnHeld;
event InputServiceActionEvent OnReleased;

string Id;
IInputPlayer Player;
bool Enabled;
IEnumerable<MouseButton> MouseButtonBindings;
IEnumerable<KeyboardKey> KeyboardKeyBindings;
IEnumerable<GamepadButton> GamepadButtonBindings;
IEnumerable<GamepadAxis> GamepadAxisBindings;

void SetEnabled(bool enabled);
void ResetBindings();

void AddBinding(MouseButton button);
void AddBinding(KeyboardKey key);
void AddBinding(GamepadButton button);
void RemoveBinding(MouseButton button);
void RemoveBinding(KeyboardKey key);
void RemoveBinding(GamepadButton button);
bool IsPressed();
bool IsHeld();
bool IsReleased();

void AddBinding(GamepadAxis axis);
void RemoveBinding(GamepadAxis axis);
float GetAxisValue();
void GetAxisRawValue(out float axisX, out float axisY);
```

### IController

```csharp
string Id;
```

### IKeyboardController : IController

```csharp
bool IsAnyKeyPressed();
bool IsKeyPressed(KeyboardKey key);
bool IsKeyHeld(KeyboardKey key);
bool IsKeyReleased(KeyboardKey key);

KeyboardKey FirstPressedKey();
string GetInputString();
```

### IMouseController : IController

```csharp
bool IsAnyButtonPressed();
bool IsButtonPressed(MouseButton button);
bool IsButtonHeld(MouseButton button);
bool IsButtonReleased(MouseButton button);

MouseButton FirstPressedButton();
void GetPosition(out int mouseX, out int mouseY);
void GetPositionDelta(out int mouseX, out int mouseY);
float GetWheelDelta();

void SetLockMode(MouseLockMode mode);
void SetCursorVisible(bool visible);
```

### IGamepadController : IController

```csharp
bool Enabled;
float Deadzone;

void SetDeadzone(float deadzone);
bool IsAnyButtonPressed();
bool IsButtonPressed(GamepadButton button);
bool IsButtonPressed(GamepadButtonRaw button);
bool IsButtonHeld(GamepadButton button);
bool IsButtonHeld(GamepadButtonRaw button);
bool IsButtonReleased(GamepadButton button);
bool IsButtonReleased(GamepadButtonRaw button);

GamepadButton FirstPressedButton();
bool IsAnyAxisPressed();
float GetAxis(GamepadAxis axis);
float GetAxis(GamepadAxisRaw axis);
void GetAxisRaw(GamepadAxis axis, out float axisX, out float axisY);
GamepadAxis FirstPressedAxis();
```

### CustomController : IGamepadController

Abstract class, you can implement it to create custom virtual controllers.