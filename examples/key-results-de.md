# Responsible Engineering Credo — Mit beispielhaften Key Results

## Fundament

Wir übernehmen die volle Verantwortung für jede Zeile Code, die wir committen — unabhängig von ihrer Herkunft.

## Werte

- Verantwortbare Urheberschaft über anonyme Erzeugung
- Durchgesetzte über versprochene Qualität
- Vorhersagbares über angenommenes Verhalten
- Gewährleistete über versprochene Datenintegrität
- Persönliche Haftung über diffuse Verantwortung
- Informierte Zustimmung über stillschweigende Annahme

## Objectives & beispielhafte Key Results

### O1: Verantwortbare Urheberschaft

Kein Code erreicht Produktion, für den nicht eine identifizierbare Person die volle Verantwortung übernommen hat.

Beispielhafte KRs:
- Alle Commits sind kryptographisch signiert
- Jeder Merge Request hat eine nachvollziehbare Verantwortungskette (Autor, Reviewer, Approver)
- Kein Code wird ohne identifizierbaren Verantwortlichen in ein Release aufgenommen

### O2: Durchgesetzte Qualität

Kein Code geht in Produktion, der nicht alle organisatorischen und technischen Guardrails durchlaufen hat.

Beispielhafte KRs:
- Merge-Request-Policies sind technisch erzwungen (z.B. 2 Approver aus mindestens 2 Teams, vom Enterprise Admin konfiguriert, nicht durch Teamleiter umgehbar)
- Automatisierte QA-Baseline läuft vor jedem Merge (pre-commit hooks, statische Analyse, Security Scans, Fuzzing)
- Review-Regeln sind organisatorisch definiert und technisch durchgesetzt — nicht optional

### O3: Vorhersagbares Verhalten (Safety)

Das Verhalten des Systems ist vorhersagbar und die Vorhersagegenauigkeit ist quantifiziert.

Beispielhafte KRs:
- Für jeden Fehlermodus existiert eine dokumentierte Ausfallwahrscheinlichkeit
- Threat Modeling und Failure Mode Analysis sind vor Deployment durchgeführt
- Testszenarien decken definierte Betriebsgrenzen ab und die Abdeckung ist quantifiziert

### O4: Gewährleistete Datenintegrität (Security)

Die Datenintegrität und -hoheit ist gewährleistet und die Gewährleistung ist quantifiziert.

Beispielhafte KRs:
- Es ist nachweisbar, dass keine externen Daten als interne Daten eingeschleust werden können (Injection, Prompt Injection, Model Poisoning)
- Es ist nachweisbar, dass keine internen Daten unkontrolliert nach außen gelangen (Data Exfiltration)
- Die Gewährleistung wird regelmäßig durch Penetrationstests und Audits verifiziert

### O5: Persönliche Haftung

Die potenzielle Schadenwirkung — physisch, materiell und existenziell (einschließlich Erwerbsfähigkeit) — ist vor Deployment quantifiziert, versicherbar und von einer identifizierbaren Person akzeptiert. Diese Person ist bereit, ihren Anteil am verursachten Schaden merkantil oder sozial abzuleisten.

Beispielhafte KRs:
- Vor jedem Deployment existiert eine Risikoquantifizierung mit Schadenspotenzial in Personenanzahl und monetärem Äquivalent
- Das Risiko ist versicherbar — wenn keine Versicherung es tragen will, geht es nicht in Produktion
- Eine identifizierbare Person hat die Risikobewertung unterschrieben

### O6: Informierte Zustimmung

Der Nutzer kann vor Nutzung in verständlicher Form erfahren, welchen Risiken er sich aussetzt, und dem informiert zustimmen oder es ablehnen.

Beispielhafte KRs:
- Die Risikoquantifizierung aus O5 ist dem Nutzer in verständlicher Form zugänglich — nicht als 200-seitiges Legal-Dokument
- Ablehnung ist eine echte Option ohne Totalverlust der Funktionalität
- Der Nutzer kann einen menschlichen Fallback einfordern, wo die Domäne es erfordert
