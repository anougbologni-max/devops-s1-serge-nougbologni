
# Charte de collaboration

## 1. Convention de nommage des branches

Les branches doivent suivre une convention de nommage claire afin de faciliter l'identification des travaux.

- `main` : branche principale contenant les versions validées du projet.
- `feature/nom-fonctionnalite` : ajout d'une fonctionnalité.
- `fix/nom-correction` : correction d'une anomalie.
- `docs/nom-documentation` : modification de la documentation.

Les noms doivent être explicites, courts et écrits en minuscules, sans espaces ni accents.

## 2. Règles de commits

Chaque commit doit correspondre à une modification cohérente et limitée.

Les messages de commit doivent être explicites et commencer par un préfixe :

- `feat:` pour une nouvelle fonctionnalité.
- `fix:` pour une correction.
- `docs:` pour la documentation.
- `refactor:` pour une restructuration du code.
- `test:` pour les tests.

Exemples :
- `docs: ajouter le README du projet`
- `docs: définir les règles de collaboration`

Un commit doit être atomique, c'est-à-dire contenir une seule unité logique de modification.

## 3. Critères de revue

Avant toute fusion dans `main`, les changements doivent être examinés par un autre contributeur.

La revue vérifie :
- La conformité aux exigences du projet.
- La clarté et la qualité des modifications.
- La cohérence des messages de commit.
- L'absence de fichiers inutiles ou d'informations sensibles.
- Le bon fonctionnement des éléments modifiés.

Les remarques doivent être corrigées avant validation.

## 4. Traitement des conflits

En cas de conflit :
1. Identifier les fichiers concernés avec `git status`.
2. Ouvrir les fichiers et examiner les modifications concurrentes.
3. Conserver ou combiner les changements pertinents.
4. Supprimer les marqueurs de conflit.
5. Tester et vérifier les fichiers corrigés.
6. Ajouter les fichiers résolus avec `git add`.
7. Terminer l'opération de fusion avec `git commit`, si nécessaire.

Aucun conflit ne doit être ignoré ou résolu sans vérification.

## 5. Definition of Done (DoD)

Une tâche est considérée comme terminée lorsque :
- Les modifications répondent aux exigences définies.
- Les fichiers sont correctement nommés et organisés.
- Les commits sont explicites et atomiques.
- Les changements ont été relus et validés.
- Aucun conflit non résolu ne subsiste.
- La fusion dans `main` est effectuée.
- Le dépôt distant est synchronisé.
- Les vérifications nécessaires ont été réalisées.

## 6. Processus de collaboration

Chaque contributeur doit travailler sur une branche dédiée à sa tâche.

Le processus de travail suit les étapes suivantes :

1. Récupérer les dernières modifications de la branche principale.
2. Créer une branche adaptée à la tâche.
3. Réaliser les modifications nécessaires.
4. Effectuer des commits atomiques avec des messages explicites.
5. Présenter les modifications pour revue.
6. Corriger les éventuelles observations.
7. Fusionner les changements validés dans `main`.

## 7. Validation avant fusion

Avant toute fusion dans la branche principale, les conditions suivantes doivent être respectées :

- La branche de travail doit être à jour avec les dernières modifications de `main`.
- Les modifications doivent être examinées par un autre contributeur.
- Les observations issues de la revue doivent être traitées.
- Les éventuels conflits doivent être résolus.
- Le dépôt doit être dans un état cohérent et sans erreur.

La fusion est autorisée uniquement après validation de ces conditions.
