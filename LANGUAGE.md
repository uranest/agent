# Language

Indentation scopes (Python-like). Static types. LLVM backend.

## Types

```ura
a i32 = 1
b u64 = 2
c f64 = 3.0
d bool = True
e char = 'a'
f unic = '🌊'
g String = "hi"
h Array<i32>
```

- Implicit convert: **lossless int widen only**. Else `as`.
- `as` is **not** an operator.
- One `&` only. `&&T` is an error.

## Functions / control

```ura
fn add(a i32, b i32) i32:
    return a + b

