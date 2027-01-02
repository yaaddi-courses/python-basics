# Working with text

**Covers:** Escape sequence, upper(), capitalize(), title(), swapcase(), join(), replace()

## What problem does this solve? {#overview}
Text from the real world is messy. It needs quotes inside quotes, different capitals, pieces swapped and lists glued into one line. Python gives you tools for each. One fact sits under all of them: a string never changes. Every tool hands you a new string.

## Escape sequence {#escape-sequence}
How do you put a quote mark inside a quoted string? You put a backslash before it. A backslash plus the next character is an escape sequence, and it counts as one character. The one with `n` starts a new line, the one with `t` adds a tab, and two backslashes give you a single real one. You can also avoid escaping quotes by using the other kind outside: `"It's here"` needs no backslash at all.

## upper() {#upper}
`upper()` returns a copy with every letter in capitals. Its partner `lower()` does the opposite. Both are useful before comparing what a person typed, so that "Yes" and "yes" count as the same answer.

## capitalize() {#capitalize}
`capitalize()` raises the first letter and lowers all the others. So `"pYTHON".capitalize()` gives `"Python"`.

## title() {#title}
`title()` raises the first letter of every word. Use it for headings and names. It is a simple rule, so it can surprise you with apostrophes: a letter after an apostrophe is raised too.

## swapcase() {#swapcase}
`swapcase()` flips each letter. Capitals become small and small letters become capitals.

## join() {#join}
`join()` builds one string from many. The odd part is the order: you call it on the separator, not on the list. `"-".join(["a", "b", "c"])` gives `"a-b-c"`. Every item must already be text, or Python stops with an error.

## replace() {#replace}
`replace()` returns a copy in which one piece of text is swapped for another. By default it swaps every match. A third number limits how many.

## A worked example {#example}
Suppose a name arrives in a mixed state and you want a tidy label and a file name.

```python
raw = "ada LOVELACE"
name = raw.title()
print(name)
file_name = "-".join(name.lower().split())
print(file_name)
print(file_name.replace("-", "_"))
print(raw)
```

First `title()` gives `Ada Lovelace`. Then we lower it, split it into two words and join them with a hyphen, giving `ada-lovelace`. `replace()` turns that into `ada_lovelace`. The last line still shows `ada LOVELACE`, because nothing changed the original.

## Why it can go wrong {#mistakes}
The most common slip is calling a method and ignoring the result. Writing `name.upper()` on its own line does nothing you can see. Save it: `name = name.upper()`. A second slip is trying to change one letter with `name[0] = "A"`. Strings do not allow that, so build a new one from slices.

## Key points {#key-points}
- A backslash starts an escape sequence that counts as one character.
- `upper()`, `capitalize()`, `title()` and `swapcase()` change capitals in a copy.
- `join()` is called on the separator.
- `replace()` swaps every match unless you limit it.
- Keep the returned value, because the original stays as it was.

You should now be able to take a string through several of these steps and say exactly what comes out.
