# Covoiturage étudiant — Organisation du versioning

Projet réalisé dans le cadre du cours de versioning Git.
Application de covoiturage étudiant développée par une équipe de 8 personnes.

## 1. Définition du projet

### Besoins
- **Versions en parallèle** : oui, plusieurs fonctionnalités développées en même temps et des correctifs pendant le développement
- **Besoin de stabilité** : oui, la version publiée doit toujours fonctionner
- **Version test en ligne** : oui, une version de test séparée de la version publiée

### L'équipe
- **Taille** : 7 personnes (équipe moyenne)
- **Niveau d'expertise** : hétérogène

| Rôle | Membre(s) | Missions |
| --- | --- | --- |
| Responsable du dépôt | Sonny FERREIRA | Crée le dépôt, gère les accès et les protections |
| Responsable des versions | Jules BOUSQUET et Quentin MONTREUIL | Prépare les versions, fusionne `develop` dans `main`, crée les tags |
| Relecteurs | Sonny FERREIRA, Romain JEAN et Eddy DUMONI | Relisent et approuvent les Pull Requests |
| Développeurs | Eddy DUMONI, Lorenzo GUILLERMAZ, Noah DUBOEUF et Quentin MONTREUIL | Développent sur leurs branches et ouvrent des Pull Requests |

Tous les membres développent et relisent au moins une fois.

## 2. Organisation Git

### Workflow : Git Flow

| Branche | Rôle |
| --- | --- |
| `main` | Version publiée, toujours stable |
| `develop` | Intégration et version de test |
| `feature/...` | Une branche par fonctionnalité, créée depuis `develop` |
| `release/...` | Préparation d'une version avant publication |
| `hotfix/...` | Correctif urgent créé depuis `main` |

### Outils
- **GitHub** : hébergement du dépôt
- **Issues** : une tâche = une issue assignée
- **Projects** : tableau Kanban (À faire / En cours / En review / Fait)
- **Pull Requests** : relecture avant fusion
- **GitHub Actions** : tests et déploiement automatiques

### Droits

| Membre(s) | Droit GitHub | Peut faire |
| --- | --- | --- |
| Sonny FERREIRA | Admin | Gérer les accès, les protections de branches et les paramètres du dépôt |
| Jules BOUSQUET, Quentin MONTREUIL | Write | Fusionner `develop` dans `main`, créer les tags et les releases |
| Romain JEAN, Eddy DUMONI, Lorenzo GUILLERMAZ, Noah DUBOEUF | Write | Créer des branches, pousser, ouvrir et relire des Pull Requests |

Personne, même l'administrateur, ne pousse directement sur `main` ou `develop` : tout passe par une Pull Request approuvée.

### Règles
- Aucun push direct sur `main` ni `develop` (branches protégées)
- Toute modification passe par une Pull Request vers `develop`
- Au moins 1 approbation par un autre membre avant fusion
- Branches : `feature/nom`, `fix/nom`, `hotfix/nom`, `release/vX.Y`
- Commits : `feat: ...`, `fix: ...`, `docs: ...`
- Versions numérotées : v1.0.0, v1.1.0, v2.0.0

## 3. Pratique en équipe

1. Créer ou prendre une issue
2. Créer sa branche depuis `develop`
3. Faire ses commits et pousser sa branche
4. Ouvrir une Pull Request vers `develop`
5. Un autre membre relit et approuve
6. Fusion dans `develop`, puis publication dans `main` par les responsables des versions

## 4. Rapport

### Ce qui a été mis en place
- Création du dépôt et de la branche `develop`, définie comme branche par défaut
- Protection de `main` et `develop` : Pull Request obligatoire, 1 approbation, suppression et force push interdits
- Rédaction de l'organisation du projet sur une branche dédiée (`docs/definition-projet`), en plusieurs commits et par plusieurs membres
- Fusion dans `develop` via une Pull Request relue et approuvée

### Difficultés rencontrées
- Prise en main des branches protégées : impossible de modifier directement `develop`, il faut systématiquement passer par une branche et une Pull Request
- Un membre ne peut pas approuver sa propre Pull Request : il faut coordonner l'équipe pour chaque relecture
- Le README a été modifié de nombreuses fois (taille de l'équipe, répartition des rôles, sections retirées puis réécrites) : l'historique des commits a permis de suivre et de retrouver chaque version
- Répartir le travail pour que chacun participe, alors que la majorité des modifications venait d'une seule personne

### Bilan
Le Git Flow et les règles de protection imposent une discipline, mais garantissent que `main` et `develop` restent stables et que chaque modification est relue. Les branches dédiées et les commits fréquents rendent l'historique lisible et permettent de revenir en arrière à tout moment. Pour la suite, l'objectif est que chaque membre réalise au moins un cycle complet : branche, commits, Pull Request et relecture.

- Mise en place du dépôt, de `develop` et des protections de branches
- Rédaction de l'organisation via plusieurs commits et une Pull Request
- Difficultés rencontrées : ...
- Bilan : ...
