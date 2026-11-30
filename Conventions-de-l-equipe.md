\# Conventions de l'équipe



\## Branches (GitFlow)

\- `main` : version stable, publiée. Personne ne commite dessus directement.

\- `develop` : branche d'intégration. Tout y arrive par pull request.

\- `feature/<numéro>-<nom>` : une branche par tâche, créée depuis `develop` à jour.

\- `release/<version>` : préparation d'une version (par exemple `release/1.0.0`).

\- `hotfix/<nom>` : correction urgente d'un bug de la version publiée.



Jamais de `git push --force` : seulement `git push --force-with-lease`, sur sa propre branche, après un rebase.



\## Messages de commit (Conventional Commits)

Format : `type(portée): description`



Types : `feat`, `fix`, `docs`, `test`, `refactor`, `style`, `chore`, `ci`.



Exemples : `feat(export): export du classement en JSON`, `test(export): export JSON`.



Un commit = une modification logique (commits atomiques).



\## Pull requests et revues

\- Une PR vers `develop`, avec `Closes #<numéro>` et la mention de l'usage de l'IA.

\- Avant chaque commit : `pytest` et `ruff check .` doivent être verts.

\- Une revue = 1 approbation et un vrai commentaire sur une ligne du code.

\- On ne fusionne qu'après approbation et CI verte.



\## Activer les hooks

Les hooks refusent un message de commit mal formaté. À activer une fois après le clonage :



`git config core.hooksPath .githooks`

