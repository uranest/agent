# Style

## Shape

```ura
use "@/core"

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

## Loops

```ura
for i in Range::new(0, items.size):
    io::out($"{items[i]}\n")

for item in items:
    io::out($"{item}\n")
```

Use `Range::new` for a counted index. Use `for item in list` when the index is unused. Keep `while` for a condition that is not a fixed count.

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
file File = match File::open(path):
            case fail(e):   return Promise::fail(e)
            case pending(): return Promise::pending()
            case ok(got):   got

match file.readfull():
    case fail(e):
        io::err(e.chars())
    case pending():
    case ok(text):
        io::out(text.chars())
```

Bind the value from the match, then match the next call. Do not nest a `match` inside a `case`.

## Naming

| Kind | Style |
|---|---|
| types / specs | `PascalCase` |
| fns / vars / methods / fields | camelCase (`isEmpty`, `chunkBytes`) |
| mods | short (`io`, `os`, `cstd`) |
| packages | lowercase repo name (`core`, `cstd`) |

Keep snake_case only for names that already exist in C and the OS headers they wrap: `cstd::pthread_mutex_lock`, `cstd::O_RDONLY`.

## Comments

Short, only when the code cannot say it. Prefer a tiny example over a paragraph.
