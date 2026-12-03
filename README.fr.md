[🇬🇧 English](README.md) | [🇮🇹 Italiano](README.it.md) | [🇪🇸 Español](README.es.md) | **🇫🇷 Français** | [🇩🇪 Deutsch](README.de.md)

# ★ Sottotitoli

![Sottotitoli: Vidéo dedans, sous-titres minutés dehors](docs/screenshot-sottotitoli-fr.png)

![Démo Sottotitoli : importez, synchronisez, styles, exportez — pas à pas](docs/demo-sottotitoli-fr.gif)

Web app, ton **sous-titreur vidéo local** : importe la vidéo, colle les dialogues, temps répartis en auto, ajuste-les dans l’éditeur, aperçu avec sous-titres sur la vidéo, export SRT/VTT. Tout reste sur ton appareil. Tourne sur **Mac, PC, iOS et Android**. ★ BoduareLabs ©.

## Fonctionnalités

- 🎬 Projets : importe la vidéo (re-lie pour l’aperçu), colle les dialogues, temps auto
- ✏️ Éditeur de lignes : début/fin/texte par ligne, ajoute/supprime, enregistre
- 👀 Aperçu live avec sous-titres stylés sur la vidéo
- 📄 Export SRT + VTT pour lecteurs et éditeurs
- 🎨 Styles : taille, position haut/bas, couleur
- 🌐 5 langues UI, zéro dépendance, installable, 100% hors-ligne

## Démarrage rapide

```bash
git clone https://github.com/xil686344-cpu/BoduareLabs-NEW-Sottotitoli.git
cd BoduareLabs-NEW-Sottotitoli
```

1. Ouvre `index.html` (ou `python3 server.py`).
2. Nouveau projet : joins la vidéo, colle les dialogues, enregistre — temps auto.
3. Ouvre l’Éditeur : aperçu, ajuste les lignes, exporte SRT/VTT.

## Confidentialité

Tout reste sur ton appareil (localStorage + vidéo en session). La doc interne est en italien.

## Monterey sur Mac Pro 2013 (Trashcan) : TIPS et SOLUTIONS

Pensé pour ce Mac : **Mac Pro 2013 (MacPro6,1, Trashcan) — Xeon 6 cœurs, 64 Go de RAM, double AMD FirePro D500 — sous macOS Monterey (12.x)**, le dernier macOS officiel pour cette machine. Catalina reste pris en charge : ci-dessous des notes pour Monterey.

- **Navigateur** : sur Monterey, Chrome ou Firefox à jour (Safari 16 suffit pour la base ; micro et dictée marchent mieux sur Chrome). Tout tourne en local : ouvre `index.html` ou `python3 server.py 808X`, puis http://localhost:808X.
- **Micro** : autorise-le pour le navigateur dans Réglages Système → Confidentialité et Sécurité ; la dictée utilise la voix intégrée du navigateur.
- **Installable et hors-ligne** : sur iPhone/Android Partager → Ajouter à l'accueil ; sur Mac/PC, page hors-ligne. Sans compte, sans cloud.
- **WORKAROUND ports** : si le port est pris, change-le (`python3 server.py 8085`) ou quitte l'autre app — le Trashcan Pack utilise 8081–8098.

## Licence

**MIT © 2026 BoduareLabs** — texte complet dans [`LICENSE`](LICENSE).









<p align="center">BoduareLabs ©</p>
