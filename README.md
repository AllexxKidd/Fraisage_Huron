# Fraisage β — PWA

Calculateur de réglage de tête universelle de fraiseuse.

## Installer sur Android via GitHub Pages

### 1. Créer un dépôt GitHub
- Va sur https://github.com/new
- Nomme le dépôt `fraisage-beta` (ou ce que tu veux)
- Coche **Public**
- Clique **Create repository**

### 2. Uploader les fichiers
Depuis la page du dépôt, clique **Add file > Upload files** et dépose :
```
index.html
manifest.json
sw.js
icons/
  icon-192.png
  icon-512.png
```

### 3. Activer GitHub Pages
- Va dans **Settings > Pages**
- Source : **Deploy from a branch**
- Branch : **main**, dossier **/ (root)**
- Clique **Save**

Après ~1 minute, l'app sera accessible à :
`https://TON_PSEUDO.github.io/fraisage-beta/`

### 4. Installer sur Android
- Ouvre l'URL dans **Chrome** sur Android
- Chrome affichera une bannière "Ajouter à l'écran d'accueil"
- Ou via le menu ⋮ > **Ajouter à l'écran d'accueil**
- L'app s'ouvre ensuite en plein écran comme une vraie app
- **Fonctionne hors-ligne** grâce au service worker
