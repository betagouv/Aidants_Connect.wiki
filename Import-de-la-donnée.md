## Contexte

## Expliquer les étapes

1. Télécharger le jeu de donnée (dataset) dans le dossier data
2. Si le dataset n'est pas au format csv, le transformer
3. Créer dans le même dossier un fichier de config.json qui va définir la configuration de l'import des lieux (marche seulement pour des lieux uniquement, pas encore pour des lieux qui ont des services)
4. Créer une nouvelle entrée `DataSource` dans la base de donnée, avec les champs du config.json
5. Lancer la management commande d'import du dataset (en mettant l'id de la datasource créée à l'étape précedente)

## Statistiques

|Date|Nombre de datasets|Nombre de lieux|
|---|---|---|
|2020-04-28|2|1376|
|2020-05-05|8|2246|