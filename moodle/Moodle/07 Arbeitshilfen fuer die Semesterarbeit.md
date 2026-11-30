---
url: https://moodle.ffhs.ch/mod/page/view.php?id=5386542
block: MI
---

Vorlagen und Prüfroutinen, auf die die Aufträge verweisen — Werkzeuge, keine Lehrtexte. Gegenstück: [[06 Das Pflichtenheft - was hineingehoert]] (was hineingehört). Die fachliche Erklärung kommt in den PVA und im CPRE-Handbuch.

#### 1 Review-Checkliste — IREB-Kriterien als Prüffragen (ab Block 3)

Keine zweite Liste, sondern der IREB-Kanon in Fragen übersetzt. Eine Anforderung nach der anderen durchgehen, nicht das Dokument als Ganzes.

| Kriterium | Prüffrage |
|---|---|
| eindeutig | Kann die Anforderung in zwei Köpfen unterschiedlich verstanden werden? |
| prüfbar | Woran erkennt man die Erfüllung? Bei NFA: Kontext, Messgrösse, Schwelle vorhanden? |
| vollständig | Sind Akteur, Auslöser, Ergebnis und Ausnahmen genannt? |
| konsistent | Widerspricht sie einer anderen oder dem Glossar? |
| notwendig | Ist sie nötig — oder nur wünschenswert? |
| verfolgbar | Gibt es Quelle und Folgeartefakte (Kennung, Use-Case-Verweis)? |

Adäquatheit und Verständlichkeit fehlen bewusst: die prüft man nicht am Schreibtisch, sondern durch Rückfragen bei den Stakeholdern — als offene Punkte notieren.

Eine Frage über den Kanon hinaus, nicht prüfungsrelevant: Ist die Anforderung unter den bekannten Randbedingungen überhaupt umsetzbar?

Dreistufig bewerten — 🟢 erfüllt · 🟡 teilweise · 🔴 verletzt — mit je einem Satz, woran man es gemerkt hat. Durchgehend grün heisst fast immer abgehakt statt geprüft. Vorlage ist eine Ampel-Matrix mit den sechs Kriterien als Spalten und einer Notizspalte.

**Spalten lesen, nicht Zeilen.** Eine rote Zelle ist ein Einzelfall. Eine ganze Spalte in Gelb und Rot ist ein Muster — dort fehlt ein Werkzeug, nicht die Sorgfalt.

#### 2 Traceability-Matrix — zwei Ausbaustufen

Nutzen zeigt sich bei Änderungen: «Wir streichen A-014 — was fällt weg?» Die Zeile beantwortet das in Sekunden. Zeilenweise beim Schreiben der Anforderung führen, nicht nachträglich am Stück.

- **Stufe 1 (ab Block 3):** Stakeholder-Bedarf · Anforderung (ID) · Use Case · Akzeptanzkriterium · offene Prüfnotiz
- **Stufe 2 (ab Block 5):** zusätzlich Testidee und Teststufe

Teststufe: die kleinste Ebene wählen, auf der sich die Zusage vollständig nachweisen lässt. Prüffrage: *Was wüssten Sie nicht, wenn dieser Test eine Stufe tiefer liefe?* Keine Antwort → die Zuordnung liegt zu hoch.

| Stufe | Umfang |
|---|---|
| Unit | eine Klasse oder Methode, isoliert |
| Integration | zwei oder mehr Komponenten und der Vertrag dazwischen |
| System | die gesamte Anwendung, End-to-End durch ein Szenario |
| Akzeptanz | Sicht der Stakeholder — sie fällen das Urteil, nicht das Team |

#### 3 CRC-Karte (ab Block 4)

Class · Responsibilities · Collaborators. Zweck ist die Zuständigkeit, nicht die Datenhaltung — eine Karte mit nur Attributen beschreibt einen Datentopf.

Vorderseite: Klasse · Superklasse · Kurzbeschreibung (ein Satz). Rückseite: Zuständigkeit (2–4 Verantwortlichkeiten, je eine Zeile) · Operationen · Zusammenarbeit · anzuwendende Muster.

Beispiele aus CampusRad: `BuchungsService` — Reservation anlegen, Konflikte erkennen, Stornieren mit Frist-Prüfung; Muster Repository und Strategy (Tarif). `TouchPoint` — Studentin authentifizieren, Velo-Aushändigung registrieren; Muster Boundary aus BCE.

**Tätigkeits-Test:** Lässt sich jede Zeile unter Zuständigkeit als Tätigkeit lesen — «prüft», «erzeugt», «entscheidet»? Steht dort ein Hauptwort wie «Buchungsdaten», ist die Karte noch eine Datenbeschreibung.

#### 4 Given–When–Then (ab Block 3)

Given = Vorbedingung, was vorher gilt. When = die Aktion, genau eine. Then = das beobachtbare Ergebnis.

> Given eine Studentin ist angemeldet und an der Station Campus Nord ist mindestens ein Velo frei
> When sie für 13:00 bis 14:00 reserviert
> Then erhält sie eine Bestätigung mit Velo-ID und Reservierungsnummer, und das Velo ist für andere im selben Zeitfenster nicht mehr buchbar

Test: Könnten zwei Personen denselben Durchlauf beobachten und gegenteilig urteilen? Dann fehlt im «Then» etwas Beobachtbares. «wird korrekt verarbeitet» klingt nach einer Aussage und ist keine.

#### 5 Sechs Anti-Patterns (ab Block 5)

1. **Schwammiges Wort** — «benutzerfreundlich», «schnell», «bei Bedarf»
2. **Fehlender Kontext** — «Die Buchung wird bestätigt.» Wann, unter welchen Bedingungen?
3. **Zwei Anforderungen, ein Satz** — «… speichert die Reservierung und benachrichtigt die Station.»
4. **Vorgriff auf die Umsetzung** — «… wird in einer Datenbanktabelle abgelegt.»
5. **Negation** — «Das System darf nicht abstürzen.» Was soll es stattdessen tun?
6. **Unklarer Akteur** — «Es wird geprüft, ob …» Von wem?

Schnellster Fund: im eigenen Dokument nach «und» suchen — Muster 3 findet sich damit in Minuten mehrfach. Ein markiertes Anti-Pattern ist erst ein Befund, wenn daneben steht, wie die Anforderung stattdessen lauten müsste.

#### 6 Abschluss-Checkliste (Block 5, für V0.5 und V1.0)

Drei Zustände statt zwei: **ok · offen mit Begründung · nicht relevant mit Begründung**. «Offen» ist kein Makel, solange die Begründung danebensteht.

Pflichtbereiche: Anforderungsqualität · Akzeptanzkriterien · Traceability · NFA · Übergaben an Betrieb, Support, Fachabteilung · Glossar · Risiken.

Test: Eine Liste mit ausschliesslich grünen Haken wurde nicht bearbeitet, sondern abgehakt. Mindestens eine begründet offene Stelle ist der Normalfall.
