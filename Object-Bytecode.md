## Pointers and Members

Objects are built in the traditional fashion where their members map  1-to-1 in the order they are defined in the bytecode.

Take the following example:

```
Vec2 [
    x Double
    y Double
]
```

By default, all objects are represented as pointers.  This means that this bytecode represents two pointers.

If you wanted to embed these `Double`'s into the `Vec2`'s, you'd use the following syntax:

```
Vec2 [
    x :Double
    y :Double
]
```

Here, `Vec2` will be represented as two `Double`'s in the bytecode.

It's important to note that this is different from the below code, where `x` and `y` are pointers to the `Double` class.

```
Vec2 [
    x: Double
    y: Double
]
```
## Class Inheritance

When you extend other classes, the bytecode from your new class is simply appended after the superclass's bytecode:

```
NamedVec2 Vec2 [
    name String
]
```

`NamedVec2`'s bytecode is now `:Double` `:Double` `String`.

## Arrays

You sometimes want to use an array of types to represent data.  If you were to make a `Vec8` it would not be practical to name each double independently.

```
Vec8 [
    :values Double 8
]
```

You could then access these by calling the instantiated objected:

```
Vec8[].values 6 # The 6th double
```