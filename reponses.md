# Réponses à l'atelier DevOps CI/CD

## Exercice 1

### a) À quoi sert un test automatisé ? Que vérifie le test « mentions » ?

Un test automatisé vérifie automatiquement qu'une fonctionnalité respecte un comportement attendu à chaque modification. Le test `mentions` vérifie les correspondances suivantes :

- une moyenne de 18 retourne `Excellent`;
- une moyenne de 16,5 retourne `Très bien`;
- une moyenne de 12 retourne `Assez bien`;
- une moyenne de 9,99 retourne `Non validé`.

Il protège aussi les seuils existants contre une régression.

### b) Pourquoi le dossier `dist/` est-il dans `.gitignore` ?

`dist/` contient les fichiers générés par le build. Il est donc reconstruit automatiquement à partir du code source et ne doit pas être versionné. Cela évite des fichiers dupliqués, obsolètes ou produits avec des machines différentes.

### c) Que fait `npm run build` ?

Cette commande exécute le script `scripts/build.js`. Le script supprime l'ancien dossier `dist/`, recrée les dossiers nécessaires, puis copie `index.html` et `src/notes.js` dans `dist/`.

## Exercice 2

### a) Sur quelle machine les tests sont-ils exécutés ? Faut-il que votre PC reste allumé ?

Les tests sont exécutés sur un runner Ubuntu hébergé par GitHub Actions. Le PC local n'a pas besoin de rester allumé.

### b) Quels sont les deux événements qui déclenchent ce pipeline ?

Le pipeline CI se déclenche lors d'un `push` sur `main` et lors d'une `pull_request` visant `main`.

### c) Combien de temps a duré le pipeline ? Pourquoi est-ce important qu'il reste court ?

La durée doit être relevée dans l'onglet Actions après chaque exécution : `____ minutes / ____ secondes`.

Un pipeline court donne un retour rapide aux développeurs, réduit les changements accumulés en attente de validation et maintient une meilleure boucle de rétroaction.

## Exercice 3

### a) Quel test a échoué, et quelle valeur était attendue ?

Dans le scénario du seuil `moy >= 13`, le test `mentions` échoue. Avec une moyenne de 12, il attendait `Assez bien`, mais l'implémentation modifiée ne satisfait plus le seuil 12 et retourne `Passable`.

### b) Quel problème cela pose-t-il pour l'équipe ?

Le bug peut être intégré à `main`, dégrader le comportement visible de l'application et impacter les futures fonctionnalités ou déploiements avant que quelqu'un ne détecte la régression.

### c) Pourquoi utiliser `git revert` plutôt que `git reset --hard` ?

`git revert` crée un nouveau commit qui annule le mauvais commit tout en conservant l'historique partagé. `git reset --hard` réécrit ou supprime l'historique local et peut poser des problèmes à tous les collaborateurs qui ont déjà récupéré les commits concernés.

## Exercice 4

### a) Qu'est-ce qu'une quality gate ? Quelles sont les deux conditions de la vôtre ?

Une quality gate est une barrière automatique et organisationnelle qui empêche une modification non vérifiée d'atteindre la branche protégée.

La règle configurée exige :

1. une Pull Request avec au moins une approbation;
2. la réussite du contrôle de statut `tests`.

Elle bloque aussi les force-push.

### b) Pourquoi ce mécanisme intéresse-t-il un chef de projet ?

Il garantit une traçabilité des modifications, un niveau minimum de revue et des validations techniques avant fusion. Cela réduit les risques, les régressions et les retards, tout en permettant de suivre qui approuve quoi.

### c) Pourquoi faut-il ajouter le test en même temps que la fonctionnalité ?

Le test documente immédiatement le comportement attendu et empêche une régression future. Une fonctionnalité sans test peut sembler terminée alors qu'elle n'est pas vérifiable de façon reproductible.

## Exercice 5

### a) À quoi servent les permissions `pages: write` et `id-token: write` ?

`pages: write` permet au workflow de publier un artefact sur GitHub Pages. `id-token: write` permet d'obtenir une identité temporaire OIDC utilisée de façon sécurisée par l'action de déploiement GitHub Pages.

### b) Pourquoi relancer `npm test` dans ce workflow avant de déployer ?

Cela constitue une vérification finale indépendante avant publication. Même si la CI a déjà testé une Pull Request, le workflow de déploiement revalide le code réellement fusionné dans `main`.

### c) Quelle est la différence entre `ci.yml` et `deploy.yml` ?

`ci.yml` exécute les tests et le build sur les pushes et Pull Requests afin de donner rapidement un retour et protéger les modifications. `deploy.yml` teste, construit, empaquette `dist/`, puis déploie sur GitHub Pages uniquement après un push dans `main`.

## Exercice 6

### a) Différence entre livraison continue et déploiement continu

Avec la livraison continue, chaque modification validée peut être mise en production, mais un humain déclenche ou approuve explicitement la mise en production. Avec le déploiement continu, une modification validée est automatiquement mise en production sans approbation humaine supplémentaire.

### b) Deux contextes où une validation humaine est préférable

- une mise en production liée à une campagne commerciale, une maintenance ou une période sensible;
- une évolution bancaire, médicale, réglementaire ou affectant des données personnelles, qui nécessite une validation métier ou sécurité.

## Tableau DORA

Mesurez les indications sur une période représentative, par exemple les quatre dernières semaines.

| Indicateur DORA | Mesure | Résultat observé |
|---|---|---|
| Fréquence de déploiement | Nombre de déploiements réussis / semaine | À mesurer |
| Lead time for changes | Temps entre le premier commit d'une modification et sa mise en production | À mesurer |
| Change failure rate | Déploiements ayant causé une régression / déploiements totaux | À mesurer |
| Mean time to recovery | Temps moyen entre l'échec détecté et son rétablissement | À mesurer |

## Configuration manuelle GitHub

Les éléments suivants ne peuvent pas tous être garantis uniquement par les fichiers du dépôt :

1. activer GitHub Pages avec **GitHub Actions** comme source;
2. protéger `main` avec Pull Request obligatoire, une approbation et le contrôle `tests`;
3. ajouter `B` comme relecteur dans l'environnement `github-pages`;
4. activer `Required reviewers` pour transformer le déploiement en livraison continue;
5. bloquer les force-push sur `main`.
