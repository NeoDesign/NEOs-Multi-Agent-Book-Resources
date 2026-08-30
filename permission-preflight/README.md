# Permission Preflight for Autonomous AI Agent Runs

Ein Permission Preflight ist ein vorbereitender Kontrolllauf vor einer unbeaufsichtigten oder zeitversetzten Agentenausführung. Er prüft, ob das KI-System nicht nur weiß, was es tun soll, sondern auch technisch und organisatorisch in der Lage ist, die vorgesehenen Aktionen auszuführen.

## Motivation

Ein typisches Problem beginnt mit einer fachlich vollständig geplanten Automation: Der Agent soll später selbstständig starten, Daten prüfen oder externe Änderungen vornehmen. Erst während dieses späteren Laufs erscheint jedoch eine Sicherheits-, Authentifizierungs- oder Berechtigungsabfrage. Der verantwortliche Mensch ist nicht verfügbar – und die vermeintlich autonome Automation steht still.

Der Permission Preflight verlagert diese Prüfung bewusst vor den autonomen Lauf. Vorhersehbare Barrieren sollen erkannt und notwendige Freigaben eingeholt werden, solange ein Mensch anwesend ist.

> Eine fachlich vollständige Automation ist nicht automatisch eine operativ ausführbare Automation.

## Wichtige Ebenen

### Connectivity

Ist das Zielsystem technisch erreichbar? Sind die erforderlichen Domains, Endpunkte und Netzwerkpfade verfügbar?

### Authentication

Existiert eine gültige und tatsächlich verwendbare Anmeldung, Session, API-Verbindung, ein Token oder ein Schlüssel? Eine theoretisch vorhandene Zugangsinformation genügt nicht; der geplante Authentifizierungspfad muss funktionieren.

### Authorization

Besitzt die verwendete Identität die benötigten Rechte für genau die geplante Aktion – beispielsweise Lesen, Schreiben, Veröffentlichen oder Erstellen einer Ressource?

### Trust

Sind Hostidentitäten, Zertifikatsketten, SSH-Hostschlüssel und andere Vertrauensbeziehungen sicher geprüft? Ein erreichbarer Server ist nicht automatisch ein vertrauenswürdiger Server.

### Action Approval

Ist die konkrete Zustandsänderung durch eine menschliche Anweisung autorisiert? Eine erfolgreiche Anmeldung ist keine Zustimmung zu einer Änderung.

### Content Approval

Ist der konkrete Inhalt für Übertragung oder Veröffentlichung freigegeben? Dazu gehören insbesondere Prüfungen auf Secrets, personenbezogene Daten, interne Informationen, Lizenz und Attribution.

### Execution Scope

Sind Zielsystem, Zielobjekt, Branch, Pfad, Sichtbarkeit und erlaubter Umfang eindeutig begrenzt? Der spätere Lauf darf diese Grenzen nicht eigenmächtig erweitern.

## Zielzustände

Ein Preflight endet mit genau einem der folgenden Ergebnisse:

- **`READY FOR UNATTENDED RUN`** – alle notwendigen Ausführungsketten und Freigaben wurden hinreichend validiert.
- **`READY WITH RESTRICTIONS`** – der Lauf ist nur innerhalb ausdrücklich dokumentierter Einschränkungen sicher ausführbar.
- **`NOT READY`** – mindestens eine notwendige Voraussetzung fehlt oder ist nicht ausreichend geklärt.

## Empfohlener Ablauf

1. Den vollständigen geplanten Ablauf einschließlich wahrscheinlicher Fallbacks rekonstruieren.
2. Für jede externe Aktion Connectivity, Authentication, Authorization, Trust, Action Approval, Content Approval und Scope prüfen.
3. Einen bevorzugten technischen Ausführungspfad festlegen und risikoarm testen.
4. Ein nach dem Least-Privilege-Prinzip begrenztes Permission Manifest erstellen.
5. Stop-Bedingungen und Graceful Degradation definieren.
6. Erst nach transparentem Preflight-Ergebnis und menschlicher Bestätigung den unbeaufsichtigten Lauf starten.

## Dateien dieses Pakets

- [`permission-preflight-prompt.md`](permission-preflight-prompt.md) – vollständiger Referenzprompt für einen Permission- und Execution-Preflight.
- [`permission-preflight-checklist.md`](permission-preflight-checklist.md) – kompakte, eigenständig nutzbare Checkliste.
- [`permission-manifest-template.yaml`](permission-manifest-template.yaml) – generisches maschinenlesbares Permission Manifest.
- [`examples/existing-repository-write.md`](examples/existing-repository-write.md) – einfacherer Fall: nächtliche Änderungen in einem bestehenden Repository.
- [`examples/new-repository-creation.md`](examples/new-repository-creation.md) – anspruchsvoller Fall: private Quelle, neues öffentliches Repository und Veröffentlichung.
- [`examples/supervisor-automation.md`](examples/supervisor-automation.md) – Überwachung eines Multi-Agenten-Systems mit Graceful Degradation.

## Nutzungshinweis

Die Materialien sind bewusst produkt- und projektneutral formuliert. Vor dem Einsatz müssen sie an das konkrete Zielsystem, das lokale Berechtigungsmodell, die verwendeten Authentifizierungsverfahren und die geltenden Sicherheitsanforderungen angepasst werden.
