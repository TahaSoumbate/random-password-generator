# Random Password Generator

A small web app that creates a 14-character password and copies it in one click. Built with plain HTML, CSS and JavaScript.

**Live demo:** https://tahasoumbate.github.io/random-password-generator/

This was my first project with HTML, CSS and JavaScript. I built it by following a YouTube tutorial, and I'm keeping it as it was.

## Features

- Generates a 14-character password with uppercase and lowercase letters, numbers and symbols
- Copies the password to the clipboard with the copy icon
- Shows a confirmation message after copying

## Run it locally

No install or build step. Download the project and open `index.html` in your browser. The copy icon loads from a CDN, so you need an internet connection to see it.

## What I practised

- Selecting elements and handling click events
- Building a string with a loop and `Math.random()`
- Using the Clipboard API
- Animating a notification with a CSS class and `setTimeout`

## Limitations

Passwords are generated with `Math.random()`, which is not cryptographically secure. This is a practice project, so don't use these passwords for real accounts.

## Author

Taha Soumbate: [GitHub](https://github.com/TahaSoumbate) · [LinkedIn](https://www.linkedin.com/in/taha-soumbate)
