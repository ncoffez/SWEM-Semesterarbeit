---
projekt: Matchball
autor: Nicolas Coffez
baseline: V0.3
was dazukommt: Use Cases mit Abläufen · Akzeptanzkriterien · erste Verfolgbarkeit
auftrag:
  - "[[moodle/Moodle/32 VA 3.2 Use Cases und Akzeptanzkriterien|32 VA 3.2 Use Cases und Akzeptanzkriterien]]"
---
**Use-Case:** Daten zur gespielten Partie anzeigen
**Akzeptanzkriterium:** Gegeben ein Spieler hat zuvor schon mindestens eine Partie gespielt, wenn er auf die Partiedetails klickt, dann kann er das Ergebnis, das Datum, den Namen seines Gegners und den Fortschritt seiner ELO-Bewertung sehen. Sobald beide Spieler das Ergebnis melden, aktualisiert das System die ELO-Bewertung beider Spieler. **\[A-006]**

**Use-Case:** Partie abbrechen
**Akzeptanzkriterium:** Gegeben ein Spieler sagt eine Partie ab wenn bereits eine Hallenreservation erfolgt war, dann sendet das System automatisch ein Storno für die Courtreservation ans System des Hallenbetreibers. **\[A-005]**

**Use-Case:** Partie abbrechen
**Akzeptanzkriterium:** Gegeben ein Spieler sagt eine Partie ab wenn er bereits einem Gegenspieler zugewiesen war, dann sendet das System automatisch eine Information an den Gegenspieler. **\[A-005]**

**Use-Case:** Partie abbrechen
**Akzeptanzkriterium:** Gegeben eine bestätigte Partie, wenn ein Spieler nicht teilnehmen kann, dann überträgt das System die Partie einem gleichwertigen Spieler. **\[A-005]**

**Use-Case:** Hallendetails anzeigen
**Akzeptanzkriterium:** Gegeben ein Spieler muss Kontakt zum Hallenbetreiber aufnehmen, wenn er in der App auf eine Partie navigiert, dann ist er in der Lage die Kontaktdaten des Hallenbetreibers ausfindig zu machen. 

**Use-Case:** Anmeldung
**Akzeptanzkriterium:** Gegeben ein Spieler gibt Mailadresse und Passwort ein, wenn er sich anmeldet, dann prüft das System die Zugangsdaten. **\[A-001]**

**Use-Case:** Matching nach ELO-Skala
**Akzeptanzkriterium:** Gegeben eine Partie zwischen zwei Spielern wurde gefunden, wenn beide Spieler mehr als 200 ELO Abstand haben, dann wirft das System einen Fehler und die Partiesuche wird fortgesetzt. **\[A-009]**