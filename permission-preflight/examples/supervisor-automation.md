# Praxisbeispiel: Supervisor-Automation für ein Multi-Agenten-System

## Szenario

Ein übergeordnetes KI-System überwacht nachts ein darunterliegendes Multi-Agenten-System. Es prüft beispielsweise alle 60 Minuten den Status, kontrolliert Review-Gates und setzt bereits vorhandene Abschlusswege fort.

Der Supervisor darf:

- bekannte Agenten- und Workflowzustände lesen,
- bestehende Review-Gates kontrollieren,
- freigegebene Abschlusswege innerhalb ihres vorhandenen Scopes fortsetzen,
- Blockaden und Abweichungen dokumentieren.

Der Supervisor darf nicht:

- neue Issues oder Arbeitsaufträge erzeugen,
- den fachlichen Scope erweitern,
- neue Agenten oder externe Ressourcen anlegen,
- Berechtigungen verändern,
- unbekannte Fallbacks verwenden,
- destruktive Aktionen ausführen.

## Typisches Problem

Die Automation wird fachlich korrekt geplant und zeitgesteuert gestartet. Bei der ersten späteren Schreibaktion erscheint jedoch erstmals eine Berechtigungs- oder Authentifizierungsabfrage. Der Benutzer schläft; die Automation pausiert und erfüllt ihren eigentlichen Überwachungsauftrag nicht mehr.

Die notwendige Reihenfolge lautet deshalb:

```text
Permission Preflight → Permission Manifest → Scheduled Run
```

## Permission Preflight

Vor der Aktivierung des Zeitplans rekonstruiert der Supervisor alle geplanten Lese- und Schreibaktionen einschließlich der seltenen Abschluss- und Eskalationspfade.

Für jede Aktion werden geprüft:

- Erreichbarkeit des überwachten Systems,
- tatsächliche Authentifizierung,
- Lese- und gegebenenfalls Schreibrechte,
- Trust-Kette des verwendeten Zugriffswegs,
- explizite Freigabe der Zustandsänderung,
- fest begrenzter Scope.

Besondere Aufmerksamkeit verdienen Aktionen, die erst nach mehreren Stunden oder nur bei bestimmten Workflowzuständen auftreten. Gerade diese seltenen Pfade lösen häufig eine zuvor unsichtbare Berechtigungsabfrage aus.

## Permission Manifest

Ein mögliches Manifest begrenzt den Supervisor beispielsweise auf:

```yaml
allowed_actions:
  read:
    - read_agent_status
    - read_review_gates
    - read_existing_work_items
  write:
    - continue_preapproved_completion_path
    - record_blocked_action

prohibited_actions:
  - create_new_issue
  - expand_scope
  - create_external_resource
  - modify_permissions
  - delete_resource
```

## Graceful Degradation

Wenn Schreiben während des nächtlichen Laufs nicht möglich ist, Lesen aber weiterhin sicher erlaubt bleibt, fällt der Supervisor auf einen ausdrücklich definierten Read-only-Modus zurück:

1. Das Monitoring wird mit den erlaubten Leseoperationen fortgesetzt.
2. Die blockierte Schreibaktion wird mit Zeitpunkt, Ziel und Fehlerklasse dokumentiert.
3. Es wird keine Endlosschleife von Permission-Prompts erzeugt.
4. Derselbe fehlgeschlagene Schreibversuch wird nicht bei jedem Intervall wiederholt.
5. Die ausstehende Entscheidung wird beim nächsten menschlichen Kontrollpunkt eskaliert.

Graceful Degradation darf den Scope nicht erweitern. Sie erhält ausschließlich weiterhin sichere und bereits erlaubte Funktionen.

## Stop- und Eskalationsbedingungen

Der Supervisor stoppt betroffene Schreibpfade insbesondere bei:

- fehlender oder abgelaufener Authentifizierung,
- einer unbekannten Berechtigungsabfrage,
- einem abweichenden Ziel oder Workflow,
- einer erforderlichen Scope-Erweiterung,
- einem ungeprüften technischen Fallback,
- erkannten sensiblen Inhalten,
- einer nicht freigegebenen destruktiven Aktion.

Die Blockade wird nicht technisch umgangen. Sie wird als operative Erkenntnis dokumentiert und am nächsten Human Checkpoint übergeben.
