# CLI

## Project

```
ura init hello          # folder + main.ura + ura.lock
cd hello
ura install             # pull lock → ~/.ura/deps + ./deps/
ura main.ura            # builds ./main
./main
```

## Build flags

```
ura main.ura            # default
ura main.ura -O2        # also -O -O0 -O1 -O3 -Os -Oz
ura main.ura -san       # ASan + UBSan
ura main.ura -ll        # print LLVM IR
ura main.ura -ucg       # print ucg
ura main.ura -ast
ura main.ura -tokens
ura -help
ura -version
```

## Packages

```
ura install             # from cwd ura.lock
ura install json        # github.com/uranest/json @ 0.0.1
ura install json <url> [version]
ura update
ura remove json
ura list
```

## Install the compiler

From the ura repo (dev):

```
cd /path/to/ura
git checkout dev
make dev
lua config/main.lua build
```

`bin/ura` is the compiler. Put it on `PATH` or call it by path.
