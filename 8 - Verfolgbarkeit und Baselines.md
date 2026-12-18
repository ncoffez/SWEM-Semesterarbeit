---
projekt: Matchball
autor: Nicolas Coffez
baseline: V0.3, V1.0
was dazukommt:
  - Use Cases mit Abläufen · Akzeptanzkriterien · erste Verfolgbarkeit
  - offene Stellen geschlossen oder begründet · Änderungsprotokoll abgeschlossen
auftrag:
  - "[[moodle/Moodle/33 VA 3.3 Reviews, Fertigkriterien und Verfolgbarkeit|33 VA 3.3 Reviews, Fertigkriterien und Verfolgbarkeit]]"
---

| Anforderung | Use Case                             | Akzeptanzkriterium                                                                                                                                                                                                        |
| ----------- | ------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **[A-009]** | Matching nach ELO-Skala              | Gegeben eine Partie zwischen zwei Spielern wurde gefunden, wenn beide Spieler mehr als 200 ELO Abstand haben, dann wirft das System einen Fehler und die Partiesuche wird fortgesetzt.                                     |
| **[A-005]** | Partie abbrechen                     | Gegeben ein Spieler sagt eine Partie ab wenn er bereits einem Gegenspieler zugewiesen war, dann sendet das System automatisch eine Information an den Gegenspieler.                                                       |
| **[A-005]** | Partie abbrechen                     | Gegeben ein Spieler sagt eine Partie ab wenn bereits eine Hallenreservation erfolgt war, dann sendet das System automatisch ein Storno für die Courtreservation ans System des Hallenbetreibers.                          |
| **[A-006]** | Daten zur gespielten Partie anzeigen | Gegeben ein Spieler hat zuvor schon mindestens eine Partie gespielt, wenn er auf die Partiedetails klickt, dann kann er das Ergebnis, das Datum, den Namen seines Gegners und den Fortschritt seiner ELO-Bewertung sehen. |
