# Module 01 — Les bases : init, add, commit

> 🎯 **Objectif** : créer ton premier dépôt et enregistrer tes premiers commits.

## 1. Créer un dépôt avec `git init`

Place-toi dans un dossier de projet et initialise Git :

```bash
mkdir mon-projet
cd mon-projet
git init
```

Git crée un sous-dossier caché `.git/` qui contient toute la base de données du dépôt. **Ne le supprime jamais** (sauf si tu veux désuivre le projet).

```bash
git status
```
> `git status` est ta commande la plus utile. Tape-la *tout le temps* — elle te dit où tu en es.

## 2. Le cycle de vie d'un fichier

Un fichier passe par plusieurs états :

```
  Untracked  ──add──►  Staged  ──commit──►  Committed
  (non suivi)          (indexé)             (enregistré)
       ▲                                        │
       └──────────── modifié ◄──────────────────┘
                   (Modified)
```

## 3. `git add` — préparer les modifications

```bash
# Créons un fichier
echo "# Mon Projet" > README.md

git status              # README.md apparaît en "Untracked"

git add README.md       # on l'ajoute au staging
git status              # maintenant en "Changes to be committed"
```

Variantes utiles :

```bash
git add fichier1 fichier2   # plusieurs fichiers
git add .                   # tout le dossier courant
git add -A                  # tout le dépôt (ajouts + suppressions)
git add *.js                # par motif
git add -p                  # mode interactif : choisir morceau par morceau
```

> 💡 `git add -p` est excellent : il te laisse valider chaque bloc de modification (un "hunk"). Idéal pour faire des commits propres et atomiques.

## 4. `git commit` — enregistrer un instantané

```bash
git commit -m "Ajout du README"
```

Un bon message de commit est essentiel. Pour un message détaillé, ouvre l'éditeur :

```bash
git commit          # ouvre ton éditeur configuré
```

Raccourci pratique (add + commit pour les fichiers **déjà suivis**) :

```bash
git commit -am "Mon message"
```
> ⚠️ `-a` n'inclut PAS les nouveaux fichiers untracked. Il faut un `git add` explicite pour eux.

### Anatomie d'un bon message de commit

```
Ajoute la validation de l'email à l'inscription

Le formulaire acceptait des emails invalides. On valide
maintenant le format côté serveur avec une regex et on
renvoie une erreur 400 explicite.

Closes #42
```

Règles d'or :
- **Ligne 1** : résumé court (≤ 50 car.), à l'impératif présent ("Ajoute" pas "Ajouté").
- **Ligne 2** : vide.
- **Suite** : le *pourquoi*, pas seulement le *quoi*.

## 5. Ignorer des fichiers avec `.gitignore`

Certains fichiers ne doivent **jamais** être suivis (dépendances, secrets, builds). Crée un fichier `.gitignore` :

```gitignore
# Dépendances
node_modules/
vendor/

# Builds
dist/
build/
*.class
target/

# Logs et temporaires
*.log
.DS_Store
*.tmp

# Secrets — JAMAIS dans Git !
.env
*.key
config/secrets.yml

# IDE
.vscode/
.idea/
```

> ⚠️ Le `.gitignore` n'affecte que les fichiers **untracked**. Un fichier déjà suivi continue de l'être. Pour le retirer du suivi :
> ```bash
> git rm --cached fichier.log
> ```

## 6. Supprimer et renommer

```bash
git rm fichier.txt           # supprime le fichier ET le retire du suivi
git rm --cached fichier.txt  # retire du suivi mais GARDE le fichier sur disque
git mv ancien.txt nouveau.txt # renomme (= mv + git add)
```

## 🧪 Exercice pratique

```bash
# 1. Crée un dépôt
mkdir tp-git-01 && cd tp-git-01
git init

# 2. Crée 3 fichiers
echo "Titre" > index.html
echo "body {}" > style.css
echo "secret123" > .env

# 3. Crée un .gitignore qui exclut .env
echo ".env" > .gitignore

# 4. Vérifie : .env ne doit PAS apparaître
git status

# 5. Ajoute et committe tout le reste
git add .
git commit -m "Structure initiale du projet"

# 6. Modifie index.html, vérifie le statut, recommitte
echo "<h1>Hello</h1>" >> index.html
git status
git commit -am "Ajoute un titre H1"

# 7. Regarde le résultat
git log --oneline
```

**Questions :**
1. Pourquoi `.env` n'apparaît pas dans `git status` ?
2. Que se passe-t-il si tu fais `git commit -am` alors qu'un *nouveau* fichier non suivi existe ?

## ✅ Récapitulatif

| Commande | Rôle |
|----------|------|
| `git init` | Créer un dépôt |
| `git status` | Voir l'état (à utiliser sans cesse) |
| `git add` | Mettre dans le staging |
| `git commit -m` | Enregistrer un instantané |
| `.gitignore` | Exclure des fichiers |

➡️ **Module suivant : [02 — L'historique](02-historique.md)**
