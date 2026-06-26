# Module 03 — Les branches

> 🎯 **Objectif** : comprendre et utiliser les branches, le super-pouvoir de Git.

## 1. C'est quoi une branche ?

Une branche est une **ligne de développement indépendante**. Techniquement, c'est juste un *pointeur léger* vers un commit. Créer une branche est instantané et gratuit.

Pourquoi ? Pour développer une fonctionnalité ou corriger un bug **sans toucher** au code stable de `main`.

```
        A───B───C  (main)
                 \
                  D───E  (feature)
```

## 2. Lister, créer, changer de branche

```bash
git branch                 # liste les branches (* = courante)
git branch -a              # inclut les branches distantes
git branch -v              # avec le dernier commit de chacune

git branch feature-login   # crée une branche (sans s'y déplacer)
git switch feature-login   # se déplace dessus
```

### La commande moderne `git switch` (recommandée)

```bash
git switch nom-branche          # changer de branche
git switch -c nouvelle-branche  # créer ET basculer (-c = create)
git switch -                    # revenir à la branche précédente
```

### L'ancienne commande `git checkout` (encore très courante)

```bash
git checkout nom-branche          # changer de branche
git checkout -b nouvelle-branche  # créer ET basculer
```

> 💡 `checkout` fait trop de choses (changer de branche, restaurer des fichiers...). Depuis Git 2.23, on préfère `switch` (branches) et `restore` (fichiers), plus clairs. Mais `checkout` reste valide partout.

## 3. Le flux de travail typique

```bash
# 1. Partir de main à jour
git switch main

# 2. Créer une branche pour ta fonctionnalité
git switch -c feature/panier

# 3. Travailler : éditer, add, commit (plusieurs fois)
echo "code panier" > panier.js
git add panier.js
git commit -m "Ajoute la logique du panier"

# 4. Continuer...
git commit -am "Gère la quantité"

# 5. Une fois terminé, retourner sur main et fusionner (module 04)
git switch main
git merge feature/panier
```

## 4. Renommer et supprimer des branches

```bash
git branch -m ancien-nom nouveau-nom   # renommer
git branch -m nouveau-nom              # renommer la branche courante

git branch -d feature/panier   # supprimer (sûr : refuse si non fusionnée)
git branch -D feature/panier   # forcer la suppression (⚠️ perte possible)
```

## 5. Visualiser les branches

```bash
git log --oneline --graph --all
```

Exemple de sortie :
```
* e5f6a7b (HEAD -> feature/panier) Gère la quantité
* c3d4e5f Ajoute la logique du panier
| * a1b2c3d (main) Corrige le footer
|/
* 9z8y7x6 Commit initial
```

## 6. Que se passe-t-il quand on change de branche ?

Git **remplace les fichiers** de ton working directory pour refléter la branche cible.

> ⚠️ Si tu as des modifications non committées qui entrent en conflit, Git t'empêchera de changer de branche. Solutions :
> - committer tes changements, ou
> - les mettre de côté avec `git stash` (module 07).

## 🧪 Exercice pratique

```bash
mkdir tp-branches && cd tp-branches
git init
echo "v1" > app.txt
git add . && git commit -m "Version initiale"

# 1. Crée une branche "feature-A" et bascule dessus
git switch -c feature-A

# 2. Modifie app.txt et committe
echo "fonctionnalité A" >> app.txt
git commit -am "Ajoute fonctionnalité A"

# 3. Reviens sur main
git switch main

# 4. Observe : app.txt ne contient PAS "fonctionnalité A" ici !
cat app.txt

# 5. Crée "feature-B" depuis main, modifie, committe
git switch -c feature-B
echo "fonctionnalité B" >> app.txt
git commit -am "Ajoute fonctionnalité B"

# 6. Visualise les deux branches divergentes
git log --oneline --graph --all
```

**Question :** Pourquoi `app.txt` change de contenu quand tu passes de `feature-A` à `main` ?

## ✅ Récapitulatif

| Commande | Rôle |
|----------|------|
| `git branch` | Lister les branches |
| `git switch -c <nom>` | Créer et basculer |
| `git switch <nom>` | Changer de branche |
| `git branch -d <nom>` | Supprimer une branche |
| `git log --graph --all` | Visualiser les branches |

➡️ **Module suivant : [04 — Fusion : merge & rebase](04-fusion-merge-rebase.md)**
