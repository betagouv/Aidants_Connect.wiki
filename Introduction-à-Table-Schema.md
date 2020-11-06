# Table Schema

https://schema.data.gouv.fr/

## Guides

Etalab: Créer des schémas de données
- https://guides.etalab.gouv.fr/producteurs-schemas/

Spec
- https://specs.frictionlessdata.io/table-schema/

## Outils

### Création d'un modèle de donnée

Template de départ pour les dépôts contenant un schéma Table Schema
- https://github.com/etalab/tableschema-template

### Validation d'un modèle de donnée

Validata
- https://go.validata.fr/
- https://validata.etalab.studio/

Goodtables
- http://docs.goodtables.io/index.html

Etalab csv-gg (create forms from Table Schemas and let users create valid CSV rows)
- https://csv-gg.etalab.studio/
- https://github.com/etalab/csv-gg

Frictionless (package Python)
- https://pypi.org/project/frictionless/
```
frictionless validate --source-type schema data/schema/schema.json
frictionless validate --schema data/schema/schema.json data/schema/exemple-valide.csv
```

## Exemples de modèles de données (schema.json)

- https://github.com/etalab/schema.data.gouv.fr/tree/master/aggregateur/data
- https://github.com/etalab/schema-stationnement
- https://git.opendatafrance.net/scdl/marches-publics/-/blob/master/schema.json