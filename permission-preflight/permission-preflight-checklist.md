# Permission Preflight Checklist

Diese kompakte Checkliste kann unabhängig vom vollständigen Referenzprompt verwendet werden. Alle Punkte sind vor einem unbeaufsichtigten oder zeitversetzten Agentenlauf zu prüfen.

## Scope

- [ ] Zielsystem eindeutig festgelegt
- [ ] Zielkonto beziehungsweise Organisation eindeutig festgelegt
- [ ] Zielobjekt, Branch und Pfad eindeutig festgelegt
- [ ] Erlaubte Aktionen vollständig benannt
- [ ] Verbotene Aktionen vollständig benannt
- [ ] Umfang und Laufzeit der Freigabe begrenzt
- [ ] Wahrscheinliche Fehler- und Fallbackpfade berücksichtigt

## Connectivity

- [ ] Alle benötigten Systeme erreichbar
- [ ] Notwendige Domains und Endpunkte freigegeben
- [ ] Downloads und Uploads im vorgesehenen Umfang erlaubt
- [ ] Netzwerkpfad des Primär- und gegebenenfalls der Fallbackpfade geprüft

## Authentication

- [ ] Benötigte Session gültig
- [ ] Benötigte Credentials technisch verfügbar
- [ ] Credentials vom Zielsystem akzeptiert
- [ ] Tatsächlich vorgesehener Authentifizierungspfad getestet
- [ ] Gültigkeitsdauer deckt den geplanten Lauf ab
- [ ] Credentials nach dem Least-Privilege-Prinzip begrenzt

## Authorization

- [ ] Leserechte vorhanden
- [ ] Schreibrechte vorhanden
- [ ] Ressourcenerstellung erlaubt
- [ ] Branch- oder Pfadaktualisierung erlaubt
- [ ] Veröffentlichungsrechte vorhanden
- [ ] Tag- und Release-Erstellung geprüft, sofern vorgesehen
- [ ] Anmeldung nicht mit Aktionsfreigabe verwechselt

## Trust

- [ ] SSH-Hostschlüssel geprüft, sofern SSH verwendet wird
- [ ] Zertifikats- beziehungsweise Trust-Kette geprüft
- [ ] Zielidentität eindeutig verifiziert
- [ ] Keine ungeprüften technischen Fallbacks vorgesehen

## Action Approval

- [ ] Jede externe Zustandsänderung ausdrücklich autorisiert
- [ ] Ziel, Sichtbarkeit und Umfang der Änderung bestätigt
- [ ] Irreversible oder destruktive Aktionen gesondert behandelt
- [ ] Freigabe deckt keine nicht benannten Ressourcen ab

## Content Safety

- [ ] Secrets und Credentials ausgeschlossen
- [ ] Personenbezogene Daten geprüft
- [ ] Interne Informationen ausgeschlossen
- [ ] Private Hostnamen, Pfade und Infrastrukturdetails ausgeschlossen
- [ ] Kundennamen und interne Projektkennungen ausgeschlossen
- [ ] Lizenz geklärt
- [ ] Attribution geklärt
- [ ] Gewünschte Öffentlichkeit ausdrücklich bestätigt

## Execution Path

- [ ] Bevorzugter technischer Pfad festgelegt und getestet
- [ ] Verwendete Authentifizierung für diesen Pfad getestet
- [ ] Trust-Kette für diesen Pfad geprüft
- [ ] Vorgesehene Fallbacks eigenständig geprüft
- [ ] Keine spontanen ungeprüften Protokollwechsel erforderlich
- [ ] Graceful Degradation definiert

## Permission Manifest

- [ ] Erlaubte Systeme und Ressourcen dokumentiert
- [ ] Erlaubte Domains und URLs dokumentiert
- [ ] Erlaubte Lese- und Schreibaktionen dokumentiert
- [ ] Verbotene Aktionen dokumentiert
- [ ] Authentifizierung und Trust-Beziehungen dokumentiert
- [ ] Stop- und Eskalationsbedingungen dokumentiert

## Stop Conditions

Der Lauf muss stoppen oder auf einen ausdrücklich erlaubten Read-only-Modus zurückfallen, wenn:

- [ ] Authentifizierung fehlt oder abgelaufen ist
- [ ] Scope vom freigegebenen Umfang abweicht
- [ ] Zielsystem oder Zielobjekt abweicht
- [ ] Sichtbarkeit abweicht
- [ ] vertrauliche Inhalte erkannt werden
- [ ] personenbezogene Daten erkannt werden
- [ ] Secrets oder Credentials erkannt werden
- [ ] ein Force-Push erforderlich wäre
- [ ] eine Löschung erforderlich wäre
- [ ] eine unbekannte Berechtigungsabfrage erscheint
- [ ] ein ungeprüfter Fallback erforderlich wäre
- [ ] die benötigte Berechtigung fehlt

## Abschluss

Genau einen Zustand auswählen:

- [ ] **READY FOR UNATTENDED RUN**
- [ ] **READY WITH RESTRICTIONS**
- [ ] **NOT READY**

### Verbleibende Restriktionen oder Begründung

<!-- Hier offene Punkte, Restriktionen und erforderliche Human Checkpoints dokumentieren. -->

### Menschliche Freigabe

- [ ] Preflight-Ergebnis geprüft
- [ ] Permission Manifest bestätigt
- [ ] Start des unbeaufsichtigten Laufs freigegeben
