# VOICE PLAYER — PROOF RECEIPT (results form)

Book: Applied Finite Mathematics, Spoken Edition.
Feature: docs/player.html ("Voice Player"), deployed to the live
listening site Nov 29, 2026, deploy commit 23ee764.
Player file SHA256: d20b81cdf7a69f5a46035c0b9acc9a1e18c7069c6b206d13d8db7057a5d85847
Index file SHA256:  faac57ff3308081e31ff54b712d79eaa260e2f8e713b91ddace814185249283f
(The deployed files are byte-identical to the proofed files; hashes
were compared before deploy.)

## Pre-deploy proof — throwaway test copy (fm-player-proof), Nov 29, 2026, 09:34–09:36 CT

Eight checks, all observed, no errors:
1. Load: 13 sections, 434 recordings (Front Matter 5, Ch1 49, Ch2 48,
   Ch3 21, Ch4 19, Ch5 46, Ch6 51, Ch7 45, Ch8 41, Ch9 25, Ch10 38,
   Ch11 14, Back Matter 32). First track: "Front matter, print page iii".
2. Playback: playing, currentTime advanced 0:06 → 0:11 of 2:31.
3. Next track: "Front matter, print page iv" loaded and played,
   currentTime advancing from 0 (0:05 of 3:16 after 3 s).
4. Speed: Faster stepped 1x → 1.25x → 1.5x; player reported 1.5x applied.
5. Seek: Forward-30 moved 0:12 → 0:47 of 3:16 at 1.5x (30 s seek plus
   playback between readings); still advancing at 0:57.
6. Resume: after full reload, a "Resume: Front matter, print page iv"
   button was offered; activating it restored the track, the saved
   position (~0:57), and the 1.5x speed. No auto-play on reload (by design).
7. Voice control: control present with its guidance note; the microphone
   path itself was NOT exercised (test browser has no microphone) —
   recorded as the proof's one unexercised path.
8. Errors: none visible; no failed audio load. (An initial 404 while
   the test site was still building cleared after 30 s and a reload.)

## Post-deploy live verification — real site, Nov 29, 2026, 09:37–09:39 CT

- Listening page carries the link "Open the voice player" → player.html.
- Player page title "Voice Player — Applied Finite Mathematics, Spoken
  Edition"; 13 sections, 434 recordings.
- Live playback: first track playing, currentTime 0:03 → 0:12 → 0:17
  of 2:31, narration audible. No visible errors on either page.

Verdict: PROVEN before deploy on the test copy; VERIFIED after deploy
on the live site. Voice-command microphone path remains unexercised
(first real test is a Chrome/Edge browser with a microphone).
