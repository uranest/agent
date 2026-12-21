# Language

Indentation scopes (Python-like). Static types. LLVM backend.

## Types

```ura
n i32 = 3
many i32 = 100 000 000
ok bool = True
ch char = 'U'
wave unic = '🌊'
x f64 = 1.5
s String = "hi"
xs Array<i32>
raw i32[] = [4, 5, 6]
```

Built in: `i1`–`i256`, `u8`–`u256`, `f16`–`f128`, `bool`, `char`, `unic`, `void`. `_` or a thousands space may sit between digits. `String`, `Array`, `Map`, `Set`, `Maybe`, `Range` come from core. Integer edges are `max::i32Type` and `min::i32Type` (same shape for the other widths).

- Implicit convert: **lossless int widen only**. Else `as`.
- `as` is **not** an operator.
- One `&` only. `&&T` is an error.
- `sizeof(T)` and `typeof(x)` exist. Pack uses `typeof`.

## Variables and casts

```ura
n i32 = 7
x f64 = n as f64
n += 1
```

Declare with a type, then a name. `+=` updates a number in place.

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

listen i32 = if port == 0: 8080 else: port

while i < n:
    i += 1

for item in list:
    io::out($"{item}\n")

for n in Range::new(1, 4):
    io::out($"{n}\n")
```

Mid-line, `if` gives a value. `assert(cond)` stops when `cond` is false. Add a message: `assert(cond, "why")`.

## Match

```ura
match n:
    case 1:
        io::out("one\n")
    case 2:
        io::out("two\n")
    default:
        io::out("other\n")

port i32 = match given:
           case some(text): text.to<i32>()
           case none(): 8080
```

Keep every `match` at the same level as its caller. Bind the value, then match the next call. A `match` inside `while`, `for`, or `if` is fine.

```ura
file File = match File::open(path):
            case fail(e):   return Promise::fail(e)
            case pending(): return Promise::pending()
            case ok(got):   got
```

## Errors = `spec`

No try/catch, no Result/Option/`?`. Each fn picks its own tagged union:

```ura
spec Age:
    ok(value i32)
    empty()

fn parse() Age:
    return Age::ok(5)
```

Core also has:

- `Maybe<T>` — `some(value)` or `none()`
- `Promise<T>` — `pending()`, `ok(value)`, or `fail(text)`
- `Status` — `pending()`, `ok()`, or `fail(text)`

## Functions, more shapes

```ura
fn show(n i32):
    io::out($"{n}\n")

fn show(text String):
    io::out($"{text}\n")

fn apply(f fn(i32) i32, x i32) i32:
    return f(x)

fn join(...args) String:
    ...
```

- Same name, several parameter lists: the call picks the fit. A return type alone cannot overload.
- A function can sit inside another function.
- `fn(i32) i32` is a function type. Store it and call it.
- A call can take a trailing block as the last argument.
- `fn join(...args)` packs mixed extras as `Array<Any>`. Read `arg.type`, then cast with `arg as T`.

```ura
app.get("/hello", req &Req) Res:
    return {data: "hello", status: 200}
```

## Structs / methods / from

```ura
struct Point:
    x i32
    y i32

    fn len(self) i32:
        return self.x + self.y

    pub fn new(x i32, y i32) Point:
        return {x: x, y: y}

struct Dog from Animal:
    fn bark(self):
        io::out("woof\n")

p Point = { x: 3, y: 4 }
made Point = Point::new(2, 3)
```

The type on the left names a struct literal. No C or C++ cast. Nested fields use a second dot. `from` copies fields and methods at compile time. No vtables. `pub fn` has no `self`; call it with `Type::name`.

## Operators, copy, clean, print

```ura
operator + (a &Vec, b &Vec) Vec:
    return {x: a.x + b.x, y: a.y + b.y}

operator =(dst &Point, src &Point):
    dst.x = src.x
    dst.y = src.y

operator clean(note &Note):
    io::out($"clean {note.n}\n")

operator $(p &Point) String:
    return $"({p.x}, {p.y})"

clean(x)
```

Word is **`clean`**, never `drop`. `b = a` copies through `operator =`. Structs print inside `{p}` with `operator $`.

## Templates, alias, enum

```ura
template<T>:
    struct Box:
        value T

type Opt = Maybe<i32>

enum Color:
    red
    green
    blue

c Color = Color::green
b Box<i32>
```

## Modules / packages / C

```ura
use "@/core"
use "./local"

mod ui:
    WIDTH i32 = 80

link "m"

proto puts(text i8[]) i32
```

Constants live in a `mod`. Call them with `mod::name`. `link` names a C library. `proto` declares a C function with no body. Apps should not write bare `proto` when core or cstd already wraps the call.

## Format strings

```ura
io::out($"x = {x}, name = {name}\n")
```

`$\"...\"` drops values into text. `{name}` reads a variable.

## Memory

```ura
fn bump(u &User, add i32):
    u.score += add

bump(&u, 2)

pool Heap = Heap::arena(4096)
@heap pool:
hot Array<i32>
hot.push(1)
@end
```

`&T` borrows. Values own. `Heap::arena` is a bump allocator. `@heap` stamps new `Array` / `String` onto that heap until `@end`.

## Jobs

```ura
workers Pool = Pool::thread(2)
@run workers:
io::out("job\n")
@end
workers.wait()

kids Pool = Pool::process(2)
@run kids:
io::out("child\n")
@end
kids.wait()
```

## Macros

```ura
@if os == "linux":
    // kept
@elif os == "windows":
    // windows
@else:
    // other
@end
```

`os` is `linux` | `macos` | `windows`. Also `arch`, `has("lib")`.
