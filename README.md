# sqlite

Thin libsqlite3 bindings for Ura. Apps usually want `@/db` instead.

```
  @/db          ← prefer this in apps
    │
    ▼
  @/sqlite      ← this package
    │
    ▼
  libsqlite3
```

## Install

```
ura install sqlite
```

Needs `libsqlite3` on the system (`apt install libsqlite3-dev` / `brew install sqlite`).

## Open a file

```ura
use "@/sqlite"

match Sqlite::open("app.db"):
