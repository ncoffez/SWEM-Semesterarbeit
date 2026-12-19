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
A-001 ist geschlossen. Ich habe einen Use Case und ein Akzeptanzkriterium zur Prüfung der Zugangsdaten ergänzt und die Testidee darauf ausgerichtet.

### 10.1.2 A-005 Partie abbrechen
A-005 ist geschlossen. Akzeptanzkriterium und Testidee prüfen die Übertragung an einen gleichwertigen Spieler, und der Use Case sagt das in einem Satz.

### 10.1.3 A-006 Partiedetails
A-006 ist geschlossen. Akzeptanzkriterium und Testidee prüfen die Anzeige und dass die ELO nach der Meldung beider Spieler aktualisiert wird.

### 10.1.4 A-009 ELO-Abstand
A-009 ist geschlossen. In Kapitel 5 steht ein kurzer Use Case Partiesuche zur Schwelle von 200 ELO-Punkten, passend zum Kriterium.

## 10.2 Selbstbeurteilung
Das Vorhaben wie es in diesem Pflichtenheft geschildert ist, ist eine Vereinfachung der tatsächlichen Komplikationen, welche in einem solchen Vorhaben auftreten werden. Schwach ist das Dokument hinsichtlich Datenstruktur, exaktem Ablauf besonders in Randsituationen, geplant wurde vor allem der Schönwetterfall und eine vertiefte Analyse der möglichen Szenarien und Race-Conditions wäre zur erfolgreichen Umsetzung des Projekts essenziell. 

Die Tiefe mit welcher die App geplant ist erscheint mir beim Gegenlesen als ziemlich oberflächlich. Die Menge an Funktionalitäten sowie der Userflow durch die App ist nicht exakt definiert und bei der Umsetzung müsste dies genauer betrachtet werden. Auch die Annahme, dass die App nur mit einer einzigen Hallen in die Produktion übergehen kann, erscheint mir als ambitioniert. Der Scope der potenziellen User ist für eine Hallen die örtlich gebunden ist ziemlich klein und ohne aktive Marketingkampagne würde die App vermutlich nicht den gewünschten Userwachstum erzielen, welcher für die korrekte Funktionsweise der App erforderlich ist. 

Stärken des Pflichtenhefts liegen in den Zusammenhängen, die mithilfe von Akzeptanzkriterien, funktionale und nicht-funktionale Anforderungen identifiziert werden konnten. Zudem hat das Pflichtenheft eine starke Vision und ein das Produkt, welches präsentiert wird ist durchaus marktfähig und könnte zum Erfolg kommen, wenn die Umsetzung sinnvoll durchgeführt wird. Zusätzlich ist die Skalierbarkeit von Matchball durchaus mit zu berücksichtigen, wenn die Matchball-App in der Lage ist mehrere Hallen zu unterstützen könnte hiermit die gesamte Stadt Bern, andere Grossstädte oder sogar landesweit eine einheitliche Plattform für Casual-Squash Spieler geboten werden, welche es in dieser Form noch nicht gibt. Auch international ist die Squash-Community gross und eine Selbstregistrierung für Hallenanbieter gäbe die Möglichkeit diese App in einem internationalen Format zu betreiben. Weiterlernen will ich, die Randsituationen und Race-Conditions genauer zu fassen, weil bisher vor allem der Schönwetterfall geplant ist. A-001, A-005 und A-006 sind geschlossen, die Kette passt zur Anforderung.

## 10.3 Entscheidungsspur

**Übernommen-weil.** A-001, A-006 und A-009. Die Prüfung der Zugangsdaten, die Aktualisierung der ELO nach beiden Meldungen und der Abbruch bei mehr als 200 ELO-Punkten stehen im Use Case, im Kriterium und in der Testidee. Die Ketten waren offen, deshalb sind sie geschlossen.

**Teilweise-weil.** A-005. Kriterium und Testidee prüfen die Übertragung an einen gleichwertigen Spieler. Im Use Case steht das im Ergebnis. Die Schritte sagen nur das Abbrechen. Die Übertragung bleibt ein Satz, kein eigener Ablauf.

**Verworfen-weil.** A-006. Eine Prüfung des Spielstands durch die App oder durch den Hallenbetreiber übernehme ich nicht. Die App sieht die Partie nicht, und die Halle führt kein Ergebnis. Es bleibt bei der Meldung beider Spieler. 