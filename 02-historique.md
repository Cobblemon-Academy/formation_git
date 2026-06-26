# Module 02 — L'historique : log, diff, show

> 🎯 **Objectif** : explorer et comprendre l'historique d'un projet.

## 1. `git log` — consulter l'historique

```bash
git log
```
Affiche les commits du plus récent au plus ancien, avec hash, auteur, date et message.

### Les variantes indispensables

```bash
git log --oneline                    # une ligne par commit (compact)
git log --oneline --graph            # avec graphe des branches
git log --oneline --graph --all      # toutes les branches
git log -5                           # les 5 derniers commits
git log --stat                       # avec stats de fichiers modifiés
git log -p                           # avec le diff complet de chaque commit
git log --author="Marie"             # filtrer par auteur
git log --since="2 weeks ago"        # filtrer par date
git log --grep="bug"                 # chercher dans les messages
git log -- fichier.txt               # historique d'un fichier précis
```

### Un alias graphique très lisible

```bash
git log --graph --pretty=format:'%C(yellow)%h%C(reset) %C(green)(%cr)%C(reset) %s %C(blue)<%an>%C(reset)' --abbrev-commit
```

> 💡 On verra au module 07 comment transformer ça en alias `git lg`.

## 2. Comprendre le hash et HEAD

Chaque commit a un identifiant unique (SHA-1), par ex. `a1b2c3d4...`. On peut le raccourcir aux 7 premiers caractères : `a1b2c3d`.

**HEAD** = pointeur vers ta position actuelle. On référence les commits relativement :

```
HEAD       → commit actuel
HEAD~1     → le commit parent (1 avant)
HEAD~2     → 2 commits avant
HEAD^      → parent (équivalent à HEAD~1)
a1b2c3d    → un commit par son hash
```

## 3. `git diff` — voir les différences

```bash
git diff                  # working dir vs staging (non indexé)
git diff --staged         # staging vs dernier commit (ce qui sera committé)
git diff HEAD             # working dir vs dernier commit (tout)
git diff HEAD~2 HEAD      # entre deux commits
git diff main feature     # entre deux branches
git diff fichier.txt      # un fichier précis
```

### Lire un diff

```diff
diff --git a/style.css b/style.css
index 83db48f..bf3459b 100644
--- a/style.css       ← version "avant" (a)
+++ b/style.css       ← version "après" (b)
@@ -1,3 +1,4 @@        ← localisation (ligne 1, 3 lignes → ligne 1, 4 lignes)
 body {
-  color: red;        ← ligne supprimée
+  color: blue;       ← ligne ajoutée
+  margin: 0;         ← ligne ajoutée
 }
```

## 4. `git show` — inspecter un commit

```bash
git show                  # détails du dernier commit (HEAD)
git show a1b2c3d          # un commit précis
git show HEAD~3           # 3 commits en arrière
git show a1b2c3d:fichier.txt   # contenu d'un fichier à ce commit
```

## 5. `git blame` — qui a écrit cette ligne ?

```bash
git blame fichier.txt
```
Affiche, pour chaque ligne, le commit et l'auteur qui l'ont introduite. Idéal pour comprendre *pourquoi* une ligne existe.

```bash
git blame -L 10,20 fichier.txt   # seulement les lignes 10 à 20
```

## 6. Retrouver une version ancienne d'un fichier

```bash
# Voir le contenu d'un fichier à un commit donné
git show HEAD~5:src/app.js

# Restaurer un fichier à sa version d'un commit (sans toucher le reste)
git restore --source=HEAD~5 src/app.js
```

## 🧪 Exercice pratique

```bash
cd tp-git-01      # le dépôt du module 01

# Crée quelques commits supplémentaires
echo "ligne A" >> index.html && git commit -am "Ajoute ligne A"
echo "ligne B" >> index.html && git commit -am "Ajoute ligne B"
echo "ligne C" >> index.html && git commit -am "Ajoute ligne C"

# 1. Affiche l'historique compact
git log --oneline

# 2. Affiche le diff entre l'avant-dernier et le dernier commit
git diff HEAD~1 HEAD

# 3. Inspecte le commit "Ajoute ligne A"
git show HEAD~2

# 4. Qui a écrit chaque ligne de index.html ?
git blame index.html

# 5. Trouve tous les commits dont le message contient "ligne"
git log --grep="ligne" --oneline
```

## ✅ Récapitulatif

| Commande | Rôle |
|----------|------|
| `git log --oneline --graph` | Voir l'historique |
| `git diff` | Comparer les versions |
| `git show <commit>` | Détailler un commit |
| `git blame <fichier>` | Qui a écrit quoi |
| `HEAD~n` | Référencer un commit relatif |

➡️ **Module suivant : [03 — Les branches](03-branches.md)**
