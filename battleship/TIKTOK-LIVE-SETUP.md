# SEA HUNT on TikTok LIVE (PC)

## How the overlay works
The LIVE overlay is a read-only spectator connection to the host's existing SEA HUNT room. It does **not** join as a fifth player and does not take one of the four player slots. It mirrors the live 3×3 game state, rankings, guesses, hits, misses, eliminations and current turn without refreshing.

## Setup
1. Open SEA HUNT on the streaming PC: https://tga55555.github.io/battlefield-game/battleship/
2. Create a game and share the six-character room code with the players.
3. In TikTok LIVE Studio, add a Browser source using:
   `https://tga55555.github.io/battlefield-game/battleship/live.html?room=ROOMCODE`
4. To let chat submit guesses, one of the four players must use the exact name **TikTok Crew** (or set `&name=Exact%20Player%20Name` in the overlay URL to match that player's name). Enter the matching player name in the overlay URL.
5. Start TikFinity Desktop on the same streaming PC and connect its Event API at `ws://localhost:21213/`.
6. When the matching player is the active shooter, viewers can type `!fire B2` using coordinates A1–C3. The host validates the turn and square before accepting the guess. `!help` displays a reminder.
7. Use the overlay's Test field to test the command when that player has the turn.

## Important
- The host and overlay must both stay open during LIVE.
- The overlay is spectator-only and does not consume a player slot.
- Chat guesses are accepted only while the named player is the current shooter. The game still enforces the existing four-player, one-guess-per-turn rules.
- TikFinity's local WebSocket requires TikFinity Desktop and the browser overlay to run on the same PC. Test the chat connection before going LIVE.
