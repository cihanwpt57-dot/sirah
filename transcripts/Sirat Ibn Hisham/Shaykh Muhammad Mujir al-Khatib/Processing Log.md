# Processing Log: Sirat Ibn Hisham (Tahdhib), Arabic lessons

Notes on how this series was processed. `protokoll.py` generates the table; the text around it is written by hand.

## Setup

- Recordings: YouTube playlist (Siyer Akademi), 30 videos downloaded as mp3 with yt-dlp on 2026-12-12; shrunk to 64 kbps mono after Whisper.
- Whisper large-v3 (faster-whisper 1.2.1), language `ar`, no VAD, no hotwords, beam 5, word timestamps.
- Machine: Runpod community cloud, RTX 3090 (0.22 USD/h), float16, two transcribe.py processes on one GPU (`runpod_run.py`); 30 lessons in 81 min for about 0.30 USD. Planned for Kaggle first; moved to Runpod on 2026-12-13 because Kaggle was busy with at-Tashil.

## Timeline
- 2026-12-13 11:09 (local): Whisper on Runpod (community cloud, NVIDIA GeForce RTX 3090, float16, large-v3, no VAD, 2 workers on one GPU): imported 30 of 30 into F:\Repos\shafii-lesson-transcripts\library\sirah\transcripts\Sirat Ibn Hisham\Shaykh Muhammad Mujir al-Khatib\Whisper

## Problems and Findings

- No. 30 (ijazah ceremony) is partly in Turkish; with language `ar` Whisper wrote those passages as Arabic (a translation, not the words spoken). Flagged by validate.py (250 non-Arabic words). Not re-run; noted in overview.json.
- Lessons 1-29: all OK in validate.py (confidence 0.98 on average). Not checked by ear.

## Per Lesson

<!-- TABLE START -->
**Generated from the files (do not edit; the sections above are written by hand):**

- Whisper on **runpod-3090** (float16): 30 lessons, 2026-12-13 to 2026-12-13, mean runtime 5.2 min
- Model large-v3; language setting ar; without VAD; hotwords per lesson 0 to 0
- `Whisper`: 30 transcripts in the text folder, 30 raw data files in OneDrive (`Transcripts\Whisper\Raw Data`)

| No. | Audio | ElevenLabs | Whisper run | Runtime | Words | Words/min | Confidence | Check | Combined | English |
|---|---|---|---|---|---|---|---|---|---|---|
| 1 | 68 min |  | 2026-12-13 08:55, without VAD, runpod-3090 | 5.0 min | 5260 | 77 | 0.98 | OK |  |  |
| 2 | 74 min |  | 2026-12-13 08:56, without VAD, runpod-3090 | 6.2 min | 5809 | 79 | 0.98 | OK |  |  |
| 3 | 74 min |  | 2026-12-13 09:00, without VAD, runpod-3090 | 5.5 min | 5940 | 81 | 0.98 | OK |  |  |
| 4 | 81 min |  | 2026-12-13 09:02, without VAD, runpod-3090 | 6.3 min | 6483 | 80 | 0.99 | OK |  |  |
| 5 | 73 min |  | 2026-12-13 09:06, without VAD, runpod-3090 | 5.7 min | 5878 | 81 | 0.99 | OK |  |  |
| 6 | 91 min |  | 2026-12-13 09:09, without VAD, runpod-3090 | 6.8 min | 7341 | 81 | 0.98 | OK |  |  |
| 7 | 71 min |  | 2026-12-13 09:11, without VAD, runpod-3090 | 5.3 min | 5749 | 81 | 0.99 | OK |  |  |
| 8 | 79 min |  | 2026-12-13 09:15, without VAD, runpod-3090 | 5.7 min | 6483 | 82 | 0.99 | OK |  |  |
| 9 | 84 min |  | 2026-12-13 09:18, without VAD, runpod-3090 | 6.5 min | 7037 | 84 | 0.99 | OK |  |  |
| 10 | 71 min |  | 2026-12-13 09:21, without VAD, runpod-3090 | 6.3 min | 5663 | 79 | 0.98 | OK |  |  |
| 11 | 82 min |  | 2026-12-13 09:24, without VAD, runpod-3090 | 5.7 min | 6161 | 75 | 0.98 | OK |  |  |
| 12 | 77 min |  | 2026-12-13 09:27, without VAD, runpod-3090 | 5.8 min | 6023 | 78 | 0.99 | OK |  |  |
| 13 | 67 min |  | 2026-12-13 09:28, without VAD, runpod-3090 | 4.7 min | 5236 | 78 | 0.98 | OK |  |  |
| 14 | 78 min |  | 2026-12-13 09:33, without VAD, runpod-3090 | 5.9 min | 6293 | 81 | 0.98 | OK |  |  |
| 15 | 74 min |  | 2026-12-13 09:33, without VAD, runpod-3090 | 5.1 min | 5598 | 76 | 0.99 | OK |  |  |
| 16 | 58 min |  | 2026-12-13 09:37, without VAD, runpod-3090 | 4.1 min | 4463 | 77 | 0.99 | OK |  |  |
| 17 | 64 min |  | 2026-12-13 09:38, without VAD, runpod-3090 | 5.2 min | 5225 | 81 | 0.99 | OK |  |  |
| 18 | 65 min |  | 2026-12-13 09:42, without VAD, runpod-3090 | 4.8 min | 5294 | 82 | 0.99 | OK |  |  |
| 19 | 65 min |  | 2026-12-13 09:43, without VAD, runpod-3090 | 4.8 min | 5099 | 79 | 0.99 | OK |  |  |
| 20 | 53 min |  | 2026-12-13 09:46, without VAD, runpod-3090 | 4.1 min | 4493 | 84 | 0.99 | OK |  |  |
| 21 | 53 min |  | 2026-12-13 09:47, without VAD, runpod-3090 | 3.8 min | 4140 | 77 | 0.99 | OK |  |  |
| 22 | 50 min |  | 2026-12-13 09:49, without VAD, runpod-3090 | 3.5 min | 4035 | 80 | 0.99 | OK |  |  |
| 23 | 50 min |  | 2026-12-13 09:50, without VAD, runpod-3090 | 3.4 min | 3760 | 75 | 0.98 | OK |  |  |
| 24 | 58 min |  | 2026-12-13 09:54, without VAD, runpod-3090 | 4.7 min | 4698 | 81 | 0.99 | OK |  |  |
| 25 | 63 min |  | 2026-12-13 09:55, without VAD, runpod-3090 | 4.4 min | 4779 | 76 | 0.99 | OK |  |  |
| 26 | 57 min |  | 2026-12-13 09:58, without VAD, runpod-3090 | 3.8 min | 4319 | 76 | 0.99 | OK |  |  |
| 27 | 41 min |  | 2026-12-13 09:58, without VAD, runpod-3090 | 2.9 min | 3232 | 79 | 0.99 | OK |  |  |
| 28 | 66 min |  | 2026-12-13 10:03, without VAD, runpod-3090 | 5.2 min | 5349 | 81 | 0.99 | OK |  |  |
| 29 | 96 min |  | 2026-12-13 10:07, without VAD, runpod-3090 | 9.0 min | 8577 | 89 | 0.99 | OK |  |  |
| 30 | 45 min |  | 2026-12-13 10:08, without VAD, runpod-3090 | 5.2 min | 3236 | 73 | 0.74 | FLAGGED: 250 non-Arabic words, first at 7.7 min |  |  |
<!-- TABLE END -->
