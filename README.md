<img src="assets/cover.png" width="100%" alt="Gus the G.O.A.T.: a slot game with its own math engine and browser client">

# Gus the G.O.A.T.

Gus the G.O.A.T. is a browser slot game from Money Labs, my game studio. I built the math engine, the simulation tools and the game client.

**Status:** playable and in final checks. Not released yet. The source and the exact math are private, so this page covers how it's put together.

<img src="assets/golden-glare.gif" width="100%" alt="Gus lowers his glasses, the board turns gold and every square reveals a coin">

*A recorded test round running in the real game with a demo balance. I picked it because it shows Golden Glare, a rare feature. Most rounds look nothing like this one.*

## The main idea: the client never decides anything

```mermaid
flowchart TD
    A[Rules and weights] --> B[Python engine<br>simulates rounds]
    B --> C[Pick and weight<br>published rounds]
    C --> D[Verify payouts]
    D -->|out of range| A
    D -->|pass| E[Published math files]
    E --> F[Game server<br>picks a round]
    F --> G[PixiJS client<br>plays it back]
```

Every possible round is generated ahead of time. The game platform's server picks one, and the browser animates the list of events it receives. The client has no code that can change a result, which makes the game easier to test and harder to cheat.

## The math

- The engine models a 6x5 grid with cluster wins, cascades, wilds, fireworks, multipliers and three bonus rounds.
- Every simulated round has its own seed, so I can replay any of them exactly.
- There are five ways to play at different prices. Tuning keeps the long-run payout of all five within 0.16 percentage points of each other.
- A separate script recalculates payouts from the published files instead of trusting the simulator.
- When I added a new feature, a regression test proved the new engine still produced the old version's rounds exactly with that feature off.

## The client

| Normal play | Bonus intro |
| --- | --- |
| <img src="assets/board.jpg" alt="The 6x5 board with Gus beside it"> | <img src="assets/bonus-intro.jpg" alt="Bonus intro sign reading Full Send, 12 free spins"> |

- About 12,400 lines of TypeScript on PixiJS 8.
- The code that orders events and counts money has no graphics in it, so it can be tested on its own.
- If the connection drops mid-round, the game picks the round back up on reload.
- Layouts cover desktop, phones and very small popout windows.
- Reduced motion settings are respected.
- A round that pays back less than it cost is never celebrated as a win.

<img src="assets/phone.jpg" width="300" alt="The game on a phone">

## Testing

343 automated tests pass as of December 22, 2026: 321 for the client and 22 for the math. A browser test suite also plays the game against a stand-in server, including dropped connections, low balance and reloading in the middle of a round.

## A tradeoff from the latest version

Adding sticky wilds made the game pay out more, so something else had to pay for it. I chose to make bonus rounds rarer and lowered some coin weights. The base game now wins slightly more often and swings a little harder, with the long-run payout almost unchanged.

## Built with

Python, NumPy, TypeScript, PixiJS 8, Vite, Vitest, Playwright

I built this with Claude Code, and the character art and video clips are AI-generated. I made the design, math and release decisions. AI wrote most of the code.

*This is a game for adults in places where online casino games are legal. Nothing here is an invitation to gamble.*
