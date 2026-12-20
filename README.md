# Chess VR Overhaul remote switch

This branch holds one file, `live.json`, read by the Chess VR Overhaul app at start and before each chess.com game it shows on its 3D board.

- `chessComLive`: `false` turns off every chess.com live feature in all installed copies: the game on the 3D board, moves sent from it, and the friends list. chess.com's own page in the headset keeps working.
- `minimumVersion`: copies older than this version (MAJOR.MEDIUM.MINOR) keep the live features off.

If the app cannot read this file, it keeps the live features off.
