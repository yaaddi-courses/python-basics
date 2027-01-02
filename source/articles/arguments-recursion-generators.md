# Arguments, recursion and generators

**Covers:** Parameter, Argument, Keyword argument, Recursion, RecursionError, yield, next()

## What problem does this solve? {#overview}
A function is more useful when you understand what goes into it and what comes out. Here we name the two ends of a call, then look at two unusual shapes: a function that calls itself and a function that hands out results one by one.

## Parameter {#parameter}
A parameter is a name written in the function definition, as in `def area(width, height)`. It is an empty box waiting for a value. It may have a default, which is used when the call leaves it out.

## Argument {#argument}
An argument is the actual value in a call, as in `area(3, 4)`. By default arguments fill the parameters from left to right. Too few or too many gives an error.

## Keyword argument {#keyword-argument}
You can also name the box you are filling: `area(height=4, width=3)`. That is a keyword argument, and then the order stops mattering. When you mix the styles, the plain positional values must come first. Filling one parameter twice is an error.

## Recursion {#recursion}
Recursion means a function calls itself. It suits problems that contain a smaller copy of themselves. It needs a base case, a condition where the function returns without another call, and each call must move closer to it.

## RecursionError {#recursionerror}
If the base case is missing or never reached, the calls pile up until Python gives up and raises `RecursionError`. The limit protects your computer. The usual cause is forgetting to make the number smaller.

## yield {#yield}
`return` ends a function. `yield` only pauses it. A function that contains `yield` is a generator: calling it runs nothing yet. It gives you an object that produces values on demand and remembers where it stopped.

## next() {#next}
`next()` asks a generator for its next value. The function runs until the following `yield`, then pauses again. A `for` loop or `list()` does this for you until the values run out.

## A worked example {#example}
Let's add the numbers from 1 to 3 by recursion. The call `total(3)` is 3 plus `total(2)`. That is 2 plus `total(1)`, which is 1 plus `total(0)`. The base case gives 0, and the sums come back as 1, 3 and 6.

```python
def total(n):
    if n == 0:
        return 0
    return n + total(n - 1)

print(total(3))

def countdown(n):
    while n > 0:
        yield n
        n -= 1

steps = countdown(3)
print(next(steps))
print(list(steps))
```

The output is `6`, then `3`, then `[2, 1]`. The generator remembered that 3 had already been handed out.

## Why it can go wrong {#mistakes}
A common slip is forgetting `return` before the recursive call, so the answer is worked out and then thrown away, and you get `None`. With generators, people expect to read the values twice. Once used, they are gone, so call the function again for a fresh one.

## Key points {#key-points}
- Parameters are in the definition and arguments are in the call.
- Positional arguments come before keyword ones.
- Every recursion needs a base case that will be reached.
- `yield` pauses a function and `next()` resumes it.

You should now be able to trace a short recursive function and say what a generator hands out, in order.
