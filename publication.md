# Publier sur Read the Docs

Le dépôt contient une configuration Sphinx avec MyST pour lire les pages Markdown.
Le fichier `.readthedocs.yaml`, à la racine, indique comment construire ce manuel.

## Prévisualiser localement

Depuis la racine du dépôt :

```sh
python3 -m venv .venv-docs
.venv-docs/bin/pip install -r docs/requirements.txt
.venv-docs/bin/sphinx-build -W --keep-going -b html docs docs/_build/html
open docs/_build/html/index.html
```

## Mettre en ligne

1. Enregistrez et poussez les fichiers de documentation et `.readthedocs.yaml`
   dans votre dépôt Git distant.
2. Dans votre compte Read the Docs, importez ce dépôt comme projet.
3. Sélectionnez la branche contenant ces fichiers et lancez la construction.
4. Consultez le journal de construction en cas d’erreur, puis ouvrez le site généré.

Les constructions utilisent `docs/requirements.txt` ; elles n’ont pas besoin du
moteur musical, de JUCE ou d’Audiveris. Après modification du manuel, poussez les
changements et vérifiez qu’une nouvelle construction réussit.
