Add one.codehz.bedrockserver.chat interface in dbus
```
Signal(string) log
Method() log(string, string)
```

Exported Symbol(ChaiScript)
```typescript
void dbus_chat_start(fun(string)); // Called when dbus log method called
void dbus_chat_log(string sender, string message); // Emit the chat log
```