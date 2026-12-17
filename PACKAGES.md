# Packages

## Cache layout

```
~/.ura/deps/
  cstd@0.0.1/          versioned copy
  cstd → cstd@0.0.1    short name (last install)
  core@0.0.1/
  core → core@0.0.1
```

Two projects, two versions → both folders stay. Each project's `ura.lock` picks which one `@/name` opens.

## Declaring a dep

In code:

```ura
use "@/cstd"
use "@/core"
```

In `ura.lock` (written by `ura`, keep in git):

```
dep cstd 0.0.1 https://github.com/uranest/cstd e0ba026
dep core 0.0.1 https://github.com/uranest/core f1615d6
```

```
ura install              # every line in cwd ura.lock
ura install cstd         # one package
```

Project `./deps/<name>` → symlink into `~/.ura/deps` (gitignored).

## What each package is

| Package | Role | Call |
|---|---|---|
| [cstd](https://github.com/uranest/cstd) | All C / POSIX / Win protos | `cstd::dprintf(...)` |
| [core](https://github.com/uranest/core) | String, Array, Heap, io, os | `io::out`, `Array<i32>` |
| math | libm-style helpers | optional |

**Rule:** never put bare libc `proto` in core or apps. Depend on `cstd`.

## core highlights

```ura
use "@/core"

fn main() i32:
    s String = "hi"
    a Array<i32>
    a.push(1)

