# Module 05 — Dépôts distants & GitHub

> 🎯 **Objectif** : collaborer en ligne avec push, pull, clone et les Pull Requests.

## 1. Qu'est-ce qu'un "remote" ?

Un **remote** est une copie de ton dépôt hébergée ailleurs (GitHub, GitLab...). Il sert de point de synchronisation entre toi et ton équipe.

Par convention, le remote principal s'appelle **`origin`**.

```bash
git remote -v              # liste les remotes configurés
git remote add origin <url>  # ajoute un remote nommé origin
git remote remove origin   # le retire
```

## 2. Deux scénarios de départ

### A. Cloner un dépôt existant

```bash
git clone https://github.com/utilisateur/projet.git
cd projet
```
`clone` télécharge tout l'historique ET configure `origin` automatiquement.

### B. Publier un dépôt local existant

```bash
# Sur GitHub : créer un dépôt vide (sans README)
git remote add origin https://github.com/toi/projet.git
git branch -M main
git push -u origin main
```

## 3. `git push` — envoyer tes commits

```bash
git push origin main          # pousse la branche main vers origin
git push -u origin main       # idem + mémorise le lien (upstream)
git push                      # après le -u, suffit
```

L'option `-u` (upstream) lie ta branche locale à la distante. Ensuite, un simple `git push` / `git pull` suffit.

Pousser une nouvelle branche :
```bash
git switch -c feature/x
git push -u origin feature/x
```

## 4. `git pull` & `git fetch` — récupérer les changements

```bash
git fetch origin    # télécharge les nouveautés SANS les fusionner
git pull origin main  # = fetch + merge (intègre directement)
```

**Différence clé :**
- `fetch` = je télécharge mais je regarde avant de fusionner (sûr).
- `pull` = je télécharge ET je fusionne immédiatement.

```bash
# Workflow prudent
git fetch origin
git log --oneline origin/main   # je vois ce qui est arrivé
git merge origin/main           # je fusionne quand je suis prêt
```

### Pull avec rebase (historique propre)

```bash
git pull --rebase origin main
# ou configurer une fois pour toutes :
git config --global pull.rebase true
```

## 5. Authentification GitHub

GitHub n'accepte plus les mots de passe. Deux options :

### Option A — Token personnel (HTTPS)
Crée un *Personal Access Token* dans Settings → Developer settings → Tokens. Utilise-le comme mot de passe.

### Option B — Clé SSH (recommandé)
```bash
ssh-keygen -t ed25519 -C "ton.email@example.com"
# Affiche la clé publique à coller dans GitHub → Settings → SSH Keys :
cat ~/.ssh/id_ed25519.pub
# Teste :
ssh -T git@github.com
```
Avec SSH, l'URL du remote devient : `git@github.com:utilisateur/projet.git`

## 6. Le workflow Pull Request (PR)

Le cœur de la collaboration moderne :

```bash
# 1. Pars de main à jour
git switch main
git pull

# 2. Crée une branche dédiée
git switch -c feature/recherche

# 3. Travaille et committe
git commit -am "Ajoute la barre de recherche"

# 4. Pousse ta branche
git push -u origin feature/recherche

# 5. Sur GitHub : ouvre une "Pull Request" feature/recherche → main
#    - les coéquipiers relisent (review)
#    - on discute, on corrige, on re-pousse
#    - une fois validée : "Merge"

# 6. Nettoie après la fusion
git switch main
git pull
git branch -d feature/recherche
```

> 💡 **Ne pousse jamais directement sur `main`** dans un projet d'équipe. Passe toujours par une branche + PR.

## 7. Suivre l'état par rapport au remote

```bash
git status            # "Your branch is ahead of origin/main by 2 commits"
git branch -vv        # voir le lien upstream de chaque branche
git log origin/main..HEAD   # mes commits pas encore poussés
```

## 8. Forcer un push (avec prudence)

Après un rebase de ta branche, l'historique a changé. Un push normal sera rejeté.

```bash
git push --force-with-lease    # ✅ sûr : refuse si quelqu'un a poussé entre-temps
git push --force               # ⚠️ dangereux : écrase aveuglément
```
> **Toujours préférer `--force-with-lease` à `--force`.** Et jamais sur `main`.

## 🧪 Exercice pratique

```bash
# 1. Crée un dépôt sur GitHub (vide, sans README)

# 2. En local
mkdir tp-remote && cd tp-remote
git init
echo "# TP Remote" > README.md
git add . && git commit -m "Commit initial"

# 3. Relie et pousse
git remote add origin git@github.com:TON-USER/tp-remote.git
git branch -M main
git push -u origin main

# 4. Crée une branche, pousse-la, ouvre une PR sur GitHub
git switch -c feature/intro
echo "Bienvenue" >> README.md
git commit -am "Ajoute un message de bienvenue"
git push -u origin feature/intro

# 5. Sur GitHub : ouvre et fusionne la PR
# 6. Récupère le résultat
git switch main && git pull && git branch -d feature/intro
```

## ✅ Récapitulatif

| Commande | Rôle |
|----------|------|
| `git clone <url>` | Copier un dépôt distant |
| `git remote -v` | Voir les remotes |
| `git push -u origin <br>` | Envoyer une branche |
| `git fetch` | Récupérer sans fusionner |
| `git pull` | Récupérer + fusionner |
| `git push --force-with-lease` | Forcer prudemment |

➡️ **Module suivant : [06 — Annuler et corriger](06-annuler-corriger.md)**
