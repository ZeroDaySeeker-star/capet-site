# GitHub Pages Deployment - CAPET Site

Déployer sur GitHub Pages en 5 étapes simples.

## 🚀 ÉTAPE 1: Créer un Repository GitHub

### 1.1 Sur GitHub.com
1. Aller à [github.com/new](https://github.com/new)
2. **Repository name:** `capet-site` (ou votre nom)
3. **Description:** "Site institutionnel CAPET - École Technique Togo"
4. **Public** (pour GitHub Pages)
5. ❌ **NE PAS** initialiser avec README/gitignore (on a déjà les fichiers)
6. Cliquer **Create repository**

### 1.2 Copier l'URL
```
https://github.com/ZeroDaySeeker-star/capet-site.git
```

---

## 🔧 ÉTAPE 2: Initialiser Git Localement

### 2.1 Ouvrir Terminal/PowerShell
```powershell
# Windows: Win+X → Windows PowerShell
# Mac: Cmd+Space → Terminal
# Linux: Ctrl+Alt+T
```

### 2.2 Naviguer au dossier du projet
```bash
# Windows PowerShell
cd "C:\Users\AGBALENYO\PROJET PERSONNEL\CAPET SITE_VISUAL STUDIO"

# OU utiliser Git Bash:
cd "/c/Users/AGBALENYO/PROJET PERSONNEL/CAPET SITE_VISUAL STUDIO"
```

### 2.3 Initialiser Git
```bash
git init
git add .
git commit -m "Initial commit - Charte graphique appliquée"
```

---

## 📤 ÉTAPE 3: Connecter à GitHub

### 3.1 Ajouter le remote
```bash
git remote add origin https://github.com/VOTRE_USERNAME/capet-site.git
```

### 3.2 Vérifier la connexion
```bash
git remote -v
```
Devrait afficher:
```
origin  https://github.com/VOTRE_USERNAME/capet-site.git (fetch)
origin  https://github.com/VOTRE_USERNAME/capet-site.git (push)
```

### 3.3 Envoyer au GitHub
```bash
git branch -M main
git push -u origin main
```

---

## ⚙️ ÉTAPE 4: Configurer GitHub Pages

### 4.1 Aller sur le repo GitHub
1. Ouvrir: `https://github.com/VOTRE_USERNAME/capet-site`
2. Cliquer: **Settings** (⚙️ icône)
3. Cliquer: **Pages** (menu gauche)

### 4.2 Configurer la source
1. **Source:** Choisir `Deploy from a branch`
2. **Branch:** Sélectionner `main` et `/root`
3. Cliquer: **Save**

### 4.3 Attendre le déploiement
- GitHub va builder le site (2-5 min)
- Un lien apparaîtra: `https://VOTRE_USERNAME.github.io/capet-site`

---

## ✅ ÉTAPE 5: Vérifier le Déploiement

### 5.1 Ouvrir le site
```
https://VOTRE_USERNAME.github.io/capet-site/index.html
```

### 5.2 Tester
- [ ] Homepage charge
- [ ] Navigation fonctionne
- [ ] Styles appliqués (couleurs bleu/orange)
- [ ] Responsive OK
- [ ] Formulaires actifs

---

## 📝 Commandes Git Courantes

### Après chaque modification
```bash
# 1. Voir les changements
git status

# 2. Ajouter les fichiers
git add .

# 3. Commiter
git commit -m "Description du changement"

# 4. Envoyer à GitHub
git push origin main
```

### Exemple
```bash
git add assets/css/style.css
git commit -m "Ajuster couleur primary"
git push origin main
```

---

## 🚨 Problèmes Courants

### Problem: Authentication failed
**Solution:**
```bash
# Utiliser Personal Access Token à la place du password
# 1. Aller: GitHub Settings → Developer settings → Personal access tokens
# 2. Générer token avec 'repo' scope
# 3. Utiliser token comme password
```

### Problem: Site ne se met à pas à jour
**Solution:**
```bash
# Vider le cache navigateur
Ctrl+Shift+Delete  # Windows
Cmd+Shift+Delete   # Mac
```

### Problem: Pages shows 404
**Solution:**
1. Vérifier Settings → Pages
2. Branche: `main`
3. Folder: `/root`
4. Attendre 5 minutes

---

## 🔄 Workflow Recommandé

```
1. Modifier fichiers localement
2. Tester en local (ouvrir index.html)
3. git add .
4. git commit -m "description"
5. git push origin main
6. Attendre 2-5 min
7. Vérifier sur GitHub Pages
```

---

## 📊 Checker le Status du Déploiement

### Sur GitHub
1. Aller repo → **Actions**
2. Voir le workflow "Deploy"
3. Vert ✅ = Succès
4. Rouge ❌ = Erreur (voir les logs)

### Logs
Cliquer sur le workflow → Voir détails

---

## 🎯 URL Finale

Votre site sera à:
```
https://VOTRE_USERNAME.github.io/capet-site/
```

Remplacer `VOTRE_USERNAME` par votre GitHub username.

---

## ✨ C'est Prêt!

Le site CAPET est maintenant en ligne! 🎉

- ✅ Hébergé sur GitHub Pages (gratuit)
- ✅ Domaine: github.io
- ✅ SSL: Automatique (HTTPS)
- ✅ Mises à jour: `git push`

---

**Questions?** Lire le fichier `GITHUB_DEPLOYMENT_GUIDE.md` dans le projet.
