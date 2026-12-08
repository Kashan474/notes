# P4 Study Notes: Core Python Self-Check, pytest, async Preview

**Date:** 8 Dec 2026 | **Time:** 4 h (09:00-13:00) | **Python:** 3.12 | **Shell:** PowerShell

**Done when:** one pytest test passes, and you can explain async/await in your own words.

| Block | Minutes | Task |
|---|---|---|
| 1 | 60 | Core Python review (sections 1-5) |
| 2 | 30 | pytest (section 6) |
| 3 | 30 | async preview (section 7) |
| 4 | 90 | Practice program (section 9) |
| 5 | 30 | Self-check, notes, commit |

---

## 0. Setup

```powershell
uv init p4-python-check --python 3.12
cd p4-python-check
uv add --dev pytest
Add-Content .gitignore "`n.env"
```

Create files in VS Code (UTF-8). Run scripts with `uv run python file.py`.

## 1. Functions

A **function** is a named block of code that takes inputs and returns a result.

```python
def total_fee(monthly: int, months: int = 1) -> int:
    if months < 1:
        raise ValueError("months must be at least 1")
    return monthly * months

print(total_fee(3000))            # 3000
print(total_fee(3000, months=3))  # 9000
```

- `monthly: int` and `-> int` are **type hints**. Python does not enforce them.
- `return` gives a value back. `print` only shows it.
- Never use a list or dict as a default value. Use `None`, then create it inside.

## 2. Dicts and lists

```python
student = {"name": "Ali", "marks": [70, 85]}
print(student["name"])           # KeyError if missing
print(student.get("city", "-"))  # safe default

for key, value in student.items():
    print(key, value)

passed = [m for m in student["marks"] if m >= 80]  # list comprehension
```

## 3. Classes

A **class** is a blueprint. An **object** is one thing built from it.

```python
class Course:
    def __init__(self, title: str, seats: int) -> None:
        self.title = title
        self.seats = seats

    def enroll(self) -> int:
        if self.seats == 0:
            raise ValueError("course is full")
        self.seats -= 1
        return self.seats

c = Course("Python", 2)
print(c.enroll())  # 1
```

`__init__` runs when the object is created. `self` is that object.

## 4. Errors (try/except)

```python
def to_int(text: str) -> int | None:
    try:
        number = int(text)
    except ValueError:
        return None
    else:
        return number      # runs only if no error
    finally:
        print("checked")   # always runs

print(to_int("12"), to_int("abc"))
```

- Catch the specific error. Avoid a bare `except:`.
- Use `raise` when your own rule is broken.
- Read a traceback from the **bottom**: error type first, then the line.

## 5. JSON

**JSON** is a text format for data.

| Function | Direction |
|---|---|
| `json.load(file)` | file to Python |
| `json.loads(text)` | string to Python |
| `json.dump(obj, file)` | Python to file |
| `json.dumps(obj)` | Python to string |

```python
import json
from pathlib import Path

path = Path("demo.json")
path.write_text(json.dumps([{"id": 1, "paid": True}]), encoding="utf-8")
data = json.loads(path.read_text(encoding="utf-8"))
print(data[0]["paid"])  # True
```

Errors to expect: `FileNotFoundError`, `json.JSONDecodeError`.

## 6. pytest

A **test** is code that checks other code. pytest finds files named `test_*.py` and functions named `test_*`.

`fees.py`
```python
def discount(fee: int, percent: int) -> int:
    if not 0 <= percent <= 100:
        raise ValueError("percent must be 0-100")
    return fee - fee * percent // 100
```

`test_fees.py`
```python
import pytest

from fees import discount

def test_discount_applies():
    assert discount(1000, 10) == 900

def test_bad_percent_is_rejected():
    with pytest.raises(ValueError):
        discount(1000, 150)
```

```powershell
uv run pytest -v
```

| Output | Meaning |
|---|---|
| `PASSED` | assert was true |
| `FAILED` | assert was false or code raised; read the lines marked `E` |
| `collected 0 items` | file or function name is wrong |

Pattern: **Arrange** (prepare data), **Act** (call), **Assert** (check).

## 7. async/await (preview only)

- A **coroutine** is a function defined with `async def`.
- `await` pauses this coroutine until a result is ready, so others can run.
- The **event loop** is the manager that switches between them.
- It helps with **waiting** (APIs, database), not heavy calculation.

```python
import asyncio
import time

async def fetch(name: str, seconds: int) -> str:
    await asyncio.sleep(seconds)  # pretend network wait
    return f"{name} done"

async def main() -> None:
    start = time.perf_counter()
    results = await asyncio.gather(fetch("A", 2), fetch("B", 2))
    print(results, f"{time.perf_counter() - start:.1f}s")

asyncio.run(main())
```

It takes about 2 s, not 4 s, because both waits overlap.

**Type it yourself:** replace `gather` with two separate `await` lines. Predict the time before running.

Common mistakes: calling `fetch()` without `await`; using `time.sleep` inside `async def` (it blocks everything).

## 8. Link to your n8n knowledge

| n8n | Python |
|---|---|
| Item JSON | dict |
| Code node | function |
| Error branch | try/except |
| Pinned test data | pytest input |

## 9. Practice (write this yourself)

**Task:** read `inquiries.json`, process it with a class and functions, handle errors, add one passing test.

Use invented data only. No real student names or numbers.

`inquiries.json`
```json
[
  {"name": "Student A", "course": "Python", "message": "What is the fee?"},
  {"name": "Student B", "course": "", "message": "Admission open?"}
]
```

`inquiries.py` (skeleton)
```python
import json
from pathlib import Path


class Inquiry:
    def __init__(self, name: str, course: str, message: str) -> None:
        ...  # TODO: store values

    def is_valid(self) -> bool:
        ...  # TODO: name and course must not be blank


def load_inquiries(path: Path) -> list[Inquiry]:
    ...  # TODO: read JSON; handle missing file and bad JSON


def count_by_course(items: list[Inquiry]) -> dict[str, int]:
    ...  # TODO: count valid inquiries only


if __name__ == "__main__":
    ...  # TODO: load, count, print
```

Hints:
1. `Inquiry(**row)` turns a dict into arguments.
2. `counts.get(key, 0) + 1`
3. `"   ".strip()` gives an empty string.
4. Decide what a missing file should do: return `[]` or raise a clear error. Write the reason in your README.

Then write `test_inquiries.py`. Required: one test for `count_by_course`. Stretch: bad JSON using pytest's `tmp_path`.

**Stuck rule:** 45 minutes, write the exact error and what you tried, search, then ask.

## 10. Self-check (answer without looking)

1. Difference between `return` and `print`?
2. When do you use `.get()` instead of `[]`?
3. What is `self`?
4. Why not use a bare `except:`?
5. `json.load` vs `json.loads`?
6. How does pytest find tests?
7. Explain async/await in 3 sentences.
8. When does async not help?

**Verdict:** if you cannot write section 9 without copying, or miss 3 or more questions, mark core Python as shaky and write down which topics.

## 11. Commit

Create an empty public repo `p4-python-check` on GitHub, then:

```powershell
uv run pytest -v
git add .
git status        # confirm no .env and no .venv
git commit -m "P4: inquiry processor with pytest test"
git branch -M main
git remote add origin https://github.com/Kashan474/p4-python-check.git
git push -u origin main
```

## 12. My notes

- What stalled me:
- async/await in my words:
- Weak topics:
- First task for Day 1:

## Resources

- https://docs.pytest.org/en/stable/getting-started.html
- https://docs.python.org/3/library/asyncio-task.html
- https://docs.python.org/3/tutorial/classes.html
- https://docs.python.org/3/library/json.html
- https://docs.astral.sh/uv/
