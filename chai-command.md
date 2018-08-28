Custom Command Support For ChaiScript

This mod add the custom command ability to chaiscript.
Due to technical limitations, we actually simulate the custom command, so they:
1. Cannot be list in `help` command's output in Server side.
2. The format is limited (ex. player selector has to be the first element, or you have to parse it by
Basic Usage
```typescript
defcmd()
```