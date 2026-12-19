# AGENTS.md — shared working notes for every AI assistant

This file is the single handoff log for **all** assistants working on Star Sweep
(Claude, ChatGPT / Codex, Gemini, Bobby / Muse, or any other). Read it fully
before changing anything. Do not maintain a separate conflicting handoff log.

## Ground rules

1. **Ahmad tests first.** He plays every build himself on his HONOR MagicPad2
   tablet before any Google Play tester sees it. Do not invite testers until
   Ahmad says the game is ready (he has ~8; Play needs 12+ opted in for 14
   continuous days).
2. **One assistant at a time.** Check this log (and GitHub, once access is
   granted) for work in progress before starting parallel changes.
3. **Update this file when you finish**: add a new session at the top of the
   log, and update **Current state** and **Next step**. Say what changed, how
   it was verified, and what is still pending — in plain words.
4. **No copy-paste workflows for Ahmad.** Code and notes move through GitHub
   and Google Drive, not through chat pasting.
5. **No secrets, no patient data** in this project or its notes, ever.

## Current state

- Android build **1.0.1 (versionCode 2)**, package `com.omozali.starsweep`,
  target SDK 36, portrait, offline (no INTERNET permission, no data
  collection). HTML5 canvas game wrapped in a native WebView shell, with a
  Capacitor project as the long-term Play build.
- Debug APK built and sent to Ahmad 19 Dec 2026; unsigned release AAB built
  and validated — it still needs Ahmad's Play upload key to sign.
- 20/20 automated tests pass, including a full simulated Daily Challenge run
  through the Level 8 battleship and the final bomb drop.
- Physical tablet retest by Ahmad is still pending.
- GitHub repo `aabotaiban/star-sweep`: Bobby can read it, but write access is
  refused (403) until Ahmad finishes selecting repositories for the Muse
  GitHub App. Until then this Drive copy is Bobby's handoff log.
- 30-day focus to 17 Jan 2027: ship Star Sweep free on Google Play.

## Next step

Ahmad installs 1.0.1 **over** the old build on the HONOR MagicPad2 (without
uninstalling) and confirms saved scores survive, two-thumb movement/firing
feel right, the bomb drop works, and only the visible buttons respond on the
victory card. Then: Play Console listing, privacy policy URL, signing
keystore, closed test with 12+ testers for 14 days.

---

# Session log (newest first)

## 2026-12-19 — Bobby (Muse) — Claude's three fixes + bomb drop (build 1.0.1)

Implemented Claude's review (next entry) plus the gameplay suggestion:

1. **Daily Challenge fairness** — the spawn schedule now has its own
   random-number generator, separate from fragments and cosmetic effects, and
   every spawn draws a fixed set of rolls. Collecting stars or blasting
   meteors can no longer change the course: same date, same sky for everyone.
   Test: same date seed with heavy pickups/shooting between spawns gives an
   identical 80-spawn schedule; a different date gives a different schedule.
2. **Run-start date kept** — the challenge date is captured when the run
   launches and used for both the daily best and the streak, so a run
   crossing midnight UTC credits the day it started. Tested with a simulated
   23:59 UTC start finishing after midnight.
3. **Hidden controls disabled** — the pause/mute tap targets were being
   registered under the victory card. The HUD now renders only during play;
   victory, game-over and pause screens expose only their visible buttons
   (all end screens audited, with regression tests).
4. **Final bomb drop** — after destroying the Level 8 battleship the player
   aims (aim line turns green when lined up) and drops the bomb on the planet
   core. A miss means re-aim; it guides after 3 misses and auto-guides after
   20 seconds of aiming, so the player cannot get stuck. Hit: +1000 and the
   "INVASION STOPPED!" card with Keep flying / Finish & save score.
5. **Extra bug found in simulation** — auto-aim pointed the ship *away* from
   targets, so holding FIRE could never hit the battleship. Fixed, with a
   regression test.

Verification: 20/20 tests pass; full simulated Daily playthrough (boss killed,
bomb dropped, victory, score 3,715). Debug signing key preserved and package
id unchanged, so 1.0.1 should install over 1.0.0 and keep saved scores —
Ahmad to confirm on the tablet. Nothing published or pushed to GitHub
(write access pending repository selection, see Current state).

## 2026-12-19 — Claude (relayed by Ahmad) — review of build 1.0.0

1. Make the Daily Challenge fair: collecting a star changes which meteors
   appear next; give the daily spawn schedule its own random-number generator
   so every player gets the same course for that date.
2. Keep the date the run started: a run crossing midnight UTC currently
   credits the next day; save the challenge date at launch and use it for
   both the score and the streak.
3. Disable hidden controls after victory: the invisible Pause button still
   responds and lets the player quit before saving; only the visible
   Keep flying and Finish & save score buttons should respond.
Gameplay suggestion: defeating the Level 8 battleship ends the mission with
the bomb delivery in text — let the player aim and drop the bomb as the
final action. Core controls passed simulation; physical retest on the
HONOR MagicPad2 pending (two-thumb movement/firing, install over previous
build, saved scores survive).
