---
url: https://moodle.ffhs.ch/mod/page/view.php?id=5386541
block: MI
---

Was in die Semesterarbeit gehört — in derselben Gliederung, nach der bewertet wird. Gegenstück: [[07 Arbeitshilfen fuer die Semesterarbeit]] (womit man daran arbeitet).

Es gibt bewusst kein Musterpflichtenheft: ein ausgefülltes Beispiel verführt zum Nachbauen einer fremden Domäne und suggeriert die eine richtige Form. Keine Seitenvorgabe. Massstab: Könnte eine fachkundige Person, die das Projekt nicht kennt, nach der Lektüre bauen und prüfen?

#### Die zehn Sektionen

Jede trägt eine Prüffrage — wer sie nicht beantworten kann, ist noch nicht fertig.

**1 Vision und Stakeholder.** 1–2 Sätze zum angestrebten Zustand: welchen Nutzen für wen, ohne Funktionsliste. Dazu Stakeholder mit je einem Satz Kerninteresse, auch die nicht nutzenden (Betrieb, Aufsicht, Zulieferung).
→ *Steht in der Vision eine konkrete Funktion? Dann ist es keine Vision. Und: Wer könnte das Vorhaben stoppen?*

**2 Funktionale Anforderungen.** Ein Satz je Anforderung, fortlaufende Kennung (A-001 …), Art als eigener Wert, Quelle. Die Kennung trägt bewusst keine Bedeutung — ob etwas FA, NFA oder Randbedingung ist, klärt sich oft später, und die Kennung darf sich nicht ändern, weil Verweise und Testfälle daran hängen. Das Wort «und» ist der zuverlässigste Hinweis auf zwei versteckte Anforderungen.
→ *Lässt sich zu jeder sagen, wer sie gefordert hat und woran man die Erfüllung erkennt?*

**3 Nicht-funktionale Anforderungen.** Antwortzeit, Verfügbarkeit, Bedienbarkeit, Sicherheit, Wartbarkeit — brauchbar erst mit Kontext, Messgrösse und Schwelle: unter welcher Last, gemessen woran, ab welchem Wert verletzt.
→ *Könnten zwei Personen unabhängig messen und zum selben Urteil kommen?*

**4 Glossar.** Fachbegriffe der Domäne mit Definition. Ein Begriff, eine Bedeutung, durchgehend — Synonyme zusammenführen, nicht nebeneinander führen.
→ *Kommt ein Begriff im Text vor, der im Glossar fehlt — oder umgekehrt?*

**5 Use Cases und Szenarien.** Auslöser, Vorbedingung, Hauptablauf, mindestens ein Alternativ- oder Fehlerablauf, Ergebnis. Mindestens einer vollständig ausgeschrieben, die übrigen als Übersicht.
→ *Steht im Hauptablauf, was das System tut — oder nur, was die Person tut?*

**6 Akzeptanzkriterien.** Given–When–Then: Vorbedingung, genau eine Aktion, ein beobachtbares Ergebnis.
→ *Könnten zwei Personen denselben Durchlauf beobachten und gegenteilig urteilen? Dann fehlt im «Then» etwas Beobachtbares.*

**7 Modelle und Architekturentscheid.** Übergang Problem- → Lösungsraum: statische und dynamische UML-Modelle (Klassen-, Sequenz-, Zustands-, Aktivitätsdiagramm) plus ein begründeter Architekturentscheid mit Kriterien und einer verworfenen Alternative. PlantUML oder Mermaid ausdrücklich zugelassen.
→ *Sind die Klassen aus den Anforderungen abgeleitet — und findet sich jede Operation als Verantwortung wieder?*

**8 Verfolgbarkeit und Baselines.** Die Spur von der Stakeholder-Erwartung über Anforderung und Use Case bis zu Akzeptanzkriterium und Testidee. Dazu ein Änderungsprotokoll: was wann warum.
→ *«Wir streichen eine Anforderung — was fällt weg?» Beantwortet die Matrix das in Sekunden?*

**9 Einführung und Betrieb.** Pilot- und Roll-out-Kriterien, Stabilisierungsschwellen, Übergabeinhalte für Betrieb, Support und Fachabteilung.
→ *Weiss der Betrieb aus dem Dokument, was er am Tag nach der Einführung tun muss?*

**10 Reife.** Selbstbeurteilung: was abgeschlossen ist, was bewusst offen bleibt und warum. Dazu die KI-Entscheidungsspur — übernommen / verworfen, je mit einem Satz Begründung.
→ *Können Sie zu jeder offenen Stelle sagen, warum sie offen ist und was nötig wäre, sie zu schliessen?*

#### Wie das Dokument wächst

| Nach Block | Baseline | Was dazukommt |
|---|---|---|
| 1 | V0.1 | Vision · Stakeholder · Vorgehensannahme · erste Zerlegung · Artefakt-Roadmap |
| 2 | V0.2 | Glossar · Anforderungstabelle mit Kennung, Art und Quelle |
| 3 | V0.3 | Use Cases mit Abläufen · Akzeptanzkriterien · erste Verfolgbarkeit |
| 4 | V0.4 | Modelle in UML · Architekturentscheid |
| 5 | V0.5 | Qualitäts-Audit · Testideen mit Teststufe · Einführung und Betrieb · Selbstbeurteilung |
| NA 5 | V1.0 | offene Stellen geschlossen oder begründet · Änderungsprotokoll abgeschlossen |

Baselines wirklich festhalten, nicht am Ende eine Fassung abgeben. Der Wert liegt im Änderungsprotokoll — es zeigt, dass Entscheidungen getroffen und revidiert wurden, genau das, was in «Reife» bewertet wird.

#### Form

Kennungen für alles, worauf verwiesen wird, ein Schema durchgehalten. Änderungsverzeichnis vorne: Version, Datum, wer, was, warum. Ein Glossar, auf das der Text sich tatsächlich stützt. Diagramme als Bild oder als Quelltext (PlantUML, Mermaid).

#### Was es nicht ist

Kein Lastenheft — das beschreibt aus Sicht der Auftraggeberin, was gewünscht wird; das Pflichtenheft antwortet aus Sicht der Umsetzung. Keine starre historische Vorlage — User Stories, GWT-Akzeptanzkriterien und ein priorisierter Backlog sind ausdrücklich erwünscht, parallel zu den klassischen Abschnitten. Keine Artefaktsammlung — bewertet wird, ob die Teile zusammenpassen: Anforderungen folgen aus Stakeholder-Interessen, Use Cases decken die Anforderungen ab, Modelle passen zu den Use Cases, Testideen treffen die Akzeptanzkriterien.

Vor der Abgabe: Abschluss-Checkliste aus den Arbeitshilfen durchgehen (ok · offen mit Begründung · nicht relevant mit Begründung), und eine Handvoll Anforderungen mit der Review-Checkliste prüfen — nicht das Dokument als Ganzes.
