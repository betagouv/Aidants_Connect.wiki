> But de ce document : présenter une première version des champs clés et de leur format.
> - Des ajustement sont bien sûr possible après concertation
> - Le nom des colonnes est flexible

Voir aussi [Modèle de donnée (code)](https://github.com/betagouv/Aidants_Connect_Carto/wiki/Mod%C3%A8le-de-donn%C3%A9e-(code))

# Champs clés

- [nom du lieu](#nom-du-lieu)
- [type de lieu](#type-de-lieu)
- adresse complète (en 1 ou plusieurs champs)
- itinérant ? si oui avec un champs libre pour indiquer les détails
- numéro de téléphone
- email
- site web
- horaires d'ouverture (accès public)
- services proposés
- labels: France Service, Aidants Connect, APTIC, ...

# Champs moins prioritaires

- description du lieu
- siret
- page facebook du lieu
- équipement à disposition
- public cible
- conditions d'accès (libre, adhérents, sur rendez-vous)
- tarif

# Détails des champs clés

## nom du lieu

|||
|-|-|
|Nom actuel du champ|`name`|
|Type de valeur|chaine de caractère|
|Exemple de valeur|`Médiathèque d'Oullins`|

## type de lieu

|||
|-|-|
|Nom actuel du champ|`type`|
|Type de valeur|chaine de caractère dans une seule colonne|
|Exemple de valeur|`Médiathèque d'Oullins`|

## adresse du lieu

|||
|-|-|
|Nom actuel du champ|`address_raw` pour l'adresse brute fournie dans le CSV<br/>|
|Type de valeur|chaine de caractère, dans une ou plusieurs colonnes|
|Exemple de valeur|`Médiathèque d'Oullins`|

# Questions en suspens

Si un lieu offre plusieurs services, comment avoir des public cibles/conditions d'accès/tarifs spécifiques au service ?

# Comment se passe l'import ?

1. CSV du fournisseur de donnée
2. Fichier de configuration pour mapper les colonnes du CSV avec les noms des champs définis dans la carto nationale
3. Import 