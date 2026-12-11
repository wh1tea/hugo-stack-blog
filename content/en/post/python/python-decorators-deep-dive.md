---
title: Python Decorators in Depth
slug: python-decorators-deep-dive
date: 2026-04-20
description: How Python decorators work under the hood, with decorators that take arguments, functools.wraps, and the patterns that show up most often in real code.
tags:
  - decorator
  - advanced
categories:
  - python
---

A decorator wraps extra behaviour around a function without touching its body.

## What is a decorator?

A decorator is a callable that takes a function as its argument and returns a replacement function.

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
```

## Decorators that take arguments

When the decorator itself needs arguments, add one more layer:

```python
def repeat(n):
    def decorator(func):
        def wrapper(*args, **kwargs):
            for _ in range(n):
                func(*args, **kwargs)
        return wrapper
    return decorator

@repeat(3)
def greet(name):
    print(f"Hello, {name}!")

greet("World")
```

## Preserving metadata

Use `functools.wraps` to keep the original function's metadata:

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

print(my_function.__name__)   # my_function (not wrapper)
print(my_function.__doc__)    # My function docstring
```

## Common use cases

- Logging: record every call to a function automatically
- Timing: measure how long a function takes
- Permission checks: verify what the caller is allowed to do
- Caching: reuse a function's return value
- Retries: run the call again when it fails

## References

- [reorder_fm.py: batch-reordering Markdown front matter](reorder-fm.md): another small Python tool
- [Before programming](../tutorial/before-programming.md): which layer the Python environment lives in
