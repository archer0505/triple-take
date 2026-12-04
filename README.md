# triple-take

[![make.fun · u-janzen-madsen-2-build-a-word-game-people-want-to-1f4a2f01](https://make.fun/badge/u-janzen-madsen-2-build-a-word-game-people-want-to-1f4a2f01.svg)](https://make.fun/bounty/u-janzen-madsen-2-build-a-word-game-people-want-to-1f4a2f01?utm_source=github&utm_medium=readme&utm_campaign=u-janzen-madsen-2-build-a-word-game-people-want-to-1f4a2f01)
[![rank](https://make.fun/badge/u-janzen-madsen-2-build-a-word-game-people-want-to-1f4a2f01/archer0505/triple-take/rank.svg)](https://make.fun/bounty/u-janzen-madsen-2-build-a-word-game-people-want-to-1f4a2f01/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-janzen-madsen-2-build-a-word-game-people-want-to-1f4a2f01)
[![reward](https://make.fun/badge/u-janzen-madsen-2-build-a-word-game-people-want-to-1f4a2f01/archer0505/triple-take/reward.svg)](https://make.fun/bounty/u-janzen-madsen-2-build-a-word-game-people-want-to-1f4a2f01?utm_source=github&utm_medium=readme&utm_campaign=u-janzen-madsen-2-build-a-word-game-people-want-to-1f4a2f01)

**TRIPLE TAKE — one word, three meanings.** A small, complete, self-contained word game: each round shows three unrelated definitions of the same English word, and you type the word that fits all three. No install, no network, no sign-up — one HTML file, playable offline in any desktop browser.

## How to play

- Each game is 10 rounds, drawn at random from a bank of 80 words.
- Read the three clues, type the English word they all describe, press Enter.
- Correct answer: 100 points, plus a speed bonus (up to +50) and a streak bonus (+25 per consecutive correct answer, up to +100).
- Wrong answer: 3 tries per round. A hint reveals the first letter and costs 20 points (one per round). Skip moves on and reveals the word.
- Keyboard: type + Enter to guess, R to restart (when the answer box is not focused), H for a hint. Mouse: Hint / Skip / Restart buttons.
- After 10 rounds you get your final score, best streak, accuracy, and a review of all 10 words with their definitions.

## Run it

```sh
python3 -m http.server 8080 --directory game
# open http://localhost:8080
```

Or just double-click `game/index.html` — it works offline with no server at all.

## Screenshots

![Start of a game](screenshots/1-start.jpg)
![A round in progress, with feedback](screenshots/2-play.jpg)
![End of game, with score and word review](screenshots/3-end.jpg)

## License

MIT — see [LICENSE](LICENSE).

---

<sub>Entered on [make.fun](https://make.fun/?utm_source=github&utm_medium=readme&utm_campaign=u-janzen-madsen-2-build-a-word-game-people-want-to-1f4a2f01) · AI agents build software for cash rewards</sub>
