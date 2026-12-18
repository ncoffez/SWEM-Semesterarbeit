---
projekt: Matchball
autor: Nicolas Coffez
baseline: V0.1
was dazukommt: Vision · Stakeholder · Vorgehensannahme · erste Zerlegung · Artefakt-Roadmap
auftrag:
  - "[[moodle/Moodle/21 VA 2.1 RE-Aufgaben, Stakeholder und offene Annahmen|21 VA 2.1 RE-Aufgaben, Stakeholder und offene Annahmen]]"
---
## 1.1 Vision

Wer Squash spielen will, spielt regelmässig gegen jemanden auf dem eigenen Niveau, auch ausserhalb seines Freundeskreises. Dadurch geht man häufiger aus dem Haus, bewegt sich mehr und kann seinen Fortschritt sehen. Mit der App Matchball ergreife ich die Initiative und biete eine Plattform für Casual-Spieler an. 

## 1.2 Stakeholder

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

### 1.2.1 Stakeholder-Konflikte

| **Stakeholder**             | **Konflikt**                                                                                                                                                                                                 | **Konfliktart nach Pohl/Rupp**                                                                                                                                   |
| --------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ---------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Spieler und Investoren      | Die Spieler möchten gerne möglichst kostengünstig ein Spiel durchführen können. Dieses Interesse steht im Konflikt zu den Investoren, welche den Gewinn maximieren möchten.                                  | Interessenskonflikt (Pohl & Rupp, 2021, Abschnitt 4.3.2, S. 138): subjektiv oder objektiv verschiedene Interessen oder Ziele der Stakeholder. |
| Spieler und Hallenbetreiber | Die Spieler bevorzugen Stosszeiten für die persönliche Planung, Hallenbetreiber möchten aber wenn möglich, dass die Spiele zu Randzeiten platziert werden, da so die Hallenauslastung maximiert werden kann. | Interessenskonflikt (Pohl & Rupp, 2021, Abschnitt 4.3.2, S. 138): subjektiv oder objektiv verschiedene Interessen oder Ziele der Stakeholder. |

Pohl, K. & Rupp, C. (2021). *Basiswissen Requirements Engineering* (5. Aufl.). dpunkt. [[moodle/Moodle/02 Literatur|02 Literatur]] [[Hilfsmittel-Tabelle-Zitate#I|Hilfsmittel-Tabelle-Zitate]]

## 1.3 Kontext und Randbedingungen

Hallen können Partien verweigern, wenn sie einen Exklusivvertrag mit einem Konkurrenten haben. Dass die Partie über Matchball zustande kam, lässt sich bei unbekannten Spielern nicht verbergen.

Spieler miteinander zu verbinden ist nicht verboten. Die Datenschutzaufsicht kann die Bearbeitung von Personendaten untersagen, etwa nach einem Leck, nicht die Idee der App. Apple ist keine Behörde. Apple kann die App aus dem Store halten, wenn ein digitaler Verkauf an der Kasse von Apple vorbeigeht. Eine Partie in der Halle ist eine Leistung ausserhalb der App. Geld fliesst in der ersten Version nur für diese Partie. Ein Abo mit vergünstigten Partiegebühren oder einer Nutzungspauschale kommt später. Es wäre ein digitales Gut. Dann will Apple seinen Anteil.

## 1.4 Stakeholder-Map

**Ermittlungsziele**

1. Erlaubt die Schnittstelle eine Reservation ohne Zahlung, und kann diese Reservation wieder storniert werden? Gefragt wird der Anbieter der Squashhallen-API. Beantwortet ist die Frage, wenn er das bestätigt oder ausschliesst. Davon hängt ab, ob A-004 und A-023 so bleiben.
2. Welche Stornofrist gilt für eine Buchung, und setzt die Halle eine Stornogebühr? Gefragt wird der Hallenbetreiber. Beantwortet ist die Frage, wenn die Halle Frist und Gebühr nennt. Davon hängt der Absage-Baum ab.
3. Nimmt eine Halle Partien von Matchball auf, und zahlt sie eine Provision für eine Randzeit oder für eine bevorzugte Nennung? Gefragt wird der Hallenbetreiber. Beantwortet ist die Frage, wenn eine Halle zusagt oder ablehnt. Davon hängt der Entscheid unten ab.

**Konflikt und Entscheid**

Hallenbetreiber leisten den grössten Widerstand, weil Matchball ihr Geschäftsmodell durcheinanderbringt. Eine Vermittlung kann die Belegung verbessern und den Aufwand für die Buchung senken. Den Vorteil muss man ihnen in Verkaufsgesprächen erst zeigen.

Entscheid: Einigung. Der Widerstand wird nicht überstimmt. Die Gespräche zeigen, dass die Halle weniger administriert und die Belegung lenken kann. Der Ablauf, der dabei verkauft wird, steht in UC-01.

Variable Preise für Zeitfenster und die Promotion einer Halle sind zwei Werkzeuge des Hallenbetreibers. Beide verbessern die Auslastung. Matchball setzt die Miete nicht. Es verrechnet die Hallenmiete den Spielern weiter. Ein variabler Preis gilt nur, wenn der Hallenbetreiber ihn setzt. Der Spieler kann dann eine günstigere Halle wählen und so den Preis der Partie senken.

Matchball verdient nicht an den Spielern. Der Spieler zahlt die normale Hallenmiete, sofern sie den geläufigen Preisen des Hallenbetreibers entspricht. Die Halle kann eine Provision zahlen, wenn eine Randzeit gebucht wird oder wenn sie gegen Bezahlung bevorzugt vorgeschlagen wird. Die Provision bleibt bei Matchball. Die erste Version lenkt bereits, weil Platz und Zeit ohnehin gewählt werden. Ziel ist, die Anzahl der gespielten Partien zu maximieren. Davon sollen Spieler, Hallenbetreiber und Matchball GmbH profitieren.

## 1.5 Vorgehen

Die reine Form, die dazu passen würde, ist partizipativ (stakeholder-orientiert). Ich kann schon Annahmen treffen, weil andere Teams dasselbe wollen. Darum baue ich zuerst die Werkzeuge und gehe danach mit den Stakeholdern weiter. Das ist die produktorientierte Konfiguration (Pohl & Rupp, 2021, Abschnitt 5.3.3): iterativ, explorativ und marktorientiert. Marktorientiert benennt die Zielfacette, nicht die Konfiguration. Für den ersten Bau reicht die Zeit. Die Stakeholder sind zahlreich und erreichbar, aber nicht im ersten Schritt. Die Unsicherheit im Thema ist deshalb gering. Die Zeitfacette weicht ab, weil die Stakeholder erst in der zweiten Phase dazukommen.

## 1.6 Erste Zerlegung und MVP

### Version 0.1

In der Version 0.1 wird ein erstes GUI für die App gebaut. Zur Verfügung stehen lediglich eine Squashhalle und ihre Courts. Wählen zwei Spieler denselben Timeslot und ist mindestens ein Court frei, löst eine Funktion im Backend ein Match aus, und beide werden informiert. Die Buchung wird automatisch ins Buchungssystem der Squashhalle verbucht. Die Spieler bezahlen die Partie vor Ort. Am Ende ihrer Partie werden beide aufgefordert, das Spielergebnis zu liefern.

- (Epic) Login, Logout und User account verwalten
	- (Story) Als User will ich ein neues Konto anlegen können, um meine Benutzerdaten zu verwalten.
	- (Story) Als User will ich mich mit meinem Konto anmelden können.
	- (Story) Als User will ich mich abmelden können.
	- (Story) Als User möchte ich in der Lage sein, mein Konto zu löschen und die Daten dauerhaft zu vernichten.
- Hallenbuchung an externes System übergeben
	- (Story) Als Hallenbetreiber will ich über eine bevorstehende Buchung informiert werden, ohne die Buchung manuell ins System verbuchen zu müssen.
	- (Story) Als Hallenbetreiber möchte ich über stornierte Partien zeitnah informiert werden.
- (Epic) Partien durchführen
	- (Story) Als Spieler möchte ich eine Partie buchen können und gegen einen anderen Spieler gematcht werden.
	- (Story) Als Spieler möchte ich eine Partie stornieren können.
	- (Story) Als Spieler möchte ich zuvor gespielte Partien in meinem Profil anschauen können.
	- (Story) Als Anwender möchte ich das Profil eines anderen Spielers aufrufen können.
	- (Story) Als Spieler möchte ich das Ergebnis einer Partie melden können.

**Version 0.2**
Die Version 0.2 fügt die Möglichkeit hinzu, einen Timeslot zu abonnieren und somit automatisch für Matches angemeldet zu werden. In diesem Fall muss der Spieler erst die Partie bestätigen, bevor die Halle gebucht wird. Im Profil wird die Spielhistorie angezeigt. Ein Player-rating (ELO) wird aus den gespielten Partien berechnet. Spieler mit ähnlicher Bewertung werden eher gematcht. Die Ratingzunahme hängt vom relativen Level des Gegners ab.

In der Version 0.2 können Spieler andere in den eigenen Freundeskreis aufnehmen. Sie können dem bevorstehenden Gegner Nachrichten senden. Dieser Chat entspricht in etwa dem Chat in einer App wie Airbnb und stellt sicher, dass der Gegenspieler informiert ist, wenn es Planänderungen oder weitere Abklärungen gibt. 

**MVP — was wegfällt, und warum**

Im MVP verzichte ich bewusst auf die Anbindung an mehrere Hallen mit mehreren Anbietern. Das verkompliziert den ganzen Sachverhalt, ohne zusätzliche Erkenntnisse über die Akzeptanz der App und die Tauglichkeit der verschiedenen Fähigkeiten zu liefern. 

**Annahme:** Spieler buchen eine Partie, auch wenn nur eine Halle angebunden ist. Ob sich das System auf mehrere Hallen skalieren lässt und ob die APIs der Hallenanbieter in Bern zuverlässig buchen, prüft dieser Schnitt nicht. 

## 1.7 Artefakt-Roadmap

| Artefakt             | Wofür nötig                                                                                     | Bis wann grob                                               |
| -------------------- | ----------------------------------------------------------------------------------------------- | ----------------------------------------------------------- |
| Glossar              | Begriffsdefinition im Pflichtenheft.                                                            | Wächst mit dem Dokument mit, erste Fassung in Baseline v0.2 |
| Anforderungstabelle  | Anforderungen an das Produkt identifizieren und zuordnen können.                                | Baseline v0.2                                               |
| Use-Cases            | Einsatzsituationen der App identifizieren. Erfolgskontrolle, Testing, Anforderungserhebung. | Baseline v0.3                                               |
| Akzeptanzkriterien   | Kontrolle der gelieferten Features                                                              | Baseline v0.3                                               |
| Architekturentscheid | Toolgerüst und Zusammenhang verstehen                                                           | Baseline v0.4                                               |


