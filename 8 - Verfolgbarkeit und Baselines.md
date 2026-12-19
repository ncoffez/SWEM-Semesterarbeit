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
## 8.1 Verfolgbarkeit

| Anforderung | Use Case                             | Akzeptanzkriterium                                                                                                                                                                                                        |
| ----------- | ------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **[A-009]** | Matching nach ELO-Skala              | Gegeben eine Partie zwischen zwei Spielern wurde gefunden, wenn beide Spieler mehr als 200 ELO Abstand haben, dann wirft das System einen Fehler und die Partiesuche wird fortgesetzt.                                    |
| **[A-005]** | Partie abbrechen                     | Gegeben ein Spieler sagt eine Partie ab wenn er bereits einem Gegenspieler zugewiesen war, dann sendet das System automatisch eine Information an den Gegenspieler.                                                       |
| **[A-005]** | Partie abbrechen                     | Gegeben ein Spieler sagt eine Partie ab wenn bereits eine Hallenreservation erfolgt war, dann sendet das System automatisch ein Storno für die Courtreservation ans System des Hallenbetreibers.                          |
| **[A-006]** | Daten zur gespielten Partie anzeigen | Gegeben ein Spieler hat zuvor schon mindestens eine Partie gespielt, wenn er auf die Partiedetails klickt, dann kann er das Ergebnis, das Datum, den Namen seines Gegners und den Fortschritt seiner ELO-Bewertung sehen. Sobald beide Spieler das Ergebnis melden, aktualisiert das System die ELO-Bewertung beider Spieler. |
| **[A-001]** | Anmeldung                            | Gegeben ein Spieler gibt Mailadresse und Passwort ein, wenn er sich anmeldet, dann prüft das System die Zugangsdaten.                                                                                                    |
| **[A-005]** | Partie abbrechen                     | Gegeben eine bestätigte Partie, wenn ein Spieler nicht teilnehmen kann, dann überträgt das System die Partie einem gleichwertigen Spieler.                                                                               |
| **[A-002]** | Partiesuche                          | Gegeben zwei Spieler sagen derselben Partie zu, wenn beide zugesagt haben, dann sendet das System eine Buchung des Courts an das System des Hallenbetreibers.                                                           |
| **[A-003]** | Partiesuche                          | Gegeben die Buchung ist abgesendet, wenn der Status im System des Hallenbetreibers wechselt, dann zeigt das System beiden Spielern denselben Status.                                                                    |
| **[A-004]** | Partiesuche                          | Gegeben eine Buchungsbestätigung kommt aus dem System des Hallenbetreibers an, wenn das System sie erhält, dann zeigt es die Partie beiden Spielern als bestätigt an.                                                   |
## 8.2 Testideen

| Akzeptanzkriterium                                          | Testidee                                                                                                                                                                       | Teststufe        |
| ----------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ---------------- |
| Partiesuche, ELO-Differenz höchstens 200                    | Zwei Spieler mit Differenz 201 wählen denselben Timeslot. Das System wirft einen Fehler und die Partiesuche wird fortgesetzt.                                                  | Systemtest       |
| Partieabbruch                                               | Ein Spieler sagt eine vereinbarte Partie 24h vor Partieantritt ab. Der Gegenspieler wird automatisch darüber informiert.                                                       | Systemtest       |
| Partieabbruch                                               | Ein Spieler sagt eine vereinbarte Partie 24h vor Partieantritt ab. Die gebuchte Hallenreservation wird automatisch storniert.                                                  | Integrationstest |
| Übertragung an gleichwertigen Spieler                       | Ein Spieler kann nicht an einer bestätigten Partie teilnehmen. Das System überträgt die Partie einem gleichwertigen Spieler.                                                    | Systemtest       |
| Daten zur gespielten Partie anzeigen                        | Zwei Spieler schliessen eine Partie ab und melden das Spielergebnis in der App. Die ELO-Bewertung beider Spieler wird aktualisiert. Auf dem Konto kann die Partie sowie das Ergebnis nachgeschlagen werden. | Systemtest       |
| Keine Partie gefunden                                       | Eine Partie wird gesucht. Wenn 1h59min vor Partieantritt kein passender Gegner gefunden wurden, wird die Partie automatisch storniert.                                         | Systemtest       |
| Sofortnachricht senden                                      | Ein Spieler sendet einem anderen Spieler eine Direktnachricht. Dieselbe Direktnachricht wird auf dem Endgerät des anderen Spielers innerhalb von 2s angezeigt.                 | Systemtest       |
| Verletzungsgebühren werden verrechnet                       | Ein Spieler sagt eine vereinbarte Partie 1h vor Partieantritt ab. Der Spieler erhält eine Strafgebühr und muss für die Kosten der vollen Platzreservation aufkommen.           | Akzeptanztest    |
| Anmeldung erfolgreich                                       | Ein Spieler meldet sich mit Mailadresse und Passwort in der App an. Das System prüft die Zugangsdaten. Innerhalb 5 Sekunden wird sein Profil geladen und die App zeigt seinen Landingpage an. | Systemtest       |
| Buchung im System des Hallenbetreibers wird korrekt erfasst | Eine Partie wird zwischen zwei Spielern vereinbart und die Partie erscheint als bestätigt in Matchball. Dieselbe Buchung kann im System des Hallenbetreibers gefunden werden.  | Integrationstest |
| Statusverfolgung der Buchung im Fremdsystem                 | Eine Partie wird zwischen zwei Spielern vereinbart. Während der Bearbeitung der Buchung stimmt der angezeigte Status in Matchball mit dem Status im Fremdsystem überein.       | Integrationstest |
| **[A-002]** Buchung an den Hallenbetreiber                  | Zwei Spieler sagen derselben Partie zu. Im System des Hallenbetreibers liegt danach eine Courtbuchung für diesen Timeslot.                                                     | Integrationstest |
| **[A-003]** Status der Hallenreservation                    | Während die Buchung läuft, wechselt der Status im System des Hallenbetreibers. Beide Spieler sehen in Matchball denselben Status.                                               | Integrationstest |
| **[A-004]** Partie bestätigt anzeigen                       | Eine Buchungsbestätigung kommt aus dem System des Hallenbetreibers an. Beide Spieler sehen die Partie in Matchball als bestätigt.                                               | Systemtest       |

