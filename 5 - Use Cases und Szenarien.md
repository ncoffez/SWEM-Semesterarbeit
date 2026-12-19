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
| Spieler | Storno einer geplanten Partie      | Navigiere auf Partien > Bevorstehende Partien. Klicke auf eine bevorstehende Partie und wähle im Menü "abbrechen". | Die Partie wird abgebrochen, die Courtreservation wird storniert und der Gegenspieler wird informiert. Das System überträgt die Partie einem gleichwertigen Spieler. |
| Spieler | Partie ist zu Ende gespielt        | Navigiere auf Partien > Laufende Partie. Wähle Partie abschliessen, trage Ergebnis ein und bestätige.              | Das Spielergebnis wird hinterlegt und die ELO-Bewertung der beiden Spieler wird aktualisiert.                                                                                    |
| Spieler | Navigation in der App              | Navigiere auf Hallen, klicke auf Details anzeigen.                                                                 | Zeigt Details zur gewählten Halle an: Öffnungszeiten, Anzahl Courts, Kontaktnummer, allfällige Anleitung, Zutrittscode.                                                           |
| Spieler | Anmeldung                          | Navigiere zur Anmeldung, gib Mailadresse und Passwort ein und bestätige.                                           | Das System prüft die Zugangsdaten des Spielers.                                                                                                                                   |
| Spieler | Partiesuche                        | Wähle einen Timeslot für eine Partie.                                                                              | Bei mehr als 200 ELO Abstand wirft das System einen Fehler und die Partiesuche wird fortgesetzt.                                                                                  |
