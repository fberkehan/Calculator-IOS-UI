# Calculator-IOS-UI

A browser-based calculator styled after the iOS calculator and shown inside an iPhone frame.

## Overview

A static page built with HTML, CSS and JavaScript. The calculator buttons mimic the iOS layout (grey function keys, orange operator keys) and are rendered over an SVG iPhone outline.

## Features

- iOS-style keypad with digits, decimal point, AC, sign toggle, percent, divide, multiply, subtract, add and equals.
- Display area showing the current input and result.
- iPhone frame drawn with an SVG image.

## Tech stack

- HTML, CSS, vanilla JavaScript

## Getting started

Open `index.html` in a browser. No build step or server is needed. One icon is loaded from an external CDN, so an internet connection is needed for it to appear.

## Project structure

```
index.html   Markup
main.css     Styling
main.js      Calculator logic
iphone.svg   Phone frame
barkod.png   Decorative image
```

## Notes

This is an early project from 2022-2023, kept here for reference. The logic in `main.js` contains several experimental versions of the same functions and uses `eval`, so it is not a reference implementation.
