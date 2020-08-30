# ILogService

```csharp
event LogServiceEvent OnDebugMessage;
event LogServiceEvent OnInfoMessage;
event LogServiceEvent OnNoticeMessage;
event LogServiceEvent OnWarningMessage;
event LogServiceEvent OnErrorMessage;
event LogGeneralServiceEvent OnAnyMessage;

void SetLogLevel(LogLevel logLevel);

void Debug(string message, params object[] args);
void Info(string message, params object[] args);
void Notice(string message, params object[] args);
void Warning(string message, params object[] args);
void Error(string message, params object[] args);
```
> _Refs: [[IPromise|API.Util.Promises]], [[ILinkHandler|Usage.LinkHandlers]]_

##### `SetLogLevel(LogLevel logLevel)`

Sets the minimum log level to prevent debug messages (for example) to be processed in production environments.

The log level order is:

* Debug
* Info
* Notice
* Warning
* Error