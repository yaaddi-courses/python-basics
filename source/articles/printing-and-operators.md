# Printing options and operators

**Covers:** sep=, end=, Unary operator, Shortcut operator, Bitwise operators

## What problem does this solve? {#overview}
Sooner or later you want output that does not look like the default, or an update to a variable that is shorter to type. This lesson covers the two `print()` settings and three families of operators.

## sep= {#sep}
When you give `print()` several values, it puts one space between them. The `sep=` setting replaces that space with any text you like. `print(2025, 3, 9, sep="-")` shows `2025-3-9`. The separator goes only between values, never before the first or after the last. An empty string glues the values together.

## end= {#end}
After the last value, `print()` writes a new line. The `end=` setting replaces that. With `end=""` the next `print()` carries on along the same line. People often mix the two up, so remember: `sep=` is between, `end=` is after.

## Unary operator {#unary-operator}
Most operators sit between two values, as in `5 - 2`. Those are binary operators. A unary operator has just one value, such as the minus in `-x`, or `not` in `not ready`. Watch one special case: `**` binds tighter than a leading minus, so `-3 ** 2` is `-9`, not `9`. Put brackets around `-3` if you mean the other thing.

## Shortcut operator {#shortcut-operator}
You will often change a variable using its old value. Instead of `total = total + 5`, you can write `total += 5`. The same pattern works as `-=`, `*=`, `/=`, `//=`, `%=` and `**=`. The whole right side is worked out first. So `x *= 3 + 1` means `x = x * (3 + 1)`.

## Bitwise operators {#bitwise-operators}
These work on the binary digits of integers. `&` keeps a bit only when both numbers have it. `|` keeps it when either has it. `^` keeps it when exactly one has it. `~x` flips the bits, and the result equals `-x - 1`. `<<` shifts bits left, which doubles the number each step, and `>>` shifts right, which halves it and drops the remainder.

## A worked example {#example}
Let's work out `6 & 3` by hand. In binary, 6 is 110 and 3 is 011. Compare them place by place. Only the middle place has a 1 in both, so the answer is 010, which is 2.

```python
print(6 & 3, 6 | 3, 6 ^ 3)
print(~5, 1 << 3, 20 >> 2)
print("a", "b", sep="+", end="!")
print()
total = 5
total *= 3
total -= 1
print(total)
```

The first line prints `2 7 5`. The second prints `-6 8 5`. Then comes `a+b!`, the empty `print()` ends that line, and the last value is `14`.

## Why it can go wrong {#mistakes}
The symbol `^` is not a power. In Python `2 ^ 3` gives 1, because it compares bits; powers are written `2 ** 3`. Another slip is expecting `end=` to add a new line as well as your text. It replaces the new line completely, so add `\n` yourself if you still want one.

## Key points {#key-points}
- `sep=` goes between values and `end=` follows the last one.
- A unary operator takes one value and a binary one takes two.
- `+=` and its family update a variable in place.
- `&`, `|`, `^`, `~`, `<<` and `>>` work on bits.
- `^` is exclusive or, not a power.

You should now be able to predict what a short `print()` call shows, and to work out a bitwise result on paper.
