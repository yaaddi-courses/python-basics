# Names inside and outside functions

**Covers:** Shadowing, UnboundLocalError, bool(), str(), NameError

## What problem does this solve? {#overview}
Two questions cause a lot of confusion. Which value does a name refer to right now? And what happens when a value needs to be another type? Let's answer both with small, clear cases.

## Shadowing {#shadowing}
Suppose a file has a variable `x` at the top level, and a function also creates an `x`. Inside the function, the local one hides the outer one. That is shadowing. The outer value is untouched; you just cannot see it from there under that name. A parameter shadows in the same way.

## UnboundLocalError {#unboundlocalerror}
Python decides which names are local before the function runs. If you assign to a name anywhere in a function, it is local everywhere in that function. So `count += 1` tries to read a local `count` that has no value yet, and you get `UnboundLocalError`. You can declare `global count`, or better, pass the value in and return the new one.

## NameError {#nameerror}
`NameError` means Python looked for a name and found nothing. The usual causes are a spelling slip, using a name before the line that creates it, or asking outside a function for a variable that only existed inside it.

## str() {#str}
`str()` turns a value into text. You need it when you join a number to a string with `+`, because Python will not guess what you mean. `"Age: " + str(7)` works, while `"Age: " + 7` fails.

## bool() {#bool}
`bool()` asks whether a value counts as true. Zero, an empty string, an empty list, an empty dictionary and `None` all count as false. Nearly everything else counts as true, including the text `"0"` and the text `"False"`, since they are not empty.

## A worked example {#example}

```python
x = 1

def show(x):
    x += 1
    return x

print(show(5), x)

count = 0

def broken():
    count += 1

try:
    broken()
except NameError as error:
    print(type(error).__name__)

print("Total " + str(3))
print(bool(""), bool("0"))
```

The first line prints `6 1`: the parameter shadows the global name. The call to `broken()` raises `UnboundLocalError`, and the handler for `NameError` still catches it, because it is a more specific kind of that error. Then you see `Total 3`, and finally `False True`.

## Why it can go wrong {#mistakes}
The classic mistake is expecting a function to change a number outside it just because the names match. It will not. Return the new value and assign it: `x = show(x)`. Another slip is testing typed input with `bool()`. The text a person types is true whenever it is not empty, even when it says no.

When you are unsure which value a name has, add a `print()` line just before the line that puzzles you. Seeing the value at that moment answers most questions faster than guessing.

## Key points {#key-points}
- A local name hides an outer name with the same spelling.
- Assigning inside a function makes the name local for the whole function.
- `UnboundLocalError` is a kind of `NameError`.
- `str()` makes text, and `bool()` answers true or false.
- Only empty and zero values count as false.

You should now be able to say which value a name has at each line, and why a type change is sometimes needed.
