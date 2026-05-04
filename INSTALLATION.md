# EPI Stock — Installation PWA Android

## Fichiers du projet

```
index.html      → Application principale
manifest.json   → Métadonnées PWA
sw.js           → Service worker (mode hors-ligne)
icon-192.png    → Icône Android
icon-512.png    → Icône haute résolution
```

---

## Mise en ligne sur GitHub Pages (gratuit)

### Étape 1 — Créer un compte GitHub
→ https://github.com/signup (si pas encore de compte)

### Étape 2 — Créer un dépôt
1. Cliquer sur **"New repository"** (bouton vert en haut à droite)
2. Nom du dépôt : `epi-stock` (ou ce que tu veux)
3. Visibilité : **Public** (obligatoire pour GitHub Pages gratuit)
4. Cliquer **"Create repository"**

### Étape 3 — Uploader les fichiers
1. Dans le dépôt, cliquer **"uploading an existing file"**
2. Glisser-déposer les 5 fichiers :
   - `index.html`
   - `manifest.json`
   - `sw.js`
   - `icon-192.png`
   - `icon-512.png`
3. Cliquer **"Commit changes"**

### Étape 4 — Activer GitHub Pages
1. Aller dans **Settings** (onglet du dépôt)
2. Section **Pages** (menu gauche)
3. Source : **Deploy from a branch**
4. Branch : **main** / dossier : **/ (root)**
5. Cliquer **Save**
6. Attendre ~1 minute → l'URL apparaît :
   `https://TON-PSEUDO.github.io/epi-stock/`

---

## Installation sur Android

1. Ouvrir **Chrome** sur le téléphone
2. Aller sur l'URL GitHub Pages : `https://TON-PSEUDO.github.io/epi-stock/`
3. Chrome affiche une bannière **"Ajouter à l'écran d'accueil"**
   → Si pas de bannière : menu ⋮ → **"Ajouter à l'écran d'accueil"**
4. Confirmer → l'icône EPI Stock apparaît sur l'écran d'accueil
5. L'app s'ouvre en plein écran, sans barre d'adresse, comme une vraie appli

---

## Mode hors-ligne

Après la première ouverture avec internet, l'application fonctionne
**entièrement hors-ligne** (service worker mis en cache).

Les données sont stockées localement sur le téléphone (localStorage).

---

## Partager avec des collègues

Il suffit de leur envoyer l'URL GitHub Pages.
Chacun a sa propre base de données locale sur son appareil.
