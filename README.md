# ICEBREAKR

A mobile-friendly conversation card game. Tap the card, pass the phone around, and answer the prompt.

**Live demo:** https://icebreaker-vert.vercel.app

## Features

- 200 prompts across six categories:
  - 🔥 Hot Takes
  - 🤔 Would You Rather
  - ⚡ This or That
  - 💭 Get Real
  - 🎯 Do It Now
  - 👉 Most Likely To
- Shuffle mode draws from every category
- Category chips filter the deck
- Cards are shuffled and don't repeat until the deck runs out, then it reshuffles
- Draw the next card by tapping the card, swiping left or right, pressing the Next button, or using Space / Arrow Right
- Each category has its own accent color
- Single `index.html` file with no build step or dependencies

## Run locally

Open `index.html` in a browser, or serve the folder:

```bash
python3 -m http.server 8000
```

Then visit http://localhost:8000.

## Tech stack

- HTML
- CSS
- Vanilla JavaScript
- Google Fonts (Syne, Inter)

Hosted on Vercel.

## License

[MIT](LICENSE)
