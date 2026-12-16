---
projekt: Matchball
autor: Nicolas Coffez
baseline: 
was dazukommt: 
auftrag:
  - 
---
### 1.1 Vision

Wer Squash spielen will, spielt regelmässig gegen jemanden auf dem eigenen Niveau, auch ausserhalb seines Freundeskreises. Dadurch geht man häufiger aus dem Haus, bewegt sich mehr und kann seinen Fortschritt sehen.

### 1.2 Stakeholder

| Stakeholder                   | Kerninteresse                                                                                                                                 | Wenn übergangen                                                                                        | Haltung | Einfluss | Interesse |
| ----------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------ | ------- | -------- | --------- |
| Spieler                       | Passende Gegner und ein passendes Zeitfenster finden. Das eigene Spiel verbessern.                                                            | Reklamiert, bewertet schlecht oder nutzt die App nicht mehr. Spielt sonst gegen Freunde.               | Dafür   | Hoch     | Hoch      |
| Hallenbetreiber               | Hohe Hallenauslastung                                                                                                                         | Weigert sich, Partien zu hosten. Lebt sonst von Direktbuchungen und Klubmiete.                         | Dagegen | Hoch     | Hoch      |
| Investoren                    | Eingesetztes Geld soll Einnahmen bringen. Mehr Spieler. Die Provision der Halle bleibt bei Matchball.                                         | Ziehen das Geld ab. Das kann die Existenz kosten.                                                      | Dafür   | Hoch     | Gering    |
| Squash-Vereine                | Mitglieder sammeln Spielerfahrung gegen gleichwertige Gegner.                                                                                 | Weigern sich, die App zu nutzen, oder vereinbaren Partien ausserhalb.                                  | Neutral | Mittel   | Hoch      |
| Coaches                       | Spieler lernen aus den Partien, was sie besser machen können.                                                                                 | Raten ihren Spielern von der App ab.                                                                   | Dafür   | Gering   | Hoch      |
| CEO                           | Die App soll so viel Erfolg haben, dass Ausgaben und eingesetzte Zeit sich lohnen und ich mich weiter darauf konzentrieren kann.              | Pivotiert und sucht einen anderen Weg. Die App läuft weiter.                                           | Dafür   | Hoch     | Hoch      |
| Hosting- und Backendanbieter  | Will für den Traffic bezahlt werden.                                                                                                          | Ohne ihn kommt keine Partie zustande.                                                                  | Neutral | Hoch     | Gering    |
| Anbieter der Squashhallen-API | Wenig Aufwand fürs Personal. Partien direkt, fehlerfrei und ohne Doppelbuchung im eigenen System.                                             | Ohne ihn kommt keine Partie zustande.                                                                  | Neutral | Hoch     | Gering    |
| Entwickler                    | Die App soll einfach genug zu konfigurieren und zu warten sein. Der Spielbetrieb bleibt ungestört, und die App kann weiter verbessert werden. | Der Spielbetrieb leidet. Es braucht mehr Aufwand und zusätzliche Entwickler.                           | Dafür   | Hoch     | Hoch      |
| Datenschutzaufsicht           | Personendaten werden rechtmässig bearbeitet. Ein Leck wird behoben.                                                                           | Kann die Bearbeitung untersagen. Das Verlinken von Spielern ist damit nicht verboten.                  | Neutral | Hoch     | Gering    |
| Apple                         | Will Einnahmen, wenn in der App etwas Digitales verkauft wird.                                                                                | Hält die App aus dem Store, sobald ein Abo an der Kasse vorbeigeht. Für die Partie in der Halle nicht. | Neutral | Hoch     | Gering    |

### 1.3 Kontext und Randbedingungen

Hallen können Partien verweigern, wenn sie einen Exklusivvertrag mit einem Konkurrenten haben. Zu verbergen, dass die Partie über Matchball zustande kam, hält bei unbekannten Spielern nicht.

Spieler miteinander zu verbinden ist nicht verboten. Die Datenschutzaufsicht kann die Bearbeitung von Personendaten untersagen, etwa nach einem Leck, nicht die Idee der App. Apple ist keine Behörde. Apple kann die App aus dem Store halten, wenn ein digitaler Verkauf an der Kasse von Apple vorbeigeht. Eine Partie in der Halle ist eine Leistung ausserhalb der App. Geld fliesst in der ersten Version nur für diese Partie. Ein Abo mit vergünstigten Partiegebühren oder einer Nutzungspauschale kommt später. Es wäre ein digitales Gut. Dann will Apple seinen Anteil.

### 1.4 Stakeholder-Map

**Ermittlungsziele**

1. Erlaubt die Schnittstelle eine Reservation ohne Zahlung, und kann diese Reservation wieder storniert werden? Gefragt wird der Anbieter der Squashhallen-API. Beantwortet ist die Frage, wenn er das bestätigt oder ausschliesst. Davon hängt ab, ob A-004 und A-023 so bleiben.
2. Welche Stornofrist gilt für eine Buchung, und setzt die Halle eine Stornogebühr? Gefragt wird der Hallenbetreiber. Beantwortet ist die Frage, wenn die Halle Frist und Gebühr nennt. Davon hängt der Absage-Baum ab.
3. Nimmt eine Halle Partien von Matchball auf, und zahlt sie eine Provision für eine Randzeit oder für eine bevorzugte Nennung? Gefragt wird der Hallenbetreiber. Beantwortet ist die Frage, wenn eine Halle zusagt oder ablehnt. Davon hängt die Einigung in 1.4 ab.

**Konflikt und Entscheid**

Hallenbetreiber leisten den grössten Widerstand, weil Matchball ihr Geschäftsmodell durcheinanderbringt. Eine Vermittlung kann die Belegung verbessern und den Aufwand für die Buchung senken. Den Vorteil muss man ihnen in Verkaufsgesprächen erst zeigen.

Entscheid: Einigung. Der Widerstand wird nicht überstimmt. Die Gespräche zeigen, dass die Halle weniger administriert und die Belegung lenken kann. Der Ablauf, der dabei verkauft wird, steht in UC-01.

Variable Preise für Zeitfenster und die Promotion einer Halle sind zwei Werkzeuge des Hallenbetreibers. Beide verbessern die Auslastung. Matchball setzt die Miete nicht. Es verrechnet die Hallenmiete den Spielern weiter. Ein variabler Preis gilt nur, wenn der Hallenbetreiber ihn setzt.

Matchball verdient nicht an den Spielern. Die Halle kann eine Provision zahlen, wenn eine Randzeit gebucht wird oder wenn sie gegen Bezahlung bevorzugt vorgeschlagen wird. Die erste Version lenkt bereits, weil Platz und Zeit ohnehin gewählt werden. Die Provision bleibt bei Matchball. Der Spieler zahlt die normale Hallenmiete, sofern sie den geläufigen Preisen des Hallenbetreibers entspricht. Ein Hallenbetreiber kann für ein Zeitfenster einen variablen Preis setzen. Der Spieler kann eine günstigere Halle wählen und so den Preis der Partie senken. Promotet der Hallenbetreiber eine Halle, kann sie bevorzugt angeboten werden. Die Provision für die Promotion bleibt bei Matchball. Ziel ist, die Anzahl der gespielten Partien zu maximieren. Davon sollen Spieler, Hallenbetreiber und Matchball GmbH profitieren.

### 1.5 Vorgehen



### 1.6 Erste Zerlegung und MVP


**Product Goal**


**Zerlegung**

| Ebene      | Inhalt |
| ---------- | ------ |
| Epic       |        |
| Feature    |        |
| User Story |        |

**MVP — was wegfällt, und warum**

Das Abo fällt in der ersten Version weg. Geld fliesst dort nur für die Partie in der Halle. Das Abo, mit vergünstigten Partiegebühren oder einer Nutzungspauschale, kommt später.

### 1.7 Artefakt-Roadmap

| Artefakt | Wofür nötig                                             | Bis wann grob           | Wer |
| -------- | ------------------------------------------------------- | ----------------------- | --- |
| Abo      | Vergünstigte Partiegebühren oder eine Nutzungspauschale | Nach der ersten Version | CEO |

**Bewusste Lücke**

Das Abo. In der ersten Version gibt es keine digitale Leistung, für die Apple einen Anteil verlangt.