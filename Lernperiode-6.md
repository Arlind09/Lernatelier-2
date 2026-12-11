# Lern-Periode 6

- Name: Arlind Ismaili
- Zeitraum: 23.10.2026 bis 18.12.2026

## Grob-Planung

### Noten
Im Informatik stehe ich momentan mit einem Modul auf die 6, und zwar im Modul 231.
Also ein guter Start ins neue Jahr.

### Veränderungen
In dieser Lernperiode will ich mehr von den Themen praktizieren, 
die im Betrieb genutzt werden und wichtig sind, auch wenn sie langweilig sind oder erscheinen.

### Projekte / neue Technologien
- SQL mit Datenbanken arbeiten,
- Git und Github
- Web und APIs
  
<!--
Was für Projekte/neue Technologien möchten Sie gerne in dieser Lernperiode lernen?
Verlinken Sie zu den GitHub Repos Ihrer Projekte.
(Können Sie später nach und nach einfügen.)
-->
### Generelle Ziele
<!--
Was haben Sie für klare und messbare Ziele in dieser Lernperiode?
-->
Ich möchte die langweilen Themen durchstehen und nicht ein anderes Projekt anfangen.
Ich fange in dieser Lernperiode mit dem SQL-Projekt an.
## Tagesplanungen


### Planung 23.10.2026


- [x] SQL Studio herunterladen und einrichten
- [x] Die ersten schritte für SQL Tutorials schauen und die ersten wichtigen Commands lernen und verstehen
- [x] Python grundkurs starten und die ersten aufgaben erledigen


#### Tagesreflexion
Heute habe ich entschieden, einen Projekt mit Datenbanken angefangen, die auf SQL gemacht werden. Zuerst musste ich den SQLMSM wieder einrichten damit ich dort arbeiten kann. Ich musste wieder reinkommen, wie man SQL verwendet, bzw. die Commands und die Funktionen. Danach habe ich auch schon mit einem anfachen Python-Kurs gestartet. Python werde ich gebrauchen, damit ich meinen zukünftigen Progamm steuern kann und SQL die Daten liest und speichert. Nächstes mal werde ich
Ideen für mein SQL-Programm suchen.

### Planung 30.10.2026


- [x] Datenbank planen: Ich überlege mir 3 Tabellen mit jeweils mindestens 4 Spalten und ihren Beziehungen auf.
- [x] Datenbank erstellen: Ich erstelle die 3 Tabellen in SQL Server mit Primär- und Fremdschlüsseln
- [x] Datenbank ausprobieren: Ich erfasse passende Beispiele für jede Tabelle, für jede Tabelle mindestens 5 Beispiele.


#### Tagesreflexion
Heute habe ich mich entschieden, dass ich einen Gymtracker für mich erstelle, damit ich einen eigenen Plan für mein Training habe, in dem ich meine Übungen und so eintragen kann. Ich habe schon die Tabellen in SQL erstellt und getestet und die funktionieren auch aber das war auch nicht so schwierig. Jetzt bin ich schon beim Code dran und da habe ich mich entschieden, es mit C# zu programmieren.

### Planung 06.11.2026


- [x] Grundgerüst fertigstellen: Den GymTracker fehlerfrei starten und prüfen, ob «Übung hinzufügen» und «Übungen anzeigen» durch Polymorphie die richtige Methode ausführen.
- [x] Datenbank verbinden: Eine Verbindung zwischen C# und der SQL-Datenbank GymTracker einrichten. Die vorhandenen Übungen im Programm auslesen und anzeigen.
- [x] Übungen erfassen und speichern: Name, Muskelgruppe und Maschine vom Nutzer eingeben lassen und speichern. Zwei Übungen erfassen und kontrollieren, ob sie nach einem Neustart weiterhin angezeigt werden.


#### Tagesreflexion
Heute habe ich meinen GymTracker gestartet und die Menüpunkte mit Polymorphie getestet.  
Danach habe ich das Programm mit SQL Server verbunden und die Anzeige ausprobiert.  
Dabei habe ich gemerkt, dass meine eingegebene Übung bisher nur in der Konsole angezeigt wurde.  
Als Nächstes will ich zwei Übungen speichern und prüfen, ob sie nach einem Neustart noch da sind.

### Planung 20.11.2026


- [x] Übungen speichern. Den Menüpunkt «Übung hinzufügen» mit SQL verbinden und zwei Übungen über das Programm erfassen. Nach einem Neustart prüfen, ob beide angezeigt werden.
- [x] Eine der beiden Übungen über ihre ID löschen und prüfen, ob die andere weiterhin in der Liste steht.
- [x] Einen neuen Menüpunkt als eigene Klasse hinzufügen. Eine Übung auswählen, Gewicht und Wiederholungen eingeben und prüfen, ob der Satz in der Datenbank gespeichert wurde.


#### Tagesreflexion
Heute habe ich mein Ziel erreicht: Die Übungen werden jetzt in der Datenbank gespeichert und sind nach einem Neustart noch da. Vorher musste ich noch zwei Fehler beheben, beim Anzeigen und beim Löschen. Danach habe ich einen Menüpunkt für Sätze und das Gym-Abchecken eingebaut, damit ich sehe, wie oft ich trainiert habe. Am Schluss habe ich mit den Splits angefangen und die drei neuen Tabellen selbst in SQL geschrieben. Dabei habe ich gelernt, wofür IDENTITY und CHECK gut sind. Nächstes Mal gebe ich den Push/Pull/Legs-Split mit INSERT ein und baue den Menüpunkt, um einen Plan auszuwählen.

### Planung 27.11.2026


### Planung 27.11.2026

- [x] Push/Pull/Legs-Split eingeben: Den Plan, die 3 Tage und pro Tag mindestens 3 Übungen mit INSERT in die neuen Tabellen speichern. Mit einer JOIN-Abfrage prüfen, ob alle Übungen beim richtigen Tag stehen.

- [x] Menüpunkt «Plan auswählen» als eigene Klasse programmieren: Alle Pläne anzeigen, einen über die ID auswählen und seine Tage mit Übungen, Sätzen und Wiederholungen ausgeben. Mit Push/Pull/Legs und einer falschen ID testen.

- [x] Website vorbereiten: Ein Tutorial zu ASP.NET Core Web API anschauen und ein leeres Web-API-Projekt erstellen, das im Browser startet. Eine einfache HTML-Seite mit dem Titel «GymTracker» und einem Menü anzeigen.


#### Tagesreflexion
Heute habe ich den Push/Pull/Legs-Split mit INSERT in die Datenbank eingegeben und mit einer JOIN-Abfrage geprüft, ob alle Übungen beim richtigen Tag stehen. Bei der JOIN-Abfrage musste ich zuerst herausfinden, welche Spalten zusammengehören. Danach habe ich den Menüpunkt «Plan auswählen» programmiert, der die Tage mit ihren Übungen anzeigt. Schwierig war, die JOIN-Abfrage aus SSMS in meinen C#-Code zu übernehmen. Am Schluss habe ich ein leeres Web-API-Projekt erstellt und eine erste HTML-Seite angezeigt, damit ich nächstes Mal mit der Website weitermachen kann. Nächstes Mal will ich die Übungen auf der Website anzeigen.

### Planung 04.12.2026

- [x] Datenbank mit der Web API verbinden: Die Klasse Datenbank mit dem Verbindungstext ins Web-API-Projekt übernehmen und das Paket Microsoft.Data.SqlClient installieren. Prüfen, ob das Projekt ohne Fehler startet.
- [x] Ersten API-Endpunkt programmieren: Einen GET-Endpunkt /uebungen erstellen, der alle Übungen aus der Datenbank als JSON zurückgibt. Im Browser die Adresse aufrufen und prüfen, ob alle Übungen angezeigt werden.
- [x] Übungen auf der HTML-Seite anzeigen: Mit JavaScript und fetch() die Übungen vom Endpunkt /uebungen holen und in einer Tabelle mit Name, Muskelgruppe und Maschine anzeigen. Eine neue Übung in SSMS hinzufügen und prüfen, ob sie nach dem Neuladen auf der Seite erscheint.


#### Tagesreflexion
Heute habe ich mit der Website angefangen. Ich habe ein Web-API-Projekt erstellt und mit meiner Datenbank verbunden, weil der Browser nicht direkt auf SQL zugreifen darf. Danach habe ich den Endpunkt /uebungen programmiert, der die Übungen als Liste von records ausliest und als JSON zurückgibt. Fehler wie die falsche Reihenfolge im record oder eine fehlende Klammer konnte ich mit der Fehlerliste finden. Am Schluss habe ich eine HTML-Seite gemacht, die die Übungen mit fetch() holt und in einer Tabelle anzeigt. Nächstes Mal gebe ich zuerst den Push/Pull/Legs-Split ein.

### Planung 11.12.2026

- [x] Push/Pull/Legs-Split eingeben: Den Plan, die 3 Tage und pro Tag mindestens 3 Übungen mit INSERT in die Tabellen speichern. Mit einer JOIN-Abfrage prüfen, ob alle Übungen beim richtigen Tag stehen.
- [x] Übung über die Website hinzufügen: Einen POST-Endpunkt /uebungen erstellen und auf der HTML-Seite ein Formular für Name, Muskelgruppe und Maschine einbauen. Eine Übung über das Formular speichern und prüfen, ob sie danach in der Tabelle erscheint.
- [x] Übung über die Website löschen: Einen DELETE-Endpunkt /uebungen/{id} erstellen und in jeder Tabellenzeile einen Löschen-Knopf einbauen. Eine Übung löschen und prüfen, ob sie aus der Tabelle und aus der Datenbank verschwindet.
- [x] Gym abchecken über die Website: Einen POST-Endpunkt /gymtage erstellen und auf der Seite einen Knopf «Heute im Gym» einbauen. Prüfen, ob der Tag gespeichert wird und ein zweiter Klick keinen doppelten Eintrag macht.
- [x] Gym-Tage anzeigen: Einen GET-Endpunkt /gymtage erstellen und auf der Seite anzeigen, an welchen Tagen ich im Gym war und wie oft diese Woche.


#### Tagesreflexion

Heute ist meine Website zum ersten Mal richtig interaktiv geworden. Zuerst habe ich schnell den Push/Pull/Legs-Split mit INSERT eingegeben und mit einer JOIN-Abfrage geprüft. Dann kam der grössere Teil: ein Formular, mit dem ich über einen POST-Endpunkt neue Übungen direkt auf der Website speichern kann, und ein Löschen-Knopf in jeder Zeile, der einen DELETE-Endpunkt aufruft. Schwierig war, dass die Tabelle nach dem Hinzufügen oder Löschen neu geladen wird Zum Schluss habe ich das Gym-Abchecken eingebaut: Ein Klick auf «Heute im Gym» trägt den Tag ein, und darunter sehe ich sofort, wie oft ich diese Woche trainiert habe. Nächstes Mal will ich die Website mit CSS gestalten und die Pläne anzeigen.

### Planung 18.12.2026

- [ ] Pläne auf der Website anzeigen: Einen GET-Endpunkt /plaene erstellen, der alle Pläne mit ihren Tagen und Übungen per JOIN ausliest. Auf der Seite den Push/Pull/Legs-Split mit allen Tagen, Übungen, Sätzen und Wiederholungen anzeigen.
- [ ] Plan auswählen: Auf der Website eine Auswahlliste mit allen Plänen einbauen. Beim Auswählen nur die Tage und Übungen dieses Plans anzeigen und mit einem zweiten Test-Plan prüfen, ob der Wechsel funktioniert.
- [ ] Satz über die Website erfassen: Einen POST-Endpunkt /saetze erstellen und ein Formular mit Übung, Gewicht und Wiederholungen einbauen. Einen Satz speichern und in SSMS prüfen, ob er mit dem heutigen Training gespeichert wurde.
- [ ] Website mit CSS gestalten: Eine eigene CSS-Datei in wwwroot erstellen und Tabellen, Knöpfe und Formulare einheitlich gestalten. Die Seite so aufteilen, dass Übungen, Gym-Tage und Pläne klar getrennt sind.


#### Tagesreflexion


## Lernperiode Reflexion
<!--
Am Ende der Lernperiode schreiben Sie eine Reflexion über die gesamte Lernperiode.
Mögliche Themen: Wie gut passt Ihr Endresultat zu dem, was Sie sich vorgenommen
hatten? Unterm Strich, was ist Ihr grösstes Lernresultat? Was nehmen Sie für die
Zukunft mit aus dieser Lernperiode?
Umfang: 100 - 200 Wörter (ungefähr 6 - 12 Sätze)
-->

...Ihr Text...
