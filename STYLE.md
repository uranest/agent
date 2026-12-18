# Style

## Shape

```ura
use "@/core"
use "@/cstd"

fn greet(name String):
    io::out($"hello, {name}\n")

fn main() i32:
    who String = "world"
    greet(who)
    return 0
```

- blank line between related groups inside a fn
- constants in a `mod`, not bare globals
- struct folder: `x.ura` + `use "./x/operators"` + `use "./x/methods"` when large

## Containers first

```ura
// good
list Array<String>
list.push("a")

// bad in app code
buf i8[] = cstd::malloc(64)
```

Raw `i8[]` / `char[]` only at the C edge (`cstd::`), then wrap in `String` / `Array`.

## Errors

```ura
spec File:
    ok(fd i32)
    err()

match open(path):
    case ok(fd):
        ...
    case err():
        io::err("open failed\n")
```

## Naming

| Kind | Style |
|---|---|
| types / specs | `PascalCase` |
| fns / vars | `snake` or short (`n`, `ok`) |
| mods | short (`io`, `os`, `cstd`) |
| packages | lowercase repo name (`core`, `cstd`) |

## Comments

Short, only when the code cannot say it. Prefer a tiny example over a paragraph.
