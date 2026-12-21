# CLI

## Project

```
ura init hello          # folder + main.ura + ura.lock
cd hello
ura install             # pull lock → ~/.ura/deps + ./@/
ura run                 # builds and runs ./main
```

`ura init` runs once. Inside that project, `ura init --agent` copies `AGENTS.md`, `LANGUAGE.md`, `PACKAGES.md`, `CLI.md`, and `STYLE.md` from uranest/agent. `ura install` copies those files again so they stay in sync.

```
ura init --dep json     # library: _.ura + ura.lock
```

## Build flags

Flags take `-` or `--`. `-san` and `--san` are the same.

```
ura main.ura            # default
ura main.ura math.ura   # more files, one program
ura main.ura -O2        # also --O2, -O, -O0 -O1 -O3 -Os -Oz
ura main.ura --san      # ASan + UBSan (also -san)
ura main.ura -o hello   # write ./hello (also --o hello)
ura main.ura -live      # recompile when .ura files change
ura main.ura -ll        # print LLVM IR (also --ll)
ura main.ura -ucg       # print ucg
ura main.ura -ast
ura main.ura -tokens
ura --help              # also -help
ura --version           # also -version
```

`ura run main.ura -- a b` passes `a b` to the program.

## Packages

```
ura install             # from cwd ura.lock
ura install json        # github.com/uranest/json @ 0.0.1
ura install json <url> [version]
ura update
ura remove json
ura list
```

Reusable libraries install from `github.com/uranest/<name>`. Apps and demos live on [mohammedhrima](https://github.com/mohammedhrima).

## Install the compiler

From the ura repo (dev):

```
cd /path/to/ura
git checkout dev
make dev
lua config/main.lua build
```

`bin/ura` is the compiler. Put it on `PATH` or call it by path.
