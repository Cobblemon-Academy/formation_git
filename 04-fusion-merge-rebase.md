# Module 04 — Fusion : merge & rebase

> 🎯 **Objectif** : recombiner des branches et gérer les conflits sans paniquer.

## 1. `git merge` — fusionner deux branches

L'idée : intégrer le travail d'une branche dans une autre.

```bash
git switch main          # on se place sur la branche cible (destination)
git merge feature/panier # on y intègre la branche source
```

### Cas 1 : le "fast-forward"

Si `main` n'a pas bougé depuis la création de la branche, Git avance simplement le pointeur. Pas de nouveau commit.

```
Avant :   A───B  (main)
               \
                C───D  (feature)

Après :   A───B───C───D  (main, feature)
```

### Cas 2 : le "merge commit" (3-way merge)

Si les deux branches ont divergé, Git crée un **commit de fusion** spécial avec deux parents.

```
Avant :   A───B───E  (main)
               \
                C───D  (feature)

Après :   A───B───E───M  (main)
               \     /
                C───D  (feature)
```
`M` est le commit de fusion.

```bash
git merge feature/panier            # fusion auto (ff si possible)
git merge --no-ff feature/panier    # force un commit de fusion (garde la trace)
```

> 💡 `--no-ff` est souvent utilisé en équipe : il garde visible le fait qu'une branche de fonctionnalité a existé.

## 2. Gérer un conflit de fusion

Un conflit survient quand **les deux branches ont modifié les mêmes lignes**. Git ne peut pas choisir à ta place.

```bash
git merge feature/login
# Auto-merging app.txt
# CONFLICT (content): Merge conflict in app.txt
# Automatic merge failed; fix conflicts and then commit the result.
```

Le fichier contient maintenant des marqueurs :

```
<<<<<<< HEAD
couleur = bleu          ← version de la branche courante (main)
=======
couleur = rouge         ← version de la branche fusionnée (feature/login)
>>>>>>> feature/login
```

### Résoudre, étape par étape

1. Ouvre le fichier, **choisis** la bonne version (ou combine les deux).
2. **Supprime** les marqueurs `<<<<<<<`, `=======`, `>>>>>>>`.
3. Marque comme résolu et termine la fusion :

```bash
git add app.txt          # marque le conflit comme résolu
git commit               # finalise le merge commit (message pré-rempli)
```

Pour **abandonner** une fusion en cours :
```bash
git merge --abort
```

Voir les fichiers en conflit :
```bash
git status
```

## 3. `git rebase` — réécrire une histoire linéaire

Le rebase **rejoue** tes commits par-dessus une autre branche, créant un historique **linéaire** (pas de commit de fusion).

```
Avant (merge) :  A───B───E  (main)
                      \
                       C───D  (feature)

Après rebase :   A───B───E───C'───D'  (feature)
```

Les commits `C` et `D` sont *recréés* (nouveaux hashes : `C'`, `D'`) au sommet de `main`.

```bash
git switch feature
git rebase main
```

S'il y a des conflits :
```bash
# résous le fichier, puis :
git add fichier
git rebase --continue
# ou pour annuler :
git rebase --abort
```

### Merge vs Rebase — lequel choisir ?

| | Merge | Rebase |
|--|-------|--------|
| Historique | Préserve la vraie histoire (branches visibles) | Linéaire, propre |
| Commits | Garde les hashes d'origine | Réécrit les commits |
| Traçabilité | Montre quand/comment on a fusionné | Cache la divergence |
| Risque | Sûr | Dangereux si partagé |

## 4. ⚠️ La règle d'or du rebase

> **Ne JAMAIS rebaser des commits déjà poussés et partagés avec d'autres.**

Le rebase réécrit l'historique (nouveaux hashes). Si quelqu'un a déjà basé son travail sur tes commits, tu casses son dépôt. Rebase uniquement **tes branches locales et non partagées**.

## 5. Rebase interactif — nettoyer ses commits

Avant de partager, on peut réorganiser/fusionner/réécrire ses propres commits :

```bash
git rebase -i HEAD~3      # édite les 3 derniers commits
```

Un éditeur s'ouvre :
```
pick a1b2c3d Ajoute le formulaire
squash e4f5g6h Corrige une typo      ← fusionne dans le précédent
reword h7i8j9k Ajoute la validation  ← change le message
```

Commandes disponibles :
- `pick` — garder tel quel
- `reword` — garder mais changer le message
- `squash` — fusionner avec le commit précédent
- `fixup` — comme squash mais jette le message
- `drop` — supprimer le commit
- `edit` — s'arrêter pour modifier le commit

> 💡 Le rebase interactif est l'outil idéal pour transformer 5 commits brouillons ("wip", "fix", "oops") en 1 ou 2 commits propres avant une Pull Request.

## 🧪 Exercice pratique

```bash
mkdir tp-merge && cd tp-merge
git init
echo "Ligne 1: titre" > doc.txt
git add . && git commit -m "Commit initial"

# Crée un conflit volontairement
git switch -c branche-A
echo "Ligne 2: version A" >> doc.txt
git commit -am "Modif A"

git switch main
echo "Ligne 2: version B" >> doc.txt
git commit -am "Modif B"

# Tente la fusion → conflit !
git merge branche-A

# 1. Ouvre doc.txt, résous le conflit (garde ce que tu veux)
# 2. Puis :
git add doc.txt
git commit
git log --oneline --graph --all
```

## ✅ Récapitulatif

| Commande | Rôle |
|----------|------|
| `git merge <branche>` | Fusionner (préserve l'histoire) |
| `git merge --abort` | Annuler une fusion en conflit |
| `git rebase <branche>` | Rejouer ses commits (histoire linéaire) |
| `git rebase -i HEAD~n` | Réorganiser/nettoyer ses commits |
| **Règle d'or** | Ne jamais rebaser ce qui est partagé |

➡️ **Module suivant : [05 — Dépôts distants & GitHub](05-remote-github.md)**
