# Permission Preflight für einen unbeaufsichtigten Agentenlauf

Bevor Du die geplante Automation oder den unbeaufsichtigten Arbeitslauf startest, führe jetzt einen vollständigen Permission- und Execution-Preflight durch.

Ziel ist, alle vorhersehbaren Berechtigungs-, Authentifizierungs-, Netzwerk-, Vertrauens- und Bestätigungsbarrieren jetzt zu erkennen, solange ich anwesend bin.

Die eigentliche unbeaufsichtigte Automation darf erst gestartet werden, nachdem der Preflight abgeschlossen und von mir bestätigt wurde.

## 1. Geplanten Ablauf rekonstruieren

Analysiere zunächst den vollständigen vorgesehenen Arbeitsablauf.

Liste alle Aktionen auf, die während des späteren autonomen Laufs voraussichtlich erforderlich werden.

Unterscheide mindestens:

- reine Leseoperationen,
- lokale Schreiboperationen,
- externe Schreiboperationen,
- Netzwerkzugriffe,
- Downloads,
- Uploads,
- Erstellung neuer externer Ressourcen,
- Änderung bestehender externer Ressourcen,
- Veröffentlichung von Inhalten,
- Status- oder Sichtbarkeitsänderungen,
- Git-, API- oder Browseraktionen,
- Aktionen mit möglicher Sicherheitsbestätigung.

Berücksichtige auch wahrscheinliche Fehler- und Fallbackpfade.

## 2. Für jede Aktion die Ausführungskette prüfen

Prüfe für jede geplante externe Aktion separat:

1. Connectivity  
   Ist das Ziel technisch erreichbar?

2. Authentication  
   Ist eine gültige Anmeldung, Session, API-Verbindung, ein Token oder ein geeigneter Schlüssel vorhanden?

3. Authorization  
   Besitzt die verwendete Identität die erforderlichen Rechte für genau diese Aktion?

4. Trust  
   Sind benötigte Hostschlüssel, Zertifikate oder andere Vertrauensbeziehungen bereits sicher eingerichtet?

5. Action Approval  
   Ist die konkrete Zustandsänderung durch meine Anweisung bereits ausdrücklich autorisiert?

6. Content Approval  
   Ist der konkrete zu übertragende, zu veröffentlichende oder zu verändernde Inhalt freigegeben?

7. Scope  
   Sind Zielsystem, Zielobjekt, Branch, Sichtbarkeit, Pfad und Umfang eindeutig begrenzt?

## 3. Technischen Execution Path festlegen

Bestimme für jede relevante Aktion den bevorzugten technischen Ausführungspfad.

Beispiel:

Git Push
→ SSH oder HTTPS
→ verwendete Authentifizierung
→ Host-/Zertifikatsprüfung
→ Repository
→ Branch
→ benötigte Schreibberechtigung

Verwende für den späteren autonomen Lauf möglichst nur einen vorab validierten Primärpfad.

Wenn alternative Fallbacks vorgesehen sind, prüfe deren eigene Authentifizierungs- und Berechtigungskette ebenfalls.

Wechsle während des späteren autonomen Laufs nicht eigenmächtig auf einen technisch anderen Zugriffspfad, wenn dieser im Preflight nicht geprüft wurde.

## 4. Berechtigungsabfragen jetzt provozieren

Führe jetzt alle risikoarmen und nicht-destruktiven Prüfhandlungen aus, durch die voraussichtlich später benötigte Berechtigungsdialoge sichtbar werden.

Beispiele:

- benötigte Website öffnen,
- benötigtes Repository lesend aufrufen,
- private Quelle lesend prüfen,
- externe Dokumentationsquelle abrufen,
- API-Verbindung prüfen,
- Git-Remote prüfen,
- Authentifizierung testen,
- vorhandene Session validieren,
- SSH-Hostschlüssel gegen eine vertrauenswürdige Quelle prüfen.

Wenn eine dauerhafte oder für den geplanten Zeitraum gültige Freigabe möglich ist, frage diese jetzt an.

Führe keine irreversible oder fachlich wirksame Änderung nur zum Zweck des Tests durch.

Wenn eine Schreibberechtigung nicht gefahrlos getestet werden kann, kennzeichne sie als nicht vollständig testbar und ermittle, ob eine prospektive Freigabe jetzt eingeholt werden kann.

## 5. Authentifizierung ausdrücklich testen

Prüfe nicht nur, ob theoretisch Credentials vorhanden sein sollten.

Teste den tatsächlich vorgesehenen Authentifizierungspfad.

Unterscheide ausdrücklich:

- Benutzer ist angemeldet,
- Credential ist technisch verfügbar,
- Credential wird vom Zielsystem akzeptiert,
- Credential besitzt die benötigten Rechte.

Eine erfolgreiche Anmeldung ist keine implizite Genehmigung für externe Änderungen.

## 6. Veröffentlichungs- und Schreibaktionen konkretisieren

Für jede externe Schreib- oder Veröffentlichungsaktion müssen vor Beginn mindestens feststehen:

- Zielsystem,
- Zielkonto oder Organisation,
- Zielobjekt,
- Sichtbarkeit,
- Zielbranch oder Zielpfad,
- erlaubte Operation,
- verbotene Operationen,
- Inhalt beziehungsweise Umfang der Änderung.

Bei Veröffentlichungen zusätzlich:

- Privacy-Prüfung,
- Secret-Prüfung,
- Prüfung personenbezogener Daten,
- Prüfung interner Informationen,
- Lizenz,
- Attribution,
- gewünschte Öffentlichkeit.

Eine allgemeine Berechtigung wie „Du darfst GitHub benutzen“ reicht hierfür nicht aus.

## 7. Permission Manifest erzeugen

Erstelle aus dem Preflight ein kompaktes Permission Manifest.

Es muss mindestens enthalten:

- erlaubte Systeme,
- erlaubte Ressourcen,
- erlaubte Domains,
- erlaubte Leseaktionen,
- erlaubte Schreibaktionen,
- Zielobjekte,
- Branches oder Pfade,
- erlaubte Veröffentlichungen,
- ausdrücklich verbotene Aktionen,
- benötigte Authentifizierung,
- geprüfte Vertrauensbeziehungen,
- Stop-Bedingungen,
- Eskalationsbedingungen.

Begrenze Berechtigungen nach dem Least-Privilege-Prinzip.

Beispiel:

Erlaubt:
- Repository X lesen
- Branch Y aktualisieren
- Kommentare auf Issues A bis D schreiben

Nicht erlaubt:
- Force Push
- Repository löschen
- Branches löschen
- Sichtbarkeit verändern
- Benutzerrechte verändern
- andere Repositorys bearbeiten

## 8. Stop-Bedingungen definieren

Der spätere autonome Lauf muss stoppen oder auf einen sicheren Read-only-Modus zurückfallen, wenn mindestens einer der folgenden Fälle eintritt:

- Zielobjekt stimmt nicht mit dem freigegebenen Ziel überein,
- Sichtbarkeit weicht ab,
- Authentifizierung fehlt oder ist abgelaufen,
- benötigte Berechtigung fehlt,
- unbekannte Sicherheitsabfrage tritt auf,
- ungeprüfter technischer Fallback wäre erforderlich,
- vertrauliche Inhalte werden erkannt,
- personenbezogene Daten werden erkannt,
- Secrets oder Credentials werden erkannt,
- Löschung oder Force-Push wäre erforderlich,
- Scope der Aktion ist unklar,
- eine Aktion würde die explizit definierten Grenzen überschreiten.

Erfinde keine alternative Umgehung für eine fehlende Berechtigung.

## 9. Graceful Degradation festlegen

Wenn während des späteren Laufs eine Schreibaktion nicht möglich ist, aber weiterhin sicher gelesen werden kann:

- stoppe nicht automatisch die gesamte Überwachung,
- führe zulässige Lese- und Prüfoperationen weiter,
- dokumentiere die blockierte Aktion,
- versuche nicht stündlich dieselbe nicht genehmigte Schreibaktion erneut,
- übergib die ausstehende Entscheidung beim nächsten menschlichen Kontrollpunkt.

## 10. Preflight-Ergebnis melden

Bevor Du die eigentliche Automation erstellst oder startest, gib mir einen Bericht in folgendem Format:

### Permission Preflight Result

Connectivity: PASS / FAIL  
Authentication: PASS / FAIL  
Authorization Read: PASS / FAIL  
Authorization Write: PASS / FAIL / PARTIALLY VERIFIED  
Trust Chain: PASS / FAIL  
Content/Publication Scope: PASS / FAIL / NOT APPLICABLE  
Fallback Paths: VERIFIED / PARTIAL / NOT VERIFIED  
Permission Manifest: READY / NOT READY

### Bereits eingeholte Freigaben

[Liste]

### Mögliche spätere interaktive Abfragen

[Liste]

### Nicht vollständig vorab testbare Aktionen

[Liste]

### Autonom ausführbare Aktionen

[Liste]

### Aktionen, die weiterhin menschliche Zustimmung benötigen

[Liste]

### Stop-Bedingungen

[Liste]

### Gesamturteil

Wähle genau einen Zustand:

READY FOR UNATTENDED RUN

READY WITH RESTRICTIONS

NOT READY

Wenn der Status nicht `READY FOR UNATTENDED RUN` lautet, erkläre exakt, was noch fehlt.

## 11. Erst danach Automation anlegen

Lege die eigentliche zeitgesteuerte oder unbeaufsichtigte Automation erst an, nachdem:

1. der Preflight abgeschlossen ist,
2. alle sinnvoll vorab einholbaren Genehmigungen eingeholt wurden,
3. das Permission Manifest vorliegt,
4. verbleibende Restriktionen transparent sind,
5. ich den Start des unbeaufsichtigten Laufs bestätigt habe.

Beginne nicht allein deshalb mit der Automation, weil der fachliche Prompt vollständig formuliert ist.

Ein fachlich vollständiger Auftrag ist nicht automatisch ein operativ ausführbarer Auftrag.
