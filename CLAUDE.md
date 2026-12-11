# Hinweise für Claude

Dieses Repo enthält Transkripte von Unterrichtsreihen (Prophetenbiografie (Sira) und Gefährten). Der Nutzer fragt meist auf Deutsch.
Übersicht aller Reihen mit Hauptfassung: `README.md`.

## Wo suchen

- Pro Reihe die **Hauptfassung** laut README verwenden (`Merged`, sonst `Whisper`). Andere Fassungen nur zum Abgleich
  unklarer Stellen. Fehlt eine Lektion in `Merged` (z. B. Yasir Qadhi 101–104), die `Whisper`-Fassung nehmen.
- Dateinamen enthalten Nummer und Thema der Lektion; die Lektionsnummer ist meist die Playlist-Position (Abweichungen
  stehen in `overview.json` → `notes` und im README).
- Arabisch ohne Vokalzeichen suchen; Hamza und Ta marbuta variieren (أ/ا, ة/ه). Englische Namen in mehreren
  Schreibweisen probieren.

## Wie antworten

- In der Sprache der Frage antworten (meist Deutsch); Zitate wörtlich aus dem Transkript übernehmen und übersetzen.
- Zu jeder Aussage Reihe, Lehrer, Lektion (Nummer und Thema) und Zeitstempel nennen. Link ins Video: Video-ID aus
  `renames.json` der Reihe holen (steht in `[…]` im Originalnamen mit derselben Nummer) und
  `https://www.youtube.com/watch?v=ID&t=<Sekunden>s` bilden. Reihen ohne Playlist haben keine Links.
- Die Rechtsschule des Lehrers beachten (steht in den Hinweisen, z. B. al-Kamali Maliki, Hatem al-Haj Hanbali,
  Faraz Rabbani und Reasat Hanafi, Yasir Qadhi ohne Madhhab-Autorität). Keine eigenen Fatwas ableiten.
- Die Transkripte sind maschinell erzeugt und ungeprüft; erkennbare Hörfehler still richtig deuten, bei Unklarheit
  darauf hinweisen. Nichts erfinden.
