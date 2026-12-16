---
typ: Auftrag
modul: SWEM
projekt: Matchball
gruppe: Semesterarbeit 4
pflichtenheft: "[[(ignore)WorkToDate-Pflichtenheft Matchball]]"
abgabe: 2026-12-24
url: https://moodle.ffhs.ch/mod/assign/view.php?id=5365624
erstellt: 2026-11-26
---

Sammlung der Anforderungen, formalen Vorgaben und PVA-Hinweise für die Semesterarbeit. Quellen sind Modulplan, Moodle-Auftragstexte, die Rubrik in der Abgabe-Aufgabe und die Präsensfolien — nicht die eigenen Zusammenfassungen. Das Pflichtenheft selbst ist unangetastet.

## Eckdaten

Modul – SWEM, Software Engineering Modellierung, INF-P-SE007, OL-Mo-6, HS26/27, Werner Schäfer.
Leistungsnachweis – Semesterarbeit (SEMEA), 60 % der Modulnote. Daneben Kurzreferat 20 % und CPRE-FL 20 % — hier nicht Gegenstand.
Gegenstand – ein reales Softwareprojekt als modernes Pflichtenheft spezifizieren.
Projekt – Matchball, App, die lokale Squashspieler nach Niveau und Zeitfenster zusammenbringt. Allein in der Moodle-Gruppe Semesterarbeit 4. Anmeldung im Forum am 19.08.2026: [[Projektgruppe und Semesterarbeit-Thema]], Thread [Gruppe anmelden](https://moodle.ffhs.ch/mod/forum/discuss.php?d=311214).
Form – Gruppenarbeit 1–3 Personen, eine Abgabe pro Projektgruppe, dieselbe Note für alle Mitglieder. Einzelarbeit ist zulässig.
Aufwand – ca. 30 Stunden (Richtwert).
Keine Seitenvorgabe. Massstab aus [[06 Das Pflichtenheft - was hineingehoert]]: Könnte eine fachkundige Person, die das Projekt nicht kennt, nach der Lektüre bauen und prüfen?

## Abgabe und Frist

Offizielle Formel, identisch in Modulplan Abschnitt 4, [[05 Leistungsnachweis]] und [[55 NA 5.1 Pflichtenheft abschliessen - Baseline V1.0 und Abgabe]]:

> Spätestens zwei Wochen nach der letzten Präsenzveranstaltung — Upload in Moodle (konkreter Termin im Kurs).

Gesetzte Abgabefrist: 24. Dezember 2026. Die Vault-Notiz [[55 NA 5.1 Pflichtenheft abschliessen - Baseline V1.0 und Abgabe]] führte zuvor `due date: 2026-12-14` (Abgleich 10.10.2026). Im Seitenabzug vom 26.11.2026 stand kein Kalenderdatum; offiziell bleibt die Zwei-Wochen-Formel. Die Frist in den Notizen ist auf 2026-12-24 gesetzt.

Abgabeort – Moodle-Aufgabe [Pflichtenheft abschliessen: Baseline V1.0 und Abgabe](https://moodle.ffhs.ch/mod/assign/view.php?id=5365624).
Abgabeformat der benoteten Endfassung – «Eine Abgabe pro Projektgruppe als PDF-Datei.» Zwischenabgaben (NA 1–4, VA 5.3) erlauben oft PDF, Markdown oder Textfeld; siehe Widersprüche und Forum.
Nachbesserung – war die Arbeit ungenügend, erneute Abgabe in überarbeiteter Form, Termine direkt mit dem Dozenten. Maximal Note 4.0. Dann Zertifizierungsprüfung und/oder mündliche Nachprüfung ([[01 Modulplan]], Abschnitt 4).

## Bewertung und Notenmapping

Rubrik mit 10 Kriterien, je 3 Stufen (0 / 1 / 2 Punkte), höchstens 20 Punkte. Die vollständige Rubrik mit Stufenbeschreibungen steht in der Moodle-Aufgabe, nicht auf der Leistungsnachweis-Seite.

Notenmapping aus [[05 Leistungsnachweis]] (verbindlich):

| Punkte | Note |
|---|---|
| 20 / 19 | 6.0 |
| 18 / 17 | 5.5 |
| 16 / 15 | 5.0 |
| 14 / 13 | 4.5 |
| 12–10 | 4.0 (genügend) |
| unter 10 | ungenügend |

Modul bestanden, wenn der gewichtete Durchschnitt der drei Teilleistungen genügend ist.

## Bewertungsmatrix

Wortlaut der Rubrik in [Abgabe Baseline V1.0](https://moodle.ffhs.ch/mod/assign/view.php?id=5365624), Stand 26.11.2026. Jedes Kriterium 0, 1 oder 2 Punkte.

| Kriterium | 0 Punkte | 1 Punkt | 2 Punkte |
|---|---|---|---|
| Vision · Stakeholder · Kontext | Vision fehlt oder rein lösungsorientiert; keine Stakeholdermap. | Vision vorhanden, aber unscharf oder unvollständig; Stakeholder teilweise mit Interessen erfasst; Systemkontext lückenhaft. | Klare Outcome-Vision; Stakeholdermap mit Einfluss × Interesse; Systemkontext mit Annahmen und Randbedingungen. |
| Funktionale Anforderungen (FA) | Weniger als 6 FA oder keine IDs; mit Lösungs-/Implementierungs-Aussagen vermischt. | FA mit IDs vorhanden, aber teilweise mit Mehrfachaussagen, Lösungs-Vorgriff oder uneinheitlichem ID-Schema. | FA mit konsistenten IDs, durchgängig eindeutig und einzeln prüfbar, ohne Implementierungs-Vorgriff. |
| Nicht-funktionale Anforderungen (NFA) | NFA fehlen oder schwammig («performant», «intuitiv», «robust»). | NFA mit Schwellen vorhanden, aber Messmethode oder Last-/Kontextangabe teilweise unvollständig. | Mindestens 4 NFA mit Schwelle, Messmethode und Last-/Kontextangabe; binär prüfbar. |
| Glossar · Sprachliche Konsistenz | Glossar fehlt oder enthält allgemeinsprachliche Lexikon-Einträge. | Glossar vorhanden (mindestens 8 Begriffe), aber Bezeichner im Text teilweise uneinheitlich verwendet. | Domänenscharfes Glossar (mindestens 10 Begriffe); Bezeichner durchgängig konsistent in Anforderungen, UCs und Modellen. |
| Use Cases (Diagramm und Beschreibung) | UC-Diagramm fehlt oder kein UC ausformuliert. | UC-Diagramm mit 5–7 UCs vorhanden; mindestens 1 UC mit Hauptszenario und Alternative nach Cockburn-Konvention beschrieben, aber Beschreibungs-Tiefe nicht durchgängig. | UC-Diagramm sauber; mindestens 2 UCs vollständig beschrieben mit Hauptszenario, Alternativen und Slice-Identifikation. |
| Akzeptanzkriterien im Given–When–Then-Format | Akzeptanzkriterien fehlen oder bleiben Funktions-Wünsche ohne Prüfregel. | Mindestens 3 Akzeptanzkriterien in GWT vorhanden mit beobachtbarem Then-Teil; NFA-Bezug oder Trace-Links zu Anforderungs-IDs teilweise unvollständig. | Mindestens 3 Akzeptanzkriterien in GWT, sauber formuliert; mindestens 1 NFA-Akzeptanzkriterium; durchgängige Trace-Links zu Anforderungs-IDs. |
| UML-Modellierung (Klasse · Sequenz · Verhalten) und ADR | Weniger als 2 Diagrammtypen vorhanden oder Notationsfehler dominieren. | Alle drei Perspektiven (Struktur · Interaktion · Verhalten) vorhanden, aber Notation grenzwertig oder Diagramme nicht durchgängig konsistent; ADR mit Entscheidung und Alternative, aber teilweise unvollständig. | Drei Perspektiven konsistent zueinander, notationskorrekt; ADR komplett (Kontext · Entscheidung · Alternative · Konsequenzen mit 4 Kriterien). |
| Traceability und Baseline-Disziplin | Keine Trace-Spur erkennbar; keine Baselines. | Trace-Matrix mit mindestens 5 Zeilen vorhanden; Baselines V0.1 bis V0.5 nachvollziehbar, aber teils unvollständig oder Commit-Disziplin lückenhaft. | Trace-Matrix vollständig (alle wesentlichen Anforderungen abgebildet); Baselines V0.1 bis V1.0 mit Commit-Hashes und sauberem Änderungsprotokoll. |
| Einführung und Betrieb als Pflichtenheft-Lieferobjekt | Einführung und Betrieb nicht adressiert. | Mindestens 2 Lieferobjekte spezifiziert (z. B. Roll-out-Reihenfolge, Pilot-Abbruchkriterien, Stabilisierungs-SLA), aber nicht für alle relevanten Empfänger differenziert. | Mindestens 3 Lieferobjekte differenziert für Betrieb · Support · Fachabteilung; Übergabe-Reife dokumentiert. |
| Reife: Selbstbeurteilung · KI-Review-Disziplin · Form und Sprache | Keine Reflexion; KI-Nutzung nicht dokumentiert; gravierende Form- oder Sprachmängel. | Selbstbeurteilung mit Stärken und Schwächen; KI-Empfehlungen mit Entscheid; Sprache und Form überwiegend sauber, aber Pauschalisierungen oder Lücken sichtbar. | Transparente Selbstbeurteilung (Stärken · Schwächen · bewusst-offen-Stellen · Weiterlernziele); KI-Empfehlungen mit Schema «Übernommen-weil / Teilweise-weil / Verworfen-weil» und Bezug zu Anforderungs-IDs; Sprache und Form professionell. |

Die Rubrik ist für die Note massgeblich. Wo Kapiteltext oder Selbstkontrollen der Nachbereitungen andere Stückzahlen nennen, gilt im Zweifel die Rubrik.

## Auftrag der Endabgabe (Baseline V1.0)

Wortlaut aus der Moodle-Aufgabe. Ausgangslage: Pflichtenheft Stand Baseline V0.5. Titel als Überschriften übernehmen. Es kommt nichts Neues dazu.

**A — Die drei Korrekturen erledigen.** Die drei Korrekturen aus Auftrag 3 umsetzen — oder die, die in der Präsenz an ihre Stelle getreten sind. Je ein Satz ins Änderungsprotokoll: was geändert wurde und warum.

**B — Die Liste aus der Präsenz abarbeiten.** Was am Präsenztag liegen geblieben ist, jetzt erledigen. Was nicht erledigt wird, bleibt stehen — als bewusst offen mit Begründung und der Angabe, wer es wann täte. «Eine begründet offene Stelle kostet keine Punkte; eine übersehene schon.»

**C — Ein letzter Durchgang.** Die Kette in einem Zug prüfen: Anforderung, Use Case, Akzeptanzkriterium, Prüfidee, Modell, Einführung. Mindestens drei Fundstellen mit Entscheid dokumentieren. Besonders die Ränder: was in Block 2 geschrieben und seither nie wieder angefasst wurde, passt oft nicht mehr zum Rest.

**D — Die Selbstbeurteilung nachführen.** Die Selbstbeurteilung aus Auftrag 3 aktualisieren — keine zweite schreiben. Stimmen Stärken und Schwächen noch? Welche offenen Stellen sind geschlossen, welche bleiben, und was hat sich seit dem Audit an der Einschätzung geändert?

**E — Baseline V1.0.** Versionsnummer, Datum und ein kurzer Abgabekommentar: Was ist der Stand, worauf beruht er, was ist bewusst offen.

## Formale Anforderungen

Kennungen – für alles, worauf verwiesen wird, ein festgelegtes Schema, durchgehalten. Die Kennung trägt keine Bedeutung (nicht FA/NFA im Kürzel) und ändert sich nicht, weil Verweise und Testfälle daran hängen.
Änderungsverzeichnis vorne – Version, Datum, wer, was, warum.
Glossar – eines, auf das der Text sich tatsächlich stützt.
Diagramme – als Bild oder als Quelltext (PlantUML, Mermaid), beides zugelassen, solange lesbar. In V0.4: drei Diagramme als Text an der Stelle einbetten, an der sie gebraucht werden, nicht gesammelt im Anhang; je zwei Sätze davor: was es zeigt und worauf man achten soll. ([[45 NA 4.1 Modelle ins Pflichtenheft, Baseline V0.4]])
Kein Musterpflichtenheft – bewusst keines vorgegeben.
Kein Lastenheft – das beschreibt aus Sicht der Auftraggeberin, was gewünscht wird; das Pflichtenheft antwortet aus Sicht der Umsetzung.
Agile Paralleldarstellung erwünscht – User Stories, GWT-Akzeptanzkriterien, priorisierter Backlog, parallel zu den klassischen Abschnitten.
Keine Artefaktsammlung – bewertet wird, ob die Teile zusammenpassen: Anforderungen folgen aus Stakeholder-Interessen, Use Cases decken Anforderungen ab, Modelle passen zu Use Cases, Testideen treffen Akzeptanzkriterien.
Vor der Abgabe – Abschluss-Checkliste aus [[07 Arbeitshilfen fuer die Semesterarbeit]] durchgehen (ok · offen mit Begründung · nicht relevant mit Begründung). Eine Handvoll Anforderungen mit der Review-Checkliste prüfen, nicht das Dokument als Ganzes.

## KI und Hilfsmittel

Zwei Ebenen: FFHS-Reglement und Modul-Policy. Details: [[04 KI-Policy]], Modulplan «Bemerkungen», [FFHS-Hinweise generative KI (PDF)](https://www.ffhs.ch/fileadmin/dam/upload/studium/reglemente/hinweise-anforderungen-ki-studierende.pdf).

Ohne KI nachzuweisen – CPRE-FL (closed book) und allfällige mündliche Nachprüfungen. Gilt nicht für die Semesterarbeit selbst.
Im Lernprozess – KI zulässig und erwünscht (Erklärungen, Formulierungs- und Strukturhilfen, Review-Anregungen, Modell- oder Diagrammentwürfe). Verantwortung für Tragfähigkeit, Kontextverständnis und Begründung bleibt beim Verfasser.
Semesterarbeit – KI zulässig, solange die fachliche Eigenverantwortung klar bleibt. Transparenz und Kennzeichnung verbindlich. Bewertet werden Qualität, Verständnis und Begründbarkeit.
Pflicht – je KI-Empfehlung ein dokumentierter Entscheid im Schema **Übernommen-weil / Teilweise-weil / Verworfen-weil**, mit Bezug zu Anforderungs-IDs. Das ist die KI-Entscheidungsspur in Sektion 10 «Reife». Eine Begründung ohne Kennung zählt nicht ([[53 VA 5.3 Abschluss-Check und Baseline V0.5]]).
Grenzen – Verantwortung für Inhalt und Korrektheit liegt vollständig beim Verfasser, auch bei KI-Nutzung. Ungekennzeichnetes Übernehmen aus jeglicher Quelle (inkl. KI) ist unzulässig. Keine personenbezogenen oder vertraulichen Daten in externe KI-Dienste.

## Die zehn Sektionen

Gliederung und Prüffragen aus [[06 Das Pflichtenheft - was hineingehoert]]. Wer die Prüffrage nicht beantworten kann, ist noch nicht fertig. Dieselbe Gliederung, nach der bewertet wird.

**1 Vision und Stakeholder.** 1–2 Sätze zum angestrebten Zustand: welchen Nutzen für wen, ohne Funktionsliste. Stakeholder mit je einem Satz Kerninteresse, auch die nicht nutzenden (Betrieb, Aufsicht, Zulieferung).
Prüffrage – Steht in der Vision eine konkrete Funktion? Dann ist es keine Vision. Und: Wer könnte das Vorhaben stoppen?

**2 Funktionale Anforderungen.** Ein Satz je Anforderung, fortlaufende Kennung (A-001 …), Art als eigener Wert, Quelle. Das Wort «und» ist der zuverlässigste Hinweis auf zwei versteckte Anforderungen.
Prüffrage – Lässt sich zu jeder sagen, wer sie gefordert hat und woran man die Erfüllung erkennt?

**3 Nicht-funktionale Anforderungen.** Antwortzeit, Verfügbarkeit, Bedienbarkeit, Sicherheit, Wartbarkeit — brauchbar erst mit Kontext, Messgrösse und Schwelle: unter welcher Last, gemessen woran, ab welchem Wert verletzt.
Prüffrage – Könnten zwei Personen unabhängig messen und zum selben Urteil kommen?

**4 Glossar.** Fachbegriffe der Domäne mit Definition. Ein Begriff, eine Bedeutung, durchgehend — Synonyme zusammenführen, nicht nebeneinander führen.
Prüffrage – Kommt ein Begriff im Text vor, der im Glossar fehlt — oder umgekehrt?

**5 Use Cases und Szenarien.** Auslöser, Vorbedingung, Hauptablauf, mindestens ein Alternativ- oder Fehlerablauf, Ergebnis. Mindestens einer vollständig ausgeschrieben, die übrigen als Übersicht. (Für die Note siehe Rubrik: 2 Punkte verlangen zwei vollständige UCs plus Slice-Identifikation und ein UC-Diagramm.)
Prüffrage – Steht im Hauptablauf, was das System tut — oder nur, was die Person tut?

**6 Akzeptanzkriterien.** Given–When–Then: Vorbedingung, genau eine Aktion, ein beobachtbares Ergebnis.
Prüffrage – Könnten zwei Personen denselben Durchlauf beobachten und gegenteilig urteilen? Dann fehlt im «Then» etwas Beobachtbares.

**7 Modelle und Architekturentscheid.** Übergang Problem- → Lösungsraum: statische und dynamische UML-Modelle (Klassen-, Sequenz-, Zustands-, Aktivitätsdiagramm) plus ein begründeter Architekturentscheid mit Kriterien und einer verworfenen Alternative. PlantUML oder Mermaid ausdrücklich zugelassen.
Prüffrage – Sind die Klassen aus den Anforderungen abgeleitet — und findet sich jede Operation als Verantwortung wieder?

**8 Verfolgbarkeit und Baselines.** Die Spur von der Stakeholder-Erwartung über Anforderung und Use Case bis zu Akzeptanzkriterium und Testidee. Dazu ein Änderungsprotokoll: was wann warum.
Prüffrage – «Wir streichen eine Anforderung — was fällt weg?» Beantwortet die Matrix das in Sekunden?

**9 Einführung und Betrieb.** Pilot- und Roll-out-Kriterien, Stabilisierungsschwellen, Übergabeinhalte für Betrieb, Support und Fachabteilung. Das sind Anforderungen wie alle anderen, mit Kennung ([[52 VA 5.2 Einführung und Betrieb spezifizieren]]).
Prüffrage – Weiss der Betrieb aus dem Dokument, was er am Tag nach der Einführung tun muss?

**10 Reife.** Selbstbeurteilung: was abgeschlossen ist, was bewusst offen bleibt und warum. Dazu die KI-Entscheidungsspur — übernommen / verworfen, je mit einem Satz Begründung.
Prüffrage – Können Sie zu jeder offenen Stelle sagen, warum sie offen ist und was nötig wäre, sie zu schliessen?

## Hinweise aus der PVA, nach Kapitel

Je Hinweis die Quelle als Wikilink. Folien von Block 5 lagen in Moodle am 26.11.2026 noch nicht vor (Ordner Materialien PVA 5 leer).

### 1 Vision und Stakeholder

Vision besteht drei Prüfungen – Wirkung (nicht Funktion), Problem vor Lösung, offene Annahmen offenlegen. Geoffrey-Moore-Angebot: Für ⟨Wer⟩ mit ⟨Bedürfnis⟩ ist ⟨Produkt⟩ ein ⟨Kategorie⟩, das ⟨Wert⟩ — anders als ⟨Alternative⟩. ([[SWEM_Block_1_Praesenzfolien.pdf]], Folie «Die Vision schärfen»; [[15 PVA 1 Programm]], Übung 1)
Stakeholder-Map – nach Einfluss × Interesse ordnen: zufrieden halten, eng einbinden, beobachten, informieren. Auch wer nicht nutzt, aber stoppen kann. In Block 1 genügt die Liste; die Map mit Haltung kommt in Block 2. Die Rubrik verlangt für 2 Punkte die Map mit Einfluss × Interesse plus Systemkontext mit Annahmen und Randbedingungen.
Kontextdiagramm – was das System ist und was über die Grenze fliesst, bevor Sätze über «das System» entstehen. ([[SWEM_Block_2_Praesenzfolien.pdf]]; [[24 PVA 2 Programm]])
Personas – Akteure sind Gruppen; entscheiden lässt sich an einzelnen Menschen. ([[SWEM_Block_2_Praesenzfolien.pdf]])
V0.1 in der Präsenz – Vision, mindestens vier Stakeholder, je ein Punkt zu Kontext, Randbedingung und Qualitätsziel sowie die erste Zerlegung; Version und Datum festhalten. ([[15 PVA 1 Programm]], Übung 4)

### 2 Funktionale Anforderungen

Ein Satz, eine Aussage, eine Kennung, Art in eigener Spalte, Quelle. SOPHIST-Schablone als eine zulässige Form neben User Story. ([[SWEM_Block_2_Praesenzfolien.pdf]]; [[07 Arbeitshilfen fuer die Semesterarbeit]])
Mindestzahl für die Note – unter 6 FA oder ohne IDs ergibt 0 Punkte. Selbstkontrolle vor Block 3: mindestens sechs FA, vier Qualitätsanforderungen und eine Randbedingung. ([[⭐️ 25 NA 2.1 Pflichtenheft konsolidieren]])
Kein Implementierungs-Vorgriff – «wird in einer Datenbanktabelle abgelegt» ist Anti-Pattern 4.
Offene Anforderungen kenntlich machen – eine offene Stelle, die als offen dasteht, ist kein Mangel; eine, die als geklärt aussieht, schon.

### 3 Nicht-funktionale Anforderungen

Schwelle, Messmethode, Last- oder Kontextangabe — sonst schwammig («performant», «intuitiv», «robust»). Für 2 Punkte mindestens 4 NFA, binär prüfbar.
Mindestens ein NFA-Akzeptanzkriterium in GWT für 2 Punkte bei den Akzeptanzkriterien. In PVA 5, Übung 3: bei Qualitätsanforderungen liegt die Schwierigkeit fast immer im Then. ([[54 PVA 5 Programm]])

### 4 Glossar

Domänenscharf, keine Lexikon-Einträge. Für 1 Punkt mindestens 8 Begriffe, für 2 Punkte mindestens 10, und die Bezeichner müssen in Anforderungen, Use Cases und Modellen durchgängig gleich verwendet werden.
Selbstkontrolle V0.2 – mindestens acht Begriffe, die in den Texten auch so verwendet werden.

### 5 Use Cases und Szenarien

Cockburn-Konvention: Hauptszenario und Alternative. Hauptablauf muss sagen, was das System tut, nicht nur die Person.
Rubrik 1 Punkt – UC-Diagramm mit 5–7 UCs, mindestens 1 UC ausformuliert.
Rubrik 2 Punkte – Diagramm sauber, mindestens 2 UCs vollständig mit Alternativen und Slice-Identifikation.
Selbstkontrolle V0.3 – zwei ausgeschriebene Use Cases, jeder mit Anforderungskennungen verknüpft. ([[35 NA 3.1 Pflichtenheft konsolidieren, Baseline V0.3]])
Drei Sichten müssen zusammenpassen – Klasse, Aktivität/Zustand, Sequenz; PVA 4 zeigt am Beispiel UC-03, dass sie schnell auseinanderlaufen. ([[SWEM_Block_4_Folien.html]], Folie 26)

### 6 Akzeptanzkriterien

Given = Vorbedingung, When = genau eine Aktion, Then = beobachtbares Ergebnis. «wird korrekt verarbeitet» ist keine Aussage. ([[07 Arbeitshilfen fuer die Semesterarbeit]], Abschnitt 4)
Für 2 Punkte – mindestens 3 GWT, davon mindestens 1 zu einer NFA, plus durchgängige Trace-Links zu Anforderungs-IDs.
PVA 5 – jedes Kriterium zweimal lesen: einmal als Stakeholder (beschreibt das, was ich brauche?), einmal als Prüfperson (kann ich daraus einen Test bauen?). ([[54 PVA 5 Programm]], Übung 3)

### 7 Modelle und Architekturentscheid

Sektion 7 ist die einzige mit einem Fuss im Lösungsraum. Massstab der Folie: so viel Lösung, dass der Auftraggeber prüfen kann, ob die Lösung die Anforderungen trägt. Nicht mehr. Nicht hinein: Code-Klassen, Datenbankschema, Technologie im Detail. Hinein: Modelle, Bauplan, Lösungsskizze, Entscheid mit verworfener Alternative. ([[SWEM_Block_4_Folien.html]], Folien 5, 37, 38)
Drei Perspektiven – Struktur (Klassendiagramm), Interaktion (Sequenzdiagramm), Verhalten (Aktivitäts- oder Zustandsdiagramm). Für 2 Punkte alle drei, konsistent und notationskorrekt.
ADR – vier Felder: Kontext, Entscheidung, Alternative, Konsequenzen (im Guten wie im Schlechten). Eine Alternative, die offensichtlich schlechter ist, zählt nicht. ([[43 VA 4.3 Architektursicht und begründete Entscheidung]]) Die Rubrik-Formulierung «Konsequenzen mit 4 Kriterien» ist mehrdeutig: sie kann die vier Felder meinen oder zusätzlich vier Bewertungskriterien in den Konsequenzen.
Architektursicht – mindestens drei Komponenten oder Pakete, zwei Schnittstellen so beschrieben, dass ein fremdes Team sie nutzen könnte (Operation, Daten grob hinein und heraus, Zweck).
CRC-Karten – Class · Responsibilities · Collaborators; Zuständigkeit als Tätigkeit («prüft», «erzeugt»), nicht als Datentopf. ([[07 Arbeitshilfen fuer die Semesterarbeit]], Abschnitt 3)
Abweichungsliste – Modell gegen Text, mindestens fünf Fundstellen, je mit Entscheid behoben / offen / bewusst so. «Übersehen» gilt ab V0.4 nicht mehr. ([[45 NA 4.1 Modelle ins Pflichtenheft, Baseline V0.4]])

### 8 Verfolgbarkeit und Baselines

Stufe 1 (ab Block 3) – Stakeholder-Bedarf · Anforderung (ID) · Use Case · Akzeptanzkriterium · offene Prüfnotiz.
Stufe 2 (ab Block 5) – zusätzlich Testidee und Teststufe. Teststufe: die kleinste Ebene, auf der sich die Zusage vollständig nachweisen lässt. Prüffrage: Was wüssten Sie nicht, wenn dieser Test eine Stufe tiefer liefe? ([[07 Arbeitshilfen fuer die Semesterarbeit]], Abschnitt 2)
Stufen – Unit (eine Klasse oder Methode, isoliert) · Integration (zwei oder mehr Komponenten und der Vertrag dazwischen) · System (gesamte Anwendung, End-to-End) · Akzeptanz (Sicht der Stakeholder, sie fällen das Urteil).
Selbstkontrolle V0.3 – mindestens sechs Zeilen; VA 5.1 verlängert auf mindestens zehn. Rubrik 1 Punkt: mindestens fünf Zeilen plus Baselines V0.1–V0.5; 2 Punkte: vollständige Matrix und Baselines V0.1–V1.0 mit Commit-Hashes und sauberem Änderungsprotokoll.
Baseline festschreiben – benannte Fassung mit Datum, wiederauffindbar. Der Wert liegt im Änderungsprotokoll: es zeigt, dass Entscheidungen getroffen und revidiert wurden — genau das, was in «Reife» bewertet wird. ([[06 Das Pflichtenheft - was hineingehoert]]; [[SWEM_Block_3_Praesenzfolien.pdf]], Folie «Baseline V0.3 — einfrieren»)

### 9 Einführung und Betrieb

Eigene Anforderungen mit Kennung, nicht ein Anhang ohne IDs. ([[52 VA 5.2 Einführung und Betrieb spezifizieren]])
Inhaltlich – wann der Pilot gelungen ist (messbar oder beobachtbar; mit wem, wie lange); Roll-out-Reihenfolge mit Begründung; Stabilisierungsschwelle und Abbruchkriterium; was Betrieb, Support und Fachabteilung aus dem Dokument brauchen.
Für 2 Punkte – mindestens 3 Lieferobjekte, differenziert für die drei Empfänger, Übergabe-Reife dokumentiert.

### 10 Reife

Selbstbeurteilung in vier Absätzen: Stärken, Schwächen, bewusst offene Stellen, Weiterlernziele — so geschrieben, dass jemand im Folgemodul (SWEA) damit weiterarbeiten kann. ([[53 VA 5.3 Abschluss-Check und Baseline V0.5]])
Abschluss-Checkliste – drei Zustände: ok · offen mit Begründung · nicht relevant mit Begründung. Nur bei «ok» darf die Begründung fehlen. Eine Liste mit ausschliesslich grünen Haken wurde nicht bearbeitet. Mindestens eine begründet offene Stelle ist der Normalfall.
KI-Spur – Schema und Anforderungs-IDs, sonst zählt der Eintrag nicht.
PVA 5 Audit – fünf fremde Anforderungen gegen die Kriterien der einzelnen Anforderung (adäquat, notwendig, eindeutig, vollständig, verständlich, prüfbar) und die Menge als Arbeitsprodukt (konsistent, nicht redundant, vollständig, modifizierbar, verfolgbar, konform). Walkthrough gegen Inspektion vergleichen. Befunde einarbeiten oder auf die Liste mit Zuständigkeit und Termin setzen; prüfen, ob die drei Korrekturen aus Auftrag 3 noch die richtigen sind. ([[54 PVA 5 Programm]])

### Anti-Patterns und Review (quer)

Sechs Anti-Patterns aus den Arbeitshilfen, ab Block 5 systematisch: 1 schwammiges Wort · 2 fehlender Kontext · 3 zwei Anforderungen, ein Satz · 4 Vorgriff auf die Umsetzung · 5 Negation · 6 unklarer Akteur. Schnellster Fund: im Dokument nach «und» suchen. Ein markiertes Muster ist erst ein Befund, wenn daneben steht, wie die Anforderung stattdessen lauten müsste. Kennung bleibt bei Neuformulierung unverändert. ([[07 Arbeitshilfen fuer die Semesterarbeit]]; [[51 VA 5.1 Von der Anforderung zur Prüfung]])
Review-Checkliste IREB – eindeutig, prüfbar, vollständig, konsistent, notwendig, verfolgbar. Adäquatheit und Verständlichkeit fehlen bewusst: die prüft man durch Rückfragen bei Stakeholdern. Dreistufig 🟢 / 🟡 / 🔴, eine Anforderung nach der anderen, nicht das Dokument als Ganzes. Spalten lesen: eine ganze Spalte in Gelb und Rot ist ein Muster.

## Baseline-Geschichte

Aus [[06 Das Pflichtenheft - was hineingehoert]], den Nachbereitungen und den PVA-Programmen. Baselines wirklich festschreiben, nicht nur am Ende eine Fassung abgeben.

| Nach | Baseline | Was dazukommt bzw. festgeschrieben wird | Quelle |
|---|---|---|---|
| PVA 1 | V0.1 | Vision, Stakeholder, Vorgehensannahme, erste Zerlegung, Artefakt-Roadmap; in der Präsenz mindestens vier Stakeholder plus je ein Punkt zu Kontext, Randbedingung und Qualitätsziel | [[15 PVA 1 Programm]], [[16 NA 1.1 Kontext und Artefakt-Roadmap]] |
| PVA 2 | V0.2 | Glossar; Anforderungstabelle mit Kennung, Art und Quelle; Stakeholder-Map; offene Fragen kenntlich; Änderungsnotiz | [[⭐️ 25 NA 2.1 Pflichtenheft konsolidieren]], [[24 PVA 2 Programm]] |
| PVA 3 | V0.3 | Use Cases mit Abläufen, Akzeptanzkriterien, erste Verfolgbarkeit, Review-Protokoll, Fertigkriterien (DoR/DoD); ab hier ist der Stand die Bezugsgrösse für Änderungen | [[35 NA 3.1 Pflichtenheft konsolidieren, Baseline V0.3]], [[SWEM_Block_3_Praesenzfolien.pdf]] |
| PVA 4 | V0.4 | Modelle in UML (drei Perspektiven), Bauplan, Lösungsskizze, ADR mit verworfener Alternative, Abweichungsliste Modell gegen Text | [[45 NA 4.1 Modelle ins Pflichtenheft, Baseline V0.4]], [[SWEM_Block_4_Folien.html]] Folie 43 |
| PVA 5 / VA 5.3 | V0.5 | Qualitäts-Audit, Testideen mit Teststufe, Einführung und Betrieb, Abschluss-Checkliste, Selbstbeurteilung, KI-Review auf Testbarkeit; danach nur noch an den drei Korrekturen arbeiten | [[53 VA 5.3 Abschluss-Check und Baseline V0.5]], [[54 PVA 5 Programm]] |
| NA 5.1 | V1.0 | Offene Stellen geschlossen oder begründet; drei Korrekturen erledigt oder ersetzt; Kette durchgeprüft (mind. drei Fundstellen); Selbstbeurteilung nachgeführt; Änderungsprotokoll abgeschlossen; Abgabekommentar | [[55 NA 5.1 Pflichtenheft abschliessen - Baseline V1.0 und Abgabe]] |

Folie Block 4, 43: V0.3 = geprüfte Spezifikation, V0.4 = Lösungsentwurf, V0.5 = gesetzt vor Block 5, V1.0 = Abgabe. SWEA baut später auf der Lösungsskizze auf.

## Offene Punkte

Nur aus den Anforderungen abgeleitet, nichts als erledigt markiert. Stand gegen die Rubrik und gegen den Auftrag V1.0 prüfen.

- [ ] Outcome-Vision ohne Funktionen; Stakeholdermap mit Einfluss × Interesse; Systemkontext mit Annahmen und Randbedingungen
- [ ] Mindestens 6 FA, konsistente IDs, je eindeutig und einzeln prüfbar, ohne Implementierungs-Vorgriff, mit Quelle und Art
- [ ] Mindestens 4 NFA mit Schwelle, Messmethode und Last- oder Kontextangabe, binär prüfbar
- [ ] Domänenscharfes Glossar mit mindestens 10 Begriffen, Bezeichner durchgängig in Anforderungen, Use Cases und Modellen
- [ ] UC-Diagramm (5–7 Use Cases); mindestens 2 UCs vollständig (Hauptszenario, Alternativen, Slice-Identifikation)
- [ ] Mindestens 3 Akzeptanzkriterien in GWT, davon mindestens 1 zu einer NFA, mit Trace-Links zu Anforderungs-IDs; Then beobachtbar
- [ ] Drei UML-Perspektiven (Struktur, Interaktion, Verhalten), konsistent und notationskorrekt, im Text eingebettet
- [ ] ADR vollständig: Kontext, Entscheidung, ernsthafte Alternative, Konsequenzen
- [ ] Architektursicht mit mindestens 3 Komponenten und 2 beschriebenen Schnittstellen; Lösungsskizze ohne Code, Schema oder Technologie-Detail
- [ ] Abweichungsliste Modell gegen Text, mindestens 5 Fundstellen mit Entscheid
- [ ] Trace-Matrix vollständig (Stufe 2: Anforderung · Use Case · AK · Prüfidee · Teststufe), Probe «was fällt weg, wenn wir A-x streichen»
- [ ] Baselines V0.1 bis V1.0 nachvollziehbar, Änderungsprotokoll sauber; für 2 Punkte laut Rubrik inkl. Commit-Hashes
- [ ] Einführung und Betrieb als Anforderungen mit Kennung: Pilot, Roll-out, Stabilisierung/Abbruch, Übergabe an Betrieb · Support · Fachabteilung (mindestens 3 Lieferobjekte, differenziert)
- [ ] Abschluss-Checkliste mit den drei Zuständen, mindestens eine begründet offene Stelle
- [ ] Selbstbeurteilung nachgeführt (Stärken · Schwächen · bewusst offen · Weiterlernziele), keine zweite Fassung
- [ ] KI-Entscheidungsspur im Schema Übernommen-weil / Teilweise-weil / Verworfen-weil, jede Zeile mit Anforderungs-ID
- [ ] Drei Korrekturen aus VA 5.3 bzw. die in PVA 5 an ihre Stelle getretenen, je ein Satz im Änderungsprotokoll
- [ ] Liste aus der Präsenz abgearbeitet oder bewusst offen mit Begründung, wer es wann täte
- [ ] Letzter Durchgang der Kette, mindestens drei Fundstellen mit Entscheid; Ränder aus Block 2 mitgeprüft
- [ ] MVP-Zuschnitt noch erkennbar (erste Ausbaustufe vs. später)
- [ ] Eine Handvoll Anforderungen gegen die Review-Checkliste und die sechs Anti-Patterns geprüft
- [ ] Baseline V1.0 mit Versionsnummer, Datum und Abgabekommentar
- [ ] Endabgabe als PDF in der Moodle-Aufgabe, eine Datei für die Gruppe

## Quellen

### Moodle und Modulplan

- [[01 Modulplan]] — [PDF im Kursordner](https://drive.google.com/file/d/1yXRWEqHAryiWxT4OsIemmy-dBz8x6KqX/view), Moodle https://moodle.ffhs.ch/mod/ffhssyllabus/view.php?id=5365547
- [[05 Leistungsnachweis]] — https://moodle.ffhs.ch/mod/page/view.php?id=5365551
- [[06 Das Pflichtenheft - was hineingehoert]] — https://moodle.ffhs.ch/mod/page/view.php?id=5386541
- [[07 Arbeitshilfen fuer die Semesterarbeit]] — https://moodle.ffhs.ch/mod/page/view.php?id=5386542
- [[04 KI-Policy]] — https://moodle.ffhs.ch/mod/url/view.php?id=5365550
- [[02 Literatur]] — https://moodle.ffhs.ch/mod/page/view.php?id=5365548
- [[08 Gruppenwahl Semesterarbeit]] — Gruppe Semesterarbeit 4
- [[03 Urheberrecht und Datenschutz]]
- Abgabe mit Rubrik: [[55 NA 5.1 Pflichtenheft abschliessen - Baseline V1.0 und Abgabe]] — https://moodle.ffhs.ch/mod/assign/view.php?id=5365624

### Aufträge entlang der Baselines

- [[11 VA 1.1 Projektgruppe und Semesterarbeit-Thema]] · Arbeit: [[Projektgruppe und Semesterarbeit-Thema]]
- [[16 NA 1.1 Kontext und Artefakt-Roadmap]]
- [[23 VA 2.3 Glossar, Anforderungen und KI-Review]]
- [[⭐️ 25 NA 2.1 Pflichtenheft konsolidieren]]
- [[32 VA 3.2 Use Cases und Akzeptanzkriterien]]
- [[33 VA 3.3 Reviews, Fertigkriterien und Verfolgbarkeit]]
- [[35 NA 3.1 Pflichtenheft konsolidieren, Baseline V0.3]]
- [[42 VA 4.2 UML-Diagramme aus Ihrer Zerlegung]]
- [[43 VA 4.3 Architektursicht und begründete Entscheidung]]
- [[45 NA 4.1 Modelle ins Pflichtenheft, Baseline V0.4]]
- [[51 VA 5.1 Von der Anforderung zur Prüfung]]
- [[52 VA 5.2 Einführung und Betrieb spezifizieren]]
- [[53 VA 5.3 Abschluss-Check und Baseline V0.5]]

### PVA-Programme und Folien

- [[15 PVA 1 Programm]] · [[SWEM_Block_1_Praesenzfolien.pdf]]
- [[24 PVA 2 Programm]] · [[SWEM_Block_2_Praesenzfolien.pdf]]
- [[34 PVA 3 Programm]] · [[SWEM_Block_3_Praesenzfolien.pdf]]
- [[44 PVA 4 Programm]] · [[SWEM_Block_4_Folien.html]]
- [[54 PVA 5 Programm]] — Folien Block 5 in Moodle am 26.11.2026 noch nicht vorhanden

### Literatur (Moodle-Nummern)

- [1] Pohl / Rupp (2021): *Basiswissen Requirements Engineering*, 5. Aufl., dpunkt, ISBN 978-3-86490-814-9 — [[Pohl-Basiswissen Requiremens Engineering.pdf]]. Forum: im FFHS-O'Reilly-Konto nicht mehr verfügbar, privat organisieren, PDF empfohlen (Werner Schäfer, 09.08.2026).
- [2] IREB: CPRE Foundation Level, Lehrplan, Handbuch, Glossar, Übungsprüfung — im Vault [[cpre_foundationlevel_handbook_de_v1.3.3.pdf]] und [[cpre_foundationlevel_syllabus_de_v.3.3.0.pdf]]; im Moodle-Materialienordner Block 1 lag am 26.11.2026 die Handbuchfassung v1.3.1.
- [3] Metzner (2020): *Software-Engineering — kompakt*, Hanser, ISBN 978-3-446-46365-3 — [[Metzner-Software Engineering.pdf]]
- Zur Vertiefung [4] Jackson, *Problem Frames* (optional). Zur weiteren Lektüre [5] Scrum Guide, [6] PlantUML, [7] Mermaid. Details: [[02 Literatur]].

### Eigenes Arbeitsdokument

- [[(ignore)WorkToDate-Pflichtenheft Matchball]] — unangetastet, das ist die Abgabe, nicht dieser Auftrag.

## Tipps aus Forum

12 Threads im Modulforum und in News, Stand 26.11.2026. Doppelte Seitenexporte bereinigt. Die meisten Beiträge sind organisatorisch (Themenwahl Kurzreferat, Verspätung, fremde Projektanmeldungen, Freischalten der PVA-4-Folien, Modulevaluation). Hier nur, was die Semesterarbeit oder ihre Rahmenbedingungen betrifft.

**Abgabe als Markdown** — Lukas Meier, Student, Dienstag 18.08.2026, 17:28 (Europe/Zurich). [Thread](https://moodle.ffhs.ch/mod/forum/discuss.php?d=311153). In den (Zwischen-)Abgaben steht, eine Abgabe könne als Markdown erfolgen; der Upload-Dialog akzeptiert nur Word/PDF. Unbeantwortet. Für die benotete Endabgabe verlangt die Aufgabe ohnehin PDF. Bis eine Dozentenantwort vorliegt: Endfassung als PDF einreichen.

**Gruppe anmelden** — Nicolas Coffez, Mittwoch 19.08.2026, 00:11 (Europe/Zurich). [Thread](https://moodle.ffhs.ch/mod/forum/discuss.php?d=311214). Thema und Solo-Gruppe Matchball sind im Forum sichtbar, wie Auftrag 0 verlangt. Keine Dozentenantwort nötig; andere Gruppen haben sich im selben Thread eingetragen.

**Buch: Basiswissen Requirements Engineering** — Noel Edattale, 09.08.2026, 14:58; Antwort Werner Schäfer (Dozent), Sonntag 09.08.2026, 21:15 (Europe/Zurich). [Thread](https://moodle.ffhs.ch/mod/forum/discuss.php?d=309801). Das Lehrbuch [1] ist im FFHS-O'Reilly-Konto nicht mehr sichtbar; privat organisieren, PDF-Version empfohlen. Im Vault liegt eine Kopie unter Lehrmittel.

**Zertifizierungsprüfung** — Werner Schäfer (Dozent), Dienstag 03.11.2026, 07:41 (Europe/Zurich). [News](https://moodle.ffhs.ch/mod/forum/discuss.php?d=320839). CPRE-FL am 22. Januar 2027, 15:00 (Europe/Zurich); Einladung der Zertifizierungsstelle 1–2 Wochen vorher per E-Mail. Betrifft nicht die Semesterarbeit, aber den Modulabschluss.

**Begrüssung** — Werner Schäfer, News-Forum. Semesterarbeit (Pflichtenheft, 60 %) ist der rote Faden; Gruppe 1–3 Personen, fiktives oder Alltagsbeispiel genügt; Auftrag 0 in der Vorbereitung zu Block 1. [News](https://moodle.ffhs.ch/mod/forum/discuss.php?d=308313).

Nicht aufgenommen, weil ohne Bezug zur Pflichtenheft-Abgabe: Themenwahl Kurzreferate (d=309190), Verspätung (d=311561), Unklarheit Kurzreferat Termin (d=313818), fremde Themen IT-Service-Desk und Kino-Gastro, Folien zu PVA 4 (Freischaltung erledigt), Publikation der Modulevaluation.

## Wo die Quellen voneinander abweichen

1. **Endformat.** Aufgabe V1.0: PDF. Viele Zwischenaufträge: PDF oder Markdown oder Textfeld. Forum 18.08.2026: Upload nur Word/PDF, unbeantwortet. Für V1.0 PDF verwenden.
2. **Stückzahlen.** Der Kapiteltext in [[06 Das Pflichtenheft - was hineingehoert]] nennt oft keine Minima («mindestens einer» beim Use Case). Die Rubrik und die Selbstkontrollen der NAs tun es (FA ≥ 6, NFA ≥ 4, Glossar ≥ 8 / ≥ 10, UC-Diagramm 5–7, 2 vollständige UCs für 2 Punkte, ≥ 3 GWT, Trace ≥ 5 bzw. vollständig, Einführung ≥ 2 / ≥ 3 Lieferobjekte). Für die Note gilt die Rubrik.
3. **Use Cases.** Kapiteltext: mindestens einer vollständig. Selbstkontrolle V0.3 und Rubrik-Stufe 2: zwei vollständig, plus Slice-Identifikation und Diagramm.
4. **Kriteriennamen.** Leistungsnachweis: «Vision & Stakeholder», «NFA». Abgabetext: «Qualitätsanforderungen». Rubrik: «Vision · Stakeholder · Kontext» und «Nicht-funktionale Anforderungen (NFA)». Inhaltlich dieselbe Sektion 3.
5. **Commit-Hashes.** Nur die Rubrik verlangt für 2 Punkte bei Traceability «Baselines V0.1 bis V1.0 mit Commit-Hashes». Kapiteltext und NAs sprechen von Version, Datum und Änderungsprotokoll. Wer 2 Punkte anstrebt, die Hashes mitführen.
6. **«Konsequenzen mit 4 Kriterien»** in der ADR-Stufe 2. VA 4.3 verlangt vier Felder (Kontext, Entscheidung, Alternative, Konsequenzen). Unklar, ob «4 Kriterien» diese Felder sind oder vier Bewertungskriterien innerhalb der Konsequenzen.
7. **UML-Umfang.** Modulplan: «statischer und/oder dynamischer Aspekte in UML». Rubrik: für 2 Punkte alle drei Perspektiven; weniger als zwei Diagrammtypen ergibt 0 Punkte.
8. **Handbuch-Version.** Vault-Lehrmittel: CPRE-Handbuch v1.3.3. Moodle-Materialien Block 1 am 26.11.2026: v1.3.1.
9. **Frist als Datum.** Offiziell im Aufgabentext nur die Zwei-Wochen-Formel. Gesetzte Frist in den Notizen: 2026-12-24 (zuvor Vault-Frontmatter 2026-12-14).

## Was hier fehlt

- Ein Kalenderdatum der Abgabe, sichtbar in der Moodle-Aufgabe selbst.
- Präsensfolien Block 5 (Ordner in Moodle am 26.11.2026 leer); Hinweise zu PVA 5 daher nur aus dem Programm und den VA/NA-Texten.
- Eine Dozentenantwort auf die Markdown-gegen-PDF-Frage im Forum.
- Die Klärung, was «Konsequenzen mit 4 Kriterien» in der ADR-Rubrik genau heisst.
- Ob «Commit-Hashes» wörtlich Git-Commits meint oder allgemein wiederauffindbare Versionsmarken.
