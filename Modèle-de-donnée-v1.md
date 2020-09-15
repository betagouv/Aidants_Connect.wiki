> But de ce document : présenter une première version des champs clés et de leur format.
> - Des ajustement sont bien sûr possible après concertation
> - Le nom des colonnes est flexible

Voir aussi [Modèle de donnée (code)](https://github.com/betagouv/Aidants_Connect_Carto/wiki/Mod%C3%A8le-de-donn%C3%A9e-(code))

# Champs clés

- [nom du lieu](#nom-du-lieu)
- [type de lieu](#type-de-lieu)
- [adresse complète du lieu](#adresse-du-lieu)
- [contact : téléphone](#contact--telephone)
- [contact : email](#contact--email)
- [contact : site web](#contact--site-web)
- horaires d'ouverture (accès public)
- services proposés
- labels: France Service, Aidants Connect, APTIC, ...

# Champs moins prioritaires

- description du lieu
- siret
- itinérant ? si oui avec un champs libre pour indiquer les détails
- [contact : page facebook](#contact--page-facebook)
- équipement à disposition
- public cible
- conditions d'accès (libre, adhérents, sur rendez-vous)
- tarif

# Détails des champs clés

## nom du lieu

|Nom actuel du champ|Type de valeur|Exemples de valeur|
|-|-|-|
|`name`|chaine de caractère libre|- `Médiathèque d'Oullins`|

## type de lieu

|Nom actuel du champ|Type de valeur|Exemples de valeur|Toutes les valeurs possibles actuellement|
|-|-|-|-|
|`type`|chaine de caractère, avec mapping|- `epn`|- Centre social<br>- Organisme de sécurité sociale (CAF, CPAM, CARSAT, MSA...)<br>- Tiers-lieu & coworking, FabLab<br>- Association<br>- Maison de quartier<br>- Point Information Médiation Multi Services (PIMMS)<br>- Maison de Service au Public (MSAP)<br>- Bibliothèque - Médiathèque<br>- Organisme de formations<br>- Pôle Emploi<br>- Commune (Ville, CCAS, Centre Culturel...)<br>- Intercommunalité (EPCI)<br>- Administration - Collectivité territoriale<br>- Département (UTPAS, MDS, MDSI, UTAS...)<br>- Préfecture, Sous-Préfecture<br>- Autre, Inconnu|

## adresse du lieu

|Nom actuel du champ|Type de valeur|Exemple de valeur|
|-|-|-|
|- `address_raw` (champ pour l'adresse brute fournie dans le CSV)<br>- `address_housenumber`, `address_street`, `address_postcode`, `address_citycode`, `address_city`, `address_departement_code`, `address_departement_name`, `address_region_name`, `latitude`, `longitude` (champs renvoyés par [l'API Adresse](https://adresse.data.gouv.fr/))|chaine de caractère, dans une ou plusieurs colonnes, avec post-processing|- `25 rue Paul Persil 47120 DURAS`<br>- `2`, `Av. de la résistance`, `47550`, `Boé`|

## contact : téléphone

|Nom actuel du champ|Type de valeur|Exemples de valeur|
|-|-|-|
|- `contact_phone_raw` (champ pour l'adresse brute fournie dans le CSV)<br>-|chaine de caractère avec post-processing|- ``|

## contact : email

|Nom actuel du champ|Type de valeur|Exemples de valeur|
|-|-|-|
|`contact_email`|chaine de caractère au format email|- `mairie-stmartin-bois@wanadoo.fr`|

## contact : site web

|Nom actuel du champ|Type de valeur|Exemples de valeur|
|-|-|-|
|`contact_website_url`|chaine de caractère au format url|- `https://www.mairie-begles.fr/accueil-jeunesse/`|

# Détails des champs secondaires

## contact : page facebook

|Nom actuel du champ|Type de valeur|Exemples de valeur|
|-|-|-|
|`contact_facebook_url`|chaine de caractère au format url|- `https://www.facebook.com/lacali.jeunesse`|

> Il y a aussi `contact_twitter_url` et `contact_youtube_url`. Vous avez un autre lien à rajouter ? dites-le nous !

# Questions / réponses

## chaine de caractère avec mapping ?

Le champ doit rentrer dans une liste prédéfinie.

Il est possible de ne pas avoir exactement le même nom, pour cela un fichier de mapping sera disponible pour rattacher le nom à une des valeur de la liste.

Exemples : 
- type de lieu : `Espace de coworking` dans le csv --> mapping --> `Tiers-lieu & coworking, FabLab` dans la carto nationale

## chaine de caractère dans une ou plusieurs colonnes ?

Exemples : 
- adresse du lieu dans une colonne : `adresse du lieu` dans le csv
- adresse du lieu dans plusieurs colonnes : `Adresse postale`, `Code postal` et `Ville` dans le csv

## chaine de caractère avec post-processing ?

Le champ va être ensuite processé par l'application, en utilisant un script ou une API externe, afin de récupérer d'avantage d'informations.

Exemples : 
- adresse du lieu : 

## Questions en suspens

Si un lieu offre plusieurs services, comment avoir des public cibles/conditions d'accès/tarifs spécifiques au service ?

# Comment se passe l'import ?

1. CSV du fournisseur de donnée
2. Fichier de configuration pour mapper les colonnes du CSV avec les noms des champs définis dans la carto nationale
3. Import 