# Module 08 — Outils avancés

> 🎯 **Objectif** : les commandes qui font passer d'utilisateur à expert.

## 1. `git cherry-pick` — récupérer un commit précis

Appliquer **un commit isolé** d'une branche sur une autre, sans tout fusionner.

```bash
git switch main
git cherry-pick a1b2c3d        # applique ce commit sur main
git cherry-pick a1b2c3d e4f5g6h  # plusieurs commits
git cherry-pick a1b2c3d..e4f5g6h # une plage
```

Cas typique : un correctif fait sur `dev` qu'on veut aussi sur `main` immédiatement.

En cas de conflit : résoudre, puis
```bash
git add .
git cherry-pick --continue   # ou --abort
```

## 2. `git bisect` — trouver le commit qui a introduit un bug

Recherche dichotomique (binaire) dans l'historique. Indispensable pour traquer une régression dans des centaines de commits.

```bash
git bisect start
git bisect bad                 # le commit actuel est buggé
git bisect good v1.0.0         # cette version-là fonctionnait

# Git checkout un commit au milieu. Tu testes, puis :
git bisect good                # si ce commit est bon
git bisect bad                 # s'il est mauvais
# ... Git réduit l'intervalle de moitié à chaque fois ...

# Git annonce : "a1b2c3d is the first bad commit"
git bisect reset               # retour à l'état normal
```

> 💡 Avec un script de test automatique : `git bisect run ./test.sh` — Git trouve le coupable tout seul !

## 3. `git reflog` — déjà vu, mais crucial

(Revu au module 06.) Rappel : c'est le journal de **tous** tes déplacements de HEAD. Ton filet de sécurité pour récupérer un commit après un `reset --hard`, un rebase raté, une branche supprimée.

```bash
git reflog
git reset --hard HEAD@{2}   # reviens 2 actions en arrière
```

## 4. `git revert` d'un merge

Annuler une fusion est délicat (un merge a 2 parents). Il faut indiquer quel parent garder :

```bash
git revert -m 1 <hash-du-merge>   # garde le parent 1 (la branche cible)
```

## 5. Sous-modules : `git submodule`

Inclure un dépôt Git *à l'intérieur* d'un autre (ex: une bibliothèque tierce).

```bash
git submodule add https://github.com/user/lib.git libs/lib
git submodule update --init --recursive   # après un clone
git clone --recurse-submodules <url>      # clone + submodules d'un coup
```

> ⚠️ Les submodules sont puissants mais ajoutent de la complexité. À utiliser seulement si nécessaire.

## 6. `git rerere` — réutiliser les résolutions de conflits

"Reuse Recorded Resolution" : Git mémorise comment tu as résolu un conflit et le rejoue automatiquement s'il réapparaît (utile lors de rebases répétés).

```bash
git config --global rerere.enabled true
```

## 7. Hooks Git — automatiser

Des scripts déclenchés par des événements Git, dans `.git/hooks/`.

```bash
# Exemple : .git/hooks/pre-commit (rendre exécutable)
#!/bin/sh
npm test || exit 1     # empêche le commit si les tests échouent
```

Hooks courants : `pre-commit`, `commit-msg`, `pre-push`.
> 💡 Pour partager des hooks en équipe, utilise un outil comme **Husky** (JS) ou **pre-commit** (Python).

## 8. Recherche puissante : `git grep` & `git log -S`

```bash
git grep "TODO"                  # cherche dans les fichiers suivis
git grep -n "fonction"           # avec numéros de ligne

# "Pickaxe" : trouver QUAND une chaîne a été ajoutée/supprimée
git log -S "maFonction" --oneline
git log -G "regex" --oneline     # par expression régulière
```

## 9. Réécrire l'historique en masse

```bash
# Retirer un fichier secret de TOUT l'historique (ex: mot de passe leaké)
# Outil recommandé : git-filter-repo (plus sûr que filter-branch)
git filter-repo --path secrets.txt --invert-paths
```
> ⚠️ Réécrit tout l'historique → tous les collaborateurs doivent re-cloner. À utiliser en dernier recours (fuite de secret).

## 🧪 Exercice pratique

```bash
mkdir tp-avance && cd tp-avance
git init
for i in 1 2 3 4 5 6 7 8; do
  echo "ligne $i" >> code.txt
  git add . && git commit -m "Commit $i"
done

# Introduis un "bug" au commit 5 (simulation)
# Puis cherche-le avec bisect :
git bisect start
git bisect bad HEAD
git bisect good HEAD~7
# ... teste et réponds good/bad jusqu'à trouver ...
git bisect reset

# Cherche quand "ligne 4" est apparue
git log -S "ligne 4" --oneline

# Cherry-pick : crée une branche, fais un commit, ramène-le sur main
git switch -c extra
echo "bonus" >> code.txt && git commit -am "Ajoute bonus"
HASH=$(git rev-parse HEAD)
git switch main
git cherry-pick $HASH
```

## ✅ Récapitulatif

| Commande | Rôle |
|----------|------|
| `git cherry-pick <c>` | Appliquer un commit isolé |
| `git bisect` | Trouver un commit fautif (dichotomie) |
| `git reflog` | Récupérer du travail perdu |
| `git log -S "txt"` | Trouver quand du code a changé |
| `git submodule` | Imbriquer des dépôts |
| Hooks | Automatiser des vérifications |

➡️ **Module suivant : [09 — Workflows d'équipe](09-workflows.md)**
