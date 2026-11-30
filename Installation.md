\# Installation



\## 1. Installer les outils

Dans Git Bash, ces trois commandes doivent afficher un numéro de version :



```

git --version

python --version

gh --version

```



S'il en manque un :

\- Git : https://git-scm.com

\- Python : https://python.org (cocher « Add python.exe to PATH »)

\- GitHub CLI (gh) : https://cli.github.com



\## 2. Configurer Git et GitHub

```

git config --global user.name "Prénom Nom"

git config --global user.email "adresse e-mail du compte GitHub"

gh auth login

```



\## 3. Cloner le projet

```

git clone https://github.com/keyce-b3-groupe7-Versioning/gestion-notes.git

cd gestion-notes

```



\## 4. Créer l'environnement virtuel et installer

```

python -m venv .venv

source .venv/Scripts/activate

pip install -e ".\[dev]"

git config core.hooksPath .githooks

```



\## 5. Lancer les tests et le programme

```

pytest

python -m gestion\_notes donnees/exemple.csv

```

Options : `--export FICHIER` (CSV), `--json FICHIER` (JSON), `--tri nom|moyenne`.

