# Library Manager

A small program that lends books, magazines and DVDs to library members.

## How to run

    python3 main.py

On Windows, use `python main.py`. It needs Python 3.12 or later and no extra packages.

## Files

- `models.py`: `LibraryItem` (abstract), `Book`, `Magazine`, `DVD` and `Member`
- `main.py`: a demo of every feature
- `output.txt`: the console output of the final run

## Late fees

| Item | Per day | 3 days late |
| --- | --- | --- |
| Book | Rs 2 | Rs 6 |
| Magazine | Rs 1 | Rs 3 |
| DVD | Rs 5 | Rs 15 |

## Reflection

### 1. Why is `LibraryItem` abstract, and what happens if `DVD` forgets to write `late_fee()`?

`LibraryItem` is abstract because the library only lends real books, magazines and DVDs, and there is no single late fee that fits a general "item". Marking `late_fee()` with `@abstractmethod` forces every child class to define its own. If `DVD` left it out, the class itself would load, but creating a `DVD` object would raise a `TypeError`.

### 2. What happens when you read `item.__available` from outside the class, and why do we use `is_available()` instead?

Python raises an `AttributeError`, because it renames the attribute to `_LibraryItem__available` inside the class. `is_available()` lets other code read the value without depending on that private name. Changes go through `mark_borrowed()` and `mark_returned()`, so the status is not altered by accident.

### 3. What is the difference between `LibraryItem.total_items` and `self.title`?

`total_items` is a class attribute: there is one copy, shared by every item, and it counts all the items created. `self.title` is an instance attribute, so each object has its own value. Creating a new book raises the shared total by 1 but does not change any other item's title.
