# Neon Relay

[Play Neon Relay](https://schneipp.github.io/neon-relay/) · [Download the standalone HTML](https://github.com/schneipp/neon-relay/releases/latest/download/Neon-Relay.html)

Stack blocks across 19 worlds. Clear ten rows to change the scene, speed, and music. The last world runs until the grid fills.

## Retro worlds

Select a starting level on the title screen. The original nine worlds lead into ten animated retro-computing scenes.

| Level | Theme | Level | Theme |
| --- | --- | --- | --- |
| 10 | Amstrad CPC | 15 | MS-DOS |
| 11 | Atari ST | 16 | Macintosh |
| 12 | C64 SID | 17 | BBC Micro |
| 13 | UNIX TTY | 18 | Apple II |
| 14 | ZX Spectrum | 19 | Mainframe |

## High scores

Save a nickname after a run for the local top 10. The level column shows the starting and finishing levels, so you can compare runs at similar speeds.

- **Challenge link** copies a link with the starting level, finishing level, row count, and score. Send it to a friend to play from the same level. No sign-in is needed.
- **Global** shows the ten highest self-reported scores, one per GitHub account. To enter, select **Copy score code** and paste the code alone in a new comment in the [score thread](https://github.com/schneipp/neon-relay/issues/1). Select Global again to refresh. Your GitHub username and run statistics are public. Delete your comment to withdraw that entry.

The game never posts on your behalf. Global standings require a connection to the GitHub API and may be temporarily unavailable if its request limit is reached.

## Playing offline

Download the HTML file and open it in a WebGL 2 browser. The engine, artwork, beat maps, and all four tracks are embedded. No server or installation is required. Scores and unfinished runs stay in the current browser when local storage is available.

## Settings

Open **Settings** from the title screen or pause menu to change music volume or toggle 3D effects. These preferences are saved in your browser. Music at zero leaves game sounds on. Turning off 3D keeps the grid front-facing and disables the tumbling block effect.

## Controls

| Action | Keyboard |
| --- | --- |
| Choose a level or move | Left / Right or A / D |
| Rotate clockwise / counterclockwise | Up / Z |
| Soft drop / instant drop | Down / Space |
| Hold or swap a piece | C |
| Fire a pulse after three rows | E |
| Pause / resume | Esc or P |
| Return to the menu while paused | Q |
| Mute all audio / next song | M / T |
| Music volume down / up | − / + |
| Toggle 3D effects | V |
| Fullscreen | F |

On touchscreens, use the on-screen controls. Tap an occupied row during Freeze to erase it.

## Pickups

Land a piece on an icon within three drops to collect it.

- **Freeze** stops play while you choose a row with Up or Down and erase it with Space.
- **Blowup** destroys blocks within a five-cell radius.
- **Completer** fills the pickup row and up to four rows below it.
- **Surge** doubles the points from the next five pieces.

## Credits

Music by ramsleprince. The bundled Three.js r180 engine includes its MIT notice in the HTML.
