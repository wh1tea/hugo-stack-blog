---
title: Python 装饰器：从语法糖到带参数装饰器
slug: python-decorators-deep-dive
date: 2026-04-20
description: 从 @ 语法糖、闭包与参数透传，到带参数的装饰器、functools.wraps、多装饰器顺序与常见坑，配可运行示例。
tags:
  - decorator
  - advanced
categories:
  - python
---

装饰器让你在不改动函数体的前提下，给函数套上一层可复用的行为：日志、计时、重试、权限检查都靠它。这篇从 `@` 语法糖和闭包讲起，写到带参数的装饰器、`functools.wraps`、多装饰器执行顺序，以及手写装饰器最容易踩的几个坑。

## 装饰器是函数替换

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

运行输出：

```text
Something is happening before the function is called.
Hello!
Something is happening after the function is called.
wrapper
```

`@my_decorator` 等价于 `say_hello = my_decorator(say_hello)`：装饰器接收原函数，返回一个新的可调用对象，再绑定回原来的名字。`wrapper` 里能访问外层的 `func`，靠的是闭包。

最后一行输出是 `wrapper` 而不是 `say_hello`，说明原函数的元信息已经被替换掉了，后面的 `functools.wraps` 专门处理这个问题。

## 透传参数与返回值

上面的 `wrapper()` 只接受零个参数，也没有把 `func()` 的返回值交回去，换成带参数的函数就会直接报错。通用的 wrapper 要接收 `*args, **kwargs` 并返回原函数的返回值，来看一个计时器：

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

输出类似：

```text
slow_add took 0.20xxs
3
```

`*args, **kwargs` 把调用方传来的参数原样转交给原函数，`return result` 保证调用方拿到的不是 `None`。这两处是手写装饰器最常漏的地方。

## 带参数的装饰器

`@repeat(3)` 带了括号，意味着先执行 `repeat(3)` 得到一个真正的装饰器，再用它去装饰函数，所以需要三层函数：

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

输出：

```text
Hello, World!
Hello, World!
Hello, World!
World
```

`@repeat(3)` 等价于 `greet = repeat(3)(greet)`：最外层 `repeat(n)` 保存参数，中间 `decorator(func)` 接收被装饰的函数，最内层 `wrapper` 才是每次调用真正执行的部分。`n` 被闭包保留在 wrapper 里，同一次装饰的每次调用共享它。

## 用 functools.wraps 保留元信息

没有额外处理时，被装饰函数的 `__name__`、`__doc__` 都变成了 wrapper 的。调试、日志、文档生成以及按签名工作的框架都会读这些元信息，`functools.wraps` 用来把原函数的信息复制到 wrapper 上：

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
print(my_function.__wrapped__)  # 原函数 my_function 本身
```

`@wraps(func)` 写在 `def wrapper` 上方，只影响 wrapper 的元信息，不改变调用结果。它还会设置 `__wrapped__` 指回原函数，`inspect.signature(my_function)` 可以沿这条链读到原函数的签名。实际项目里的自定义装饰器，除非有特殊理由，都应该带上它。

## 多个装饰器的顺序

叠加多个装饰器时，离函数最近的先被应用；调用时则从最外层开始往里走：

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

输出：

```text
before
work
after
```

这段装饰器写法等价于 `work = add_before(add_after(work))`：`add_after` 先包住 `work`，`add_before` 再包住结果；执行时最外层的 `add_before` 先打印 `before`，然后才是 `work`，最后才是 `add_after` 的 `after`。可以把它想成洋葱，从外到内进入，再按原路返回。

## 常见坑

- **忘了返回原函数结果**：wrapper 里只写 `func(*args, **kwargs)` 而没有 `return`，调用方得到的是 `None`。
- **wrapper 不接受参数**：写成 `def wrapper():` 后，被装饰函数一旦有参数就会抛 `TypeError`，统一用 `*args, **kwargs` 透传。
- **漏掉 `@wraps(func)`**：函数名、文档字符串和签名都变成 wrapper 的，排查问题时很有迷惑性。
- **装饰 `async def` 时忘了 `await`**：wrapper 也写成 `async def`，并 `await func(*args, **kwargs)`，否则拿到的只是协程对象。

异步函数的最小写法：

```python
from functools import wraps

def traced(func):
    @wraps(func)
    async def wrapper(*args, **kwargs):
        print(f"calling {func.__name__}")
        return await func(*args, **kwargs)
    return wrapper
```

## 常见应用场景

| 场景       | 说明                                                         |
| :--------- | :----------------------------------------------------------- |
| 日志与审计 | 在调用前后记录函数名与参数                                   |
| 性能计时   | 统计函数耗时，示例见上文 `timer`                             |
| 重试       | 捕获异常后按次数或退避策略重新调用                           |
| 权限检查   | 调用前校验身份或角色，不通过时抛异常                         |
| 缓存       | 标准库已内置 `functools.cache` 与 `functools.lru_cache`      |

`@property`、`@staticmethod`、`@classmethod` 也都是装饰器，只是它们由 Python 内置提供。写自己的装饰器之前，先看看标准库有没有现成实现，能省掉不少边界情况。

## 结语

装饰器的核心只有两点：函数是一等对象，闭包能保存外层状态。写的时候记住透传 `*args, **kwargs`、返回原函数结果、加上 `@wraps(func)`；需要配置参数时再套一层函数即可。

## 延伸阅读

- [reorder_fm.py：批量重排 Markdown Front Matter](reorder-fm.md)：一个实际使用 Python 的小工具
- [在编程之前](../tutorial/before-programming.md)：Python 环境装在哪一层
