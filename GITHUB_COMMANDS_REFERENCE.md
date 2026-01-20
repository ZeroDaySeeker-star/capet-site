# 📖 GIT COMMANDS REFERENCE - CAPET SITE

**Référence rapide de toutes les commandes Git utiles**

---

## 🚀 COMMANDES ESSENTIELLES

### Initialisation

```bash
# Initialiser un nouveau repo
git init

# Configurer votre identité
git config --global user.name "Votre Nom"
git config --global user.email "email@example.com"

# Vérifier la config
git config --global --list
```

### Ajouter un Remote (GitHub)

```bash
# Ajouter le repository distant
git remote add origin https://github.com/USERNAME/capet-site.git

# Vérifier les remotes
git remote -v

# Changer le remote (si erreur)
git remote set-url origin https://github.com/USERNAME/capet-site.git

# Supprimer un remote
git remote remove origin
```

---

## 📝 WORKFLOW DE BASE

### 1. Voir les changements

```bash
# Voir le status
git status

# Voir les différences (changements détaillés)
git diff

# Voir les changements d'un fichier spécifique
git diff filename.html
```

### 2. Ajouter les fichiers

```bash
# Ajouter tous les fichiers modifiés
git add .

# Ajouter un fichier spécifique
git add index.html

# Ajouter un dossier spécifique
git add assets/css/

# Ajouter interactivement
git add -p
```

### 3. Commiter

```bash
# Commit simple
git commit -m "Description du changement"

# Commit avec description détaillée
git commit -m "Titre du changement" -m "Description plus détaillée..."

# Amender le dernier commit (avant push)
git commit --amend -m "Nouveau message"

# Voir les commits
git log --oneline
git log --graph --oneline --all
```

### 4. Envoyer à GitHub

```bash
# Push sur main
git push origin main

# Push avec upstream
git push -u origin main

# Force push (danger! utiliser avec caution)
git push origin main --force
```

---

## 🔄 WORKFLOW COMPLET (Copier-Coller)

```bash
# 1. Modifier vos fichiers
# 2. Vérifier les changements
git status

# 3. Ajouter
git add .

# 4. Commiter
git commit -m "Décrire votre changement"

# 5. Pousser
git push origin main
```

---

## 🌿 GESTION DES BRANCHES

```bash
# Voir les branches locales
git branch

# Voir toutes les branches
git branch -a

# Créer une nouvelle branche
git branch feature-name

# Changer de branche
git checkout feature-name

# Créer et changer de branche
git checkout -b feature-name

# Renommer une branche
git branch -m old-name new-name

# Supprimer une branche locale
git branch -d feature-name

# Supprimer une branche distante
git push origin --delete feature-name

# Fusionner une branche (dans main)
git merge feature-name

# Rebaser (alternative à merge)
git rebase feature-name
```

---

## 📊 VOIR L'HISTORIQUE

```bash
# Voir tous les commits
git log

# Voir les commits en ligne
git log --oneline

# Voir les commits avec le graphique
git log --graph --oneline --all

# Voir les commits d'un fichier
git log filename.html

# Voir les commits avec changements
git log --stat

# Voir les détails d'un commit
git show COMMIT_HASH

# Voir le dernier commit
git show HEAD
```

---

## ↩️ ANNULER LES CHANGEMENTS

```bash
# Annuler les modifications d'un fichier (avant add)
git checkout filename.html

# Annuler tous les changements locaux (avant add)
git checkout .

# Unstage un fichier (après add, avant commit)
git reset HEAD filename.html

# Unstage tous les fichiers
git reset HEAD .

# Annuler le dernier commit (garder les changements)
git reset --soft HEAD~1

# Annuler le dernier commit (perdre les changements)
git reset --hard HEAD~1

# Annuler le dernier push (créer un nouveau commit)
git revert HEAD

# Revenir à un commit spécifique
git checkout COMMIT_HASH

# Rebase interactif (récrire l'historique)
git rebase -i HEAD~3
```

---

## 🔀 RÉCUPÉRER LES CHANGEMENTS

```bash
# Récupérer les changements du server
git fetch origin

# Récupérer ET fusionner
git pull origin main

# Fusionner manuellement après fetch
git merge origin/main

# Récupérer une branche spécifique
git pull origin feature-name
```

---

## 🏷️ TAGS (Versions)

```bash
# Créer un tag
git tag v1.0.0

# Créer un tag annoté
git tag -a v1.0.0 -m "Description du tag"

# Voir les tags
git tag

# Pousser un tag
git push origin v1.0.0

# Pousser tous les tags
git push origin --tags

# Supprimer un tag local
git tag -d v1.0.0

# Supprimer un tag distant
git push origin --delete v1.0.0
```

---

## 👥 COLLABORATION

```bash
# Voir qui a modifié une ligne
git blame filename.html

# Voir les auteurs des commits
git shortlog

# Stash (sauvegarder temporairement)
git stash

# Récupérer le stash
git stash pop

# Lister les stashes
git stash list

# Supprimer un stash
git stash drop
```

---

## 🔍 TROUVER LES PROBLÈMES

```bash
# Trouver le commit qui a introduit un bug
git bisect start
git bisect bad
git bisect good v1.0.0
# ... suivre les instructions

# Rechercher un texte dans l'historique
git log -S "texte à chercher"

# Chercher dans les commits
git log --grep="Pattern"

# Chercher dans les diffs
git grep "texte" main
```

---

## 🗑️ NETTOYAGE

```bash
# Voir les fichiers non trackés
git clean -n

# Supprimer les fichiers non trackés
git clean -fd

# Récupérer du disque
git gc --aggressive

# Réduire la taille du repo
git reflog expire --expire=all --all
git gc --prune=now
```

---

## 🔐 CLÉS SSH (Optionnel)

```bash
# Générer une clé SSH
ssh-keygen -t ed25519 -C "email@example.com"

# Afficher la clé publique
cat ~/.ssh/id_ed25519.pub

# Tester la connexion
ssh -T git@github.com

# Ajouter la clé SSH à l'agent
ssh-add ~/.ssh/id_ed25519
```

---

## 📋 CHECKLIST DU WORKFLOW

**Avant de pousser:**
- [ ] `git status` → voir les changements
- [ ] `git diff` → vérifier le contenu
- [ ] Tests locaux passent
- [ ] Pas de `.env` files
- [ ] Pas de fichiers sensibles

**Commit:**
- [ ] Message descriptif et clair
- [ ] Changements logiquement groupés
- [ ] Pas de fichiers inutiles

**Push:**
- [ ] `git push origin main`
- [ ] Vérifier GitHub Pages
- [ ] Tester le site en ligne
- [ ] Vérifier les Actions (builds)

---

## 💡 TIPS & TRICKS

### Alias utiles

```bash
# Ajouter à votre config Git
git config --global alias.st status
git config --global alias.co checkout
git config --global alias.ci commit
git config --global alias.br branch
git config --global alias.unstage 'reset HEAD --'
git config --global alias.last 'log -1 HEAD'

# Utilisation
git st        # = git status
git co main   # = git checkout main
git ci -m ""  # = git commit -m
```

### Voir les changements avant de commit

```bash
# Comparer avec HEAD
git diff HEAD

# Voir ce qui sera commité
git diff --cached

# Voir les fichiers qui changeront
git diff --name-only
```

### Commits atomiques (une chose par commit)

```bash
# ✅ BON
git commit -m "Ajouter formulaire contact"
git commit -m "Fixer bug navigation"

# ❌ MAUVAIS
git commit -m "Changements divers"
git commit -m "Modifications"
```

---

## 🆘 RESCUE (Récupérer des commits perdus)

```bash
# Voir tous les commits (même supprimés)
git reflog

# Récupérer un commit perdu
git checkout COMMIT_HASH

# Récupérer une branche supprimée
git reflog
git checkout -b recovered-branch COMMIT_HASH
```

---

## 📱 COMMANDES FRÉQUENTES (Copier-Coller)

### J'ai modifié un fichier
```bash
git add filename.html
git commit -m "Modifier description"
git push origin main
```

### J'ai modifié plusieurs fichiers
```bash
git add .
git commit -m "Refactoriser CSS"
git push origin main
```

### Je veux voir l'historique
```bash
git log --oneline -10
```

### Je me suis trompé de message
```bash
git commit --amend -m "Bon message"
git push origin main --force
```

### Je veux revenir en arrière
```bash
git reset --hard HEAD~1
git push origin main --force
```

---

## ⚠️ DANGER ZONE

**Utiliser avec extrême prudence:**

```bash
# Force push (écrase l'historique distant)
git push origin main --force

# Hard reset (perd les changements)
git reset --hard HEAD~1

# Supprimer une branche
git branch -D feature-name

# Nettoyer complètement
git clean -fd
git reset --hard
```

**⚠️ Avant d'utiliser ces commandes:**
- Backup vos données
- Demander à quelqu'un d'expérimenté
- Tester sur une branche non principale

---

## 📚 RESSOURCES SUPPLÉMENTAIRES

- [Pro Git Book](https://git-scm.com/book/en/v2)
- [Git Official Docs](https://git-scm.com/doc)
- [GitHub Guides](https://guides.github.com/)
- [Atlassian Git Tutorials](https://www.atlassian.com/git/tutorials)

---

## ✅ CHEAT SHEET FINAL

**Copier-coller pour copier/coller rapide:**

```bash
# Setup initial
git init
git add .
git commit -m "Initial commit"
git remote add origin https://github.com/USERNAME/capet-site.git
git push -u origin main

# Mise à jour standard
git add .
git commit -m "Mon changement"
git push origin main

# Voir l'historique
git log --oneline -5

# Revenir en arrière
git reset --soft HEAD~1
```

---

**Besoin d'aide? → Lire GITHUB_DEPLOYMENT_GUIDE.md**

*Dernière mise à jour: 20 Janvier 2026*
