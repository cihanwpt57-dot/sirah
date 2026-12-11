# Processing Log: Stories of the Prophets (Mufti Menk)

Notes on how this series was processed. `protokoll.py` generates the table; the text around it is written by hand.

## Setup

YouTube playlist PL9821CA747E7E0674 (29 videos, Ramadan 2011), downloaded as mp3 with yt-dlp on 2026-12-03. faster-whisper large-v3, local GTX 1070 Ti, int8_float32, beam 5, no VAD, no hotwords, language auto (English lectures with Qur'an recitation), leading silence skipped.

## Timeline
- 2026-12-04 05:34 (local): Whisper on the local GTX 1070 Ti (large-v3, no VAD): lessons 1-29. Slower than usual (about 0.7x real time on lesson 1); cause not found.
- 2026-12-04 (local): repair_language.py on all 29 lessons (last series of a run over 20 English series, 05:35-10:20), then review_language.py, consolidate_whisper.py, validate.py (28 OK, 1 flagged).
- 2026-12-04: files renamed to clean titles (renames.json), topics written.

## Problems and Findings

- 19 of 29 lessons were first flagged. Almost always Whisper had written English speech as an invented Urdu translation (for example lesson 10 at 17:01). After the language repair 1 lesson stays flagged (29: 10 words without duration at 25.6 min, not listened to).

## Per Lesson

<!-- TABLE START -->
**Generated from the files (do not edit; the sections above are written by hand):**

- Whisper on **local** (int8_float32): 29 lessons, 2026-12-04 to 2026-12-04, mean runtime 1.5 min
- Model large-v3; language setting not recorded; without VAD; hotwords per lesson 0 to 0
- `Whisper`: 29 transcripts in the text folder, 58 raw data files in OneDrive (`Transcripts\Whisper\Raw Data`)
- `Whisper (original)`: 0 transcripts in the text folder, 93 raw data files in OneDrive (`Transcripts\Whisper (original)\Raw Data`)
- `Whisper (repaired)`: 0 transcripts in the text folder, 0 raw data files in OneDrive (`Transcripts\Whisper (repaired)\Raw Data`)

| No. | Audio | ElevenLabs | Whisper run | Runtime | Words | Words/min | Confidence | Check | Combined | English |
|---|---|---|---|---|---|---|---|---|---|---|
| 1 | 40 min |  | 2026-12-04 13:15, without VAD | 0.3 min | 6088 | 151 | 0.96 | OK |  |  |
| 2 | 47 min |  | 2026-12-04 13:26, without VAD | 0.4 min | 8173 | 172 | 0.96 | OK |  |  |
| 3 | 52 min |  | 2026-12-04 08:51, without VAD | 8.7 min | 9063 | 174 | 0.96 | OK |  |  |
| 4 | 52 min |  | 2026-12-04 08:56, without VAD | 4.6 min | 8954 | 172 | 0.96 | OK |  |  |
| 5 | 34 min |  | 2026-12-04 13:26, without VAD | 0.2 min | 5508 | 162 | 0.96 | OK |  |  |
| 6 | 52 min |  | 2026-12-04 13:16, without VAD | 0.3 min | 8187 | 156 | 0.95 | OK |  |  |
| 7 | 58 min |  | 2026-12-04 13:27, without VAD | 0.6 min | 8629 | 150 | 0.95 | OK |  |  |
| 8 | 53 min |  | 2026-12-04 09:09, without VAD | 1.0 min | 8112 | 153 | 0.96 | OK |  |  |
| 9 | 56 min |  | 2026-12-04 13:28, without VAD | 0.2 min | 8628 | 154 | 0.95 | OK |  |  |
| 10 | 41 min |  | 2026-12-04 09:14, without VAD | 2.6 min | 5522 | 136 | 0.95 | OK |  |  |
| 11 | 46 min |  | 2026-12-04 13:28, without VAD | 0.3 min | 7357 | 160 | 0.95 | OK |  |  |
| 12 | 48 min |  | 2026-12-04 13:18, without VAD | 0.3 min | 7284 | 153 | 0.96 | OK |  |  |
| 13 | 55 min |  | 2026-12-04 09:24, without VAD | 2.3 min | 8839 | 161 | 0.95 | OK |  |  |
| 14 | 47 min |  | 2026-12-04 13:29, without VAD | 0.7 min | 7258 | 155 | 0.95 | OK |  |  |
| 15 | 47 min |  | 2026-12-04 09:28, without VAD | 0.7 min | 7574 | 160 | 0.96 | OK |  |  |
| 16 | 55 min |  | 2026-12-04 13:29, without VAD | 0.4 min | 8688 | 157 | 0.96 | OK |  |  |
| 17 | 47 min |  | 2026-12-04 09:39, without VAD | 4.5 min | 7195 | 154 | 0.95 | OK |  |  |
| 18 | 48 min |  | 2026-12-04 13:30, without VAD | 0.6 min | 7837 | 163 | 0.95 | OK |  |  |
| 19 | 53 min |  | 2026-12-04 09:47, without VAD | 4.0 min | 8391 | 157 | 0.95 | OK |  |  |
| 20 | 53 min |  | 2026-12-04 13:31, without VAD | 0.3 min | 8089 | 153 | 0.95 | OK |  |  |
| 21 | 54 min |  | 2026-12-04 09:53, without VAD | 2.5 min | 9036 | 167 | 0.96 | OK |  |  |
| 22 | 52 min |  | 2026-12-04 13:31, without VAD | 0.3 min | 8473 | 161 | 0.95 | OK |  |  |
| 23 | 57 min |  | 2026-12-04 13:32, without VAD | 0.5 min | 9381 | 166 | 0.95 | OK |  |  |
| 24 | 51 min |  | 2026-12-04 13:32, without VAD | 0.4 min | 8750 | 170 | 0.96 | OK |  |  |
| 25 | 50 min |  | 2026-12-04 13:33, without VAD | 0.4 min | 8072 | 163 | 0.95 | OK |  |  |
| 26 | 42 min |  | 2026-12-04 13:23, without VAD | 0.2 min | 6935 | 164 | 0.95 | OK |  |  |
| 27 | 53 min |  | 2026-12-04 13:23, without VAD | 0.3 min | 8059 | 151 | 0.95 | OK |  |  |
| 28 | 68 min |  | 2026-12-04 10:17, without VAD | 4.6 min | 10841 | 159 | 0.96 | OK |  |  |
| 29 | 77 min |  | 2026-12-04 13:33, without VAD | 0.4 min | 12341 | 160 | 0.96 | FLAGGED: 10 words without duration at 25.6 min |  |  |
<!-- TABLE END -->

## Language repair (2026-12-04)

Whisper with language auto had written some English passages as an Arabic or Urdu translation. `repair_language.py` (large-v3, local, int8_float32) transcribed them again as English; `review_language.py` then put back the passages where the teacher really read Arabic (the English run had translated or transliterated the reading). Result: 498 passages (388 min) replaced in 29 lessons (1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 11, 12, 13, 14, 15, 16, 17, 18, 19, 20, 21, 22, 23, 24, 25, 26, 27, 28, 29); every passage with its old and new text is in `Whisper\Raw Data\<lesson>.repair.json` (OneDrive). Not listened to.

Second and third pass (2026-12-04 13:15-14:40, local): after the first pass 129 runs of Arabic-script text with Urdu letters (about 500 words) were left, five of them 18-75 words. repair_language.py was changed: runs of 2-3 Urdu words are taken too, and a passage whose old text is Urdu is read again as English and, if that is weak, as Arabic, without comparing the word count to the old text (the invented Urdu inflates it; good English readings of 41 and 22 words had been refused). Result: all five long passages replaced except 7 at 10:16 (al-A'raf 97-99 recited, half written as Urdu-spelled Arabic, kept); in 23 at 11:58 the recited verse 2:69 now stands as its English meaning, because Menk's explanation follows at once. About 135 bits (276 words, most of them a single word) are left: Whisper returns nothing for clips of one or two seconds. validate.py: 28 OK, 1 flagged (29, as before). Not checked by listening.
