# Module 10 — Bonnes pratiques & antisèche

> 🎯 **Objectif** : consolider de bons réflexes et avoir une référence rapide.

## ✅ Les 12 bonnes pratiques essentielles

1. **Committe souvent, par petites unités logiques.** Un commit = une idée. Plus facile à relire, annuler, comprendre.

2. **Écris de bons messages de commit.** Impératif présent, court résumé, puis le *pourquoi*.

3. **Ne committe jamais de secrets** (mots de passe, clés API, `.env`). Utilise `.gitignore` et des variables d'environnement.

4. **Utilise des branches** pour tout travail non trivial. `main` reste stable.

5. **Tire (`pull`) avant de pousser (`push`)** pour limiter les conflits.

6. **Ne réécris jamais l'historique partagé** (`rebase`, `--amend`, `reset` sur du poussé).

7. **Préfère `--force-with-lease` à `--force`.**

8. **Relis ton `git diff --staged`** avant chaque commit. Tu éviteras des erreurs.

9. **Garde un `.gitignore` propre** dès le début du projet.

10. **Nomme tes branches clairement** (`feature/`, `fix/`, `hotfix/`).

11. **Fais des PR petites et ciblées.** Plus facile à relire = meilleure qualité.

12. **En cas de doute, `git status` et `git log`.** Comprends où tu es avant d'agir.

## ⛔ Les pièges à éviter

| Piège | Conséquence | Solution |
|-------|-------------|----------|
| `git add .` aveugle | Committer des fichiers indésirables | Vérifie avec `git status` |
| Committer `node_modules/` | Dépôt énorme | `.gitignore` dès le début |
| `git reset --hard` sans réfléchir | Perte de travail | `git stash` ou `reflog` |
| Rebaser une branche partagée | Casse le dépôt des autres | Rebase seulement le local |
| Énormes commits "fourre-tout" | Impossible à relire/annuler | Commits atomiques |
| `git push --force` sur main | Écrase le travail des autres | Jamais. `--force-with-lease` sinon |
| Secrets dans un commit | Fuite de sécurité | `git-filter-repo`, change les clés |

## 🆘 "Au secours, j'ai fait une bêtise"

```bash
# J'ai modifié un fichier et je veux annuler (pas encore committé)
git restore fichier

# J'ai ajouté au staging par erreur
git restore --staged fichier

# Mon dernier message de commit a une faute
git commit --amend -m "Bon message"

# J'ai committé sur la mauvaise branche
git reset --soft HEAD~1   # défait le commit, garde les modifs
git stash
git switch bonne-branche
git stash pop
git commit -m "..."

# J'ai supprimé une branche par erreur
git reflog                       # trouve le hash du dernier commit
git switch -c branche-recuperee <hash>

# J'ai fait reset --hard et perdu des commits
git reflog
git reset --hard HEAD@{1}

# Je veux annuler un commit déjà poussé
git revert <hash>
git push

# Je suis complètement perdu, je veux l'état exact du remote
git fetch origin
git reset --hard origin/main   # ⚠️ jette tout le local non poussé
```

---

# 📋 ANTISÈCHE GIT — Référence rapide

## Configuration
```bash
git config --global user.name "Nom"
git config --global user.email "email"
git config --list
```

## Démarrer
```bash
git init                  # nouveau dépôt
git clone <url>           # copier un dépôt distant
```

## Le quotidien
```bash
git status                # état actuel
git add <fichier>         # indexer un fichier
git add .                 # tout indexer
git add -p                # indexer interactivement
git commit -m "msg"       # committer
git commit -am "msg"      # add (suivis) + commit
git commit --amend        # corriger le dernier commit
```

## Inspecter
```bash
git log --oneline --graph --all
git diff                  # modifs non indexées
git diff --staged         # modifs indexées
git show <commit>         # détails d'un commit
git blame <fichier>       # qui a écrit quoi
```

## Branches
```bash
git branch                # lister
git switch -c <nom>       # créer + basculer
git switch <nom>          # basculer
git branch -d <nom>       # supprimer
git merge <branche>       # fusionner
git rebase <branche>      # rejouer ses commits
git rebase -i HEAD~n      # rebase interactif
```

## Distant
```bash
git remote -v             # voir les remotes
git fetch                 # récupérer sans fusionner
git pull                  # récupérer + fusionner
git push                  # envoyer
git push -u origin <br>   # + lier l'upstream
git push --force-with-lease  # forcer prudemment
```

## Annuler
```bash
git restore <fichier>           # jeter modifs locales
git restore --staged <fichier>  # désindexer
git revert <commit>             # annuler (nouveau commit)
git reset --soft HEAD~1         # défaire commit, garder staging
git reset --hard HEAD~1         # tout défaire ⚠️
git reflog                      # historique des actions
```

## Ranger / marquer
```bash
git stash                 # mettre de côté
git stash pop             # récupérer
git tag -a v1.0 -m "msg"  # taguer
git push origin --tags    # pousser les tags
```

## Avancé
```bash
git cherry-pick <commit>  # appliquer un commit isolé
git bisect start          # chercher un bug
git log -S "texte"        # quand un code a changé
git clean -fd             # supprimer les non-suivis ⚠️
```

## 🔗 Ressources pour aller plus loin

- **Documentation officielle** : https://git-scm.com/doc
- **Pro Git (livre gratuit, en français)** : https://git-scm.com/book/fr/v2
- **Learn Git Branching (interactif)** : https://learngitbranching.js.org/?locale=fr_FR
- **Oh Shit, Git!?!** : https://ohshitgit.com/ (récupérer après des erreurs)
- **GitHub Docs** : https://docs.github.com/fr

## 🎓 Félicitations !

Tu as terminé la formation Git complète. Tu connais maintenant :
- ✅ Le modèle à 3 zones et le cycle add/commit
- ✅ La navigation dans l'historique
- ✅ Les branches, merge et rebase
- ✅ La collaboration via GitHub et les PR
- ✅ Comment annuler n'importe quelle erreur
- ✅ Stash, tags, cherry-pick, bisect
- ✅ Les workflows d'équipe professionnels

**Le secret restant : la pratique.** Utilise Git tous les jours, même pour de petits projets personnels. Les réflexes viennent avec la répétition.

⬅️ **Retour au [sommaire](README.md)**
