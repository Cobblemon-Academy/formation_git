# Module 07 — Stash, tags & alias

> 🎯 **Objectif** : maîtriser des outils du quotidien qui font gagner du temps.

## 1. `git stash` — mettre du travail de côté

Tu es en plein milieu d'une modif et tu dois **changer de branche d'urgence** (un bug en prod !). Mais Git refuse car tu as des modifs non committées. Solution : le stash.

```bash
git stash             # range tes modifs et nettoie le working dir
git stash push -m "WIP formulaire"   # avec un message
```

Maintenant ton working directory est propre. Tu peux changer de branche.

### Récupérer son stash

```bash
git stash list        # voir tous les stash
# stash@{0}: On main: WIP formulaire
# stash@{1}: On dev: autre travail

git stash pop         # ré-applique le dernier stash ET le supprime
git stash apply       # ré-applique mais GARDE le stash dans la liste
git stash apply stash@{1}   # un stash précis
```

### Autres commandes utiles

```bash
git stash -u                  # inclut aussi les fichiers untracked
git stash show -p stash@{0}   # voir le contenu d'un stash
git stash drop stash@{0}      # supprimer un stash
git stash clear               # tout supprimer
git stash branch nouvelle-br  # créer une branche depuis un stash
```

> 💡 Le stash est une pile. `pop` prend le dessus (le plus récent).

## 2. `git tag` — marquer des versions

Les tags marquent des points importants de l'historique, typiquement des **versions de release** (`v1.0.0`).

### Deux types de tags

```bash
# Tag léger (juste un pointeur)
git tag v1.0.0

# Tag annoté (recommandé : avec auteur, date, message) ✅
git tag -a v1.0.0 -m "Première version stable"
```

### Gérer les tags

```bash
git tag                       # lister
git tag -l "v1.*"             # filtrer
git show v1.0.0               # détails d'un tag
git tag -a v0.9.0 a1b2c3d -m "..."   # taguer un ancien commit
git tag -d v1.0.0            # supprimer en local
```

### Pousser les tags (⚠️ ils ne partent PAS avec `git push`)

```bash
git push origin v1.0.0        # pousse un tag précis
git push origin --tags        # pousse tous les tags
git push origin --delete v1.0.0   # supprime un tag distant
```

> 💡 Le **versionnage sémantique** (SemVer) : `MAJEUR.MINEUR.CORRECTIF`
> - `MAJEUR` : changements incompatibles
> - `MINEUR` : nouvelles fonctionnalités compatibles
> - `CORRECTIF` : corrections de bugs

## 3. `git alias` — créer ses raccourcis

Définis tes propres commandes courtes :

```bash
git config --global alias.co checkout
git config --global alias.br branch
git config --global alias.st status
git config --global alias.cm "commit -m"
git config --global alias.unstage "restore --staged"
git config --global alias.last "log -1 HEAD"
```

L'alias graphique star :
```bash
git config --global alias.lg "log --graph --pretty=format:'%C(yellow)%h%C(reset) %C(green)(%cr)%C(reset) %s %C(blue)<%an>%C(reset)' --abbrev-commit"
```

Désormais :
```bash
git st        # = git status
git lg        # = le joli graphe
git cm "msg"  # = git commit -m "msg"
```

> 💡 Tu peux aussi créer des alias shell dans ton `.bashrc`/`.zshrc` (ex: `alias gs="git status"`).

## 4. Bonus : `git worktree` — plusieurs branches en parallèle

Travailler sur deux branches sans stash ni changement de branche : chaque branche dans son propre dossier.

```bash
git worktree add ../projet-hotfix hotfix/bug-urgent
# édite dans ../projet-hotfix, puis :
git worktree remove ../projet-hotfix
```

## 🧪 Exercice pratique

```bash
mkdir tp-stash && cd tp-stash
git init
echo "v1" > app.txt && git add . && git commit -m "v1"

# 1. Commence une modif sans la committer
echo "travail en cours" >> app.txt

# 2. Un bug urgent ! Mets de côté
git stash push -m "ma modif en cours"
cat app.txt        # propre, "travail en cours" parti

# 3. (Imagine que tu corriges le bug ici...)
echo "fix" >> app.txt && git commit -am "Corrige bug urgent"

# 4. Reprends ton travail
git stash pop
cat app.txt        # "travail en cours" est de retour

# 5. Tague cette version
git add . && git commit -m "Termine la modif"
git tag -a v1.0.0 -m "Version 1.0"
git tag
git show v1.0.0
```

## ✅ Récapitulatif

| Commande | Rôle |
|----------|------|
| `git stash` | Mettre du travail de côté |
| `git stash pop` | Le récupérer |
| `git tag -a vX -m` | Marquer une version |
| `git push origin --tags` | Pousser les tags |
| `git config alias.X` | Créer un raccourci |

➡️ **Module suivant : [08 — Outils avancés](08-avance.md)**
