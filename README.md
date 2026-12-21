# agent

Guides and tiny examples so an AI (or a human) can write current Ura without guessing.

```
  read order
  ──────────
  AGENTS.md  →  LANGUAGE.md  →  PACKAGES.md
       │              │              │
       ▼              ▼              ▼
    checklist      syntax         deps / lock
                      │
                      ▼
                   CLI.md + STYLE.md + examples/
```

## Start here

| File | What |
|---|---|
| [AGENTS.md](AGENTS.md) | checklist before coding |
| [LANGUAGE.md](LANGUAGE.md) | syntax and hard rules |
| [PACKAGES.md](PACKAGES.md) | libraries, lockfile, where repos live |
| [CLI.md](CLI.md) | `ura init` / `install` / flags |
| [STYLE.md](STYLE.md) | how good Ura looks |
| [examples/](examples/) | programs that compile |

## Where code lives

Reusable libraries stay in [uranest](https://github.com/uranest): the compiler, `core`, `cstd`, and the other packages you `ura install`.

Apps, games, demos, the website, and the editor extension live on [mohammedhrima](https://github.com/mohammedhrima). Those repos show the libraries in use.

```
uranest/ura        compiler and package manager
uranest/core       String, Array, io, files, sockets
uranest/cstd       C protos for libraries
uranest/agent      this repo
```

## Example

```ura
use "@/core"

fn main() i32:
    io::out($"hello, {io::cyan}ura{io::reset}\n")
    return 0
```

From `examples/hello.ura` (needs `core` in `ura.lock`).

## See also

- Compiler: [uranest/ura](https://github.com/uranest/ura)
- Examples and demos: [github.com/mohammedhrima](https://github.com/mohammedhrima)
