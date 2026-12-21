---
title: Functions & Closures
description: Named functions, lambdas, closures, recursion, and higher-order calls.
---

Functions are first-class values. They can be named, anonymous, stored in arrays and maps, passed as arguments, and returned from other functions.

## Named functions

```pyle
fn add(a, b) {
    return a + b
}
```

A single-expression body can use `=>` for an implicit return.

```pyle
fn double(x) => x * 2
fn greet(name) => "hello, " + name
```

A function without a `return` returns `none`.

```pyle
fn log(value) {
    print(value)
}
```

Functions accept at most 255 parameters.

## Anonymous functions

```pyle
let square = fn(x) => x * x
print(square(5))

let values = [1, 2, 3]
print(values.map(fn(v) => v * 2))
```

## Closures

Every function is a closure. It captures surrounding variables by reference, so mutations are visible to the original binding.

```pyle
fn make_counter() {
    let count = 0
    return fn() {
        count += 1
        return count
    }
}

let next = make_counter()
print(next())    # 1
print(next())    # 2
print(next())    # 3
```

Closures capture by reference, not by value. If you need a snapshot, copy the value into a new local before returning the closure.

```pyle
fn make_fixed(value) {
    let snapshot = value
    return fn() => snapshot
}
```

## Recursion

```pyle
fn fib(n) {
    if n <= 1 { return n }
    return fib(n - 1) + fib(n - 2)
}

print(fib(10))
```

## Higher-order functions

Functions can be passed to and returned from other functions.

```pyle
fn apply(callback, value) {
    return callback(value)
}

print(apply(fn(x) => x + 1, 41))
```

The built-in array methods `map`, `filter`, and `find` take a one-argument callback.

```pyle
let numbers = [1, 2, 3, 4, 5]

let doubled = numbers.map(fn(n) => n * 2)
let evens = numbers.filter(fn(n) => n % 2 == 0)
let first_big = numbers.find(fn(n) => n > 3)

print(doubled)
print(evens)
print(first_big)
```

A callback runtime error aborts the method and propagates.

## Default parameters

Parameters can declare defaults with `= expression`. Defaults must be trailing and are evaluated per call when omitted. A default can reference earlier parameters and captured variables.

```pyle
fn greet(name: string, punctuation: string = "!"): string {
    return "hello, " + name + punctuation
}

let a: string = greet("Ada")
let b: string = greet("Ada", "?")
print(a)    # hello, Ada!
print(b)    # hello, Ada?
```

A default that references a later parameter is a compile error. Defaults on initializing parameters are not allowed.

## Named arguments

Functions, methods, static methods, and struct constructors accept named arguments with `name: value`. Named arguments must come after positional arguments and are matched by parameter name.

```pyle
fn add(a: int, b: int): int {
    return a + b
}

print(add(b: 2, a: 1)) # 3
print(add(1, b: 2))    # 3

struct Point(x: float = 0.0, y: float = 0.0)

let p1: Point = Point(x: 1.0, y: 2.0)
let p2: Point = Point(y: 2.0)

struct Player {
    name: string

    fn _init(name: string) {
        self.name = name
    }

    fn rename(name: string): none {
        self.name = name
    }
}

let p: Player = Player(name: "Ada")
p.rename(name: "Grace")
```

Missing required parameters, unknown names, and duplicate names raise `ArgumentError`. Positional arguments after a named argument are a syntax error. Native functions and native methods do not accept named arguments.

Native functions can declare optional parameters with the `?` type form; omit the trailing arguments positionally.

```pyle
# On a native binding: fn greet(name: string, punctuation: string?)
print(greet("Ada", "!"))
```

## Functions in modules

Functions defined at the top level of a script are globals for that module. When another script imports the module, it receives a module map containing those names.

```pyle
# lib/mathx.pyl
fn square(x) => x * x
let version = "1.0"
```

```pyle
# main.pyl
let mathx = import("lib/mathx")
print(mathx.square(9))
print(mathx.version)
```

Each module has its own globals. A function from a module resolves that module's globals, not the importer's.

## Next steps

- [Structs](/language/structs/)
- [Coroutines & Async](/language/async/)
- [Error Handling](/language/errors/)
