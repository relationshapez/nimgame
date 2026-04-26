# Nim Game

This is a browser-based two-player Nim game. It was designed as a simple, mobile-friendly classroom tool for exploring the mathematics of impartial games.

Because the tool is contained in a single HTML file, it can be used locally in a browser or hosted through GitHub Pages for easy student access.

## What the tool does

Nim Game lets two players set up any number of piles and then take turns removing items from one pile at a time.

The normal-play rule is used:

> Whoever takes the last item from the last pile wins.

## How to use

### Run locally

1. Download or clone this repository.
2. Open `index.html` in a modern web browser.
3. Use **Setup** mode to create the starting piles.
4. Switch to **Play** mode when both players are ready.

### Run remotely

Access the tool at:

https://relationshapez.github.io/nimgame/

## Setup mode

In **Setup** mode, players may create the starting position.

You can:

- add a new pile
- remove a pile
- increase or decrease the number of items in a pile
- set any non-zero number of items in each pile

There is no fixed limit on the number of piles, though very large games may become less convenient on a small screen.

## Play mode

In **Play** mode, players alternate turns.

On each turn:

1. Choose one pile.
2. Remove at least one item from that pile.
3. Click **End Turn**.

A player may adjust their choice before ending the turn. In particular, if they remove too many items by mistake, they may put items back into the same pile, but not beyond the number that pile had at the start of the turn.

During a turn, only one pile can be edited. To choose a different pile, the player can use **Cancel Turn** and then make a new choice.

## Classroom use

This tool is intended for classroom exploration of Nim and related mathematical ideas. It can be used before introducing formal strategy, allowing students to play several games and look for patterns.

Possible classroom prompts include:

- Which starting positions feel good for the first player?
- Which starting positions feel good for the second player?
- Can you find a move that leaves your opponent in a bad position?
- What changes when there are two piles? Three piles? Many piles?
- Can you describe a winning strategy without testing every possible move?

The game can also be used as a gentle entry point into later topics such as binary notation, parity, invariants, and the nim-sum.

## Design notes

The interface is intentionally minimal:

- single-file HTML
- no external dependencies
- mobile-friendly controls
- large buttons suitable for phones or tablets
- George Washington University buff and blue color scheme

## File overview

- `index.html` — the main interactive browser tool
- `README.md` — repository overview and usage guide
- `LICENSE` — MIT license text

## License

Copyright (c) 2026 Alan Miller.

This project is released under the **MIT License**.

See the [`LICENSE`](LICENSE) file for the full license text.
