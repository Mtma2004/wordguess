# Guess The Word

A Wordle-style game with five tries and three hints.

**[Live demo](https://wordguessmtma.netlify.app)**

![During a game](screenshots/preview-1.jpg)

## Features

- Five tries to find the hidden word
- Three hints
- Color feedback for every letter
- Keyboard support: arrows, Backspace and Enter

## How to use

1. Type one letter in each box, then click **Check Word** or press Enter
2. Orange: correct letter in the right place
3. Green: correct letter in the wrong place
4. Dark: the letter is not in the word
5. Click **Hints** to reveal a letter, or **Restart** for a new word

## Run it locally

```bash
git clone https://github.com/Mtma2004/wordguess.git
cd wordguess
npx serve .
```

Then open the address printed in the terminal. No build step or dependencies are needed, so you can also just open `index.html` in a browser.

## Built with

HTML, CSS, JavaScript

## Screenshots

**Winning**

![Winning](screenshots/preview-2.jpg)
