# Changelog

## 1.2.0 — 2026-12-16

- **English**: settings (F12 -> "Lock Doors"), menu entries ("Lock"/"Unlock")
  and log messages are now in English.
- Your settings from 1.1.1 or older are taken over automatically from the old
  German entries; the old entries are removed from the config file. Old default
  labels "Abschliessen"/"Aufschliessen" become "Lock"/"Unlock"; your own labels
  are kept.

## 1.1.1 — 2026-11-03

- Locking now sounds like unlocking and uses the same hand animation (key in
  hand, if you carry it). "Aufschliessen" (unlock) on doors without a lock
  sounds like a normal unlock as well. Both go through the game's own
  interaction path (`Player.StartInteraction`) instead of calling
  `Lock()`/`Unlock()` directly.

## 1.1.0 — 2026-11-03

- New setting **"Auch Tueren ohne Schloss abschliessen"** (also lock doors
  without a lock), **off by default**: lock ordinary doors that have no
  keyhole. Such a door gets an **"Aufschliessen"** (unlock) entry; kicking it
  in still works. Keycard, power/switch, quest, trigger and game-locked doors
  stay excluded.
- Bots can no longer unlock, open or kick in a door you locked — also not
  through ORBIT. New setting "Bots respektieren abgeschlossene Tueren" (on).
- New setting "Beschriftung Aufschliessen" (label of the unlock entry).

## 1.0.0 — 2026-11-03

- First release as a standalone repository (SPT 4.1.6).
