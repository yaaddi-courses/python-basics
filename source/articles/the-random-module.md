# The random module

**Covers:** random module, seed(), random.random(), random.choice(), random.sample()

## What problem does this solve? {#overview}
Games, quizzes and simulations need surprise: a dice roll, a shuffled question, a lucky winner. A computer follows instructions exactly, so where does surprise come from? Python's answer is a standard module that produces numbers which look random.

## random module {#random-module}
Load it with `import random`, then call its functions through the module name. The numbers are called pseudorandom. They come from a fixed calculation, but they are spread so evenly that they look like chance. That is good for games and testing. It is not good for passwords, where the `secrets` module is the right choice.

## seed() {#seed}
The calculation has to start somewhere, and that starting point is the seed. Normally Python picks one for you, so each run differs. If you call `random.seed(5)`, you fix the start, and the same series of numbers comes out every time. This is very useful when you want to repeat a test and see the same result.

## random.random() {#random-random}
`random.random()` returns a float that is at least 0.0 and always below 1.0. It takes no arguments. To get another range, multiply and add.

## random.choice() {#random-choice}
`random.choice()` picks one item from a sequence such as a list or a string. An empty sequence is an error, since there is nothing to pick.

## random.sample() {#random-sample}
`random.sample()` picks several items and returns them in a new list. You say how many. A position is never used twice, so it is like drawing cards without putting them back. Asking for more than there are is an error. The original sequence is left as it was.

## A worked example {#example}
We cannot know which values will come out, but we can know their shape.

```python
import random

names = ["Ada", "Bo", "Cy", "Di"]

winner = random.choice(names)
print(winner in names)

pair = random.sample(names, 2)
print(len(pair), pair[0] != pair[1])

value = random.random()
print(0 <= value < 1)

random.seed(10)
first = random.random()
random.seed(10)
print(first == random.random())
print(names)
```

Every check prints `True`, apart from the second line, which shows `2 True`. The list is printed unchanged at the end. Setting the same seed twice made the two numbers equal.

## Why it can go wrong {#mistakes}
A frequent mix-up is between `choice()` and `sample()`. The first gives you the item itself. The second always gives a list, even when you ask for one item. Another slip is calling `seed()` inside a loop with the same number, which makes every round produce the same value. Set it once, at the start. And never name your own file `random.py`, or Python may import your file in place of the real module.

When you test a program that uses chance, check the shape of the result rather than the exact value: is it the right type, inside the right range, and taken from the right list.

## Key points {#key-points}
- The numbers are pseudorandom and come from a seed.
- The same seed repeats the same results.
- `random.random()` stays from 0.0 up to, not including, 1.0.
- `choice()` returns one item.
- `sample()` returns a list without reusing a position.

You should now be able to say which function fits a task and what kind of value it hands back.
