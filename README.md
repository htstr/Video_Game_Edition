# 🎮 Hitster – Video Game Edition PWA

Eine Progressive Web App als Begleiter-App für das selbst gebastelte
Partyspiel **Hitster – Video Game Edition**.

## Wie es funktioniert

QR-Codes auf den Spielkarten verlinken auf diese App mit einem
Spotify-Suchlink als Parameter:

```
https://DEIN-USERNAME.github.io/hitster/?s=https%3A%2F%2Fopen.spotify.com%2Fsearch%2F...
```

Die App zeigt einen dramatischen **3-2-1-Countdown**, öffnet dann
Spotify – und der Bildschirm bleibt schwarz, damit niemand
spicken kann.

---

## Dateien

| Datei          | Beschreibung                          |
|----------------|---------------------------------------|
| `index.html`   | Die gesamte App (HTML + CSS + JS)     |
| `manifest.json`| PWA-Konfiguration                     |
| `sw.js`        | Service Worker (Offline-Unterstützung)|
| `icon.svg`     | App-Icon                              |

---

## QR-Code Format

Erstelle QR-Codes mit diesem URL-Schema:

```
https://DEIN-USERNAME.github.io/hitster/?s=SPOTIFY_URL_ENCODED
```

**Beispiel:**
```
https://meinname.github.io/hitster/?s=https%3A%2F%2Fopen.spotify.com%2Fsearch%2FSkyrim%2520Main%2520Theme
```

URL-Encoding-Tool: https://www.urlencoder.org

---

## Lizenz

Privater Gebrauch – nicht für kommerzielle Zwecke.
