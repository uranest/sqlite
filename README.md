<p align="center">
  <img src="https://raw.githubusercontent.com/uranest/core/main/assets/logo.png" width="110" alt="Ura">
</p>

<h1 align="center">sqlite</h1>

<p align="center">
  libsqlite3 for <a href="https://github.com/uranest/ura">ura</a>.<br>
  App code should use <a href="https://github.com/uranest/db"><code>@/db</code></a>; this package is the driver.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/version-0.0.1-2F74E8" alt="version 0.0.1">
  <img src="https://img.shields.io/badge/links-sqlite3-555" alt="links sqlite3">
</p>

---

## Use

```ura
use "@/core"
use "@/sqlite"

fn main() i32:
    db Sqlite = match Sqlite::open(":memory:"):
                case fail(why):
                    io::fatal(why)
                    return 1
                case ok(got): got

    match db.exec("create table t(id integer, name text)"):
        case fail(why):
            io::err(why.chars())
            return 1
        case pending():
            return 1

    match db.query("select id, name from t"):
        case fail(why):
            io::err(why.chars())
            return 1
        case pending():
            return 1
        case ok(rows):
            for row in rows:
                io::out($"{row[0]} {row[1]}\n")

    match db.close():
        case fail(why):
            io::err(why.chars())
            return 1
        case pending():
            return 1
    return 0
```

A dropped `Sqlite` closes itself. `close()` is still there when you want the status. Calls on one `Sqlite` wait on a `Mutex`, so several HTTP workers can share it.

A `:memory:` database keeps queries on the writer. File databases still open WAL readers.

## API

| Call | Result |
|---|---|
| `Sqlite::User::new(name, role, password)` | same user shape as the other databases |
| `Sqlite::open(path)` | `Promise<Sqlite>` |
| `db.addUser(user)` | `Status`; SQLite has no users, so this returns that reason |
| `db.exec(sql)` | `Status` |
| `db.execParams(sql, args)` | `Status`; `?` placeholders |
| `db.query(sql)` | `Promise<Sqlite::Rows>` |
| `db.queryParams(sql, args)` | `Promise<Sqlite::Rows>`; `?` placeholders |
| `db.changes()` | `i32` |
| `db.execParamsId(sql, args)` | `Promise<i32>` last insert row id |
| `db.close()` | `Status` |

## Files

```
_.ura
missing.ura
row/_.ura
user/_.ura
bindings/_.ura
conn/_.ura
conn/open.ura
conn/cache.ura
conn/run.ura
conn/user.ura
```

If the library is missing, `Sqlite::open` fails with a clear reason.

## Native library

```
make          # install libsqlite3 if it is missing, any OS and arch
make check    # report os, arch, and whether the library is present
```

`ura install` installs the Ura package. The C library is installed by `make` in that package folder. If the C library is missing, the package prints the full folder path and the command to copy: `make -C` followed by that path.

`make` writes the shared library into `./native`. Point `URA_LIBC` at that folder when it is not on the system path.

## Used by

This library stays in [uranest](https://github.com/uranest). These apps use it:

- [Atelier](https://github.com/mohammedhrima/ura-booking) — Open studios, held sessions, and notes.

## Ura

- Compiler: [uranest/ura](https://github.com/uranest/ura)
- Site: [uranest.github.io/website](https://uranest.github.io/website)
- Repos: [github.com/uranest](https://github.com/uranest)
