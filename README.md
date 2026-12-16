# Ghosty Bingo

Ghosty Bingo is a customizable multiplayer challenge board designed for Counter-Strike, community events and livestreams. Players complete individual challenges, track progress and work together to achieve Bingo.

The application runs directly in the browser using HTML, CSS and JavaScript. No Firebase, backend, account or installation is required.

## Features

- Customizable board size, challenge names, player names and colors.
- Support for up to eight players.
- Individual Bingo and collaborative Team Bingo across rows, columns and diagonals.
- Animated golden borders, with a brighter effect for mixed Team Bingo lines.
- Independently adjustable Bingo animations.
- Optional per-field counters with custom targets and individual player progress.
- Automatic colored completion circles when counter targets are reached.
- Permanent challenge pool with completion history and player statistics.
- Shuffle mode with challenge filters, duplicate prevention and lockable fields.
- Session history and JSON backup import/export.
- Dedicated, clean overlay page for livestreams.

## How to play

1. Open the website and configure the board, players and challenges using **Edit board**.
2. Select a player before clicking a challenge.
3. For standard challenges, left-click to toggle completion.
4. For counter challenges, left-click to increase progress and right-click to decrease it. Reaching the target automatically displays a colored completion circle.
5. Complete a row, column or diagonal individually or together to achieve Bingo.

Counters are disabled by default. Enable the counter switch in a field's settings and enter a target to track numerical progress.

## Settings

| Tab | Description |
| --- | --- |
| General | Configure board size, players, challenge names, counters and locked fields. |
| Effects | Enable or disable individual and Team Bingo animations. |
| Statistics | View individual, collective and all-player challenge completion. |
| Challenge pool | Save challenges and filter them by completion status. |
| Shuffle | Generate a new board from eligible saved challenges while retaining locked fields. |
| History & backup | Review previous sessions and export or import saved data. |

Challenge statuses are calculated for the active players: **New** means nobody has completed the challenge, **Someone passed** means some players have completed it, and **Accomplished** means everyone has completed it.

## GitHub Pages

The website can be hosted for free using GitHub Pages. Upload `index.html`, `overlay.html`, `app.js`, `model.js` and `style.css` to the repository root. Enable GitHub Pages under **Settings → Pages**, using the desired branch and root directory.

## Streaming overlay

Use the OBS overlay link provided by the website to display the board without editing controls. The overlay and control page share updates when they use the same browser storage context. If OBS uses separate browser storage, capture the overlay tab using Window Capture instead.

## Data storage

Board progress, challenge collections, settings and session history are stored locally in the browser. Resetting progress or shuffling the board archives the current results without deleting the challenge collection.

Keep the same website address, URL hash and browser profile to access saved data. Export JSON backups regularly, especially before clearing browser data or moving to a different device. Importing a backup replaces the current local data after confirmation.

Live synchronization between separate devices or independent browser storage contexts is not supported without an additional synchronization service.
