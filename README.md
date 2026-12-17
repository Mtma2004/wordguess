# Guess The Word

A Wordle-style game with five tries and three hints.

**[Live demo](https://wordguessmtma.netlify.app)**

![During a game](screenshots/preview-1.jpg)

## Features

- 109 words from topics such as animals, food, countries, sports and technology
- A topic and a clue for every word
- Five tries to find the hidden word
- Three hints
- Color feedback for every letter
- Keyboard support: arrows, Backspace and Enter

## How to use

1. Read the topic and the clue at the top
2. Type one letter in each box, then click **Check Word** or press Enter
3. Orange: correct letter in the right place
4. Green: correct letter in the wrong place
5. Dark: the letter is not in the word
6. Click **Hints** to reveal a letter, or **Restart** for a new word

## Run it locally

```bash
git clone https://github.com/Mtma2004/wordguess.git
cd wordguess
npx serve .
```

Then open the address printed in the terminal. No build step or dependencies are needed, so you can also just open `index.html` in a browser.

To add words, edit `words.js`. Each word needs a topic and a clue.

## Built with

HTML, CSS, JavaScript

## Screenshots

**Winning**

![Winning](screenshots/preview-2.jpg)
