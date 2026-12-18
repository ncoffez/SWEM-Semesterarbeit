---
projekt: Matchball
autor: Nicolas Coffez
baseline: V0.3
was dazukommt: Use Cases mit Abläufen · Akzeptanzkriterien · erste Verfolgbarkeit
auftrag:
  - "[[moodle/Moodle/32 VA 3.2 Use Cases und Akzeptanzkriterien|32 VA 3.2 Use Cases und Akzeptanzkriterien]]"
---

| Akteur  | Auslöser                           | Normalablauf in Schritten                                                                                          | Ergebnis                                                                                                                                                                          |
| ------- | ---------------------------------- | ------------------------------------------------------------------------------------------------------------------ | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Spieler | Klick auf Partie aus Spielhistorie | Navigiere in der App auf Profil > Spielhistorie, klicke auf eine Partie und zeige Details an.                      | Daten zur gespielten Partie werden angezeigt: Gegner, Ergebnis, Datum, ELO-Entwicklung.                                                                                           |
| Spieler | Storno einer geplanten Partie      | Navigiere auf Partien > Bevorstehende Partien. Klicke auf eine bevorstehende Partie und wähle im Menü "abbrechen". | Die Partie wird abgebrochen, die Courtreservation wird storniert und der Gegenspieler wird informiert. Alternativ kann ein neuer Gegenspieler für diesen Timeslot gesucht werden. |
| Spieler | Partie ist zu Ende gespielt        | Navigiere auf Partien > Laufende Partie. Wähle Partie abschliessen, trage Ergebnis ein und bestätige.              | Das Spielergebnis wird hinterlegt und die ELO-Bewertung der beiden Spieler wird aktualisiert.                                                                                    |
| Spieler | Navigation in der App              | Navigiere auf Hallen, klicke auf Details anzeigen.                                                                 | Zeigt Details zur gewählten Halle an: Öffnungszeiten, Anzahl Courts, Kontaktnummer, allfällige Anleitung, Zutrittscode.                                                           |
