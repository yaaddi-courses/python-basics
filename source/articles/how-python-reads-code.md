# How Python reads your code

**Covers:** Interpreter, Compiler, Bytecode, Lexis, Syntax, Semantics, SyntaxError

## What problem does this solve? {#overview}
You type some text, press Run, and something happens. What happens in between? If you know, error messages stop feeling random. You can tell whether Python could not even read your file, or read it fine and then got stuck while doing what it said. Let's walk through it in order.

## Interpreter {#interpreter}
An interpreter is a program that takes your source code and carries it out. When you type `python hello.py`, the program called `python` is the interpreter. You can edit the file and run it again at once, with no separate build step. The catch is that a mistake deep inside the file may only show up when the program reaches that line.

## Compiler {#compiler}
A compiler translates a whole program into another form before anything runs. Languages such as C are usually built this way. You wait for the build, and in return many problems are reported before the program starts, and the finished program tends to run fast.

## Bytecode {#bytecode}
Here is the part that trips people up. The standard Python, called CPython, does a small compile step of its own. It turns your source into bytecode, a compact set of instructions that is not machine code. Then its virtual machine interprets the bytecode. We still call Python an interpreted language, because you never run the build by hand.

## Lexis {#lexis}
Every language has a vocabulary. In programming it is called lexis: the set of words and symbols that are allowed, such as `if`, `print`, `+` and names you invent by the rules. A stray symbol such as `$` is not part of that vocabulary.

## Syntax {#syntax}
Syntax is the set of rules for putting those pieces together. An `if` line needs a colon at the end, and every opening bracket needs a closing one. The words can all be real and the line still be wrong, just as "cat the sat" uses real English words in a broken order.

## Semantics {#semantics}
Semantics is meaning. A line can follow every rule and still make no sense. Dividing a number by a word is a good case: Python can read the line, but there is nothing sensible to do when it gets there.

## SyntaxError {#syntaxerror}
When the arrangement is wrong, Python raises `SyntaxError`. It checks the whole file first, so not a single line runs, even if the mistake is on the last one. A common slip is a missing bracket, and the reported line is sometimes the one after the real problem.

## A worked example {#example}
Look at this program:

```python
price = 12
label = "apples"
print("start")
try:
    print(price / label)
except TypeError:
    print("meaning problem")
```

It prints `start` and then `meaning problem`. The syntax is fine, so Python read the whole file and began running. The trouble appeared only at the division, because a number cannot be divided by text.

Now picture the same file with `print("start"` on the third line. This time nothing is printed at all. Python finds the broken arrangement while reading, before the first instruction.

## Why it can go wrong {#mistakes}
People often think that because a program started, all of it is correct. It is not. An interpreter reaches lines one at a time, so a meaning problem inside an `if` branch can hide for months. Test each branch, not only the usual one.

## Key points {#key-points}
- An interpreter carries code out, and a compiler translates it all first.
- CPython compiles to bytecode, then interprets that bytecode.
- Lexis is the vocabulary, syntax the arrangement, semantics the meaning.
- A `SyntaxError` stops the program before any line runs.
- Meaning problems show up only when the faulty line is reached.

You should now be able to look at an error and say whether Python failed to read your code or failed while doing what it asked.
