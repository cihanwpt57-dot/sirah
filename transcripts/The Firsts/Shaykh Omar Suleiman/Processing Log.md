# Processing Log: The Firsts: The Forerunners of Islam

Notes on how this series was processed. `protokoll.py` generates the table; the text around it is written by hand.

## Setup

- Source: YouTube playlist PLQ02IYL5pmhHFl7j6wPcFTZmlQvRhsejp (Yaqeen Institute), 204 videos, 151.7 h, downloaded as mp3 with yt-dlp 2026-12-07/08. English lectures with Arabic quotations (Qur'an, hadith, poetry). Lesson number = position in the playlist, which is not in episode order.
- Whisper: faster-whisper 1.2.1, model large-v3, beam 5, word timestamps, condition_on_previous_text off, no VAD, language `auto` (detected per 30-s window, for the Arabic quotations), no hotwords, no leading silence skipped (skipped_start_s 0 in every run).
- Machines: local GTX 1070 Ti (int8_float32) for lessons 1-54; modal.com Tesla T4 (float16) for lessons 55-204. Lesson 22 has a second local run (int8) merged with its first. Times in `runs.jsonl` and here are local (UTC+1).
- Recordings were renamed on 2026-12-10 with `rename_lessons.py` from the YouTube titles (`NNN - <Title> ｜ The Firsts ｜ Dr. Omar Suleiman [VideoId].mp3`) to `NNN - <Companion> - <Subtitle>.mp3`: series name, speaker, `[VideoId]`, `(ra)` and ﷺ removed, `：` written as ` - `. The video ids are now in `overview.json` `youtube_ids`; the old names are in `renames.json`. `topics` in `overview.json` are the same shortened titles.
- Archive audio: after transcription the mp3 were shrunk to 32 kbps mono 22.05 kHz (shrink_mp3.py, by 2026-12-09 18:18, the standard of that day); the original downloads are not kept. The standard since 2026-12-09 is 64 kbps; `shrink_mp3.py 64` skips these files because they are already smaller.

## Timeline
- 2026-12-08 21:30 (local): Modal chain started from lesson 204 downward (budget stop at a total Modal bill of 67.5 USD, shared with other series); 103-204 done by 00:51.
- 2026-12-08 22:51 (local): Whisper on modal.com (Tesla T4, float16, large-v3, no VAD), lessons 181-204: all imported.
- 2026-12-08 23:29 (local): Whisper on modal.com (Tesla T4, float16, large-v3, no VAD), lessons 157-180: all imported.
- 2026-12-09 00:06 (local): Whisper on modal.com (Tesla T4, float16, large-v3, no VAD), lessons 133-156: all imported.
- 2026-12-09 00:41 (local): Whisper on modal.com (Tesla T4, float16, large-v3, no VAD), lessons 109-132: all imported.
- 2026-12-09 00:51 (local): Whisper on modal.com (Tesla T4, float16, large-v3, no VAD), lessons 103-108: all imported.
- 2026-12-09 02:03-07:13 (local): Whisper on the local GTX 1070 Ti (int8_float32, large-v3, no VAD), lessons 1-54, then the local run was stopped and the rest (55-102) handed to Modal (Talip's decision, 2026-12-09). The Modal blocks below that name 49-72 transcribed only 55-72; 49-54 were already there and were skipped.
- 2026-12-09 07:32 (local): Whisper on modal.com (Tesla T4, float16, large-v3, no VAD), lessons 49-72: all imported.
- 2026-12-09 08:04 (local): Whisper on modal.com (Tesla T4, float16, large-v3, no VAD), lessons 73-96: all imported.
- 2026-12-09 08:20 (local): Whisper on modal.com (Tesla T4, float16, large-v3, no VAD), lessons 97-102: all imported.
- 2026-12-09 18:18 (local): Second run of lesson 22 (local, int8; on the 32 kbps mp3, shrunk before) to `Whisper (second run)` merged with the first (merge_whisper.py, consolidated): the repeated segment is gone, 22 now OK; validate 1-204: 204 OK.
- 2026-12-10 (local): recordings, transcripts, raw data and runs.jsonl renamed (rename_lessons.py, 615 files); topics set; validate again 204 OK, 0 flagged; protokoll.py, overview.py, readme_index.py.

## Problems and Findings

- validate.py: all 204 lessons OK (2026-12-10), 151-194 words per minute, mean confidence 0.92-0.97. GPU time: local 312.5 min for 37.1 h of audio (lessons 1-54), Modal 697.6 min for 114.6 h (55-204, about 7 USD at 0.59 USD/h; runs.jsonl records only runtime, not container start-up).
- Lesson 22 (Abu Bakr part 2) was flagged after its first run for a repeated segment (a Whisper loop). A second run (local, int8, on the 32 kbps file) was merged word by word with the first (merge_whisper.py, the more confident word wins) and consolidated; the first run's raw data is in OneDrive `Transcripts\Whisper (original)\Raw Data`, the second in `Transcripts\Whisper (second run)\Raw Data`, the list of replaced passages in OneDrive `Transcripts\Whisper\Raw Data\022 - ....merge.json`; `Whisper/Raw Data/versions.json` marks 22 as merged. Its row in the table says "not recorded" because the merged file has no single run.
- With language `auto`, Whisper writes the Arabic quotations partly in Arabic script and partly as English translation or transliteration; it may also have written some English speech as Arabic (seen in other English series with `auto`). Not measured here: no `repair_language.py` was run, and validate.py did not flag foreign script.
- Not checked: no lesson was listened to or compared with another engine; expect misheard Arabic names and terms, as in every Whisper transcript. Episodes 110 and 129 are documentaries (titles), probably with other voices; not checked. Topics are the YouTube titles, not checked against the content.
- Episode content: one lecture per Companion or group, several parts for some (Abu Bakr 21-23, Umar 56-58 and 106, Aisha 113-116); some episodes are general talks (13, 82, 150, 168, 172). Biographical lectures, no fiqh authority.

## Per Lesson

<!-- TABLE START -->
**Generated from the files (do not edit; the sections above are written by hand):**

- Whisper on **local** (int8): 1 lessons, 2026-12-09 to 2026-12-09, mean runtime 9.1 min
- Whisper on **local** (int8_float32): 53 lessons, 2026-12-09 to 2026-12-09, mean runtime 5.7 min
- Whisper on **modal-t4** (float16): 150 lessons, 2026-12-08 to 2026-12-09, mean runtime 4.7 min
- Model large-v3; language setting auto; without VAD; hotwords per lesson 0 to 0
- `Whisper`: 204 transcripts in the text folder, 205 raw data files in OneDrive (`Transcripts\Whisper\Raw Data`)
- `Whisper (original)`: 0 transcripts in the text folder, 1 raw data files in OneDrive (`Transcripts\Whisper (original)\Raw Data`)
- `Whisper (second run)`: 0 transcripts in the text folder, 1 raw data files in OneDrive (`Transcripts\Whisper (second run)\Raw Data`)

| No. | Audio | ElevenLabs | Whisper run | Runtime | Words | Words/min | Confidence | Check | Combined | English |
|---|---|---|---|---|---|---|---|---|---|---|
| 1 | 19 min |  | 2026-12-09 02:03, without VAD | 2.5 min | 3159 | 166 | 0.93 | OK |  |  |
| 2 | 15 min |  | 2026-12-09 02:05, without VAD | 1.8 min | 2336 | 156 | 0.94 | OK |  |  |
| 3 | 26 min |  | 2026-12-09 02:08, without VAD | 3.3 min | 4161 | 159 | 0.94 | OK |  |  |
| 4 | 24 min |  | 2026-12-09 02:11, without VAD | 3.2 min | 3804 | 159 | 0.94 | OK |  |  |
| 5 | 18 min |  | 2026-12-09 02:14, without VAD | 2.2 min | 2733 | 153 | 0.93 | OK |  |  |
| 6 | 22 min |  | 2026-12-09 02:17, without VAD | 2.9 min | 3528 | 158 | 0.94 | OK |  |  |
| 7 | 15 min |  | 2026-12-09 02:18, without VAD | 1.9 min | 2411 | 161 | 0.93 | OK |  |  |
| 8 | 18 min |  | 2026-12-09 02:21, without VAD | 2.7 min | 3291 | 179 | 0.94 | OK |  |  |
| 9 | 18 min |  | 2026-12-09 02:24, without VAD | 2.5 min | 3132 | 172 | 0.94 | OK |  |  |
| 10 | 24 min |  | 2026-12-09 02:27, without VAD | 3.0 min | 4120 | 174 | 0.95 | OK |  |  |
| 11 | 17 min |  | 2026-12-09 02:29, without VAD | 2.2 min | 2789 | 160 | 0.94 | OK |  |  |
| 12 | 20 min |  | 2026-12-09 02:31, without VAD | 2.6 min | 3337 | 171 | 0.95 | OK |  |  |
| 13 | 42 min |  | 2026-12-09 02:37, without VAD | 5.7 min | 6969 | 167 | 0.95 | OK |  |  |
| 14 | 42 min |  | 2026-12-09 02:43, without VAD | 5.5 min | 7037 | 169 | 0.95 | OK |  |  |
| 15 | 47 min |  | 2026-12-09 02:49, without VAD | 6.5 min | 7883 | 166 | 0.94 | OK |  |  |
| 16 | 81 min |  | 2026-12-09 03:00, without VAD | 11.0 min | 13294 | 165 | 0.95 | OK |  |  |
| 17 | 39 min |  | 2026-12-09 03:06, without VAD | 5.4 min | 6918 | 176 | 0.95 | OK |  |  |
| 18 | 51 min |  | 2026-12-09 03:13, without VAD | 7.6 min | 8989 | 175 | 0.94 | OK |  |  |
| 19 | 61 min |  | 2026-12-09 03:22, without VAD | 8.6 min | 10650 | 175 | 0.94 | OK |  |  |
| 20 | 57 min |  | 2026-12-09 03:29, without VAD | 7.7 min | 9905 | 173 | 0.94 | OK |  |  |
| 21 | 54 min |  | 2026-12-09 03:37, without VAD | 7.3 min | 9354 | 174 | 0.95 | OK |  |  |
| 22 | 59 min |  | not recorded | not recorded | 10702 | 181 | 0.97 | OK |  |  |
| 23 | 60 min |  | 2026-12-09 03:54, without VAD | 8.6 min | 10560 | 175 | 0.95 | OK |  |  |
| 24 | 50 min |  | 2026-12-09 04:01, without VAD | 6.9 min | 8442 | 170 | 0.95 | OK |  |  |
| 25 | 39 min |  | 2026-12-09 04:06, without VAD | 5.3 min | 6756 | 174 | 0.95 | OK |  |  |
| 26 | 43 min |  | 2026-12-09 04:12, without VAD | 6.1 min | 7969 | 185 | 0.95 | OK |  |  |
| 27 | 58 min |  | 2026-12-09 04:20, without VAD | 8.5 min | 9853 | 169 | 0.94 | OK |  |  |
| 28 | 44 min |  | 2026-12-09 04:27, without VAD | 6.1 min | 7619 | 174 | 0.94 | OK |  |  |
| 29 | 21 min |  | 2026-12-09 04:29, without VAD | 2.9 min | 3917 | 183 | 0.95 | OK |  |  |
| 30 | 47 min |  | 2026-12-09 04:37, without VAD | 7.2 min | 8358 | 178 | 0.95 | OK |  |  |
| 31 | 35 min |  | 2026-12-09 04:42, without VAD | 5.0 min | 6399 | 182 | 0.94 | OK |  |  |
| 32 | 49 min |  | 2026-12-09 04:49, without VAD | 7.1 min | 8486 | 172 | 0.95 | OK |  |  |
| 33 | 42 min |  | 2026-12-09 04:55, without VAD | 6.3 min | 7634 | 181 | 0.94 | OK |  |  |
| 34 | 43 min |  | 2026-12-09 05:01, without VAD | 6.0 min | 7889 | 185 | 0.94 | OK |  |  |
| 35 | 55 min |  | 2026-12-09 05:10, without VAD | 8.7 min | 10246 | 188 | 0.94 | OK |  |  |
| 36 | 48 min |  | 2026-12-09 05:16, without VAD | 6.8 min | 8898 | 184 | 0.94 | OK |  |  |
| 37 | 40 min |  | 2026-12-09 05:22, without VAD | 5.2 min | 6964 | 176 | 0.94 | OK |  |  |
| 38 | 58 min |  | 2026-12-09 05:29, without VAD | 7.5 min | 9792 | 170 | 0.94 | OK |  |  |
| 39 | 53 min |  | 2026-12-09 05:36, without VAD | 7.1 min | 9312 | 177 | 0.94 | OK |  |  |
| 40 | 45 min |  | 2026-12-09 05:43, without VAD | 6.2 min | 7995 | 179 | 0.95 | OK |  |  |
| 41 | 38 min |  | 2026-12-09 05:48, without VAD | 5.6 min | 7187 | 188 | 0.95 | OK |  |  |
| 42 | 43 min |  | 2026-12-09 05:54, without VAD | 5.6 min | 7125 | 166 | 0.94 | OK |  |  |
| 43 | 40 min |  | 2026-12-09 06:00, without VAD | 6.0 min | 7489 | 185 | 0.94 | OK |  |  |
| 44 | 35 min |  | 2026-12-09 06:05, without VAD | 5.0 min | 6071 | 176 | 0.94 | OK |  |  |
| 45 | 60 min |  | 2026-12-09 06:14, without VAD | 9.2 min | 10925 | 181 | 0.94 | OK |  |  |
| 46 | 39 min |  | 2026-12-09 06:20, without VAD | 5.7 min | 7082 | 180 | 0.94 | OK |  |  |
| 47 | 46 min |  | 2026-12-09 06:26, without VAD | 6.8 min | 8268 | 181 | 0.94 | OK |  |  |
| 48 | 34 min |  | 2026-12-09 06:31, without VAD | 4.6 min | 6070 | 179 | 0.95 | OK |  |  |
| 49 | 22 min |  | 2026-12-09 06:34, without VAD | 3.2 min | 3891 | 176 | 0.94 | OK |  |  |
| 50 | 44 min |  | 2026-12-09 06:41, without VAD | 6.5 min | 8068 | 184 | 0.94 | OK |  |  |
| 51 | 52 min |  | 2026-12-09 06:48, without VAD | 7.4 min | 9701 | 187 | 0.94 | OK |  |  |
| 52 | 50 min |  | 2026-12-09 06:56, without VAD | 7.6 min | 9510 | 190 | 0.94 | OK |  |  |
| 53 | 72 min |  | 2026-12-09 07:06, without VAD | 10.2 min | 12834 | 178 | 0.95 | OK |  |  |
| 54 | 52 min |  | 2026-12-09 07:13, without VAD | 7.2 min | 9359 | 181 | 0.95 | OK |  |  |
| 55 | 49 min |  | 2026-12-09 06:19, without VAD, modal-t4 | 4.9 min | 8852 | 182 | 0.95 | OK |  |  |
| 56 | 82 min |  | 2026-12-09 06:22, without VAD, modal-t4 | 8.3 min | 14520 | 177 | 0.94 | OK |  |  |
| 57 | 81 min |  | 2026-12-09 06:23, without VAD, modal-t4 | 9.2 min | 14375 | 177 | 0.95 | OK |  |  |
| 58 | 71 min |  | 2026-12-09 06:21, without VAD, modal-t4 | 7.3 min | 12105 | 171 | 0.95 | OK |  |  |
| 59 | 72 min |  | 2026-12-09 06:26, without VAD, modal-t4 | 7.0 min | 12668 | 177 | 0.94 | OK |  |  |
| 60 | 48 min |  | 2026-12-09 06:27, without VAD, modal-t4 | 5.3 min | 8483 | 175 | 0.95 | OK |  |  |
| 61 | 78 min |  | 2026-12-09 06:30, without VAD, modal-t4 | 8.1 min | 13888 | 179 | 0.95 | OK |  |  |
| 62 | 17 min |  | 2026-12-09 06:25, without VAD, modal-t4 | 1.9 min | 3071 | 184 | 0.93 | OK |  |  |
| 63 | 10 min |  | 2026-12-09 06:27, without VAD, modal-t4 | 1.2 min | 1912 | 183 | 0.94 | OK |  |  |
| 64 | 16 min |  | 2026-12-09 06:28, without VAD, modal-t4 | 1.5 min | 2902 | 183 | 0.95 | OK |  |  |
| 65 | 18 min |  | 2026-12-09 06:29, without VAD, modal-t4 | 2.0 min | 3172 | 180 | 0.94 | OK |  |  |
| 66 | 17 min |  | 2026-12-09 06:29, without VAD, modal-t4 | 2.1 min | 3256 | 187 | 0.93 | OK |  |  |
| 67 | 16 min |  | 2026-12-09 06:29, without VAD, modal-t4 | 1.7 min | 3003 | 184 | 0.94 | OK |  |  |
| 68 | 12 min |  | 2026-12-09 06:30, without VAD, modal-t4 | 1.4 min | 2156 | 176 | 0.94 | OK |  |  |
| 69 | 16 min |  | 2026-12-09 06:31, without VAD, modal-t4 | 1.9 min | 2986 | 186 | 0.93 | OK |  |  |
| 70 | 13 min |  | 2026-12-09 06:31, without VAD, modal-t4 | 1.4 min | 2477 | 184 | 0.93 | OK |  |  |
| 71 | 12 min |  | 2026-12-09 06:32, without VAD, modal-t4 | 1.4 min | 2252 | 186 | 0.93 | OK |  |  |
| 72 | 14 min |  | 2026-12-09 06:32, without VAD, modal-t4 | 1.4 min | 2543 | 187 | 0.94 | OK |  |  |
| 73 | 11 min |  | 2026-12-09 06:34, without VAD, modal-t4 | 1.2 min | 2119 | 189 | 0.93 | OK |  |  |
| 74 | 15 min |  | 2026-12-09 06:35, without VAD, modal-t4 | 1.6 min | 2768 | 184 | 0.93 | OK |  |  |
| 75 | 16 min |  | 2026-12-09 06:35, without VAD, modal-t4 | 1.6 min | 2899 | 183 | 0.93 | OK |  |  |
| 76 | 10 min |  | 2026-12-09 06:34, without VAD, modal-t4 | 1.0 min | 1840 | 181 | 0.95 | OK |  |  |
| 77 | 11 min |  | 2026-12-09 06:36, without VAD, modal-t4 | 1.5 min | 2007 | 181 | 0.94 | OK |  |  |
| 78 | 16 min |  | 2026-12-09 06:36, without VAD, modal-t4 | 1.7 min | 3030 | 186 | 0.95 | OK |  |  |
| 79 | 11 min |  | 2026-12-09 06:36, without VAD, modal-t4 | 1.2 min | 1949 | 183 | 0.94 | OK |  |  |
| 80 | 12 min |  | 2026-12-09 06:36, without VAD, modal-t4 | 1.3 min | 2228 | 182 | 0.94 | OK |  |  |
| 81 | 11 min |  | 2026-12-09 06:37, without VAD, modal-t4 | 1.1 min | 2034 | 185 | 0.94 | OK |  |  |
| 82 | 69 min |  | 2026-12-09 06:44, without VAD, modal-t4 | 7.7 min | 11808 | 171 | 0.95 | OK |  |  |
| 83 | 40 min |  | 2026-12-09 06:40, without VAD, modal-t4 | 3.8 min | 6816 | 171 | 0.94 | OK |  |  |
| 84 | 49 min |  | 2026-12-09 06:42, without VAD, modal-t4 | 5.1 min | 8552 | 174 | 0.94 | OK |  |  |
| 85 | 56 min |  | 2026-12-09 06:43, without VAD, modal-t4 | 5.6 min | 9949 | 178 | 0.95 | OK |  |  |
| 86 | 60 min |  | 2026-12-09 06:46, without VAD, modal-t4 | 6.2 min | 10881 | 182 | 0.95 | OK |  |  |
| 87 | 60 min |  | 2026-12-09 06:48, without VAD, modal-t4 | 6.1 min | 10642 | 178 | 0.94 | OK |  |  |
| 88 | 75 min |  | 2026-12-09 06:51, without VAD, modal-t4 | 7.8 min | 12794 | 170 | 0.94 | OK |  |  |
| 89 | 61 min |  | 2026-12-09 06:50, without VAD, modal-t4 | 6.2 min | 10325 | 169 | 0.94 | OK |  |  |
| 90 | 59 min |  | 2026-12-09 06:52, without VAD, modal-t4 | 5.4 min | 9925 | 167 | 0.94 | OK |  |  |
| 91 | 52 min |  | 2026-12-09 06:53, without VAD, modal-t4 | 5.1 min | 8964 | 171 | 0.94 | OK |  |  |
| 92 | 61 min |  | 2026-12-09 06:57, without VAD, modal-t4 | 6.4 min | 10687 | 175 | 0.95 | OK |  |  |
| 93 | 63 min |  | 2026-12-09 06:57, without VAD, modal-t4 | 6.1 min | 10736 | 170 | 0.94 | OK |  |  |
| 94 | 69 min |  | 2026-12-09 06:59, without VAD, modal-t4 | 6.5 min | 11888 | 173 | 0.96 | OK |  |  |
| 95 | 72 min |  | 2026-12-09 07:00, without VAD, modal-t4 | 6.8 min | 11730 | 164 | 0.94 | OK |  |  |
| 96 | 70 min |  | 2026-12-09 07:04, without VAD, modal-t4 | 7.5 min | 11868 | 169 | 0.94 | OK |  |  |
| 97 | 56 min |  | 2026-12-09 07:11, without VAD, modal-t4 | 5.9 min | 9847 | 175 | 0.95 | OK |  |  |
| 98 | 68 min |  | 2026-12-09 07:12, without VAD, modal-t4 | 6.9 min | 11489 | 168 | 0.94 | OK |  |  |
| 99 | 55 min |  | 2026-12-09 07:10, without VAD, modal-t4 | 5.1 min | 8700 | 158 | 0.93 | OK |  |  |
| 100 | 63 min |  | 2026-12-09 07:12, without VAD, modal-t4 | 6.6 min | 10487 | 166 | 0.94 | OK |  |  |
| 101 | 66 min |  | 2026-12-09 07:17, without VAD, modal-t4 | 6.5 min | 10842 | 165 | 0.94 | OK |  |  |
| 102 | 86 min |  | 2026-12-09 07:20, without VAD, modal-t4 | 8.9 min | 14741 | 171 | 0.94 | OK |  |  |
| 103 | 53 min |  | 2026-12-08 23:47, without VAD, modal-t4 | 5.3 min | 8747 | 164 | 0.93 | OK |  |  |
| 104 | 11 min |  | 2026-12-08 23:43, without VAD, modal-t4 | 1.0 min | 1859 | 165 | 0.95 | OK |  |  |
| 105 | 20 min |  | 2026-12-08 23:44, without VAD, modal-t4 | 2.1 min | 3282 | 166 | 0.95 | OK |  |  |
| 106 | 88 min |  | 2026-12-08 23:51, without VAD, modal-t4 | 8.7 min | 15303 | 174 | 0.95 | OK |  |  |
| 107 | 17 min |  | 2026-12-08 23:45, without VAD, modal-t4 | 1.5 min | 2801 | 161 | 0.94 | OK |  |  |
| 108 | 10 min |  | 2026-12-08 23:45, without VAD, modal-t4 | 0.9 min | 1667 | 171 | 0.94 | OK |  |  |
| 109 | 8 min |  | 2026-12-08 23:07, without VAD, modal-t4 | 0.8 min | 1275 | 162 | 0.93 | OK |  |  |
| 110 | 31 min |  | 2026-12-08 23:09, without VAD, modal-t4 | 2.7 min | 4627 | 151 | 0.92 | OK |  |  |
| 111 | 69 min |  | 2026-12-08 23:14, without VAD, modal-t4 | 6.8 min | 11857 | 173 | 0.95 | OK |  |  |
| 112 | 46 min |  | 2026-12-08 23:12, without VAD, modal-t4 | 4.5 min | 7495 | 162 | 0.94 | OK |  |  |
| 113 | 75 min |  | 2026-12-08 23:15, without VAD, modal-t4 | 7.7 min | 12728 | 170 | 0.95 | OK |  |  |
| 114 | 68 min |  | 2026-12-08 23:17, without VAD, modal-t4 | 7.6 min | 12072 | 176 | 0.94 | OK |  |  |
| 115 | 83 min |  | 2026-12-08 23:20, without VAD, modal-t4 | 8.4 min | 13780 | 165 | 0.94 | OK |  |  |
| 116 | 75 min |  | 2026-12-08 23:21, without VAD, modal-t4 | 7.7 min | 12870 | 171 | 0.95 | OK |  |  |
| 117 | 68 min |  | 2026-12-08 23:22, without VAD, modal-t4 | 7.0 min | 11766 | 173 | 0.95 | OK |  |  |
| 118 | 74 min |  | 2026-12-08 23:24, without VAD, modal-t4 | 7.4 min | 13226 | 178 | 0.95 | OK |  |  |
| 119 | 48 min |  | 2026-12-08 23:25, without VAD, modal-t4 | 4.7 min | 8050 | 169 | 0.94 | OK |  |  |
| 120 | 60 min |  | 2026-12-08 23:27, without VAD, modal-t4 | 6.0 min | 10218 | 170 | 0.94 | OK |  |  |
| 121 | 62 min |  | 2026-12-08 23:29, without VAD, modal-t4 | 6.4 min | 10690 | 173 | 0.95 | OK |  |  |
| 122 | 73 min |  | 2026-12-08 23:32, without VAD, modal-t4 | 7.6 min | 12687 | 173 | 0.94 | OK |  |  |
| 123 | 54 min |  | 2026-12-08 23:31, without VAD, modal-t4 | 5.5 min | 9764 | 180 | 0.95 | OK |  |  |
| 124 | 74 min |  | 2026-12-08 23:36, without VAD, modal-t4 | 8.5 min | 14155 | 191 | 0.95 | OK |  |  |
| 125 | 68 min |  | 2026-12-08 23:36, without VAD, modal-t4 | 7.3 min | 12338 | 181 | 0.94 | OK |  |  |
| 126 | 33 min |  | 2026-12-08 23:34, without VAD, modal-t4 | 3.3 min | 5315 | 162 | 0.95 | OK |  |  |
| 127 | 15 min |  | 2026-12-08 23:34, without VAD, modal-t4 | 1.5 min | 2584 | 170 | 0.95 | OK |  |  |
| 128 | 12 min |  | 2026-12-08 23:35, without VAD, modal-t4 | 1.2 min | 2109 | 174 | 0.95 | OK |  |  |
| 129 | 38 min |  | 2026-12-08 23:38, without VAD, modal-t4 | 3.9 min | 7079 | 186 | 0.94 | OK |  |  |
| 130 | 50 min |  | 2026-12-08 23:40, without VAD, modal-t4 | 5.2 min | 8936 | 178 | 0.96 | OK |  |  |
| 131 | 43 min |  | 2026-12-08 23:40, without VAD, modal-t4 | 4.1 min | 7228 | 167 | 0.95 | OK |  |  |
| 132 | 51 min |  | 2026-12-08 23:41, without VAD, modal-t4 | 5.1 min | 8313 | 164 | 0.95 | OK |  |  |
| 133 | 60 min |  | 2026-12-08 22:36, without VAD, modal-t4 | 6.3 min | 10408 | 172 | 0.95 | OK |  |  |
| 134 | 51 min |  | 2026-12-08 22:35, without VAD, modal-t4 | 5.4 min | 8770 | 173 | 0.94 | OK |  |  |
| 135 | 58 min |  | 2026-12-08 22:36, without VAD, modal-t4 | 6.3 min | 9880 | 171 | 0.95 | OK |  |  |
| 136 | 73 min |  | 2026-12-08 22:38, without VAD, modal-t4 | 8.7 min | 13130 | 179 | 0.96 | OK |  |  |
| 137 | 71 min |  | 2026-12-08 22:42, without VAD, modal-t4 | 7.1 min | 12375 | 175 | 0.95 | OK |  |  |
| 138 | 67 min |  | 2026-12-08 22:43, without VAD, modal-t4 | 7.2 min | 11735 | 174 | 0.94 | OK |  |  |
| 139 | 80 min |  | 2026-12-08 22:44, without VAD, modal-t4 | 8.3 min | 13592 | 170 | 0.94 | OK |  |  |
| 140 | 52 min |  | 2026-12-08 22:44, without VAD, modal-t4 | 5.8 min | 8937 | 171 | 0.94 | OK |  |  |
| 141 | 76 min |  | 2026-12-08 22:49, without VAD, modal-t4 | 7.1 min | 12945 | 171 | 0.95 | OK |  |  |
| 142 | 58 min |  | 2026-12-08 22:49, without VAD, modal-t4 | 6.0 min | 10476 | 180 | 0.95 | OK |  |  |
| 143 | 63 min |  | 2026-12-08 22:52, without VAD, modal-t4 | 7.1 min | 11235 | 178 | 0.95 | OK |  |  |
| 144 | 63 min |  | 2026-12-08 22:51, without VAD, modal-t4 | 6.5 min | 10755 | 170 | 0.94 | OK |  |  |
| 145 | 66 min |  | 2026-12-08 22:56, without VAD, modal-t4 | 6.4 min | 11071 | 167 | 0.94 | OK |  |  |
| 146 | 79 min |  | 2026-12-08 22:58, without VAD, modal-t4 | 8.1 min | 13334 | 169 | 0.94 | OK |  |  |
| 147 | 46 min |  | 2026-12-08 22:55, without VAD, modal-t4 | 4.1 min | 7475 | 162 | 0.95 | OK |  |  |
| 148 | 31 min |  | 2026-12-08 22:55, without VAD, modal-t4 | 3.7 min | 5561 | 177 | 0.94 | OK |  |  |
| 149 | 39 min |  | 2026-12-08 22:59, without VAD, modal-t4 | 3.5 min | 6249 | 161 | 0.94 | OK |  |  |
| 150 | 25 min |  | 2026-12-08 22:58, without VAD, modal-t4 | 2.8 min | 4170 | 164 | 0.95 | OK |  |  |
| 151 | 28 min |  | 2026-12-08 22:59, without VAD, modal-t4 | 2.7 min | 5051 | 178 | 0.94 | OK |  |  |
| 152 | 17 min |  | 2026-12-08 23:00, without VAD, modal-t4 | 2.0 min | 2653 | 160 | 0.92 | OK |  |  |
| 153 | 20 min |  | 2026-12-08 23:01, without VAD, modal-t4 | 2.3 min | 3478 | 172 | 0.93 | OK |  |  |
| 154 | 63 min |  | 2026-12-08 23:05, without VAD, modal-t4 | 6.4 min | 10640 | 169 | 0.95 | OK |  |  |
| 155 | 70 min |  | 2026-12-08 23:06, without VAD, modal-t4 | 6.7 min | 12093 | 174 | 0.94 | OK |  |  |
| 156 | 56 min |  | 2026-12-08 23:05, without VAD, modal-t4 | 5.4 min | 9417 | 169 | 0.94 | OK |  |  |
| 157 | 51 min |  | 2026-12-08 21:58, without VAD, modal-t4 | 5.0 min | 8562 | 167 | 0.95 | OK |  |  |
| 158 | 58 min |  | 2026-12-08 21:58, without VAD, modal-t4 | 5.2 min | 9206 | 159 | 0.95 | OK |  |  |
| 159 | 57 min |  | 2026-12-08 21:58, without VAD, modal-t4 | 5.4 min | 9292 | 163 | 0.93 | OK |  |  |
| 160 | 43 min |  | 2026-12-08 21:57, without VAD, modal-t4 | 4.3 min | 7073 | 163 | 0.95 | OK |  |  |
| 161 | 42 min |  | 2026-12-08 22:01, without VAD, modal-t4 | 4.0 min | 6978 | 167 | 0.94 | OK |  |  |
| 162 | 48 min |  | 2026-12-08 22:03, without VAD, modal-t4 | 4.9 min | 8236 | 171 | 0.95 | OK |  |  |
| 163 | 54 min |  | 2026-12-08 22:03, without VAD, modal-t4 | 5.3 min | 9522 | 177 | 0.94 | OK |  |  |
| 164 | 56 min |  | 2026-12-08 22:03, without VAD, modal-t4 | 5.3 min | 9737 | 174 | 0.95 | OK |  |  |
| 165 | 67 min |  | 2026-12-08 22:07, without VAD, modal-t4 | 6.4 min | 11255 | 167 | 0.94 | OK |  |  |
| 166 | 80 min |  | 2026-12-08 22:13, without VAD, modal-t4 | 9.7 min | 13789 | 172 | 0.94 | OK |  |  |
| 167 | 88 min |  | 2026-12-08 22:12, without VAD, modal-t4 | 8.6 min | 14472 | 165 | 0.95 | OK |  |  |
| 168 | 21 min |  | 2026-12-08 22:06, without VAD, modal-t4 | 2.2 min | 4112 | 194 | 0.95 | OK |  |  |
| 169 | 46 min |  | 2026-12-08 22:10, without VAD, modal-t4 | 4.0 min | 7175 | 157 | 0.95 | OK |  |  |
| 170 | 23 min |  | 2026-12-08 22:10, without VAD, modal-t4 | 2.1 min | 3652 | 157 | 0.93 | OK |  |  |
| 171 | 12 min |  | 2026-12-08 22:11, without VAD, modal-t4 | 1.2 min | 2215 | 180 | 0.95 | OK |  |  |
| 172 | 10 min |  | 2026-12-08 22:11, without VAD, modal-t4 | 1.0 min | 1859 | 181 | 0.96 | OK |  |  |
| 173 | 90 min |  | 2026-12-08 22:20, without VAD, modal-t4 | 9.3 min | 15063 | 168 | 0.94 | OK |  |  |
| 174 | 29 min |  | 2026-12-08 22:14, without VAD, modal-t4 | 2.7 min | 4727 | 164 | 0.95 | OK |  |  |
| 175 | 22 min |  | 2026-12-08 22:14, without VAD, modal-t4 | 2.1 min | 3729 | 173 | 0.96 | OK |  |  |
| 176 | 19 min |  | 2026-12-08 22:15, without VAD, modal-t4 | 2.1 min | 3266 | 170 | 0.94 | OK |  |  |
| 177 | 97 min |  | 2026-12-08 22:23, without VAD, modal-t4 | 9.4 min | 17614 | 182 | 0.95 | OK |  |  |
| 178 | 87 min |  | 2026-12-08 22:22, without VAD, modal-t4 | 7.8 min | 14309 | 165 | 0.95 | OK |  |  |
| 179 | 67 min |  | 2026-12-08 22:22, without VAD, modal-t4 | 6.8 min | 11323 | 170 | 0.95 | OK |  |  |
| 180 | 86 min |  | 2026-12-08 22:28, without VAD, modal-t4 | 8.2 min | 14345 | 167 | 0.95 | OK |  |  |
| 181 | 82 min |  | 2026-12-08 21:37, without VAD, modal-t4 | 8.6 min | 13873 | 169 | 0.94 | OK |  |  |
| 182 | 17 min |  | 2026-12-08 21:30, without VAD, modal-t4 | 1.6 min | 2741 | 162 | 0.95 | OK |  |  |
| 183 | 58 min |  | 2026-12-08 21:35, without VAD, modal-t4 | 6.2 min | 9794 | 169 | 0.94 | OK |  |  |
| 184 | 32 min |  | 2026-12-08 21:32, without VAD, modal-t4 | 3.0 min | 5250 | 166 | 0.95 | OK |  |  |
| 185 | 68 min |  | 2026-12-08 21:37, without VAD, modal-t4 | 6.3 min | 11043 | 163 | 0.94 | OK |  |  |
| 186 | 26 min |  | 2026-12-08 21:34, without VAD, modal-t4 | 2.5 min | 4256 | 162 | 0.93 | OK |  |  |
| 187 | 24 min |  | 2026-12-08 21:37, without VAD, modal-t4 | 2.6 min | 3987 | 165 | 0.94 | OK |  |  |
| 188 | 25 min |  | 2026-12-08 21:38, without VAD, modal-t4 | 2.6 min | 4426 | 176 | 0.95 | OK |  |  |
| 189 | 17 min |  | 2026-12-08 21:39, without VAD, modal-t4 | 1.9 min | 3011 | 173 | 0.95 | OK |  |  |
| 190 | 25 min |  | 2026-12-08 21:40, without VAD, modal-t4 | 2.4 min | 3958 | 160 | 0.94 | OK |  |  |
| 191 | 26 min |  | 2026-12-08 21:40, without VAD, modal-t4 | 2.7 min | 4400 | 170 | 0.96 | OK |  |  |
| 192 | 36 min |  | 2026-12-08 21:42, without VAD, modal-t4 | 3.8 min | 5916 | 166 | 0.94 | OK |  |  |
| 193 | 14 min |  | 2026-12-08 21:40, without VAD, modal-t4 | 1.1 min | 2090 | 154 | 0.93 | OK |  |  |
| 194 | 29 min |  | 2026-12-08 21:42, without VAD, modal-t4 | 2.7 min | 4953 | 168 | 0.94 | OK |  |  |
| 195 | 11 min |  | 2026-12-08 21:41, without VAD, modal-t4 | 1.0 min | 1787 | 161 | 0.94 | OK |  |  |
| 196 | 67 min |  | 2026-12-08 21:47, without VAD, modal-t4 | 6.5 min | 10791 | 161 | 0.95 | OK |  |  |
| 197 | 47 min |  | 2026-12-08 21:45, without VAD, modal-t4 | 4.2 min | 7703 | 165 | 0.95 | OK |  |  |
| 198 | 23 min |  | 2026-12-08 21:44, without VAD, modal-t4 | 2.3 min | 3854 | 166 | 0.95 | OK |  |  |
| 199 | 40 min |  | 2026-12-08 21:51, without VAD, modal-t4 | 3.6 min | 6764 | 168 | 0.95 | OK |  |  |
| 200 | 20 min |  | 2026-12-08 21:46, without VAD, modal-t4 | 1.8 min | 3192 | 162 | 0.95 | OK |  |  |
| 201 | 23 min |  | 2026-12-08 21:48, without VAD, modal-t4 | 2.3 min | 4091 | 175 | 0.94 | OK |  |  |
| 202 | 25 min |  | 2026-12-08 21:49, without VAD, modal-t4 | 2.5 min | 4171 | 169 | 0.94 | OK |  |  |
| 203 | 17 min |  | 2026-12-08 21:48, without VAD, modal-t4 | 1.8 min | 2797 | 169 | 0.95 | OK |  |  |
| 204 | 17 min |  | 2026-12-08 21:49, without VAD, modal-t4 | 1.9 min | 3012 | 175 | 0.95 | OK |  |  |
<!-- TABLE END -->
