# LinkedIn Duel

**Fast 1v1 logic games inspired by LinkedIn puzzles. Challenge a friend and race on the same board.**

### ▶ [Play now: lazarb01.github.io/duel](https://lazarb01.github.io/duel/)

![LinkedIn Duel screenshots](screenshots.png)

## How a duel works

1. **Create a room** and send the link (or the 4-letter code) to a friend.
2. **Place your chips.** Before the match, each player secretly puts chips 1, 2, 3… on the games, the biggest where they feel strongest.
3. **Play at the same time.** Both players get the exact same level and see each other's progress live.
4. **The faster player takes the pot** (both chips), multiplied by up to ×2 depending on how much faster they were.

Most points after all games wins. There is also a **Practice** mode for playing solo.

## Games

| Game | Goal |
|---|---|
| **Sumbreak** | Merge equal neighbouring numbers until one is left |
| **Zip** | Draw one path through every cell, hitting the numbers in order |
| **Patches** | Split the board into rectangles that match the clues |
| **Mini Sudoku** | Numbers 1–6 in every row, column and box |
| **Queens** | One queen in every row, column and colour region, none touching |

Every game has 4 difficulties (Easy, Medium, Hard, Expert, plus Mixed) with 400 levels each, and a level never repeats for the same pair of players.

## Under the hood

- **One HTML file**, no build step, no backend: plain JavaScript, inline SVG for the boards, Web Audio for sound.
- **Real-time 1v1** over MQTT on public WebSocket brokers, with automatic fallback to another broker, message replay after reconnects, and match resume if iOS reloads the tab.
- **Built-in solvers** for every game power the hints (including "back to the last move that is still solvable" in Sumbreak).
- **Scoring** is integer-exact: times are rounded to a tenth of a second and the speed multiplier is computed without floating-point edge cases.
- **Share as image**: the final result card is rendered to a canvas and shared through the native share sheet.

---

Fan-made side project, not affiliated with or endorsed by LinkedIn.
