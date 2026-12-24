---
title: Python Decorators in Depth
slug: python-decorators-deep-dive
date: 2026-04-20
description: From the @ syntax, closures and argument forwarding to decorators with arguments, functools.wraps, decorator ordering and common pitfalls, with runnable examples.
tags:
  - decorator
  - advanced
categories:
  - python
---

A decorator adds reusable behaviour around a function without touching its body: logging, timing, retries and permission checks all rely on it. This article starts from the `@` syntax and closures, then moves on to decorators with arguments, `functools.wraps`, execution order and the mistakes people make most often when writing their own.

## A decorator replaces the function

```python
def my_decorator(func):
    def wrapper():
        print("Something is happening before the function is called.")
        func()
        print("Something is happening after the function is called.")
    return wrapper

@my_decorator
def say_hello():
    print("Hello!")

say_hello()
print(say_hello.__name__)
```

Output:

```text
Something is happening before the function is called.
Hello!
Something is happening after the function is called.
wrapper
```

`@my_decorator` is the same as `say_hello = my_decorator(say_hello)`: the decorator receives the original function, returns a new callable, and that callable is bound back to the original name. The wrapper can reach the outer `func` because of a closure.

The last line prints `wrapper`, not `say_hello`: the original function's metadata has been replaced. `functools.wraps` fixes this later.

## Forward arguments and return values

The `wrapper()` above takes no arguments and never returns what `func()` returns, so it breaks as soon as the decorated function has parameters. A general wrapper accepts `*args, **kwargs` and returns the original result. Here is a timer:

```python
import time

def timer(func):
    def wrapper(*args, **kwargs):
        start = time.perf_counter()
        result = func(*args, **kwargs)
        elapsed = time.perf_counter() - start
        print(f"{func.__name__} took {elapsed:.4f}s")
        return result
    return wrapper

@timer
def slow_add(a, b):
    time.sleep(0.2)
    return a + b

print(slow_add(1, 2))
```

Output looks like:

```text
slow_add took 0.20xxs
3
```

`*args, **kwargs` forwards whatever the caller passed straight to the original function, and `return result` makes sure the caller does not get `None`. These are the two things hand-written decorators most often get wrong.

## Decorators that take arguments

`@repeat(3)` has parentheses, which means Python first calls `repeat(3)` to get the real decorator, then applies that decorator to the function. That takes three layers:

```python
def repeat(n):
    def decorator(func):
        def wrapper(*args, **kwargs):
            result = None
            for _ in range(n):
                result = func(*args, **kwargs)
            return result
        return wrapper
    return decorator

@repeat(3)
def greet(name):
    print(f"Hello, {name}!")
    return name

print(greet("World"))
```

Output:

```text
Hello, World!
Hello, World!
Hello, World!
World
```

`@repeat(3)` equals `greet = repeat(3)(greet)`: the outer `repeat(n)` stores the argument, the middle `decorator(func)` receives the function, and the inner `wrapper` is what actually runs on each call. `n` stays alive in the closure, shared by every call of the same decorated function.

## Keep metadata with functools.wraps

Without extra work, the decorated function's `__name__` and `__doc__` become the wrapper's. Debuggers, logs, documentation tools and frameworks that inspect signatures all read these, and `functools.wraps` copies the original metadata onto the wrapper:

```python
from functools import wraps

def my_decorator(func):
    @wraps(func)
    def wrapper(*args, **kwargs):
        """Wrapper function"""
        print("Before call")
        return func(*args, **kwargs)
    return wrapper

@my_decorator
def my_function():
    """My function docstring"""
    pass

print(my_function.__name__)     # my_function
print(my_function.__doc__)      # My function docstring
print(my_function.__wrapped__)  # the original my_function
```

`@wraps(func)` goes above `def wrapper` and only affects the wrapper's metadata; it does not change what the call returns. It also sets `__wrapped__` to the original function, so `inspect.signature(my_function)` follows that chain and sees the original signature. Custom decorators in real projects should include it unless there is a specific reason not to.

## Order of multiple decorators

When several decorators are stacked, the one closest to the function is applied first; at call time execution starts from the outermost wrapper:

```python
def add_before(func):
    def wrapper(*args, **kwargs):
        print("before")
        return func(*args, **kwargs)
    return wrapper

def add_after(func):
    def wrapper(*args, **kwargs):
        result = func(*args, **kwargs)
        print("after")
        return result
    return wrapper

@add_before
@add_after
def work():
    print("work")

work()
```

Output:

```text
before
work
after
```

This is equivalent to `work = add_before(add_after(work))`: `add_after` wraps `work` first, then `add_before` wraps the result. At call time `add_before` prints `before`, then `work` runs, then `add_after` prints `after`. Think of it like an onion: enter from the outside, leave along the same path.

## Common pitfalls

- **Forgetting to return the result**: calling `func(*args, **kwargs)` without `return` makes the decorated function return `None`.
- **A wrapper that takes no arguments**: `def wrapper():` raises `TypeError` as soon as the decorated function has parameters; always forward `*args, **kwargs`.
- **Omitting `@wraps(func)`**: the function name, docstring and signature turn into the wrapper's, which is confusing when debugging.
- **Decorating `async def` without `await`**: make the wrapper `async def` and `await func(*args, **kwargs)`, otherwise you only get a coroutine object back.

A minimal async wrapper:

```python
from functools import wraps

def traced(func):
    @wraps(func)
    async def wrapper(*args, **kwargs):
        print(f"calling {func.__name__}")
        return await func(*args, **kwargs)
    return wrapper
```

## Common use cases

| Case               | What it does                                                |
| :----------------- | :---------------------------------------------------------- |
| Logging and audit  | Record function name and arguments before and after a call  |
| Timing             | Measure how long a function runs; see `timer` above         |
| Retries            | Catch an exception and call again with count or backoff     |
| Permission checks  | Verify identity or role before the call; raise on failure   |
| Caching            | The standard library ships `functools.cache` and `lru_cache` |

`@property`, `@staticmethod` and `@classmethod` are decorators too, just built into Python. Before writing your own, check whether the standard library already has one; it saves a lot of edge cases.

## Conclusion

A decorator comes down to two ideas: functions are first-class objects, and closures keep outer state alive. When writing one, forward `*args, **kwargs`, return the original result, and add `@wraps(func)`; when the decorator itself needs configuration, add one more layer of function.

## References

- [reorder_fm.py: batch-reordering Markdown front matter](reorder-fm.md): a small real-world Python tool
- [Before programming](../tutorial/before-programming.md): which layer the Python environment lives in
