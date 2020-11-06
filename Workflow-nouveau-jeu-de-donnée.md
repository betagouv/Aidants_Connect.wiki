**Prérequis : avoir défini un modèle de donnée au format schema.json**
- v1 du modèle de donnée accessible [ici](https://github.com/betagouv/Aidants_Connect_Carto/blob/table-schema-json/data/schema/schema.json)
- documentation générale sur Table Schema [ici](https://github.com/betagouv/Aidants_Connect_Carto/wiki/Introduction-%C3%A0-Table-Schema)

**Etape 1 : Réception du jeu de données du fournisseur de données**
- le jeu de données doit être au format `csv`

**Etape 2 : Création d’un fichier de correspondance (jeu de donnée —> modèle de donnée)**
- le fichier de correspondance sera au format `csv`
- exemple de fichier de correspondance [ici](https://github.com/betagouv/Aidants_Connect_Carto/blob/table-schema-json/data/hub_francilin/hub_francilin_import_config.csv)
- 3 colonnes : 
  - `modele` : tous les champs du modèle de donnée
  - `fichier` : les champs correspondants (si ils existent) dans le jeu de donnée reçu
  - `commentaire` : texte libre pour détailler (si besoin) le format du champs en entrée, ou les raisons pour lesquels ce champs n'est pas exploitable (e.g. trop de valeurs, champs présent mais vide, etc)

**Etape 3 : Script pour transformer le jeu de donnée en jeu de donnée au bon format**
- Ce script fait appel à des API externes (Base Adresse Nationale, OpenStreetMap) pour proprifier/homogénéiser le jeu de données en entrée
- `python manage.py transform_data_set_csv` en spécifiant le jeu de données et le fichier de correspondance
```
// Exemples d'usage
python manage.py transform_data_set_csv --data_set data/hub_abc/hub_abc_data_set.csv --config data/hub_abc/hub_abc_import_config.csv
python manage.py transform_data_set_csv --data_set data/hub_abc/hub_abc_data_set.csv --config data/hub_abc/hub_abc_import_config.csv --seperateur ";"
```

**Etape 4 : Import du jeu de données dans l'outil de cartographie nationale**

- https://carto.aidantsconnect.beta.gouv.fr/
- ApiViz
- ...

**Etape 5 : Partage du jeu de données en open data**

TBD
