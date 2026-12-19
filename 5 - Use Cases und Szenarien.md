---
projekt: Matchball
autor: Nicolas Coffez
baseline: V0.3
was dazukommt: Use Cases mit Abläufen · Akzeptanzkriterien · erste Verfolgbarkeit
auftrag:
  - "[[moodle/Moodle/32 VA 3.2 Use Cases und Akzeptanzkriterien|32 VA 3.2 Use Cases und Akzeptanzkriterien]]"
---

## 5.1 Use-Case-Diagramm

```mermaid
flowchart TB
    Spieler((Spieler))
    subgraph Matchball
        A([Anmeldung])
        B([Partie suchen])
        C([Partie abbrechen])
        D([Ergebnis melden])
        E([Partiedetails anzeigen])
        F([Hallendetails anzeigen])
    end
    Spieler --> A
    Spieler --> B
    Spieler --> C
    Spieler --> D
    Spieler --> E
    Spieler --> F
```

| Akteur  | Auslöser                           | Normalablauf in Schritten                                                                                          | Ergebnis                                                                                                                                                                          |
| ------- | ---------------------------------- | ------------------------------------------------------------------------------------------------------------------ | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Spieler | Klick auf Partie aus Spielhistorie | Navigiere in der App auf Profil > Spielhistorie, klicke auf eine Partie und zeige Details an.                      | Daten zur gespielten Partie werden angezeigt: Gegner, Ergebnis, Datum, ELO-Entwicklung.                                                                                           |
| Spieler | Storno einer geplanten Partie      | Navigiere auf Partien > Bevorstehende Partien. Klicke auf eine bevorstehende Partie und wähle im Menü "abbrechen". | Die Partie wird abgebrochen, die Courtreservation wird storniert und der Gegenspieler wird informiert. Das System überträgt die Partie einem gleichwertigen Spieler. |
| Spieler | Partie ist zu Ende gespielt        | Navigiere auf Partien > Laufende Partie. Wähle Partie abschliessen, trage Ergebnis ein und bestätige.              | Das Spielergebnis wird hinterlegt und die ELO-Bewertung der beiden Spieler wird aktualisiert.                                                                                    |
| Spieler | Navigation in der App              | Navigiere auf Hallen, klicke auf Details anzeigen.                                                                 | Zeigt Details zur gewählten Halle an: Öffnungszeiten, Anzahl Courts, Kontaktnummer, allfällige Anleitung, Zutrittscode.                                                           |
| Spieler | Anmeldung                          | Navigiere zur Anmeldung, gib Mailadresse und Passwort ein und bestätige.                                           | Das System prüft die Zugangsdaten des Spielers.                                                                                                                                   |
| Spieler | Partiesuche                        | Wähle einen Timeslot für eine Partie.                                                                              | Bei mehr als 200 ELO Abstand wirft das System einen Fehler und die Partiesuche wird fortgesetzt.                                                                                  |

**Slice Anmeldung.** Fehlerablauf. Der Spieler gibt Mailadresse und Passwort ein. Das System prüft die Zugangsdaten. Stimmen sie nicht, weist das System die Anmeldung ab. Das Profil wird nicht geladen.

**Slice Partiesuche.** Fehlerablauf. Zwei Spieler wählen denselben Timeslot. Liegt der ELO-Abstand bei höchstens 200 Punkten, sendet das System die Buchung des Courts an den Hallenbetreiber. Liegt der Abstand darüber, wirft das System einen Fehler und setzt die Partiesuche fort. Eine Buchung geht nicht raus.

**Ergebnis melden, Alternativablauf.** Beide Spieler tragen das Ergebnis ein. Stimmen die Meldungen überein, hinterlegt das System das Ergebnis und aktualisiert die ELO-Bewertung. Weichen die Meldungen ab, prüft das System den Spielstand nicht. Beide erhalten die Bewertung, als hätten sie die Partie gewonnen.
