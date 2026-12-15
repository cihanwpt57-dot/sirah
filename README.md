# Sira – Transkripte

Prophetenbiografie (Sira) und Gefährten: automatisch erzeugte Transkripte (überwiegend Whisper large-v3) von Unterrichtsreihen.
Übernommen am 11.12.2026 aus einer Proton-Drive-Sammlung („Sirah und Hadith Commentary – Transkripte“), ergänzt am 15.12.2026 („YouTube Transcripts“).

| Reihe | Lehrer | Sprache | Lektionen | Hauptfassung | Playlist |
|---|---|---|---|---|---|
| Fiqh as-Sīra an-Nabawiyya | Shaykh Muḥammad Saʿīd Ramaḍān al-Būṭī | Arabisch | 70 | `transcripts/Fiqh as-Sira/Shaykh Muhammad Sa'id Ramadan al-Buti/Whisper/` | https://www.youtube.com/playlist?list=PL01kYZIehH-qxUD5MiDAZUzOTsNKYE9zN |
| Seerah of Prophet Muhammad (Yasir Qadhi) | Shaykh Yasir Qadhi | Englisch | 100 | `transcripts/Seerah of Prophet Muhammad/Shaykh Yasir Qadhi/Merged/` | https://www.youtube.com/playlist?list=PLAEA99D24CA2F9A8F |
| Sirat Ibn Hisham (Tahdhib), Arabic lessons | Shaykh Muhammad Mujir al-Khatib | Arabisch | 30 | `transcripts/Sirat Ibn Hisham/Shaykh Muhammad Mujir al-Khatib/Whisper/` | https://www.youtube.com/playlist?list=PLnOjMvsZhJLiyRllB-azvv-H2XgJ-oXgZ |
| Sīrat al-Ḥabīb | Shaykh Saʿīd al-Kamalī | Arabisch | 102 | `transcripts/Sirat al-Habib/Shaykh Sa'id al-Kamali/Whisper/` | https://www.youtube.com/playlist?list=PLFkuO76ICjPkxCbn7PrDvMpio4oHlT2om |
| Stories of the Prophets (Mufti Menk) | Mufti Ismail Menk | Englisch | 29 | `transcripts/Stories of the Prophets/Mufti Ismail Menk/Whisper/` | https://www.youtube.com/playlist?list=PL9821CA747E7E0674 |
| The Firsts: The Forerunners of Islam | Shaykh Omar Suleiman | Englisch | 204 | `transcripts/The Firsts/Shaykh Omar Suleiman/Whisper/` | https://www.youtube.com/playlist?list=PLQ02IYL5pmhHFl7j6wPcFTZmlQvRhsejp |
| The Prophetic Life in Focus | Shaykh Abdul-Rahim Reasat | Englisch | 113 | `transcripts/The Prophetic Life in Focus/Shaykh Abdul-Rahim Reasat/Whisper/` | https://www.youtube.com/playlist?list=PL4mTEQpP9b5FZBYknZnhvX2_RYXQjahdS |

## Aufbau

- `transcripts/<Werk>/<Lehrer>/<Fassung>/<NNN> - <Thema> [Video-ID].md` – eine Lektion pro Datei, jeder Absatz beginnt mit `[mm:ss]`.
- Fassungen: `Whisper` (Whisper large-v3), `Merged` (aus mehreren Quellen korrigiert; wo vorhanden die beste Fassung),
  `Jais-ASR`, `Gemini`, `Qwen` (Vergleichstranskripte), `Arqadhi` (redigierte Mitschriften von Freiwilligen).
- `overview.json` (Angaben zur Reihe, Themen je Lektion), `renames.json` (falls vorhanden: Original-YouTube-Titel mit
  Video-ID in `[…]`), `Processing Log.md`, `<Fassung>/Raw Data/` (Rohdaten).

## Hinweise zu den Reihen

### Fiqh as-Sīra an-Nabawiyya – Shaykh Muḥammad Saʿīd Ramaḍān al-Būṭī

Arabic lesson series (channel الإمام الشهيد البوطي): Imam Muḥammad Saʿīd Ramaḍān al-Būṭī on his book Fiqh as-Sīra an-Nabawiyya. 70 recordings, about 58 hours: 2 introductions, lessons 1-68 (to the caliphate of 'Ali).

- Lesson number = position in the playlist; positions 1-2 are the two introductions, so the teacher's lesson numbers are position minus 2.
- Whisper large-v3, without VAD and without hotwords, language ar. Unreviewed machine output.
- Topics (2026-12-02) are suggestions taken from the Whisper transcripts by scripts/lesson_topics.py (DeepSeek on OpenRouter), not checked by listening. File names are the YouTube part titles without the series name (full titles kept in renames.json).
- Lesson numbers follow the playlist: 25 is the channel's part 24 and 26 its part 23 (the playlist has them in this order).

### Seerah of Prophet Muhammad (Yasir Qadhi) – Shaykh Yasir Qadhi

English lecture series: Shaykh Yasir Qadhi on the life of the Prophet ﷺ, from his specialties and pre-Islamic Arabia to his death and the election of Abu Bakr (2011-2015). 104 recordings, about 128 hours.

- The teacher follows no madhhab and is not an authority in fiqh (Talip, 2026-11-29): never cite him for the position of the Shafi'i school or of any school; cite him only for what he said about the sirah.
- Lesson number = position in the YouTube playlist (104 videos, downloaded 2026-11-29).
- Source Arqadhi: edited transcripts by volunteers (Br. Safwan Khan and others, revised 2021-2024) taken over from arqadhi.blogspot.com on 2026-11-29 (scripts/arqadhi_blog.py). Not verbatim: content and order follow the lecture, but repetitions and digressions are left out, about half of the spoken words remain. No timestamps: cite lesson and section heading.
- Arqadhi has lessons 1-44 and 46-101. Lesson 45 (summary of the Makkan period) has no text on the blog, lessons 102-104 (the Prophet's mosque and grave, Abu Bakr's khilafah) are not on it.
- Whisper (2026-12-02/03) with language auto: in 37 lessons passages where English speech had been written as an Arabic or Urdu translation were transcribed again as English (107 passages found, those in lessons 16 and 63 rejected; list in Raw Data *.repair.json). Short Arabic quotations in those passages can be translated or transliterated. Shorter passages of this kind may remain.
- Topics are the YouTube titles. Merged (100 lessons): Whisper with names, terms and Arabic quotations corrected from Arqadhi; judged from the text, not by listening.

### Sirat Ibn Hisham (Tahdhib), Arabic lessons – Shaykh Muhammad Mujir al-Khatib

Readings (with explanation) of Ibn Hisham's Sira by Shaykh Muhammad Mujir al-Khatib al-Hasani at Siyer Akademi, Istanbul, in Arabic; the video descriptions give the pages of the Siyer Yayınları edition. 29 lessons and an ijazah ceremony, about 33.8 h.

- Playlist of Siyer Akademi; the same 30 videos are in the playlist 'تهذيب سيرة ابن هشام' on the teacher's own channel. His separate 14-part series 'مختصر سيرة النبي لابن هشام' is not included.
- Lesson numbers are playlist positions; no. 30 is the ijazah ceremony. Topics are the video titles (2026-12-12); the page ranges per timestamp are in the YouTube descriptions.
- No. 30 (ijazah ceremony) is partly in Turkish. Whisper ran with language ar, so the Turkish passages appear as an Arabic rendering (a translation by the model), not as what was said; validate.py reports 250 non-Arabic words. Lessons 1-29 are Arabic lessons and read normally (2026-12-13).

### Sīrat al-Ḥabīb – Shaykh Saʿīd al-Kamalī

Arabic series: Shaykh Saʿīd al-Kamalī on the life of the Prophet ﷺ. 102 recordings, about 27 hours: episodes 1-93 (93 = death of the Prophet) and 94-102 short extra clips (1-15 min) from the same channel.

- Lesson number = position in the playlist.
- Shaykh Sa'id al-Kamali is Maliki: no Shafi'i fiqh authority.
- Whisper large-v3, without VAD and without hotwords, language ar. Unreviewed machine output.
- File names and topics are the teacher's own YouTube titles (series name, number and teacher's name removed); the first Whisper run was good for all 102 recordings.

### Stories of the Prophets (Mufti Menk) – Mufti Ismail Menk

English lecture series from Ramadan 2011: Mufti Ismail Menk on the lives of the prophets, from Adam to 'Isa. 29 recordings, about 25 hours.

- Lesson number = position in the YouTube playlist (29 videos, channel Mufti Menk).
- Whisper (2026-12-03/04) with language auto: Whisper had written much English speech as an invented Urdu or Arabic translation; 498 passages in all 29 lessons (about 6.5 h) were transcribed again as English (list in Raw Data *.repair.json). Qur'an verses he recites can come out transliterated or translated in those passages.
- Topics are the YouTube titles, cleaned up.

### The Firsts: The Forerunners of Islam – Shaykh Omar Suleiman

English lecture series (Yaqeen Institute): biographies of the Companions of the Prophet, one or more episodes per Companion. 204 recordings, about 152 hours.

- Lesson number = position in the playlist. The playlist is not in episode order (position 1 is Abdullah ibn Unays, Khadijah is 16, Abu Bakr 21-23).
- Biographical lectures, no fiqh authority.
- Topics are the YouTube episode titles, shortened (honorifics, series and speaker name removed).

### The Prophetic Life in Focus – Shaykh Abdul-Rahim Reasat

SeekersGuidance course on the life of the Prophet (sira), in English with Arabic quotations: from pre-Islamic Arabia to his burial, his life in the barzakh and on the Day of Judgement. 113 lessons, about 120 hours.

- Lesson number = position in the playlist = the course's own lesson number (1-113). Added by Talip 2026-12-09.
- Shaykh Abdul-Rahim Reasat is a Hanafi scholar; fiqh remarks in these lessons are not Shafi'i positions.
- Whisper large-v3, without VAD and without hotwords. Unreviewed machine output.
