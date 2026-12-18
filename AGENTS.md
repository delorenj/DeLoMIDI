# DeLoMIDI

FL Studio MIDI controller scripts for Jarad's Arturia KeyLab mkII 88, and the tooling to drive the
studio laptop **tom** from big-chungus. This repo is one part of the home music lab. Studio-wide
context lives in `~/code/MIDI/AGENTS.md` (hosts, access, gear, FL MIDI device table, safety rules),
so read that first.

## Overview

- `scripts/KeyLab mkII tuned/`: a fork of Arturia's stock KeyLab mkII script (`device_KeyLabmk2Tuned.py`,
  "KeyLab mkII (tuned)", `KLT_VERSION` 0.1.0, plus `KLT*.py` modules). It runs on the DAW cable
  `MIDIIN2/MIDIOUT2`, port 10. `device_ForwardCCsPort10KeyLabMk2Tuned.py` is parked.
- `tools/tom/tomctl`: ssh/PowerShell, screenshots, input, put/get, and `deploy <dir> [name]` into
  `C:\Users\jarad\Documents\Image-Line\FL Studio\Settings\Hardware\<name>`. `tools/probe/`: KL Probe and KLBisect.
- `tests/flsim`: a strict FL host simulator. Run the suite with
  `uv run --python 3.12 --with pytest python -m pytest tests -q`. It needs the stock Arturia scripts and
  FL's `midi.py` from the Wine prefix; see `docs/tuned/TESTING.md`.
- `docs/analysis`, `docs/tuned` and `docs/incidents`: findings, the change log, and the 2026-09-29 FL crash.
- `THREAD.md` (untracked) is the original 2026-09-29 prompt. Its "tom runs WSL" claim is wrong.

The keys-port "KeyLab mkII Serum Browse" script and tom's logon golden state live in
`~/code/tom-music-stack`, not here.

## Rules

- The scripts were tested in the flsim simulator, not in FL itself. tom runs FL 26.2.1 (2026-12-18). Only "open() is blocked" was ever measured in real FL; the other quirks in docs/ are still hypotheses.
- Never attach scripts or change FL MIDI settings on tom without Jarad's go-ahead (see the incident).
