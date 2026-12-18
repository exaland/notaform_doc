# Licences Notaform

Deux fournisseurs indépendants sont acceptés : une clé Gumroad **ou** une clé
LicenseGate suffit. Aucune synchronisation de ventes entre les deux services
n'est effectuée.

## Configuration intégrée

- Gumroad Product ID : `uIlL9eIh5uXjcB3yiKXzxw==`.
- LicenseGate User ID public : `a2a3d`.
- LicenseGate scope : `scoreflow` (respecter la casse, conservé après le renommage).

Dans Gumroad, activer le bloc « License key » du produit. Le client reçoit sa clé
sur sa page de téléchargement et son reçu. Dans LicenseGate, créer des licences
pour le compte indiqué et leur attribuer le scope `scoreflow`.

Documentation officielle :
[Gumroad](https://gumroad.com/help/article/76-license-keys),
[LicenseGate](https://docs.licensegate.io/getting-started),
[scope](https://docs.licensegate.io/restriction-options/scope).

Les deux paramètres LicenseGate peuvent être modifiés à la compilation :

```sh
cmake -S . -B build -DSCOREFLOW_LICENSEGATE_USER_ID=a2a3d -DSCOREFLOW_LICENSEGATE_SCOPE=scoreflow
cmake --build build --parallel 6
scripts/install-plugins.sh
```

Aucun jeton d'administration Gumroad/LicenseGate n'est nécessaire dans le plugin.
Le client utilise les points de vérification publics HTTPS, sans redirections.

## Activation dans le plugin

1. Choisir Gumroad ou LicenseGate dans la zone **Activation / Licence**.
2. Saisir la clé et cliquer **Activer**.
3. L'import reste accessible ; conversion, enregistrement et glisser-déposer MIDI
   sont débloqués après une réponse valide du fournisseur.
4. **Mémoriser dans le trousseau** enregistre la clé dans le trousseau macOS.
5. **Retirer la licence** désactive localement Notaform et supprime la clé
   mémorisée. Cette action ne révoque pas l'achat chez le fournisseur.

Les clés ne sont enregistrées ni dans le projet Logic/Ableton, ni dans les logs,
ni dans un fichier de préférences en clair. Le trousseau peut demander une
confirmation d'accès ou refuser la lecture entre applications/signatures ; dans
ce cas, ressaisir la clé dans le plugin. Les clés des deux fournisseurs ne sont
jamais envoyées à l'autre fournisseur. Les PDF ne sont pas transmis aux services
de licence.

La vérification s'exécute sur un fil séparé, jamais dans `processBlock()`.
Les instances d'un même module partagent leur gestionnaire. Un démarrage exige
une validation en ligne ; le résultat est valable une heure en mémoire, puis
vérifié à nouveau. Il n'y a pas de mode hors ligne persistant : une indisponibilité
du service bloque les nouvelles conversions et les exports jusqu'à activation.
L'audio de la piste continue de passer, même sans licence.

## Règles de validation

Gumroad : réponse HTTP 200, booléen `success=true`, produit exact, champs de
remboursement/contestation présents et faux. Un abonnement terminé ou impayé est
refusé ; une date de fin future n'est pas considérée comme déjà expirée.
`increment_uses_count=false` est toujours envoyé : cette version n'implémente pas
une limite de machines avec le compteur Gumroad.

LicenseGate : réponse HTTP 200, booléen `valid=true` **et** `result=VALID`.
Le compte et le scope configurés sont transmis. Les expirations, révocations et
restrictions sont gérées dans LicenseGate. La validation utilise HTTPS ; le mode
de challenge RSA de LicenseGate n'est pas implémenté.

Les réponses malformées, les types JSON incorrects et les erreurs réseau ne
peuvent pas activer le plugin. Une clé refusée n'est pas mémorisée comme valide.

## Vérification

```sh
build/PartitionMidiCheck_artefacts/Release/PartitionMidiCheck --licensing
build/PartitionMidiCheck_artefacts/Release/PartitionMidiCheck --locked
```

Le premier test utilise des réponses simulées pour vérifier les achats valides,
les remboursements/contestations, produits incorrects, expirations, mauvaises
réponses et erreurs réseau. Le second s'exécute sans licence active et vérifie
le blocage de conversion/export ainsi que le passage de l'audio. Il renvoie 77
si une licence est déjà active.

Une activation positive avec une véritable clé achetée/créée reste à effectuer
par l'éditeur dans l'interface. Les tests simulés ne prouvent pas la configuration
réelle du produit Gumroad ou l'existence des licences du compte LicenseGate.

Ce contrôle protège le plugin natif. Le moteur Python, sa CLI et l'interface web
restent des outils de développement distincts. Le build de développement utilise
le projet et `.venv`. Le [générateur d'installateur](INSTALLER.md) embarque un
moteur autonome pour le build destiné à l'installation.
