---
title: JS Type Detection and Type Conversion
slug: js-type-conversion
date: 2026-09-28T12:45:00+08:00
description: The seven primitive types of JS, the eight return values of typeof and three ways to detect types, plus complete rule tables for explicit and implicit conversion and the pitfalls along the way.
tags:
  - javascript
  - type-coercion
  - typeof
categories:
  - web
---

Deciding "what a value actually is" takes two steps in JS: separate primitive types from reference types first, then pick the right detection tool.
Getting either step wrong throws nothing, it just silently returns the wrong answer — `typeof null`, `"4px" - 2` and `0 == ""` all belong here.

## Primitive and reference types

JS has seven primitive types: `number`, `string`, `boolean`, `null`, `undefined`, `symbol`, `bigint`[^1].
Everything else is a reference type — `object` alone covers arrays, functions, `Date` and `Map`.

Two things that are easy to misremember: `number` makes no distinction between int and float, integers and decimals share one type; `null` is **an empty value assigned on purpose**, `undefined` is **the undefined the system hands you**, and the two are not interchangeable.

## The eight return values of typeof

`typeof` is a **unary operator**, not a function — the parentheses in `typeof(x)` only group[^2].

| Expression                | Result        |
| :------------------------ | :------------ |
| `typeof undefined`        | `"undefined"` |
| `typeof true`             | `"boolean"`   |
| `typeof 42`               | `"number"`    |
| `typeof 42n`              | `"bigint"`    |
| `typeof "hi"`             | `"string"`    |
| `typeof Symbol()`         | `"symbol"`    |
| `typeof function () {}`   | `"function"`  |
| `typeof {}` / `typeof []` | `"object"`    |

There is no `"null"`, `"array"` or `"NaN"` among the return values — this is the most commonly misremembered part when learning.

### Pitfall 1: `typeof null === "object"`

The oldest bug in JS, never fixed (fixing it would break a lot of old code). Testing for `null` has to be written separately:

```js
const isNull = (v) => v === null;
```

### Pitfall 2: arrays are `"object"` too

```js
Array.isArray([]); // true
Object.prototype.toString.call([]); // "[object Array]"
```

`Array.isArray` is enough; reach for `Object.prototype.toString` only when you need to tell `Date`, `RegExp` and other specific built-ins apart.

### Pitfall 3: `typeof` on an undeclared variable does not throw, but inside the TDZ it does

```js
typeof notDefined; // "undefined", no error

typeof x; // ReferenceError
let x;
```

The first line is `typeof`'s privilege; any other operator that references an undeclared variable throws `ReferenceError`.
The second line is the exception: a variable declared with `let` / `const` sits in the temporal dead zone (TDZ), where `typeof` throws as well.

## Three ways to detect a type

| Purpose                       | Written as                            |
| :---------------------------- | :------------------------------------ |
| Test a primitive type         | `typeof v`                            |
| Test array / number           | `Array.isArray(v)`, `Number.isNaN(v)` |
| Test a specific built-in      | `Object.prototype.toString.call(v)`   |

For numbers, `typeof v === "number"` is not the same as safety: both `NaN` and `Infinity` are `"number"`.
When you need a "real number", the two conditions must appear as a pair:

```js
typeof n === "number" && Number.isFinite(n); // both NaN and Infinity are blocked
```

## Explicit conversion

The three constructors `Number` / `String` / `Boolean` double as conversion functions, and the unary `+` is equivalent to `Number()`.

| Input                | `Number()`  | `String()`                 | `Boolean()` |
| :------------------- | :---------- | :------------------------- | :---------- |
| `""` / `"  "`        | `0`         | `""`                       | `false`     |
| `"12px"`             | `NaN`       | `"12px"`                   | `true`      |
| `null` / `undefined` | `0` / `NaN` | `"null"` / `"undefined"`   | `false`     |
| `[]` / `{}`          | `0` / `NaN` | `""` / `"[object Object]"` | `true`      |

Two counter-intuitive ones: an empty array converts to `0`, and `String(null)` gives the string `"null"` (not an empty string).
`Boolean()` returns `false` for exactly eight falsy values: `false`, `0`, `-0`, `0n`, `""`, `null`, `undefined`, `NaN`.
`[]` and `{}` are both truthy.

To "squeeze a number out of a string" as far as possible, use `parseInt`, which stops at the first non-numeric character:

```js
parseInt("12px", 10); // 12
parseInt("08", 10);   // 8     the second argument is the radix and is mandatory
Number("12px");       // NaN
```

## Implicit conversion

`+` and `-` treat strings completely differently, which produces a whole table worth memorising:

| Expression      | Result      | Reason                                        |
| :-------------- | :---------- | :-------------------------------------------- |
| `"" + 1 + 0`    | `"10"`      | `"" + 1` gives the string `"1"`, then adding `0` gives `"10"` |
| `"" - 1 + 0`    | `-1`        | `-` turns `""` into `0`, `0 - 1 = -1`, then `+ 0`  |
| `true + false`  | `1`         | `true → 1`, `false → 0`                       |
| `6 / "3"`       | `2`         | `"3"` is converted to a number                 |
| `"2" * "3"`     | `6`         | both strings are converted to numbers         |
| `4 + 5 + "px"`  | `"9px"`     | `4 + 5 = 9` first, then concatenation with the string |
| `"$" + 4 + 5`   | `"$45"`     | once it is string concatenation, everything after turns into a string |
| `"4" - 2`       | `2`         | `"4" → 4`                                     |
| `"4px" - 2`     | `NaN`       | `"4px"` cannot become a valid number          |
| `"  -9  " + 5`  | `"  -9  5"` | `+` concatenates when it meets a string, no numeric conversion |
| `"  -9  " - 5`  | `-14`       | `-` turns `"  -9  "` into `-9`         |
| `null + 1`      | `1`         | `null → 0`                                    |
| `undefined + 1` | `NaN`       | `undefined → NaN`                             |
| `" \t \n" - 2`  | `-2`        | a whitespace-only string `→ 0`                    |

Four rules cover the whole table:

1. If either side of `+` is a string, it is string concatenation, not mathematical addition.
2. `-`, `*`, `/` and `%` force both operands to numbers.
3. `null → 0`, `undefined → NaN`, a whitespace-only string `→ 0`.
4. A string that cannot become a number yields `NaN` in a mathematical operation, and `NaN` poisons every later operation.

Comparison operators go through implicit conversion too. The rules of `==` compress into three: `null == undefined` holds, and those two values equal nothing else; booleans convert to numbers first; objects go through `ToPrimitive` into a primitive first and are then handled by "a string compared with a number converts the string to a number"[^3].
So write `===` by default; use `v == null` only to test "the value is empty", which blocks both `null` and `undefined` in one go.

## Conclusion

Build two reflexes: before writing a condition, ask "could this value be `null`, an array or `NaN`", and before writing an operation, check "did a string sneak in".
`typeof` only covers primitive types; the array and number boundaries always need `Array.isArray` and `Number.isFinite` alongside it.

## References

- [Functions, this and Arguments](js-function-and-this.md): how functions and this bind
- [JavaScript strict mode and the scope chain: understanding it through one question](use-strict.md): the type errors strict mode catches

[^1]: [MDN primitive](https://developer.mozilla.org/zh-CN/docs/Glossary/Primitive) the difference between primitive values and wrapper objects

[^2]: [MDN typeof](https://developer.mozilla.org/zh-CN/docs/Web/JavaScript/Reference/Operators/typeof) the return value table and temporal dead zone behaviour

[^3]: [MDN Equality comparisons and sameness](https://developer.mozilla.org/zh-CN/docs/Web/JavaScript/Reference/Operators/Equality) the conversion steps of `==`
