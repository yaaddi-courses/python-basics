# Errors that travel, and files

**Covers:** Propagation, FileNotFoundError, CSV, csv.reader(), csv.writer(), writerow()

## What problem does this solve? {#overview}
An error does not have to be handled where it happens. And data often lives outside your program, in files. This lesson covers both, starting with how an exception travels.

## Propagation {#propagation}
When an exception is raised inside a function and nothing there catches it, the function stops at once and the exception moves to the caller. If the caller does not catch it either, it moves up again. This journey is called propagation. If it reaches the top, the program ends with a traceback. Leaving the job to the caller is called delegating. It is a sensible choice when the caller knows better what to do. A handler can also do some work and then write `raise` on its own to pass the same error on.

## FileNotFoundError {#filenotfounderror}
Opening a file for reading only works if the file exists. If it does not, Python raises `FileNotFoundError`. The write and append modes create a missing file instead. Remember that write mode also empties an existing one.

## CSV {#csv}
CSV stands for comma separated values. It is a plain text table. Each line is a row, and commas split the row into fields. Spreadsheets can open and save it. A field that contains a comma is wrapped in quotes, which is why splitting lines yourself is risky. Use the `csv` module.

## csv.reader() {#csv-reader}
`csv.reader()` takes an open file, or any sequence of lines, and gives you one list of strings per row. Every field arrives as text, so convert numbers yourself.

## csv.writer() {#csv-writer}
`csv.writer()` wraps a file opened for writing and turns your lists into correctly formed lines. Open the file with `newline=""` so you do not get blank lines on some systems.

## writerow() {#writerow}
`writerow()` writes one list as one row. Call it once for each row.

## A worked example {#example}

```python
import csv

with open("scores.csv", "w", newline="") as file:
    writer = csv.writer(file)
    writer.writerow(["name", "score"])
    writer.writerow(["Ada", 9])

with open("scores.csv", newline="") as file:
    for row in csv.reader(file):
        print(row)

def load(path):
    with open(path) as file:
        return file.read()

try:
    load("missing.txt")
except FileNotFoundError:
    print("no such file")
```

The reader prints `['name', 'score']` and then `['Ada', '9']`. Notice the quotes around 9: it went in as a number and came back as text. The last part prints `no such file`. The function `load()` did not catch anything, so the error propagated to the code that called it.

## Why it can go wrong {#mistakes}
A common slip is adding up fields straight from the reader. `"9" + "8"` gives `"98"`, so wrap each field in `int()` first. Another is catching an error deep inside a function and doing nothing with it. The caller then believes all went well. Handle it where you can do something useful, and otherwise let it travel.

## Key points {#key-points}
- An uncaught exception moves from a function to its caller.
- A bare `raise` passes the current error on.
- Reading a missing file raises `FileNotFoundError`.
- CSV is a text table, and every field is read as a string.
- `csv.writer()` creates rows with `writerow()`.

You should now be able to follow an error through several calls and read or write a small table.
