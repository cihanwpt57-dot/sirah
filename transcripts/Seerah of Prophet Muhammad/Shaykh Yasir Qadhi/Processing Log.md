# Processing Log: Seerah of Prophet Muhammad (Shaykh Yasir Qadhi)

Series: 104 English lectures of Shaykh Yasir Qadhi on the sirah, YouTube playlist https://www.youtube.com/playlist?list=PLAEA99D24CA2F9A8F (2011-2015, about 128 hours). Recordings (mp3) in OneDrive `#Durūs\Sirah\Seerah of Prophet Muhammad\Shaykh Yasir Qadhi`, downloaded 2026-11-29 with the skill's yt-dlp command.

## Sources

| Source | Lessons | How it was made |
|---|---|---|
| `Arqadhi` | 100 (1-44, 46-101) | Taken over from arqadhi.blogspot.com, 2026-11-29 |
| `Merged` | 100 (1-44, 46-101) | Whisper corrected from Arqadhi, 2026-12-03, see below |
| `Whisper` | 104 | faster-whisper large-v3, local GPU, 2026-12-02/03, see below |

## Arqadhi (2026-11-29)

- **What it is:** a blog with one post per lecture ("001 - ..." to "101 - ..."), written by volunteers (credit lines in each file: Br. Safwan Khan, Faizan, Ertugrul, Br. Syed Haq, MAR and others; revisions dated 2021-2024; 89 of 101 posts last updated August 2024, the rest up to July 2025). The blog also offers the same text as PDF and DOCX ("updated August 2024"); the posts are at least as new, so the posts were used.
- **How:** `python scripts/arqadhi_blog.py "<series>"` reads the Blogger JSON feed, maps post NNN to playlist position NNN (titles checked: they match one to one, 101 = death of the Prophet ﷺ) and names each file like its recording. HTML to Markdown: one paragraph per line, a line that is all bold becomes a `##` heading (1037 headings), list items stay lists, the YouTube embed, images (some maps in lesson 47 and others), download links and the transcriber's e-mail address are dropped. Credit lines and a source note are `>` lines (notes of the lesson in the search index).
- **Size:** 100 lessons, about 608,000 words.
- **How verbatim:** measured on lesson 36 (Badr 1, 86 minutes): YouTube's automatic captions have about 15,700 words, the blog post 7,332 (47 %). Content and order follow the lecture, many of the teacher's phrases are kept, but filler, repetitions and digressions are left out and sentences are rewritten. Other lessons were only compared by word count (3,200-13,300 words per post), not read against the audio.
- **Left out:** lesson 45 (the post has one sentence only: a recap of the Makkan sirah); lessons 102-104 are not on the blog.
- **Search index:** the files have no timestamps. Since 2026-11-29 the indexer makes each paragraph of a transcript without timestamps its own block (before, the whole lesson was one block with a false `[00:00]`); `backend/test_indexer.py` checks it.

## Not checked

- No lesson was compared with the audio beyond the opening of lesson 36.
- Qur'an references, Arabic words and names are as the blog has them.

## Whisper (2026-12-02/03)

- Local GTX 1070 Ti (int8_float32), large-v3, beam 5, no VAD, no hotwords, language auto, leading silence skipped; 104 lessons, 127.9 h, in the queue local_chain.py, finished 2026-12-03 20:19.
- **English written as Arabic or Urdu:** in about 44 lessons Whisper took 30 s windows for Arabic or Urdu and wrote a translation of the English speech (up to 1,200 words in lesson 47, 1,000 in 70). validate.py does not see this. `repair_language.py` (new) found the passages, detected the language again and transcribed the English ones again as English: 107 passages replaced in 39 lessons; the results of lessons 16 and 63 were thrown away, because there the Arabic is recitation, so 37 lessons changed (consolidate_whisper.py). Kept on purpose: short real Arabic quotations (13, 34, 40 and others). A first, stricter version had left many English passages; the rule was then loosened (passages over 12 s). Read in text only, not by listening.
- **Validation after the repair:** 102 OK. Flagged and left as they are: 15 (52.8 min, "They were slaves" 8 times, with durations: repeated aloud or a loop, not decided) and 49 (59.8 min, 9 words without duration, the sentence before repeated). No second run was made for them.
- Renamed 2026-12-03 from the YouTube titles to `NNN - <topic>` (renames.json); topics are the titles.

## Merged (2026-12-03)

- **Merged = Whisper corrected from Arqadhi** (Talip, 2026-12-03: "mach den merge"), 100 lessons (45, 102-104 have no Arqadhi text and stay Whisper). Whisper is the base, all words and timestamps stay. Scripts: `scripts/arqadhi_merge/` (`candidates.py`, `filter.py`, `merge.py`).
- **Names and terms:** the two texts were aligned per lesson; a Whisper word that does not occur nearby in Arqadhi, but sounds like a name there, became a candidate (2,281 pairs, 1,158 after removing pure spelling variants and words Arqadhi itself uses). Claude read all 1,158 and accepted 253 (`cross-check/decisions.json`; for some the correct form of the same name was written, for example Fatimid for Fatimids, Hamnah for Hamana, al-Walid for al-Wahid). Applied 635 times in the lessons concerned: Haltib -> Hatib, Quraidah -> Qurayza, Taqif -> Thaqif, jubilee -> Jibril. Spelling variants (Mecca / Makkah, Jibreel / Jibril) were left as Whisper has them.
- **Arabic quotations:** 153 single words taken from Arqadhi where the rest of the passage agrees.
- Every change with its context: `Merged/Raw Data/changes.jsonl`. Not covered: wrong names that are also real words or names, English mishearings, transliterated quotations, names Arqadhi leaves out. Judged from the text, nothing by listening. The gain is limited: about 790 of about 1.3 million words.
- Search index: Merged replaces Whisper for these lessons; Arqadhi stays searchable as its own source.

<!-- TABLE START -->
**Generated from the files (do not edit; the sections above are written by hand):**

- Whisper on **local** (int8): 1 lessons, 2026-12-09 to 2026-12-09, mean runtime 8.0 min
- Whisper on **local** (int8_float32): 103 lessons, 2026-12-03 to 2026-12-03, mean runtime 6.5 min
- Model large-v3; language setting auto; without VAD; hotwords per lesson 0 to 0
- Silence at the start skipped in 44 lessons (seconds in runs.jsonl, `skipped_start_s`)
- `Arqadhi`: 100 transcripts in the text folder, 0 raw data files in OneDrive (`Transcripts\Arqadhi\Raw Data`)
- `Merged`: 100 transcripts in the text folder, 0 raw data files in OneDrive (`Transcripts\Merged\Raw Data`)
- `Whisper`: 104 transcripts in the text folder, 142 raw data files in OneDrive (`Transcripts\Whisper\Raw Data`)
- `Whisper (original)`: 0 transcripts in the text folder, 38 raw data files in OneDrive (`Transcripts\Whisper (original)\Raw Data`)
- `Whisper (second run)`: 0 transcripts in the text folder, 1 raw data files in OneDrive (`Transcripts\Whisper (second run)\Raw Data`)
- `cross-check`: 0 transcripts in the text folder, 0 raw data files in OneDrive (`Transcripts\cross-check\Raw Data`)

| No. | Audio | ElevenLabs | Whisper run | Runtime | Words | Words/min | Confidence | Check | Combined | English |
|---|---|---|---|---|---|---|---|---|---|---|
| 1 | 46 min |  | 2026-12-03 02:53, without VAD | 6.1 min | 7641 | 168 | 0.96 | OK |  |  |
| 2 | 68 min |  | 2026-12-03 03:03, without VAD | 9.5 min | 12266 | 181 | 0.96 | OK |  |  |
| 3 | 69 min |  | 2026-12-03 20:45, without VAD | 0.6 min | 12337 | 179 | 0.96 | OK |  |  |
| 4 | 78 min |  | 2026-12-03 20:46, without VAD | 1.1 min | 13576 | 175 | 0.96 | OK |  |  |
| 5 | 77 min |  | 2026-12-03 03:36, without VAD | 9.7 min | 13041 | 169 | 0.95 | OK |  |  |
| 6 | 70 min |  | 2026-12-03 20:46, without VAD | 0.3 min | 12839 | 185 | 0.96 | OK |  |  |
| 7 | 73 min |  | 2026-12-03 03:56, without VAD | 10.0 min | 13453 | 185 | 0.97 | OK |  |  |
| 8 | 73 min |  | 2026-12-03 20:48, without VAD | 1.0 min | 13099 | 181 | 0.96 | OK |  |  |
| 9 | 73 min |  | 2026-12-03 20:48, without VAD | 0.3 min | 13195 | 182 | 0.96 | OK |  |  |
| 10 | 86 min |  | 2026-12-03 20:48, without VAD | 0.3 min | 15656 | 181 | 0.96 | OK |  |  |
| 11 | 76 min |  | 2026-12-03 20:49, without VAD | 0.3 min | 12651 | 167 | 0.95 | OK |  |  |
| 12 | 77 min |  | 2026-12-03 04:47, without VAD | 10.0 min | 14096 | 182 | 0.96 | OK |  |  |
| 13 | 73 min |  | 2026-12-03 20:52, without VAD | 3.0 min | 13609 | 185 | 0.96 | OK |  |  |
| 14 | 68 min |  | 2026-12-03 20:52, without VAD | 0.6 min | 12311 | 181 | 0.95 | OK |  |  |
| 15 | 73 min |  | 2026-12-03 20:53, without VAD | 0.5 min | 12377 | 169 | 0.96 | FLAGGED: 3-word loop 8x at 52.8 min |  |  |
| 16 | 66 min |  | 2026-12-03 05:26, without VAD | 8.7 min | 10308 | 155 | 0.95 | OK |  |  |
| 17 | 82 min |  | 2026-12-03 20:54, without VAD | 0.3 min | 14834 | 181 | 0.96 | OK |  |  |
| 18 | 71 min |  | 2026-12-03 20:54, without VAD | 0.6 min | 13064 | 184 | 0.95 | OK |  |  |
| 19 | 59 min |  | 2026-12-03 05:54, without VAD | 7.4 min | 9998 | 170 | 0.96 | OK |  |  |
| 20 | 78 min |  | 2026-12-03 20:55, without VAD | 0.4 min | 13699 | 175 | 0.96 | OK |  |  |
| 21 | 84 min |  | 2026-12-03 06:15, without VAD | 11.0 min | 14564 | 173 | 0.95 | OK |  |  |
| 22 | 80 min |  | 2026-12-03 06:26, without VAD | 10.5 min | 13474 | 169 | 0.95 | OK |  |  |
| 23 | 73 min |  | 2026-12-03 06:35, without VAD | 9.5 min | 12957 | 177 | 0.95 | OK |  |  |
| 24 | 72 min |  | 2026-12-03 20:55, without VAD | 0.3 min | 12017 | 167 | 0.95 | OK |  |  |
| 25 | 60 min |  | 2026-12-03 20:55, without VAD | 0.2 min | 10571 | 177 | 0.95 | OK |  |  |
| 26 | 83 min |  | 2026-12-03 07:03, without VAD | 10.9 min | 15149 | 183 | 0.95 | OK |  |  |
| 27 | 68 min |  | 2026-12-03 07:12, without VAD | 8.9 min | 12382 | 182 | 0.96 | OK |  |  |
| 28 | 73 min |  | 2026-12-03 20:56, without VAD | 0.6 min | 13082 | 180 | 0.95 | OK |  |  |
| 29 | 49 min |  | 2026-12-03 07:28, without VAD | 5.9 min | 8335 | 170 | 0.96 | OK |  |  |
| 30 | 79 min |  | 2026-12-03 20:56, without VAD | 0.3 min | 13866 | 175 | 0.96 | OK |  |  |
| 31 | 65 min |  | 2026-12-03 07:48, without VAD | 8.6 min | 11343 | 176 | 0.95 | OK |  |  |
| 32 | 71 min |  | 2026-12-03 20:56, without VAD | 0.3 min | 12440 | 174 | 0.95 | OK |  |  |
| 33 | 85 min |  | 2026-12-03 20:56, without VAD | 0.3 min | 14743 | 173 | 0.95 | OK |  |  |
| 34 | 75 min |  | 2026-12-03 20:57, without VAD | 0.7 min | 13212 | 175 | 0.95 | OK |  |  |
| 35 | 77 min |  | 2026-12-03 20:58, without VAD | 1.0 min | 13648 | 178 | 0.96 | OK |  |  |
| 36 | 86 min |  | 2026-12-03 20:59, without VAD | 0.3 min | 15542 | 182 | 0.95 | OK |  |  |
| 37 | 89 min |  | 2026-12-03 08:54, without VAD | 13.1 min | 16555 | 185 | 0.96 | OK |  |  |
| 38 | 98 min |  | 2026-12-03 20:59, without VAD | 0.4 min | 17714 | 181 | 0.95 | OK |  |  |
| 39 | 85 min |  | 2026-12-03 20:59, without VAD | 0.5 min | 15583 | 183 | 0.95 | OK |  |  |
| 40 | 90 min |  | 2026-12-03 21:01, without VAD | 1.2 min | 15498 | 173 | 0.95 | OK |  |  |
| 41 | 88 min |  | 2026-12-03 21:01, without VAD | 0.3 min | 14674 | 167 | 0.95 | OK |  |  |
| 42 | 88 min |  | 2026-12-03 09:56, without VAD | 12.2 min | 15255 | 173 | 0.96 | OK |  |  |
| 43 | 81 min |  | 2026-12-03 10:07, without VAD | 11.3 min | 13574 | 167 | 0.95 | OK |  |  |
| 44 | 62 min |  | 2026-12-03 10:16, without VAD | 8.9 min | 11063 | 177 | 0.95 | OK |  |  |
| 45 | 80 min |  | 2026-12-03 21:01, without VAD | 0.3 min | 13852 | 173 | 0.95 | OK |  |  |
| 46 | 82 min |  | 2026-12-03 10:39, without VAD | 11.2 min | 13912 | 170 | 0.96 | OK |  |  |
| 47 | 75 min |  | 2026-12-03 21:06, without VAD | 4.4 min | 12715 | 171 | 0.96 | OK |  |  |
| 48 | 73 min |  | 2026-12-03 21:06, without VAD | 0.3 min | 13462 | 184 | 0.96 | OK |  |  |
| 49 | 62 min |  | not recorded | not recorded | 10364 | 166 | 0.96 | OK |  |  |
| 50 | 69 min |  | 2026-12-03 11:21, without VAD | 10.9 min | 12062 | 174 | 0.96 | OK |  |  |
| 51 | 70 min |  | 2026-12-03 11:32, without VAD | 10.7 min | 12090 | 173 | 0.95 | OK |  |  |
| 52 | 76 min |  | 2026-12-03 11:45, without VAD | 13.2 min | 13714 | 181 | 0.96 | OK |  |  |
| 53 | 72 min |  | 2026-12-03 21:06, without VAD | 0.3 min | 12631 | 175 | 0.95 | OK |  |  |
| 54 | 74 min |  | 2026-12-03 12:09, without VAD | 11.3 min | 12546 | 169 | 0.95 | OK |  |  |
| 55 | 74 min |  | 2026-12-03 21:07, without VAD | 0.5 min | 12021 | 163 | 0.95 | OK |  |  |
| 56 | 85 min |  | 2026-12-03 12:32, without VAD | 12.9 min | 14273 | 168 | 0.96 | OK |  |  |
| 57 | 73 min |  | 2026-12-03 21:07, without VAD | 0.3 min | 12826 | 175 | 0.96 | OK |  |  |
| 58 | 56 min |  | 2026-12-03 12:51, without VAD | 7.8 min | 9873 | 177 | 0.96 | OK |  |  |
| 59 | 76 min |  | 2026-12-03 13:02, without VAD | 10.7 min | 13696 | 180 | 0.96 | OK |  |  |
| 60 | 70 min |  | 2026-12-03 13:12, without VAD | 9.8 min | 12275 | 175 | 0.96 | OK |  |  |
| 61 | 83 min |  | 2026-12-03 21:08, without VAD | 0.3 min | 15555 | 187 | 0.95 | OK |  |  |
| 62 | 76 min |  | 2026-12-03 13:35, without VAD | 11.2 min | 14044 | 186 | 0.96 | OK |  |  |
| 63 | 75 min |  | 2026-12-03 13:46, without VAD | 10.5 min | 13184 | 175 | 0.95 | OK |  |  |
| 64 | 87 min |  | 2026-12-03 21:08, without VAD | 0.3 min | 15224 | 176 | 0.96 | OK |  |  |
| 65 | 80 min |  | 2026-12-03 14:08, without VAD | 11.1 min | 14506 | 181 | 0.95 | OK |  |  |
| 66 | 79 min |  | 2026-12-03 14:19, without VAD | 10.3 min | 14053 | 177 | 0.96 | OK |  |  |
| 67 | 83 min |  | 2026-12-03 14:30, without VAD | 11.0 min | 14935 | 180 | 0.95 | OK |  |  |
| 68 | 73 min |  | 2026-12-03 14:39, without VAD | 9.2 min | 13089 | 180 | 0.96 | OK |  |  |
| 69 | 80 min |  | 2026-12-03 14:50, without VAD | 10.7 min | 13482 | 169 | 0.95 | OK |  |  |
| 70 | 59 min |  | 2026-12-03 21:12, without VAD | 3.4 min | 10615 | 180 | 0.94 | OK |  |  |
| 71 | 67 min |  | 2026-12-03 15:07, without VAD | 8.6 min | 11501 | 171 | 0.96 | OK |  |  |
| 72 | 70 min |  | 2026-12-03 15:17, without VAD | 10.3 min | 12951 | 185 | 0.95 | OK |  |  |
| 73 | 77 min |  | 2026-12-03 15:28, without VAD | 10.7 min | 13863 | 180 | 0.96 | OK |  |  |
| 74 | 66 min |  | 2026-12-03 15:37, without VAD | 9.2 min | 11629 | 175 | 0.96 | OK |  |  |
| 75 | 60 min |  | 2026-12-03 15:46, without VAD | 8.4 min | 10519 | 175 | 0.96 | OK |  |  |
| 76 | 58 min |  | 2026-12-03 15:54, without VAD | 8.2 min | 10218 | 175 | 0.96 | OK |  |  |
| 77 | 73 min |  | 2026-12-03 21:12, without VAD | 0.3 min | 12016 | 164 | 0.95 | OK |  |  |
| 78 | 65 min |  | 2026-12-03 16:12, without VAD | 9.1 min | 11073 | 170 | 0.95 | OK |  |  |
| 79 | 66 min |  | 2026-12-03 16:21, without VAD | 9.4 min | 11391 | 173 | 0.95 | OK |  |  |
| 80 | 78 min |  | 2026-12-03 16:32, without VAD | 10.5 min | 13692 | 177 | 0.96 | OK |  |  |
| 81 | 73 min |  | 2026-12-03 16:41, without VAD | 9.6 min | 13101 | 179 | 0.96 | OK |  |  |
| 82 | 64 min |  | 2026-12-03 16:50, without VAD | 8.5 min | 11029 | 173 | 0.96 | OK |  |  |
| 83 | 85 min |  | 2026-12-03 17:02, without VAD | 11.8 min | 15182 | 178 | 0.96 | OK |  |  |
| 84 | 58 min |  | 2026-12-03 17:10, without VAD | 8.2 min | 10204 | 176 | 0.95 | OK |  |  |
| 85 | 78 min |  | 2026-12-03 21:12, without VAD | 0.3 min | 13424 | 172 | 0.95 | OK |  |  |
| 86 | 74 min |  | 2026-12-03 17:30, without VAD | 9.4 min | 12990 | 175 | 0.95 | OK |  |  |
| 87 | 63 min |  | 2026-12-03 17:38, without VAD | 8.1 min | 11184 | 177 | 0.95 | OK |  |  |
| 88 | 68 min |  | 2026-12-03 17:46, without VAD | 8.5 min | 12045 | 177 | 0.95 | OK |  |  |
| 89 | 77 min |  | 2026-12-03 17:56, without VAD | 10.3 min | 13649 | 178 | 0.95 | OK |  |  |
| 90 | 81 min |  | 2026-12-03 18:07, without VAD | 11.0 min | 14053 | 173 | 0.95 | OK |  |  |
| 91 | 64 min |  | 2026-12-03 18:16, without VAD | 8.2 min | 10661 | 166 | 0.95 | OK |  |  |
| 92 | 73 min |  | 2026-12-03 18:25, without VAD | 9.4 min | 13134 | 180 | 0.95 | OK |  |  |
| 93 | 76 min |  | 2026-12-03 18:35, without VAD | 9.7 min | 12504 | 164 | 0.95 | OK |  |  |
| 94 | 63 min |  | 2026-12-03 18:43, without VAD | 8.4 min | 11250 | 177 | 0.95 | OK |  |  |
| 95 | 75 min |  | 2026-12-03 18:53, without VAD | 10.1 min | 13332 | 178 | 0.95 | OK |  |  |
| 96 | 80 min |  | 2026-12-03 19:03, without VAD | 10.1 min | 13795 | 173 | 0.95 | OK |  |  |
| 97 | 74 min |  | 2026-12-03 19:13, without VAD | 9.2 min | 12757 | 173 | 0.95 | OK |  |  |
| 98 | 75 min |  | 2026-12-03 19:22, without VAD | 9.6 min | 13287 | 176 | 0.95 | OK |  |  |
| 99 | 74 min |  | 2026-12-03 19:31, without VAD | 9.1 min | 12213 | 165 | 0.95 | OK |  |  |
| 100 | 81 min |  | 2026-12-03 19:42, without VAD | 10.8 min | 14125 | 174 | 0.95 | OK |  |  |
| 101 | 107 min |  | 2026-12-03 19:56, without VAD | 13.6 min | 18865 | 176 | 0.96 | OK |  |  |
| 102 | 87 min |  | 2026-12-03 20:06, without VAD | 10.3 min | 14697 | 169 | 0.95 | OK |  |  |
| 103 | 27 min |  | 2026-12-03 20:09, without VAD | 3.2 min | 4443 | 162 | 0.96 | OK |  |  |
| 104 | 78 min |  | 2026-12-03 20:19, without VAD | 9.8 min | 13173 | 170 | 0.95 | OK |  |  |
<!-- TABLE END -->
