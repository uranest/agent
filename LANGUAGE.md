# Language

Indentation scopes (Python-like). Static types. LLVM backend.

## Types

```ura
a i32 = 1
b u64 = 2
c f64 = 3.0
d bool = True
e char = 'a'
f unic = '🌊'
g String = "hi"
h Array<i32>
```

- Implicit convert: **lossless int widen only**. Else `as`.
- `as` is **not** an operator.
- One `&` only. `&&T` is an error.

## Functions / control

```ura
fn add(a i32, b i32) i32:
    return a + b

if x > 0:
    io::out("pos\n")
elif x < 0:
    io::out("neg\n")
else:
    io::out("zero\n")

while i < n:
    i += 1

for item in list:
    io::out($"{item}\n")
```

## Errors = `spec`

No try/catch, no Result/Option/`?`. Each fn picks its own tagged union:

```ura
spec Age:
    ok(value i32)
    empty()

fn parse() Age:
    return Age::ok(5)

fn main() i32:
    match parse():
        case ok(v):
            io::out($"{v}\n")
        case empty():
    return 0
```

## Ownership

```ura
operator clean(h &Heap):
    h.release()

clean(x)          // clean one value + clear
```

Word is **`clean`**, never `drop`.

## Structs / methods / from

```ura
struct Point:
    x i32
    y i32

    fn len(self) i32:
        return self.x + self.y

struct Dog from Animal:
    fn bark(self):
        io::out("woof\n")
```

Inheritance is compile-time paste (`from`). No vtables.

## Modules / packages

```ura
use "@/core"
use "@/cstd"
use "./local"

mod config:
    WIDTH i32 = 80
```

Constants live in a `mod`.

## Format strings

```ura
io::out($"x = {x}, name = {name}\n")
```

Built-ins print via the compiler; structs need `operator $` or print attributes.

## Macros

```ura
@if os == "linux":
    // kept
@elif os == "windows":
    // windows
@else:
    // other
```

`os` is `linux` | `macos` | `windows`. Also `arch`, `has("lib")`.
