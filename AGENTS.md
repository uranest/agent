# AGENTS — read before writing Ura

1. Language hard rules → [LANGUAGE.md](LANGUAGE.md)
2. Packages → [PACKAGES.md](PACKAGES.md) (`use "@/cstd"`, `use "@/core"`)
3. Build → [CLI.md](CLI.md)
4. Style → [STYLE.md](STYLE.md)

## Do

```ura
use "@/core"
use "@/cstd"

fn main() i32:
    io::out($"hi\n")
    cstd::dprintf(1, "raw\n")
    return 0
```

- `String` / `Array<T>` for data
- errors as `spec` + `match`
- `clean` (not drop)
- one `&` only
- C only through `cstd::`

## Don't

| Avoid | Use instead |
|---|---|
| bare `proto printf` in app/core | `cstd::` |
| `try` / `catch` / `Result` / `?` | `spec` |
| `T[]` + malloc/free in app code | `Array<T>` / `Heap` |
| `&&T` | one `&T` |
| `.len` on `T[]` | container `.size` |
| invent libc wrappers in every package | depend on `uranest/cstd` |

## Compile check

```
ura main.ura
./main
```

Unknown flag → `ura -help` (lists `-san`, `-O*`, `-ll`, …).
