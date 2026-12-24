# AGENTS — read before writing Ura

Inside the project, copy these guides with `ura init --agent`, then `ura install`. [LANGUAGE.md](LANGUAGE.md) is the current feature list.

1. Language hard rules → [LANGUAGE.md](LANGUAGE.md)
2. Packages and where repos live → [PACKAGES.md](PACKAGES.md) (`use "@/core"`)
3. Build → [CLI.md](CLI.md)
4. Style → [STYLE.md](STYLE.md)

## Repos

Reusable libraries stay in [uranest](https://github.com/uranest).
Apps, games, demos, and other projects live on [mohammedhrima](https://github.com/mohammedhrima). Open that profile to see a library in use.

## Do

```ura
use "@/core"

fn main() i32:
    io::out($"hi\n")
    return 0
```

- `String` / `Array<T>` / `Map` / `Set` for data
- errors as `spec` + `match`; core I/O uses `Promise` / `Maybe` / `Status`
- a failed library open binds with `match`: the fail arm calls `io::fatal(why)` and returns, and `case ok(got): got` keeps the value
- keep every `match` at the same level as its caller
- libraries start with the group verb: namespace calls, `Type::new`, `Type::open`, or facade `Type::new(backend)` then `open`
- `clean`
- one `&` only
- camelCase names; PascalCase types
- apps call `@/core`; reach for `cstd` only when core has no wrapper

## Don't

| Avoid | Use instead |
|---|---|
| bare `proto printf` in app/core | `io::out` / core wrappers |
| `try` / `catch` / `Result` / `?` | `spec`, `Maybe`, `Promise` |
| nested `match` inside a `case` | bind the value, then match the next call |
| `T[]` + malloc/free in app code | `Array<T>` / `Heap` |
| `&&T` | one `&T` |
| `.len` on `T[]` | container `.size` |
| `cstd::` in apps when core already wraps the call | `File`, `env::get`, `io::out`, … |
| invent libc wrappers in every package | depend on `uranest/cstd` from libraries |
| snake_case Ura names | camelCase (`isEmpty`, `chunkBytes`) |
| a new library start verb | the group start in [STYLE.md](STYLE.md) |

## Compile check

```
ura main.ura
./main
```

Unknown flag → `ura -help` or `ura --help` (lists `-san` / `--san`, `-O*`, `-o` / `--o`, `-live`, `-ll`, …).
