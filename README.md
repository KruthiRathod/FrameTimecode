# FrameTimecode v0.1.0

Standalone exact SMPTE-style timecode calculator and validator for non-drop and common drop-frame frame labels. No media files, NLE project, timecode streams or clips are accessed or modified. Exact rational arithmetic uses Python's Fraction rather than floating-point approximation.

## Usage

Python 3.10+, no additional runtime packages. Place global options (such as `--fps` and `--drop-frame`) before the operation.

```sh
python -m frametimecode --version
python -m frametimecode --fps 25 validate 00:00:01:12
python -m frametimecode --fps 30000/1001 --drop-frame to-frames "01:00:00;00"
python -m frametimecode --fps 59.94 --drop-frame from-frames 215784
python -m frametimecode --fps 30000/1001 --drop-frame offset "00:00:59;29" 1
python -m frametimecode --fps 30000/1001 --drop-frame duration "23:59:59;29" "00:00:00;00" --wrap
python -m frametimecode --fps 24000/1001 frames-to-seconds 24000
python -m frametimecode --fps 30000/1001 seconds-to-frames 60 --round nearest-even
python -m frametimecode --fps 25 --format text --json-output report.json duration 00:00:00:00 00:00:02:00
```

Use quotes around drop-frame labels in shells because semicolon has special meaning. Windows invocation is identical with `py -m frametimecode` instead of `python -m frametimecode`.

JSON is the default. `--format text` selects readable text. Optional `--json-output` always produces a new JSON file, refuses existing paths including symlinks and requires existing parent directories. It also records structured invalid-operation diagnostics. Exit code 0 success, 2 invalid/unsupported input, 1 output I/O failure, 130 interruption. No-clobber uses hard-link publication where supported; exclusive-write fallback may leave a partial JSON output if abruptly interrupted.

Install locally with `python -m pip install .` if setuptools is available.

## Rate model

- NDF: actual exact integer rates 1–60, and exact rational standard rates 24000/1001, 30000/1001, 48000/1001, 60000/1001 with nominal labels 24, 30, 48, 60.
- Conventional decimal aliases `23.976`, `29.97`, `47.952`, `59.94` are explicitly interpreted as those NTSC rational rates, not literal decimal rates. Output always shows the exact rational used.
- Other exact positive rational rates up to 60 fps need explicit `--nominal N` (integer 1–60 within half a frame/second of actual rate; known rates cannot be overridden). These are custom NDF label calculations, not a claim of standardized SMPTE timecode support. Use a fraction to request literal decimals, e.g. `2997/100 --nominal 30`.
- DF: 30000/1001 only (nominal 30, two labels skipped each minute except multiples of ten) and 60000/1001 only (nominal 60, four labels skipped). A colon is required for non-drop, semicolon for drop-frame; invalid skipped labels are rejected.
- HH:MM:SS:FF or HH:MM:SS;FF, strict two-digit components, hours 00–23. High-frame-rate field markers/interlace, 120 fps and exotic SMPTE variants unsupported.

The term drop-frame refers to **skipped timecode labels**, not deleted media frames. NDF label time and exact elapsed time differ at fractional rates. For example, NDF 00:01:00:00 at 30000/1001 is 1800 frames and exactly 3003/50 seconds.

## Known examples

- 29.97 DF 00:00:59;29 = frame index 1799; next frame label is 00:01:00;02.
- 29.97 DF 00:10:00;00 = 17,982; 01:00:00;00 = 107,892; timecode-day length 2,589,408 frames.
- 59.94 DF 00:00:59;59 = index 3599; next label 00:01:00;04.
- 59.94 DF 00:10:00;00 = 35,964; 01:00:00;00 = 215,784; day length 5,178,816 frames.

## Days, duration, rounding

Frame indices are zero-based relative to day 0, 00:00:00:00 (NDF) or 00:00:00;00 (DF). Day length is the entire 24-hour **label** cycle, not necessarily exactly 86,400 elapsed seconds. The exact timecode-day elapsed seconds is included in the timebase.

- `from-frames` rejects negative or >=day-length indices without explicit `--wrap`. Wrapped output includes signed day offset, frame within day and exact absolute frame.
- `to-frames` / `validate` accept explicit signed `--day` (default 0).
- `offset` refuses crossing a day boundary without `--wrap`. Explicit input day is retained for offsets within that day.
- `duration START END` computes [start, end), exclusive OUT. Default both labels are interpreted on start day (0). Explicit `--start-day` / `--end-day` encode multi-day spans. If no end-day supplied and end precedes start, `--wrap` explicitly selects the next day once. Equal labels mean zero duration unless a later day is explicitly chosen. Explicit earlier end-day is always refused. Duration label is frame duration expressed from zero, not decimal elapsed-clock seconds.
- `frames-to-seconds` accepts signed integer frames, returns exact rational elapsed seconds.
- `seconds-to-frames` accepts signed exact integers, decimals or fractions; default exact only, refuses fractional frame results rather than rounding automatically. Choose `--round floor`, `ceil` or `nearest-even` explicitly. Outputs unrounded, integer and represented elapsed values.

No leap second, civil-time calendar, time zone, media frame rate detection, source rebasing, NLE edits, or actual conform capability.

## Verification

```sh
python -m unittest discover -s tests -v
```

Includes known DF examples, every minute boundary over a full label cycle at 29.97/59.94, all skipped labels, bidirectional randomized roundtrips, exact NDF timing, day/offset/duration behavior, rounding, validation and actual CLI output/no-clobber tests. Windows/Linux hosted CI configured; local Linux tests do not certify native Windows/macOS.

Initial functional CLI release; no GUI/installer. Copyright retained by project owner; repository visibility grants no redistribution license.
