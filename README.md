# Ghosty Bingo V2.0 – Team Bingo & Challenge Manager

Static website, no Firebase, no external scripts, no backend.

## Install on GitHub Pages
Upload index.html, overlay.html, app.js, model.js and style.css to the root of your existing ghosty-bingo repository. Replace the old versions. Keep the existing Pages URL and hash (#key=...). Refresh with Ctrl+F5. The old config.js is no longer used and can be removed.

## Play
Select a player, then click a standard challenge to toggle its colored circle. For a counter challenge left-click adds one; right-click subtracts one. At the limit the counter becomes a solid circle. Right-clicking again reopens the counter. Each player has independent progress.

Edit board opens the General tab and lets you change each field's name, Counter switch, numeric limit and shuffle lock. Counter is OFF by default. Names are displayed exactly as typed: enter “10 Scout Kills” if you want that exact title. Save board commits changes and adds non-empty challenges to the permanent pool. Changing challenges, size or removing players archives previous progress before resetting it. Player IDs stay stable when renamed. Removing and re-adding a player creates a new identity.

Team Bingo counts every complete row, column and diagonal covered collectively by any players. A line completed by one player alone uses the individual gold border; genuinely mixed lines use the brighter six-pixel team border. Both effects can be independently switched off. When a mixed and individual line intersect, the brighter border wins.

Settings tabs: General, Effects, Statistics, Challenge pool, Shuffle, History & backup. Statistics include unique challenges completed during archived sessions and the current session. New = none of the active players completed it; Someone passed = some but not all active players completed it; Accomplished = all active players completed it. Changing a challenge's name/counter/limit creates a separate pool entry (old history stays associated with the previous entry). Identical names and counter configurations reuse a pool entry. Shuffle picks without duplicate IDs, retains locked fields and reports insufficient eligible items. Locked challenges are retained even if outside the chosen filter. Shuffle and Reset progress archive current results before starting fresh. Export a JSON backup regularly. Import replaces all local data after confirmation.

## Storage and overlay
V2 reuses the V1 localStorage key (ghosty-bingo-local-v1:<key>) and migrates existing names, colors, board tasks, marks and the glow setting on first load. No Firebase data is imported automatically. Back up your browser data before deployment; V1 cannot read V2-format saves. Keep the same website origin, browser profile and URL hash to retain the save. Control and overlay tabs share changes only when they use the same localStorage context. OBS commonly uses its own separate browser context; use a window capture of the overlay tab if the OBS browser source does not share state. Different devices do not synchronize without an external service. No live OBS test has been performed.

## Verification
Run `node --experimental-default-type=module test-model.mjs` using Node 22+. Browser UI and OBS integration require a live manual test.
