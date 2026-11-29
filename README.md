# Site documentaire KEPAR

Ce dépôt contient un site de présentation du Business Model Canvas et du prévisionnel financier de KEPAR, construit avec **Jupyter Book** et des pages Markdown.

## Organisation

```text
KEPAR_site/
├── _config.yml
├── _toc.yml
├── index.md
├── bmc.md
├── hypotheses.md
├── plan_financement.md
├── compte_resultat.md
├── tresorerie.md
├── risques.md
├── requirements.txt
├── _static/
│   └── custom.css
└── .github/
    └── workflows/
        └── deploy.yml
```

Le site contient sept pages : une page d'accueil, le BMC et les cinq pages de travail financier (hypothèses, plan de financement, compte de résultat, trésorerie et risques).

## Modifier avant publication

1. Ouvrir `_config.yml`.
2. Remplacer `VOTRE-PSEUDO/VOTRE-DEPOT` par le nom réel du dépôt GitHub.
3. Modifier les montants et hypothèses directement dans les fichiers `.md`.
4. Enregistrer les modifications et les envoyer sur GitHub.

## Construire le site en local

Installer Python, puis dans le dossier du projet :

```bash
python -m pip install -r requirements.txt
jupyter-book build .
```

Le site généré se trouve dans `_build/html/`.

## Publication sur GitHub Pages

1. Créer un dépôt GitHub, par exemple `kepar-business-plan`.
2. Ajouter tous les fichiers de ce dossier à la racine du dépôt.
3. Dans GitHub : **Settings → Pages → Build and deployment → Source**, choisir **GitHub Actions**.
4. Envoyer les fichiers sur la branche `main`. Le workflow `.github/workflows/deploy.yml` construit et publie le site.

Si le dépôt est un dépôt de projet (et non `pseudo.github.io`), l'URL sera généralement :
`https://VOTRE-PSEUDO.github.io/kepar-business-plan/`

## Important — statut des chiffres

Les montants de ce site sont des **hypothèses de travail**, et non des devis, contrats, financements acquis ou résultats comptables. Ils devront être ajustés avec les devis, les conditions réelles de souscription et l'avis d'un professionnel comptable.
