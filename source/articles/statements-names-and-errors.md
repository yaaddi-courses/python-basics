# Statements, names and errors

**Covers:** Expression, Statement, Walrus operator, Sentinel value, Namespace, AttributeError, UnsupportedOperation

## What problem does this solve? {#overview}
Python programs are built from small pieces, and each piece has a name. Once you can tell them apart, error messages make sense and code becomes easier to read. This page covers the pieces that often cause doubt, and two errors you may meet when you work with files and modules.

## Expression {#expression}
An expression is any piece of code that produces a value. `2 + 3` produces 5. `name.upper()` produces a new string, and `age > 17` produces `True` or `False`. You can put an expression wherever a value is wanted, such as inside `print()` or after an `=` sign.

## Statement {#statement}
A statement is a complete instruction that Python carries out. `total = 5` is one, and so are `import math`, `pass` and `del items[0]`. An `if` block and a `for` loop are larger statements made of smaller ones. A statement does something, while an expression gives something back.

## Walrus operator {#walrus}
The walrus operator is written `:=`. It assigns a value and also hands that value back, so you can name a result in the middle of a test. A plain `=` cannot be used there. Put brackets around the assignment when you compare the result with something else, or the name receives the outcome of the comparison instead of the value.

## Sentinel value {#sentinel}
A sentinel value is a special value that marks the end of the data. A list of prices might end with 0, and a typing loop might stop at the word `quit`. Choose a sentinel that can never be a real item, otherwise the loop stops too early.

## Namespace {#namespace}
A namespace is the set of names that exist in one place. Your file has one, every function call gets a fresh one, and Python keeps another for built-in names. When you use a name, Python looks in the local one first, then in any surrounding functions, then in the file, and last among the built-ins. That is why two functions can each have a variable called `n` without any clash.

## AttributeError {#attributeerror}
An `AttributeError` appears when you ask an object for something it does not have. Calling `append()` on a tuple raises it, and so does a misspelled function on a module, such as `math.cube`. Check the spelling after the dot and the type of the thing before the dot.

## UnsupportedOperation {#unsupportedoperation}
This error appears when a file is open in a mode that does not allow what you ask. Writing to a file opened for reading is the usual case. Pick the mode that matches the job: read, write or append.

## Choosing how numbers look {#format-specs}
Inside an f-string, a colon after the expression sets the layout. `.2f` means two digits after the point. The older percent style uses `%.1f` for one digit, `%d` for a whole number and `%s` for text. With `format()`, a number in the braces picks an argument by position, and a word picks it by name.

## A worked example {#example}
The loop below reads prices until it meets the sentinel 0. The walrus operator stores each price and tests it in the same line.

```python
prices = [4, 2.5, 0, 9]
i = 0
total = 0
while (price := prices[i]) != 0:
    total += price
    i += 1
print(f'{total:.2f}')
print('%.1f' % total)
print('{1} {0}'.format('dollars', total))
```

The output is `6.50`, then `6.5`, then `6.5 dollars`. The 9 after the sentinel is never read.

## Why it can go wrong {#mistakes}
A common slip is using `=` where `:=` is needed, which Python rejects as a syntax error. Another is forgetting the brackets around a walrus assignment. A third is a sentinel that also appears in the real data. With files, the usual mistake is opening for reading and then trying to write.

## Key points {#key-points}
- An expression gives a value; a statement carries out an action.
- `:=` assigns inside an expression.
- A sentinel tells a loop where to stop.
- Each function call has its own namespace.
- Read the error name first, because it points at the kind of mistake.
