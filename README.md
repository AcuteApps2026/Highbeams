# Highbeams

A word game prototype. A 4 to 6 letter word is hidden on the screen. Drag to draw a line, and the word lights up only where the line crosses it.

**Play:** https://acuteapps2026.github.io/Highbeams/

## Rules

- You get 5 lines and one guess. A wrong guess ends the game.
- Each new line must cross an earlier one on the screen.
- Fewer lines score more: 5 points for one line, down to 1 point for five.

## Testing

Open **Test settings** under the title to switch line rules on or off and change the letter and line thickness.

For now, every game picks a random word, without repeats on the same device. Later, everyone will get the same word each day from a master list.

The whole game is in `index.html`. There is no build step.
