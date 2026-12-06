# Meine Aufgaben - Anleitung

Persönliche Aufgabenverwaltung für das iPhone, angelehnt an das **Eisenhower-Prinzip**. Die App läuft im Browser (DuckDuckGo) und speichert alle Aufgaben lokal auf dem Gerät.

- **Adresse:** https://pkretz1965.github.io/iphone-todo/
- **Version:** 2.1

---

## Wichtig zuerst: Seite "feuerfest" machen

DuckDuckGo löscht beim Antippen des Feuer-Symbols oder bei der automatischen Datenlöschung alle Website-Daten. **Dabei würden auch alle Aufgaben gelöscht.**

Damit das nicht passiert, muss die Seite im Browser als **feuerfest** markiert werden:

1. Die App-Adresse in DuckDuckGo öffnen.
2. Unten auf das Menü (drei Punkte) tippen.
3. **Feuerfest machen** wählen und bestätigen.

Kontrolle: Unter **Einstellungen > Datenlöschung > Feuerfeste Websites** muss `pkretz1965.github.io` aufgeführt sein.

Feuerfeste Websites bleiben bei jeder Datenlöschung erhalten. Trotzdem gilt: **regelmässig ein Backup exportieren** (siehe unten).

---

## Grundlage: das Eisenhower-Prinzip

Die Aufgabenverwaltung lehnt sich an das **Eisenhower-Prinzip** an. Aufgaben werden nach **Dringlichkeit** und **Wichtigkeit** eingeordnet, damit man sich auf das Wesentliche konzentriert:

| Eisenhower-Prinzip | Umsetzung in der App |
|---|---|
| wichtig und dringend: sofort selbst erledigen | **Erledigen** |
| wichtig, aber nicht dringend: terminieren | **Terminieren** |
| dringend, aber weniger wichtig: delegieren | **Überwachen** |
| weder wichtig noch dringend: weglassen | keine Kategorie, solche Aufgaben werden gelöscht |

Die Einteilung ist nicht fix: Ändert sich die Dringlichkeit, wird die Aufgabe über das Menü **Verschieben** in eine andere Kategorie gelegt.

---

## Aufbau

Die App hat zwei **Bereiche**, die oben umgeschaltet werden: **Privat** und **Business**.

Jeder Bereich hat drei **Kategorien**:

| Kategorie | Farbe | Bedeutung |
|---|---|---|
| **Erledigen** | Rot | wichtig und dringend, sofort selbst erledigen |
| **Terminieren** | Blau | wichtig, aber nicht dringend, einplanen |
| **Überwachen** | Orange | delegiert, im Blick behalten |

Die Zahl beim Bereich zeigt die offenen Aufgaben des ganzen Bereichs, die Zahl bei der Kategorie die offenen Aufgaben dieser Kategorie.

---

## Bedienung

### Aufgabe erfassen
Text im Eingabefeld der gewünschten Kategorie eingeben und auf **+** tippen. Die Aufgabe wird im gerade gewählten Bereich angelegt.

### Aufgabe erledigen
Auf den **Kreis** links neben der Aufgabe tippen und mit **Bestätigen** abschliessen. Die Aufgabe verschwindet danach aus der Ansicht "Offen".

Eine erledigte Aufgabe lässt sich unter **Erledigt** oder **Alle** durch Antippen des grünen Hakens wieder öffnen.

### Menü einer Aufgabe
Über die drei Punkte rechts neben der Aufgabe:

| Funktion | Beschreibung |
|---|---|
| **Bearbeiten** | Text der Aufgabe ändern |
| **Teilaufgabe hinzufügen** | Unterpunkt zur Aufgabe erfassen |
| **Verschieben** | in jede andere Kategorie, auch von Privat nach Business und umgekehrt; Teilaufgaben werden mitverschoben |
| **Löschen** | Aufgabe inkl. Teilaufgaben endgültig löschen, nur nach **Bestätigen** |

### Teilaufgaben
- Durch Antippen des Kreises abhaken oder wieder öffnen, ohne Rückfrage.
- Über die drei Punkte bearbeiten oder löschen (Löschen nur nach **Bestätigen**).

### Filter
- **Offen**: nur offene Aufgaben
- **Erledigt**: nur erledigte Aufgaben
- **Alle**: alles

---

## Bestätigen statt Rückgängig

Es gibt keine Rückgängig-Funktion. Stattdessen verlangt die App bei jeder heiklen Aktion eine Bestätigung:

- Aufgabe als erledigt markieren
- Aufgabe oder Teilaufgabe löschen
- Backup importieren

Mit **Abbrechen** oder einem Tippen ausserhalb des Fensters bleibt alles unverändert.

---

## Export und Backup

Die Schaltflächen befinden sich unten in der App.

### Als Word-Datei exportieren
Erstellt die Datei `Aufgaben_JJJJ-MM-TT.docx` zum Lesen, Drucken oder Weitergeben:

- zuerst eine Tabelle **Privat**, danach eine Tabelle **Business**
- Spalten: Kategorie, Aufgabe, Teilaufgaben, Status
- erledigte Einträge grau und durchgestrichen
- enthält immer **alle** Aufgaben, unabhängig vom Filter

Die Word-Datei kann **nicht** wieder importiert werden.

### Backup exportieren
Speichert alle Aufgaben in der Datei `todo_backup_JJJJ-MM-TT.json`. Diese Datei an einem sicheren Ort ablegen (z. B. Dateien-App oder OneDrive).

**Empfehlung:** mindestens einmal pro Woche und vor jeder Änderung an der App.

### Backup importieren
Stellt die Aufgaben aus einer Backup-Datei wieder her. **Die aktuelle Liste wird dabei vollständig ersetzt**, deshalb ist eine Bestätigung nötig.

---

## Datenspeicherung

- Die Aufgaben werden **nur auf diesem iPhone in diesem Browser** gespeichert.
- Es gibt **keine Synchronisation** mit anderen Geräten oder Browsern und keine Übertragung an einen Server.
- Die Daten bleiben beim Schliessen des Browsers erhalten, sofern die Seite **feuerfest** ist.
- Wird die App in einem anderen Browser geöffnet, ist die Liste dort leer. Mit "Backup importieren" kann sie übertragen werden.
