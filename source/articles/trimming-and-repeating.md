# Trimming, formatting and repeating

**Covers:** lstrip(), rstrip(), format(), range(), pass statement

## What problem does this solve? {#overview}
Here are five small tools that show up all the time. Two of them clean the edges of text, one drops values into a sentence, one produces numbers for loops, and one lets you write a block that does nothing yet.

## lstrip() {#lstrip}
`lstrip()` removes characters from the left end of a string. With no argument it removes spaces and new lines. With an argument such as `"x"` it keeps removing that letter from the left until it meets something else. It never touches the middle.

## rstrip() {#rstrip}
`rstrip()` does the same job on the right end. It is very handy for lines read from a file, which usually end in a new line character. When you want both ends cleaned, use `strip()`.

## format() {#format}
`format()` fills the curly brackets in a string with values, in order. `"{} has {}".format("Sam", 3)` gives `"Sam has 3"`. You will also meet f-strings, which put the value inside the brackets directly, and the older `%` style, where `%s` stands for text and `%d` for a whole number. All three produce a new string.

## range() {#range}
`range()` describes a run of integers without building a list. With one number it starts at 0 and stops before that number. With two, you choose the start. With three, the last one is the step, which may be negative to count down. The stop value is never included. A step of zero is an error.

## pass statement {#pass}
Python requires something inside every block. When you have nothing to put there yet, write `pass`. It does nothing at all. It is not the same as `continue`, which jumps to the next round of a loop, or `break`, which leaves the loop.

## A worked example {#example}
Read the code and try to guess before looking at the answer.

```python
line = "--7--"
print(line.lstrip("-"))
print(line.rstrip("-"))
print("{} and {}".format("bread", "jam"))
print(list(range(2, 10, 3)))
print(list(range(5, 0, -2)))
for number in range(4):
    if number == 2:
        pass
    print(number, end="")
```

The first line shows `7--` and the second `--7`. Then you get `bread and jam`. The first range is `[2, 5, 8]`, because the next value, 11, is past the stop. The second is `[5, 3, 1]`. The loop prints `0123`: the `pass` changes nothing, so 2 is printed like the rest.

## Why it can go wrong {#mistakes}
Many learners expect `range(5)` to include 5. It gives 0 to 4, which is five numbers. Another slip is a range that goes the wrong way, such as `range(5, 2)`. The default step is positive, so it is empty and the loop body never runs, with no error to warn you. When you trim text, remember that the argument is a set of characters, not a word, so `"xy"` removes any mix of x and y.

## Key points {#key-points}
- `lstrip()` cleans the left end and `rstrip()` the right end.
- `format()` fills brackets in order and returns a new string.
- `range()` stops before the stop value and accepts a negative step.
- An empty range is not an error.
- `pass` is a placeholder that does nothing.

You should now be able to list what a `range()` call produces and predict how a trimmed or formatted string looks.
