# Processing Log: Fiqh as-Sīra an-Nabawiyya

Notes on how this series was processed. `protokoll.py` generates the table; the text around it is written by hand.

## Setup

## Timeline
- 2026-12-02 19:14 (local): Whisper on the local GTX 1070 Ti (large-v3, no VAD): lessons 1-70.
- 2026-12-02 19:47 (local): 2026-12-02: all 70 lessons OK in validate.py, no second runs needed. Topics by scripts/lesson_topics.py (DeepSeek on OpenRouter); files renamed to the YouTube part titles with rename_lessons.py (old names in renames.json).

## Problems and Findings

## Per Lesson

<!-- TABLE START -->
**Generated from the files (do not edit; the sections above are written by hand):**

- Whisper on **local** (int8_float32): 70 lessons, 2026-12-02 to 2026-12-02, mean runtime 6.6 min
- Model large-v3; language setting ar; without VAD; hotwords per lesson 0 to 0
- `Whisper`: 70 transcripts in the text folder, 70 raw data files in OneDrive (`Transcripts\Whisper\Raw Data`)

| No. | Audio | ElevenLabs | Whisper run | Runtime | Words | Words/min | Confidence | Check | Combined | English |
|---|---|---|---|---|---|---|---|---|---|---|
| 1 | 46 min |  | 2026-12-02 11:38, without VAD | 6.5 min | 3751 | 82 | 0.96 | OK |  |  |
| 2 | 50 min |  | 2026-12-02 11:44, without VAD | 6.5 min | 4033 | 80 | 0.97 | OK |  |  |
| 3 | 50 min |  | 2026-12-02 11:50, without VAD | 5.5 min | 3841 | 77 | 0.97 | OK |  |  |
| 4 | 34 min |  | 2026-12-02 11:54, without VAD | 3.8 min | 2689 | 78 | 0.98 | OK |  |  |
| 5 | 51 min |  | 2026-12-02 12:00, without VAD | 6.1 min | 4130 | 82 | 0.97 | OK |  |  |
| 6 | 56 min |  | 2026-12-02 12:07, without VAD | 7.0 min | 4749 | 85 | 0.97 | OK |  |  |
| 7 | 55 min |  | 2026-12-02 12:16, without VAD | 8.9 min | 4589 | 83 | 0.96 | OK |  |  |
| 8 | 49 min |  | 2026-12-02 12:22, without VAD | 6.6 min | 3912 | 79 | 0.97 | OK |  |  |
| 9 | 51 min |  | 2026-12-02 12:29, without VAD | 6.8 min | 4250 | 84 | 0.97 | OK |  |  |
| 10 | 50 min |  | 2026-12-02 12:35, without VAD | 6.2 min | 4144 | 83 | 0.96 | OK |  |  |
| 11 | 50 min |  | 2026-12-02 12:41, without VAD | 6.0 min | 4131 | 83 | 0.96 | OK |  |  |
| 12 | 50 min |  | 2026-12-02 12:47, without VAD | 6.3 min | 3840 | 77 | 0.97 | OK |  |  |
| 13 | 49 min |  | 2026-12-02 12:53, without VAD | 5.7 min | 3967 | 81 | 0.97 | OK |  |  |
| 14 | 45 min |  | 2026-12-02 12:58, without VAD | 5.0 min | 3610 | 80 | 0.98 | OK |  |  |
| 15 | 49 min |  | 2026-12-02 13:05, without VAD | 6.7 min | 4213 | 86 | 0.97 | OK |  |  |
| 16 | 47 min |  | 2026-12-02 13:11, without VAD | 5.8 min | 4020 | 85 | 0.98 | OK |  |  |
| 17 | 47 min |  | 2026-12-02 13:16, without VAD | 5.6 min | 3779 | 80 | 0.97 | OK |  |  |
| 18 | 45 min |  | 2026-12-02 13:23, without VAD | 6.9 min | 3604 | 81 | 0.97 | OK |  |  |
| 19 | 48 min |  | 2026-12-02 13:31, without VAD | 7.7 min | 3967 | 83 | 0.97 | OK |  |  |
| 20 | 49 min |  | 2026-12-02 13:38, without VAD | 7.2 min | 4121 | 84 | 0.97 | OK |  |  |
| 21 | 52 min |  | 2026-12-02 13:46, without VAD | 7.8 min | 4465 | 86 | 0.96 | OK |  |  |
| 22 | 55 min |  | 2026-12-02 13:53, without VAD | 7.2 min | 4700 | 85 | 0.97 | OK |  |  |
| 23 | 56 min |  | 2026-12-02 14:01, without VAD | 7.6 min | 4735 | 84 | 0.96 | OK |  |  |
| 24 | 59 min |  | 2026-12-02 14:09, without VAD | 8.3 min | 5027 | 86 | 0.97 | OK |  |  |
| 25 | 60 min |  | 2026-12-02 14:17, without VAD | 7.9 min | 5195 | 87 | 0.97 | OK |  |  |
| 26 | 50 min |  | 2026-12-02 14:23, without VAD | 6.1 min | 4234 | 84 | 0.96 | OK |  |  |
| 27 | 53 min |  | 2026-12-02 14:30, without VAD | 6.8 min | 4369 | 82 | 0.97 | OK |  |  |
| 28 | 54 min |  | 2026-12-02 14:37, without VAD | 7.3 min | 4445 | 82 | 0.97 | OK |  |  |
| 29 | 51 min |  | 2026-12-02 14:45, without VAD | 7.4 min | 4089 | 80 | 0.97 | OK |  |  |
| 30 | 54 min |  | 2026-12-02 14:52, without VAD | 7.8 min | 4386 | 82 | 0.97 | OK |  |  |
| 31 | 52 min |  | 2026-12-02 15:01, without VAD | 8.3 min | 4399 | 84 | 0.97 | OK |  |  |
| 32 | 50 min |  | 2026-12-02 15:08, without VAD | 7.6 min | 4130 | 83 | 0.97 | OK |  |  |
| 33 | 51 min |  | 2026-12-02 15:16, without VAD | 7.9 min | 4221 | 83 | 0.97 | OK |  |  |
| 34 | 45 min |  | 2026-12-02 15:23, without VAD | 7.1 min | 3731 | 83 | 0.97 | OK |  |  |
| 35 | 48 min |  | 2026-12-02 15:29, without VAD | 5.5 min | 3695 | 78 | 0.98 | OK |  |  |
| 36 | 37 min |  | 2026-12-02 15:34, without VAD | 5.7 min | 3042 | 83 | 0.97 | OK |  |  |
| 37 | 36 min |  | 2026-12-02 15:40, without VAD | 5.3 min | 3107 | 85 | 0.96 | OK |  |  |
| 38 | 41 min |  | 2026-12-02 15:45, without VAD | 5.6 min | 3272 | 80 | 0.96 | OK |  |  |
| 39 | 38 min |  | 2026-12-02 15:50, without VAD | 4.9 min | 2987 | 79 | 0.97 | OK |  |  |
| 40 | 41 min |  | 2026-12-02 15:57, without VAD | 6.4 min | 3346 | 82 | 0.96 | OK |  |  |
| 41 | 49 min |  | 2026-12-02 16:04, without VAD | 7.4 min | 4274 | 86 | 0.96 | OK |  |  |
| 42 | 45 min |  | 2026-12-02 16:10, without VAD | 5.8 min | 3626 | 81 | 0.97 | OK |  |  |
| 43 | 51 min |  | 2026-12-02 16:17, without VAD | 7.0 min | 4001 | 78 | 0.97 | OK |  |  |
| 44 | 48 min |  | 2026-12-02 16:23, without VAD | 5.8 min | 3737 | 77 | 0.97 | OK |  |  |
| 45 | 52 min |  | 2026-12-02 16:29, without VAD | 6.3 min | 4055 | 79 | 0.97 | OK |  |  |
| 46 | 52 min |  | 2026-12-02 16:36, without VAD | 7.1 min | 3999 | 77 | 0.97 | OK |  |  |
| 47 | 54 min |  | 2026-12-02 16:43, without VAD | 6.6 min | 4231 | 78 | 0.97 | OK |  |  |
| 48 | 53 min |  | 2026-12-02 16:49, without VAD | 6.3 min | 4212 | 79 | 0.97 | OK |  |  |
| 49 | 51 min |  | 2026-12-02 16:55, without VAD | 6.1 min | 4002 | 79 | 0.95 | OK |  |  |
| 50 | 49 min |  | 2026-12-02 17:02, without VAD | 7.1 min | 3940 | 81 | 0.97 | OK |  |  |
| 51 | 51 min |  | 2026-12-02 17:09, without VAD | 7.0 min | 4220 | 82 | 0.97 | OK |  |  |
| 52 | 48 min |  | 2026-12-02 17:17, without VAD | 8.0 min | 3757 | 78 | 0.97 | OK |  |  |
| 53 | 50 min |  | 2026-12-02 17:25, without VAD | 7.8 min | 3932 | 79 | 0.96 | OK |  |  |
| 54 | 49 min |  | 2026-12-02 17:31, without VAD | 6.6 min | 4052 | 83 | 0.96 | OK |  |  |
| 55 | 49 min |  | 2026-12-02 17:38, without VAD | 6.1 min | 3907 | 80 | 0.97 | OK |  |  |
| 56 | 42 min |  | 2026-12-02 17:42, without VAD | 4.5 min | 3135 | 75 | 0.98 | OK |  |  |
| 57 | 47 min |  | 2026-12-02 17:49, without VAD | 6.8 min | 3919 | 83 | 0.97 | OK |  |  |
| 58 | 46 min |  | 2026-12-02 17:54, without VAD | 5.2 min | 3407 | 75 | 0.97 | OK |  |  |
| 59 | 48 min |  | 2026-12-02 18:00, without VAD | 6.1 min | 3940 | 82 | 0.97 | OK |  |  |
| 60 | 48 min |  | 2026-12-02 18:06, without VAD | 6.2 min | 3986 | 83 | 0.96 | OK |  |  |
| 61 | 48 min |  | 2026-12-02 18:13, without VAD | 6.4 min | 3945 | 83 | 0.97 | OK |  |  |
| 62 | 49 min |  | 2026-12-02 18:18, without VAD | 5.6 min | 3949 | 81 | 0.96 | OK |  |  |
| 63 | 52 min |  | 2026-12-02 18:25, without VAD | 6.3 min | 4269 | 82 | 0.97 | OK |  |  |
| 64 | 56 min |  | 2026-12-02 18:31, without VAD | 6.5 min | 4372 | 78 | 0.97 | OK |  |  |
| 65 | 54 min |  | 2026-12-02 18:38, without VAD | 7.1 min | 4519 | 83 | 0.96 | OK |  |  |
| 66 | 57 min |  | 2026-12-02 18:46, without VAD | 7.6 min | 4877 | 86 | 0.95 | OK |  |  |
| 67 | 57 min |  | 2026-12-02 18:53, without VAD | 6.8 min | 4496 | 79 | 0.97 | OK |  |  |
| 68 | 59 min |  | 2026-12-02 19:00, without VAD | 7.3 min | 4675 | 79 | 0.96 | OK |  |  |
| 69 | 58 min |  | 2026-12-02 19:07, without VAD | 6.9 min | 4562 | 78 | 0.96 | OK |  |  |
| 70 | 57 min |  | 2026-12-02 19:14, without VAD | 7.5 min | 4635 | 81 | 0.95 | OK |  |  |
<!-- TABLE END -->
