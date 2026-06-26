# Module 09 — Workflows d'équipe

> 🎯 **Objectif** : organiser le travail à plusieurs avec une stratégie de branches claire.

## Pourquoi un workflow ?

Sans règles communes, l'historique devient chaotique et les conflits se multiplient. Un *workflow* est une convention partagée sur **comment créer, nommer et fusionner les branches**.

---

## 1. GitHub Flow (simple, recommandé pour débuter)

Le plus simple et le plus répandu. Une seule branche durable : `main` (toujours déployable).

```
main  ●────●────●────────●────●  (toujours stable, déployable)
            \        /
             ●──●──●   feature/login (branche courte)
```

**Règles :**
1. `main` est toujours stable et déployable.
2. Pour tout travail → nouvelle branche depuis `main`.
3. Commits réguliers, push fréquent.
4. Pull Request quand c'est prêt → review → merge.
5. Suppression de la branche après merge.
6. Déploiement depuis `main`.

**Idéal pour :** web, déploiement continu, petites/moyennes équipes.

---

## 2. Git Flow (structuré, pour les releases versionnées)

Plus complexe, avec des branches dédiées. Pour les projets à cycles de release formels.

| Branche | Rôle | Durée |
|---------|------|-------|
| `main` | Code en production (tags de version) | Permanente |
| `develop` | Intégration des features | Permanente |
| `feature/*` | Nouvelles fonctionnalités | Temporaire |
| `release/*` | Préparation d'une version | Temporaire |
| `hotfix/*` | Corrections urgentes en prod | Temporaire |

```
main     ●─────────────────●──────────●  (v1.0)   (v1.1)
          \               / \         /
develop    ●──●──●──●──●─●   \       /
              \  /  \       release/1.1
            feature  feature
```

**Flux :**
- Une feature : `develop` → `feature/x` → merge dans `develop`.
- Une release : `develop` → `release/1.1` → merge dans `main` **et** `develop`, tag.
- Un hotfix : `main` → `hotfix/x` → merge dans `main` **et** `develop`.

**Idéal pour :** logiciels versionnés, releases planifiées, plusieurs versions en parallèle.
**Trop lourd pour :** le déploiement continu.

---

## 3. Trunk-Based Development (pour les grosses équipes / CI-CD)

Tout le monde commite sur `main` (le "trunk"), via des branches **très courtes** (< 1 jour) ou directement. Les fonctionnalités incomplètes sont cachées derrière des *feature flags*.

**Idéal pour :** équipes matures, forte culture de tests automatisés et d'intégration continue.

---

## 4. Forking Workflow (open source)

Chaque contributeur **fork** (copie) le dépôt sur son compte, travaille dessus, puis propose ses changements via PR vers le dépôt original.

```bash
# 1. Fork sur GitHub (bouton "Fork")
# 2. Clone TON fork
git clone git@github.com:TOI/projet.git
# 3. Ajoute le dépôt original comme "upstream"
git remote add upstream git@github.com:ORIGINAL/projet.git
# 4. Reste à jour
git fetch upstream
git merge upstream/main
# 5. Travaille sur une branche, pousse sur TON fork, ouvre une PR
```

**Idéal pour :** open source, contributeurs sans droits d'écriture.

---

## 5. Conventions de nommage des branches

```
feature/ajout-panier       # nouvelle fonctionnalité
fix/correction-login       # correction de bug
hotfix/faille-securite     # urgence prod
chore/maj-dependances      # maintenance
docs/guide-installation    # documentation
refactor/service-paiement  # refactoring
```

## 6. Commits conventionnels (Conventional Commits)

Une convention de message qui permet d'automatiser changelogs et versions :

```
feat: ajoute l'authentification à deux facteurs
fix: corrige le calcul de la TVA
docs: met à jour le README
style: reformate selon prettier
refactor: simplifie le service de paiement
test: ajoute des tests pour le panier
chore: met à jour les dépendances
```

Format : `type(scope): description`
```
feat(auth): ajoute la connexion via Google

BREAKING CHANGE: l'ancien endpoint /login est supprimé
```

## 7. Bonnes pratiques de Pull Request

- **Petites PR** : plus faciles à relire (< 400 lignes idéalement).
- **Titre clair** + description : le *quoi* et le *pourquoi*.
- **Lier les issues** : `Closes #42`.
- **Auto-review** avant de demander une relecture.
- **CI verte** (tests passent) avant le merge.
- Choisir une **stratégie de merge** : merge commit / squash / rebase.

### Squash and merge
Combine tous les commits de la branche en un seul lors du merge. L'historique de `main` reste propre (1 commit par fonctionnalité).

## 🧪 Exercice de réflexion

Pour chacun de ces projets, quel workflow choisirais-tu ?
1. Une startup avec un site web déployé plusieurs fois par jour.
2. Un logiciel de bureau vendu en versions 2.0, 2.1, 3.0.
3. Une bibliothèque open source avec 200 contributeurs externes.

<details>
<summary>Réponses suggérées</summary>

1. **GitHub Flow** ou **Trunk-Based** (déploiement continu).
2. **Git Flow** (releases versionnées, hotfixes).
3. **Forking Workflow** (contributeurs externes sans droits d'écriture).
</details>

## ✅ Récapitulatif

| Workflow | Quand l'utiliser |
|----------|------------------|
| GitHub Flow | Web, déploiement continu, simplicité |
| Git Flow | Releases versionnées, plusieurs versions |
| Trunk-Based | Grosses équipes, CI/CD mature |
| Forking | Open source |

➡️ **Module suivant : [10 — Bonnes pratiques & antisèche](10-bonnes-pratiques.md)**
