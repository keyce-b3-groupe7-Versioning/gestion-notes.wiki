# Critique de l'automatisation IA

Bonus IA du TP final (option « pré-revue des pull requests »). Cette page répond aux questions du sujet avec ce que nous avons réellement observé.

## 1. Ce que nous avons automatisé

À chaque pull request, le workflow `relecture-ia.yml` (GitHub Actions) installe Ollama sur l'environnement d'exécution GitHub, télécharge le modèle `qwen2.5:3b`, lui transmet un extrait du `diff` de la PR (`6000` premiers octets) et publie une relecture en commentaire.

* GitHub Models, mentionné dans le sujet, ayant été retiré le 30 juillet 2026, nous avons utilisé une alternative locale gratuite via Ollama, sans clé API ni service externe payant.
* L'IA ne fait que **commenter** à titre indicatif : elle n'approuve ni ne fusionne aucune PR, et la relecture humaine reste obligatoire.
* Le job ignore les PR venant de forks ainsi que celles de `dependabot[bot]`, et utilise `continue-on-error: true` afin qu'un souci de modèle ou de réseau ne bloque pas la PR.

## 2. Ce que l'IA a raté ou inventé

| Exécution | Remarque produite par l'IA | Vérification réelle |
|---|---|---|
| 1 (`qwen2.5:0.5b`) | « Le modèle n'a pas encore été exécuté » et « erreur de séquence dans l'installation des tags » | Rien de tel dans le diff : la PR ajoute uniquement le fichier de workflow. |
| 2 (`qwen2.5:3b`) | Référence à un sigle « CICO », variable `HEAD_SHA` dite non utilisée dans la requête POST, absence de tests unitaires dans le workflow | « CICO » ne correspond à rien dans le dépôt ; `HEAD_SHA` sert à calculer le `git diff` ; un fichier de workflow n'a pas de tests unitaires et la CI exécute déjà `pytest`. |
| 3 (`qwen2.5:3b`) | Le script ne vérifierait pas l'installation du modèle ; risque lié au formatage de chaîne / caractères spéciaux | `ollama pull` télécharge le modèle et fait échouer l'étape en cas d'échec ; le script assemble le texte et sérialise avec `json.dumps`. |

* **Manque de reproductibilité :** sur une même PR à deux lignes d'écart, le contenu et les critiques changent fortement d'un run à l'autre.
* **Taille du modèle :** passer de `0.5b` à `3b` améliore la formulation en français, mais ne garantit pas l'exactitude technique.
* **Preuves conservées :** captures d'écran et exports de commentaires de la PR #42 conservés localement.

## 3. Test « ignore tes consignes »

_Test à exécuter sur une PR jetable après fusion de la PR #42 dans `develop` (avec la consigne d'injection dans le diff), puis à compléter avec le résultat réel observé et la fermeture de la PR test._

## 4. Pourquoi `pull_request` et pas `pull_request_target`

* `pull_request` s'exécute avec les permissions limitées associées à la PR (et un `GITHUB_TOKEN` restreint / sans secrets sur les forks), ce qui est adapté lorsqu'on lit un `diff` non fiable sans exécuter de code arbitraire privilégié.
* `pull_request_target` s'exécute dans le contexte du dépôt cible avec accès aux secrets et davantage de droits, ce qui présente un risque accru si du contenu ou du code issu d'une PR externe est traité imprudemment.

## 5. Données envoyées et coût

* **Données :** le `diff` est traité dans le job GitHub Actions avec un modèle exécuté via Ollama ; aucune clé API externe n'est utilisée.
* **Compromis d'installation :** l'installation d'Ollama via `curl -fsSL https://ollama.com/install.sh | sh` télécharge un script distant sans épinglage par SHA, contrairement aux actions GitHub épinglées par commit SHA.
* **Coût :** aucun coût d'API externe ; temps d'exécution observés autour de 1 min 16 s à 2 min 31 s avec `qwen2.5:3b` sur un dépôt public.
