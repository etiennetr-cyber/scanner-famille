# 📱 Scanner Famille

Application de numérisation de documents au téléphone : photos → recadrage automatique (corrigeable) → PDF classé par rubrique → Dropbox. Fichier standard 100 % générique (aucune donnée personnelle), à personnaliser dans ⚙️ Réglages après installation.

## Contenu du pack

| Fichier | Rôle |
|---|---|
| `index.html` | L'application complète (tout en un) |
| `manifest.json` | Icône d'écran d'accueil (PWA) |
| `sw.js` | Cache hors-ligne + mises à jour |
| `icon-192.png`, `icon-512.png`, `icon-180.png` | Icônes |
| `.nojekyll` | Indispensable pour GitHub Pages |
| `README.md` | Ce guide |

---

# 🚀 MISE EN PLACE PAS À PAS (30 minutes)

## Étape 1 — Créer le dépôt GitHub (5 min)

1. Va sur **github.com** (compte `etiennetr-cyber`) → bouton **New** (en haut à droite).
2. **Repository name** : `scanner-famille`
3. Sélectionne **Public** (obligatoire pour GitHub Pages gratuit).
4. ⚠️ Ne coche RIEN (pas de README, pas de .gitignore, pas de licence — le pack les contient).
5. Clique **Create repository**.

## Étape 2 — Déposer les fichiers (5 min)

1. Sur la page du dépôt fraîchement créé, clique **uploading an existing file** (ou Add file → **Upload files**).
2. Décompresse `scanner-famille-github.zip` sur ton ordinateur, sélectionne **TOUT son contenu** (9 fichiers, y compris `.nojekyll`) et glisse-le sur la page GitHub.
3. Attend « 9 files committed » en vert. Clique **Commit changes**.

## Étape 3 — Activer GitHub Pages (2 min)

1. Dans le dépôt : **Settings** (onglet du haut) → **Pages** (menu de gauche).
2. **Source** : *Deploy from a branch* → **Branch** : `main` / **Folder** : `/ (root)` → **Save**.
3. Patiente 1 à 2 minutes → la page affiche l'adresse du site :
   **https://etiennetr-cyber.github.io/scanner-famille/**
4. Ouvre-la : l'appli démarre (écran « Scanner Famille » avec 2 rubriques Perso / Pro).

## Étape 4 — Créer l'application Dropbox (5 min, une seule fois)

1. Va sur **dropbox.com/developers/apps** → bouton **Create app**.
2. **1. Choose an API** : *Scoped access*.
3. **2. Choose the type of access** : **App folder** (l'appli ne verra QUE son dossier `Applications/Scanner Famille`, rien d'autre de ton Dropbox).
4. **3. Name your app** : `Scanner Famille` (si le nom est pris : `Scanner Famille TJT`).
5. Clique **Create app**.

## Étape 5 — Configurer l'application Dropbox (3 min)

1. Onglet **Permissions** (dans l'app Dropbox créée) : coche ✅ `files.content.write` et ✅ `files.content.read` → bouton **Submit** (attention : après changement de permissions, les jetons existants deviennent invalides, fais les permissions AVANT de te connecter depuis l'appli).
2. Onglet **Settings** :
   - **App key** : copie la valeur (série de lettres/chiffres, ex. `a1b2c3d4e5f6`).
   - Descends à **OAuth 2 Redirect URIs** → **Add URI** → colle exactement :
     `https://etiennetr-cyber.github.io/scanner-famille/`
     (⚠️ avec le `/` final, sans `index.html` — une erreur ici = connexion refusée, erreur 400.)

## Étape 6 — Installer sur le téléphone (5 min, par appareil)

1. Ouvre **https://etiennetr-cyber.github.io/scanner-famille/** dans Chrome (Android) ou Safari (iPhone).
2. **Ajouter à l'écran d'accueil** :
   - Chrome Android : menu ⋮ → *Ajouter à l'écran d'accueil*.
   - iPhone : bouton Partager (carré avec flèche) → *Sur l'écran d'accueil*.
3. Ouvre l'appli depuis **l'icône** (pas le navigateur) → ⚙️ **Réglages** :
   - **Rubriques** : remplace/ajoute tes vraies rubriques (Immo, Compta, Pro Laeti…). Chaque rubrique = un sous-dossier Dropbox créé automatiquement au premier scan. Rien de tout ça ne va sur GitHub.
   - **Dropbox** : colle l'**App key** (étape 5) → **💾 Enregistrer** → **🔐 Se connecter** → page Dropbox « Autoriser » → retour automatique dans l'appli : « ✅ Dropbox connecté — renouvellement automatique activé ». Une seule fois par appareil, plus jamais besoin de jeton (renouvellement automatique).
4. Refais l'étape 6 sur chaque téléphone de la famille (chaque appareil se connecte une fois).

## Étape 7 — Test de bout en bout (5 min)

1. Icône de l'appli → choisis une rubrique → **📷 Prendre des photos** (une photo = une page ; l'app photo native s'ouvre, photographie à plat, fond contrasté si possible).
2. Touche la page pour vérifier le cadre : les 4 coins sont proposés automatiquement, corrige-les au doigt si besoin ; choisis le rendu (Auto / N&B net / Couleur / Photo) → **✓ Terminer**.
3. **💾 Enregistrer** → choisis *1 PDF par page* ou *1 PDF pour le lot* → la date est pré-remplie (mémorisée par rubrique) → tape l'objet → choisis « rien sur le téléphone » ou « + copie sur ce téléphone » → **☁️ Envoyer vers Dropbox**.
4. Vérifie dans Dropbox : `Applications/Scanner Famille/Scanner Famille/<Rubrique>/2026-12-21 - objet du scan.pdf` ✅
5. Les noms restent dans « 🕘 Derniers scans » ; les copies éventuelles sont dans 🗂️ Mes documents ; 🧹 purge = tout retirer du téléphone sans toucher Dropbox.

## En cas de souci

| Symptôme | Solution |
|---|---|
| L'appli ne se met pas à jour | ⚙️ Réglages → 🔄 Forcer la mise à jour |
| Connexion Dropbox refusée (erreur 400) | Redirect URI à vérifier dans la console Dropbox : exactement `https://etiennetr-cyber.github.io/scanner-famille/` |
| « Dropbox non configuré » | App key collée dans ⚙️ Réglages ? Permissions files.content.read/write cochées ? |
| Jeton refusé (401) | ⚙️ Réglages → 🔐 Se connecter (renouvellement auto ensuite) |
| Le cadre automatique est faux | Corrige les 4 coins à la main (c'est fait pour), ou bouton 🔍 Détecter |
| PDF pas dans Dropbox | Vérifier la 2G/3G/wifi ; l'appli propose un enregistrement local en secours |

---

## Règles du fichier standard

- **Zéro donnée personnelle** dans le dépôt GitHub : rubriques « Perso »/« Pro » par défaut, tes vraies rubriques vivent dans le localStorage de chaque appareil.
- Nommage des scans : `aaaa-mm-jj - objet du scan.pdf` (les caractères interdits sont remplacés).
- Version : **1.0.1** (visible dans ⚙️ Réglages).

Licence : utilisation familiale, pas de redistribution.
