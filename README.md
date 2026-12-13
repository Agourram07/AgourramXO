# XO

Pixel tic-tac-toe on cloud paper. One HTML file, no build step.

## Play

Open `index.html` in any browser, or serve the folder:

```bash
python3 -m http.server 8000
```

Then visit http://localhost:8000

## Features

- 2 players on the same screen
- Play the computer on easy (it makes mistakes) or hard (minimax, it never loses)
- Scoreboard for X wins, draws, and O wins
- Winning line highlighted in signal orange
- Round tracking, and the starting player alternates each round
- Pixel-art X and O marks and cloud sprites, drawn as inline SVG
- Phone-first responsive layout

## Style

Built to the Obscura style reference: cloud mist `#e3f1fe` canvas, signal orange `#ff5e24` as the single accent, graphite ink `#232629`, Jersey 10 for display type and Manrope for body text (Google Fonts), white cards with 12 to 16px radius, 6px buttons, and an ember `#6c3200` footer.

## How it works

The whole game lives in `index.html`: markup, styles, and script. Hard mode uses a full minimax search, so the best possible result against it is a draw.
