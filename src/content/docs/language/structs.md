---
title: Structs
description: Fixed-shape types with fields, defaults, methods, constructors, and static methods.
---

Structs are Pyle's user-defined types. They have a fixed shape, fields with optional defaults, methods that receive `self` automatically, and optional constructors.

## Declaration

Data-only structs can use a header without a body:

```pyle
struct Point(x: float, y: float)
```

Fields may also be declared in the body, which is usually clearer for larger types:

```pyle
struct Player {
    name: string
    health: int = 100
    pos: Point = Point(x: 0.0, y: 0.0)
    _secret: string = ""

    fn _init(self.name: string) {
    }

    fn heal(amount: int) {
        self.health += amount
    }
}
```

A struct can use both forms, but the body is the natural place for methods and private fields. The shape is fixed after declaration; assigning to an undeclared field raises `NameError`.

## Defaults

Defaults are declared per field and are independent of each other:

```pyle
struct User(age: int = 5, name: string = "Name")

let a = User()
let b = User(9)
let c = User(name: "Ada")
```

`a` is `{age: 5, name: "Name"}`, `b` is `{age: 9, name: "Name"}`, and `c` is `{age: 5, name: "Ada"}`.

Defaults are evaluated per instance, so mutable defaults are not shared:

```pyle
struct Box {
    items: array = []
}

let a = Box()
let b = Box()
a.items.append(1)
print(a.items)    # [1]
print(b.items)    # []
```

## Automatic construction

A struct without `_init` has an automatic public-field constructor:

```pyle
struct Point(x: float, y: float)

let a = Point(1.0, 2.0)
let b = Point(x: 1.0, y: 2.0)
let c = Point(y: 2.0)
```

Positional arguments fill public fields in declaration order. Omitted fields use their defaults. Named arguments can target public fields in any order. Private fields are not constructor parameters; they use their defaults or remain `none`.

## Constructors

`_init` is the explicit constructor. When it exists, arguments belong only to `_init`; they are not preassigned to fields.

```pyle
struct Player {
    name: string
    health: int = 100

    fn _init(self.name: string) {
    }
}

let a = Player("Ada")
let b = Player(name: "Ada")
```

Both calls invoke `_init(name)`. Fields receive their defaults first, then the constructor body runs. Fields that `_init` does not assign keep their defaults.

Initializing parameters such as `self.name` assign the parameter to the field at the start of the constructor. They are equivalent to:

```pyle
fn _init(name: string) {
    self.name = name
}
```

Use ordinary parameters when custom logic is needed:

```pyle
struct Player {
    name: string
    health: int = 100

    fn _init(name: string, starting_health: int) {
        self.name = name.upper()
        self.health = starting_health
    }
}
```

Named arguments are matched to `_init` parameter names. Missing required or unknown arguments raise `ArgumentError`. Parameters may have defaults; initializing parameters cannot have defaults. `_init` always produces the new instance; an explicit return value is ignored.

## Methods

Instance methods receive `self` automatically:

```pyle
struct Rect(w: float, h: float) {
    fn area(): float => self.w * self.h

    fn scale(factor: float) {
        self.w *= factor
        self.h *= factor
    }
}

let r = Rect(3.0, 4.0)
print(r.area())    # 12
r.scale(2.0)
print(r.area())    # 48
```

Methods can use expression bodies with `=>`, as shown above.

## Static methods

`static fn` methods do not receive `self`. Call them on the struct type:

```pyle
struct Rect(w: float, h: float) {
    fn area(): float => self.w * self.h

    static fn square(size: float): Rect {
        return Rect(size, size)
    }
}

let s = Rect.square(5.0)
print(s.area())    # 25
```

There are no static fields. Use module-level state when data must be shared across instances.

## Private members

Fields and methods starting with `_` are private. They are accessible only through `self` inside the struct:

```pyle
struct Account {
    balance: int = 0
    _pin: string = ""

    fn _init(self.balance: int, pin: string) {
        self._pin = pin
    }

    fn check(pin: string): bool => pin == self._pin
}

let account = Account(100, 1234)
print(account.check(1234))    # true
# print(account._pin) would be a compile error
```

The automatic constructor does not expose private fields. `_init` and field defaults can initialize them.

## Type identity

`typeof` returns a readable type name. `struct_type` returns the runtime type object, and `is_a` checks type identity:

```pyle
struct Player(name: string)

let p = Player("Ada")
print(typeof(p))             # Player
print(typeof(Player))        # type
print(tostring(Player))      # Player
print(struct_type(p) == Player)    # true
print(is_a(p, Player))       # true
print(is_a(p, "Player"))     # true
```

`struct_type` returns `none` for primitives and built-in containers. Use `typeof` or `is_a(value, "type-name")` for those values.

## Field access and mutation

Fields are read and written with dot access:

```pyle
struct Point(x: int, y: int)

let p = Point(1, 2)
p.x = 10
print(p.x)    # 10
```

The shape is fixed. Assigning to an undeclared field raises `NameError`.

## Reference semantics

Struct instances are reference types. Assigning one to another variable copies the reference, not the data:

```pyle
struct Point(x: int, y: int)

let a = Point(1, 2)
let b = a
b.x = 10

print(a.x)    # 10
```

Equality is identity-based. Two instances with the same field values are not equal unless they are the same object.

## Special methods

`_init` is honored as the constructor. `_add`, `_sub`, `_mul`, `_div`, `_eq`, and `_str` are reserved for operator overloading but are not wired up. `==` compares instances by identity, and `+` raises `TypeError`.

## Next steps

- [Enums](/language/enums/)
- [Modules & Imports](/language/modules/)
- [Type Hints](/language/type-hints/)
