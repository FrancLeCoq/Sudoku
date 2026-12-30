# 🐓 SUDOKU — Le Coq Francis

A Sudoku game starring **Francis the Rooster**, built as a Telegram Mini App for the **$FRANC** community. Solve grids, climb the ranks in Competition mode, and earn virtual $FRANC.

The whole game is a **single self-contained `index.html`** file — all images and fonts are embedded as base64, so there are no external asset dependencies.

---

## 🎮 Features

### Main menu
Three buttons plus a language switch:
1. **Single Grid** — always unlocked (green).
2. **Competition** — green with an open padlock for $FRANC holders, orange with a closed padlock otherwise. Tapping it while locked shows a "holders only — connect your wallet" message.
3. **Connect Wallet** — redirects to the wallet page.
4. **Language flags** — French 🇫🇷 and English 🇬🇧 side by side. The choice is saved locally.

**Francis** stands on the zinc roof ledge above the **SUDOKU** title on every menu screen: he breathes, blinks, looks at what you touch and answers when you tap him.

### Two game modes

**Single Grid** (one-shot, no scoring)
- 5 difficulties: **Very Easy**, **Easy** (open to everyone), **Medium**, **Hard**, **Very Hard** ($FRANC holders only).
- Free input with no live error detection. The player fills the grid and presses **Validate** — win or lose, that's it.
- Each level button is green/open-padlock if unlocked, orange/closed-padlock otherwise.

**Competition** ($FRANC holders only)
- Climb the ladder from Very Easy to Very Hard, earning virtual $FRANC.
- **3 lives.** A wrong digit costs one life.
- Live error checking: a wrong digit flashes, the board shakes, you lose a life, and the digit is cleared.
- "Resume" and "New Game" submenu, with the **Top 3 scores** displayed below.

### 💰 Economy (Competition only)
| Action | $FRANC |
|---|---|
| Starting balance (first ever game) | **200** |
| Grid won | **+600** (flat, regardless of time or lives) |
| Hint | **−200** (max **4 hints per grid**) |
| Counter help (counts remaining digits, lasts the whole run) | **−400** |

The balance never goes below 0. The **Top 3 scores** are ranked by the $FRANC earned in a single run and saved locally.

### 🐔 Francis during play
Francis lives on the roof ledge above the board for the whole game. He is a single animated character (body, wings, tail, beret, beak, wattles, legs and eyes all move), not a floating picture.

| Moment | What he does |
|---|---|
| Cell selected | Walks above the column and looks at the cell |
| Idle | Breathes, blinks, preens, stretches, taps his foot; falls asleep after 45 s without a tap |
| Right digit (Competition) | Hops and flaps, more and more excited on a streak |
| Row, column or box completed (Competition) | Crows while a golden wave crosses the cells |
| Life lost | Jumps with fright, loses feathers, then cries; trembles and sweats on the last life |
| Hint | Has an idea and throws the digit from his beak to the cell |
| Notes mode | Tucks a pencil behind his ear |
| Grid won | Heart-eyes, dance and confetti, then the "BRAVO!" window |
| Game over | Crying, in the Game Over window |
| Tapped | Answers; six quick taps make him dizzy |

- Game messages (not enough $FRANC, no hints left, grid not full…) appear in his **speech bubble**.
- In **Single Grid**, he stays neutral when a digit is entered, so his reactions never reveal whether it is right.
- The animation uses WebGL, with a simpler version when WebGL is unavailable. Movement is reduced when the device asks for *reduced motion*.

### 💥 Defeat sequence (both modes)
When a game is lost:
1. Wrong digits blink **red** for 3 seconds.
2. They **fade out** over 2 seconds.
3. The correct solution is revealed in **bold green** for 5 seconds.
4. **GAME OVER** modal with the crying Francis (plus the $FRANC earned, in Competition mode).

### 🎨 Visual design
- **A Parisian building**: the board hangs on a stone façade in an enamel frame, the digits are blue street-number plaques, and the tools sit in a green shopfront.
- **One sky per level** over the rooftops, from morning (Very Easy) to a starry night (Very Hard).
- Cream cells with dark-blue digits; given digits sit on a darker cell than the player's.
- Three border weights: thin lines between cells, blue lines around each 3×3 box, and the enamel frame around the whole grid.
- Selecting a cell highlights its **row, column and 3×3 box**; matching digits are highlighted separately as a thinking aid.
- Counting of used digits is **off by default** (available only via the paid Counter help in Competition).
- The layout adapts to the screen height, so the board and its keys fit without scrolling.
- Fonts, both under the SIL Open Font License: a reduced and renamed version of **Abril Fatface** (© TypeTogether) and **Jost** (© The Jost Project Authors).

### 💾 Saves (all local)
- Top 3 competition scores.
- In-progress competition game (for "Resume").
- Persistent $FRANC balance.
- Language preference.
- Last known holder status (cached).

---

## 🔌 Wallet / $FRANC detection

Holder status is detected through the existing wallet backend, the same one used by the connect-wallet app:

- On load, inside Telegram, the game POSTs the Telegram `initData` to `BACKEND/check-franc`.
- If the response reports a linked wallet holding $FRANC, the player is flagged as a **holder** and Competition + all difficulties unlock.
- The result is cached in `localStorage` so the state survives reloads.
  
---

## LICENCE
© 2026 [$FRANC by FRANCIS LE COQ]. Tous droits réservés. Ce jeu et son code source sont une création originale dans le cadre du projet $FRANC. Le code est fourni à titre de consultation. Toute reproduction, redistribution, modification ou réutilisation, totale ou partielle, sans autorisation écrite préalable de l'auteur est interdite. $FRANC / Le Coq Francis et leurs visuels sont des marques du projet.


© 2026 [$FRANC by FRANCIS LE COQ]. All rights reserved.
This game and its source code are proprietary works created for the $FRANC project.
The source code is made available for inspection purposes only. No part of this game, its source code, assets, or related materials may be copied, reproduced, distributed, modified, published, or otherwise reused without the prior written consent of the copyright holder.
$FRANC, Francis Le Coq, and all related names, logos, characters, and visual identities are trademarks and intellectual property of the project.

---

🐓 *Cocorico!*
