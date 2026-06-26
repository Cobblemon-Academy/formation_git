# Module 06 — Annuler et corriger

> 🎯 **Objectif** : récupérer après une erreur. Le module qui te sauvera la vie.

## ⚠️ Le tableau de décision

| Situation | Commande |
|-----------|----------|
| Annuler des modifs **non indexées** | `git restore <fichier>` |
| Retirer du **staging** (garder les modifs) | `git restore --staged <fichier>` |
| Corriger le **dernier commit** | `git commit --amend` |
| Annuler un commit **déjà poussé** | `git revert <commit>` |
| Annuler des commits **locaux** | `git reset` |
| Récupérer un commit "perdu" | `git reflog` |

## 1. Annuler des modifications non committées

### Restaurer un fichier modifié (jeter les changements)
```bash
git restore fichier.txt        # ⚠️ perte des modifs non committées !
git restore .                  # tous les fichiers
```
(Ancienne syntaxe équivalente : `git checkout -- fichier.txt`)

### Retirer du staging (sans perdre les modifs)
```bash
git restore --staged fichier.txt   # le fichier revient en "modifié non indexé"
```
(Ancienne syntaxe : `git reset HEAD fichier.txt`)

## 2. Corriger le dernier commit avec `--amend`

Tu as oublié un fichier ou fait une faute dans le message ?

```bash
# Changer juste le message
git commit --amend -m "Message corrigé"

# Ajouter un fichier oublié au dernier commit
git add fichier-oublie.txt
git commit --amend --no-edit       # garde le message existant
```

> ⚠️ `--amend` **réécrit** le dernier commit (nouveau hash). Ne l'utilise pas si le commit est déjà poussé et partagé.

## 3. `git revert` — annuler proprement (commits partagés)

`revert` crée un **nouveau commit** qui annule les effets d'un commit précédent. L'historique est préservé → **sûr pour les commits déjà poussés**.

```bash
git revert a1b2c3d        # crée un commit qui défait a1b2c3d
git revert HEAD           # annule le dernier commit
git revert HEAD~2..HEAD   # annule une plage
```

```
Avant :  A───B───C  (main)
Après :  A───B───C───C'  (C' annule C)
```

## 4. `git reset` — déplacer HEAD (commits locaux)

`reset` recule le pointeur de branche. **Trois modes** selon ce que tu veux faire des modifications :

```bash
git reset --soft HEAD~1    # défait le commit, GARDE les modifs en staging
git reset --mixed HEAD~1   # défait + retire du staging (défaut), garde les fichiers
git reset --hard HEAD~1    # ⚠️ défait TOUT, supprime les modifs !
```

### Visualisation des 3 modes

```
                    Commit  Staging  Working Dir
git reset --soft     défait  gardé    gardé
git reset --mixed    défait  vidé     gardé
git reset --hard     défait  vidé     SUPPRIMÉ ⚠️
```

### Cas d'usage typiques

```bash
# "Je veux refaire mon dernier commit autrement"
git reset --soft HEAD~1    # les modifs reviennent en staging, prêtes

# "Je veux annuler mes 3 derniers commits locaux, ils étaient nuls"
git reset --hard HEAD~3    # ⚠️ irréversible (sauf reflog)

# "Annuler tout et revenir exactement à l'état du remote"
git reset --hard origin/main
```

> ⛔ **`reset --hard` détruit le travail non committé.** Ne l'utilise jamais sur des commits déjà poussés et partagés.

## 5. `git reflog` — le filet de sécurité ultime

Git garde une trace de **tous** les déplacements de HEAD, même après un `reset --hard`. C'est ta machine à remonter le temps.

```bash
git reflog
```
```
a1b2c3d HEAD@{0}: reset: moving to HEAD~3
e4f5g6h HEAD@{1}: commit: Travail important
...
```

Pour récupérer un état "perdu" :
```bash
git reset --hard HEAD@{1}    # reviens où tu étais avant la bêtise
# ou
git checkout e4f5g6h
```

> 💡 **Tant que tu as committé au moins une fois, tu peux presque toujours récupérer ton travail via `reflog`.** C'est pourquoi il faut committer souvent.

## 6. Nettoyer les fichiers non suivis

```bash
git clean -n        # aperçu : ce qui SERAIT supprimé (dry-run)
git clean -f        # supprime les fichiers untracked
git clean -fd       # + les dossiers
```
> ⚠️ `git clean` supprime définitivement (pas de reflog pour ça). Toujours faire `-n` d'abord.

## 🧪 Exercice pratique

```bash
mkdir tp-undo && cd tp-undo
git init
echo "v1" > f.txt && git add . && git commit -m "v1"
echo "v2" >> f.txt && git commit -am "v2"
echo "v3" >> f.txt && git commit -am "v3"

# 1. Oups, mauvaise modif non committée → annule-la
echo "ERREUR" >> f.txt
git restore f.txt
cat f.txt          # "ERREUR" a disparu

# 2. Corrige le message du dernier commit
git commit --amend -m "v3 (corrigé)"

# 3. Annule le dernier commit MAIS garde les modifs
git reset --soft HEAD~1
git status         # les modifs sont en staging

# 4. Refais le commit
git commit -m "v3 final"

# 5. Annule (proprement) le commit v2 avec revert
git revert HEAD~1 --no-edit
git log --oneline

# 6. Regarde tout ton historique d'actions
git reflog
```

## ✅ Récapitulatif

| Commande | Effet | Sûr si partagé ? |
|----------|-------|------------------|
| `git restore` | Jeter des modifs locales | — |
| `git restore --staged` | Désindexer | — |
| `git commit --amend` | Refaire le dernier commit | ❌ |
| `git revert` | Annuler via nouveau commit | ✅ |
| `git reset --soft/mixed/hard` | Reculer HEAD | ❌ |
| `git reflog` | Récupérer du "perdu" | ✅ |

➡️ **Module suivant : [07 — Stash, tags & alias](07-stash-tags.md)**
