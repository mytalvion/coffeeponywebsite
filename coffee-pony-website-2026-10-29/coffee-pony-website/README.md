# Coffee Pony – Vorbestellung & Abholung (Berlin)

Statische One-Page-Website (Stand: Version vom 29.10.2026, Design Weinrot `#4D0006`).
Frühstücksbox, Meetingpaket und Gruppenplatte vorbestellen und im Shop abholen.

## Struktur
```
index.html            Komplette Seite (HTML, CSS, JS in einer Datei)
images/               Logo und Illustrationen
images/icons/         Icons (PNG, weiß)
fonts/                Optional: oswald-variable.woff2, special-elite-regular.woff2
```

## Lokal starten
`index.html` im Browser öffnen oder:
```
python -m http.server 8000
```

## Veröffentlichen (GitHub Pages)
Settings → Pages → Source: *Deploy from a branch* → Branch `main`, Ordner `/ (root)`.

## Pflegehinweise
- Preise und Mindestmengen: Objekt `P` im `<script>` am Ende von `index.html`
  (zusätzlich Texte in den Paketkarten und im Formular anpassen).
- Formularversand über Web3Forms: `FORM_CONFIG.web3formsKey` / `notifyEmail`.
- Schriften sind optional; ohne Dateien greifen System-Fallbacks.

## Offene Punkte
- [ ] `images/meeting.webp` fehlt (Bild für das Meetingpaket) – bitte ergänzen.
