Bass Mode Lab - SharePoint PWA Paket

Dateien im selben SharePoint-Ordner belassen:
- index.html
- manifest.json
- service-worker.js
- apple-touch-icon.png
- icon-192.png
- icon-512.png

Test auf iPhone/iPad:
1. index.html in Safari als echte Webseite öffnen.
2. Teilen > Zum Home-Bildschirm > Hinzufügen.
3. App einmal online starten.
4. Danach Flugmodus aktivieren und erneut starten.

WICHTIG:
SharePoint kann HTML-/JS-Dateien je nach Tenant-Sicherheitskonfiguration als Datei/Vorschau behandeln statt als Website auszuführen. In diesem Fall kann insbesondere der Service Worker blockiert sein. Das Paket ist trotzdem ein standardmäßiges PWA-Paket und kann unverändert auf einen HTTPS-Webhost verschoben werden.
