# The math module

**Covers:** math module, sqrt(), ceil(), trunc()

## What problem does this solve? {#overview}
The basic operators cover adding and dividing, but not square roots or careful rounding. Python ships a standard module for that. A module is a file of ready-made code that you load with `import`.

## math module {#math-module}
Write `import math` once near the top of your file. After that, reach its functions through the module name and a dot, as in `math.sqrt(2)`. You can also write `from math import sqrt` and then call `sqrt(2)` directly. Both are fine ways to work. The first makes it clearer where the function came from, and it avoids clashes with names of your own.

## sqrt() {#sqrt}
`math.sqrt()` gives the square root of a number. The result is always a float, so the root of 16 is `4.0`. A negative number is refused with a `ValueError`.

## ceil() {#ceil}
`math.ceil()` rounds up to the nearest whole number. Think of a ceiling: you move upward. It is the right tool when you need enough whole boxes to hold some items.

## Rounding down
`math.floor()` rounds down. You move toward the floor, which means toward the smaller number. This matches what `//` does with whole-number division.

## trunc() {#trunc}
`math.trunc()` cuts off the part after the decimal point. It moves toward zero. For positive numbers it looks the same as `floor()`, and for negative numbers it looks the same as `ceil()`.

## A worked example {#example}
Here is the part that trips people up: negative numbers. Picture a number line. The value -2.5 sits between -3 and -2. Rounding up means moving right, to -2. Rounding down means moving left, to -3. Cutting off the fraction moves toward zero, to -2.

```python
import math

print(math.sqrt(16))
print(math.ceil(2.1), math.floor(2.9), math.trunc(2.9))
print(math.ceil(-2.5), math.floor(-2.5), math.trunc(-2.5))

items = 17
per_box = 5
print(math.ceil(items / per_box))
print(items // per_box)
```

The output is `4.0`, then `3 2 2`, then `-2 -3 -2`. For the boxes, `ceil()` answers 4, because three boxes hold only 15 items. Floor division answers 3, which is the number of full boxes. Both are right answers to different questions.

## Why it can go wrong {#mistakes}
A common slip is calling `sqrt(9)` after writing only `import math`. Python does not know a plain `sqrt`, so you get a `NameError`. Use `math.sqrt(9)`, or import the name itself. Another is mixing up `math.floor()` with the built-in `int()`. `int()` cuts toward zero like `trunc()`, so for negative values it does not match `floor()`. A third slip is naming your own file `math.py`, which can get in the way of the real module.

## Key points {#key-points}
- Load the module with `import math`, then call `math.name()`.
- `sqrt()` returns a float.
- `ceil()` goes up and `floor()` goes down.
- `trunc()` goes toward zero.
- Negative numbers show the difference between the three.

You should now be able to import the module and predict each kind of rounding, including for negative values. Try a few values of your own on a number line until it feels natural, since a quick sketch is faster than memorising a rule.
