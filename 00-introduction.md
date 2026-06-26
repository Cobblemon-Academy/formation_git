# Module 00 — Introduction & Installation

## 🤔 Qu'est-ce que Git ?

**Git** est un *système de contrôle de version distribué* (DVCS). Il enregistre l'historique des modifications de tes fichiers, te permettant de :

- Revenir à n'importe quelle version antérieure
- Travailler à plusieurs sans écraser le travail des autres
- Expérimenter sans risque grâce aux branches
- Savoir *qui* a changé *quoi*, *quand* et *pourquoi*

> ⚠️ **Git ≠ GitHub.** Git est l'outil installé sur ta machine. GitHub (ou GitLab, Bitbucket) est un service en ligne qui héberge des dépôts Git. On peut utiliser Git sans GitHub.

## 🧠 Le modèle mental : les 3 zones

C'est le concept le plus important à comprendre. Git organise ton travail en **3 zones** :

```
  Working Directory      Staging Area         Repository
  (répertoire de         (index /             (dépôt / .git)
   travail)               zone de transit)

  ┌──────────────┐       ┌──────────────┐     ┌──────────────┐
  │ fichiers     │  add  │ fichiers     │ commit│ historique  │
  │ modifiés     │ ────► │ prêts à      │ ────►│ permanent    │
  │              │       │ committer    │      │ (commits)    │
  └──────────────┘       └──────────────┘     └──────────────┘
```

1. **Working Directory** — tes fichiers réels, ceux que tu édites.
2. **Staging Area (index)** — une zone de préparation où tu choisis *ce qui ira* dans le prochain commit.
3. **Repository (.git)** — l'historique permanent une fois committé.

Le flux de base est : `modifier` → `git add` → `git commit`.

## 💾 Installation

### Windows
Télécharge **Git for Windows** : https://git-scm.com/download/win
Il inclut Git Bash (un terminal). Tu peux aussi utiliser PowerShell.

```powershell
winget install --id Git.Git -e
```

### macOS
```bash
brew install git
```

### Linux (Debian/Ubuntu)
```bash
sudo apt update && sudo apt install git
```

### Vérifier l'installation
```bash
git --version
```
Tu devrais voir quelque chose comme `git version 2.43.0`.

## ⚙️ Configuration initiale (à faire UNE fois)

Git a besoin de connaître ton identité pour signer tes commits :

```bash
git config --global user.name "Ton Nom"
git config --global user.email "ton.email@example.com"
```

Quelques réglages recommandés :

```bash
# Branche par défaut nommée "main" (au lieu de "master")
git config --global init.defaultBranch main

# Couleurs dans le terminal
git config --global color.ui auto

# Ton éditeur par défaut (ex: VS Code)
git config --global core.editor "code --wait"

# Gestion des fins de ligne (IMPORTANT sur Windows)
git config --global core.autocrlf true     # Windows
# git config --global core.autocrlf input   # macOS/Linux
```

Vérifier ta config :
```bash
git config --list
git config user.name        # une valeur précise
```

## 📖 Vocabulaire de base

| Terme | Définition |
|-------|------------|
| **Repository (repo)** | Un projet suivi par Git |
| **Commit** | Un instantané (snapshot) enregistré de ton projet |
| **Branch (branche)** | Une ligne de développement indépendante |
| **Remote** | Un dépôt distant (sur GitHub par ex.) |
| **Clone** | Copier un dépôt distant sur ta machine |
| **HEAD** | Pointeur vers le commit/la branche courante |

## ✅ Récapitulatif

- Git suit l'historique de tes fichiers en local.
- Le modèle à 3 zones (working / staging / repo) est central.
- Configure `user.name` et `user.email` avant de commencer.

➡️ **Module suivant : [01 — Les bases](01-bases.md)**
