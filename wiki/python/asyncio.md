# Python `asyncio` Notes

https://realpython.com/async-io-python/#a-first-look-at-async-io

## Concurrency Models in Python

| Paradigm | Execution Style | Standard Packages |
| :--- | :--- | :--- |
| **Multiprocessing** | Parallel programming running across different cores | `multiprocessing`, `concurrent.futures` |
| **Threading** | Concurrent interleaving | `threading` |
| **Async I/O** | Concurrent interleaving | `asyncio` |

> **Note:** Python has a Global Interpreter Lock (GIL), which executes Python bytecode on only one thread at a time.

---

## Async I/O Core Concepts

1. **Asynchronous routines** can *pause* their execution while waiting for a result (almost invariably I/O or network operations) and allow other routines to run in the meantime → **Coroutine**.
2. **Asynchronous code** facilitates the concurrent execution of tasks by coordinating asynchronous routines → **Event loop** (which runs other coroutines while one is suspended).

Time savings (compared to synchronous execution) come from suspending a routine while it waits and running others in the meantime, instead of wasting time being blocked.

---

## Basic Example

```python
import asyncio

async def count():
    print("One")
    await asyncio.sleep(1)  # Suspend count, simulate waiting for I/O
    print("Two")
    await asyncio.sleep(1)  # Suspend count, simulate waiting for I/O

async def main():
    await asyncio.gather(count(), count(), count())  # Manage three coroutines

asyncio.run(main())
```

### Execution Trace

When run, each coroutine suspends at `await asyncio.sleep(1)`, allowing the event loop to switch between them:

```text
One → suspend, wait
One → suspend, wait
One → suspend, wait
Two → suspend, wait
Two → suspend, wait
Two → suspend, wait
```

*(In the original notes, each `count()` cycle is traced sequentially as `One → suspend, wait` followed by `Two → suspend, wait` across the three coroutines; in actual `asyncio.gather()` execution, all three reach the first `await` and print `One` before any prints `Two`.)*

![Synchronous vs. Asynchronous Execution](image1.png)

---

## Key `asyncio` Syntax Constructs

* **`async def`** introduces either a coroutine function or an [asynchronous generator](https://realpython.com/ref/glossary/asynchronous-generator/).
  * *Note:* `asyncio` can be used to define generators (see [Async Iterators, Loops, and Comprehensions](#async-iterators-loops-and-comprehensions) below), e.g., in a producer–consumer pattern.
* **`async with`** and **`async for`** introduce asynchronous `with` statements and `for` loops, respectively → control the behavior of running coroutines and provide structural variety.
* **`await`** suspends the execution of the surrounding coroutine and passes control back to the event loop:

```python
async def g():
    result = await f()  # Pause and come back to g() when f() returns
    return result
```

---

## The Async I/O Event Loop

In asynchronous programming, an event loop is like an [infinite loop](https://realpython.com/python-while-loop/) that monitors coroutines, checks what is idle, and looks for tasks that can be executed in the meantime. It wakes up an idle coroutine as soon as whatever that coroutine is waiting for becomes available.

The recommended way to start an event loop in modern Python is to use [`asyncio.run()`](https://docs.python.org/3/library/asyncio-runner.html). This function creates the event loop, runs tasks until they complete, and closes the loop. You cannot call `asyncio.run()` when another async event loop is already running in the same thread.

---

## Common Async I/O Programming Patterns

* **Coroutine chaining**
  * `C1 → P1`, `C2 → P2`, `C3 → P3` (execution order is not fixed in advance; it depends on how long `C1`, `C2`, and `C3` wait on I/O or network conditions).
* **Coroutine and Queue**
  * Produce to a queue and consume from the queue.
  * The consumer and producer are not linked directly.

---

## Async Iterators, Loops, and Comprehensions

Python provides the `async for` construct to iterate over an [asynchronous iterator](https://realpython.com/ref/glossary/asynchronous-iterator/). An asynchronous iterator lets you iterate over asynchronously generated data; while the loop runs, it yields control back to the event loop so other async tasks can run.

```python
import asyncio

async def powers_of_two(stop=10):
    exponent = 0
    while exponent < stop:
        yield 2**exponent
        exponent += 1
        await asyncio.sleep(0.2)  # Simulate some asynchronous work

async def main():
    g = []
    async for i in powers_of_two(5):
        g.append(i)
    print(g)

    f = [j async for j in powers_of_two(5) if not (j // 3 % 5)]
    print(f)

asyncio.run(main())
```

**Output:**

```text
[1, 2, 4, 8, 16]
[1, 2, 16]
```

There is a crucial distinction between synchronous and asynchronous generators, loops, and comprehensions: their asynchronous counterparts do not inherently make [iteration](https://realpython.com/ref/glossary/iteration/) concurrent. Instead, they allow the event loop to run other tasks between iterations when you explicitly yield control using `await`. The iteration itself remains sequential unless you introduce concurrency with `asyncio.gather()`.
