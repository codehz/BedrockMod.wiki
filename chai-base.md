Basic ChaiScript Mod(For preload type)
Exported symbol(chaiscript)
```typescript
Item getItem(short id); // Get Item From ID
Item findItem(string name); // Get Item From Name
Item.getId(); // Get Item Id From Item
BlockPos getDefaultSpawn();
void setDefaultSpawn(BlockPos pos);
UUID(string src);
string UUID.to_string();
Vec3(float x, float y, float z);
Vec3(BlockPos pos);
Vec3(Vec3 src);
float Vec3.x;
float Vec3.y;
float Vec3.z;
BlockPos(int x, int y, int z)
BlockPos(Vec3 vec);
BlockPos(BlockPos pos);
int BlockPos.x;
int BlockPos.y;
int BlockPos.z;
void setWhitelistFilter(fun(UUID) -> bool); // Set whitelist filter(UNIQUE)
void Player.sendPacket(Packet);
Vec3 Player.getPos();
int Player.getDim();
BlockPos Player.getSpawnPos();
void Entity.teleport(Vec3 pos, [int dim, [Vec3 center]]);
string Entity.getDebugText();
string Entity.getNameTag();
int Entity.getPermissionLevel();
void onPlayerAdded(fun(Player));
void onPlayerJoined(fun(Player));
void onPlayerLeft(fun(Player));
Player getPlayer(UUID uuid); // Get Player From UUID (only online)
void forEachPlayer(fun(Player));
string ItemInstance.getName();
string ItemInstance.getCustomName();
string ItemInstance.isNull();
string ItemInstance.getId();
void onPlayerDestroy(fun(Player,BlockPos) -> bool); // Set PlayerDestory hook (UNIQUE)
void onPlayerUseItem(fun(Player,ItemInstance,BlockPos) -> bool);
void onEnitityExplode(fun(Entity,Vec3 center,float range) -> bool);
void onPlayerInteract(fun(Player,Entity,Vec3) -> bool);
void onPlayerAttack(fun(Player,Entity) -> bool);
void onCheckAbility(fun(Player,string ability) -> bool);
```