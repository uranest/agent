# Packages

Reusable libraries and tools stay in [uranest](https://github.com/uranest). Projects live on [mohammedhrima](https://github.com/mohammedhrima) as `ura-<name>`. Open that profile to see a library in use.

## Cache layout

```
~/.ura/deps/
  cstd@0.0.1/          versioned copy
  cstd → cstd@0.0.1    short name (last install)
  core@0.0.1/
  core → core@0.0.1
```

Two projects, two versions → both folders stay. Each project's `ura.lock` picks which version `@/name` opens.

## Declaring a dep

In code:

```ura
use "@/core"
```

In `ura.lock` (written by `ura`, keep in git):

```
dep core 0.0.1 https://github.com/uranest/core f1615d6
```

```
ura install              # every line in cwd ura.lock
ura install core         # one package, plus the packages it needs
```

`ura install` installs Ura packages. A package that needs a C library ships a `Makefile`. If that C library is missing, the package prints the full folder path and the command to copy: `make -C` followed by that path.

Project `./@/<name>` → symlink into `~/.ura/deps` (gitignored). Nested packages a library needs stay in the cache; they stay off the app lock.

## Library use

Every library uses the same ritual: `use "@/name"`, the group start, `match` on a failed open, methods on the instance, then drop or `close()`.

```ura
item Type = match Type::open(...):
            case fail(why):
                io::fatal(why)
                return
            case ok(got): got
```

| Group | Start |
|---|---|
| namespace, no instance | `core`, `cstd`, `test`: `io::out`, `cstd::sqrt`, `test::same` |
| local value | `Type::new(...)`: `json`, `http`, `docker`, `llvm`, `String`, `Map`, `Color` |
| resource | `Type::open(...)` returns `Promise<Type>`: `sqlite`, `postgres`, `clickhouse`, `mongo`, `llama`, `graphics` windows, `vulkan`, `opencl`, `cuda` |
| facade | `Type::new(backend)`, then `open(...)`: `db`, `orm`, `ai` |

`Gpu::open()` is the facade exception. It takes no backend and picks the first one that answers. `File::open` reads. `File::create` writes a new file. `File::append` adds at the end.

Before a library ships: name its group, use only that group's start verb, and put the same sample in the package README, the package test, and the website docs page.

## uranest libraries

| Package | Group | Role | Start |
|---|---|---|---|
| [core](https://github.com/uranest/core) | namespace | String, Array, Map, Set, Heap, io, os, File, env, net, time, Pool | `io::out`, `String::new`, `File::open` |
| [cstd](https://github.com/uranest/cstd) | namespace | C / POSIX / Win protos, libm | `cstd::sqrt` |
| [json](https://github.com/uranest/json) | local value | JSON values | `Json::object` |
| [http](https://github.com/uranest/http) | local value | HTTP/1.1 client and server | `Http::new` |
| [term](https://github.com/uranest/term) | namespace | boot mark and timestamped status lines | `term::banner`, `term::ok` |
| [db](https://github.com/uranest/db) | facade | one `Db` shape | `Db::new`, then `open` |
| [sqlite](https://github.com/uranest/sqlite) | resource | SQLite driver | `Sqlite::open` |
| [postgres](https://github.com/uranest/postgres) | resource | Postgres driver | `Postgres::open` |
| [clickhouse](https://github.com/uranest/clickhouse) | resource | ClickHouse driver | `Clickhouse::open` |
| [orm](https://github.com/uranest/orm) | facade | tables on `db` | `Orm::new`, then `open` |
| [csv](https://github.com/uranest/csv) | namespace | CSV tables, French numbers and dates | `csv::parse`, `csv::number` |
| [mongo](https://github.com/uranest/mongo) | resource | libmongoc, JSON documents | `Mongo::open` |
| [docker](https://github.com/uranest/docker) | local value | container model | `Container::new` |
| [graphics](https://github.com/uranest/graphics) | resource | SDL2, raylib, OpenGL | `Window::open`, `Color::new` |
| [vulkan](https://github.com/uranest/vulkan) | resource | Vulkan device | `Vulkan::open` |
| [opencl](https://github.com/uranest/opencl) | resource | OpenCL device | `OpenCL::open` |
| [cuda](https://github.com/uranest/cuda) | resource | CUDA device | `Cuda::open` |
| [gpu](https://github.com/uranest/gpu) | facade | Vulkan, then OpenCL, then CUDA | `Gpu::open` |
| [ai](https://github.com/uranest/ai) | facade | chat over Ollama and llama | `Ai::new`, then `open` |
| [llama](https://github.com/uranest/llama) | resource | llama.cpp, GGUF | `Llama::open` |
| [llvm](https://github.com/uranest/llvm) | local value | LLVM IR from Ura | `LLVM::new` |
| [test](https://github.com/uranest/test) | namespace | checks and totals | `test::same` |
| [agent](https://github.com/uranest/agent) | guides | these guides | `ura init --agent` |

**Rule:** apps use `@/core`. Libraries may call `@/cstd`. Never put bare libc `proto` in core or apps. Math lives in cstd: `cstd::sqrt`.

## core highlights

```ura
use "@/core"

fn main() i32:
    s String = "hi"
    a Array<i32>
    a.push(1)

    pool Heap = Heap::arena(4096)
    @heap pool:
    hot Array<i32>
    hot.reserve(8)
    @end

    io::out($"{io::cyan}ok{io::reset}\n")
    return 0
```

- `Array<T>` / `String` — size, push, for-in, clean
- `Map<K,V>` / `Set<T>`
- `File::open` / `readfull` / `env::get` return `Promise` or `Maybe`
- `Heap::arena` — bump allocator
- `@heap pool:` — new Array/String stamp that heap until `@end`
- `io::out` / `io::err` / `io::readline` / ANSI `io::cyan`
- `Pool::thread` / `Pool::process` and `@run`

## cstd highlights

Library code, and the few app calls core does not wrap yet:

```ura
use "@/cstd"

fn main() i32:
    root f64 = cstd::sqrt(9.0)
    return 0
```

OS-only APIs sit behind `@if os`. Windows CRT/Winsock live in `cstd/windows/`.
