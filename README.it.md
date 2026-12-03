[🇬🇧 English](README.md) | **🇮🇹 Italiano** | [🇪🇸 Español](README.es.md) | [🇫🇷 Français](README.fr.md) | [🇩🇪 Deutsch](README.de.md)

# ★ Sottotitoli

![Sottotitoli: Video dentro, sottotitoli temporizzati fuori](docs/screenshot-sottotitoli-it.png)

![Demo Sottotitoli: importa, sincronizza, stili, esporta — passo passo](docs/demo-sottotitoli-it.gif)

Web app, **sottotitolatore video locale**: importa il video, incolla i dialoghi, tempi distribuiti in automatico, ritoccali nell’editor, anteprima con sottotitoli sopra il video, export SRT/VTT. Tutto resta sul tuo dispositivo. Gira su **Mac, PC, iOS e Android**. ★ BoduareLabs ©.

## Funzioni

- 🎬 Progetti: import video (ri-collega per anteprima), incolla dialoghi, tempi auto
- ✏️ Editor righe: inizio/fine/testo per riga, aggiungi/rimuovi, salva
- 👀 Anteprima live con sottotitoli stilati sopra il video
- 📄 Export SRT + VTT per player ed editor
- 🎨 Stili: dimensione, posizione alto/basso, colore
- 🌐 5 lingue UI, zero dipendenze, installabile, 100% offline

## Avvio rapido

```bash
git clone https://github.com/xil686344-cpu/BoduareLabs-NEW-Sottotitoli.git
cd BoduareLabs-NEW-Sottotitoli
```

1. Apri `index.html` (oppure `python3 server.py`).
2. Nuovo progetto: allega video, incolla dialoghi, salva — tempi auto.
3. Apri l’Editor: anteprima, ritocca righe, esporta SRT/VTT.

## Privacy

Tutto resta sul tuo dispositivo (localStorage + video in sessione).

## Monterey su Mac Pro 2013 (Trashcan): TIPS e WORKAROUND

Pensato per questo Mac: **Mac Pro 2013 (MacPro6,1, Trashcan) — Xeon 6-core, 64 GB di RAM, doppia AMD FirePro D500 — con macOS Monterey (12.x)**, l'ultimo macOS ufficiale per questa macchina. Catalina resta supportata: sotto trovi note aggiuntive per Monterey.

- **Browser**: su Monterey usa Chrome o Firefox aggiornati (Safari 16 va bene per le funzioni base; microfono e dettatura funzionano meglio su Chrome). Tutto gira in locale: apri `index.html` oppure `python3 server.py 808X` e vai su http://localhost:808X.
- **Microfono**: concedilo al browser in Impostazioni di Sistema → Privacy e Sicurezza; la dettatura usa la voce integrata del browser.
- **Installabile e offline**: su iPhone/Android Condividi → Aggiungi a Home; su Mac/PC funziona come pagina offline. Nessun account, nessun cloud.
- **WORKAROUND porte**: se la porta è occupata cambiala (`python3 server.py 8085`) o chiudi l'altra app — il Trashcan Pack usa 8081–8098.

## Licenza

**MIT © 2026 BoduareLabs** — testo completo in [`LICENSE`](LICENSE).









<p align="center">BoduareLabs ©</p>
