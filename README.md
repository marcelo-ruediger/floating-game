# Floating Game

A small browser game: keep the ball floating, dodge the obstacles, and see how fast you can go.

**▶ Play it: <https://marcelo-ruediger.github.io/floating-game/>**

![The game: a white ball, an orange obstacle and the score](screenshot.webp)

## How to play

Gravity pulls the ball down. Every press pushes it back up. Fly past the orange obstacles without
hitting them, and stay away from the top and bottom borders.

| Input                         | What it does                 |
|-------------------------------|------------------------------|
| `Space`, click or tap         | Start the game / float up    |
| `Enter`                       | Start the game               |
| `Esc`                         | Stop and reset               |

- Each obstacle you pass is one point.
- Every three points the obstacles get faster.
- Touching an obstacle or a border ends the round.

It works with keyboard, mouse and touch, so it also runs on a phone.

## How it is built

Plain HTML, CSS and JavaScript, with no libraries and no build step. The game is drawn on a
`<canvas>` and everything lives in [`script.js`](script.js):

- **Game loop:** `requestAnimationFrame` redraws the scene every frame.
- **Gravity:** the ball has a vertical speed that grows each frame up to a maximum; a press sets
  it to a fixed upward speed.
- **Collision detection:** a bounding-box check between ball and obstacle, plus the two borders.
- **Difficulty:** the obstacle speed rises with the score, and each obstacle appears at a random
  height.
- **Sound:** short effects for a point, a speed-up and game over.

## Run it locally

Download or clone the repository and open `index.html` in a browser. Nothing needs to be installed.

## About

Built in 2024 by Marcelo Ruediger and Thomas Andersen during the Kreativstorm front-end course.
The typeface is Roboto (its licence is in [`Roboto/`](Roboto/LICENSE.txt)).
