---
projekt: Matchball
autor: Nicolas Coffez
baseline: V0.5
was dazukommt: Qualitäts-Audit · Testideen mit Teststufe · Einführung und Betrieb · Selbstbeurteilung
auftrag:
  - "[[moodle/Moodle/52 VA 5.2 Einführung und Betrieb spezifizieren|52 VA 5.2 Einführung und Betrieb spezifizieren]]"
---
## 9.1 Einführung
Bevor Matchball auf den Markt eingeführt werden kann, müssen erst einige Massnahmen eingeleitet werden. Die Datenbank, welche aktuell mit Testdaten befüllt ist, muss zurückgesetzt werden und die Testuser werden gelöscht. Somit beginnt die App mit einem Spielerstand von 0 Spielern und enthält nur noch echte Spieler. Die API-Anbindung zum System des Hallenbetreibers wird von Test auf Produktion umgestellt, damit die Buchungen zu tatsächlichen Reservationen im System führen. 

Die Registrierung mit Mailadresse, Google Konto und Apple Konto wird für die Spieler aktiviert. Damit können nun alle User der App ein eigenes Konto anlegen. Für Supportfälle wird die Sofortnachricht-Funktionalität aus der App verwendet. Die User können ein Anliegen direkt dem Support melden, die Benachrichtigung für diese Supportfälle wird auf mein persönliches Mail-Postfach geleitet, damit ich zeitnah reagieren kann. 

Die Produktive Version der App wird in den Apple-Store gepusht, dass die App im App Store erscheint. Danach wird Marketing betrieben und die App wird in einem Post auf x.com und auf reddit.com gepusht. Die App muss in den ersten Wochen einen starken Anstieg an Spieler haben, dass Matches überhaupt zustande kommen können. Nur wenn genügend Spieler in der App aktiv sind, wird diese auch nützlich. Zusätzlich wird eine lokale Zeitung kontaktiert, um eine Berichterstattung über diese App zu machen. Da das Zielpublikum sehr in der Region von Bern lokalisiert ist, ist lokale Werbung am zielführendsten, um echte Spieler für die App zu gewinnen. 

Periodische Meetings werden mit dem Hallenbetreiber vereinbart. Ziel ist es, die Entwicklung der Reservationen zu beobachten und allfällige Unstimmigkeiten in den erhaltenen Datensätze frühzeitig zu erkennen und zu beheben. 

Freunde, Squash-Bekanntschaften und Verwandte werden zur Nutzung der App animiert. Es ist wichtig, dass schnell eine möglichst grosse Menge an aktiven Spielern in der App tätig sind, dies wird künstlich durch diese Kontakte in die Höhe getrieben. Zusätzlich gibt dies die Möglichkeit von informellem Feedback durch die Verwandten und Freunde. Was klappt gut, wo gibt es noch Verbesserungspotenzial.

Für den Betrieb prüfe ich am Tag nach dem Start die Hallenbuchungen gegen die eigene Platzreservation.

Für den Support gehen Störungen an mein persönliches Mail-Postfach. Ich antworte innert 2h nach Erfassen der Supportmeldung.

Für die Fachabteilung gilt der Pilot, wenn Freunde eine Partie buchen und spielen. Ich breche ab, wenn eine bestätigte Partie ohne Court stattfindet. 

## 9.2 Betrieb
Für den Betrieb kontrolliere ich die Anzahl vereinbarter Partien täglich, um sicherzustellen, dass die App ein gesundes Wachstum entwickelt. In den ersten Wochen halte ich periodische Meetings mit dem Hallenbetreiber ab, um sicherzustellen, dass es keine Logikfehler im Spielworkflow gibt. Rückmeldungen des Hallenbetreibers setze ich zeitnah um, da er ein Schlüssel-Stakeholder im ganzen Vorhaben ist.

Für den Support gebe ich die erste Rückmeldung bei Supportanfragen innerhalb von zwei Stunden, damit der Kundendienst reaktiv wirkt und schnell Lösungen für die Probleme liefert, die zeitnah auftreten können.

Für die Fachabteilung prüfe ich mögliche Ausweitungen der App auf andere Hallen in der Region Bern nach einer Pilotphase von 4 Wochen und implementiere sie. Neue Spieler erhalten nach ihrer ersten absolvierten Partie die Aufforderung, eine Rückmeldung im App Store zu liefern, damit die App wertvolle Bewertungen erhält.