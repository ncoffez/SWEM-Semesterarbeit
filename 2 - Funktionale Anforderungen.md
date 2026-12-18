---
projekt: Matchball
autor: Nicolas Coffez
baseline: V0.2
was dazukommt: Glossar · Anforderungstabelle mit Kennung, Art und Quelle
auftrag:
  - "[[moodle/Moodle/23 VA 2.3 Glossar, Anforderungen und KI-Review|23 VA 2.3 Glossar, Anforderungen und KI-Review]]"
---
## 2.1 Anforderungstabelle

| **Kennung** | Anforderung                                                                                                                                       | Quelle               | Art        | Status        |
| ----------- | ------------------------------------------------------------------------------------------------------------------------------------------------- | -------------------- | ---------- | ------------- |
| A-001       | Sobald ein Spieler sich anmeldet, muss das System die Zugangsdaten des Spielers prüfen.                                                           | Datenschutz-aufsicht | funktional | akzeptiert    |
| A-002       | Falls zwei Spieler einer Partie zusagen, muss das System eine Buchung des Courts im System des Hallenbetreibers absenden.                         | Hallenbetreiber      | funktional | akzeptiert    |
| A-003       | Falls zwei Spieler einer Partie zusagen, sollte das System beiden Spielern den Status der Hallenreservation im fremden System anzeigen.           | Spieler              | funktional | akzeptiert    |
| A-004       | Falls eine Buchungsbestätigung aus dem System eines Hallenbetreibers ankommt, muss das System die Partie beiden Spielern als bestätigt anzeigen. | Spieler              | funktional | akzeptiert    |
| A-005       | Falls ein Spieler nicht an einer bestätigten Partie teilnehmen kann, kann das System die Partie einem gleichwertigen Spieler übertragen.          | Gegenspieler         | funktional | vorgeschlagen |
| A-006       | Sobald beide Spieler das Ergebnis ihrer Partie melden, muss das System die ELO-Bewertung beider Spieler aktualisieren.                            | Spieler              | funktional | akzeptiert    |

## 2.2 User-Stories
  - Als Spieler möchte ich gegen andere Spieler meines Niveaus gematcht werden, um Fortschritte zu machen, ohne demotiviert zu werden. 
  - Als Hallenbetreiber möchte ich Buchungen für Timeslots ausserhalb der Stosszeiten erhalten, um die Auslastung meiner Halle zu erhöhen.