---
projekt: Matchball
autor: Nicolas Coffez
baseline: V0.2
was dazukommt: Glossar · Anforderungstabelle mit Kennung, Art und Quelle
auftrag:
  - "[[moodle/Moodle/23 VA 2.3 Glossar, Anforderungen und KI-Review|23 VA 2.3 Glossar, Anforderungen und KI-Review]]"
---
| **Kennung** | Qualitätsanforderung                                                                                      | Schwelle                   | Messmethode                                 | Last                          |
| ----------- | --------------------------------------------------------------------------------------------------------- | -------------------------- | ------------------------------------------- | ----------------------------- |
| A-007       | Eine Buchungsbestätigung wird bei erfolgreicher Courtbuchung erhalten.                                    | 5min nach Platzreservation | Zeitmessung in Backend-Funktion             | 3 gleichzeitige Buchungen     |
| A-008       | Eine Partiesuche wird kurz vor Partiebeginn automatisch storniert, wenn kein Gegenspieler gefunden wurde. | 2h vor Partiebeginn        | Zeitmessung bis zum Ablauf der Partiesuche  | 100 gleichzeitige Partien     |
| A-009       | Ein Spieler wird jeweils nur gegen Gegenspieler ähnlichen Niveaus gematcht.                               | 200 ELO-Punkte Differenz   | Automatische Kontrolle vor Courtreservation | 200 gleichzeitige Kontrollen  |
| A-010       | Ein Spieler kann Sofortnachrichten an seinen Gegner senden.                                                  | 10s                        | Timeout bei Übermittlungsfehler             | 500 gleichzeitige Nachrichten |
