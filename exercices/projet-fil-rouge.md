# 🧵 Projet fil rouge — Mets tout en pratique

Un exercice complet qui mobilise l'ensemble de la formation. Suis les étapes dans l'ordre. À la fin, tu auras reproduit un cycle de développement réaliste.

## Scénario

Tu développes un petit site "ToDo". Tu vas créer le projet, travailler en branches, gérer un conflit, simuler une collaboration, corriger une erreur et publier une version.

---

## Étape 1 — Initialisation (Modules 00-01)

```bash
mkdir todo-app && cd todo-app
git init
```

Crée un `.gitignore` :
```gitignore
node_modules/
.env
*.log
```

Crée `index.html` avec un titre, puis :
```bash
git add .
git commit -m "Initialise le projet ToDo"
```

✔️ **Vérification** : `git log --oneline` montre 1 commit.

---

## Étape 2 — Travailler en branche (Module 03)

```bash
git switch -c feature/liste-taches
```

Crée `app.js` avec une fonction `ajouterTache()`. Committe.
Ajoute une fonction `supprimerTache()`. Committe à nouveau.

```bash
git log --oneline --graph --all
```

✔️ **Vérification** : 2 nouveaux commits sur `feature/liste-taches`.

---

## Étape 3 — Nettoyer ses commits (Module 04)

Tes deux commits de l'étape 2 sont liés. Fusionne-les en un seul avec un rebase interactif :

```bash
git rebase -i HEAD~2
# remplace "pick" par "squash" sur le 2e, sauvegarde
```

✔️ **Vérification** : `git log --oneline` montre un seul commit propre pour la fonctionnalité.

---

## Étape 4 — Fusionner (Module 04)

```bash
git switch main
git merge --no-ff feature/liste-taches
git branch -d feature/liste-taches
```

✔️ **Vérification** : `git log --graph` montre la fusion.

---

## Étape 5 — Provoquer et résoudre un conflit (Module 04)

```bash
git switch -c feature/style
# modifie le titre dans index.html (ex: "Mes Tâches")
git commit -am "Change le titre en Mes Tâches"

git switch main
# modifie LA MÊME ligne du titre (ex: "Ma Liste")
git commit -am "Change le titre en Ma Liste"

git merge feature/style    # ⚠️ CONFLIT
```

Résous le conflit dans `index.html`, supprime les marqueurs, puis :
```bash
git add index.html
git commit
```

✔️ **Vérification** : la fusion est terminée, `git log --graph` le montre.

---

## Étape 6 — Annuler une erreur (Module 06)

Fais un commit "raté" :
```bash
echo "BUG: code cassé" >> app.js
git commit -am "Commit cassé"
```

Annule-le proprement (en gardant l'historique) :
```bash
git revert HEAD --no-edit
```

✔️ **Vérification** : `git log --oneline` montre le commit de revert.

---

## Étape 7 — Mettre du travail de côté (Module 07)

```bash
echo "// travail non terminé" >> app.js
git stash push -m "WIP refacto"
git stash list
# ... tu fais autre chose ...
git stash pop
```

---

## Étape 8 — Publier une version (Modules 05, 07)

```bash
git tag -a v1.0.0 -m "Première version stable"
git tag
```

(Optionnel, si tu as un compte GitHub :)
```bash
git remote add origin git@github.com:TOI/todo-app.git
git branch -M main
git push -u origin main
git push origin --tags
```

---

## 🏆 Bilan

Si tu as réussi toutes les étapes, tu maîtrises :
- init, add, commit, .gitignore
- branches, merge --no-ff, rebase -i (squash)
- résolution de conflit
- revert, stash
- tags et push

**Bonus challenge** : utilise `git bisect` pour retrouver le "Commit cassé" de l'étape 6 dans ton historique, puis `git reflog` pour explorer toutes les actions que tu as faites durant ce projet.
