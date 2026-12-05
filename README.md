# Work

Fichiers de travail de Johan pour ses missions chez Wivoo (groupe Wavestone) : préparations d'entretien client, outils d'entraînement, notes de mission.

## Contenu

| Dossier | Contenu |
|---|---|
| `Groupama Corail/` | Préparation de l'entretien avec l'équipe Wavestone sur Corail, le programme de migration data de Groupama : outil d'entraînement et liste de ce qu'il reste à compléter. |

## Organisation

- Un dossier par client ou par mission, nommé « Client Mission » (par exemple `Groupama Corail`).
- Chaque dossier a son propre README : l'objet, les fichiers, ce qu'il reste à faire.
- Noms de fichiers en lettres sans accents, chiffres, espaces, `-` et `_`, pour éviter les soucis de synchronisation entre GitHub, iCloud et macOS.

## Ouvrir les outils HTML

Les fichiers `.html` s'ouvrent directement dans un navigateur, sans installation.

- La progression et les valeurs saisies dans la page restent dans le navigateur utilisé : elles ne passent ni sur GitHub ni sur un autre appareil.
- Pour qu'une valeur soit permanente, la renseigner dans le bloc prévu en haut du script du fichier (par exemple `MES_CHIFFRES` dans `Groupama Corail/entrainement-corail.html`), puis committer.

## Synchronisation

Le dépôt est cloné dans iCloud Drive, dans `Work/Work repo`. Après une fusion sur GitHub, lancer `git pull` dans ce dossier pour récupérer les changements.
