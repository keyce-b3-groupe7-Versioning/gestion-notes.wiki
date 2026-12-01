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

### Incident 4 – Commit perdu après un git reset --hard

- **Date :** 01/12/2026
- **Responsable :** Wilfried Kammadam (KammadamWilfried)
- **Constat :** après avoir créé le commit `0b3a55f` contenant la procédure de gestion des incidents dans `CONTRIBUTING.md`, j'ai exécuté `git reset --hard HEAD~1`. Le commit a disparu de l'historique visible de la branche. Cependant, il était toujours référencé dans le reflog de Git.

- **Commandes utilisées :**

```bash
git reset --hard HEAD~1
git log --oneline -2
git reflog -5
git reset --hard 0b3a55f
git log --oneline -2
git status
git push -u origin docs/incidents-wilfried
```

**Extrait réel du reflog avant la récupération :**

```text
c07723b (HEAD -> docs/incidents-wilfried, origin/develop, develop) HEAD@{0}: reset: moving to HEAD~1
0b3a55f HEAD@{1}: commit: docs(contributing): procédure en cas d'incident
c07723b (HEAD -> docs/incidents-wilfried, origin/develop, develop) HEAD@{2}: checkout: moving from develop to docs/incidents-wilfried
c07723b (HEAD -> docs/incidents-wilfried, origin/develop, develop) HEAD@{3}: pull --ff-only origin develop: Fast-forward
eb23dd2 HEAD@{4}: checkout: moving from release/1.0.0 to develop
```

- **Correction :** utilisation de `git reflog` pour retrouver le commit `0b3a55f`, puis récupération avec `git reset --hard 0b3a55f`. Le fichier `CONTRIBUTING.md` a été restauré et vérifié. La documentation de la procédure a été proposée dans la PR #49 vers `develop` (CI réussie, approbation en attente).

- **Leçon :** avant de paniquer après un `git reset --hard`, consulter `git reflog`. Cette commande permet de retrouver les anciennes positions de `HEAD` et de récupérer un commit encore disponible.

### Incident 5 – Mauvais commit déjà poussé sur GitHub

- **Date :** 01/12/2026
- **Responsable :** Wilfried Kammadam (KammadamWilfried)
- **Constat :** une mauvaise version (`9.9.9`) a été enregistrée dans `gestion_notes/__init__.py` à la place de la version correcte `1.0.1`. Le commit `457fe8f` a ensuite été poussé sur GitHub. Il fallait annuler cette modification sans réécrire l'historique partagé.

- **Commandes utilisées :**

```bash
grep -n version gestion_notes/__init__.py pyproject.toml
git diff -- gestion_notes/__init__.py
git commit -am "chore: version 9.9.9"
git push
git revert HEAD --no-edit
grep -n version gestion_notes/__init__.py pyproject.toml
git log --oneline -4
git push
```

- **Correction :** utilisation de `git revert HEAD --no-edit`, qui a créé le commit `aed35c2` pour annuler le mauvais commit `457fe8f`. Les deux fichiers indiquaient de nouveau la version `1.0.1`. Le correctif a été poussé normalement, sans utiliser `git push --force`. La PR #49 documente également cette procédure ; CI réussie, approbation en attente.

- **Leçon :** lorsqu'un mauvais commit a déjà été poussé sur un dépôt distant, utiliser `git revert` pour créer un nouveau commit qui annule les modifications. Ne pas réécrire l'historique partagé avec `git reset --hard` suivi d'un push forcé.
