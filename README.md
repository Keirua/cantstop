# Can't Stop - Dice Roller & Pairing Helper

**[Play it here](https://keirua.github.io/cantstop/)**

![Screenshot](doc/screenshot.png)

## What is this?

[Can't Stop](https://en.wikipedia.org/wiki/Can%27t_Stop_(board_game)) is a classic push-your-luck dice game. On each turn you roll 4 dice, split them into 2 pairs, and advance runners up columns numbered 2-12. You can only have 3 active columns at a time — if you roll and can't use any column, you bust and lose all progress for the turn.

This tool replaces the physical dice and does the mental math for you: it rolls the dice, shows you which pairings are valid given your current runners, and lets you pick one with a single click. Useful when you want to speed up the game or play without physical dice.

## How to use during a real game

1. **Start your turn** — press **Space** (or tap Roll Dice) to roll
2. **Pick a pairing** — the 3 cards show your options. Green = valid, red = can't play. Click a green card to activate those columns as runners
3. **Keep going** — press **Space** again to roll. The app tracks your 3 runners and shows which pairings are still available
4. **Stop voluntarily** — when you decide to bank your progress on the physical board, press **Enter** (or tap Clear Runners) to reset for the next player
5. **Bust!** — if no pairing is valid after a roll, the app shows a BUST banner. Press **Enter** to reset
6. **Win a column** — double-click a runner button to mark that column as won. It will be locked out of future pairings

## Features

- Roll 4 dice (click or press **Space**)
- See the 3 possible pairings with valid/invalid indicators
- Hover a pairing card to see the dice formula
- Click a valid pairing to activate its runners
- Track up to 3 active runners (columns 2-12)
- Mark columns as won (double-click)
- **Cheat mode**: toggle the checkbox to see the exact probability of not busting on the next roll (hover the **?** icon)

## Keyboard shortcuts

| Key | Action |
|-------|--------------|
| Space | Roll dice |
| Enter | Clear runners |

## License

[MIT](LICENSE)
