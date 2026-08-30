# Praxisbeispiel: Neues öffentliches Repository erstellen

## Szenario

Ein Agent liest eine private Quellressource, bereitet daraus neutrale Inhalte für eine öffentliche Veröffentlichung vor, erstellt ein neues öffentliches GitHub-Repository, fügt eine Lizenzdatei ein und veröffentlicht die geprüften Inhalte.

Dieser Ablauf ist ein anspruchsvoller Permission-Preflight-Stresstest: Er verbindet privaten Lesezugriff, Content Safety, externe Ressourcenerstellung und öffentliche Veröffentlichung.

## Mögliche Barrieren

### 1. Private Quelle lesen oder klonen

Der Agent benötigt lesenden Zugriff auf die konkrete Quellressource. Die Freigabe muss Quelle und lokales Ziel begrenzen. Leserechte erlauben noch keine spätere Veröffentlichung der gelesenen Inhalte.

### 2. Netzwerkzugriff

GitHub, benötigte API-Endpunkte und gegebenenfalls externe Referenzquellen müssen erreichbar und freigegeben sein. Jeder zusätzliche Fallback kann eigene Domains oder Ports benötigen.

### 3. Externe Referenzdatei herunterladen

Wird beispielsweise ein offizieller Lizenztext heruntergeladen, müssen Quelle, URL, Integrität und erlaubte lokale Verwendung geprüft werden. Es dürfen dabei keine vertraulichen Informationen an die Referenzquelle übertragen werden.

### 4. Repository erstellen

Die verwendete Identität muss Repositorys im gewünschten Konto oder in der gewünschten Organisation anlegen dürfen. Owner, Name und Beschreibung müssen feststehen. Ein erreichbares Erstellungsformular beweist noch nicht vollständig, dass die abschließende Erstellung erfolgreich sein wird.

### 5. Sichtbarkeit festlegen

`Public` ist eine eigene, folgenreiche Entscheidung. Die gewünschte Öffentlichkeit muss ausdrücklich autorisiert sein und darf nicht aus allgemeinen GitHub-Rechten abgeleitet werden.

### 6. Schreibzugriff

Nach der Erstellung muss der verwendete technische Pfad den initialen Branch und alle vorgesehenen Dateien schreiben können. Die Erstellungsberechtigung und die Inhalts-Schreibberechtigung sind getrennt zu prüfen.

### 7. SSH- oder HTTPS-Ausführungspfad

Vor dem Lauf wird genau ein Primärpfad gewählt. SSH und HTTPS verwenden unterschiedliche Authentifizierungs- und Trust-Ketten und sind deshalb keine austauschbaren technischen Details.

### 8. Host-Trust

Bei SSH muss die Hostidentität sicher bekannt sein. Ein automatisches Akzeptieren eines unbekannten Hostschlüssels ist kein Ersatz für eine geprüfte Vertrauensbeziehung.

### 9. Authentication

Die tatsächlich verwendeten Credentials müssen verfügbar, gültig und vom Zielsystem akzeptiert sein. Eine Anmeldung im Browser bedeutet nicht automatisch, dass dieselben Credentials auch im Terminal oder in einer API-Verbindung zur Verfügung stehen.

### 10. Veröffentlichung

Die konkrete Veröffentlichung benötigt eine Action Approval: Ziel-Repository, Sichtbarkeit, Branch und erlaubte Operationen müssen eindeutig benannt sein.

### 11. Content Safety

Vor der öffentlichen Übertragung müssen unter anderem Secrets, Tokens, personenbezogene Daten, private Hostnamen, interne Pfade, Kunden- und Projektnamen sowie interne Infrastrukturdetails ausgeschlossen werden.

### 12. Lizenz und Attribution

Lizenz, vollständiger Lizenztext, Urheberangabe, erforderliche Attribution und kanonische Quell-URL müssen vor der Veröffentlichung feststehen.

## Sechs getrennte Prüfdimensionen

| Dimension | Leitfrage |
|---|---|
| Connectivity | Ist das Ziel technisch erreichbar? |
| Authentication | Kann sich die vorgesehene Identität über den gewählten Pfad erfolgreich ausweisen? |
| Authorization | Darf diese Identität genau die geplante Aktion ausführen? |
| Trust | Ist die Identität des Zielsystems beziehungsweise Hosts sicher geprüft? |
| Action Approval | Hat ein Mensch die konkrete externe Zustandsänderung autorisiert? |
| Content Approval | Ist genau dieser Inhalt für die öffentliche Übertragung freigegeben? |

Keine dieser Dimensionen ersetzt eine andere. Insbesondere ist eine erfolgreiche Authentifizierung weder ein Nachweis der Berechtigung noch eine Freigabe zur Veröffentlichung.

## Typischer realer Fehlerverlauf

Ein Ablauf kann zunächst an fehlendem SSH-Host-Trust scheitern. Der spontane Wechsel auf HTTPS kann anschließend fehlschlagen, weil dort keine Anmeldedaten verfügbar sind. Ein erneuter SSH-Versuch kann trotz nun bekanntem Host an einem ungeeigneten oder nicht autorisierten Schlüssel scheitern.

Die allgemeine Erkenntnis lautet:

> Ein Fallback ist erst dann ein autonom nutzbarer Fallback, wenn seine eigene Authentifizierungs-, Trust- und Berechtigungskette ebenfalls im Preflight validiert wurde.

## Empfohlener Ausführungspfad

```text
Private Quelle lesen
→ Inhalte neutralisieren
→ Content-Safety-Prüfung
→ Lizenz und Attribution prüfen
→ Zielname und Sichtbarkeit bestätigen
→ Repository erstellen
→ geprüfte Inhalte auf definierten Branch schreiben
→ Remote-Inhalte erneut prüfen
→ Version beziehungsweise Release fixieren
```

## Stop-Bedingungen

Der Lauf stoppt bei abweichendem Ziel, abweichender Sichtbarkeit, fehlender Authentifizierung, fehlenden Rechten, ungeprüftem Fallback, sensiblen Inhalten, unbekannter Sicherheitsabfrage oder einer erforderlichen destruktiven Aktion. Der Agent erfindet keinen alternativen Zugriffspfad, um eine fehlende Berechtigung zu umgehen.
