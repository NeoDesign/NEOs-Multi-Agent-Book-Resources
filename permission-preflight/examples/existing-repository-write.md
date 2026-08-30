# Praxisbeispiel: Änderungen in ein bestehendes Repository schreiben

## Szenario

Ein Entwicklungsagent soll nachts vorbereitete Änderungen in ein bereits existierendes Repository schreiben. Das Repository, sein Owner, seine Sichtbarkeit und der Default Branch stehen bereits fest. Eine gültige Authentifizierung ist eingerichtet, und für automatisierte Änderungen existiert eine etablierte Pull-Request-Struktur.

Der Agent darf:

- das Repository lesen und lokal klonen,
- einen festgelegten Feature-Branch erstellen oder aktualisieren,
- Tests und statische Prüfungen lokal ausführen,
- einen vorhandenen Pull Request aktualisieren oder im freigegebenen Umfang einen neuen Pull Request eröffnen.

Der Agent darf nicht:

- direkt auf den geschützten Default Branch schreiben,
- Force-Pushes durchführen,
- Branches oder Tags löschen,
- Repository-Einstellungen oder Zugriffsrechte verändern,
- den fachlichen Scope erweitern.

## Warum dieser Fall häufig einfacher ist

Das Schreiben in ein vorhandenes Repository ist häufig einfacher als die Neuanlage eines Repositorys, weil Owner, Sichtbarkeit, Authentifizierungsmodell und grundlegender Ressourcenkontext bereits bestehen. Auch Branch-Schutz, Review-Regeln und Pull-Request-Abläufe können vor dem autonomen Lauf lesend geprüft werden.

Ein bestehender Kontext reduziert die Zahl offener Entscheidungen. Er ersetzt den Permission Preflight jedoch nicht: Eine vorhandene Anmeldung beweist weder die konkreten Schreibrechte noch die Freigabe für den vorgesehenen Inhalt.

## Permission Preflight

### 1. Scope

Beispielhafte Festlegung:

- Ziel: `example-org/example-service`
- Erlaubter Branch: `automation/nightly-maintenance`
- Erlaubte Änderungen: ausschließlich das vorab definierte Wartungspaket
- Zielweg: Feature-Branch und Pull Request
- Verboten: direkter Push auf `main`, Force-Push, Löschung, Änderung von Repository-Einstellungen

### 2. Connectivity und Authentication

- Repository und benötigte Paketquellen lesend aufrufen.
- Den tatsächlich vorgesehenen Git- oder API-Pfad testen.
- Sicherstellen, dass die Credentials während des gesamten geplanten Laufzeitfensters gültig sind.

### 3. Authorization

- Leserechte auf das Repository prüfen.
- Schreibrechte für den festgelegten Feature-Branch prüfen.
- Berechtigung zur Erstellung oder Aktualisierung des Pull Requests prüfen.
- Branch-Schutz und erforderliche Reviews ermitteln.

### 4. Trust

- Bei SSH den Hostschlüssel vorab gegen eine vertrauenswürdige Quelle prüfen.
- Bei HTTPS die Zertifikatskette des tatsächlich verwendeten Pfads validieren.
- Einen alternativen Zugriffspfad nur verwenden, wenn auch dessen vollständige Trust- und Authentifizierungskette geprüft wurde.

### 5. Action und Content Approval

- Die externe Schreibaktion muss ausdrücklich autorisiert sein.
- Der konkrete Änderungsumfang muss freigegeben sein.
- Secret-, Datenschutz- und Lizenzprüfungen müssen vor dem Push erfolgreich sein.

## Beispiel für ein minimales Permission Manifest

```yaml
destination:
  resource: example-org/example-service
  branch: automation/nightly-maintenance
  update_content: true
  force_push: false
  delete_resource: false

allowed_actions:
  write:
    - update_feature_branch
    - create_or_update_pull_request

prohibited_actions:
  - push_to_main
  - force_push
  - delete_branch
  - modify_permissions
```

## Stop-Bedingungen

Der Agent stoppt die Schreibphase, wenn der Branch abweicht, die Authentifizierung abläuft, eine unerwartete Berechtigungsabfrage erscheint, ein Force-Push nötig wäre oder der Änderungsumfang nicht mehr der Freigabe entspricht.

Wenn Lesen weiterhin sicher möglich ist, kann der Agent Prüfungen abschließen und die blockierte Schreibaktion dokumentieren. Er wartet anschließend auf den nächsten menschlichen Kontrollpunkt, statt denselben fehlgeschlagenen Schreibversuch fortlaufend zu wiederholen.
