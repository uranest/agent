# agent

Guides and tiny examples so an AI (or a human) can work on Ura without guessing.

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
| [PACKAGES.md](PACKAGES.md) | `cstd` / `core` / lockfile |
| [CLI.md](CLI.md) | `ura init` / `install` / flags |
| [STYLE.md](STYLE.md) | how good Ura looks |
| [examples/](examples/) | programs that compile |

## Org map

```
uranest/ura        compiler
uranest/cstd       C protos          →  cstd::name
uranest/core       String, Array, io
uranest/posix      files + sockets
uranest/agent      this repo
```

## Example

```ura
use "@/core"

fn main() i32:
    io::out($"hello, {io::cyan}ura{io::reset}\n")
    return 0
```

From `examples/hello.ura` (needs `core` + `cstd` in `ura.lock`).

## See also

- Compiler: [uranest/ura](https://github.com/uranest/ura)
