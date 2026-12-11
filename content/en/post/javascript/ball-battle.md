---
title: "Building Ball Battle from Scratch: Birth of a Pixel-Art Ball Game"
slug: ball-battle
date: 2026-07-30
description: Starting from a green rectangle on a canvas and building up to a four-ball battle game with collisions, abilities and particle effects, with complete runnable code at every stage.
tags:
  - javascript
  - canvas
  - gaming
  - web
categories:
  - web
---

Starting from a single `<canvas>` and a few lines of drawing code, this project grew over nine stages into a four-ball battle game, and the code at every stage runs on its own.
Ball behaviour is organised with ES6 classes[^1], so you need basic HTML and JavaScript to follow along — no game development experience required.

The finished project lives at: [ball-battle](https://github.com/wh1tea/ball-battle).
Every step has a matching commit in the Git repository, so you can `git checkout` any stage whenever you like.

## Drawing a pixel ball on the canvas

### Creating the canvas

Use HTML's `<canvas>` element to create the drawing surface[^2]

```html
<!doctype html>
<html lang="en">
  <head>
    <meta charset="UTF-8" />
    <title>Ball Battle</title>
  </head>
  <body>
    <canvas id="gameCanvas" width="300" height="300">
      Sorry, your browser does not support canvas
    </canvas>
    <script src="main.js"></script>
  </body>
</html>
```

Grab the canvas context in `main.js`:

```js
var canvas = document.getElementById("gameCanvas");
var ctx = canvas.getContext("2d");
ctx.fillStyle = "green";
ctx.fillRect(10, 10, 100, 100);
```

Open `index.html` in the browser with the `Live Server` extension in `VScode`, and you will see a green square in the top-left corner. That is the most basic form of "it runs".

> `ctx` is short for **context**, the 2D rendering context. You draw on the canvas through it by calling `fillRect`, `fillText` and friends.

### Pixel-art CSS

We want the game to look pixelated, so CSS scales the canvas up without blurring it:

```css
body {
  background: #1a1b1c;
  display: flex;
  flex-direction: column;
  justify-content: center;
  align-items: center;
  min-height: 100vh;
}
canvas {
  border: 2px solid #ff0000;
  width: 600px;
  height: 600px;
  image-rendering: pixelated;
  image-rendering: crisp-edges;
}
```

`pixelated` for pixelation, `crisp-edges` for sharp edges.

### Drawing the pixel ball

Build a circle out of `ctx.fillRect` calls. The core idea: walk a square region and draw only the blocks that fall inside the circle.

```js
function drawPixelCircle(cx, cy, r, size, color) {
  for (let y = -r; y < r; y += size) {
    for (let x = -r; x < r; x += size) {
      const dx = x + size / 2;
      const dy = y + size / 2;
      if (dx * dx + dy * dy <= r * r) {
        ctx.fillStyle = color;
        ctx.fillRect(cx + x, cy + y, size, size);
      }
    }
  }
}
```

Calling `drawPixelCircle(150, 150, 30, 4, '#ffffff')` draws a white pixel ball in the middle of the canvas.

### Showing debug information

```js
ctx.fillStyle = "#aaa";
ctx.font = "14px monospace";
ctx.fillText("Position (150, 150)", 10, 20);
```

`fillText` is the Canvas method for drawing text, and this kind of debug readout is what it is usually for.

## Stage two: get the ball moving and bouncing off the walls

### The animation loop

Drive the game loop with `requestAnimationFrame` so the frame rate stays in sync with the browser's repaint:[^3]

```js
var x = 150,
  y = 150;
var vx = 3,
  vy = 2;
var radius = 30;

function update() {
  x += vx;
  y += vy;
}

function draw() {
  ctx.clearRect(0, 0, canvas.width, canvas.height);
  drawPixelCircle(x, y, radius, 4, "#ffffff");
}

function gameLoop() {
  update();
  draw();
  requestAnimationFrame(gameLoop);
}
requestAnimationFrame(gameLoop);
```

### Bouncing off the walls

When the ball reaches the edge of the canvas, reverse its velocity and clamp the position back inside the boundary so it cannot get stuck:

```js
function update() {
  x += vx;
  y += vy;

  if (x < radius || x > canvas.width - radius) {
    vx = -vx;
    x = Math.max(radius, Math.min(canvas.width - radius, x));
  }
  if (y < radius || y > canvas.height - radius) {
    vy = -vy;
    y = Math.max(radius, Math.min(canvas.height - radius, y));
  }
}
```

Collision detection comes down to these three steps: move → check for an out-of-bounds position → reverse and correct the position. Every physics system from here on extends the same pattern.

## Stage three: two colliding balls plus a health system

### Multiple ball objects

Going from one ball to several, state lives in objects:

```js
var ball1 = { x: 120, y: 200, vx: 3, vy: 2, radius: 30, hp: 100, maxHp: 100, color: '#
             ' };
var ball2 = { x: 480, y: 200, vx: -4, vy: -3, radius: 30, hp: 100, maxHp: 100, color: '#e94560' };
```

### Ball-to-ball collision detection

Collision detection between two circles: measure the distance between their centres, and if it is smaller than the sum of the radii, they overlap.

```js
function handleCollisions() {
  var dx = ball2.x - ball1.x;
  var dy = ball2.y - ball1.y;
  var dist = Math.sqrt(dx * dx + dy * dy);
  var minDist = ball1.radius + ball2.radius;
  if (dist >= minDist) return;

  // Position correction: push both balls apart along the collision normal
  var overlap = (minDist - dist) / 2;
  var nx = dx / dist;
  var ny = dy / dist;
  ball1.x -= nx * overlap;
  ball1.y -= ny * overlap;
  ball2.x += nx * overlap;
  ball2.y += ny * overlap;

  // Velocity exchange (perfectly elastic collision, simplified for equal masses)
  var dvx = ball1.vx - ball2.vx;
  var dvy = ball1.vy - ball2.vy;
  var dvn = dvx * nx + dvy * ny;
  if (dvn > 0) {
    ball1.vx -= dvn * nx;
    ball1.vy -= dvn * ny;
    ball2.vx += dvn * nx;
    ball2.vy += dvn * ny;
  }
}
```

### Drawing the HP bar

Each ball shows an HP bar above it, and the colour follows the remaining health:

```js
function drawHpBar(ball) {
  var barWidth = ball.radius * 1.6;
  var barHeight = 6;
  var barX = ball.x - barWidth / 2;
  var barY = ball.y - ball.radius - 14;
  ctx.fillStyle = "#333";
  ctx.fillRect(barX, barY, barWidth, barHeight);
  var ratio = ball.hp / ball.maxHp;
  ctx.fillStyle =
    ratio > 0.5 ? "#4caf50" : ratio > 0.25 ? "#ff9800" : "#f44336";
  ctx.fillRect(barX, barY, barWidth * ratio, barHeight);
}
```

Clicking the canvas resets health so the collisions can be tested over and over.

## Stage four: object-oriented rewrite plus sound

### The Ball class

Wrap every property and method of a ball in an ES6 class — tidier code, easier to extend:

```js
export class Ball {
  constructor(x, y, radius, color, blockSize) {
    this.x = x;
    this.y = y;
    this.vx = (Math.random() - 0.5) * 6;
    this.vy = (Math.random() - 0.5) * 6;
    this.radius = radius;
    this.color = color;
    this.blockSize = blockSize;
    this.hp = 100;
    this.maxHp = 100;
    this.alive = true;
  }
  update(canvasW, canvasH) {
    // Move + bounce
  }
  draw(ctx) {
    // Pixel-block circle + HP bar
  }
  takeDamage(amount) {
    this.hp -= amount;
    if (this.hp <= 0) {
      this.hp = 0;
      this.alive = false;
    }
  }
}
```

> `export` is the ES Module keyword that hands the class in this file to other files.

### Web Audio API sound effects

Generate the sounds in pure code, with no audio files at all:

```js
// Collision sound — white noise + exponential decay
export function playHitSound() {
  var ctx = new (window.AudioContext || window.webkitAudioContext)();
  var size = ctx.sampleRate * 0.08;
  var buffer = ctx.createBuffer(1, size, ctx.sampleRate);
  var data = buffer.getChannelData(0);
  for (var i = 0; i < size; i++) {
    data[i] = (Math.random() * 2 - 1) * Math.exp(-i / (size * 0.4));
  }
  var source = ctx.createBufferSource();
  source.buffer = buffer;
  source.connect(ctx.destination);
  source.start();
}
```

The death sound uses a sawtooth wave with a frequency that slides down (from 500Hz to 80Hz), and ends up sounding like a drawn-out whimper.

### Death detection

A `prevAlive` array remembers whether each ball was alive on the previous frame, so the death sound fires once on the alive → dead transition instead of retriggering every frame.

## Stage five: special abilities plus a healing pickup

### The vampire ball

The big red ball (radius 45) heals for 30% of the damage it deals on contact:

```js
// Inside handleCollisions, where the damage is calculated
if (ball1 === vampireBall) {
  vampireBall.heal(baseDamage * (ball2.radius / avgRadius) * 0.3);
}
```

### The speed ball

The small yellow ball (radius 15) gains 5% speed on every collision, capped at 10:

```js
if (ball1 === speedBall && speedBall.alive) {
  var maxSpd = 10;
  speedBall.vx = Math.max(-maxSpd, Math.min(maxSpd, speedBall.vx * 1.05));
  speedBall.vy = Math.max(-maxSpd, Math.min(maxSpd, speedBall.vy * 1.05));
}
```

### The heart-shaped healing pickup

A heart spawns at a random position; touching it restores 5 HP, and it respawns after 5 seconds:

```js
export class Heart {
  spawn() {
    this.x = Math.random() * (canvasW - 2 * margin) + margin;
    this.y = Math.random() * (canvasH - 2 * margin) + margin;
    this.active = true;
  }
  checkCollision(ball) {
    var dx = ball.x - this.x;
    var dy = ball.y - this.y;
    return Math.sqrt(dx * dx + dy * dy) < ball.radius + this.radius;
  }
}
```

### Radius-weighted damage

Big balls hit harder and small balls take more. `avgRadius` makes damage proportional to radius:

```js
var avgRadius = (a.radius + b.radius) / 2;
a.takeDamage(baseDamage * (b.radius / avgRadius));
b.takeDamage(baseDamage * (a.radius / avgRadius));
```

## Stage six: particle effects plus frame-rate-independent timing

### Particle system

Each collision spawns 14 particles that scatter, slow down and fade out:

```js
function spawnCollisionParticles(x, y, colorA, colorB) {
  for (var i = 0; i < 14; i++) {
    var angle = Math.random() * Math.PI * 2;
    var spd = 1 + Math.random() * 4;
    particles.push({
      x,
      y,
      vx: Math.cos(angle) * spd,
      vy: Math.sin(angle) * spd,
      life: 0.5 + Math.random() * 0.5,
      maxLife: 1.0,
      color: Math.random() > 0.5 ? colorA : colorB,
      size: 2 + Math.random() * 4,
    });
  }
}
```

Every frame updates their position and applies drag (multiplying by 0.96); when a particle's life runs out it is removed from the array.

### A pixel-art heart

A 7×7 matrix of 0s and 1s describes the heart shape, drawn pixel by pixel:

```js
this.bitmap = [
  [0, 1, 0, 0, 0, 1, 0],
  [1, 1, 1, 0, 1, 1, 1],
  [1, 1, 1, 1, 1, 1, 1],
  [1, 1, 1, 1, 1, 1, 1],
  [0, 1, 1, 1, 1, 1, 0],
  [0, 0, 1, 1, 1, 0, 0],
  [0, 0, 0, 1, 0, 0, 0],
];
```

### Frame-rate-independent dt

The `timestamp` argument handed to the `requestAnimationFrame` callback is a millisecond-precision timestamp. Work out the time between two frames as `dt` in seconds and multiply every movement by `dt`:

```js
function gameLoop(timestamp) {
  var dt = Math.min((timestamp - lastTime) / 1000, 0.05); // cap at 50ms
  lastTime = timestamp;
  update(dt);
  draw();
  requestAnimationFrame(gameLoop);
}
```

That way the balls move at the same speed whether the frame rate is 30fps or 144fps.

## Stage seven: ES Module rewrite plus configuration-driven setup

### Modularisation

Turn every file into an ES Module:

```html
<script type="module" src="main.js"></script>
```

`Ball.js` exports with `export class Ball`, and `main.js` imports with `import { Ball } from './Ball.js'`.

### Centralised configuration

A `BALL_INIT` object holds each ball's initial parameters (position, velocity, radius and the rest):

```js
var BALL_INIT = {
  vampire: {
    x: 120,
    y: 200,
    vx: 3.2,
    vy: 1.6,
    radius: 45,
    color: "#ff0000",
    blockSize: 3,
  },
  speed: {
    x: 480,
    y: 200,
    vx: -5.6,
    vy: -4.4,
    radius: 15,
    color: "#ffff00",
    blockSize: 3,
  },
};

function createBall(key) {
  var cfg = BALL_INIT[key];
  var b = new Ball(cfg.x, cfg.y, cfg.radius, cfg.color, cfg.blockSize);
  b.vx = cfg.vx;
  b.vy = cfg.vy;
  return b;
}
```

Adding a ball means adding one entry to `BALL_INIT`, instead of pasting constructor calls everywhere.

## Stage eight: four-ball battle — stingers and webs

Expanding from two balls to four, with two newcomers that bring entirely new mechanics.

### Stinger

A small green ball (radius 22) that plants a stinger triangle on the border whenever it hits a wall. A stinger lasts 6 seconds, **sits flush against the border**, and **points into the field**.

```js
if (stinger.x <= stinger.radius) {
  // left wall
  sx = sz / 2; // base pressed against x=0
  sy = stinger.y;
  angle = Math.PI / 2; // tip pointing right
}
```

Any other ball that touches a stinger gets poisoned: 2 damage per second for 3 seconds. **The Stinger itself is immune.**

### Spider

A small white ball (radius 16) that pulls a web strand from its centre to the wall it touches. A web lasts 5 seconds, and any ball crossing the strand loses 1 HP.

```js
function distToSegment(px, py, x1, y1, x2, y2) {
  // Distance from a point to a line segment
  // Used to test whether a ball "crossed" the web
}
```

### Draw layering

Every element renders in layers so the visual stacking order stays correct:

```js
function draw() {
  drawWebs();       // bottom layer: webs
  drawStings();     // middle layer: stingers
  for (...) ball.draw(ctx);  // balls
  heart.draw(ctx);  // heart
  drawParticles();  // top layer: particles
}
```

## Stage nine: the hook mechanism — final architecture

Each ball's special behaviour (lifesteal, speed-up, dropping stingers, dropping webs) used to be hard-coded in `handleCollisions` and `update` inside `main.js`, held together by branches such as `if (vampire.alive)`. As ball types multiply, `main.js` only grows fatter.

### Hooks on the base class

Define three overridable methods in `Ball.js`:

```js
// Called when the ball hits a wall
onBounce(canvasW, canvasH) {}

// Called when the ball collides with another ball
onCollision(other, dvn, damage, avgRadius) {}

// Whether the ball is immune to a damage type
isImmuneTo(sourceType) { return false; }
```

### Each ball type as its own subclass

```bash
balls/
├── VampireBall.js     onCollision → lifesteal 30%
├── SpeedBall.js       onCollision → +5% speed
├── StingerBall.js     onBounce → drop a stinger + isImmuneTo('sting')
└── SpiderBall.js      onBounce → drop a web
```

### Thinning out main.js

Delete every `if (vampire)` and `if (speed)` branch and call the hooks uniformly:

```js
// Wall bounce
for (const ball of balls) ball.onBounce(canvas.width, canvas.height);

// Collision
a.onCollision(b, dvn, baseDamage, avgRadius);
b.onCollision(a, dvn, baseDamage, avgRadius);

// Stinger immunity
if (ball.isImmuneTo('sting')) continue;
```

A new ball no longer touches the collision or update logic at all: create a file and fill in the configuration.

## Conclusion

| Stage | What it produced         | Key concepts                              |
| ----- | ------------------------ | ----------------------------------------- |
| 1     | Canvas + pixel ball      | Canvas 2D API, pixel rendering            |
| 2     | Movement + bouncing      | Animation loop, boundary detection        |
| 3     | Two-ball collision + HP  | Circle collision, physics bounce, HP bar  |
| 4     | OOP + sound              | ES6 class, Web Audio API                  |
| 5     | Abilities + healing      | Inheritance, polymorphism, game pickups   |
| 6     | Particles + frame-rate independence | Particle system, dt timing   |
| 7     | Modules + configuration  | ES Modules, configuration-driven design   |
| 8     | Four-ball battle         | Stinger DOT, webs, draw layering          |
| 9     | Hook architecture        | Hook pattern, subclassing, immunity       |

The most valuable thing about the nine stages is their order: first make the ball move, then make two balls collide, and only then talk about architecture. Collision detection, particles and sound were each forced into existence by a concrete need — none of it was designed up front.

The hook architecture gathers that process into one place: adding a freezing ball, an exploding ball, networked play or an AI opponent needs nothing more than a subclass overriding the hook methods.[^4]

## References

- [Building a counter from scratch](counter.md): the smallest possible state management and rendering
- [Building a number-guessing game from scratch](number-guessing-game.md): an iterative practice project

[^1]: [ES6 Classes](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Classes)

[^2]: [Canvas 2D API](https://developer.mozilla.org/en-US/docs/Web/API/CanvasRenderingContext2D)

[^3]: [requestAnimationFrame](https://developer.mozilla.org/en-US/docs/Web/API/window/requestAnimationFrame)

[^4]: [Web Audio API](https://developer.mozilla.org/en-US/docs/Web/API/Web_Audio_API)
