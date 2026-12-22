<p align="center">
  <img src="https://raw.githubusercontent.com/uranest/core/main/assets/logo.png" width="110" alt="Ura">
</p>

<h1 align="center">agent</h1>

<p align="center">
  Guides and tiny examples so an AI, or a human, can write current <a href="https://github.com/uranest/ura">Ura</a>.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/version-0.0.1-2F74E8" alt="version 0.0.1">
</p>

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
- [Atelier](https://github.com/mohammedhrima/booking)
- [calc](https://github.com/mohammedhrima/calc)
- [chatroom](https://github.com/mohammedhrima/chatroom)
- [donut](https://github.com/mohammedhrima/donut)
- [pacman](https://github.com/mohammedhrima/ura-pacman)
- [snake](https://github.com/mohammedhrima/snake)
- [tetris](https://github.com/mohammedhrima/tetris)
- [raytracer](https://github.com/mohammedhrima/Raytracer)
- [website](https://github.com/uranest/website)
- [uranest.github.io/website](https://uranest.github.io/website)
- [vscode](https://github.com/uranest/vscode)
- [github.com/uranest](https://github.com/uranest)
