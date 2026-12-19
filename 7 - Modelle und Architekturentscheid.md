---
projekt: Matchball
autor: Nicolas Coffez
baseline: V0.4
was dazukommt: Modelle in UML · Architekturentscheid
auftrag:
  - "[[moodle/Moodle/42 VA 4.2 UML-Diagramme aus Ihrer Zerlegung|42 VA 4.2 UML-Diagramme aus Ihrer Zerlegung]]"
---
## 7.1 UML-Modell
### 7.1.1 Hallenbuchung
==🔵statisches Modell==

```mermaid
classDiagram
    Spieler "1" --> "*" Partie : spielt
    Partie "1" --> "1" Buchung : hat
    Buchung "1" --> "1" Court : belegt
    Hallenbetreiber "1" --> "*" Court : betreibt
    class Spieler {
        name
        elo
    }
    class Partie {
        datum
        niveau
    }
```
### 7.1.2 Partiesuche
==🔵dynamisches Modell==
```mermaid
sequenceDiagram
    actor S1 as Spieler 1
    actor S2 as Spieler 2
    participant MB as Matchball
    participant API as Hallen-API

    S1->>MB: Timeslot wählen
    S2->>MB: Selben Timeslot wählen
    MB->>MB: ELO-Differenz prüfen (<= 200)
    MB->>API: Court-Reservation anfragen
    API-->>MB: Buchungsbestätigung
    MB->>MB: Reservation speichern
    MB-->>S1: Partie bestätigt
    MB-->>S2: Partie bestätigt
```

### 7.1.3 Partie
==🔵Verhaltensmodell==

```mermaid
stateDiagram-v2
    [*] --> Gesucht
    Gesucht --> Bestätigt: Buchungsbestätigung da
    Gesucht --> Storniert: kein Gegner bis 2h vorher
    Bestätigt --> Abgebrochen: Spieler sagt ab
    Bestätigt --> Laufend: Partie beginnt
    Laufend --> Abgeschlossen: beide melden dasselbe
    Laufend --> Abgeschlossen: Meldungen weichen ab
    Abgeschlossen --> [*]
    Abgebrochen --> [*]
    Storniert --> [*]
```

## 7.2 Architekturentscheid
### 7.2.1 Abweichende Meldung von Partieergebnis
**Kontext:** Wenn eine Partie abgeschlossen ist, hat die App keine Möglichkeit den Spielstand zu prüfen und muss sich auf die Berichterstattung der Spieler verlassen. 
**Entscheidung:** Um Fehlmeldungen zu vermeiden wird die Rückmeldung _beider_ Spieler erwartet. 
**Status:** entschieden
**Alternative:** Verworfen wird, dass eine Meldung genügt und der andere Spieler innert 24 Stunden widersprechen kann. Die Partie wäre dann auch ohne zweite Meldung abgeschlossen. Eine vergessene Meldung würde die ELO nicht mehr blockieren. Dafür verlöre ein Spieler, der nicht in die App schaut, Punkte, ohne selbst etwas gemeldet zu haben.
**Konsequenzen:** Wenn die Spieler sich nicht über das Spielergebnis der Partie einig sind, muss eine Abklärung stattfinden. In diesem Fall wird beiden Spieler vertraut und beide Spieler erhalten die Bewertung, als hätten sie die Partie gewonnen. Wenn ein Spieler immer wieder in diese Situation gerät, kann darauf geschlossen werden, dass er die Ursache ist und disziplinarische Massnahmen können eingeleitet werden. 

### 7.2.2 Eigene Platzreservation
**Kontext:** Jede Partie benötigt eine Court-Reservation, damit die Spieler zum vereinbarten Zeitpunkt gegeneinander antreten können.
**Entscheidung:** Matchball trackt die Platzreservation selbst.
**Status:** entschieden
**Alternative:** Verworfen wird die Hallen-API, also das System des Hallenbetreibers, als alleinige Source of Truth. Die Reservation würde nur dort geregelt.
**Konsequenzen:** Wenn lediglich auf das Buchungssystem des Hallenbetreibers vertraut wird, besteht das Risiko, dass Hallenbuchungen aufgrund von Übermittlungsfehlern nicht erfolgen. Das würde die Qualität der App deutlich beeinträchtigen. Matchball trackt die Platzreservationen selbst, um gegen den Hallenbetreiber vorgehen zu können, sollte eine Buchung plötzlich verschwinden.