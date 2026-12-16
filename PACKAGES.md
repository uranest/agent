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
