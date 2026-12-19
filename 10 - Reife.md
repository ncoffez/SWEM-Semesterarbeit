---
projekt: Matchball
autor: Nicolas Coffez
baseline: V0.5, V1.0
was dazukommt:
  - Qualitäts-Audit · Testideen mit Teststufe · Einführung und Betrieb · Selbstbeurteilung
  - offene Stellen geschlossen oder begründet · Änderungsprotokoll abgeschlossen
auftrag:
  - "[[moodle/Moodle/53 VA 5.3 Abschluss-Check und Baseline V0.5|53 VA 5.3 Abschluss-Check und Baseline V0.5]]"
---
## 10.1 Qualitäts-Audit
### 10.1.1 A-001 Anmeldung
Für A-001 habe ich keinen Use Case und kein Akzeptanzkriterium, die Testidee prüft die erfolgreiche Anmeldung mit Profil innert 5 Sekunden, und das passt nicht zur Prüfung der Zugangsdaten. Ich lasse das bewusst offen, weil Use Case und Akzeptanzkriterium fehlen und die Testidee die Zugangsdaten nicht prüft.

### 10.1.2 A-005 Partie abbrechen
A-005 ist vorgeschlagen und verlangt die Übertragung an einen gleichwertigen Spieler, der Use Case nennt einen neuen Gegenspieler nur als Alternative, und Akzeptanzkriterium wie Testidee prüfen Information und Storno, das passt nicht. Ich lasse das bewusst offen, weil die Übertragung nur als Alternative im Use Case steht und noch nicht akzeptiert ist.

### 10.1.3 A-006 Partiedetails
Bei A-006 passt mir der Ablauf zur beendeten Partie, weil dort die ELO nach der Meldung beider Spieler aktualisiert wird, Akzeptanzkriterium und Testidee prüfen nur das Anzeigen von Ergebnis und Partie und passen damit nicht zur Anforderung. Ich lasse das bewusst offen, weil Akzeptanzkriterium und Testidee das Anzeigen prüfen und nicht die Aktualisierung der ELO.

### 10.1.4 A-009 ELO-Abstand
Bei A-009 passen mir Schwelle, Akzeptanzkriterium und Testidee, sie prüfen den Fehler und die fortgesetzte Partiesuche bei mehr als 200 ELO-Punkten. Den Use Case lasse ich bewusst weg, weil in Kapitel 5 keine Partiesuche steht.

## 10.2 Selbstbeurteilung
Das Vorhaben wie es in diesem Pflichtenheft geschildert ist, ist eine Vereinfachung der tatsächlichen Komplikationen, welche in einem solchen Vorhaben auftreten werden. Schwach ist das Dokument hinsichtlich Datenstruktur, exaktem Ablauf besonders in Randsituationen, geplant wurde vor allem der Schönwetterfall und eine vertiefte Analyse der möglichen Szenarien und Race-Conditions wäre zur erfolgreichen Umsetzung des Projekts essenziell. 

Die Tiefe mit welcher die App geplant ist erscheint mir beim Gegenlesen als ziemlich oberflächlich. Die Menge an Funktionalitäten sowie der Userflow durch die App ist nicht exakt definiert und bei der Umsetzung müsste dies genauer betrachtet werden. Auch die Annahme, dass die App nur mit einer einzigen Hallen in die Produktion übergehen kann, erscheint mir als ambitioniert. Der Scope der potenziellen User ist für eine Hallen die örtlich gebunden ist ziemlich klein und ohne aktive Marketingkampagne würde die App vermutlich nicht den gewünschten Userwachstum erzielen, welcher für die korrekte Funktionsweise der App erforderlich ist. 

Stärken des Pflichtenhefts liegen in den Zusammenhängen, die mithilfe von Akzeptanzkriterien, funktionale und nicht-funktionale Anforderungen identifiziert werden konnten. Zudem hat das Pflichtenheft eine starke Vision und ein das Produkt, welches präsentiert wird ist durchaus marktfähig und könnte zum Erfolg kommen, wenn die Umsetzung sinnvoll durchgeführt wird. Zusätzlich ist die Skalierbarkeit von Matchball durchaus mit zu berücksichtigen, wenn die Matchball-App in der Lage ist mehrere Hallen zu unterstützen könnte hiermit die gesamte Stadt Bern, andere Grossstädte oder sogar landesweit eine einheitliche Plattform für Casual-Squash Spieler geboten werden, welche es in dieser Form noch nicht gibt. Auch international ist die Squash-Community gross und eine Selbstregistrierung für Hallenanbieter gäbe die Möglichkeit diese App in einem internationalen Format zu betreiben. Weiterlernen will ich, die Randsituationen und Race-Conditions genauer zu fassen, weil bisher vor allem der Schönwetterfall geplant ist. A-001, A-005 und A-006 lasse ich bewusst offen, weil die Kette dort noch nicht zur Anforderung passt. 