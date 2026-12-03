<div align="center">

<img src="docs/logo.svg" alt="Logo des Brief-Generators" width="96" height="96">

# Brief-Generator

**Geschäftsbriefe nach DIN 5008 Form B im Browser schreiben und als PDF speichern.**

Kein Konto, kein Server, keine Werbung. Deine Briefe bleiben auf deinem Gerät.

[![Live-Demo](https://img.shields.io/badge/Live--Demo-öffnen-1f6f8b?style=for-the-badge)](https://trixxster94.github.io/brief-generator/)
[![Lizenz: MIT](https://img.shields.io/badge/Lizenz-MIT-2ea44f?style=for-the-badge)](LICENSE)
![Ohne Server](https://img.shields.io/badge/Ohne-Server-6e7781?style=for-the-badge)
![Normgerecht](https://img.shields.io/badge/DIN-5008%20Form%20B-1f6f8b?style=for-the-badge)

<br>

<img src="docs/screenshot.png" alt="Screenshot: Formular links, Live-Vorschau des Briefs rechts" width="900">

</div>

---

## Was kann er?

| | |
|---|---|
| 📄 **Normgerechtes Layout** | Anschriftfeld, Informationsblock, Faltmarken, Betreff und Seitenzahl nach DIN 5008 Form B |
| 👀 **Live-Vorschau** | Die Vorschau nutzt dieselben Zeilen- und Seitenumbrüche wie das PDF. Was du siehst, bekommst du. |
| ✍️ **Texteditor** | Fett, Kursiv, Unterstrichen, Ausrichtung, Listen, Textfarbe, Textmarker und Tabellen |
| 🖋️ **Unterschrift** | Per Bildupload (weißer Hintergrund wird entfernt) oder direkt zeichnen |
| 📎 **Anhänge** | PDF, JPG und PNG werden als weitere Seiten ans PDF angehängt, die Dateinamen erscheinen unter „Anlagen“ |
| 📍 **Adresssuche** | Straße und Hausnummer eintippen, PLZ und Ort füllen sich beim Auswählen von selbst (optional) |
| 🔤 **Eingebettete Schrift** | Source Sans 3 steckt im PDF. Es wird keine Schrift von Dritten geladen. |
| 💾 **Absender merken** | Name und Adresse bleiben im Browser gespeichert, damit du sie nicht jedes Mal eingibst |

## Schnellstart

1. Öffne die [Live-Demo](https://trixxster94.github.io/brief-generator/).
2. Trag Absender, Empfänger, Betreff und Text ein.
3. Klick auf **„Als PDF speichern“**.

Lokal nutzen: Lade das Repository herunter und öffne `index.html` im Browser. Für die Adresssuche kann ein kleiner lokaler Server nötig sein, zum Beispiel mit `python3 -m http.server`.

## Datenschutz

- Brieftext, Empfänger, Unterschrift und Anhänge verlassen den Browser nicht. Das PDF entsteht lokal.
- Absenderdaten und Unterschrift liegen nur im `localStorage` deines Browsers. Ab Werk ist nichts vorausgefüllt.
- Nur die Adresssuche kontaktiert einen externen Dienst: Der Text im Feld „Str. + Hausnr.“ geht an `photon.komoot.io`. Wenn du das nicht möchtest, entferne in `index.html` die Zeile `addrSearch('eStr', 'eOrt'); addrSearch('sStr', 'sOrt');`.
- Es werden keine Skripte, Schriften oder Tracker von Dritten geladen.

## Aufbau

```
index.html          die komplette Anwendung (Formular, Vorschau, PDF-Erzeugung)
vendor/             pdf-lib, lokal mitgeliefert
docs/               Logo und Screenshot für diese README
```

Das PDF wird ohne Hilfsbibliothek selbst geschrieben. Nur das Anhängen fremder PDFs übernimmt [pdf-lib](https://github.com/Hopding/pdf-lib).

## Hinweise

- Das Layout orientiert sich an DIN 5008 Form B (Seitenränder links 25 mm und rechts 20 mm, Anschriftfeld ab 45 mm, Faltmarken bei 105 und 210 mm). Es ist keine zertifizierte Umsetzung der Norm. Prüfe wichtige Briefe vor dem Versand.
- Der öffentliche Photon-Dienst ist für faire Nutzung gedacht. Bei hoher Last ist ein eigener Photon-Server oder ein anderer Anbieter sinnvoll.

## Mitmachen

Fehler gefunden oder eine Idee? Eröffne gern ein [Issue](../../issues). Pull Requests sind willkommen.

## Lizenz

[MIT](LICENSE). Drittanbieter-Komponenten (Source Sans 3, pdf-lib, Photon/OpenStreetMap) stehen in [THIRD-PARTY.md](THIRD-PARTY.md).
