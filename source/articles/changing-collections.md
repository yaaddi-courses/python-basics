# Changing lists, sets and dictionaries

**Covers:** index(), del, remove(), discard(), values()

## What problem does this solve? {#overview}
Collections rarely stay the same. You need to find where something is, take it out, or look only at the stored values. Python offers several tools that sound alike and behave differently. The difference is usually about position versus value, and about what happens when the thing is missing.

## index() {#index}
`index()` tells you the position of the first item equal to the value you give. Positions start at 0. If the value appears twice, you get the earlier one. If it is not there at all, Python raises an error, so check with `in` first when you are not sure.

## del {#del}
`del` is a statement, not a method, so it has no brackets after it. `del items[0]` removes the item at position 0. `del items[1:3]` removes a whole slice. It also removes a key and its value from a dictionary. It gives nothing back. If you want the removed item, use `pop()` instead.

## remove() {#remove}
`remove()` takes out an item by its value. On a list it removes only the first match. On a set it removes the one copy there can be. In both cases a missing value is an error.

## discard() {#discard}
`discard()` belongs to sets. It removes a value if it is there and stays quiet if it is not. Choose it when a missing value is perfectly fine, and choose `remove()` when a missing value would mean something went wrong and you want to hear about it.

## values() {#values}
A dictionary stores pairs. `values()` gives you only the right-hand halves, `keys()` only the left-hand ones, and `items()` both together. The `in` test on a dictionary looks at keys, so to search the values you have to ask for them: `"tea" in menu.values()`.

## A worked example {#example}

```python
queue = ["ann", "bo", "ann", "cy"]
print(queue.index("ann"))
queue.remove("ann")
print(queue)
del queue[0]
print(queue)

tags = {"new", "sale"}
tags.discard("old")
tags.remove("new")
print(tags)

stock = {"tea": 2, "rice": 5}
print(sum(stock.values()))
del stock["tea"]
print(stock)
```

The first print shows `0`. Removing by value takes only the first "ann", leaving `['bo', 'ann', 'cy']`. Deleting position 0 then takes "bo". In the set, discarding "old" does nothing, and removing "new" leaves `{'sale'}`. The values add up to `7`, and after `del` only the rice remains.

## Why it can go wrong {#mistakes}
A frequent mix-up is `del items[2]` against `items.remove(2)`. The first removes whatever sits at position 2. The second hunts for the value 2. Another trap is removing items from a list while looping over that same list, which makes the loop skip some of them. Build a new list instead.

One last habit helps. Before you remove anything, say out loud whether you know its position or its value. That single question picks the tool for you, and it takes only a second.

## Key points {#key-points}
- `index()` returns the first position and fails if the value is missing.
- `del` works by position or key and returns nothing.
- `remove()` works by value and fails if it is missing.
- `discard()` is the forgiving version for sets.
- `values()` shows what a dictionary stores, without the keys.

You should now be able to choose between removing by position and removing by value, and to say which calls can raise an error.
