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

## uranest libraries

| Package | Role | Call |
|---|---|---|
| [core](https://github.com/uranest/core) | String, Array, Map, Set, Heap, io, os, File, env, net, time, Pool | `io::out`, `Array<i32>` |
| [cstd](https://github.com/uranest/cstd) | C / POSIX / Win protos, libm | `cstd::sqrt` |
| [json](https://github.com/uranest/json) | JSON values | `Json::parse` |
| [http](https://github.com/uranest/http) | HTTP/1.1 client and server | `app.listen` |
| [db](https://github.com/uranest/db) | one `Db` shape | `Db::new` |
| [sqlite](https://github.com/uranest/sqlite) | SQLite driver | apps should use `db` |
| [postgres](https://github.com/uranest/postgres) | Postgres driver | apps should use `db` |
| [orm](https://github.com/uranest/orm) | tables on `db` | `Orm::new` |
| [mongo](https://github.com/uranest/mongo) | libmongoc, JSON documents | `Mongo::Db::open` |
| [docker](https://github.com/uranest/docker) | container model | `Container::new` |
| [graphics](https://github.com/uranest/graphics) | SDL2, raylib, OpenGL | `use "@/graphics/sdl2"` |
| [vulkan](https://github.com/uranest/vulkan) | Vulkan device | `Vulkan::open` |
| [opencl](https://github.com/uranest/opencl) | OpenCL device | `OpenCL::open` |
| [cuda](https://github.com/uranest/cuda) | CUDA device | `Cuda::open` |
| [gpu](https://github.com/uranest/gpu) | Vulkan, then OpenCL, then CUDA | `Gpu::open` |
| [ai](https://github.com/uranest/ai) | chat over Ollama and llama | `Ai::ollama` |
| [llama](https://github.com/uranest/llama) | llama.cpp, GGUF | `Llama::open` |
| [llvm](https://github.com/uranest/llvm) | LLVM IR from Ura | `LLVM::new` |
| [test](https://github.com/uranest/test) | checks and totals | `test::same` |
| [agent](https://github.com/uranest/agent) | these guides | `ura init --agent` |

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
