---
title: Building a Counter from Scratch
slug: counter
date: 2026-09-01T10:00:00+08:00
description: Starting from a blank file, four iterations build a counter with positive and negative colouring and local storage, and ten questions then test how well you really know HTML, CSS and JavaScript.
tags:
  - javascript
  - html
  - css
  - tutorial
  - frontend
categories:
  - web
---

There is a layer between knowing HTML/CSS/JS syntax and being able to organise a complete project. This counter starts from a blank file, fills that layer in over four iterations, and then uses ten questions to check which parts were never actually there.

The finished behaviour: `+` and `−` change the count and recolour it automatically (green above zero, red below, black at zero), `Reset` returns it to zero and pops a message, `Save` / `Load` persist through `localStorage`, and a page refresh restores the last saved value on its own.

Type the iterations out yourself as you read, then cover the rest of the article and try the questions before checking the answers.

## First iteration: HTML skeleton and static UI

Start with the smallest static page that runs. Create `index.html` with the full structure:

```html
<!doctype html>
<html lang="en">
  <head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <title>Counter</title>
    <style>
      * {
        margin: 0;
        padding: 0;
      }
      body {
        font-family: Arial, sans-serif;
        display: flex;
        flex-direction: column;
        align-items: center;
        justify-content: center;
        min-height: 100vh;
      }
      .container {
        padding: 2rem;
        border-radius: 12px;
        box-shadow: 0 4px 12px rgba(0, 0, 0, 0.3);
        text-align: center;
        max-width: 300px;
        width: 100%;
      }
      button {
        font-size: 20px;
        margin: 5px;
        border: none;
        padding: 10px 20px;
        border-radius: 8px;
        cursor: pointer;
        transition: background-color 0.3s;
      }
      button:hover {
        background-color: lightgray;
      }
      #count {
        font-size: 40px;
      }
    </style>
  </head>
  <body>
    <main class="container">
      <h1>Counter</h1>

      <output id="count">0</output>

      <div>
        <button type="button" id="btnPlus" aria-label="Increase count">
          +
        </button>
        <button type="button" id="btnMinus" aria-label="Decrease count">
          −
        </button>
        <button type="button" id="btnReset" aria-label="Reset count">
          Reset
        </button>
        <button type="button" id="btnSave" aria-label="Save count">Save</button>
        <button type="button" id="btnLoad" aria-label="Load count">Load</button>
      </div>

      <p id="message" role="alert"></p>
    </main>
  </body>
</html>
```

At this point the page has no logic and the buttons do nothing, but three details are laying groundwork for later:

- `<output>` displays the count: semantically it represents "the result of a calculation or user action", the browser gives it a built-in `role="status"` role, and screen readers treat it as a live region that announces changes (see the first round of questions for the details).

- `button type="button"`: a button defaults to `type="submit"`, so placing one inside a `<form>` triggers a form submission and the page reloads immediately. Declaring the type explicitly is a defensive habit.

  ```html
  <form action="" method="GET">
    <label for="search">Search</label>
    <input id="search" type="text" name="q" placeholder="Input something" />
    <button>Submit (default)</button>
    <button type="button">Don't Submit</button>
  </form>
  <p>
    Click the first button: The page will refresh, and the address bar will show
    <code>?q=xxx</code> parameter (submission successful)<br />
    Click the second button: Nothing will happen
  </p>
  ```

See [Your_first_form](https://developer.mozilla.org/zh-CN/docs/Learn_web_development/Extensions/Forms/Your_first_form)[^1]

- [`aria-label`](https://developer.mozilla.org/zh-CN/docs/Web/Accessibility/ARIA/Reference/Attributes/aria-label) gives an interactive element with no visible text (an icon button, say) a spoken name reserved for screen readers, and it overrides the element's own text, `alt`, or associated `<label>`, taking priority as the accessibility label.[^2]

## Second iteration: make the number move

Append a `<script>` before `</body>` and implement the increment, decrement and reset first:

```html
<script>
  "use strict";

  const RESET_VALUE = 0;

  const countElement = document.getElementById("count");
  const plusButton = document.getElementById("btnPlus");
  const minusButton = document.getElementById("btnMinus");
  const resetButton = document.getElementById("btnReset");

  let currentCount = 0;

  function renderCount() {
    countElement.textContent = currentCount;
    countElement.classList.toggle("positive", currentCount > 0);
    countElement.classList.toggle("negative", currentCount < 0);
    countElement.classList.toggle("zero", currentCount === 0);
  }

  function setCount(newValue) {
    if (currentCount !== newValue) {
      currentCount = newValue;
      renderCount();
    }
  }

  function incrementCount() {
    setCount(currentCount + 1);
  }

  function decrementCount() {
    setCount(currentCount - 1);
  }

  function resetCount() {
    setCount(RESET_VALUE);
  }

  plusButton.addEventListener("click", incrementCount);
  minusButton.addEventListener("click", decrementCount);
  resetButton.addEventListener("click", resetCount);
</script>
```

Also add the three colour classes `.positive` / `.negative` / `.zero` to the CSS, and let JavaScript switch the class names.

```css
#count.positive {
  color: green;
}
#count.negative {
  color: red;
}
#count.zero {
  color: black;
}
#message {
  color: red;
  margin-top: 10px;
}
```

Four key design decisions:

1. DOM references are cached once: `getElementById` queries the DOM only once, and everything afterwards goes through variables. The queries sit at the top of the script, which guarantees the elements have already been rendered.
2. Listeners get the function name, not a call: there are no parentheses after `incrementCount` — parentheses would run it immediately, whereas this hands the function to the browser to call later, on click.
3. State and rendering are separate: every change goes through `setCount`, which writes `currentCount` and then calls `renderCount()` — the first sketch of "a single source of truth plus one central render point".

### Toggle

**`classList.toggle(class, boolean)`**: the second argument is a forced switch — `currentCount > 0` true adds the class, false removes it. The three classes are mutually exclusive, which expresses the positive/negative/zero tri-state exactly. `.zero` explicitly sets black so the tri-state colouring stays fixed and never drifts: however the inherited text colour of `body` changes later, green for positive, red for negative and black for zero will not move.

```js
(method) DOMTokenList.toggle(token: string, force?: boolean): boolean

The toggle() method of the DOMTokenList interface removes an existing token from the list and returns false. If the token doesn't exist it's added and the function returns true.

MDN Reference
```

force is the forced switch

- If `force` is `true`: add the class regardless of whether it is currently present.
- If `force` is `false`: remove the class regardless of whether it is currently present.
- If the second argument is omitted: that is when it really toggles — remove it if present, add it if not.

So in essence it is not a toggle at all, but "set whether the class exists according to a boolean".

A test:

Change the second line to `countElement.classList.toggle("negative", currentCount >= 0);`. When `currentCount = 0`, the three classes `positive`, `negative` and `zero` end up as `positive` removed, `negative` and `zero` present at the same time, and the final colour is decided by the order of the rules in the stylesheet and renders as **black**.

[MDN Reference](https://developer.mozilla.org/en-US/docs/Web/API/DOMTokenList/toggle)

## Third iteration: instant feedback messages

After `Reset` the user has no idea what happened, so add a message that disappears after 3 seconds. Grab the `message` element and append a function:

```javascript
// ... the second iteration's code stays unchanged

const MESSAGE_DURATION = 3000;
const messageElement = document.getElementById("message");

let messageTimer = null;

function showMessage(text) {
  messageElement.textContent = text;
  if (messageTimer) {
    clearTimeout(messageTimer);
  }
  messageTimer = setTimeout(() => {
    messageElement.textContent = "";
    messageTimer = null;
  }, MESSAGE_DURATION);
}
```

Add one line inside `resetCount`:

```javascript
function resetCount() {
  setCount(RESET_VALUE);
  showMessage("Count reset!");
}
```

`showMessage` contains a detail that is easy to overlook: **call `clearTimeout` before setting a new timer**. If the user hits `Reset` twice within a second, the first timer is cleared and restarted before it ever fires, so the message does not vanish early. Without that line, the old timer still empties the new message on schedule after the second click, and the symptom is a message that "only flashes for a moment".

`#message` carries `role="alert"`, so screen readers announce its text immediately (the alert role implies an assertive live region), which suits errors and important feedback.

## Fourth iteration: save and restore

Finally add `Save` / `Load` so the count survives a refresh:

```javascript
// ... the code from the previous three iterations stays unchanged

const STORAGE_KEY = "count";

const saveButton = document.getElementById("btnSave");
const loadButton = document.getElementById("btnLoad");

function saveCount() {
  try {
    localStorage.setItem(STORAGE_KEY, String(currentCount));
    showMessage("Count saved!");
  } catch (e) {
    console.error("Failed to save count:", e);
    showMessage("Failed to save count. Please check storage permissions.");
  }
}

function loadCount(silent) {
  let msg = "";
  let newValue = currentCount;

  try {
    const saved = localStorage.getItem(STORAGE_KEY);
    if (saved === null) {
      msg = "No saved data found";
    } else {
      const parsed = Number(saved);
      if (!Number.isNaN(parsed)) {
        newValue = parsed;
        msg = "Count loaded!";
      } else {
        msg = "Invalid saved data";
      }
    }
  } catch (e) {
    console.error(e);
    msg = "Failed to load count. Please check storage permissions.";
  }

  setCount(newValue); // setCount checks for a change internally, avoiding a redundant render

  if (!silent) {
    showMessage(msg);
  }
}

saveButton.addEventListener("click", saveCount);
loadButton.addEventListener("click", () => loadCount(false));

// Silent load at startup: restore the last saved value after a refresh
loadCount(true);
```

The points worth understanding:

- `localStorage` stores strings only: convert explicitly with `String(currentCount)` before `setItem`; `getItem` returns `null` when there is no data (not `undefined` or `""`), and that is how "never saved" is detected.
- Why `try-catch` is necessary: in private mode, or in a browser with cookies disabled, touching `localStorage` throws `SecurityError`, and without a catch the whole script stops.
- Validating dirty data: stored contents can be tampered with by the user or by a script. `Number(saved)` converts the string to a number and `Number.isNaN` checks whether the conversion failed (the difference between `Number` and `isNaN` is covered in the fourth round of questions).
- The `silent` argument: restoring at startup should not nag the user with a message, so it passes `true`; pressing the `Load` button should give feedback, so the arrow function `() => loadCount(false)` passes `false` explicitly (why not bind `loadCount` directly is covered in the fifth round).
- Restore on startup: `loadCount(true)` sits at the end of the script, so the page opens on the last saved value, and the `Load` button is there for a manual restore mid-session.[^3]

## Assembling and playing

Stitch the code into a single `index.html` in order (iteration one's HTML/CSS plus iterations two, three and four appended inside `<script>`), then open it in a browser:

- pressing `+` repeatedly turns the number green, `−` turns it red, and zero goes back to black;
- `Reset` pops "Count reset!" and the message disappears after 3 seconds;
- `Save`, then refresh the page, and the count is restored automatically (the silent load at startup);
- clear the stored data and press `Load` to see "No saved data found".

The code leaves two traps in place — do not fix them yet, the interrogation section will reveal them: what happens if you press `−` after `Reset`? And what if the stored value has been changed to `"Infinity"`?

## Check your understanding

The ten questions come in five rounds grouped by topic, with rising difficulty. Cover the answers, answer them yourself first, then read the explanations; each round marks the "common misconception" that beginners (including me back then) fall into most easily.

### Round one: HTML semantics and accessibility

1. Why is the count displayed with `<output>` rather than `<div>` or `<span>`?
2. What does `aria-live="polite"` do? What changes for screen-reader users if it becomes `assertive`? Does `#count` need `aria-valuenow`?

**Reference answers and explanations**

1. `<output>` is an HTML5 form element whose semantics are "the result of a calculation or user action", which is exactly what a counter is. Its implicit ARIA role is `role="status"`, and the status role comes with `aria-live="polite"` live behaviour — when the value changes, screen readers read it out on their own, whereas `<div>` / `<span>` have none of that semantics and announce nothing when changed. It also supports a `for` attribute linking the form controls that trigger it. The code additionally writes `aria-live="polite"` on the `<output>` explicitly, which is redundant but harmless belt and braces, and more direct for teaching purposes (compare the [number-guessing game](number-guessing-game.md) article, which drops the explicit `aria-live` in favour of a plain `<output>` for a simpler version).[^4]

2. `polite` means "wait until the screen reader finishes the current utterance, then announce"; `assertive` means "interrupt the current utterance and announce immediately". A counter changes with every click, so `assertive` would repeatedly cut users off from whatever else they were listening to — a poor experience; queueing with `polite` is the right call. `aria-valuenow` is the attribute that declares the "current value" of range widgets (`slider` / `progressbar` / `spinbutton` and so on); the text inside `<output>` is read out anyway, so adding it does nothing extra, and the counter has no upper bound or range semantics, so **leaving it out is completely fine**.

> Common misconception: `assertive` means "interrupt and announce immediately"; and `aria-valuenow` is not a required part of a live region either — adding it does not make anything "easier for the user to choose", because there is no choice interaction here at all.

### Round two: CSS layout and button design

1. The container has `max-width: 300px`, so the buttons wrap easily on a portrait phone. If you want the buttons to **scroll horizontally** on narrow screens instead of wrapping, what do you change? And what is the more general responsive approach?
2. All five buttons share exactly the same hover style (turning `lightgray`). What is wrong with that from a UX point of view? How would you distinguish them by operation type?

**Reference answers and explanations**

1. First give the button container a class name (the original `<div>` has none, which is a hidden risk), then:

```css
.controls {
  display: flex; /* flexbox puts the buttons on one line */
  overflow-x: auto; /* scroll horizontally when they overflow */
  white-space: nowrap; /* stop children from wrapping */
}

.controls button {
  flex-shrink: 0; /* the key part: stop the buttons shrinking out of shape */
}
```

Each route has its place: **horizontal scrolling** suits many buttons (10+) where you want to keep one row; this project has only 5 buttons, so **wrapping into two rows with `flex-wrap: wrap`** is more natural — the user sees everything without scrolling. A finer approach is a media query that shrinks button `padding` and font size on narrow screens so all five fit.

1. The five buttons fall into three responsibilities: **value operations** (`+` `−`), **a destructive operation** (`Reset` clears the count), and **persistence operations** (`Save` / `Load`). With every hover turning the same grey, the user cannot anticipate the risk — tapping `Reset` by accident loses the current count.

A suggested hierarchy:

| Group       | Buttons         | Visual suggestion                                       |
| ----------- | --------------- | ------------------------------------------------------- |
| Value       | `+` `−`         | Primary buttons: large hit area, high-contrast background |
| Destructive | `Reset`         | Warning colour (red, say), clearly distinct from primary buttons |
| Persistence | `Save` / `Load` | Secondary buttons: outlined or text style               |

Note that colour alone cannot carry the distinction (colour-blind users will not see it); text, `aria-label` and positional grouping are what make it complete. The code already gives each button an `aria-label`, which is the right call.

### Round three: core JavaScript logic

1. What is the benefit of `if (currentCount !== newValue)` inside `setCount`? Is there any path in the code that bypasses `setCount` and changes `currentCount` directly?
2. When there is no local data (`saved === null`), `loadCount` keeps the current value and only shows "No saved data found". Is that behaviour reasonable? If you wanted "load" to reset to zero when there is no data, how would you change it?

**Reference answers and explanations**

1. The benefit is **avoiding pointless DOM writes**: when the value has not changed, assigning `textContent` and calling `classList.toggle` three times is wasted work. It also means the "load with no data" path naturally triggers no re-render. Checking each write site one by one: `incrementCount` / `decrementCount` / `resetCount` / `loadCount` all compute a new value and then call `setCount`, so **nothing bypasses it**. `currentCount` is the single source of state and `setCount` the single entry point, and that is what makes the invariant "the state is always in sync with the UI" hold.

2. Reasonable — "load" means "restore the saved value", and if nothing was ever saved the UI should not move; that is exactly the edge of the product semantics. If what you want is the "**load the default**" semantics (reset to zero when there is no data), you do not need to touch `localStorage`, only the variable's initial value:

```javascript
// in loadCount, change the default from currentCount to RESET_VALUE
let newValue = RESET_VALUE;
```

Or give `loadCount` a `useDefaultWhenEmpty` parameter so both semantics coexist. Both designs work, but decide first which one the product wants.

> Common misconception: the answer "set it to 0 in localStorage" heads the wrong way — that **writes** storage, whereas this is about what to do when reading finds no data; change the initial value of `newValue` instead.

### Round four: error handling and robustness

1. Why use `Number.isNaN` rather than the global `isNaN`? What landmine does the missing `Number.isFinite` leave behind? What happens if the stored value is parsed with `JSON.parse` instead?
2. There is a duplicated assignment in the `catch` branch of `loadCount`. Did you spot it? What is the problem?[^5]

**Reference answers and explanations**

1. The core difference between the two is **whether a type conversion happens first**:

| Expression                            | Result            | Reason                                               |
| ------------------------------------- | ----------------- | ---------------------------------------------------- |
| `isNaN("abc")`                     | `true`          | converts `"abc"` to a number first, getting `NaN`      |
| `Number.isNaN("abc")`              | `false`         | no conversion, and `"abc"` itself is not `NaN` |
| `isNaN(NaN)` / `Number.isNaN(NaN)` | `true` / `true` | both agree                                           |

`localStorage` values are external input with untrusted types, and `Number.isNaN` avoids dirty-type misjudgements such as "a non-numeric string is taken for an invalid number", which is the reason given in the code comment.

The real landmine is the missing `Number.isFinite`: `Number("Infinity")` returns `Infinity`, and `Number.isNaN(Infinity)` is `false` — the check passes! The counter then displays `Infinity`, every later addition or subtraction still yields `Infinity`, and the UI is stuck for good. **A NaN check is not numeric safety**, and the fix is one extra condition:

```javascript
if (!Number.isNaN(parsed) && Number.isFinite(parsed)) {
  newValue = parsed;
  msg = "Count loaded!";
}
```

Parsing with `JSON.parse` instead behaves completely differently: `JSON.parse("42")` gives a usable `42`, but `JSON.parse("abc")` **throws a `SyntaxError`** (rather than returning `NaN`), and `JSON.parse("Infinity")` throws too — JSON's grammar has no `Infinity` at all.

So `JSON.parse` is stricter and naturally blocks `Infinity`, but non-JSON content has to be caught by `catch`. If the storage format later grows into a JSON object, switching to it becomes mandatory.

> Common misconception: assuming a passing `Number.isNaN` means everything is fine — the string `"Infinity"`, and huge numbers that overflow to `Infinity`, both slip through; numeric validation needs `isNaN` and `isFinite` as a pair.

1. Found it — the `catch` first assigns `msg` a string carrying the concrete error information (`Load failed: ...`, containing `e.message`), and the very next line **overwrites** it with `msg = "Failed to load count. Please check storage permissions.";`, making the first line dead code that never takes effect. The problem: the concrete error information a developer needs most during development (`e.message`) is thrown away, and the user only sees a vague message. The fix is to delete one of the lines or merge them into a finer-grained message (such as `Load failed: ${e.message}`). This is the classic escapee of "wrote a try-catch but never walked through it".

### Round five: event binding and code organisation

1. Why does the `Load` button bind `() => loadCount(false)` while `Save` binds `saveCount` directly? Can `loadCount` be bound directly?
2. All functions hang on the global scope. To embed this in a larger project or write unit tests, how would you refactor it to be more modular and testable? Give two approaches.

**Reference answers and explanations**

1. Binding directly would be a bug, because the callback of `addEventListener` **always receives an `Event` object as its first argument**:

```javascript
// loadCount(silent): silent is taken over by the MouseEvent object (truthy)
loadButton.addEventListener("click", loadCount);
// equivalent to loadCount(mouseEvent), so silent is always truthy → always silent
```

After a click, `silent` is the event object rather than `false`, so `if (!silent)` is always false, the message never appears, and the user thinks the button is broken. The arrow function `() => loadCount(false)` passes the argument explicitly and sidesteps the issue; `bind` can pin the argument too:

```javascript
loadButton.addEventListener("click", loadCount.bind(null, false));
```

`saveCount` takes no arguments, so an extra event object does no harm when it is bound directly, and either form works. The rule: **when the signature a callback expects does not match the function's parameters, wrap it in an arrow function or preset the arguments with `bind`**.[^6]

> Common misconception: handing a function that takes parameters straight to `addEventListener`, where the parameters are silently overwritten by the event object — a hidden bug that "looks like it runs and behaves completely wrong".

1. Problems with the global scope: every variable and function hangs off `window` and pollutes everything else; the functions share state implicitly and cannot be tested alone (testing `renderCount` means building a DOM first); script load order becomes significant; and nothing can be reused on another page. Two refactoring approaches:

Approach A, **a class plus constructor injection** (the most testable):

```javascript
class Counter {
  #count = 0; // private field, nothing outside can change it directly
  #countElement; // the DOM dependency is injected from outside

  constructor(countElement) {
    this.#countElement = countElement;
  }

  get value() {
    return this.#count;
  }

  increment() {
    this.#set(this.#count + 1);
  }

  #set(value) {
    // the only write entry point
    if (this.#count !== value) {
      this.#count = value;
      this.#countElement.textContent = value;
    }
  }
}

const counter = new Counter(document.getElementById("count"));
counter.increment();
```

Approach B, **an IIFE plus a closure** (hide the internals, expose a minimal interface):

```javascript
const Counter = (() => {
  let count = 0; // closure variable, invisible from outside
  return {
    increment() {
      count++;
    },
    get value() {
      return count;
    },
  };
})();
```

Both make "privatising the state" the core idea: the outside can only change state through public methods, the DOM dependency is either injected or hidden in a closure, and a fake element is enough to test with. Going further, ES Modules (`export` / `import`) can split the code into separate files.

## Conclusion

The four weak spots the ten questions expose share one property: none of them throws. Nobody hears a wrong screen-reader semantic, `Infinity` slipping past `isNaN` merely turns the results into `NaN`, the function still runs to completion after the callback argument is overwritten by the event object, and global state looks harmless in a single-file project — every one of them waits for another environment, or another reader, before it shows up.

That is also why the [number-guessing game](number-guessing-game.md) article follows the same order of getting something running first and polishing it afterwards: a version that runs narrows the question down to "is the logic right", and only then is there a place for the details.

Hands-on checks:

1. Fix the `Infinity` hole (round four, question 7 — one `isFinite` check);
2. Give `loadCount` an optional "reset when empty" parameter so both load semantics coexist;
3. Refactor the whole counter with "a class plus injection" (round five, question 10);
4. Take the same questions to the number-guessing game's code and see whether it has similar traps.

[^1]: [MDN `addEventListener`](https://developer.mozilla.org/zh-CN/docs/Web/API/EventTarget/addEventListener) rules for passing callback arguments

[^2]: [MDN `aria-live`](https://developer.mozilla.org/zh-CN/docs/Web/Accessibility/ARIA/Attributes/aria-live) how polite and assertive announce differently

[^3]: [MDN `localStorage`](https://developer.mozilla.org/zh-CN/docs/Web/API/Window/localStorage) string reads and writes, and SecurityError

[^4]: [MDN `<output>` element](https://developer.mozilla.org/zh-CN/docs/Web/HTML/Element/output) result-of-calculation semantics and the `for` attribute

[^5]: [MDN `Number.isNaN` / `isFinite`](https://developer.mozilla.org/zh-CN/docs/Web/JavaScript/Reference/Global_Objects/Number/isNaN) numeric checks without type conversion

[^6]: [MDN `Function.prototype.bind`](https://developer.mozilla.org/zh-CN/docs/Web/JavaScript/Reference/Global_Objects/Function/bind) presetting function arguments
