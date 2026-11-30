# Journal des incidents



Chaque membre raconte ses incidents avec le modèle ci-dessous.



## Modèle d'incident



- **Date :**

- **Responsable :**

- **Constat :** (ce qui s'est passé)

- **Commandes utilisées :**

- **Correction :** (numéro d'issue, numéro de PR, version publiée)



## Incidents



### Incident 1 – Tag v1.0.0 posé avant la fusion de la release



- **Date :** 30/11/2026

- **Responsable :** Dominique Baana Mengue

- **Constat :** la fusion de la PR #37 (release/1.0.0 vers main) a été refusée faute d'approbation, mais le tag v1.0.0 a quand même été posé et poussé, sur l'ancien main (version 0.9.0).

- **Commandes utilisées :** `git tag -d v1.0.0`, `git push origin --delete v1.0.0`, puis `git tag` et `gh release list` pour vérifier qu'il ne restait ni tag ni release.

- **Correction :** après l'approbation, vérification de `gh pr view 37 --json state` (MERGED) et de `git log` sur main, puis tag v1.0.0 reposé au bon endroit. Release v1.0.0 publiée.

- **Leçon :** lancer les commandes une par une et ne poser un tag qu'après avoir vérifié la fusion.



### Incident 2 – Site non publié lors de la release 1.0.0



- **Date :** 30/11/2026

- **Responsable :** Dominique Baana Mengue

- **Constat :** au push du tag v1.0.0, le workflow « Site » a échoué avec `HttpError: Not Found (404)`, parce que GitHub Pages n'était pas activé dans les paramètres du dépôt.

- **Commandes utilisées :** `gh run view <id> --log-failed` (diagnostic), `gh api -X POST repos/keyce-b3-groupe7-Versioning/gestion-notes/pages -f build_type=workflow` (activation de Pages avec la source GitHub Actions), `gh run rerun <id>` (relance).

- **Correction :** site en ligne sur https://keyce-b3-groupe7-versioning.github.io/gestion-notes/

- **Leçon :** vérifier les paramètres du dépôt (Pages, environnements) avant la première release.

