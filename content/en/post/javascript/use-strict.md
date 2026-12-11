---
title: "JavaScript Strict Mode and the Scope Chain: Nailing It with One Question"
slug: javascript-strict-mode-scope
date: 2026-09-09T16:30:00+08:00
description: A question-and-answer walk through 'use strict' that covers how the scope chain resolves identifiers level by level, and how strict mode keeps developers away from implicit globals and other silent failures.
tags:
  - javascript
  - strict-mode
  - scope
  - referenceerror
categories:
  - web
---

## The question that starts it

During the review of the [counter](counter.md), a developer asked: why does the script on the Counter page write `"use strict";`?

The direct answer: **for a plain `<script>` tag it is strongly recommended; if you switch to `<script type="module">`, strict mode is on by default and no explicit declaration is needed.**

That answer raises a deeper question: in strict mode, does assigning to an undeclared variable actually throw? And how does the scope chain walk during the lookup?

## The core mechanism of strict mode

`"use strict"` tells the JavaScript engine to parse the code under stricter syntax rules and to throw the errors that older versions swallowed silently.[^1]

The protection that matters most in practice comes down to three points:

| Protection                                  | Non-strict mode        | Strict mode            |
| :------------------------------------------ | :--------------------- | :--------------------- |
| Accidentally creating a global variable     | created silently       | throws `ReferenceError` |
| Deleting a non-deletable property           | silently returns `false` | throws `TypeError`      |
| The default value of `this` in a function | points at `window`    | points at `undefined`   |

The first point helps daily development the most. Suppose a function misspells `currentCount` as `currenCount`:

- non-strict mode: JS creates a new variable `currenCount` in the global scope, the original variable is untouched, and the page silently stops working
- strict mode: it throws `ReferenceError: currenCount is not defined`, the console shows an error, and the mistake is caught on the spot

## How the scope chain is searched

Understanding why strict mode catches this kind of error means going into how the scope chain resolves a name.

When the engine performs an assignment (such as `newValue = currentCount`), it runs an **LHS lookup** (left-hand side lookup), walking up the scope chain level by level to find the target identifier:

1. look in the current function scope
2. if not found, look in the enclosing function scope
3. keep going up until the global scope

**The decisive fork** is what happens when the walk finishes and finds nothing:

- non-strict mode: the engine "helpfully" creates a new variable in the global scope, the assignment succeeds, nothing is reported
- strict mode: the engine refuses to create it and throws `ReferenceError` immediately

## A level-by-level demonstration of nested scopes

The HTML below walks through the lookup in three nested scopes; run it and watch the console output:

```html
<!DOCTYPE html>
<html lang="en">
  <head>
    <meta charset="UTF-8" />
    <title>Scope chain walkthrough</title>
  </head>
  <body>
    <h3>Open the console (F12) to watch the scope chain lookup</h3>
    <script>
      "use strict";

      // level 0: the global scope
      let globalVar = "global variable (level 0)";

      // level 1: the outer function outerFunction
      function outerFunction() {
        let outerVar = "outer function variable (level 1)";

        // level 2: the inner function innerFunction
        function innerFunction() {
          let innerVar = "inner function variable (level 2)";

          console.log("===== looking up innerVar =====");
          // found at level 2, stop
          console.log(innerVar);

          console.log("===== looking up outerVar =====");
          // not at level 2 -> found at level 1, stop
          console.log(outerVar);

          console.log("===== looking up globalVar =====");
          // not at level 2 -> not at level 1 -> found at level 0
          console.log(globalVar);

          // Uncomment the next line and strict mode throws a ReferenceError
          // notExist = "assignment without declaration";
        }

        innerFunction();
      }

      outerFunction();

      console.log("lookup order: current scope -> outer function -> ... -> global");
    </script>
  </body>
</html>
```

## How this relates to the Counter code

On the original Counter page, `loadCount` is defined at the very top of the script and is not wrapped in any function. Its scope chain therefore has only two levels: `loadCount`'s local scope → global.

If one day a `let newValue = currentCount` inside `loadCount` is accidentally written as `newValue = currentCount` (the `let` dropped):

- without `"use strict"`: `newValue` is attached to `window`, the page reports nothing, and later logic may produce bugs that are hard to track down
- with `"use strict"`: it throws `ReferenceError: newValue is not defined` immediately and the developer finds the problem in a second

## Why modern front-end projects rarely write it explicitly

Projects built on Vue, React and the like usually get strict mode through two routes:

1. **Build tools**: code bundled by Vite or Webpack carries `"use strict"` by default
2. **ES Modules**: `<script type="module">` always runs in strict mode, with no explicit declaration needed[^2]

So when a plain HTML page pulls code in with a `<script>` tag, writing `"use strict"` explicitly is still the cheapest fuse available.

## Conclusion

The core value of strict mode is that **it turns the design flaws of JavaScript into explicit errors instead of silent failures**. Understanding how the scope chain resolves a name level by level is what makes `"use strict"`'s ability to catch "assignment to an undeclared variable" click.[^3]

The rule of thumb is therefore simple: if the code goes through `<script type="module">` or a bundler, strict mode is already on; if you write a plain `<script>` in HTML, add the one line `"use strict"` to line the behaviour up with modules.

[^1]: [MDN: Strict mode](https://developer.mozilla.org/zh-CN/docs/Web/JavaScript/Reference/Strict_mode)

[^2]: [ECMAScript specification: strict mode code](https://tc39.es/ecma262/#sec-strict-mode-code)

[^3]: [The Modern JavaScript Tutorial: strict mode](https://zh.javascript.info/strict-mode)
