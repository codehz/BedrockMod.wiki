Sqlite3 Support For ChaiScript

```typescript
void Sqlite3.exec(string sql);
Sqlite3Stmt Sqlite3.prepare(string sql);

void Sqlite3Stmt.step();
void Sqlite3Stmt.reset();
void Sqlite3Stmt.clear(); // Clear bindings
any Sqlite3Stmt.get(int col);
void Sqlite3Stmt.bind(int idx, any value); // support int/int64/float/double/string/UUID
void Sqlite3Stmt.bind(string name, any value);

Sqlite3 ProfileDB; // /<profile>.db
Sqlite3 WorldDB; // /worlds/<world>/chai.db
Sqlite3 MemDB; // ::memory::
```