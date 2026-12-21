# Utiliser Notaform

## Installer sur Mac

La distribution actuelle cible les Mac Apple Silicon. Fermez Logic Pro et Ableton
Live, ouvrez le paquet `.pkg` Notaform fourni et suivez l’assistant avec un compte
administrateur. Relancez ensuite votre logiciel musical.

Le paquet contient le moteur de conversion, Audiveris et Java : aucune installation
Python séparée n’est nécessaire. Les plugins sont installés dans
`/Library/Audio/Plug-Ins/Components/` (AU) et
`/Library/Audio/Plug-Ins/VST3/` (VST3).


L’archive Windows actuelle contient les binaires mais pas le moteur de
reconnaissance adapté : la conversion sous Windows n’est pas encore prête.

## Activer la licence

1. Ouvrez Notaform dans votre logiciel musical.
2. En bas de la fenêtre, dans **Activation / Licence**, choisissez le fournisseur
   correspondant à votre achat : **Gumroad** ou **LicenseGate**.
3. Collez votre clé puis cliquez sur **Activer**.
4. Pour conserver la clé sur Mac, cochez **Mémoriser dans le trousseau**.

Une connexion Internet est nécessaire au démarrage pour valider la licence.
Une licence valide débloque la conversion, l’enregistrement et le glisser-déposer
MIDI. **Retirer la licence** supprime l’activation locale et la clé mémorisée,
sans annuler l’achat. Les partitions ne sont pas envoyées aux services de licence.

## Convertir dans Logic Pro

1. Enregistrez votre projet.
2. Sur une tranche audio ou instrument, ouvrez un emplacement **Audio FX**.
3. Sélectionnez **Audio Units → Notaform → Notaform**.
4. Importez ou déposez votre partition dans la fenêtre du plugin.
5. Cliquez sur **Convertir en MIDI** et attendez la fin du traitement.
6. Glissez le MIDI depuis le bouton du plugin vers l’arrangement, ou cliquez sur
   **Enregistrer le MIDI…**, puis importez le fichier enregistré.
7. Affectez un instrument logiciel aux pistes et vérifiez les notes.

Notaform est un effet audio utilitaire : il ne produit pas de son lui-même.

## Convertir dans Ableton Live

1. Dans les réglages des plugins, activez les VST3 si nécessaire et relancez l’analyse.
2. Dans **Plug-ins / VST3**, chargez **Notaform** sur une piste audio ou après
   l’instrument d’une piste MIDI.
3. Importez votre partition et cliquez sur **Convertir en MIDI**.
4. Déposez le résultat dans une zone de pistes MIDI de l’arrangement.
5. Pour conserver toutes les parties, vous pouvez aussi enregistrer le MIDI puis
   importer ce fichier. Un dépôt sur un clip existant peut cibler une seule piste.
6. Choisissez les instruments des pistes obtenues.

## Retrouver et vérifier le résultat

Les conversions du plugin sont conservées dans
`~/Library/Partition MIDI/Conversions/`. Le chemin du dernier MIDI est mémorisé
dans le projet. Fermer la fenêtre laisse la conversion continuer ; retirer le
plugin l’annule.

Écoutez le résultat et contrôlez les rythmes, altérations, liaisons, reprises et
transpositions. La séparation des pistes dépend des parties reconnues ; les deux
portées d’un piano peuvent devenir deux parties. Aucune préécoute sonore ni
lecture synchronisée au transport n’est intégrée.

## Symboles d’accords et PDF scannés

- **Symboles d’accords** (Bm7, Gmaj7, D/F#…) : lorsque le MusicXML les contient
  (ou en texte lisible comme accord), Notaform crée une piste séparée
  **Accompagnement** : basse (fondamentale ou basse de l’accord barré) et
  accord plaqué, tenu jusqu’à l’accord suivant. L’option `--no-chords` la
  désactive. La reconnaissance optique des symboles depuis un PDF reste non
  garantie : vérifiez-les dans MusicXML.
- **PDF scannés** : détectés automatiquement, les pages sont normalisées
  (300 dpi, niveaux de gris) avant reconnaissance (`--scan on|off|auto`). Le
  résultat dépend de la qualité du scan et doit être relu.

## Résoudre les problèmes courants

| Problème | Action |
| --- | --- |
| Le plugin n’apparaît pas dans Logic | Relancez Logic, puis recherchez Notaform dans le gestionnaire de modules et relancez son analyse. |
| Le VST3 n’apparaît pas dans Live | Vérifiez les réglages VST3 et relancez l’analyse des plugins. |
| Conversion ou export bloqué | Vérifiez le fournisseur, la clé et la connexion Internet, puis réactivez la licence. |
| Le trousseau refuse l’accès | Ressaisissez la clé dans le plugin. |
| Le MIDI reste silencieux | Affectez un instrument logiciel à la piste MIDI importée. |
| Notes ou rythmes incorrects | Corrigez la partition reconnue ou le MIDI. Si vous disposez du MusicXML original, importez-le directement. |
