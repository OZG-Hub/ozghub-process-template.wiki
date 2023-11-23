# Benutzungsanleitung

Dieses Repository ist eine Vorlage um möglichst einfach Prozesse auf dem [OZG-HUB](https://www.ozg-hub.de/) bereitstellen zu können.
Das dabei durchlaufene Prozessmodell ist ein durch das Innenministerium Baden-Württemberg und die Sächsische Staatskanzlei freigegebenes Standardmodell, um ein möglichst ähnliches Verhalten für alle Prozesse zu gewährleisten.
Gleichzeitig sollen Mehraufwände für häufig anfallende Aufgaben reduziert werden.

## Zielgruppe

Diese Vorlage richtet sich an Personen, die Erfahrung in der Softwareentwicklung haben (d. h. beispielsweise das Versionskontrollsystem _git_ benutzen und _groovy_-Code lesen können).
Weniger technisch versierte Personen werden wahrscheinlich mehr Erfolg finden, indem Sie den [Amt24-Blaupauseprozess](https://github.com/Seitenbau/Amt24-Blaupauseprozess) nutzen oder ihre Prozesse durch einen Dienstleister entwickeln lassen.

## Vorgehen zur Nutzung der Vorlage

Hinweis: Diese Anleitung behandelt nur technische Schritte.
Das organisatorische Vorgehen (z. B. wie Sie ein Nutzerkonto bekommen) ist in der [Dokumentation für Online-Dienste-Hersteller unter "Ablauf OZG-Hub"](https://doku.pmp.seitenbau.com/display/DFO/Ablauf+OZG-Hub#AblaufOZGHub-Zug%C3%A4ngebeantragen) zu finden. 

### Vorbedingungen

1. Prüfen Sie, ob Java mindestens in der Version 17 installiert ist. Beispielsweise über
   ```bash
   java --version
   ```
2. Installieren Sie eine IDE, welches Groovy-Code verarbeiten kann. Wir empfehlen [IntelliJ IDEA](https://www.jetbrains.com/idea/) und dieses Template beinhaltet bereits entsprechende Einstellungen, um die Nutzung von IntelliJ einfach zu machen. (Hinweis: Die Community Edition ist ausreichend.)
3. Installieren Sie die IDE [Eclipse](https://www.eclipse.org/downloads/).
4. Installieren Sie das `Activiti Plugin`
   1. Öffnen Sie das Menü für neue Software:
      !["Help", dann "Install new Software"](manual-resources/eclipse-add-software.png)
   2. Wählen Sie "Add":
      !["Add" Button in der rechten oberen Hälfte des Fensters](./manual-resources/eclipse-add-source.png)
   3. Tragen Sie als "Name" einen beliebigen passenden Wert ein. Wir verwenden "Activiti"
   4. Tragen Sie bei "Location" `https://www.activiti.org/designer/update` ein
   5. Bestätigen Sie per Klick auf "Add"
   6. Wählen Sie die eben hinzugefügte Seite über "Work with" aus (1), wählen Sie das einzige verfügbare Plugin aus (2) und klicken Sie auf Next (3): 
      !["Work with" links oben, Auswahl des Plugins in der Checkbox-Liste](./manual-resources/eclipse-select-plugin.png)
   7. Folgen Sie dem Rest des Wizards
5. Erstellen Sie eine Kopie dieses Repositories, z. B. über die "Fork"-Funktion von GitHub.
6. Klonen Sie die erstellte Kopie auf Ihren Arbeitsrechner und wechseln Sie in das entsprechende Verzeichnis.


### Vorlage auf Ihren Prozess anpassen

1. Hinweis: Öffnen Sie noch nicht Ihre IDE, da noch Projektdateien angepasst werden müssen.)
2. Entscheiden Sie sich für die ID Ihres Prozesses. Vermeiden Sie Sonderzeichen. Wir empfehlen, Kunden- und Prozessname im camelCase aneinander zu reihen, z. B. `musterstadtBeispielBeantragen`.
3. Benennen Sie die Datei `models/customerNameProcessName.bpmn` entsprechend um. z. B. `models/musterstadtBeispielBeantragen.bpmn`
4. Benennen Sie das Verzeichnis `scripts/processIdHere` ebenfalls entsprechend.
   Ändern Sie die package-Namen innerhalb der Script-Dateien in diesem Verzeichnis.
5. Passen Sie die Datei `README.md` so an, dass Sie Ihren Prozess (und nicht mehr die Prozess-Vorlage) beschreibt.
6. Ändern Sie den Projektnamen von IntelliJ, indem Sie ihn in der Datei `.idea/.name` auf ihre Prozess-ID setzen.
7. Passen Sie den Namen (Attribut `rootProject.name`) ebenfalls in der Datei `settings.gradle` auf ihre Prozess-ID an.
8. Initialisieren Sie das "Commons Submodule". Dies ist ein [separates Git-Repository](https://github.com/OZG-Hub/serviceportale-commons), welches in Ihr Projekt eingebunden wurde und Funktionen beinhaltet, welche in vielen unterschiedlichen OZG-Hub-Prozessen benötigt werden können. Technisch wird es als [git submodule](https://git-scm.com/book/en/v2/Git-Tools-Submodules) eingebunden. 
   ```bash
   git submodule update --init --recursive
   ```
9. Commiten Sie Ihre Anpassungen, z. B. mit der Commit-Message `Fill placeholders from template files with project-specific config`.
10. Öffnen Sie nun das Projekt mit Ihren IDEs IntelliJ und Eclipse
11. Wenn Sie die Datei `models/ihreProzessId.bpmn` in Eclipse öffnen müssten Sie in der oberen Bildschirmhälfte das Prozessmodell als BPMN-Diagramm und in der unteren Bildschirmhälfte einen Tab `Properties` sehen.
    **TODO: BILD EINFÜGEN WENN PROZESSMODELL FERTIG IST**
    - Falls Sie die BPMN-Grafik nicht sehen, prüfen Sie bitte, ob das Activiti Plugin korrekt installiert wurde.
    - Falls Sie den `Properties`-Tab nicht sehen, aktivieren Sie diesen bitte über: `Window` (auf der Menüleiste) → `Show View` → `Other` → `General` → `Properties`
12. Klicken Sie auf eine weiße Fläche im Prozess um im `Properties` Tab die Properties des gesamten Prozessmodells anzuzeigen:
    ![Properties des Prozesses](manual-resources%2Fprocess-properties.png)
    1. Tauschen Sie, im Attribut `Id`, `MANDANTENID` durch die ID Ihres Mandanten auf dem OZG-Hub aus.
       (Das Beantragen einer Mandanten-ID ist in der [Dokumentation unter "Ablauf OZG-Hub" → "Zugänge beantragen"](https://doku.pmp.seitenbau.com/display/DFO/Ablauf+OZG-Hub#AblaufOZGHub-Zug%C3%A4ngebeantragen)) beschrieben.
    2. Tauschen Sie, im Attribut `Id`, den Text `customerNameProcessNameAllCamelCase` durch Ihre Prozess-ID aus
    3. Tauschen Sie Text im Attribut `Name` durch den anzuzeigenden Prozessnamen aus.
       Dieser Text wird den Prozessnutzern an mehreren Stellen angezeigt.
       Leerzeichen und Sonderzeichen sind möglich.
       Gute Prozessnamen sind treffend, kurz, prägnant und verständlich, zum Beispiel: `Hund anmelden`, `SEPA-Lastschriftmandat einrichten` oder `Open-Air Veranstaltung ankündigen`.
13. Falls Ihr Prozess Prozessparameter nutzt, befolgen Sie diese Schritte:
    1. Lassen Sie diese Parameter im *Jesaja* System eintragen.
       Nehmen Sie dazu bitte Kontakt mit den Online-Dienst-Betreuern unter ozg-hub@seitenbau.com auf.
    2. Ergänzen Sie in der Datei `scripts/processId/readProcessParameters.groovy` ihre Parameter in der Liste `expectedParameters`.
    3. Fügen Sie in der gleichen Datei (am Kommentar `Add additional checks for expected values`) weitere Checks ein, welche die Korrektheit der Prozessparameterwerte prüft.
       Werfen Sie eine `IllegalStateException` mit einer hilfreichen Fehlermeldung, falls die Nutzer einen Fehler beim Einstellen der Werte gemacht haben.
       Beispielsweise könnten Sie prüfen, ob ein Parameter `costInCent`, welcher die Antragskosten steuert, ausschließlich aus Zahlen besteht und einen positiven Wert hat.


# TODO - Dinge die noch in die Anleitung an der richtigen Stelle aufgenommen werden müssen
- Unit-Tests laufen lassen
- ValidFormSpecification anpassen
