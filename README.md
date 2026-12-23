# Highbeams

A word game prototype. Each round has 3 hidden words of 4 to 6 letters. Drag to draw a line, and a word lights up only where a line crosses it.

**Play:** https://acuteapps2026.github.io/Highbeams/

## Rules

- Every word starts with one line already drawn, level through the exact middle. It counts as line 1.
- You can draw up to 4 more lines. Each one must cross an earlier line on the screen.
- You get one guess per word. A wrong guess scores 0 and moves you on to the next word.
- Fewer lines score more: 5 points with only the given line, down to 1 point with all five.
- The most you can score in a round is 15.

## Testing

Open **Test settings** under the title to turn the crossing rule off or change the letter and line thickness.

For now, everyone gets the same words on the same date. Refreshing goes back to the day's first 3 words, and **Play 3 more** moves on to the next 3. Later, there will be one set of 3 a day from a master list.

The whole game is in `index.html`. There is no build step.
