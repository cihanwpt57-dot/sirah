# Processing Log: Sīrat al-Ḥabīb

Notes on how this series was processed. `protokoll.py` generates the table; the text around it is written by hand.

## Setup

## Timeline
- 2026-12-03 02:47 (local): Whisper on the local GTX 1070 Ti (large-v3, no VAD): lessons 1-102.
- 2026-12-03 07:38 (local): validated: 102 OK, 0 flagged, no second run needed. Renamed to the teacher's YouTube titles; topics taken from the titles (OpenRouter credit empty, so no topic model was used).

## Problems and Findings

## Per Lesson

<!-- TABLE START -->
**Generated from the files (do not edit; the sections above are written by hand):**

- Whisper on **local** (int8_float32): 102 lessons, 2026-12-02 to 2026-12-03, mean runtime 4.4 min
- Model large-v3; language setting ar; without VAD; hotwords per lesson 0 to 0
- `Whisper`: 102 transcripts in the text folder, 102 raw data files in OneDrive (`Transcripts\Whisper\Raw Data`)

| No. | Audio | ElevenLabs | Whisper run | Runtime | Words | Words/min | Confidence | Check | Combined | English |
|---|---|---|---|---|---|---|---|---|---|---|
| 1 | 18 min |  | 2026-12-02 19:18, without VAD | 2.9 min | 2041 | 111 | 0.98 | OK |  |  |
| 2 | 20 min |  | 2026-12-02 19:21, without VAD | 3.3 min | 2224 | 112 | 0.98 | OK |  |  |
| 3 | 15 min |  | 2026-12-02 19:24, without VAD | 2.4 min | 1754 | 118 | 0.98 | OK |  |  |
| 4 | 18 min |  | 2026-12-02 19:28, without VAD | 4.5 min | 2169 | 123 | 0.98 | OK |  |  |
| 5 | 20 min |  | 2026-12-02 19:34, without VAD | 5.9 min | 2343 | 116 | 0.98 | OK |  |  |
| 6 | 21 min |  | 2026-12-02 19:38, without VAD | 4.2 min | 2387 | 116 | 0.98 | OK |  |  |
| 7 | 19 min |  | 2026-12-02 19:44, without VAD | 5.9 min | 2495 | 129 | 0.98 | OK |  |  |
| 8 | 19 min |  | 2026-12-02 19:49, without VAD | 4.9 min | 2390 | 125 | 0.98 | OK |  |  |
| 9 | 18 min |  | 2026-12-02 19:54, without VAD | 4.6 min | 2172 | 120 | 0.98 | OK |  |  |
| 10 | 19 min |  | 2026-12-02 19:57, without VAD | 3.5 min | 2146 | 112 | 0.98 | OK |  |  |
| 11 | 15 min |  | 2026-12-02 20:00, without VAD | 3.1 min | 1784 | 117 | 0.98 | OK |  |  |
| 12 | 14 min |  | 2026-12-02 20:03, without VAD | 2.6 min | 1713 | 122 | 0.98 | OK |  |  |
| 13 | 16 min |  | 2026-12-02 20:05, without VAD | 2.6 min | 1807 | 116 | 0.98 | OK |  |  |
| 14 | 18 min |  | 2026-12-02 20:08, without VAD | 2.9 min | 2131 | 118 | 0.98 | OK |  |  |
| 15 | 17 min |  | 2026-12-02 20:13, without VAD | 4.6 min | 2207 | 129 | 0.98 | OK |  |  |
| 16 | 19 min |  | 2026-12-02 20:19, without VAD | 6.5 min | 2382 | 126 | 0.98 | OK |  |  |
| 17 | 22 min |  | 2026-12-02 20:24, without VAD | 4.9 min | 2732 | 122 | 0.98 | OK |  |  |
| 18 | 14 min |  | 2026-12-02 20:29, without VAD | 4.3 min | 1814 | 127 | 0.98 | OK |  |  |
| 19 | 16 min |  | 2026-12-02 20:32, without VAD | 3.3 min | 1905 | 119 | 0.98 | OK |  |  |
| 20 | 17 min |  | 2026-12-02 20:36, without VAD | 4.0 min | 1979 | 119 | 0.97 | OK |  |  |
| 21 | 17 min |  | 2026-12-02 20:39, without VAD | 3.1 min | 1962 | 118 | 0.98 | OK |  |  |
| 22 | 18 min |  | 2026-12-02 20:43, without VAD | 4.5 min | 2255 | 126 | 0.97 | OK |  |  |
| 23 | 17 min |  | 2026-12-02 20:50, without VAD | 6.7 min | 2147 | 125 | 0.98 | OK |  |  |
| 24 | 18 min |  | 2026-12-02 20:59, without VAD | 9.2 min | 2398 | 135 | 0.98 | OK |  |  |
| 25 | 16 min |  | 2026-12-02 21:05, without VAD | 5.7 min | 2067 | 128 | 0.98 | OK |  |  |
| 26 | 17 min |  | 2026-12-02 21:10, without VAD | 5.0 min | 2100 | 126 | 0.98 | OK |  |  |
| 27 | 18 min |  | 2026-12-02 21:14, without VAD | 3.6 min | 2030 | 116 | 0.97 | OK |  |  |
| 28 | 18 min |  | 2026-12-02 21:19, without VAD | 5.4 min | 2152 | 122 | 0.97 | OK |  |  |
| 29 | 18 min |  | 2026-12-02 21:24, without VAD | 4.8 min | 2238 | 127 | 0.98 | OK |  |  |
| 30 | 17 min |  | 2026-12-02 21:29, without VAD | 4.9 min | 2108 | 126 | 0.98 | OK |  |  |
| 31 | 17 min |  | 2026-12-02 21:33, without VAD | 4.5 min | 1960 | 115 | 0.97 | OK |  |  |
| 32 | 17 min |  | 2026-12-02 21:40, without VAD | 6.3 min | 2162 | 127 | 0.98 | OK |  |  |
| 33 | 18 min |  | 2026-12-02 21:44, without VAD | 4.2 min | 2183 | 121 | 0.98 | OK |  |  |
| 34 | 17 min |  | 2026-12-02 21:48, without VAD | 3.8 min | 2039 | 118 | 0.98 | OK |  |  |
| 35 | 18 min |  | 2026-12-02 21:53, without VAD | 5.6 min | 2264 | 129 | 0.98 | OK |  |  |
| 36 | 18 min |  | 2026-12-02 21:58, without VAD | 4.5 min | 2313 | 126 | 0.98 | OK |  |  |
| 37 | 17 min |  | 2026-12-02 22:01, without VAD | 2.8 min | 1896 | 114 | 0.97 | OK |  |  |
| 38 | 17 min |  | 2026-12-02 22:05, without VAD | 4.3 min | 2197 | 126 | 0.98 | OK |  |  |
| 39 | 19 min |  | 2026-12-02 22:08, without VAD | 3.5 min | 2196 | 115 | 0.98 | OK |  |  |
| 40 | 17 min |  | 2026-12-02 22:12, without VAD | 3.8 min | 2104 | 121 | 0.98 | OK |  |  |
| 41 | 18 min |  | 2026-12-02 22:20, without VAD | 7.8 min | 2332 | 126 | 0.98 | OK |  |  |
| 42 | 16 min |  | 2026-12-02 22:24, without VAD | 4.4 min | 1976 | 122 | 0.97 | OK |  |  |
| 43 | 20 min |  | 2026-12-02 22:29, without VAD | 4.4 min | 2347 | 120 | 0.97 | OK |  |  |
| 44 | 16 min |  | 2026-12-02 22:32, without VAD | 3.8 min | 2031 | 128 | 0.98 | OK |  |  |
| 45 | 18 min |  | 2026-12-02 22:39, without VAD | 6.4 min | 2178 | 123 | 0.98 | OK |  |  |
| 46 | 15 min |  | 2026-12-02 22:43, without VAD | 3.8 min | 1944 | 126 | 0.98 | OK |  |  |
| 47 | 16 min |  | 2026-12-02 22:47, without VAD | 4.2 min | 1945 | 124 | 0.98 | OK |  |  |
| 48 | 17 min |  | 2026-12-02 22:52, without VAD | 4.9 min | 2124 | 126 | 0.98 | OK |  |  |
| 49 | 14 min |  | 2026-12-02 22:57, without VAD | 5.2 min | 1865 | 130 | 0.98 | OK |  |  |
| 50 | 16 min |  | 2026-12-02 23:00, without VAD | 3.5 min | 2046 | 127 | 0.98 | OK |  |  |
| 51 | 16 min |  | 2026-12-02 23:05, without VAD | 4.4 min | 2004 | 122 | 0.98 | OK |  |  |
| 52 | 18 min |  | 2026-12-02 23:10, without VAD | 4.9 min | 2210 | 122 | 0.98 | OK |  |  |
| 53 | 15 min |  | 2026-12-02 23:16, without VAD | 6.4 min | 2059 | 134 | 0.98 | OK |  |  |
| 54 | 17 min |  | 2026-12-02 23:22, without VAD | 6.1 min | 2112 | 128 | 0.98 | OK |  |  |
| 55 | 18 min |  | 2026-12-02 23:27, without VAD | 4.6 min | 2162 | 123 | 0.98 | OK |  |  |
| 56 | 19 min |  | 2026-12-02 23:31, without VAD | 4.3 min | 2220 | 119 | 0.98 | OK |  |  |
| 57 | 18 min |  | 2026-12-02 23:35, without VAD | 4.3 min | 2227 | 126 | 0.98 | OK |  |  |
| 58 | 18 min |  | 2026-12-02 23:39, without VAD | 3.7 min | 2183 | 120 | 0.98 | OK |  |  |
| 59 | 17 min |  | 2026-12-02 23:45, without VAD | 5.6 min | 2133 | 129 | 0.98 | OK |  |  |
| 60 | 16 min |  | 2026-12-02 23:51, without VAD | 6.2 min | 2039 | 131 | 0.98 | OK |  |  |
| 61 | 16 min |  | 2026-12-02 23:58, without VAD | 7.4 min | 2190 | 134 | 0.98 | OK |  |  |
| 62 | 15 min |  | 2026-12-03 00:02, without VAD | 3.9 min | 1964 | 130 | 0.98 | OK |  |  |
| 63 | 16 min |  | 2026-12-03 00:07, without VAD | 5.0 min | 2026 | 124 | 0.97 | OK |  |  |
| 64 | 16 min |  | 2026-12-03 00:12, without VAD | 4.7 min | 2046 | 129 | 0.98 | OK |  |  |
| 65 | 15 min |  | 2026-12-03 00:17, without VAD | 4.8 min | 1840 | 122 | 0.98 | OK |  |  |
| 66 | 15 min |  | 2026-12-03 00:22, without VAD | 5.2 min | 1945 | 127 | 0.98 | OK |  |  |
| 67 | 15 min |  | 2026-12-03 00:26, without VAD | 4.1 min | 1841 | 122 | 0.98 | OK |  |  |
| 68 | 15 min |  | 2026-12-03 00:30, without VAD | 4.0 min | 1810 | 120 | 0.98 | OK |  |  |
| 69 | 15 min |  | 2026-12-03 00:34, without VAD | 3.5 min | 1845 | 122 | 0.98 | OK |  |  |
| 70 | 15 min |  | 2026-12-03 00:37, without VAD | 3.1 min | 1854 | 122 | 0.98 | OK |  |  |
| 71 | 16 min |  | 2026-12-03 00:44, without VAD | 7.4 min | 2088 | 128 | 0.98 | OK |  |  |
| 72 | 16 min |  | 2026-12-03 00:48, without VAD | 3.9 min | 2030 | 127 | 0.98 | OK |  |  |
| 73 | 18 min |  | 2026-12-03 00:51, without VAD | 3.2 min | 2099 | 119 | 0.97 | OK |  |  |
| 74 | 19 min |  | 2026-12-03 00:56, without VAD | 4.7 min | 2273 | 121 | 0.97 | OK |  |  |
| 75 | 16 min |  | 2026-12-03 01:02, without VAD | 6.2 min | 1971 | 124 | 0.97 | OK |  |  |
| 76 | 17 min |  | 2026-12-03 01:07, without VAD | 4.6 min | 2019 | 117 | 0.98 | OK |  |  |
| 77 | 16 min |  | 2026-12-03 01:12, without VAD | 4.9 min | 1970 | 123 | 0.98 | OK |  |  |
| 78 | 16 min |  | 2026-12-03 01:17, without VAD | 5.7 min | 2005 | 128 | 0.97 | OK |  |  |
| 79 | 16 min |  | 2026-12-03 01:23, without VAD | 5.3 min | 2071 | 126 | 0.97 | OK |  |  |
| 80 | 16 min |  | 2026-12-03 01:26, without VAD | 3.8 min | 1954 | 121 | 0.98 | OK |  |  |
| 81 | 17 min |  | 2026-12-03 01:31, without VAD | 4.7 min | 2085 | 126 | 0.98 | OK |  |  |
| 82 | 17 min |  | 2026-12-03 01:36, without VAD | 4.7 min | 2151 | 129 | 0.97 | OK |  |  |
| 83 | 17 min |  | 2026-12-03 01:42, without VAD | 6.6 min | 2095 | 126 | 0.98 | OK |  |  |
| 84 | 15 min |  | 2026-12-03 01:48, without VAD | 5.4 min | 1958 | 130 | 0.98 | OK |  |  |
| 85 | 17 min |  | 2026-12-03 01:51, without VAD | 3.5 min | 2100 | 124 | 0.97 | OK |  |  |
| 86 | 15 min |  | 2026-12-03 01:55, without VAD | 3.9 min | 1841 | 121 | 0.98 | OK |  |  |
| 87 | 15 min |  | 2026-12-03 02:02, without VAD | 6.5 min | 1918 | 127 | 0.98 | OK |  |  |
| 88 | 17 min |  | 2026-12-03 02:05, without VAD | 3.7 min | 2053 | 124 | 0.98 | OK |  |  |
| 89 | 16 min |  | 2026-12-03 02:10, without VAD | 4.6 min | 2037 | 127 | 0.98 | OK |  |  |
| 90 | 15 min |  | 2026-12-03 02:15, without VAD | 4.9 min | 1857 | 128 | 0.98 | OK |  |  |
| 91 | 15 min |  | 2026-12-03 02:20, without VAD | 4.8 min | 1973 | 129 | 0.98 | OK |  |  |
| 92 | 16 min |  | 2026-12-03 02:26, without VAD | 6.3 min | 2008 | 127 | 0.98 | OK |  |  |
| 93 | 15 min |  | 2026-12-03 02:32, without VAD | 6.5 min | 1852 | 123 | 0.99 | OK |  |  |
| 94 | 1 min |  | 2026-12-03 02:32, without VAD | 0.1 min | 88 | 126 | 0.98 | OK |  |  |
| 95 | 5 min |  | 2026-12-03 02:34, without VAD | 1.0 min | 450 | 95 | 0.95 | OK |  |  |
| 96 | 6 min |  | 2026-12-03 02:34, without VAD | 0.8 min | 561 | 97 | 0.94 | OK |  |  |
| 97 | 1 min |  | 2026-12-03 02:34, without VAD | 0.1 min | 92 | 93 | 0.97 | OK |  |  |
| 98 | 14 min |  | 2026-12-03 02:37, without VAD | 3.0 min | 1489 | 103 | 0.96 | OK |  |  |
| 99 | 9 min |  | 2026-12-03 02:40, without VAD | 2.4 min | 867 | 99 | 0.97 | OK |  |  |
| 100 | 5 min |  | 2026-12-03 02:42, without VAD | 1.7 min | 485 | 107 | 0.96 | OK |  |  |
| 101 | 14 min |  | 2026-12-03 02:45, without VAD | 3.4 min | 1566 | 110 | 0.96 | OK |  |  |
| 102 | 8 min |  | 2026-12-03 02:47, without VAD | 1.6 min | 825 | 103 | 0.95 | OK |  |  |
<!-- TABLE END -->
