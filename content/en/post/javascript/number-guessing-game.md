---
title: Building a Number Guessing Game from Scratch
slug: number-guessing-game
date: 2026-09-03T10:00:00+08:00
description: From a blank file to a playable, resettable, screen-reader-friendly number guessing game, with four iterations adding the HTML structure, the styling, a closed game state and the accessibility details.
tags:
  - javascript
  - html
  - css
  - tutorial
  - frontend
categories:
  - web
---

## HTML

 `index.html`

Title, prompt plus input, a submit button and a new game button

```html
    <h1>Number guessing game</h1>
    <p>
      We have selected a random number between 1 and 100. See if you can guess
      it in 10 turns or fewer. We'll tell you if your guess was too high or too
      low.
    </p>

    <div class="form">
      <label for="guessField">Enter a guess: </label>
      <input
        type="number"
        id="guessField"
        class="guessField"
        placeholder="1~100"
        min="1"
        max="100"
        step="1"
      />
      <input type="button" value="Submit guess" class="guessSubmit" />
      <input type="button" value="Start new game" id="resetButton" hidden />
    </div>

    <div class="resultParas">
      <p class="guesses"></p>
      <output class="lastResult"></output>
      <p class="lowOrHi"></p>
    </div>
```

At this point the page has no logic and the buttons do nothing, but the semantic tags (`label`, `button`) have already prepared the ground for accessibility and for the mount points the JavaScript will query later.

## JavaScript

Generate a random number and record it

The second step brings in the core script: generate a random number, read the input, compare and give instant feedback. Add a `<script>` tag at the end of `body`:

```html
<script>
  const MIN = 1;
  const MAX = 100;
  let randomNumber = Math.floor(Math.random() * (MAX - MIN + 1)) + MIN;

  const guessInput = document.querySelector("#guessField");
  const submitBtn = document.querySelector("#submitBtn");
  const lastResult = document.querySelector(".lastResult");
  const lowOrHi = document.querySelector(".lowOrHi");

  function checkGuess() {
    const rawValue = guessInput.value;
    if (rawValue === "") {
      lastResult.textContent = "Please enter a number!";
      return;
    }
    const userGuess = Number(rawValue);
    if (userGuess < MIN || userGuess > MAX) {
      lastResult.textContent = `Please enter a number between ${MIN} and ${MAX}!`;
      guessInput.value = "";
      return;
    }

    if (userGuess === randomNumber) {
      lastResult.textContent = "Congratulations, you got it!";
      lastResult.style.backgroundColor = "green";
      lastResult.style.color = "white";
      lowOrHi.textContent = "";
    } else {
      const hint = userGuess < randomNumber ? "Too low!" : "Too high!";
      lowOrHi.textContent = `Last guess: ${hint}`;
      lastResult.textContent = "Wrong!";
      lastResult.style.backgroundColor = "red";
      lastResult.style.color = "white";
    }
    guessInput.value = "";
    guessInput.focus();
  }

  submitBtn.addEventListener("click", checkGuess);
</script>
```

The game runs now, but it has no turn limit and resetting it means reloading the page.

## Third iteration: closing the game loop (state and reset)

To make it complete, add a `guessCount` counter and logic that **caps the game at 10 guesses**, plus a `resetGame` function:

```html
<script>
  // ... previous global variables
  let guessCount = 0;
  const MAX_GUESSES = 10;
  const guessesPara = document.querySelector(".guesses");
  const resetBtn = document.querySelector("#resetBtn");

  function recordGuess(guess) {
    if (guessCount === 0) guessesPara.textContent = "Previous guesses: ";
    guessesPara.textContent += guess + " ";
  }

  function endGame() {
    guessInput.disabled = true;
    submitBtn.disabled = true;
    resetBtn.hidden = false;
  }

  function resetGame() {
    randomNumber = Math.floor(Math.random() * (MAX - MIN + 1)) + MIN;
    guessCount = 0;
    guessesPara.textContent = "";
    lastResult.textContent = "";
    lastResult.style.backgroundColor = "transparent";
    lastResult.style.color = "black";
    lowOrHi.textContent = "";
    guessInput.disabled = false;
    submitBtn.disabled = false;
    resetBtn.hidden = true;
    guessInput.value = "";
    guessInput.focus();
  }

  function checkGuess() {
    // ... validation
    recordGuess(userGuess);
    guessCount++;

    if (userGuess === randomNumber) {
      // ... success feedback
      endGame();
    } else if (guessCount === MAX_GUESSES) {
      lowOrHi.textContent = `No more chances, the correct number was ${randomNumber}`;
      lastResult.textContent = "Game Over!";
      lastResult.style.backgroundColor = "red";
      endGame();
    } else {
      // ... error feedback
    }
    guessInput.value = "";
  }

  resetBtn.addEventListener("click", resetGame);
</script>
```

The game now has a full lifecycle: start, in progress, win or lose, reset.

## Fourth iteration: polishing the details (accessibility and keyboard interaction)

Two optimisations make the product more professional:

1. **Keyboard support**: pressing `Enter` in the input triggers a submit.
2. **Accessible live feedback**: use `<output>` instead of `<p>` as the result container, replacing the redundant `aria-live` and `role`. The specification states that `<output>` has `aria-live="polite"` semantics by default and needs no extra role declaration.[^1]

Change the HTML structure (the key lines):

```html
<!-- Replace the original <p class="lastResult"></p> with -->
<output class="lastResult"></output>
<!-- Remove the aria-live and role attributes from the parent .resultParas container -->
```

Append the keyboard event in JS:

```javascript
guessInput.addEventListener("keydown", (event) => {
  if (event.key === "Enter") {
    event.preventDefault();
    submitBtn.click();
  }
});
```

Meanwhile, to match modern CSS practice, split the background-colour logic out of the inline styles into separate classes (`.success`, `.error`) and let JS switch class names instead of touching inline styles directly. That is an important step for maintainability.

## Final complete code

The complete code after four iterations — save it as an `.html` file and open it in a browser to play.

## Conclusion

The order of the four iterations is not ceremony: the first only makes sure the structure and styling are visible, the second gets the "one guess" path working, the third adds restarting and the guess-count state, and only the fourth deals with screen readers and the keyboard. Skip the third and go straight to accessibility, and you will find that before the state is closed off, the message text has no idea what it should say.

The same order holds for larger projects — get one main flow running first, add features sideways afterwards, and polish the details last. To keep practising, turn it into a difficulty selector from 1 to 1000, add a scoreboard, or put the state in `localStorage` to persist across refreshes.

## References

- [Building a counter from scratch](counter.md): another single-file practice project
- [Building Ball Battle from Scratch: Birth of a Pixel-Art Ball Game](ball-battle.md): scaling the same structure up into a game

[^1]: [WAI-ARIA Roles](https://developer.mozilla.org/en-US/docs/Web/Accessibility/ARIA/Reference/Roles)
