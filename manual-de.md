# Benutzungsanleitung

Dieses Repository ist eine Vorlage um möglichst einfach Prozesse auf dem [OZG-HUB](https://www.ozg-hub.de/) bereitstellen zu können.
Das dabei durchlaufene Prozessmodell ist ein durch das Innenministerium Baden-Württemberg und die Sächsische Staatskanzlei freigegebenes Standardmodell, um ein möglichst ähnliches Verhalten für alle Prozesse zu gewährleisten.
Gleichzeitig sollen Mehraufwände für häufig anfallende Aufgaben reduziert werden.

## Zielgruppe

Diese Vorlage richtet sich an Personen, die Erfahrung in der Softwareentwicklung haben (d. h. beispielsweise das Versionskontrollsystem _git_ benutzen und _groovy_-Code lesen können).
Weniger technisch versierte Personen werden wahrscheinlich mehr Erfolg finden, indem Sie den [Amt24-Blaupauseprozess](https://github.com/Seitenbau/Amt24-Blaupauseprozess) nutzen oder ihre Prozesse durch einen Dienstleister entwickeln lassen.

## Vorgehen zur Nutzung der Vorlage

Hinweis: Diese Anleitung behandelt nur technische Schritte.
Das organisatorische Vorgehen (z. B. wie Sie ein Nutzerkonto bekommen) ist in der [Dokumentation für Online-Dienste-Hersteller unter "Ablauf OZG-Hub"](https://doku.pmp.seitenbau.com/display/DFOV2/Ablauf+OZG-Hub#AblaufOZGHub-Zug%C3%A4ngebeantragen) zu finden. 

### Vorbedingungen

#### Organisatorisch

- Das Template wird für die Engine-Version 2 bereitgestellt und funktioniert nicht "out of the Box" für die Engine-Version 1. D.h. die mit dieser Vorlage erstellten Prozesse müssen auf die Engine "engineV2" deployt werden.
- Die Antragsdaten werden über das [FIT-Connect](https://docs.fitko.de/fit-connect/docs/) verschickt.
  - Daher benötigen Sie entsprechend eine `fitConnectClientId`, ein `fitConnectClientSecret` und eine `fitConnectDestinationId`.
    Für die Testumgebung können diese im [Self-Service-Portal](https://portal.auth-testing.fit-connect.fitko.dev/login) erstellt werden. 
  - Des Weiteren benötigen Sie fachspezifische Daten:
    Einen `serviceName`, `serviceIdentifier`,  `mimeType` und eine `schemaUrl`.
    Bitte erkundigen Sie sich bei der Landesredaktion, bzw. den Entwicklern des Fachverfahrens zu diesen.
- Falls Sie die Bezahlfunktion nutzen möchten, benötigen Sie entsprechende Konfigurationsdaten, die Sie von den jeweiligen Bezahldienstleistern erhalten.
  Die unterstützten Bezahldienstleister finden Sie [in der Dokumentation unter "paymentConfig"](https://doku.pmp.seitenbau.com/display/DFOV2/paymentConfig).

#### Softwareseitig

1. Prüfen Sie, ob Java mindestens in der Version 17 installiert ist. Beispielsweise über
   ```bash
   java --version
   ```
2. Installieren Sie eine IDE, welches Groovy-Code verarbeiten kann. Wir empfehlen [IntelliJ IDEA](https://www.jetbrains.com/idea/) und dieses Template beinhaltet bereits entsprechende Einstellungen, um die Nutzung von IntelliJ einfach zu machen. (Hinweis: Die Community Edition ist ausreichend.)
3. Klonen Sie dieses Template-Repository, z. B. via `git clone https://github.com/OZG-Hub/ozghub-process-template.git` und wechseln Sie in das entsprechende Verzeichnis.
   - *Hinweis:* Wir empfehlen **weder** die Fork-Funktion (weil GitHub dann erwartet, dass Änderungen zurück ins Template gespielt werden) **noch** die Template-Funktion (weil dabei die Historie nicht übertragen wird, welche zu Mehraufwänden bei späteren Updates vom Template führen) zu verwenden.
4. Ändern Sie den Namen der `origin` remote auf `template`: `git remote rename origin template`
5. (Optional) Erstellen Sie ein Repository auf dem git-Host, den Sie typischerweise benutzen und fügen Sie dessen URL als neues `origin` remote hinzu: `git remote add origin https://example.org`. Pushen Sie die bisherigen Commits: `git push --set-upstream origin/master`

### Vorlage auf Ihren Prozess anpassen

1. Hinweis: Öffnen Sie noch nicht Ihre IDE, da noch Projektdateien angepasst werden müssen.
2. Entscheiden Sie sich für die ID Ihres Prozesses. Vermeiden Sie Sonderzeichen. Wir empfehlen, Kunden- und Prozessname im camelCase aneinander zu reihen, z. B. `musterstadtBeispielBeantragen`.
3. Benennen Sie die Datei `models/customerNameProcessName.bpmn` entsprechend um. z. B. `models/musterstadtBeispielBeantragen.bpmn`
4. Damit Ihr Prozess Login-Optionen wie `Bund ID` oder `Mein Unternehmenskonto` verwenden kann oder Sie zusätzlich Formularfelder mit Vertrauensniveau-Attributen befüllen können, benötigen Sie eine Metadaten Datei. 
   1. Benennen Sie die Datei `metadata/customerNameProcessName.json` dazu entsprechend um. z. B. `metadata/musterstadtBeispielBeantragen.json`. Bitte beachten Sie, dass die Metadata Datei den gleichen Namen wie die Prozessmodell Datei tragen muss. Mehr Informationen dazu finden Sie in [der Dokumentation unter "Konfiguration und Projektstruktur"](https://doku.pmp.seitenbau.com/x/RwlfAw).
   2. Passen Sie die `metadata/customerNameProcessName.json` auf Ihren Prozess an: Sie können das Authentifizierungsmittel, sowie die Attribute definieren, die auf einem bestimmten Vertrauensniveau ausgelesen werden sollen. Mehr Informationen dazu finden Sie in [der Dokumentation unter "Vertrauensniveaus"](https://doku.pmp.seitenbau.com/display/DFOV2/Vertrauensniveaus).
5. Benennen Sie das Verzeichnis `scripts/processIdHere` ebenfalls entsprechend.
   Ändern Sie die package-Namen innerhalb der Script-Dateien in diesem Verzeichnis.
6. Passen Sie die Datei `README.md` so an, dass Sie Ihren Prozess (und nicht mehr die Prozess-Vorlage) beschreibt.
7. Ändern Sie den Projektnamen von IntelliJ, indem Sie ihn in der Datei `.idea/.name` auf ihre Prozess-ID setzen.
8. Passen Sie, in der Datei `settings.gradle`, den Namen (Attribut `rootProject.name`) ebenfalls auf ihre Prozess-ID an.
   Das dahinter stehende TODO-Kommentar können Sie dann auch löschen.
9. Initialisieren Sie das "Commons Submodule". Dies ist ein [separates Git-Repository](https://github.com/OZG-Hub/serviceportale-commons), welches in Ihr Projekt eingebunden wurde und Funktionen beinhaltet, welche in vielen unterschiedlichen OZG-Hub-Prozessen benötigt werden können. Technisch wird es als [git submodule](https://git-scm.com/book/en/v2/Git-Tools-Submodules) eingebunden. 
   ```bash
   git submodule update --init --recursive
   ```
10. Falls Sie Voreinstellungen für das OZG-Hub-Gradle-Plugin nutzen wollen, dann benennen Sie die Datei config/parameters.json.example um in config/parameters.json und setzen dort Ihre Default-Werte.
   Mehrzeilige Default Werte können auch als Array (z. B. \["a","b","c"\]) gesetzt werden.
   Falls Sie keine Voreinstellungen nutzen wollen, dann löschen Sie die Datei config/parameters.json.example.
   Dieser Schritt kann auch noch später erfolgen.
11. Commiten Sie Ihre Anpassungen, z. B. mit der Commit-Message `Fill placeholders from template files with project-specific config`.
12. Öffnen Sie nun das Projekt mit Ihrer IDE *IntelliJ*.
13. Führen Sie die Gradle-Task `startLocalHttpServer` aus und öffnen Sie die angezeigte URL in einen Browser Ihrer Wahl. Anschließend öffnet sich eine Webseite mit der Überschrift `Fileserver zu bearbeiten von lokalen Dateien`.
14. Klicken Sie unter der Überschrift `Folgende Prozessmodelle können bearbeitet werden:` auf Ihre Prozessmodelldatei. Anschließend öffnet sich der Prozessdesigner.
![img.png](manual-resources/fileserver.png)
15. An der rechten Seite sehen Sie einen Abschnitt `Process` unter dem Sie die allgemeinen Prozesseinstellungen sehen können. Falls der Abschnitt eine andere Überschrift hat, klicken Sie bitte neben die Prozessmodellkomponenten in weiße Fläche, dann sollte dieser Abschnitt sich automatisch ändern.

      ![img.png](manual-resources/processdesignerProcessInfo.png)
16. Klicken Sie auf den Reiter `General`, um weitere Einstellungen vorzunehmen.
    1. Tauschen Sie, im Attribut `ID` die `MANDANTENID` durch die ID Ihres Mandanten auf dem OZG-Hub aus.
       (Das Beantragen einer Mandanten-ID ist in der [Dokumentation unter "Ablauf OZG-Hub" → "Zugänge beantragen"](https://doku.pmp.seitenbau.com/display/DFOV2/Ablauf+OZG-Hub#AblaufOZGHub-Zug%C3%A4ngebeantragen) beschrieben.)
    2. Tauschen Sie, im Attribut `ID`, den Text `customerNameProcessNameAllCamelCase` durch Ihre Prozess-ID aus.
    3. Tauschen Sie den Text im Attribut `Name` durch den anzuzeigenden Prozessnamen aus.
       Dieser Text wird den Prozessnutzern an mehreren Stellen angezeigt.
       Leerzeichen und Sonderzeichen sind möglich.
       Gute Prozessnamen sind treffend, kurz, prägnant und verständlich, zum Beispiel: `Hund anmelden`, `SEPA-Lastschriftmandat einrichten` oder `Open-Air Veranstaltung ankündigen`.
    4. Speichern Sie Ihre Änderungen, indem Sie in den oberen Abschnitt auf `Speichern` klicken. 
17. Falls Ihr Prozess Prozessparameter nutzt, befolgen Sie diese Schritte:
    1. Lassen Sie diese Parameter im *Jesaja* System eintragen.
       Nehmen Sie dazu bitte Kontakt mit den Online-Dienst-Betreuern unter ozg-hub@seitenbau.com auf.
    2. Ergänzen Sie in der Datei `scripts/processId/readProcessParameters.groovy` ihre Parameter in der Liste `expectedParameters`.
    3. Fügen Sie in der gleichen Datei (am Kommentar `Add additional checks for expected values`) weitere Checks ein, welche die Korrektheit der Prozessparameterwerte prüft.
       Werfen Sie eine `IllegalStateException` mit einer hilfreichen Fehlermeldung, falls die Nutzer einen Fehler beim Einstellen der Werte gemacht haben.
       Beispielsweise könnten Sie prüfen, ob ein Parameter `costInCent`, welcher die Antragskosten steuert, ausschließlich aus Zahlen besteht und einen positiven Wert hat.
18. Entscheiden Sie sich, ob Ihr Prozess eine Vorschaltseite nutzen soll.
    Vorschaltseiten werden typischerweise eingesetzt, um über die Antragsberechtigung zu entscheiden (darf die Person überhaupt einen Antrag stellen? Ist dies der korrekte Antrag für das spezifische Problem? o.ä.). 
    Falls Sie eine Vorschaltseite nutzen wollen, befolgen Sie die Unterpunkte: 
    1. Klicken Sie auf den User Task der Vorschaltsseite. 
    2. Passen Sie das `Name` Attribut (im Reiter `General`) der Vorschaltseite an.
       Dieser Name wird den Nutzern als Formulartitel angezeigt.
       Gut geeignet ist z. B. der Name Ihres Prozesses.
       Sonderzeichen und Leerzeichen sind möglich.
    3. Ersetzen Sie den Text `MandantId` im Attribut `Form key` (weiterhin im Reiter `General`) durch Ihre Mandanten-ID.
    4. Ersetzen Sie den Text `CustomerName` im Attribut `Form key` durch Ihre Kundennamen (z. B. `StadtMusterstadt`).
       Verwenden Sie keine Sonderzeichen oder Leerzeichen.
    5. Ersetzen Sie den Text `ProcessName` im Attribut `Form key` durch Ihre Prozess-ID (z. B. `BeispielBeantragen`).
       Verwenden Sie keine Sonderzeichen oder Leerzeichen.
    6. Benennen Sie die Datei `forms/CustomerName_ProcessName_PreliminaryForm-v1.0-de.json` entsprechend Ihres eben genannten Kunden- und Prozessnamens um.
    7. Öffnen Sie die eben umbenannte Datei in einem Texteditor und passen Sie `MandantId`, `CustomerName` und `ProcessName` im Attribut `id` ebenfalls an.
    8. Bearbeiten Sie das Formular (siehe dazu [den Abschnitt "Formulare bearbeiten"](#formulare-bearbeiten)) und fügen Sie Felder ein, die auf der Vorschaltseite abgefragt werden sollen.
    9. Falls auf Ihrer Vorschaltseite komplexe Validierungen durchgeführt werden sollen, welche den Funktionsumfang der Formular-Engine übersteigen, öffnen Sie die Datei `scripts/processIdHere/validatePreliminaryForm.groovy` und ergänzen Sie Ihre Validierungen.
19. Falls Sie keine Vorschaltseite nutzen wollen, befolgen Sie diese Unterpunkte:
    1. Entfernen Sie die Schritte `Vorschaltseite`, `Vorschaltseite validieren` und das dem folgenden `Exclusive Gateway` (dargestellt durch ein `X` in einem Viereck) im Prozessmodell.
    Bitte beachten Sie beim Löschen, dass Sie auch die Textannotationen, die diese Komponenten beschreiben, komplett löschen.
    2. Löschen Sie die Datei `forms/CustomerName_ProcessName_PreliminaryForm-v1.0-de.json`
20. Passen Sie das Antragsformular an:
    1. Passen Sie das `Name` Attribut (im Reiter `General`) des Antragsformulars an.
       Dieser Name wird den Nutzern als Formulartitel angezeigt.
       Gut geeignet ist z. B. der Name Ihres Prozesses.
       Sonderzeichen und Leerzeichen sind möglich.
    2. Ersetzen Sie den Text `MandantId` im Attribut `Form key` (im Reiter `General`) durch Ihre Mandanten-ID.
    3. Ersetzen Sie den Text `CustomerName` im Attribut `Form key` durch Ihre Kundennamen (z. B. `StadtMusterstadt`).
       Verwenden Sie keine Sonderzeichen oder Leerzeichen.
    4. Ersetzen Sie den Text `ProcessName` im Attribut `Form key` durch Ihre Prozess-ID (z. B. `BeispielBeantragen`).
       Verwenden Sie keine Sonderzeichen oder Leerzeichen.
    5. Benennen Sie die Datei `forms/CustomerName_ProcessName_ApplicantForm-v1.0-de.json` entsprechend Ihres eben genannten Kunden- und Prozessnamens um.
    6. Öffnen Sie die eben umbenannte Datei in einem Texteditor und passen Sie `MandantId`, `CustomerName` und `ProcessName` im Attribut `id` ebenfalls an.
    7. Bearbeiten Sie das Formular (siehe dazu [den Abschnitt "Formulare bearbeiten"](#formulare-bearbeiten)) und fügen Sie Felder ein, vom Nutzer abgefragt werden sollen.
       Achten Sie darauf, das fachlich korrekte Vertrauensniveau zu wählen.
       Mehr Informationen dazu finden Sie in [der Dokumentation unter "Vertrauensniveaus"](https://doku.pmp.seitenbau.com/display/DFOV2/Vertrauensniveaus).
    8. Nutzen Sie eine Vorschaltseite?
       - Falls **Ja**, sind keine weiteren Schritte notwendig.
       - Falls **Nein:**
         Entfernen Sie die Schaltflächen `Zurück` (im Formular ganz unten), da diese zum Zurückkehren zur Vorschaltseite bestimmt ist:
         ![formdesigner-remove-custom-button.png](manual-resources/formdesigner-remove-custom-button.png)
         Entfernen Sie anschließend im Prozessmodell das *Exclusive Gateway*, welches dem Antragsformular folgt, die Verbindungen, welche mit `"Weiter"` und `"Zurück"` (diese wurde eventuell bereits in einem vorherigen Schritt entfernt) beschriftet sind und verbinden Sie das Antragsformular direkt mit dem nächsten Schritt "Formular validieren".
    9. Falls in Ihrem Formular komplexe Validierungen durchgeführt werden sollen, welche den Funktionsumfang der Formular-Engine übersteigen, öffnen Sie die Datei `scripts/processIdHere/validateForm.groovy` und ergänzen Sie Ihre Validierungen.
21. Passen Sie die Zusammenfassungsseite an:
    1. Passen Sie das `Name` Attribut (im Reiter `General`) des Zusammenfassung-Formulars an.
       Dieser Name wird den Nutzern als Formulartitel angezeigt.
       Gut geeignet ist z. B. der Name Ihres Prozesses, gefolgt von ` - Zusammenfassung`.
       Sonderzeichen und Leerzeichen sind möglich.
    2. Ersetzen Sie den Text `MandantId` im Attribut `Form key` (im Reiter `General`) durch Ihre Mandanten-ID.
    3. Ersetzen Sie den Text `CustomerName` im Attribut `Form key` durch Ihre Kundennamen (z. B. `StadtMusterstadt`).
       Verwenden Sie keine Sonderzeichen oder Leerzeichen.
    4. Ersetzen Sie den Text `ProcessName` im Attribut `Form key` durch Ihre Prozess-ID (z. B. `BeispielBeantragen`).
       Verwenden Sie keine Sonderzeichen oder Leerzeichen.
    5. Benennen Sie die Datei `forms/CustomerName_ProcessName_SummaryForm-v1.0-de.json` entsprechend Ihres eben genannten Kunden- und Prozessnamens um.
    6. Öffnen Sie die eben umbenannte Datei in einem Texteditor und passen Sie `MandantId`, `CustomerName` und `ProcessName` im Attribut `id` ebenfalls an.
    7. Öffnen Sie das Zusammenfassung-Formular (siehe dazu [den Abschnitt "Formulare bearbeiten"](#formulare-bearbeiten)).
       Bearbeiten Sie die "Schaltflächen" (im Formular ganz unten) und passen Sie dort beim `continue` Button die Attribute `Bezeichnung` und `Hilfetext` Ihrem Prozess entsprechend an.
22. Sollen die antragstellenden Personen bezahlen, bevor der Antrag an die zuständige Stelle übermittelt wird?
    - Falls **Ja**:
      1. Prüfen Sie, welchen Bezahldienstleister Sie einsetzen (möchten) und organisieren Sie ggf. die benötigten Konfigurationsdaten.
         Die unterstützten Bezahldienstleister finden Sie [in der Dokumentation unter "paymentConfig"](https://doku.pmp.seitenbau.com/display/DFOV2/paymentConfig).
      2. Öffnen Sie die Datei `scripts/processIdHere/setupPayment.groovy` in Ihrer IDE und ersetzen Sie die dortigen Platzhalter durch Ihre Werte.
         Wir empfehlen [Prozessparameter](https://doku.pmp.seitenbau.com/spaces/DFOV2/pages/64717073/OZG-Hub+Prozessparameterbezug+%C3%BCber+externe+Systeme) für die Konfiguration zu verwenden, da dies eine spätere Änderung ohne neues Deployment des Prozesses ermöglicht.
         Achten Sie darauf, die Datei `scripts/processIdHere/readProcessParameters.groovy` anzupassen, falls Sie neue Prozessparameter einführen. 
    - Falls **Nein (Keine Bezahlung)**:
      1. Entfernen Sie im Prozessmodell die Schritte `Bezahlung konfigurieren` und `Bezahlung`
      2. Setzen Sie die ausgehende Verbindung des *Exclusive Gateways* so, dass es direkt mit dem nächsten Schritt `PDF generieren` verbunden ist.
      3. Löschen Sie die Datei `scripts/processIdHere/setupPayment.groovy`
23. Passen Sie den Datentransfer an Fit-Connect an:
    1. Öffnen Sie `scripts/processIdHere/prepareFitConntectTransfer.groovy` in Ihrer IDE und befüllen Sie die Variable `fitConnectPayload` mit einem Ihrem Fachverfahren entsprechenden Wert.
    2. Prüfen Sie, ob die vorgeschlagene Logik zum Ermitteln der Anhänge (d.h. das Setzen der Variable `fitConnectAttachments`) in Ihrem Fachkontext sinnvoll ist.
       Falls nicht, ändern Sie diese ab.
    3. Passen Sie die Properties des `Daten an FIT-Connect senden` Servicetasks an:
       ![img.png](manual-resources/process-edit-fitconnect-properties.png)
       Alle Properties sind [in der Dokumentation unter "Einreichungen bei FIT-Connect"](https://doku.pmp.seitenbau.com/display/DFOV2/Einreichungen+bei+FIT-Connect) gelistet.
24. Passen Sie die Nachricht an das Nutzerkonto Bund der antragstellenden Person an, indem Sie die beiden Platzhalter im `Nachricht an Nutzerkonto Bund schicken` durch Ihre Werte ersetzen:
    ![img.png](manual-resources/process-edit-nutzerkonto-bund-message.png)
25. Passen Sie die Abschlussseite an:
    Ersetzen Sie den Platzhalter im Attribut `Name` (im Reiter `General`) und
    ersetzen Sie den Platzhalter für die nächsten Schritte im Attribut `Documentation` (im Reiter `General`).

### Formulare bearbeiten

OZG-Hub Formulare werden als JSON-Dateien im Verzeichnis `forms` gespeichert.
Es ist also möglich, diese mit einem Texteditor zu bearbeiten, falls Sie das entsprechende JSON-Schema kennen.
Dieses ist in der [Dokumentation unter "Aufbau eines Formulars"](https://doku.pmp.seitenbau.com/display/DFOV2/Aufbau+eines+Formulars) beschrieben.

Einfacher ist jedoch die Bearbeitung mit dem grafischen Editor.
Sie starten diesen über folgenden gradle-Befehlt:

```bash
./gradlew startLocalHttpServer # launch formdesigner and processdesigner
```

Dabei wird ein lokaler Server gestartet, der auf einen freien Port hört.
Rufen Sie anschließend die URL auf, die vom Gradle-Befehl ausgegeben wird.
Hier finden Sie nun alle, im Unterorder `forms` verfügbaren, Formulare und einen Button um den Server zu beenden.
Wenn Sie ein Formular auswählen wird dies an den Formulardesigner des OZG-Hub-Dev-Systems übertragen, um dort bearbeitet zu werden.
Die Verwendung des Formulardesigners ist nicht Bestandteil dieser Anleitung, kann aber [Dokumentation für Online-Dienste-Hersteller unter "Formulardesigner"](https://doku.pmp.seitenbau.com/display/DFOV2/Formulardesigner) eingesehen werden.

Durch einen Klick auf `Speichern und Beenden` (oder nur `Speichern`) wird die Formulardefinition wieder an ihren lokalen Server übertragen, welcher diese anschließend im `forms` Verzeichnis abspeichert.
Um die Änderungen im git-Versionsverlauf nachvollziehen zu können, empfehlen wir dringend die Datei anschließend von Ihrer IDE auto-formatieren zu lassen.

### Prozess deployen und testen

#### Unit-Tests konfigurieren und ausführen

Unit-Tests sind automatisch ablaufende Schritte, welche mögliche Fehler im Prozess oder Formular aufdecken sollen.
Diese werden als [Spock](https://spockframework.org/)-Test im Verzeichnis `tests` gespeichert.
Als (gerne durch Sie anpassbares) Beispiel dient die Datei `tests/ExampleTest.groovy`.

Des Weiteren wird die Datei `tests/ValidFormSpecification.groovy` bereitgestellt, welche für jedes Formular die Komponente `FormValidator` ausführt.
Diese prüft typische Fehler in den Formularen, wie z. B. Feld-Referenzen auf Felder, die gar nicht vorhanden sind.
Bitte passen Sie die Dateinamen der Formulare in der Liste `forms` an.
Falls Sie ein weiteres Formular als die 3 Standardformulare hinzugefügt haben, ergänzen Sie diese bitte ebenfalls.

Tests können auf zwei Wege gestartet werden:
Entweder über die Konsole via gradlew:
```bash
./gradlew test
```
Dies sollte zu einer Meldung wie `BUILD SUCCESSFUL in 417ms` führen.
Alternativ kann der Test über eine Run Configuration aus IntelliJ heraus gestartet werden:
![img.png](manual-resources/intellij-run-tests.png)

#### Prozess bauen und auf dem Entwicklungssystem deployen

Die folgenden Befehle benötigen die 3 Parameter `OZGH_URL`, `OZGH_USER` und `OZGH_PASSWORD`. Die Werte können entweder als *environment variables* eingelesen werden (empfohlen), oder als Parameter direkt an den Gradle-Befehl übergeben werden (nicht mehr empfohlen).

[Beispiel zum Einlesen aus dem 1Password-Passwortmanager](https://github.com/OZG-Hub/ozghub-process-template/pull/23#issue-3024846505)

Beispiel zum Einlesen aus dem Bitwarden-Passwortmanager: 
```bash
export OZGH_URL=$(bw get uri "$ID_OF_CREDENTIALS")
export OZGH_USER=$(bw get username "$ID_OF_CREDENTIALS")
export OZGH_PASSWORD=$(bw get password "$ID_OF_CREDENTIALS")
```

Anschließend kann der folgende Befehl ausgeführt werden, welcher das Prozessmodell baut und es, zusammen mit den zugehörigen Formularen, auf dem System deployt.
Dabei wird eine eventuell bereits laufende Version mit gleicher Versionsnummer überschrieben.
(Dieses Verhalten ist während der Entwicklung meist gewünscht, um nicht unnötig viele unterschiedliche Versionen zu haben, sollte aber bei einem Live-Deployment nicht genutzt werden, da ggf. laufende Produktiv-Instanzen dadurch gelöscht werden.)
Weitere Informationen zu den Parametern und anderen Tasks finden sich in der [Dokumentation des Gradle-Plugins zur Prozessmodellierung](https://doku.pmp.seitenbau.com/display/DFOV2/Tasks+Gradle-PlugIn+OZG-Hub).

```bash
./gradlew buildModel deployProcess deployForms -PduplicateProcesskeyAction="UNDEPLOY" -PversionName="v1.0-SNAPSHOT" -PdeploymentName="DeploymentFromLocalRepository" -Pengine="engineV2"
```

Falls Sie in Schritt 9 des Abschnitts "Vorlage auf Ihren Prozess anpassen" eine Datei parameters.json konfiguriert haben, 
verkürzt sich der Befehl auf

```bash
./gradlew buildModel deployProcess deployForms
```

#### Prozess ausführen

Nachdem der Prozess erfolgreich auf dem Entwicklungssystem deployt wurde, kann er gestartet werden.
Die dafür notwendigen Schritte sind [in der Dokumentation für Online-Dienste-Hersteller unter "Starten von Prozessen"](https://doku.pmp.seitenbau.com/display/DFOV2/Starten+von+Prozessen) beschrieben.

#### Logs einsehen

Im Falle eines Fehlers erscheint in der Oberfläche in der Regel nur die Nachricht "Es ist ein Problem aufgetreten".
Um genauere Informationen zur Ursache des Fehlers zu finden, müssen die Logs eingesehen werden.

Dies erfolgt über einen REST-Endpunkt der jeweiligen Umgebung.
Beschrieben ist der Endpunkt und seine Parameter in der [Dokumentation des Gradle-Plugins unter "Schnittstelle zum Lesen der Logs"](https://github.com/OZG-Hub/ozghub-prozess-gradle-plugin/blob/master/Schnittstellen.md#schnittstelle-zum-lesen-der-logs).

Logs können auch ohne einen Fehler geschrieben werden, z. B. um die Antwort eines Drittsystems zu protokollieren.
Dazu kann die [Logging-Komponente der API](https://doku.pmp.seitenbau.com/display/DFOV2/Prozesslogs) verwendet werden.

### Prozess veröffentlichen

Die Schritte zum Veröffentlichen von Prozessen werden in der [Dokumentation für Online-Dienste-Hersteller unter "Livegang"](https://doku.pmp.seitenbau.com/display/DFOV2/Livegang) beschrieben.
