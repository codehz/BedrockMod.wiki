Modding Support Library:
exported symbol(C++):
```c++
void kickPlayer(ServerPlayer *player); // For kick player
void onPlayerAdded(std::function<void(ServerPlayer &player)> callback) // Register Handler For Player Added Event (Warning: Only uuid is available)
void onPlayerJoined(std::function<void(ServerPlayer &player)> callback) // Register Handler For Player Joined Event (Player Name has been available)
void onPlayerLeft(std::function<void(ServerPlayer &player)> callback) // Register Handler For Player Left Event
ServerPlayer *findPlayer(NetworkIdentifier const &nid, unsigned char subIndex) // Find Player By NetworkIdentifier and subIndex
```
