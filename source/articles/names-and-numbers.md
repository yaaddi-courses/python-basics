# Names and numbers

**Covers:** Keyword, Identifier, Scientific notation, Binary, Octal, Hexadecimal, Floating-point, round()

## What problem does this solve? {#overview}
Programs are full of names you pick and numbers you type. Python has rules for both. Some names are already taken, and some numbers look odd until you know what the letters in them mean. Let's sort that out.

## Keyword {#keyword}
A keyword is a word Python keeps for itself: `if`, `for`, `while`, `class`, `def`, `True`, `None` and a few more. Each has a fixed job, so you cannot use one as a variable name. Writing `for = 3` is rejected before the program runs. Built-in function names such as `print` are not keywords. Python lets you reuse them, but then you lose the function, which is a painful surprise.

## Identifier {#identifier}
An identifier is a name you choose. It may contain letters, digits and underscores, and it must not begin with a digit. So `total_2` works, while `2total` and `total-2` do not. The hyphen is read as a minus sign. Case matters: `age` and `Age` are two different names. The style guide suggests lowercase words joined by underscores.

## Scientific notation {#scientific-notation}
How would you type a very large number without counting zeros? You write `3e8`, which means 3 times 10 to the power of 8. A negative power makes a small number: `5e-2` is 0.05. A number written this way is always a float, even when it has no fraction.

## Binary {#binary}
Binary is base 2. It uses only the digits 0 and 1, and each place is worth twice the one to its right. Python marks it with `0b`, so `0b101` is 4 plus 0 plus 1, which is 5.

## Octal {#octal}
Octal is base 8, with digits 0 to 7, marked with `0o`. In `0o17` the 1 is worth eight and the 7 is worth seven, so the value is 15.

## Hexadecimal {#hexadecimal}
Hexadecimal is base 16. After 9 it continues with the letters A to F, standing for 10 to 15. The prefix is `0x`, so `0x1F` is one sixteen plus fifteen, or 31. However you type an integer, `print()` shows it in ordinary base 10.

## Floating-point {#floating-point}
Numbers with a decimal point are stored as floating-point values. The computer stores them in binary, and many simple decimals have no exact binary form. The stored value is very close but not perfect.

## round() {#round}
`round()` rounds a number to the number of places you ask for. `round(2.567, 1)` gives 2.6. It is handy when you want to compare floats or show a tidy result.

## A worked example {#example}

```python
print(0b101, 0o17, 0x1F)
print(3e2, 5e-2)
print(0.1 + 0.2)
print(0.1 + 0.2 == 0.3)
print(round(0.1 + 0.2, 1) == 0.3)
```

The first line prints `5 15 31`. The second prints `300.0 0.05`. Then you see `0.30000000000000004`, followed by `False` and `True`. The sum misses 0.3 by a tiny amount, and rounding removes the difference before the comparison.

## Why it can go wrong {#mistakes}
A common slip is testing two floats with `==` and trusting the answer. Another is writing `010` and expecting eight. Python rejects a leading zero like that; you must write `0o10`.

## Key points {#key-points}
- Keywords are reserved, and identifiers are the names you choose.
- A name cannot start with a digit or contain a hyphen.
- `0b`, `0o` and `0x` mark base 2, 8 and 16.
- A number with `e` is a float.
- Floats are approximate, so round before comparing.

You should now be able to read any integer literal and say its value, and to tell whether a name is allowed.
