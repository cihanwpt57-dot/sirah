# Processing Log: The Prophetic Life in Focus

Notes on how this series was processed. `protokoll.py` generates the table; the text around it is written by hand.

## Setup

- Recordings: YouTube playlist (SeekersGuidance, 113 lessons, about 120 hours), mp3 via yt-dlp, in Proton Drive `#Durūs\Sirah\The Prophetic Life in Focus\Shaykh Abdul-Rahim Reasat`. English with Arabic quotations.
- Whisper: faster-whisper 1.2.1, large-v3, beam 5, word timestamps, `condition_on_previous_text` off, no VAD, no hotwords, language `auto`, leading silence skipped (3 lessons).
- First runs: modal.com, Tesla T4, `float16` (`modal_run.py`), all 113 lessons; Modal chosen by Talip.
- Second runs: local GTX 1070 Ti, `int8_float32`, for the 9 lessons `validate.py` flagged; merged with the first run by `merge_whisper.py` (word by word, the more confident word wins) and made the lesson's transcript by `consolidate_whisper.py`. First-run raw data in OneDrive `Transcripts\Whisper (original)\Raw Data`, second-run raw data in `Transcripts\Whisper (second run)\Raw Data`, replaced passages in `Whisper\Raw Data\*.merge.json`; `versions.json` lists the 9 as merged.
- Times are those written to `runs.jsonl`.

## Timeline

- 2026-12-09: series added by Talip; recordings downloaded.
- 2026-12-10 06:48 to 09:37: first runs of all 113 lessons on Modal (mean 5.4 min per lesson).
- `validate.py` flagged lessons 13, 15, 38, 71, 86, 110, 111, 112, 113.
- 2026-12-10 14:54 to 16:39: second runs of these 9 on the local GPU (mean 12.7 min per lesson), then merge and consolidation.
- 2026-12-10: topics = the course's episode titles; recordings, transcripts and raw data renamed from `NNN - NN - <title> - The Prophetic Life in Focus - Sh(aykh). Abdul-Rahim Reasat [VideoId]` to `NNN - <title>` (`rename_lessons.py`, mapping in `renames.json`, video ids in `overview.json` `youtube_ids`); recordings shrunk to 64 kbit/s (`shrink_mp3.py`).

## Problems and Findings

- After the merge 106 lessons pass `validate.py`; 13 and 111 are clean now. 7 stay flagged:
  - 15: gap of 1.6 min without text (both runs).
  - 38, 71, 86: word loops (38: 2-word loop 8x at 23.5 min; 71: 1-word loop 10x at 10.8 min; 86: loops at 30.2 to 31.8 min, up to 20x).
  - 110, 112, 113: 9 to 16 words without duration (possibly invented text) at 5.7, 9.6 and 48.5 min; mean confidence 0.82, 0.82, 0.77, lower than the rest of the series (about 0.92).
- Not checked: none of these passages was listened to; whether the gap in 15 is silence or lost speech is open. No third engine was run. The transcripts are otherwise unreviewed; topics are the published episode titles, not checked against the content.
- Shaykh Abdul-Rahim Reasat is Hanafi; fiqh remarks in these lessons are not Shafi'i positions.

## Per Lesson

<!-- TABLE START -->
**Generated from the files (do not edit; the sections above are written by hand):**

- Whisper on **local** (int8_float32): 9 lessons, 2026-12-10 to 2026-12-10, mean runtime 12.7 min
- Whisper on **modal-t4** (float16): 104 lessons, 2026-12-10 to 2026-12-10, mean runtime 5.4 min
- Model large-v3; language setting auto; without VAD; hotwords per lesson 0 to 0
- Silence at the start skipped in 3 lessons (seconds in runs.jsonl, `skipped_start_s`)
- `Whisper`: 113 transcripts in the text folder, 122 raw data files in OneDrive (`Transcripts\Whisper\Raw Data`)
- `Whisper (original)`: 0 transcripts in the text folder, 9 raw data files in OneDrive (`Transcripts\Whisper (original)\Raw Data`)
- `Whisper (second run)`: 0 transcripts in the text folder, 9 raw data files in OneDrive (`Transcripts\Whisper (second run)\Raw Data`)

| No. | Audio | ElevenLabs | Whisper run | Runtime | Words | Words/min | Confidence | Check | Combined | English |
|---|---|---|---|---|---|---|---|---|---|---|
| 1 | 49 min |  | 2026-12-10 06:48, without VAD, modal-t4 | 4.7 min | 7913 | 161 | 0.93 | OK |  |  |
| 2 | 52 min |  | 2026-12-10 06:48, without VAD, modal-t4 | 4.6 min | 8605 | 166 | 0.93 | OK |  |  |
| 3 | 63 min |  | 2026-12-10 06:49, without VAD, modal-t4 | 5.9 min | 9985 | 159 | 0.92 | OK |  |  |
| 4 | 62 min |  | 2026-12-10 06:49, without VAD, modal-t4 | 5.6 min | 10157 | 164 | 0.92 | OK |  |  |
| 5 | 55 min |  | 2026-12-10 06:53, without VAD, modal-t4 | 4.6 min | 8934 | 164 | 0.92 | OK |  |  |
| 6 | 61 min |  | 2026-12-10 06:54, without VAD, modal-t4 | 5.5 min | 9715 | 160 | 0.92 | OK |  |  |
| 7 | 61 min |  | 2026-12-10 06:54, without VAD, modal-t4 | 5.2 min | 9706 | 159 | 0.92 | OK |  |  |
| 8 | 52 min |  | 2026-12-10 06:54, without VAD, modal-t4 | 5.0 min | 8578 | 166 | 0.93 | OK |  |  |
| 9 | 54 min |  | 2026-12-10 06:58, without VAD, modal-t4 | 5.1 min | 8792 | 161 | 0.93 | OK |  |  |
| 10 | 36 min |  | 2026-12-10 06:57, without VAD, modal-t4 | 3.5 min | 5952 | 166 | 0.93 | OK |  |  |
| 11 | 50 min |  | 2026-12-10 06:59, without VAD, modal-t4 | 4.4 min | 7670 | 155 | 0.92 | OK |  |  |
| 12 | 61 min |  | 2026-12-10 07:00, without VAD, modal-t4 | 5.8 min | 9693 | 159 | 0.93 | OK |  |  |
| 13 | 70 min |  | not recorded | not recorded | 11509 | 164 | 0.93 | OK |  |  |
| 14 | 48 min |  | 2026-12-10 07:02, without VAD, modal-t4 | 4.5 min | 7927 | 167 | 0.93 | OK |  |  |
| 15 | 60 min |  | not recorded | not recorded | 8694 | 145 | 0.94 | FLAGGED: gap of 1.6 min |  |  |
| 16 | 51 min |  | 2026-12-10 07:06, without VAD, modal-t4 | 5.2 min | 8222 | 162 | 0.93 | OK |  |  |
| 17 | 54 min |  | 2026-12-10 07:07, without VAD, modal-t4 | 4.8 min | 8216 | 153 | 0.92 | OK |  |  |
| 18 | 62 min |  | 2026-12-10 07:09, without VAD, modal-t4 | 5.2 min | 9108 | 147 | 0.91 | OK |  |  |
| 19 | 58 min |  | 2026-12-10 07:10, without VAD, modal-t4 | 5.4 min | 8740 | 150 | 0.93 | OK |  |  |
| 20 | 59 min |  | 2026-12-10 07:11, without VAD, modal-t4 | 5.4 min | 8786 | 149 | 0.92 | OK |  |  |
| 21 | 52 min |  | 2026-12-10 07:12, without VAD, modal-t4 | 4.6 min | 7689 | 148 | 0.91 | OK |  |  |
| 22 | 57 min |  | 2026-12-10 07:14, without VAD, modal-t4 | 4.7 min | 8795 | 155 | 0.91 | OK |  |  |
| 23 | 59 min |  | 2026-12-10 07:15, without VAD, modal-t4 | 5.6 min | 9096 | 153 | 0.91 | OK |  |  |
| 24 | 60 min |  | 2026-12-10 07:17, without VAD, modal-t4 | 5.3 min | 9033 | 150 | 0.91 | OK |  |  |
| 25 | 69 min |  | 2026-12-10 07:17, without VAD, modal-t4 | 5.4 min | 10238 | 148 | 0.92 | OK |  |  |
| 26 | 58 min |  | 2026-12-10 07:19, without VAD, modal-t4 | 4.5 min | 8204 | 141 | 0.90 | OK |  |  |
| 27 | 57 min |  | 2026-12-10 07:20, without VAD, modal-t4 | 4.8 min | 8430 | 147 | 0.92 | OK |  |  |
| 28 | 54 min |  | 2026-12-10 07:22, without VAD, modal-t4 | 4.6 min | 7824 | 144 | 0.91 | OK |  |  |
| 29 | 58 min |  | 2026-12-10 07:22, without VAD, modal-t4 | 4.5 min | 8708 | 151 | 0.90 | OK |  |  |
| 30 | 57 min |  | 2026-12-10 07:23, without VAD, modal-t4 | 4.4 min | 8143 | 142 | 0.92 | OK |  |  |
| 31 | 56 min |  | 2026-12-10 07:25, without VAD, modal-t4 | 4.7 min | 7808 | 140 | 0.91 | OK |  |  |
| 32 | 58 min |  | 2026-12-10 07:27, without VAD, modal-t4 | 5.3 min | 8257 | 142 | 0.91 | OK |  |  |
| 33 | 59 min |  | 2026-12-10 07:27, without VAD, modal-t4 | 4.5 min | 8653 | 146 | 0.92 | OK |  |  |
| 34 | 56 min |  | 2026-12-10 07:27, without VAD, modal-t4 | 4.1 min | 7607 | 135 | 0.91 | OK |  |  |
| 35 | 58 min |  | 2026-12-10 07:30, without VAD, modal-t4 | 5.0 min | 8471 | 146 | 0.91 | OK |  |  |
| 36 | 58 min |  | 2026-12-10 07:31, without VAD, modal-t4 | 4.5 min | 8203 | 142 | 0.91 | OK |  |  |
| 37 | 62 min |  | 2026-12-10 07:32, without VAD, modal-t4 | 5.0 min | 8469 | 137 | 0.91 | OK |  |  |
| 38 | 58 min |  | not recorded | not recorded | 7856 | 137 | 0.91 | FLAGGED: 2-word loop 8x at 23.5 min |  |  |
| 39 | 60 min |  | 2026-12-10 07:36, without VAD, modal-t4 | 5.3 min | 8848 | 149 | 0.92 | OK |  |  |
| 40 | 55 min |  | 2026-12-10 07:36, without VAD, modal-t4 | 4.6 min | 8233 | 150 | 0.92 | OK |  |  |
| 41 | 60 min |  | 2026-12-10 07:36, without VAD, modal-t4 | 4.7 min | 8723 | 144 | 0.91 | OK |  |  |
| 42 | 61 min |  | 2026-12-10 07:38, without VAD, modal-t4 | 5.2 min | 9253 | 153 | 0.92 | OK |  |  |
| 43 | 55 min |  | 2026-12-10 07:40, without VAD, modal-t4 | 4.4 min | 7939 | 146 | 0.92 | OK |  |  |
| 44 | 57 min |  | 2026-12-10 07:42, without VAD, modal-t4 | 5.4 min | 8641 | 153 | 0.92 | OK |  |  |
| 45 | 72 min |  | 2026-12-10 07:42, without VAD, modal-t4 | 5.6 min | 9563 | 132 | 0.92 | OK |  |  |
| 46 | 72 min |  | 2026-12-10 07:44, without VAD, modal-t4 | 6.2 min | 10333 | 144 | 0.91 | OK |  |  |
| 47 | 67 min |  | 2026-12-10 07:46, without VAD, modal-t4 | 5.2 min | 9690 | 145 | 0.92 | OK |  |  |
| 48 | 69 min |  | 2026-12-10 07:48, without VAD, modal-t4 | 6.4 min | 9612 | 140 | 0.93 | OK |  |  |
| 49 | 59 min |  | 2026-12-10 07:46, without VAD, modal-t4 | 4.4 min | 7804 | 133 | 0.91 | OK |  |  |
| 50 | 60 min |  | 2026-12-10 07:50, without VAD, modal-t4 | 5.4 min | 8564 | 142 | 0.92 | OK |  |  |
| 51 | 60 min |  | 2026-12-10 07:50, without VAD, modal-t4 | 4.5 min | 8144 | 135 | 0.90 | OK |  |  |
| 52 | 72 min |  | 2026-12-10 09:27, without VAD, modal-t4 | 5.7 min | 10182 | 141 | 0.92 | OK |  |  |
| 53 | 58 min |  | 2026-12-10 07:53, without VAD, modal-t4 | 4.9 min | 8361 | 144 | 0.92 | OK |  |  |
| 54 | 68 min |  | 2026-12-10 07:54, without VAD, modal-t4 | 6.1 min | 9526 | 140 | 0.92 | OK |  |  |
| 55 | 69 min |  | 2026-12-10 07:55, without VAD, modal-t4 | 5.8 min | 9505 | 138 | 0.92 | OK |  |  |
| 56 | 51 min |  | 2026-12-10 07:55, without VAD, modal-t4 | 4.1 min | 7390 | 144 | 0.91 | OK |  |  |
| 57 | 58 min |  | 2026-12-10 07:58, without VAD, modal-t4 | 5.3 min | 9185 | 157 | 0.92 | OK |  |  |
| 58 | 62 min |  | 2026-12-10 08:00, without VAD, modal-t4 | 5.3 min | 9083 | 146 | 0.91 | OK |  |  |
| 59 | 51 min |  | 2026-12-10 07:59, without VAD, modal-t4 | 4.0 min | 7390 | 144 | 0.92 | OK |  |  |
| 60 | 61 min |  | 2026-12-10 08:01, without VAD, modal-t4 | 5.5 min | 9584 | 157 | 0.93 | OK |  |  |
| 61 | 64 min |  | 2026-12-10 08:04, without VAD, modal-t4 | 5.6 min | 9431 | 146 | 0.92 | OK |  |  |
| 62 | 54 min |  | 2026-12-10 08:03, without VAD, modal-t4 | 4.4 min | 7938 | 147 | 0.92 | OK |  |  |
| 63 | 61 min |  | 2026-12-10 08:06, without VAD, modal-t4 | 5.4 min | 9673 | 158 | 0.92 | OK |  |  |
| 64 | 73 min |  | 2026-12-10 08:08, without VAD, modal-t4 | 6.5 min | 10589 | 146 | 0.93 | OK |  |  |
| 65 | 59 min |  | 2026-12-10 08:08, without VAD, modal-t4 | 4.9 min | 8894 | 150 | 0.93 | OK |  |  |
| 66 | 65 min |  | 2026-12-10 08:10, without VAD, modal-t4 | 6.0 min | 9849 | 151 | 0.92 | OK |  |  |
| 67 | 59 min |  | 2026-12-10 08:11, without VAD, modal-t4 | 5.4 min | 8886 | 149 | 0.93 | OK |  |  |
| 68 | 75 min |  | 2026-12-10 08:15, without VAD, modal-t4 | 6.7 min | 10792 | 144 | 0.92 | OK |  |  |
| 69 | 64 min |  | 2026-12-10 08:13, without VAD, modal-t4 | 5.2 min | 9047 | 140 | 0.92 | OK |  |  |
| 70 | 79 min |  | 2026-12-10 08:17, without VAD, modal-t4 | 6.7 min | 11425 | 144 | 0.93 | OK |  |  |
| 71 | 65 min |  | not recorded | not recorded | 9366 | 143 | 0.93 | FLAGGED: 1-word loop 10x at 10.8 min |  |  |
| 72 | 83 min |  | 2026-12-10 08:20, without VAD, modal-t4 | 6.6 min | 12707 | 154 | 0.93 | OK |  |  |
| 73 | 71 min |  | 2026-12-10 08:21, without VAD, modal-t4 | 5.9 min | 9915 | 139 | 0.93 | OK |  |  |
| 74 | 80 min |  | 2026-12-10 08:24, without VAD, modal-t4 | 6.9 min | 11510 | 143 | 0.93 | OK |  |  |
| 75 | 81 min |  | 2026-12-10 08:24, without VAD, modal-t4 | 7.0 min | 11387 | 141 | 0.92 | OK |  |  |
| 76 | 60 min |  | 2026-12-10 08:25, without VAD, modal-t4 | 4.8 min | 8827 | 147 | 0.93 | OK |  |  |
| 77 | 86 min |  | 2026-12-10 08:29, without VAD, modal-t4 | 7.8 min | 12564 | 145 | 0.92 | OK |  |  |
| 78 | 67 min |  | 2026-12-10 08:30, without VAD, modal-t4 | 5.7 min | 9627 | 145 | 0.93 | OK |  |  |
| 79 | 58 min |  | 2026-12-10 08:29, without VAD, modal-t4 | 4.9 min | 8364 | 145 | 0.93 | OK |  |  |
| 80 | 79 min |  | 2026-12-10 08:32, without VAD, modal-t4 | 6.3 min | 11096 | 140 | 0.92 | OK |  |  |
| 81 | 63 min |  | 2026-12-10 08:34, without VAD, modal-t4 | 5.5 min | 8798 | 141 | 0.93 | OK |  |  |
| 82 | 74 min |  | 2026-12-10 08:36, without VAD, modal-t4 | 6.3 min | 10703 | 144 | 0.93 | OK |  |  |
| 83 | 70 min |  | 2026-12-10 08:36, without VAD, modal-t4 | 6.2 min | 10349 | 149 | 0.93 | OK |  |  |
| 84 | 57 min |  | 2026-12-10 08:37, without VAD, modal-t4 | 4.9 min | 8754 | 153 | 0.93 | OK |  |  |
| 85 | 75 min |  | 2026-12-10 08:41, without VAD, modal-t4 | 6.8 min | 11052 | 147 | 0.93 | OK |  |  |
| 86 | 90 min |  | not recorded | not recorded | 11715 | 130 | 0.93 | FLAGGED: 1-word loop 20x at 31.8 min; 2-word loop 10x at 31.7 min; 3-word loop 6x at 30.2 min |  |  |
| 87 | 53 min |  | 2026-12-10 08:41, without VAD, modal-t4 | 4.3 min | 7055 | 133 | 0.92 | OK |  |  |
| 88 | 60 min |  | 2026-12-10 08:41, without VAD, modal-t4 | 4.6 min | 8379 | 140 | 0.93 | OK |  |  |
| 89 | 76 min |  | 2026-12-10 08:47, without VAD, modal-t4 | 6.4 min | 11022 | 146 | 0.92 | OK |  |  |
| 90 | 80 min |  | 2026-12-10 08:48, without VAD, modal-t4 | 6.3 min | 11606 | 146 | 0.93 | OK |  |  |
| 91 | 66 min |  | 2026-12-10 08:47, without VAD, modal-t4 | 5.5 min | 9285 | 141 | 0.93 | OK |  |  |
| 92 | 67 min |  | 2026-12-10 08:49, without VAD, modal-t4 | 5.6 min | 9663 | 143 | 0.92 | OK |  |  |
| 93 | 56 min |  | 2026-12-10 08:52, without VAD, modal-t4 | 4.7 min | 8215 | 147 | 0.93 | OK |  |  |
| 94 | 60 min |  | 2026-12-10 08:53, without VAD, modal-t4 | 5.0 min | 8392 | 140 | 0.93 | OK |  |  |
| 95 | 76 min |  | 2026-12-10 08:54, without VAD, modal-t4 | 5.8 min | 10544 | 138 | 0.93 | OK |  |  |
| 96 | 75 min |  | 2026-12-10 08:55, without VAD, modal-t4 | 6.4 min | 10867 | 146 | 0.94 | OK |  |  |
| 97 | 83 min |  | 2026-12-10 09:00, without VAD, modal-t4 | 7.4 min | 12899 | 156 | 0.93 | OK |  |  |
| 98 | 74 min |  | 2026-12-10 08:59, without VAD, modal-t4 | 6.5 min | 11034 | 148 | 0.94 | OK |  |  |
| 99 | 71 min |  | 2026-12-10 09:00, without VAD, modal-t4 | 5.9 min | 11235 | 158 | 0.94 | OK |  |  |
| 100 | 68 min |  | 2026-12-10 09:01, without VAD, modal-t4 | 5.8 min | 10086 | 148 | 0.93 | OK |  |  |
| 101 | 76 min |  | 2026-12-10 09:06, without VAD, modal-t4 | 6.5 min | 11100 | 146 | 0.93 | OK |  |  |
| 102 | 72 min |  | 2026-12-10 09:06, without VAD, modal-t4 | 5.9 min | 10609 | 148 | 0.93 | OK |  |  |
| 103 | 64 min |  | 2026-12-10 09:05, without VAD, modal-t4 | 5.6 min | 9282 | 145 | 0.93 | OK |  |  |
| 104 | 58 min |  | 2026-12-10 09:07, without VAD, modal-t4 | 5.0 min | 8179 | 140 | 0.93 | OK |  |  |
| 105 | 62 min |  | 2026-12-10 09:11, without VAD, modal-t4 | 5.5 min | 8705 | 141 | 0.91 | OK |  |  |
| 106 | 63 min |  | 2026-12-10 09:11, without VAD, modal-t4 | 5.0 min | 8932 | 141 | 0.91 | OK |  |  |
| 107 | 59 min |  | 2026-12-10 09:12, without VAD, modal-t4 | 5.6 min | 8338 | 141 | 0.89 | OK |  |  |
| 108 | 69 min |  | 2026-12-10 09:15, without VAD, modal-t4 | 8.3 min | 9817 | 142 | 0.87 | OK |  |  |
| 109 | 89 min |  | 2026-12-10 09:21, without VAD, modal-t4 | 10.1 min | 11811 | 133 | 0.86 | OK |  |  |
| 110 | 69 min |  | not recorded | not recorded | 10481 | 153 | 0.82 | FLAGGED: 9 words without duration at 5.7 min |  |  |
| 111 | 84 min |  | not recorded | not recorded | 12414 | 148 | 0.90 | OK |  |  |
| 112 | 65 min |  | not recorded | not recorded | 9692 | 149 | 0.82 | FLAGGED: 14 words without duration at 9.6 min |  |  |
| 113 | 68 min |  | not recorded | not recorded | 11099 | 163 | 0.77 | FLAGGED: 16 words without duration at 48.5 min |  |  |
<!-- TABLE END -->
