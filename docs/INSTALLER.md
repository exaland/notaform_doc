# Générer l'installateur macOS

Depuis la racine du projet :

```sh
./scripts/build-installer.sh --with-audiveris /Applications/Audiveris.app
```

Le résultat est un fichier `Notaform-VERSION-macOS-arm64-DATE.pkg` dans
`output/installer/`. Le script génère le paquet, sans l'installer.
Il fonctionne avec le Bash 3.2 livré sur macOS et cible les Mac Apple Silicon.

## Contenu

- `/Library/Audio/Plug-Ins/Components/Notaform.component` pour Logic.
- `/Library/Audio/Plug-Ins/VST3/Notaform.vst3` pour Ableton.
- `/Library/Application Support/Notaform/Engine/` : moteur Python autonome,
  avec music21 et les dépendances collectées par PyInstaller.
- Documentation, icône et textes de licences des dépendances.
- `/Library/Application Support/Notaform/Audiveris.app`, toujours inclus avec Java.

L'ordinateur destinataire n'a pas besoin du dossier de développement, de Xcode,
d'une installation Python, Java ou Audiveris : toutes les dépendances sont incluses.
La compilation échoue si Audiveris ou son Java intégré est absent.
Les clés Gumroad/LicenseGate des acheteurs ne font pas partie du paquet.

L'installation est commune aux utilisateurs du Mac et nécessite des droits
administrateur. Fermer Logic/Ableton avant l'installation, puis les relancer.
Si une version de développement est installée dans `~/Library/Audio/Plug-Ins`,
la déplacer hors de ce dossier pour éviter qu'elle prenne le pas sur la version
installée dans `/Library/Audio/Plug-Ins`. Le paquet ne modifie pas ces copies
utilisateur et ne supprime pas les résultats de conversion ou les clés du trousseau.
Les anciennes copies système `ScoreFlow.component` et `ScoreFlow.vst3` appartenant
à ce produit sont archivées dans `/Library/Application Support/Notaform/Plugin Backups/`.

## Prérequis sur le Mac de compilation

Xcode et ses outils de ligne de commande, CMake, Git, Python 3.9 ou supérieur.
Le script crée `.venv` si besoin et installe les dépendances et PyInstaller 6.16.0.
Il utilise JUCE 8.0.12. La première exécution requiert Internet.
Les compilations du paquet sont séparées dans `build/installer/` ; le repli vers
le moteur du dossier de développement y est désactivé.

```sh
# Paquet complet (Audiveris source dans /Applications par défaut) :
./scripts/build-installer.sh

# Destination personnalisée :
./scripts/build-installer.sh --output-dir "$HOME/Desktop/Notaform" --with-audiveris /Applications/Audiveris.app

# Réutiliser exactement la compilation précédente :
./scripts/build-installer.sh --skip-build --with-audiveris /Applications/Audiveris.app

# Aide complète :
./scripts/build-installer.sh --help
```

`PACKAGING_PYTHON` permet de choisir un autre interpréteur Python de compilation.
`SCOREFLOW_LICENSEGATE_USER_ID` et `SCOREFLOW_LICENSEGATE_SCOPE` définissent la
configuration publique intégrée au plugin. Changer ces valeurs exige une nouvelle
compilation, sans `--skip-build`.

## Signature

Par défaut, les plugins et le moteur sont signés localement, et le `.pkg` n'est
pas signé avec un certificat Apple de distribution.

Pour utiliser les certificats déjà présents dans le trousseau du Mac :

```sh
APP_SIGN_IDENTITY='Developer ID Application: Votre nom (TEAMID)' \
INSTALLER_SIGN_IDENTITY='Developer ID Installer: Votre nom (TEAMID)' \
./scripts/build-installer.sh --with-audiveris /Applications/Audiveris.app
```

L'application Audiveris incluse conserve sa propre signature. Le script ne réalise
pas la notarisation et ne contacte pas le service notarial Apple. La signature
avec de vrais certificats et la notarisation restent à effectuer avant diffusion
publique. La génération testée ici est sans certificats de distribution.

## Vérification réalisée

Le paquet a été généré, puis extrait avec `pkgutil --expand-full`, sans installation.
Le moteur extrait a été lancé depuis `/tmp`, avec `PYTHONPATH` supprimé, via un
chemin contenant des espaces. Une conversion MusicXML à deux instruments a
conservé les hauteurs, durées et noms accentués ; le fichier source avait lui
également un nom accentué. Le PDF de référence a aussi été converti avec le
moteur et l’Audiveris extraits du paquet. L’annulation du moteur gelé a été
vérifiée. Les signatures locales des deux plugins extraits ont été vérifiées. L'installation sur un autre Mac et les essais dans les hôtes
restent distincts de cette vérification du contenu du paquet.
