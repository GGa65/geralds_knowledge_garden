---
{"dg-publish":true,"permalink":"/atlas/notes/live-test-obsidian-publish/","tags":["class/note"],"noteIcon":"","created":"2026-08-10T09:31:19.398+02:00","updated":"2026-08-10T09:31:19.399+02:00","dg-note-properties":{"tags":["class/note"],"created":"2026-05-10","up":null,"related":null,"template":"[[Templates/GGa Note Template]]","Zielfolder":["+Atlas/Notes"]}}
---

# Meine Live-Test-Instanz
Die veröffentlichte Instanz meines Obsidian-Publish-Tests findet ihr unter 
https://publish.obsidian.md/zettelkaestchen


Ich muss das hier aufschreiben, weil diese Notiz parallel ebenfalls unter [Knowledge-garden.de](https://knowledge-garden.de) publiziert wird.

## 1. Initialisieren des Service
DAS IST EINFACH!

Auf obsidian.md einfach den  Service aktivieren und man kann sofort loslegen.
https://obsidian.md/publish

Der Service ist nicht kostenfrei. Man zahlt 10 $ pro Monat bei monatlicher Zahlungsweise, kann aber auch jährlich zahlen und kommt dann auf 8 $ pro Monat, ist aber mindestens ein Jahr gebunden.

Man kann ohne eigene Domain starten. So habe ich das - im Moment - aktiv.

## 2. Konfiguration im Vault
Auch das is EINFACH.

- Die Obsidian-eigene Erweiterung "Veröffentlichen" muss aktiviert werden
- dann kann man über den Befehl "Veröffentlichen" (oder das entsprechende Ribbon) den Publizierungsdialog aufrufen und dort auf die Einstellungen ⚙️ gehen.
- ich finde, dort ist alles zunächst selbsterklärend. Ich komme im Moment ohne eigene Domain aus.

Man sollte sich überlegen, welche Notes aus dem eigenen Vault zu veröffentlichen sein sollen. Denen sollte man eine Datei-Eigenschaft / eine Property `publish: true` zuordnen und korrekt setzen, dann filtert der Publizierungs-Prozess alles andere aus und veröffentlicht nur jene Notizen, die entsprechend markiert sind.

Wer mit Templates für verschiedene Notiz-Typen arbeitet, sollte in den Templates die Property mit Property-Typ "Kontroll-Kästchen" versehen als `publish: false` vorkonfigurieren, dann kann eine neue Notiz mit nur einem Klick zur Veröffentlichung markiert werden.

## 3. Eigene Domain
ich versuche mich Punkt für Punkt an die Anleitung zu halten.
- cloudflare Account
- alles schritt für schritt wie beschrieben
Aber die Weiterleitung funktioniert nicht. Ich werden laut Fehlermeldung zu oft weitergeleitet.

Insofern stelle ich die Versuche ein, mich mit meiner eigenen Domain zu verbinden.


--
May 2026

--


---
> [!question] Du hast Fragen zum Beitrag oder zur Site?
> Kontaktiere mich gerne über das Formular https://letterbird.co/gerald-g und nimm dabei auf diese Seite hier Bezug! Trau Dich!
> 
