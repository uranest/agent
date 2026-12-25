# Language

Indentation scopes (Python-like). Static types. LLVM backend.

## Indent and comments

```ura
fn main():
    ready bool = True
    if ready:  // colon opens the block
        io::out("open\n")
    else:
        io::out("closed\n")
    /* comments drop out before parse */
```

A colon, then an indented body. Four spaces is the usual step. A one-statement body may sit on the colon line. `if`, `while`, `for`, `match`, `fn`, `struct`, `spec`, `enum`, and `mod` all use this shape.

`//` runs to the end of the line. `/* ... */` can span lines. The compiler drops both before parse.

## Script

```ura
use "@/core"

city String = "Osaka"
io::out($"script: {city}\n")
```

A file with no `fn main` is a script. Top-level lines run in order. Globals stay until the script ends; `operator clean` still runs then. `fn main` is the usual start when the program takes arguments or returns a status.

## ura::

```ura
io::out($"{ura::filename} {ura::function} {ura::line}\n")
io::out($"argc {ura::argc}\n")
```

| Name | Use |
|---|---|
| `ura::filename` | source file name |
| `ura::line` | current line |
| `ura::function` | current function |
| `ura::argc` | process argument count |
| `ura::argv` | process arguments |

`os::argc` and `os::argv` in core wrap the same argument list.

## Types

```ura
n i32 = 3
many i32 = 100 000 000
packed i64 = 100
              200
              300
ok bool = True
ch char = 'U'
wave unic = '🌊'
x f64 = 1.5
s String = "hi"
xs Array<i32>
raw i32[] = [4, 5, 6]
line String = "types "
              "and values"
```

Built in: `i1`–`i256`, `u8`–`u256`, `f16` `f32` `f64` `f80` `f128`, `bool`, `char`, `unic`, `void`. `True` and `False` are the bool values. A `char` is one byte. `unic` holds a Unicode scalar.

`_` or a thousands space may sit between digits: `1_000` and `1 000` are 1000. Digits on a later line join the number. A later line that starts with a quote joins the string.

`String`, `Array`, `Map`, `Set`, `Maybe`, `Range` come from core. Integer edges are `max::i32Type` and `min::i32Type` (same shape for the other widths).

A number literal takes the type of its target when it fits. A value that does not fit is an error until you cast with `as`.

## Variables and casts

```ura
n i32 = 7
x f64 = n as f64
n += 1
```

Declare with a type, then a name. `n = 11` reassigns. A name used before it is declared is an error. A local in a block is gone after that block. A file-level global stays until the program ends.

`+=` updates a number in place.

- Implicit convert: **lossless int widen only**. Else `as`.
- `as` is **not** an operator. A narrowing cast can wrap.

## Logic

```ura
if ready and not closed:
    io::out("and\n")
if ready or closed:
    io::out("or\n")
if ready is True:
    io::out("is\n")
```

`and`, `or`, and `not` combine bools. `is` is the same test as `==`. `&&`, `||`, and `!` also work. A comparison such as `n == 0` already gives a bool. `if` wants a bool.

## Bits

```ura
n i32 = 12
n & 10
n | 10
n ^ 10
n << 1
n >> 1
~n
```

`& | ^ << >>` and `~` work on integers. Compound forms are `&= |= ^= <<= >>=`. Bitwise operators reject float operands. A struct can overload the same symbols.

## sizeof and typeof

```ura
io::out($"sizeof i32 {sizeof(i32)}\n")
io::out($"typeof n {typeof(n)}\n")
```

`sizeof` gives the byte size of a type or a value. `typeof` gives the type name as text. Both work without parentheses: `sizeof i32` and `typeof n`. Inside a template, `sizeof(T)` is the instance size. Pack uses `typeof`.

## Format `$`

```ura
io::out($"{user} {code} {ms}ms\n")
io::out($"{n} {many} {packed} {edge} {ok} {ch} {x} {y} "
        "{half} {widef} {ext as f64} {line}\n")
io::out($"{n} {ages.size()} {ages.contains("ada")}\n")
```

`$"..."` drops values into text. `{name}` reads a variable. A later line that starts with a quote joins the format string.

`{...}` may hold an expression: `{ext as f64}`, `{ages.size()}`, `{ages.contains("ada")}`. Quotes inside those braces are nested interpolation.

`\{` and `\}` write a literal brace. A struct inside `{}` uses `operator $` when the struct defines it. Empty text in an expression is `String::new("")`.

## operator `$`

```ura
operator $(p &Point) String:
    return $"({p.x}, {p.y})"

p Point = { x: 2, y: 7 }
io::out($"hit {p}\n")
```

The operator takes `&Struct` and returns `String`. A struct with no `operator $` prints its fields.

## Raw arrays

```ura
xs i32[] = [4, 5, 6]
io::out($"{xs[1]}\n")
```

`T[]` is a raw C array. A string literal can fill `i8[]`. Indexing writes a slot. There is no size field on `T[]`. Prefer `Array<T>` in new code.

## if / elif / else

```ura
if port == 0:
    io::out("default port\n")
elif port == 8080:
    io::out("already set\n")
else:
    io::out("custom port\n")

band String = if score >= 90: "high" elif score >= 60: "mid" else: "low"
```

Mid-line, `if` gives a value. A value `if` needs an `else`. `elif` chains more tests. Keep a value `if` on one line: a newline before `elif` is a syntax error.

## while

```ura
while n < 3:
    io::out($"{n}\n")
    n += 1
```

`while True` with `break` is an open loop. `continue` skips to the next test.

## for and operator in

```ura
for n in Range::new(1, 4):
    io::out($"{n}\n")

for name in names:
    io::out($"{name}\n")
```

`for` walks a `Range`, an `Array`, or a struct with `operator in`. `Range::new(1, 4)` is 1 inclusive, 4 exclusive. `for name in names` copies each Array item into `name`. Change items through an index when you need to write.

`operator in` takes the collection, a ref to the index, and a ref to the item, and returns `bool`.

## break and continue

```ura
while True:
    i += 1
    if i == 2:
        continue
    io::out($"{i}\n")
    if i == 3:
        break
```

`break` leaves the nearest loop. `continue` skips the rest of that turn. `break` inside `match` leaves the match, not the enclosing loop. `continue` always talks to the loop.

## Match

```ura
match n:
    case 1:
        io::out("one\n")
    case 2:
        io::out("two\n")
    default:
        io::out("other\n")

text String = given ? "8080"
port i32 = text.to<i32>()
```

Keep every `match` at the same level as its caller. Bind the value, then match the next call. A `match` inside `while`, `for`, or `if` is fine.

```ura
file File = match File::open(path):
            case fail(e):   return Promise::fail(e)
            case pending(): return Promise::pending()
            case ok(got):   got
```

When `match` is the right-hand side of `=`, put every value on the same line as its `case`, align those values in one column, and align every `case` with `match`. `Maybe` matches with `case some(x)` and `case none()`. A `Maybe` fallback can also be written with `?`. `Promise` matches with `case pending()`, `case ok(value)`, and `case fail(text)`. `match` may leave a spec case out; that case does nothing.

## assert

```ura
assert(amount > 0, "amount must be positive")
assert(amount <= balance, "not enough funds")
```

`assert(cond)` stops when `cond` is false. Add a message: `assert(cond, "why")`. The condition must be a bool. The optional message must be a string. A failed assert prints the file and the line.

## fn and return

```ura
fn add(a i32, b i32) i32:
    return a + b

fn greet(name String):
    if name.size == 0:
        return
    io::out($"hello {name}\n")
```

`fn add(a i32, b i32) i32:` returns `i32`. A fn with no return type is void. A call may sit before the definition. A typed fn returns a value. A void fn can `return` with no value. `return` inside a loop or a match still leaves the function.

A parameter passed by value is a copy. Use `&T` when the callee must change the caller.

## Polymorphism

```ura
fn show(n i32):
    io::out($"{n}\n")

fn show(text String):
    io::out($"{text}\n")
```

Same name, several parameter lists: the call picks the fit. Methods overload the same way. A return type alone cannot overload.

## Nested fn

```ura
fn main():
    fn twice(n i32) i32:
        return n * 2
    io::out($"{twice(4)}\n")
```

A function can sit inside another function. A nested fn can read locals of the function around it. Nested fns do not capture a moving target after that outer call ends.

## Fn values

```ura
fn apply(f fn(i32) i32, x i32) i32:
    return f(x)

g fn(i32) i32 = square
```

`fn(i32) i32` is a function type. Store it and call it.

## Caller

```ura
app.get("/hello", req &Req) Res:
    return {data: "hello", status: 200}
```

A call can take a trailing block as the last argument. HTTP routes use the same shape: `app.get("/", req &Http::Request) Http::Response:` then the handler body. A project can write `type Req = Http::Request` and `type Res = Http::Response` and then use `req &Req` and `Res` to keep the handler short.

## Pack

```ura
fn join(...args) String:
    ...
```

`fn join(...args)` packs mixed extras as `Array<Any>`. Read `arg.type`, then cast with `arg as T`.

```ura
if arg.type == typeof(String):
    text = text + (arg as String)
elif arg.type == typeof(i32):
    n i32 = arg as i32
```

A Ura fn with a bare `...` is rejected. C `proto` still uses `...` for C variadic calls.

## Fields and literals

```ura
struct User:
    name  String
    score i32

u User
u.name = "ada"
p Point = { x: 3, y: 4 }
n i32 = dist2({ x: 8, y: 15 })
shelf Array<Book> = [
    { title: "Dune", year: 1965 },
    { title: "Neuromancer", year: 1984 }
]
```

A declared struct starts at zero. Nested fields use a second dot. The type on the left names a struct literal, including an unnamed literal inside an `Array`. Pass a literal to a fn. A missing field in a literal stays zero. No C or C++ cast. A struct needs at least one attribute. An empty struct is an error. A struct that owns a `String` needs `operator =` before `Array` push. Write that operator outside the struct.

## Unpack

```ura
fn pair() {name String, age i32}:
    return {name: "ada", age: 36}

{name, age} = pair()
```

A function can return an unnamed struct. `{name, age} = pair()` unpacks it. Unpack writes names that already exist, or declares them from the struct fields. A missing field is an error.

## Methods

```ura
struct User:
    name  String
    score i32

    fn line():
        io::out($"{self.name}: {self.score}\n")

u.line()
```

A method lives on the struct. `self` is the receiver. Inside a method, a bare field or method name is an error. Write `self.name`. A method on a `&Struct` receiver can change the original. A group of methods with no fields belongs in a `mod`, and the call is `Mod::name()`.

## Operators

```ura
operator + (a &Vec, b &Vec) Vec:
    return {x: a.x + b.x, y: a.y + b.y}

c Vec = a + b
```

Overloads sit outside the struct. `+=` needs its own operator. `operator []` must return an address, so an item can be read and written. `operator ==` returns bool.

| Op | Use |
|---|---|
| `+ - * / %` | arithmetic, and struct overloads |
| `== != < > <= >=` | comparisons. `is` is the same as `==` |
| `[]` `[]=` | index read and write. `[]` returns a ref |
| `=` | copy |
| `$` | format a struct as String |
| `in` | lets `for` walk a struct |
| `clean` | runs when the value leaves, or when `clean(x)` is called |

## Static pub fn

```ura
struct Point:
    x i32
    y i32

    pub fn new(x i32, y i32) Point:
        return {x: x, y: y}

p Point = Point::new(2, 3)
```

`pub fn` has no `self`. Call it with `Type::name`. `::` on an instance method is an error. A `pub fn` called with `.` is an error.

## pub values

```ura
struct Counter:
    n i32
    pub total i32 = 1

Counter::total = Counter::total + a.n + b.n
```

A `pub` field is one shared value. Read and write it with `Type::name`. Every instance sees the same `Counter::total`. `pub` may only sit inside a struct.

## from

```ura
struct Label from Box:
    title String

    fn show():
        io::out($"{self.title}: {self.area()}\n")
```

`from` copies fields and methods at compile time. No vtables. A child can override a parent method. Dropping a child cleans the child first, then the parent. A struct cannot inherit itself.

## spec

No try/catch, and no Result/Option unwrap. `?` is the spec fallback. Each fn picks its own tagged union:

```ura
spec Age:
    none()
    ok(years i32)

fn parse() Age:
    return Age::ok(5)
```

Build a case with `Age::ok(21)`. A case with data needs its values. `sizeof` a spec is the tag plus room for the biggest case. `match` reads the case. The first case is the miss for `?`.

Core also has:

- `Maybe<T>` — `some(value)` or `none()`. `Map.get` returns `Maybe<V>`.
- `Promise<T>` — `pending()`, `ok(value)`, or `fail(text)`. File::open, Json::parse, and many I/O calls return `Promise`.
- `Status` — `pending()`, `ok()`, or `fail(text)` with no ok payload.

## Maybe and Promise

```ura
given Maybe<String> = Maybe<String>::some(raw)
text String = given ? "8080"
port i32 = text.to<i32>()

p Promise<i32> = Promise<i32>::ok(7)
match p:
    case ok(n):
        io::out($"{n}\n")
    case fail(text):
        io::out(text.chars())
    case pending():
        io::out("wait\n")

name String = env::get("HOME") ? "."
found Maybe<String> = env::get("HOME") ? env::get("USERPROFILE")
home String = env::get("HOME") ? env::get("USERPROFILE") ? "."
```

`?` works on a spec. The first case is the miss. The left side is evaluated once. The right side runs only when the left side is that first case. A later case stays, including `some("")`.

- `Spec ? T` returns `T` when every later case holds one value of that type.
- `Spec ? Spec` returns the same spec.
- `a ? b ? c` is `(a ? b) ? c`.
- `?` is looser than `or` and tighter than `=`. `count ? 0 + 1` means `count ? (0 + 1)`.
- `operator ?` is not allowed.
- On `Promise`, the first case is `pending()`. `fail` is a later case, so `?` keeps it.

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
a Opt = Opt::some(5)
```

`template<T>` builds a struct or function for each type. `Box<i32>` and `Box<i8>` are different instances. Call a template fn with `twice<i32>(5)`. A template needs its type arguments.

`type Opt = Maybe<i32>` names an existing type.

An enum is a named set of variants. Match with `Enum::variant`. Auto values start at 0 and count up. An explicit value resets the counter. Variants may sit on one line, comma-separated. A variant is not an `i32` without a cast. Two enums with the same variant name are different types.

## References, copy, clean

```ura
fn bump(u &User, add i32):
    u.score += add

bump(&u, 2)

operator =(dst &Point, src &Point):
    dst.x = src.x
    dst.y = src.y

b Point = a

operator clean(note &Note):
    io::out($"clean {note.n}\n")

clean(a)
```

`&T` borrows. Values own. One `&` only. `&&T` is an error. Pass `&u` into a `&User` parameter to change the original. `p1 = &p2` rebinds the ref. `p1 = p2` copies the value.

`operator =` builds a copy. A plain struct copies field by field. A call result is moved, not copied. A struct with `operator clean` and no `operator =` cannot be copied or passed by value. Reassignment cleans the old value, then copies.

Word is **`clean`**, never `drop`. `operator clean` runs when a value leaves its scope. `clean(x)` runs it now and clears the slot. Locals clean at the end of the block, in reverse order. `return` unwinds every scope and keeps the returned local. `operator clean` takes one `&Struct`.

## Heap and @heap

```ura
a Heap = Heap::arena(64)
p i8[] = a.alloc(3)

pool Heap = Heap::arena(4096)
@heap pool:
hot Array<i32>
hot.push(1)
@end
```

`Heap::arena` is a bump allocator. `Heap::new` is a general heap. `Array` can reserve from a Heap. `@heap` stamps new `Array` / `String` onto that heap until `@end`.

## Pool and @run

```ura
t Pool = Pool::thread(4)
p Pool = Pool::process(2)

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

`Pool::thread(n)` starts n worker threads. `Pool::process(n)` forks up to n children.

`@run join` and `@run` both start a job on a named Pool. `pool.wait()` joins it. A job can read locals from the surrounding function. Those captures stay alive until `wait()`.

`@run process` forks a child for each job. `wait()` joins the children.

## Modules, use, link

```ura
mod ui:
    WIDTH i32 = 80

use "@/core"
use "./local"

link "m"
proto sqrt(x f64) f64
```

A `mod` groups constants, enums, structs, and functions. Call them with `mod::name`. A nested module is `ui::color::name()`. A member called with `.` is an error. A module may be used before it is declared in the same file.

`use` pastes another Ura file into this compile. `use "@/core"` loads a package. `use "./helper"` loads a sibling. `@/name` looks in the project `@/` links, then `~/.ura/deps`. A folder package is `name/_.ura`. A single file package is `name.ura`.

`link "m"` asks the linker for a C library.

## @if

```ura
@if os == "linux":
    io::out("linux\n")
@elif os == "macos":
    io::out("macos\n")
@elif os == "windows":
    io::out("windows\n")
@else:
    io::out("other\n")
@end

@if has("m"):
    io::out("libm is here\n")
@end
```

`os` is `linux` | `macos` | `windows`. Also `arch`, `has("lib")`. A branch that does not match is dropped before parse.

## proto

```ura
proto puts(text i8[]) i32

fn main():
    puts("from C\n")
```

`proto` declares a C function with no body. `proto printf(fmt i8[], ...) i32` is a C variadic. A Ura string passed to `i8[]` uses the raw bytes. Apps should not write bare `proto` when core or cstd already wraps the call.

## Packages

A package is a repo. `ura install` fetches it into `~/.ura/deps`. `use "@/core"` loads core. `ura.lock` is written by `ura`. Keep it in git.
