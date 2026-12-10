---
title: 从零实现猜数字游戏
slug: number-guessing-game
date: 2026-09-03T10:00:00+08:00
description: 从空白文件到一个能玩、能重置、读屏可用的猜数字游戏：四次迭代分别补上 HTML 结构、样式、闭环状态与无障碍细节。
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

标题和提示词+输入框+提交按钮+新游戏按钮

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

此时页面没有逻辑，点击按钮无反应，但语义化的标签（`label`、`button`）已经为无障碍和后续 JS 选挂载点做好了准备。

## JavaScript

生成随机数并记录

第二步引入核心脚本：生成随机数、读取输入、比较大小并给出即时反馈。直接在 `body` 末尾添加 `<script>` 标签：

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

此时游戏已可运行，但缺乏回合限制，且重置需要刷新页面。

## 第三次迭代：完善游戏闭环（状态与重置）

为了提升完整性，引入 `guessCount` 计数和 **10 次封顶** 逻辑，并实现 `resetGame` 函数：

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

此时游戏具备完整的生命周期：开始、进行、胜利/失败、重置。

## 第四次迭代：打磨细节（无障碍与键盘交互）

为了让产品更专业，做两项优化：

1. **键盘支持**：输入框按 `Enter` 触发提交。
2. **无障碍实时反馈**：使用 `<output>` 替代 `<p>` 作为结果显示容器，替代冗余的 `aria-live` 和 `role`。规范指出，`<output>` 默认具有 `aria-live="polite"` 语义，且无需额外角色声明。[^1]

修改 HTML 结构（关键行）：

```html
<!-- Replace the original <p class="lastResult"></p> with -->
<output class="lastResult"></output>
<!-- Remove the aria-live and role attributes from the parent .resultParas container -->
```

JS 追加键盘事件：

```javascript
guessInput.addEventListener("keydown", (event) => {
  if (event.key === "Enter") {
    event.preventDefault();
    submitBtn.click();
  }
});
```

同时，为了符合现代 CSS 规范，将样式中的背景色逻辑剥离为独立类（`.success`、`.error`），由 JS 切换类名而非直接操作内联样式。这是可维护性的重要一步。

## 最终完整代码

四次迭代后的完整代码，存成 `.html` 文件用浏览器打开即可运行。

## 结语

四次迭代的顺序不是仪式：第一次只保证结构和样式能看，第二次把「猜一次」的路径跑通，第三次补上重开与次数状态，第四次才处理读屏和键盘。跳过第三次直接做无障碍，会发现在状态没闭环之前，提示文案根本不知道该说什么。

这套顺序对更大的项目同样成立——先让一条主流程跑起来，再横向加功能，最后打磨细节。想继续练手，可以改成 1~1000 的难度选择、加计分板，或把状态存进 `localStorage` 做跨刷新记录。

## 延伸阅读

- [从零实现计数器](counter.md)：另一种单文件练手项目
- [从零搭建 Ball Battle — 一个像素风小球对战游戏的诞生](ball-battle.md)：把同一套结构放大成游戏

[^1]: [WAI-ARIA Roles](https://developer.mozilla.org/en-US/docs/Web/Accessibility/ARIA/Reference/Roles)
