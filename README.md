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
    case ok(db): db.exec("create table t(x integer)")
    case fail(e): io::err(e.chars())
```

Apps: prefer `@/db` (`Db::create(Driver::SQLITE)`).

## When to use which

| Package | Use when |
|---|---|
| `@/db` | app code, one API for drivers |
| `@/sqlite` | you need sqlite-only details |

## See also

- [uranest/db](https://github.com/uranest/db)
