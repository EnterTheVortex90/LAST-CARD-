# Last Card!

Live site: https://EnterTheVortex90.github.io/LAST-CARD-/ — repo: EnterTheVortex90/LAST-CARD-

UNO-style multiplayer card game. The TV shows the table — draw pile,
discard pile, and every player's hand as fanned card backs — and each
player's phone is their private hand.

Same red / yellow / green / blue colours as UNO, with our own name and
card design (not official UNO).

## How to play

1. Open this site on the TV (or a laptop plugged into the TV / shared
   on Discord). That's the host board.
2. On your phone, scan the QR code on the board — or open the game link
   and tap **Join a room**, enter the 4-letter code and pick your name.
3. Your name appears in the lobby on the TV. The host taps **Start**.
4. You get 7 cards on your phone. Play a card that matches the discard
   pile by colour, number or symbol. Can't play? Draw a card.
5. First to empty their hand wins. Then **Rematch** or **Exit**.

No phone handy? **Preview my hand** starts a demo game against demo
players on the same screen.

## Rules (locked)

- 2–4 players, host plays, 7 cards each.
- Match colour, number or symbol. Draw 1 if you can't play; if the
  drawn card matches you may play it straight away.
- Skip, Reverse (acts as Skip with 2 players), Draw 2, Wild, Wild Draw 4.
- **+2 stacks on +2 only** — it keeps building until someone can't stack
  and must draw the whole total and miss their turn.
- **+4 is instant** — no stacking, no challenge. Next player draws 4
  and misses their turn.
- **LAST CARD! is automatic** — when you're down to 1 card the TV and
  your phone flash it. No button, no penalty.
- Classic only, no house rules. Single game winner, then Exit or Rematch.

## How live joining works (no server)

The site is static (GitHub Pages). Phones connect straight to the host
board using PeerJS (free cloud broker): the host opens a peer called
`lastcard-XXXX` (XXXX = room code) and holds the real game state; every
move a phone makes is sent to the host, validated there, and the new
state is broadcast back. Other players' hands are never sent to your
phone — only card counts.

Limits, honestly:

- The host tab must stay open for the game to live. If it closes, the
  game ends. A phone that disconnects mid-game has its seat taken over
  by a demo player so the game can finish; it can rejoin with the QR
  code for the next game.
- Everyone needs internet (phones and TV reach the PeerJS broker).
- After a game ends, phones go back to the join screen — scan again
  for the next game.

## Files

- `index.html` — the whole game in one file (board, lobby, phone hand,
  QR code, PeerJS joining). No build step.
