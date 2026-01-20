# 🚀 GUIDE COMPLET - DÉPLOYER SUR GITHUB PAGES

**Date:** 20 Janvier 2026  
**Projet:** Site CAPET  
**Plateforme:** GitHub Pages (Gratuit)

---

## 📋 TABLE DES MATIÈRES

1. [Vue d'ensemble](#vue-densemble)
2. [Prérequis](#prérequis)
3. [Étape 1: Créer un compte GitHub](#étape-1-créer-un-compte-github)
4. [Étape 2: Installer Git](#étape-2-installer-git)
5. [Étape 3: Initialiser le projet](#étape-3-initialiser-le-projet)
6. [Étape 4: Créer le repository](#étape-4-créer-le-repository)
7. [Étape 5: Configurer GitHub Pages](#étape-5-configurer-github-pages)
8. [Étape 6: Vérifier le déploiement](#étape-6-vérifier-le-déploiement)
9. [Mises à jour futures](#mises-à-jour-futures)
10. [Troubleshooting](#troubleshooting)

---

## 🎯 VUE D'ENSEMBLE

### Qu'est-ce que GitHub Pages?
- ✅ Hébergement **gratuit** pour sites statiques
- ✅ Domaine **github.io** automatique
- ✅ SSL **HTTPS** automatique
- ✅ Deployments automatiques via Git

### Architecture
```
Votre Ordinateur              GitHub                    Internet
   ↓                           ↓                         ↓
Code Local  --git push-→  Repository  --builds-→  GitHub Pages
   ↓                           ↓                         ↓
index.html                 main branch            https://...github.io
```

### URL Finale
```
https://VOTRE_USERNAME.github.io/capet-site/
```

---

## ✅ PRÉREQUIS

- [ ] Compte GitHub (gratuit)
- [ ] Git installé sur votre ordinateur
- [ ] Terminal/PowerShell accès
- [ ] Fichiers du projet CAPET prêts

---

## 📌 ÉTAPE 1: CRÉER UN COMPTE GITHUB

### 1.1 S'inscrire
1. Aller à [github.com](https://github.com)
2. Cliquer **Sign up**
3. Remplir le formulaire:
   - **Username:** `votre-nom` (mémorisez-le!)
   - **Email:** votre email
   - **Password:** sécurisé
4. Cliquer **Create account**

### 1.2 Vérifier l'email
- Vérifier votre boîte email
- Cliquer le lien de vérification

### 1.3 Configurer (optionnel)
- Ajouter une photo de profil
- Compléter votre bio

**✅ Compte GitHub prêt!**

---

## 🔧 ÉTAPE 2: INSTALLER GIT

### 2.1 Vérifier si Git est installé

**Windows (PowerShell):**
```powershell
git --version
```

**Mac/Linux (Terminal):**
```bash
git --version
```

Si vous voyez une version → ✅ Git est installé

### 2.2 Installer Git (si nécessaire)

**Windows:**
1. Aller à [git-scm.com](https://git-scm.com)
2. Télécharger **Git for Windows**
3. Exécuter l'installateur
4. Garder les paramètres par défaut
5. Cliquer **Finish**

**Mac:**
```bash
# Via Homebrew
brew install git
```

**Linux (Ubuntu/Debian):**
```bash
sudo apt-get install git
```

### 2.3 Configurer Git

```bash
git config --global user.name "Votre Nom"
git config --global user.email "votre.email@example.com"
```

**✅ Git installé et configuré!**

---

## 📂 ÉTAPE 3: INITIALISER LE PROJET

### 3.1 Ouvrir Terminal dans le dossier du projet

**Windows (PowerShell):**
1. Ouvrir le dossier dans Explorer
2. Shift + Clic droit → **Open PowerShell here**

**Mac/Linux:**
1. Terminal → `cd` vers le dossier

### 3.2 Initialiser Git

```bash
# Initialiser repository Git
git init

# Vérifier les fichiers
git status
```

Vous devriez voir tous les fichiers listés (en rouge).

### 3.3 Ajouter tous les fichiers

```bash
git add .
```

Vérifier:
```bash
git status
```

Tous les fichiers doivent être en vert maintenant.

### 3.4 Créer le premier commit

```bash
git commit -m "Initial commit - Site CAPET refactorisé"
```

**✅ Repository local créé!**

---

## 📤 ÉTAPE 4: CRÉER LE REPOSITORY GITHUB

### 4.1 Créer le repo sur GitHub

1. Aller à [github.com/new](https://github.com/new)
2. Remplir le formulaire:

   **Repository name:** `capet-site`
   
   **Description:** "Site institutionnel CAPET - École Technique Togo"
   
   **Public:** ✅ Sélectionner (IMPORTANT pour Pages)
   
   **Initialize this repository with:** ❌ NE PAS sélectionner

3. Cliquer **Create repository**

### 4.2 Copier l'URL du repository

La page affichera:
```
https://github.com/VOTRE_USERNAME/capet-site.git
```

Copier cette URL.

### 4.3 Connecter le repo local au repo GitHub

Dans PowerShell/Terminal:

```bash
# Ajouter le remote
git remote add origin https://github.com/VOTRE_USERNAME/capet-site.git

# Remplacer VOTRE_USERNAME par votre GitHub username
```

Vérifier:
```bash
git remote -v
```

Vous devriez voir:
```
origin  https://github.com/VOTRE_USERNAME/capet-site.git (fetch)
origin  https://github.com/VOTRE_USERNAME/capet-site.git (push)
```

### 4.4 Envoyer le code à GitHub

```bash
git branch -M main
git push -u origin main
```

**⏳ Patience: 30-60 secondes**

Quand c'est fini:
```
Branch 'main' set up to track 'origin/main' from 'origin'.
```

**✅ Code envoyé sur GitHub!**

---

## ⚙️ ÉTAPE 5: CONFIGURER GITHUB PAGES

### 5.1 Ouvrir les paramètres du repository

1. Aller sur GitHub
2. Ouvrir votre repo: `https://github.com/VOTRE_USERNAME/capet-site`
3. Cliquer **Settings** (⚙️ icône)

### 5.2 Accéder à GitHub Pages

1. Menu gauche → Scroller vers **Code and automation**
2. Cliquer **Pages**

### 5.3 Configurer la source

**Source:**
- Sélectionner: `Deploy from a branch`

**Branch:**
- Branche: `main`
- Dossier: `/ (root)`

Cliquer **Save**

### 5.4 GitHub va générer votre URL

GitHub affichera:
```
Your site is live at:
https://VOTRE_USERNAME.github.io/capet-site/
```

⏳ **Attendre 2-5 minutes** pour que le site soit en ligne.

**✅ GitHub Pages configuré!**

---

## 🌐 ÉTAPE 6: VÉRIFIER LE DÉPLOIEMENT

### 6.1 Ouvrir le site

Ouvrir dans un navigateur:
```
https://VOTRE_USERNAME.github.io/capet-site/index.html
```

### 6.2 Checklist de vérification

- [ ] Page charge correctement
- [ ] Couleurs appliquées (Bleu Oxford #002366)
- [ ] Orange accent visible (#E65100)
- [ ] Navigation fonctionne
- [ ] Tous les liens travaillent
- [ ] Images chargent (si présentes)
- [ ] Formulaires visibles
- [ ] Responsive OK (tester F12)
- [ ] Console sans erreurs (F12)

### 6.3 Tester la navigation

1. Cliquer sur **À Propos** → Doit charger
2. Cliquer sur **Programmes** → Doit charger
3. Cliquer sur **Contact** → Doit charger
4. Cliquer sur **Accueil** → Doit revenir

### 6.4 Tester responsive

1. Ouvrir **F12** (DevTools)
2. Cliquer **Toggle device toolbar** (Ctrl+Shift+M)
3. Tester 375px, 768px, 1400px
4. Hamburger menu doit apparaître à 480px

**✅ Site en ligne et fonctionnel!**

---

## 🔄 MISES À JOUR FUTURES

### Après chaque modification

#### 1. Modifier les fichiers localement
```bash
# Exemple: Modifier style.css
# Éditeur: assets/css/style.css
```

#### 2. Vérifier les changements
```bash
git status
```

#### 3. Ajouter les fichiers
```bash
git add .
```

Ou spécifiquement:
```bash
git add assets/css/style.css
```

#### 4. Commiter
```bash
git commit -m "Description du changement"
```

Exemples de messages:
```bash
git commit -m "Ajuster couleur primary"
git commit -m "Ajouter nouvelle page services"
git commit -m "Corriger bug formulaire contact"
```

#### 5. Envoyer à GitHub
```bash
git push origin main
```

#### 6. Attendre le déploiement
- ⏳ 2-5 minutes
- GitHub va rebuidler automatiquement

#### 7. Vérifier le site
```
https://VOTRE_USERNAME.github.io/capet-site/
```

Vider cache (Ctrl+Shift+Delete) si besoin.

### Exemple Complet

```bash
# Modifier index.html
# Ajouter une section news

git add index.html
git commit -m "Ajouter section news sur homepage"
git push origin main

# Attendre 2-5 min
# Vérifier le site
```

---

## 🔍 VOIR L'HISTORIQUE

### Lister les commits
```bash
git log --oneline
```

Affichera:
```
a1b2c3d (HEAD -> main) Ajouter section news
e4f5g6h Initial commit - Site CAPET refactorisé
```

### Voir les commits sur GitHub
1. Repo → **Commits**
2. Voir tous les changements
3. Cliquer un commit pour voir les détails

---

## 🎯 CHECKER LE STATUS DU DÉPLOIEMENT

### Sur GitHub

1. Aller au repo
2. Cliquer **Actions**
3. Voir la dernière build

**Verde ✅ = Succès**  
**Rouge ❌ = Erreur**

### Voir les logs
Cliquer sur le workflow → Voir les détails

---

## 🚨 TROUBLESHOOTING

### Problem: "404 - File not found"

**Causes possibles:**
- [ ] GitHub Pages pas configuré
- [ ] Branche pas `main`
- [ ] Pages pas en "Deploy from a branch"

**Solution:**
1. Aller Settings → Pages
2. Vérifier: Branch = `main`, folder = `/root`
3. Attendre 5 minutes
4. Vider cache navigateur

### Problem: "Authentication failed"

**Cause:** Token GitHub expiré

**Solution (2 options):**

**Option 1: Utiliser SSH (recommandé)**
```bash
# Générer clé SSH
ssh-keygen -t ed25519 -C "votre.email@example.com"

# Ajouter la clé à GitHub (Settings → SSH keys)
# Changer l'URL du remote
git remote set-url origin git@github.com:VOTRE_USERNAME/capet-site.git
```

**Option 2: Utiliser Personal Access Token**
1. GitHub Settings → Developer settings → Personal access tokens
2. Generate new token
3. Scopes: `repo`
4. Copier le token
5. Utiliser comme password quand on demande

### Problem: Site montre "Your site is ready to be published"

**Cause:** Pages pas encore configuré

**Solution:**
1. Settings → Pages
2. Source = `Deploy from a branch`
3. Branch = `main`
4. Save
5. Attendre 5 minutes

### Problem: Fichiers manquent après push

**Cause:** Oubli d'ajouter avec `git add`

**Solution:**
```bash
git add .
git commit -m "Ajouter fichiers manquants"
git push origin main
```

### Problem: "Permission denied (publickey)"

**Cause:** SSH key pas configuré

**Solution:**
```bash
# Utiliser HTTPS au lieu de SSH
git remote set-url origin https://github.com/VOTRE_USERNAME/capet-site.git

# Entrer username + token quand demandé
git push origin main
```

---

## 📊 CHECKER LES STATS

### Sur GitHub Pages

1. Repo → **Settings** → **Pages**
2. Voir: **Visit site** button
3. Analytics (peut être activé)

### Google Analytics (optionnel)

Pour ajouter au futur:
1. Créer compte Google Analytics
2. Ajouter le tracking code en bas de `index.html`
3. Voir les visites

---

## 🔐 SÉCURITÉ

### Bonnes Pratiques

✅ **À FAIRE:**
- Garder `.gitignore` à jour
- Ne pas commiter `.env` files
- Utiliser SSH ou tokens personnels
- Activer 2FA sur GitHub

❌ **À ÉVITER:**
- Commiter mots de passe
- Partager tokens
- Pusher des clés privées
- Utiliser le repo pour données sensibles

---

## 📞 RESSOURCES UTILES

### Documentation
- [GitHub Pages Docs](https://docs.github.com/en/pages)
- [Git Cheat Sheet](https://education.github.com/git-cheat-sheet-education.pdf)
- [GitHub Guides](https://guides.github.com/)

### Outils
- [GitHub Desktop](https://desktop.github.com/) - Interface graphique
- [VS Code Git integration](https://code.visualstudio.com/docs/editor/versioncontrol)
- [GitKraken](https://www.gitkraken.com/) - GUI avancée

---

## ✨ RÉSUMÉ FINAL

### URL de votre site
```
https://VOTRE_USERNAME.github.io/capet-site/
```

### Commandes essentielles
```bash
# Après modification
git add .
git commit -m "Description"
git push origin main

# Voir l'historique
git log --oneline

# Voir les changements
git status
```

### Temps de déploiement
```
Local modification → git push → 2-5 minutes → Site actualisé
```

---

## 🎉 C'EST TERMINÉ!

Votre site CAPET est maintenant:
- ✅ En ligne sur GitHub Pages
- ✅ Accessible au monde entier
- ✅ SSL HTTPS automatique
- ✅ Mis à jour par git push

**Prêt pour production!**

---

**Bienvenue dans GitHub! 🚀**

*Dernière mise à jour: 20 Janvier 2026*
