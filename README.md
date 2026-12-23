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

[uranest](https://github.com/uranest) holds the libraries and the tools: the compiler, `core`, `cstd`, the other packages you `ura install`, this guide, the website, the editors, and UraJS.

Projects live on [mohammedhrima](https://github.com/mohammedhrima) as `ura-<name>`. Those repos show the libraries in use.

```
uranest/ura        compiler and package manager
uranest/core       String, Array, io, files, sockets
uranest/cstd       C protos for libraries
uranest/agent      this repo
uranest/website    the site
uranest/editors    editor support
uranest/ura-js     frontend framework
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
- [ura-booking](https://github.com/mohammedhrima/ura-booking)
- [ura-calc](https://github.com/mohammedhrima/ura-calc)
- [ura-chatroom](https://github.com/mohammedhrima/ura-chatroom)
- [ura-donut](https://github.com/mohammedhrima/ura-donut)
- [ura-pacman](https://github.com/mohammedhrima/ura-pacman)
- [ura-snake](https://github.com/mohammedhrima/ura-snake)
- [ura-tetris](https://github.com/mohammedhrima/ura-tetris)
- [ura-raytracer](https://github.com/mohammedhrima/ura-raytracer)
- [ura-raycaster](https://github.com/mohammedhrima/ura-raycaster)
- [ura-lantern](https://github.com/mohammedhrima/ura-lantern)
- [ura-study](https://github.com/mohammedhrima/ura-study)
- [ura-speed](https://github.com/mohammedhrima/ura-speed)
- [website](https://github.com/uranest/website)
- [uranest.github.io/website](https://uranest.github.io/website)
- [editors](https://github.com/uranest/editors)
- [ura-js](https://github.com/uranest/ura-js)
- [github.com/uranest](https://github.com/uranest)
