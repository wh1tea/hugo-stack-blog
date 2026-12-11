---
title: Functions, this and Arguments
slug: js-function-and-this
date: 2026-09-29T13:10:00+08:00
description: The four differences between arrow functions and normal functions, the four kinds of this binding and the rule that this is decided at definition time, plus default and rest parameters and the ASI pitfall of a return on its own line.
tags:
  - javascript
  - this
  - arrow-function
categories:
  - web
---

A function's pitfalls cluster in three places: who `this` belongs to, how arguments are collected, and how `return` is written.
None of the three throws when it goes wrong — the result just quietly changes, and "writing a method inside an object as an arrow function" is the easiest one to miss.

## Four differences between arrow functions and normal functions

Only the first of the four bites every day; the other three are "good to know"[^1].

### ① A different `this`

```js
const obj = {
  name: "Whale Girl",
  say() {
    console.log(this.name);
  },
  sayArrow: () => {
    console.log(this.name);
  },
};

obj.say(); // "Whale Girl"
obj.sayArrow(); // depends on the runtime environment, see the next section
```

A normal function's `this` is **"whoever calls me is who I am"**; an arrow function's `this` is **"which family I was born into is whose I am"**, and that never changes for life.

### ② Arrow functions have no `arguments` of their own

```js
function f() {
  console.log(arguments); // works, it is an array-like object
}

const g = () => {
  console.log(arguments); // reads the outer scope's arguments, ReferenceError if there is none
};
```

Note that `arguments` is array-like — it has `length` and indices but no `map` or `filter`. Modern code switches to rest parameters `...args` across the board, which give you a real array.

### ③ Arrow functions cannot be constructors

```js
const A = () => {};
new A(); // TypeError: A is not a constructor
```

### ④ Arrow functions have no `prototype`

```js
function f() {}
console.log(f.prototype); // {constructor: f}

const g = () => {};
console.log(g.prototype); // undefined
```

## What decides who `this` is

| Function type   | When `this` is fixed            | Decided by                                      |
| :-------------- | :-------------------------------------- | :---------------------------------------------- |
| Normal function | **at call time**                        | the object before the dot / what `call` passes |
| Arrow function  | **at definition time** (and never changes) | the `this` of the enclosing scope where it is defined |

So the `this` of `John.say()` is `John`, because in the call form the thing before the dot is exactly `John`; an arrow function ignores how it is called and looks only at where it is written.

### Why an arrow function inside an object prints a blank line

```js
const John = {
  name: "John",
  say() {
    console.log(this.name); // "John"
  },
  sayArrow: () => {
    console.log(this.name); // blank line
  },
};
```

An arrow function's `this` is the `this` of the scope **enclosing the object literal**, and has nothing to do with `John`.
In a plain `<script>` in the browser, that outer `this` is `window`, and `window.name` is a built-in property whose default value happens to be the empty string `""` — and `console.log("")` prints a blank line.

It is not `undefined`, and the arrow function is not "returning nothing": it is a coincidence of `window.name`. Check it:

```js
console.log(window.name); // ""
```

Change the environment and the conclusion changes:

| Environment                            | Outer `this`    | `this.name`   | Output      |
| :------------------------------------- | :-------------------- | :-------------------- | :---------- |
| Browser plain `<script>`        | `window`           | `""`              | blank line  |
| Browser ES Module / strict mode        | `undefined`        | throws `TypeError` | exception   |
| Node.js module scope                   | `module.exports`   | `undefined`       | `undefined` |

In strict mode the default value of `this` is `undefined` rather than `window`, which is one more reason to add `"use strict"` in a plain `<script>`; see [Strict mode and the scope chain](use-strict.md).

### The four kinds of binding

| Binding kind   | Written as                                          | `this`                                   |
| :------------- | :-------------------------------------------------- | :--------------------------------------------- |
| Default        | `fn()`                                              | `window` in non-strict mode, `undefined` in strict mode |
| Implicit       | `obj.fn()`                                          | `obj`                                     |
| Explicit       | `fn.call(obj)` / `fn.apply(obj)` / `fn.bind(obj)()` | `obj`                                     |
| Arrow function | any form                                            | the outer `this` at the definition site, unchangeable |

`new fn()` is a fifth kind of binding and belongs to the object-oriented topic.

`call` and `apply` differ only in how arguments are passed (`apply` takes an array), and both run immediately; `bind` does not run anything and returns a new function with `this` already fixed:

```js
function greet(greeting, punct) {
  console.log(greeting + ", " + this.name + punct);
}
const user = { name: "Whale Girl" };

greet.call(user, "Hello", "!"); // Hello, Whale Girl!
greet.apply(user, ["Hello", "!"]); // same as above
const bound = greet.bind(user, "Hello");
bound("!"); // Hello, Whale Girl!
```

### The one-line rule

**Do not write an object's methods as arrow functions**, unless you explicitly need it to capture the outer `this` — the typical case being a `setTimeout` callback that should keep using the enclosing `this`[^2].

## Arguments: defaults, rest parameters and spread

```js
function greet(name = "Nameless Whale") {
  return "Hello, " + name;
}
greet(); // "Hello, Nameless Whale"
greet("Master"); // "Hello, Master"

function sum(...nums) {
  return nums.reduce((a, b) => a + b, 0);
}
sum(1, 2, 3, 4); // 10
```

`...` is one symbol whose meaning depends on position: in a parameter list it collects, anywhere else it spreads.

```js
const arr = [1, 2, 3];
console.log(...arr); // 1 2 3
const copy = [...arr]; // copy an array
const merged = [...arr, 4, 5]; // merge
const obj2 = { ...obj1, x: 1 }; // copy / merge objects
```

## Return values and the ASI pitfall

The rule is short: with no `return`, or with nothing after `return`, the function returns `undefined`; whatever follows `return` is returned, and the code after it never runs.

```js
function f() {
  // note: the semicolon after return is deliberately omitted
  return
  42; // this line never runs
}
f(); // undefined
```

The cause is **automatic semicolon insertion (ASI)**: JS inserts a semicolon at the line break after `return`, the function returns `undefined` on the spot, and `42` becomes dead code that never runs.
So the value of `return` has to sit on the same line as `return`.

## Immediately invoked function expressions (IIFE)

```js
(function () {
  console.log("I run immediately");
})();

(() => {
  console.log("arrow version");
})();
```

They do one thing: create an isolated scope and avoid polluting the global one. Block scope and ES Modules have mostly replaced them, and you only meet them in old code — the [counter](counter.md) uses one together with a closure to privatise state, which is exactly that pattern.

## Conclusion

Before writing a function, ask who the `this` is for: if it is for the caller, write a normal function; if it should follow the enclosing scope, write an arrow function.
When reading someone else's code, a `return` on its own line or an object method written as an arrow function are the two things to suspect first.

[^1]: [MDN Arrow functions](https://developer.mozilla.org/zh-CN/docs/Web/JavaScript/Reference/Functions/Arrow_functions) the specification of the four restrictions

[^2]: [MDN this](https://developer.mozilla.org/zh-CN/docs/Web/JavaScript/Reference/Operators/this) binding rules and the default value in strict mode
