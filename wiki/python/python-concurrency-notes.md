# Python Concurrency Notes

> **Source Reference:** Real Python — Concurrency in Python (`https://realpython.com/python-concurrency/`)

---

## 1. Preemptive vs. Cooperative Multitasking

Different concurrency models determine how threads, tasks, or processes take turns executing:

* **Preemptive Multitasking (`threading`, `multiprocessing`):**
  * The operating system (OS) knows about each thread or process and can interrupt it **at any time** to switch to another one.
  * **Pros:** The code inside the thread does not need any special syntax to trigger a context switch.
  * **Cons:** Because a switch can occur at *any time*—even in the middle of a single Python statement like `x = x + 1` (which compiles to multiple low-level bytecode instructions)—race conditions and synchronization bugs can occur.
* **Cooperative Multitasking (`asyncio`):**
  * Tasks cooperate by explicitly announcing when they are ready to yield control, without OS involvement.
  * **Pros:** Execution flow is easier to reason about because a task is never swapped out mid-statement unless that statement is explicitly marked (e.g., with `await`).
  * **Cons:** Requires upfront code structure changes (`async`/`await` syntax and async-compatible libraries).

### Concurrency Models Comparison

| Python Module | CPU | Multitasking | Switching Decision |
| :--- | :--- | :--- | :--- |
| `asyncio` | One | Cooperative | The tasks decide when to give up control. |
| `threading` | One | Preemptive | The operating system decides when to switch tasks external to Python. |
| `multiprocessing` | Many | Preemptive | The processes all run at the same time on different processors. |

---

## 2. I/O-Bound Tasks

I/O-bound programs spend most of their time waiting for external resources (such as network requests or disk reads).

### Execution Approaches & Timings

1. **Synchronous (Non-Concurrent):**
   * Downloads sites sequentially one by one (~14 seconds).
2. **Multi-Threaded (`threading`):**
   * Reduces total execution time to **~3 seconds**.
   * Requires more bookkeeping than `asyncio` (for example, using `threading.local()` to give each thread its own `requests.Session` instance).
3. **Asynchronous (`asyncio`):**
   * Reduces total execution time to **~0.5 seconds**.
   * Works similarly to multithreading by overlapping I/O wait times, but runs on a **single thread** with much lower context-switching overhead.
4. **Multiprocessing (`multiprocessing`):**
   * Does not run any faster than threading (~3.4 seconds), as waiting on I/O does not benefit significantly from multiple CPU cores.

### Multi-Threaded Example (`ThreadPoolExecutor`)

```python
import threading
import time
from concurrent.futures import ThreadPoolExecutor
import requests

thread_local = threading.local()


def main():
    sites = [
        "https://www.jython.org",
        "http://olympus.realpython.org/dice",
    ] * 80
    start_time = time.perf_counter()
    download_all_sites(sites)
    duration = time.perf_counter() - start_time
    print(f"Downloaded {len(sites)} sites in {duration} seconds")


def download_all_sites(sites):
    with ThreadPoolExecutor(max_workers=5) as executor:
        executor.map(download_site, sites)


def download_site(url):
    session = get_session_for_thread()
    with session.get(url) as response:
        print(f"Read {len(response.content)} bytes from {url}")


def get_session_for_thread():
    if not hasattr(thread_local, "session"):
        thread_local.session = requests.Session()
    return thread_local.session
```

#### Anatomy of `ThreadPoolExecutor`

* **Thread:** An individual flow (train) of execution.
* **Pool:** A managed group of worker threads created to run tasks concurrently.
* **Executor:** The controller that schedules how and when each thread in the pool executes submitted tasks.

### Execution Timing Flows (I/O-Bound)

* **Multi-Threaded Flow:** Multiple threads (`Thread 1`, `Thread 2`, `Thread 3`) perform brief CPU work to initiate `Request 1`, `Request 2`, and `Request 3`, overlap their I/O waiting periods, and resume CPU processing on separate threads as each response returns.
* **Asyncio Flow:** A **single thread** initiates `Request 1`, `Request 2`, and `Request 3` back-to-back, overlaps all I/O waiting periods, and processes all responses within that same thread once they arrive.

---

## 3. CPU-Bound Tasks

CPU-bound programs spend most of their time performing heavy computations on the processor without waiting for external I/O.

* **Synchronous:** Takes a long time running sequentially on a single core.
* **Multi-Threaded & Asyncio:** Take *even longer* than synchronous code due to single-CPU contention and context-switching overhead across threads or coroutines.
* **Multiprocessing:** Achieves the fastest performance via **true parallelism**, running independent Python interpreters simultaneously across multiple CPU cores.

### Multiprocessing Architecture

```text
+-------------------------------------------------------------------+
| Python Interpreter #1                                             |
|   [CPU Processing] ---> [I/O Wait: Req 1] ---> [CPU] ---> ...     |
+-------------------------------------------------------------------+
| Python Interpreter #2                                             |
|   [CPU Processing] ---> [I/O Wait: Req 1] ---> [CPU] ---> ...     |
+-------------------------------------------------------------------+
| Python Interpreter #3                                             |
|   [CPU Processing] ---> [I/O Wait: Req 1] ---> [CPU] ---> ...     |
+-------------------------------------------------------------------+
```

Each process runs its own separate Python interpreter on a distinct CPU core, bypassing Global Interpreter Lock (GIL) contention for parallel execution.

---

## 4. Benchmark Summary (I/O-Bound vs. CPU-Bound)

| Approach | I/O-Bound Execution Time | CPU-Bound Execution Time | Notes |
| :--- | :--- | :--- | :--- |
| **Non-Concurrent (Sync)** | `14.3s` | `35.4s` | Runs sequentially on a single thread/process. |
| **Threading (`5 workers`)** | `3.2s` | `39.9s` | Great for I/O; slower than sync on CPU-bound tasks due to thread switching. |
| **Asyncio** | `0.49s` | `86.5s` | Fastest for I/O (many lightweight coroutines share 1 thread); slowest for CPU-bound work. |
| **Multiprocessing (`4 processes`)** | `3.4s` | `10.0s` | Best for CPU-bound tasks via true multi-core parallelism. |

> **Note on `asyncio` I/O Visualization:** Although simplified diagrams often display 5 tasks, `io_asyncio.py` actually spawns many lightweight coroutines concurrently (e.g., handling 16+ I/O jobs simultaneously) so total active work is spread across all tasks.
