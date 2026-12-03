# Brief-Generator (DIN 5008, Form B)

Ein Formular im Browser, das aus Absender, Empfänger und Text einen fertigen Geschäftsbrief nach DIN 5008 Form B als PDF erzeugt. Es gibt keinen Server und kein Konto. Die Seite besteht aus einer einzigen `index.html` plus einer lokal mitgelieferten Bibliothek.

## Funktionen

- Layout nach DIN 5008 Form B: Anschriftfeld, Informationsblock, Faltmarken, Betreff, Seitenzahl ab Seite 2
- Live-Vorschau mit denselben Zeilen- und Seitenumbrüchen wie im PDF
- Texteditor mit Fett, Kursiv, Unterstrichen, Ausrichtung, Aufzählung, Nummerierung, Textfarbe, Textmarker und Tabellen
- Anrede zur Auswahl, Datum und „Ihre Nachricht vom“ mit Kalender
- Unterschrift per Bildupload (weißer Hintergrund wird entfernt) oder zum Zeichnen
- Anhänge (PDF, JPG, PNG) werden als weitere Seiten ans PDF gehängt, die Dateinamen erscheinen unter „Anlagen“
- Adresssuche für Straße und Hausnummer, die PLZ und Ort automatisch ausfüllt (optional, siehe Datenschutz)
- Schrift Source Sans 3 ist eingebettet

## Benutzen

Online über GitHub Pages: `https://trixxster94.github.io/brief-generator/`

Lokal: `index.html` im Browser öffnen. Die Adresssuche kann je nach Browser bei `file://` eingeschränkt sein. Dann hilft ein kleiner lokaler Server, zum Beispiel `python3 -m http.server`.

## Auf GitHub Pages veröffentlichen

1. Neues öffentliches Repository anlegen und alle Dateien dieses Ordners hochladen.
2. Im Repository unter *Settings → Pages* als Quelle „Deploy from a branch“, Branch `main` und Ordner `/ (root)` wählen.
3. Nach kurzer Zeit ist die Seite unter der angezeigten Adresse erreichbar.

Das kostet nichts, solange das Repository öffentlich ist.

## Datenschutz

- Dein Brieftext, Empfänger, Unterschrift und Anhänge verlassen den Browser nicht. Das PDF entsteht lokal.
- Absenderdaten und Unterschrift werden nur im `localStorage` deines Browsers gespeichert, damit du sie nicht jedes Mal neu eingeben musst. Ab Werk ist nichts vorausgefüllt.
- Nur die Adresssuche kontaktiert einen externen Dienst: Der Text, den du in das Feld „Str. + Hausnr.“ tippst, geht an `photon.komoot.io`. Wenn du das nicht möchtest, entferne in `index.html` die Zeile `addrSearch('eStr', 'eOrt'); addrSearch('sStr', 'sOrt');`.
- Es werden keine Schriften, Skripte oder Tracker von Dritten geladen.

## Hinweise

- Das Layout orientiert sich an DIN 5008 Form B (Seitenränder links 25 mm, rechts 20 mm, Anschriftfeld ab 45 mm, Faltmarken bei 105 und 210 mm). Es ist keine zertifizierte Umsetzung der Norm. Prüfe vor wichtigen Briefen das Ergebnis.
- Der öffentliche Photon-Dienst ist für faire Nutzung gedacht. Bei hoher Last ist ein eigener Photon-Server oder ein anderer Anbieter sinnvoll.

## Lizenz

MIT, siehe `LICENSE`. Drittanbieter-Komponenten siehe `THIRD-PARTY.md`.
