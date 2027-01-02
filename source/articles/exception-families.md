# The exception family tree

**Covers:** BaseException, SystemExit, KeyboardInterrupt, sys.exit(), issubclass(), ArithmeticError, LookupError, Abstract exception

## What problem does this solve? {#overview}
When you write `except`, you choose which problems to catch. To choose well you need to know that exceptions are related, like a family tree. Catching a parent also catches all of its children.

## BaseException {#baseexception}
`BaseException` sits at the very top. Every exception descends from it. Its best known child is `Exception`, which covers ordinary program errors such as `ValueError` and `TypeError`. You rarely catch `BaseException` yourself.

## SystemExit {#systemexit}
`SystemExit` is how a program asks to stop. It comes directly from `BaseException`, not from `Exception`, so a handler for `Exception` does not swallow it by accident.

## sys.exit() {#sys-exit}
`sys.exit()` is the usual way to end a program on purpose. It works by raising `SystemExit`. Because of that, `finally` blocks still get a chance to run on the way out.

## KeyboardInterrupt {#keyboardinterrupt}
Press Ctrl+C while a program is running and Python raises `KeyboardInterrupt`. It also sits outside `Exception`, so you can still stop a program whose error handling is very broad.

## issubclass() {#issubclass}
`issubclass()` answers whether one class descends from another. It is a quick way to check your picture of the tree without memorising it.

## ArithmeticError {#arithmeticerror}
`ArithmeticError` is the parent of errors about calculation. The one you will meet is `ZeroDivisionError`, raised by dividing by zero with `/`, `//` or `%`.

## LookupError {#lookuperror}
`LookupError` is the parent of failed lookups. `IndexError`, a bad position in a list, and `KeyError`, a missing dictionary key, both belong here.

## Abstract exception {#abstract-exception}
Parents such as `ArithmeticError` and `LookupError` are often called abstract exceptions. You will also see the phrase in study guides for this topic. They exist to group others. Python normally raises the precise child, and you catch the parent when you want to treat the whole group alike.

## A worked example {#example}

```python
print(issubclass(KeyError, LookupError))
print(issubclass(SystemExit, Exception))
print(issubclass(KeyboardInterrupt, BaseException))

try:
    [1, 2][9]
except LookupError as error:
    print(type(error).__name__)
```

The three checks print `True`, `False` and `True`. The list has no position 9, so Python raises `IndexError`, and the `LookupError` handler catches it. The printed name is still the precise child, `IndexError`.

## Why it can go wrong {#mistakes}
Order matters when you list several handlers. Python takes the first one that matches. If you put `except Exception` above `except KeyError`, the second never runs. Write the specific ones first and the general ones last. A bare `except:` with no class is allowed only as the final branch, and it catches even the interrupt from your keyboard, which is rarely what you want.

A good way to practise is to trigger each error on purpose in a small script, print the class name, and then check its parent with the function above. Seeing the family yourself makes it stick much better than reading a chart.

## Key points {#key-points}
- `BaseException` is the root of the tree.
- `SystemExit` and `KeyboardInterrupt` are not under `Exception`.
- `ArithmeticError` covers division by zero.
- `LookupError` covers `IndexError` and `KeyError`.
- Put specific handlers before general ones.

You should now be able to say which handler catches a given error, and why a broad one can hide the others.
