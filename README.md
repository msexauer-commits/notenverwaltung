# Korrekturhilfe

Die Korrekturhilfe verwaltet die Leistungsnachweise aller Lerngruppen eines Schuljahres:
Punkte erfassen, Noten automatisch berechnen, Rückmeldezettel und Notenspiegel ausgeben
und am Ende des Jahres gewichtet auswerten.

Sie besteht aus **einer einzigen HTML-Datei** (`index.html`). Es gibt keine Installation,
keinen Server und kein Benutzerkonto. Die Datei enthält **keine Schülerdaten**. Namen,
Punkte und Noten bleiben immer auf dem eigenen Gerät.

**Web-App (iPad):** https://msexauer-commits.github.io/notenverwaltung/

---

## Inhalt

- [Erste Schritte](#erste-schritte)
- [Funktionen](#funktionen)
- [Speichern und Sichern](#speichern-und-sichern)
- [Nutzung auf dem iPad](#nutzung-auf-dem-ipad)
- [PC und iPad abwechselnd nutzen](#pc-und-ipad-abwechselnd-nutzen)
- [Tastenkürzel](#tastenkürzel)
- [Datenschutz](#datenschutz)
- [Neue Version einspielen](#neue-version-einspielen)

---

## Erste Schritte

1. Die Korrekturhilfe öffnen: am PC `index.html` in **Chrome oder Edge**, auf dem iPad die
   Web-App (siehe [Nutzung auf dem iPad](#nutzung-auf-dem-ipad)).
2. **Schuljahr anlegen** (oben „+ Schuljahr“). Zum Ausprobieren gibt es ein **Beispiel**.
3. Links **„+ Lerngruppe“**: Bezeichnung, Fach, Notensystem und die Namen eintragen. Die
   Namen lassen sich per Kopieren und Einfügen übernehmen, z. B. aus Excel oder dem Schulmanager.
4. In der Lerngruppe **„+ Leistungsnachweis“**: Titel, Datum, Bewertungsart, Kategorie,
   Gewicht und die Aufgaben mit ihrer Höchstpunktzahl.
5. Punkte erfassen, im Tab **Ausdruck** die Rückmeldezettel erstellen.
6. **Speichern** nicht vergessen.

Eine bebilderte Anleitung steckt in der Korrekturhilfe selbst, oben rechts unter **„?“**.

---

## Funktionen

### Lerngruppen und Schuljahre
- Beliebig viele Lerngruppen je Schuljahr, mit Fach, Klasse bzw. Jahrgangsstufe und Kurs.
- **Notensysteme:**
  - MSS-Punkte (00–15)
  - Noten 1–6
  - Noten mit Tendenz
  - Skala ++ / + / o / − / −−
- Ein neues Schuljahr kann Lerngruppen samt Namen und Kategorien übernehmen.
- **Export und Import** von Lerngruppen, z. B. zur Übergabe an eine andere Lehrkraft.

### Leistungsnachweise und Punkte erfassen
- Aufgaben und Teilaufgaben mit Höchstpunktzahl, dazu **Aufgabengruppen** mit Summenspalten.
- Schnelle Eingabe:
  - Enter bzw. ↓ springt zur nächsten Person, Tab zur nächsten Aufgabe.
  - **+ / −** ändert die Punkte um 0,5.
  - Rechenausdrücke wie `=1,5+3` sind erlaubt.
  - `nb` bedeutet „nicht bearbeitet“.
- Ganze Blöcke aus **Excel einfügen**, auch Aufgabenbezeichnungen und Höchstpunkte.
- **Notenschlüssel** über die Grenze für 4- (üblich 40 %). Dazu ein Abzug von der
  Höchstpunktzahl, z. B. für eine zu schwere Teilaufgabe.
- Ergebnisspalten:
  - Übersicht je Aufgabe
  - ∆P (fehlende Punkte bis zur nächsten Notenstufe)
  - Punkte, Prozent, MSS, Note
  - Gesamtnote, **manuell überschreibbar**
- **Dreierprobe:** beste, mittlere und schlechteste Arbeit, laufend aktualisiert, mit Formular.
- **Nachschreiben** mit eigenem Datum und eigener Bezeichnung je Person.
- **Rückgängig und Wiederholen** (bis zu 100 Schritte) mit Verlauf aller Änderungen.

### Bewertung nach Kriterien
- Für Referate, Präsentationen, Projekte, Aufsätze oder Portfolios.
- Bereiche mit Gewicht. Jeder Bereich enthält eines davon:
  - **Kriterien** (++ … −−)
  - **Aufgaben mit Punkten**
  - **Negativkorrektur** (Fehlerzahl)
- Fach- und allgemeine **Vorlagen** für Bereiche und Kriterien, dazu eigene Vorlagen.
- Ergebnis je Bereich automatisch, manuell änderbar. Die Gesamtnote ist das gewichtete Mittel.

### Kommentare
- Kommentare je Aufgabe, Kriterium oder Bereich, dazu ein **Gesamtkommentar** je Person.
- **Kommentar-Bausteine** je Fach. In den modernen Fremdsprachen stehen sie in der Zielsprache.
- Die Kommentare sprechen die Person mit ihrem **Vornamen** an.
- Eigene Bausteine anlegen, vorhandene bearbeiten, sortieren und ausblenden.
- Einfache Formeln: `x_1` wird tiefgestellt, `x^2` hochgestellt.

### Ausdruck und PDF
- **Rückmeldezettel** je Person:
  - Tabelle, Diagramm, Ø der Lerngruppe und Notenspiegel
  - Kommentare, Note und Datum
- Das Format lässt sich wählen: Hoch oder Quer, farbig oder schwarz-weiß.
- Die Zettel werden so auf die Seiten verteilt, dass sie sich **im Stapel schneiden** lassen.
- **Kommentarübersicht** für die Lehrkraft und Formular der **Dreierprobe**.
- Notentabelle, Jahresübersicht, Einzelansicht je Person, Sitzplan und Checklisten.
- Am PC über den Druckdialog. Auf dem iPad entsteht direkt eine **PDF-Datei**.

### Auswertung
- **Notenspiegel**, Notentabelle mit Punktgrenzen, Punkteverteilung je Aufgabe.
- **Anforderungsbereiche** (AFB I–III) mit Vergleich zum Zielanteil.
- **Jahresübersicht** je Lerngruppe:
  - **Kategorien** mit Gewichten, auch ineinander verschachtelt, z. B. Schriftlich › Klassenarbeiten
  - gewichtetes Gesamtergebnis
- **Einzelansicht** je Person für Elterngespräche oder Zeugniskonferenzen.

### Sitzplan, mündliche Bewertung und Checklisten
- Sitzplan in Reihen, Tischgruppen, U-Form oder frei im Karo.
- **Mündliche Bewertung** im Sitzplan:
  - linker Rand = schlechter, rechter Rand = besser, Mitte = o
  - fehlt
  - Kommentar je Stunde
- Übersicht aller Stunden mit Ø je Person. Auf Wunsch geht der Ø als Kategorie in die
  Gesamtbewertung ein.
- **Checklisten**, z. B. für Hausaufgaben, Elternbriefe oder Material: im Sitzplan abhaken
  (✓ / ✗), mit Übersicht und Ausdruck.

---

## Speichern und Sichern

Zwischen zwei Speichervorgängen merkt sich der Browser jede Eingabe automatisch.

| | PC (Chrome / Edge) | iPad (Web-App) |
|---|---|---|
| **Speichern** | in `Korrekturhilfe_Daten.json` im Ordner der Korrekturhilfe | Teilen-Menü › „In Dateien sichern“ |
| **Tagessicherung** | automatisch im Unterordner `Sicherungen` | – |
| **Öffnen** | gespeicherte Datei oder eine Tagessicherung | Datei aus der Dateien-App |
| **Erinnerung** | Warnung beim Schließen mit ungespeicherten Änderungen | Hinweis, wenn die letzte Sicherung länger als einen Tag her ist oder seitdem viel geändert wurde |

> Firefox und Safari am PC laden beim Speichern jeweils eine Datei in den Download-Ordner.

### Verschlüsselte Sicherung
- Die gespeicherte Datei, die Tagessicherungen und Kopien sind mit einem **Sicherungspasswort**
  verschlüsselt (AES-256-GCM, Schlüssel per PBKDF2 aus dem Passwort).
- Das Passwort muss **mindestens 6 Zeichen** haben und **Buchstaben und Ziffern** enthalten.
- Es wird beim ersten Speichern festgelegt und danach **einmal je Sitzung** abgefragt.
  Beim Öffnen einer Sicherung wird es verlangt, auch am anderen Gerät.
- Ändern lässt es sich unter **⚙ › Sicherungspasswort**. Ältere Sicherungen bleiben nur mit
  dem alten Passwort lesbar.
- **Ohne Passwort lassen sich die Sicherungen nicht mehr öffnen.**
- Ältere, unverschlüsselte Dateien lassen sich weiterhin öffnen.

---

## Nutzung auf dem iPad

### Einrichten
1. Die Adresse der Web-App in **Safari** öffnen.
2. **Teilen › „Zum Home-Bildschirm“** wählen.
3. Die Korrekturhilfe danach **immer über dieses Symbol** starten.

Die Web-App hat ihren eigenen Speicher. Ein normaler Safari-Tab sieht diese Daten nicht.
Außerdem löscht Safari in normalen Tabs die Daten nach etwa sieben Tagen ohne Nutzung.

### Bedienung mit Finger und Stift
- **Punktefeld lange drücken** öffnet einen senkrechten **Schieberegler**:
  - Finger nach oben = mehr Punkte, nach unten = weniger
  - halbe Punkte von 0 bis zur Höchstpunktzahl
  - Loslassen übernimmt den Wert
- Die Eingabefelder sind auf dem iPad doppelt so breit.
- **Externe Tastatur:** Zum nächsten Feld geht es mit **Alt+Tab** (zurück mit **Alt+Umschalt+Tab**).
  Safari gibt die Tab-Taste allein nicht an die Korrekturhilfe weiter.
- **Lange drücken** auf eine Schaltfläche zeigt ihren Hinweistext.
- **Spaltenkopf antippen** zeigt den Notenspiegel bzw. die Punkteverteilung.
- **Sitzplan:** erst den Namen antippen, dann den Platz.

Am PC bleibt die gewohnte Bedienung: schmale Eingabefelder, kein Schieberegler, im Sitzplan
werden die Namen gezogen.
- **Als PDF speichern:** Das Erstellen der PDF-Datei dauert **einige Sekunden**, bei vielen
  Rückmeldezetteln auch länger. Der Fortschritt wird angezeigt. Danach unten „PDF sichern …“
  antippen und im Teilen-Menü „In Dateien sichern“ oder „Drucken“ wählen.

### App-Sperre
Über das **Schloss oben in der Titelleiste** (oder **⚙ › App-Sperre einrichten**) lässt sich festlegen, dass die Korrekturhilfe beim
Öffnen und nach einer Pause mit **Face ID / Touch ID oder einem Passwort** entsperrt werden muss.
- Ist die Sperre eingerichtet, sperrt das Schloss in der Titelleiste die App sofort.
- Im Bild der App-Übersicht sind die Daten verborgen.
- **Passwort vergessen:** Die App lässt sich nur zurücksetzen. Dabei werden alle Daten auf
  dem Gerät gelöscht, danach die gesicherte Datei wieder öffnen.
- Die Sperre verbirgt die Daten, verschlüsselt sie aber nicht. Der eigentliche Schutz ist
  der **Gerätecode** des iPads.

---

## PC und iPad abwechselnd nutzen

Es gibt **keine automatische Synchronisierung**. Deshalb gilt eine feste Regel:

> **Vor dem Wechsel speichern – auf dem anderen Gerät zuerst öffnen.**

- Am einfachsten liegt der Ordner der Korrekturhilfe am PC in **OneDrive** oder **iCloud
  Drive**. Auf dem iPad wird in denselben Ordner gesichert und dabei die vorhandene Datei ersetzt.
- Beim Öffnen **warnt** die Korrekturhilfe in zwei Fällen:
  - Der Stand auf dem Gerät ist neuer als die Datei.
  - Die Datei ist älter als der zuletzt dort gespeicherte Stand.
- Nach einer längeren Pause erinnert sie daran, zuerst die Datei zu öffnen.

---

## Tastenkürzel

Am Mac bzw. iPad mit Tastatur gilt **⌘** statt **Strg**. Auf dem iPad mit externer Tastatur gilt
zusätzlich **Alt+Tab** statt **Tab**.

| Taste | Wirkung |
|---|---|
| Strg+S | Speichern |
| Strg+Z / Strg+Y | Rückgängig / Wiederholen |
| Enter / ↓ · ⇧+Enter / ↑ | nächste / vorherige Person |
| Tab · ⇧+Tab | nächste / vorherige Aufgabe |
| + / − | Punkte ± 0,5 bzw. Skala eine Stufe besser / schlechter |
| 1 … 5 | Skala bzw. Kriterien: ++ … −− setzen und weiter |
| `=` am Anfang | Rechenausdruck, z. B. `=1,5+2` |
| Strg+K | Kommentar zum aktuellen Feld |
| Strg+Enter | Kommentar speichern und schließen |
| Esc | Dialog schließen |

---

## Datenschutz

- Die Korrekturhilfe arbeitet **vollständig lokal**. Es werden keine Daten ins Internet übertragen.
- Gespeichert wird nur an zwei Stellen:
  - im Speicher des Browsers bzw. der Web-App auf dem Gerät
  - in der selbst gesicherten Datei `Korrekturhilfe_Daten.json`
- Sicherungen sind mit dem Sicherungspasswort **verschlüsselt**. Die Export-Dateien für die
  Übergabe von Lerngruppen sind es nicht.
- Die Datendateien und Export-Dateien enthalten **personenbezogene Daten** (Namen, Noten,
  Kommentare). Sie gehören **nicht** in dieses Repository und dürfen nur auf sicherem Weg
  weitergegeben werden.
- Notendaten auf privaten Geräten brauchen in Rheinland-Pfalz in der Regel eine
  **Genehmigung der Schulleitung**. Das Gerät sollte mit Code bzw. Passwort gesperrt sein.

---

## Neue Version einspielen

1. Die neue Datei **auf dem Rechner** in `index.html` umbenennen.
   Nicht auf GitHub umbenennen: Für den Web-Editor ist die Datei zu groß, sie wird dabei geleert.
2. Im Repository **Add file › Upload files** wählen, die Datei hineinziehen und **Commit changes**.
3. Etwa 10 Minuten warten, dann die Web-App auf dem iPad ganz schließen und neu öffnen.
4. Kontrolle: Unter **⚙** steht die Version der Korrekturhilfe.

Die Daten auf dem iPad bleiben erhalten, solange die Adresse gleich bleibt.

---

## Dateien in diesem Repository

| Datei | Inhalt |
|---|---|
| `index.html` | die Korrekturhilfe (Programm, Anleitung und Kommentar-Bausteine) |
| `apple-touch-icon.png` | Symbol auf dem Home-Bildschirm |
| `README.md` | diese Beschreibung |

Für die PDF-Erstellung auf dem iPad ist die Bibliothek
[html-to-image](https://github.com/bubkoo/html-to-image) (MIT-Lizenz) in `index.html` eingebettet.
