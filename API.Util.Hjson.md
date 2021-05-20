## HjsonValue (static methods)

```csharp
JsonValue Load(string path);
JsonValue Load(string path, HjsonOptions options);
JsonValue Load(Stream stream);
JsonValue Load(Stream stream, HjsonOptions options);
JsonValue Load(TextReader textReader, IJsonReader jsonReader = null);
JsonValue Load(TextReader textReader, HjsonOptions options, IJsonReader jsonReader = null);
JsonValue Parse(string hjsonString);
JsonValue Parse(string hjsonString, HjsonOptions options);
void Save(JsonValue json, string path, HjsonOptions options = null);
void Save(JsonValue json, Stream stream, HjsonOptions options = null);
void Save(JsonValue json, TextWriter textWriter, HjsonOptions options = null);
```

## JsonValue (static methods)

```csharp
string Eol;

JsonValue FromObject(object value);
JsonValue Load(string path);
JsonValue Load(Stream stream);
JsonValue Load(TextReader textReader, IJsonReader jsonReader = null);
JsonValue Parse(string jsonString);
```

## JsonValue : IEnumerable

```csharp
int Count;
JsonType JsonType;

JsonValue this[int index];
JsonValue this[string key];

bool ContainsKey(string key);
void Save(string path, Stringify format = Stringify.Plain);
void Save(Stream stream, Stringify format = Stringify.Plain);
void Save(TextWriter textWriter, Stringify format = Stringify.Plain);
object ToValue();
string ToString(HjsonOptions options);
string ToString(Stringify format);
string ToString();
```

## JsonValue (implicit operators)

```csharp
JsonValue(bool value);
JsonValue(byte value);
JsonValue(char value);
JsonValue(decimal value);
JsonValue(double value);
JsonValue(float value);
JsonValue(int value);
JsonValue(long value);
JsonValue(short value);
JsonValue(string value);

bool(JsonValue value);
byte(JsonValue value);
char(JsonValue value);
decimal(JsonValue value);
double(JsonValue value);
float(JsonValue value);
int(JsonValue value);
long(JsonValue value);
short(JsonValue value);
string(JsonValue value);
```
