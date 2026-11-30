Bass Mode Lab - GitHub Pages PWA

1. Im GitHub-Repository bass-mode-lab ALLE bisherigen Dateien im Root ersetzen durch den Inhalt dieses ZIP-Pakets.
2. Wichtig: Die Dateien muessen direkt im Repository-Root liegen, nicht in einem Unterordner.
3. GitHub Pages: Settings > Pages > Deploy from a branch > main > / (root).
4. Nach dem Upload die GitHub-Pages-Adresse einmal im Browser neu laden.
5. Auf iPhone: Safari > Teilen > Zum Home-Bildschirm.
6. Falls eine alte PWA-Version installiert ist: Home-Screen-App einmal komplett schliessen und erneut starten. Der neue Service Worker nutzt einen neuen Cache-Namen.

Enthalten:
- index.html
- manifest.json
- service-worker.js
- apple-touch-icon.png
- icon-192.png
- icon-512.png

Die Songbibliothek wird lokal im Browser/PWA-Speicher des jeweiligen Geraets gespeichert. Exportierte Tabs sind separate Dateien.
