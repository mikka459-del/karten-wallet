# Karten-Wallet

Ausweis, Führerschein, Krankenkasse & Co. als Fotos (Vorder-/Rückseite) auf dem Handy, dazu scanbare Kundenkarten mit Barcode.

- Alles wird per Passwort verschlüsselt (AES-GCM, PBKDF2) und bleibt nur im Browser-Speicher des Geräts. Keine Cloud, kein Server.
- Kartenrand wird beim Foto automatisch erkannt und entzerrt, Ecken lassen sich verschieben.
- Texterkennung (Nummer, Gültigkeit, IBAN) läuft lokal mit [Tesseract.js](https://github.com/naptha/tesseract.js) (Apache 2.0, liegt unter `vendor/ocr`).
- Barcodes: ITF, Code 128, EAN-13.

Installation auf Android: Seite in Chrome öffnen → Menü → „Zum Startbildschirm hinzufügen“.

Hinweis: Fotos ersetzen keine amtlichen Dokumente.
