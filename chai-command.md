Custom Command Support For ChaiScript

This mod add the custom command ability to chaiscript.
Due to technical limitations, we actually simulate the custom command, so they:
1. Cannot be list in `help` command's output in server side. (works on client side, even works well with the autocomplete feature!)
2. The format is limited (ex. player selector has to be the first element, or you have to parse it by yourself).
3. Many undocumented issues

Basic Usage
```typescript
defcmd("hello", "Say hello!", 0, 1, fun(CommandOrigin orig, string in) {
  if (orig.isPlayer()) {
    return "Hello " + orig.getPlayer().getNameTag() + "!";
  } else {
    return "Hello admin!"
  }
}).add(CommandOverload());
```

More examples
```typescript
def eat(string src) {
  auto r := range(src);
  auto ret = "";
  while (!r.empty() && r.front() == ' ') {
    r.pop_front();
  }
  while (!r.empty() && r.front() != ' ') {
    ret += r.front().to_string();
    r.pop_front();
  }
  if (!r.empty()) { r.pop_front(); }
  return [ret, r.join("")];
}
{
  auto banOverload = CommandOverload();
  banOverload.add(Param_target("target", false));
  banOverload.add(Param_message("reason", true));
  defcmd2("ban", "Ban player for some reason", 0, 1, fun(CommandOrigin orig, PlayerList list, string in) {
    if (list.size() == 0) {
      return "No players selected";
    }
    auto buffer = ""
    for (item : list) {
      blacklist_add.bind(1, item.getUUID());
      blacklist_add.bind(2, in);
      blacklist_add.step();
      blacklist_add.reset();
      blacklist_add.clear();
      addToBlacklist(item.getUUID(), in);
      buffer += "Banned ${item.getNameTag()}\n";
    }
    buffer.rtrim();
    return buffer;
  }).add(banOverload);
}
{
  auto banOverload = CommandOverload();
  banOverload.add(Param_string("uuid", false));
  banOverload.add(Param_message("reason", true));
  defcmd("banuuid", "Ban player for some reason (by UUID)", 0, 1, fun(CommandOrigin orig, string in) {
    auto spd = in.eat();
    auto uuid = UUID(spd[0])
    blacklist_add.bind(1, uuid);
    blacklist_add.bind(2, spd[1]);
    blacklist_add.step();
    blacklist_add.reset();
    blacklist_add.clear();
    addToBlacklist(uuid, spd[1]);
    return "Banned UUID '${uuid}'"
  }).add(banOverload);
}
```