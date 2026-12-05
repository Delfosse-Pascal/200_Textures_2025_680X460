# 200 Textures 2025 — 680 x 460

<!-- bloc-github:debut -->
> 📦 **Dépôt GitHub de la collection « 200_Textures_2025_680X460 »** — fichiers texte uniquement ; les médias restent sur le site.

- 🌐 **Site en ligne** : <https://filedn.eu/llN3kr5vmyEBPIWCwFj3O6h/200_Textures_2025_680X460/index.html>
- 💾 **En local** : copiez le dossier complet (avec les médias) et double-cliquez sur `index.html`.

## 📁 Contenu du dossier

| Dossier | Contenu (premier niveau) |
|---|---|
| racine | HTML : 1 · sous-dossiers (non versionnés) : 2 |
| `image/` | HTML : 4 · images : 200 |
| `musique/` | HTML : 1 · audio : 7 |

## 🚫 Ce que ce dépôt GitHub contient (et ne contient pas)

- Seuls les **fichiers texte** (HTML, CSS, JS, JSON, Markdown, TXT, scripts) de la racine et des sous-dossiers directs sont versionnés, 10 Mo maximum par fichier.
- **Ne sont pas versionnés** : images, audio, vidéos, polices, curseurs, PDF et ebooks, archives, exécutables, ainsi que tous les sous-dossiers de 2e niveau et plus.
- Un clone du dépôt ne contient donc pas les médias : la consultation complète se fait en ligne ou avec une copie locale du dossier.
<!-- bloc-github:fin -->


Site statique hors-ligne genere par scan des dossiers media.

## Structure

```
/
├── index.html              # Accueil racine, tuiles vers collections
├── README.md
├── image/
│   ├── index.html          # Page 1 (50 textures)
│   ├── page-2.html         # Page 2 (50 textures)
│   ├── page-3.html         # Page 3 (50 textures)
│   ├── page-4.html         # Page 4 (50 textures)
│   └── 001.jpg ... 200.jpg # 200 textures JPG
└── musique/
    ├── index.html          # 7 pistes MP3
    └── Musique (1).mp3 ... (7).mp3
```

## Ouverture locale

Double-clic sur `/index.html`. Pas de serveur web requis. Tout fonctionne via `file://`.

## Fonctionnalites

- **Trois menus** centres sur chaque page : menu principal (11 entrees Pascal Delfosse), menu social (Pinterest/Flickr/Tumblr/X/YouTube), barre d'outils (Musique / Police / Accueil / Theme).
- **Lightbox** plein ecran sur clic image. Echap ferme. Fleches gauche/droite naviguent.
- **Persistance** : theme clair/sombre + cycle 5 polices stockes via `localStorage`.
- **Lecteur musique** : bouton "Musique" ouvre `musique/index.html` dans fenetre separee (480x380), reutilisable via nom de fenetre fixe (`lecteurMusique`).
- **Pagination** : galerie image scindee en pages de 50 avec navigation Precedent / numeros / Suivant.
- **Variation visuelle** : chaque page utilise un theme distinct (ecailles, flammes, griffes, ailes, runes, squames) avec formes de tuiles variees (hexagone, losange, trapeze, cercle, rectangle, carre).

## Ressources externes

Le site charge en bonus :
- `style.css`, `basedusite.css`, `script.js` depuis `filedn.eu/llN3kr5vmyEBPIWCwFj3O6h/Site_Web/`
- Favicons PNG + ICO

Tous les `<link>` et `<script>` portent `onerror="this.remove()"`. **Sans reseau, le site reste pleinement fonctionnel** : CSS + JS critiques sont inlines.

`menu.js` distant est volontairement exclu (audit pre-flight : ecrasait `header.innerHTML`, detruisait la barre d'outils).

## Installation curseurs Windows (si applicable)

Telecharger via clic droit > Enregistrer sous, puis :
**Parametres > Peripheriques > Souris > Options souris supplementaires > Pointeurs > Parcourir**.

## Recapitulatif chiffre

- **Medias indexes** : 207 (200 images + 7 pistes audio)
- **Pages HTML produites** : 6 (1 racine + 4 image + 1 musique)
- **Collections** : 2 (image, musique)
