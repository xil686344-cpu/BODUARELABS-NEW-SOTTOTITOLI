[🇬🇧 English](README.md) | [🇮🇹 Italiano](README.it.md) | [🇪🇸 Español](README.es.md) | [🇫🇷 Français](README.fr.md) | **🇩🇪 Deutsch**

# ★ Sottotitoli

![Sottotitoli: Video rein, getimte Untertitel raus](docs/screenshot-sottotitoli-de.png)

![Sottotitoli-Demo: importieren, synchronisieren, Stile, exportieren — Schritt für Schritt](docs/demo-sottotitoli-de.gif)

Web-App, dein **lokaler Video-Untertitler**: Video importieren, Dialoge einfügen, Zeiten automatisch verteilt, feinjustiere sie im Editor, Vorschau mit Untertiteln über dem Video, SRT/VTT-Export. Alles bleibt auf deinem Gerät. Läuft auf **Mac, PC, iOS und Android**. ★ BoduareLabs ©.

## Funktionen

- 🎬 Projekte: Video importieren (erneut verknüpfen), Dialoge einfügen, Zeiten auto
- ✏️ Zeilen-Editor: Start/Ende/Text pro Zeile, hinzu/entfernen, speichern
- 👀 Live-Vorschau mit gestylten Untertiteln über dem Video
- 📄 SRT + VTT-Export für Player und Editoren
- 🎨 Stile: Größe, Position oben/unten, Farbe
- 🌐 5 UI-Sprachen, null Abhängigkeiten, installierbar, 100% offline

## Schnellstart

```bash
git clone https://github.com/xil686344-cpu/BoduareLabs-NEW-Sottotitoli.git
cd BoduareLabs-NEW-Sottotitoli
```

1. Öffne `index.html` (oder `python3 server.py`).
2. Neues Projekt: Video anhängen, Dialoge einfügen, speichern — Zeiten auto.
3. Editor öffnen: Vorschau, Zeilen feinjustieren, SRT/VTT exportieren.

## Datenschutz

Alles bleibt auf deinem Gerät (localStorage + Video in Sitzung). Interne Docs sind auf Italienisch.

## Monterey auf Mac Pro 2013 (Trashcan): TIPPS und WORKAROUNDS

Gedacht für diesen Mac: **Mac Pro 2013 (MacPro6,1, Trashcan) — 6-Kern-Xeon, 64 GB RAM, doppelte AMD FirePro D500 — mit macOS Monterey (12.x)**, dem letzten offiziellen macOS für dieses Gerät. Catalina wird weiterhin unterstützt: unten zusätzliche Hinweise für Monterey.

- **Browser**: Auf Monterey aktuelles Chrome oder Firefox (Safari 16 reicht für Basics; Mikro und Diktat laufen auf Chrome am besten). Alles läuft lokal: `index.html` öffnen oder `python3 server.py 808X`, dann http://localhost:808X.
- **Mikrofon**: Im Browser in Systemeinstellungen → Datenschutz & Sicherheit erlauben; Diktat nutzt die Browser-Stimme.
- **Installierbar und offline**: Auf iPhone/Android Teilen → Zum Home-Bildschirm; auf Mac/PC als Offline-Seite. Kein Konto, keine Cloud.
- **WORKAROUND Ports**: Falls der Port belegt ist, ändern (`python3 server.py 8085`) oder die andere App schließen — der Trashcan Pack nutzt 8081–8098.

## Lizenz

**MIT © 2026 BoduareLabs** — Volltext in [`LICENSE`](LICENSE).









<p align="center">BoduareLabs ©</p>
