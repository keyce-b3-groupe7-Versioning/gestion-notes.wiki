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

### Incident 3 – Erreur illisible si le fichier CSV est introuvable (correctif 1.0.1)

- **Date :** 30/11/2026 – 01/12/2026
- **Responsables :** Belinda (diagnostic, test, correction) ; Dominique (version, PR, tag, report). Tâche initialement prévue pour Leonora, reprise car son PC était en panne et elle n'avait plus accès à son compte.
- **Constat :** `python -m gestion_notes fichier_inexistant.csv` affichait un traceback Python au lieu d'un message clair.
- **Commandes utilisées :** `git switch -c hotfix/1.0.1` depuis main, test ajouté dans `tests/test_cli.py`, correction dans `__main__.py`, passage en version 1.0.1, `git tag -a v1.0.1`, `git push origin v1.0.1`.
- **Correction :** issue #40, PR #44 (vers main), PR #47 (report dans develop), version v1.0.1 publiée.
