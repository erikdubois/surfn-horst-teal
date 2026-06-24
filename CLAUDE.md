# CLAUDE.md — surfn-horst-teal

## Project overview

Standalone repo for the **Surfn-Horst-Teal** folder-icon theme — the places-only folder set extracted
from Mint-Y, re-based onto the Surfn fallback. Part of the Horst collection.

## Current state

Ships one theme: `usr/share/icons/Surfn-Horst-Teal/` — folders only. Packaged as `surfn-horst-teal-icons-git`
(recipe in `~/KIRO-PKG-BUILD-ICONS/surfn-horst-teal/`), `depends=('surfn-icons-git')`.

## Patterns & decisions

- Folders only; everything else inherits Surfn. `icon-theme.cache` gitignored
  (rebuilt by the pacman hook on install). Theme/repo casing follows the family convention.
